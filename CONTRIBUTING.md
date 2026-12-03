# Contributing to Ayayron

Thanks for your interest! Ayayron installs software on people's machines, so **predictability beats cleverness**: the app should only ever run the bundled scripts, and show exactly what it runs.

## Ground rules

- **No custom install logic in Go.** Installs go through the bundled bash/PowerShell scripts in `internal/scripts/files/`. Improvements to the scripts themselves belong upstream in [kartalbas/setup-dev-environment](https://github.com/kartalbas/setup-dev-environment) first.
- **Ask before elevating.** Anything that needs sudo or admin rights must be marked as such in the UI before it runs.
- **Tests for parsing and checks.** Logic in `internal/` comes with Go tests (`go test ./internal/...`).
- **Test on the platform you change.** Say in the pull request which OS you tried it on.

## Development

```bash
bash setup.sh             # one-time: Go, Node.js, Wails CLI and system libraries
wails dev                 # app with hot reload
go test ./internal/...    # Go tests
wails build               # binary in build/bin/
```

## Pull requests

1. Open an issue first for anything bigger than a small fix, so we can agree on the approach.
2. Keep the pull request focused on one change.
3. Make sure `go vet ./internal/...` and `go test ./internal/...` pass; CI runs them too.
4. For visible changes, include a screenshot.

## Reporting bugs

Use the bug report template, with the steps to reproduce and what you expected instead. For security problems, see [SECURITY.md](SECURITY.md).
