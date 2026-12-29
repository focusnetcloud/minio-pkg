# Repository Guidelines

As of 2026-12-29, verified against the code

## Purpose and Scope

`github.com/minio/pkg/v3` provides Go libraries for MinIO projects. The only executable entry point in this checkout generates the MIME database.

## Project Structure & Module Organization
Packages are scoped by capability at the repo root (for example `policy`, `ldap`, `randreader`, `sync`). Shared primitives live in `env`, `net`, `safe`, and `xtime`, while integration helpers such as certificates sit under `certs/`. Tests follow Go’s convention of co-locating `_test.go` files beside the code they exercise. No secondary Go modules exist; the single `go.mod` at the root governs builds.

| Topic | Path |
| --- | --- |
| Module and dependencies | `go.mod` |
| IAM and bucket policies, including conditions | `policy/`, `policy/condition/` |
| LDAP connections and configuration validation | `ldap/ldap.go`, `ldap/validation.go` |
| TLS certificate loading and reloading | `certs/` |
| GitHub Actions and local check targets | `.github/workflows/`, `Makefile`, `.golangci.yml` |

## Main Flows

1. For IAM policies, decode and validate JSON with `ParseConfig` or `ParseConfigStrict`. Preserve both validation paths because strict validation rejects some statements accepted for compatibility. `Policy.Decide` checks matching denies before owner access or allow rules.
2. For LDAP configuration, `Config.Validate` checks connection settings, connects and binds, then validates search settings. `Config.ValidateOffline` checks configuration without connecting to LDAP.

## Delivery

A merge that pushes to `main` triggers the Go checks, LDAP integration tests, and vulnerability analysis. Pull requests targeting `main` trigger the same checks. Vulnerability analysis also runs on pushes to and pull requests targeting `master`. The checked-in workflows end after these checks.

## Build, Test, and Development Commands

The workflows request Go `1.25.x` on Ubuntu. `go.mod` requires Go `1.26.1`.

- `.github/workflows/go.yml` runs `make test`, which runs `make lint` and `go test -race -tags kqueue ./...`.
- `.github/workflows/ldap.yaml` starts OpenLDAP and sets `LDAP_TEST_SERVER` before running `make test-ldap`. The target runs lint and `go test -v -race ./ldap`. Without the variable, `TestConfigValidator` skips.
- `.github/workflows/vulncheck.yml` runs `go install golang.org/x/vuln/cmd/govulncheck@latest` and `govulncheck ./...`.
- `make lint` runs `make getdeps` on every invocation, downloading the linter installer, then runs `golangci-lint` with `--build-tags kqueue --timeout=10m --config ./.golangci.yml`.
- `make clean` deletes files matching `*.test` and `*~`.

Run these commands before opening a pull request; they mirror the CI stack.

## Coding Style & Naming Conventions
Always format Go sources with `gofmt`/`goimports`. Follow the CLAUDE guidance from `miniohq/eos`: keep comments minimal, explaining **why** the code exists, never **what**, and do not leave “removed because” notes when deleting code. Use descriptive package names that mirror directory names and exported identifiers with GoDoc-ready sentences. Stick to tab-indented Go style and avoid introducing logging or HTTP helpers that bypass established patterns in sibling MinIO repos without prior discussion.

## Testing Guidelines
Write focused unit tests in `_test.go` files and organize table-driven tests for edge cases (credentials, policy evaluation, network fallbacks). Include subtests for protocol-specific behavior. Always run `make test`; add targeted benchmarks (`go test -bench`) when optimizing hot paths and share before/after numbers in review.

## Commit & Pull Request Guidelines
Structure commits around single concerns with imperative subjects (e.g., `Add`, `Fix`, `Remove`). Reference GitHub issues where applicable. Pull requests must describe motivation, list validation commands, call out performance impact, and note any documentation updates. Keep feedback actionable—mirroring CLAUDE’s expectations—and ensure CI is green before requesting review.

## Security & Configuration Tips
Treat secrets, certificates, and credentials as sensitive: never commit real values. Validate inputs touching filesystem or network boundaries, rely on existing policy enforcement helpers, and update `README.md` when new environment variables or configuration flags are introduced.
