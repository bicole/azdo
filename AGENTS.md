# AGENTS.md (`azdo`)

- Enable repo git hooks once via `git config core.hooksPath .githooks` so `.githooks/pre-commit` runs `actionlint` on staged workflows.
- Run `go test ./...` before committing changes.
