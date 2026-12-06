# Profiling gzip responses on the JSON shortening endpoint

Shortify switched its HTTP middleware from Go's `compress/gzip` to `github.com/klauspost/compress/gzip` in commit `d45b059`. The original README describes a load of 100,000 JSON requests to `POST /api/shorten`, with 50 concurrent `hey` clients submitting the same URL. When a client accepts gzip, the middleware creates a writer for the response and closes it after the handler encodes the shortened URL.

## What the profiles show

| Historical capture | Selected measure | Observation |
| --- | --- | --- |
| `base.pprof` | `inuse_space`, sampled live Go heap bytes | About 283 MiB over a 30 s window |
| `result.pprof` | Same measure and sampling period (512 KiB) | About 185 MiB over a separate 30 s window |
| `cpu.pprof` | Sampled CPU time | About 12 CPU seconds in 30 s of wall time. There is no paired CPU capture. |

The 60 s in the diff header is the sum of two 30 s windows. Subtracting the baseline `inuse_space` figure from the result gives **about −99 MiB**, or −35% relative to the baseline. Total sampled allocations (`alloc_space`) went the other way, from about 206 GiB to 240 GiB. The durations are consistent with Go's timed heap endpoint, where `inuse_space` gives the change in sampled live bytes within each window. [Go HTTP profiling parameters](https://pkg.go.dev/net/http/pprof#hdr-Parameters)

The largest shift was in bytes attributed directly to compression functions (pprof's `flat` column). The standard library's `flate.NewWriter` fell by about 178 MiB, while the replacement's `flate.newFastEnc` and `fastGen.Reset` rose by about 51 and 37 MiB, respectively. The original capture commands, GC timing and completed request counts are unknown. Establishing a reduction in process memory (RSS) or latency would require separate measurements and repeated runs.

## Collect a fresh pair locally

Use Go, `curl` and `hey`. For the gzip change, build `14a2db8` (baseline) and `d45b059` (replacement) in turn. In the first terminal, run this from each revision's root. Clearing inherited settings selects the default in-memory store. The binary and request log stay in a temporary directory.

```sh
build_dir=$(mktemp -d)
go build -o "$build_dir/shortify" ./cmd/shortener
env -i GRPC_SERVER_ADDRESS=127.0.0.1:9090 "$build_dir/shortify" \
  -profiler -a 127.0.0.1:8080 >"$build_dir/server.log"
```

In a second terminal, create a temporary capture directory once. This workload uses the same route, payload shape and concurrency. It runs for 40 seconds with a limit of 20 requests per second per client, so the 30-second capture fits inside the load.

```sh
out=$(mktemp -d)
capture() {
  hey -z 40s -c 50 -q 20 -m POST -T application/json \
    -H 'Accept-Encoding: gzip' -d '{"url":"https://example.org/article"}' \
    http://127.0.0.1:8080/api/shorten >"$out/$1-load.txt" &
  load_pid=$!
  sleep 5
  curl -fsS "http://127.0.0.1:6060/debug/pprof/$2?seconds=30" -o "$out/$1.pprof" || return 1
  wait "$load_pid"
}
capture base heap
```

Stop the baseline server with Ctrl-C, start the replacement in the first terminal, then run the following in the same second terminal.

```sh
capture result heap
go tool pprof -top -inuse_space "$out/base.pprof"
go tool pprof -top -inuse_space "$out/result.pprof"
go tool pprof -top -inuse_space -diff_base="$out/base.pprof" "$out/result.pprof"
```

For CPU samples, restart the server and run `capture cpu profile`, then `go tool pprof -top "$out/cpu.pprof"`. Repeat paired runs with the same Go version, machine and starting state. Compare the load reports' completed request counts, including how many returned 201 (created) and 409 (short ID conflict).
