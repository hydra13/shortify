# Shortify

Shortify is a Go URL shortener with a chi HTTP API and a gRPC service. Submit a URL through either interface to get a link with an eight-character ID. Both interfaces share the same storage, so opening a link created over gRPC redirects your browser to the original URL.

The project includes a heap profiling case study of gzip responses from `POST /api/shorten`. After the middleware switched from Go's `compress/gzip` to `github.com/klauspost/compress/gzip`, pprof attributed fewer live heap bytes to the standard library's DEFLATE writer and showed allocations in the replacement encoder. The comparison covers one pair of heap captures. [Read the pprof case study](docs/performance.md)

## Run locally

You need Go 1.24.0 or later, curl and two terminals. Run the commands from the repository root. Go fetches dependencies from `go.mod` on the first build. The service reads the process environment directly and requires no `.env` file.

1. In a fresh shell, start Shortify with both listeners on loopback. Clearing the storage settings selects memory mode. Links last until you stop the process.

   ```sh
   unset CONFIG DATABASE_DSN FILE_STORAGE_PATH
   go run ./cmd/shortener -a 127.0.0.1:18080 -g 127.0.0.1:19090 -b http://127.0.0.1:18080
   ```

2. In the second terminal, create a link and save the URL from the response body. A successful creation returns `201 Created`.

   ```sh
   short_url=$(curl -fsS -H 'Content-Type: text/plain' \
     --data-binary 'https://example.org/guide' http://127.0.0.1:18080/)
   printf '%s\n' "$short_url"
   ```

3. Request that link and print the status and redirect target. This sends a GET to Shortify and stops at the redirect.

   ```sh
   curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' "$short_url"
   ```

   The command should print `307 https://example.org/guide`.

4. Run the Go tests. They run independently of the server and PostgreSQL. Use Ctrl-C in the first terminal to stop the service.

   ```sh
   go test ./...
   ```

## HTTP and gRPC

| HTTP route | Request and response |
| --- | --- |
| `POST /` | Send the original URL as plain text. The body of the `201` response is the short URL. |
| `POST /api/shorten` | Send `{"url":"https://example.org/guide"}` as JSON. The `201` response has the short URL in `result`. |
| `POST /api/shorten/batch` | Send an array of objects with `correlation_id` and `original_url`. Match each returned `short_url` by its `correlation_id`. |
| `GET /{id}` | Returns `307 Temporary Redirect` with the original URL in `Location`. A soft-deleted PostgreSQL link returns `410 Gone`. |
| `GET /api/user/urls` | Lists the cookie owner's short and original URLs. An empty list returns `204 No Content`. |
| `DELETE /api/user/urls` | Accepts a JSON array of short IDs for the cookie owner. `202 Accepted` queues deletion. See the storage limitations below. |
| `GET /api/internal/stats` | Returns URL and user counts. Requires a configured trusted subnet and an `X-Real-IP` header within it. |
| `GET /ping` | Pings PostgreSQL in every storage mode. It can return `500` while shortening and redirects work in memory. |

HTTP assigns users a signed cookie named `t`. To list your links with curl, save the cookie when creating a link (`-c cookies.txt`) and send it when listing (`-b cookies.txt`). The signing key is hard-coded, so the cookie is suitable only for demonstration use.

The gRPC service exposes `ShortenURL`, `ExpandURL` and `ListUserURLs`. Pass the eight-character ID to `ExpandURL` to get the original URL in the response. For `ListUserURLs`, send the cookie's token value in the `authorization` metadata field. The checked-in [protobuf contract](api/shortener.proto) defines the request and response types.

## Storage and configuration

| Backend | How to select it | Behavior |
| --- | --- | --- |
| Memory | Default with no storage settings | A mutex-protected map holds links for the lifetime of the process. |
| JSON file | `-f ./storage.json` or `FILE_STORAGE_PATH` | Rewrites the link snapshot on save. Links survive restarts, but the snapshot omits user IDs, so ownership is lost on reload. |
| PostgreSQL | `-d <dsn>` or `DATABASE_DSN` | Requires an existing database. On startup, Goose applies the SQL files in `migrations/` through pgx. Run from the repository root. A repeated original URL on either single-link HTTP creation route returns `409` with the existing short URL. |

PostgreSQL takes precedence when both storage modes are requested. Leave unused storage variables **unset**. Even an empty environment value selects that backend. The deletion worker runs every ten seconds. In memory and file mode, deleting an owned link can deadlock the repository. Use PostgreSQL to exercise asynchronous deletion.

The service starts with defaults, reads the JSON file named by `CONFIG` if supplied, applies flags, then applies environment variables. Select a persistent backend explicitly with its flag or environment variable. A path or DSN in JSON alone leaves the default memory mode active.

| Setting | Flag | Environment | Default or effect |
| --- | --- | --- | --- |
| HTTP listen address | `-a` | `SERVER_ADDRESS` | `:8080` |
| gRPC listen address | `-g` | `GRPC_SERVER_ADDRESS` | `:9090` |
| Base URL for returned links | `-b` | `BASE_URL` | `http://localhost:8080`. Set this to the HTTP address clients can reach. |
| TLS for both listeners | `-s`, `-cert-file`, `-key-file` | `ENABLE_HTTPS`, `CERT_FILE`, `KEY_FILE` | Off by default. Enable TLS and supply both files, then use an HTTPS base URL. |
| Stats access | `-t` | `TRUSTED_SUBNET` | Disabled by default. The check relies on a proxy supplying a trustworthy `X-Real-IP`. |
| Audit events | `-audit-file`, `-audit-url` | `AUDIT_FILE`, `AUDIT_URL` | Shorten and follow events can go to either or both destinations. The file holds the latest event. The HTTP receiver gets a JSON POST. |
| Profiler | `-profiler` | `PROFILER=true` | Off by default. Serves pprof at `http://127.0.0.1:6060/debug/pprof/`. |

[Server setup and routes](cmd/shortener/main.go) · [Configuration parser](internal/config/config.go) · [Storage implementations](internal/repositories) · [Course workflow notes](docs/practicum-notes.md)
