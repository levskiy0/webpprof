# Contributing to webpprof

Thank you for helping improve webpprof. Bug reports, documentation fixes, new
integrations, and analysis rules are all welcome.

## Before you start

- Search [existing issues](https://github.com/levskiy0/webpprof/issues) first.
- For a new integration or a larger change, open an issue describing the use
  case before writing code, so the design can be agreed early.
- Security problems must not be reported in public issues. Follow
  [SECURITY.md](SECURITY.md).

## Repository layout

webpprof is a set of independent Go modules developed together through
`go.work`:

| Path | Module |
| --- | --- |
| `/` | Core profiler, HTTP API, embedded UI (`ui/`), and standard-library profilers |
| `profiler/<name>` | Optional third-party integrations, one module each |
| `storage/sqlite` | Optional SQLite storage |
| `cmd/webpprof-mcp` | Read-only MCP server binary and its container image |
| `example` | Runnable demo application |

Keep third-party dependencies out of the root module. A new integration for a
library belongs in its own module under `profiler/`, so applications that do
not use that library never download it.

## Development workflow

```sh
go run ./example        # demo app on http://127.0.0.1:3030/
make check              # dependency isolation, docs, vet, tests, UI checks
./scripts/modules.sh test -race -shuffle=on -count=1
```

Pull requests should:

1. Include tests for new behavior and bug fixes.
2. Document every exported identifier; `make docs` enforces it.
3. Update the relevant guide under `docs/` and add an entry to `CHANGELOG.md`
   when behavior visible to users changes.
4. Keep `go.mod` and `go.sum` tidy (`./scripts/modules.sh tidy`).
5. Pass `make check` locally.

## Writing a new integration

Start with [Custom profilers](docs/custom-profilers.md). An integration should
take the profiler explicitly (`ProfileWith(profiler, ...)`), use the caller's
`context.Context` for correlation, bound and redact what it records, and leave
ownership of the wrapped dependency with the application.

## Releases

Maintainers release each module independently with module-scoped tags. See
`AGENTS.md` for the release checklist.

## License

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE).
