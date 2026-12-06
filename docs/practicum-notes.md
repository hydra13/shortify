# Practicum workflow notes

Shortify began as a Yandex Practicum project. Two GitHub Actions workflows retain the course checks. Both run on pull requests and on pushes to `main`.

- **Course autotests.** For a course pull request, name the source branch `iter<number>`. For example, `iter4` selects iterations 1 through 4. The workflow defines test steps for iterations 1 through 18 and selects all of them on a push to `main`. It builds the server, downloads the course test binaries and runs the database exercises against the job's disposable PostgreSQL service. [Autotest workflow](../.github/workflows/shortenertest.yml)
- **Course static analysis.** The job downloads the Practicum `statictest` analyzer, supplies it to `go vet` with `-vettool` and excludes package paths containing `/mocks`. [Static analysis workflow](../.github/workflows/statictest.yml)

For local development on any branch, run `go test ./...` from the repository root. [Local quick start](../README.md#run-locally)
