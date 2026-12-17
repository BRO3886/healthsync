# Documentation Sync Rule

Every code change that affects CLI commands, flags, metrics, SQLite schema, query semantics, HTTP API endpoints, install behavior, or architecture MUST update all relevant documentation surfaces in the same PR before committing or pushing.

## Documentation Surfaces

Check every surface that applies to your change:

- `README.md` — install, usage, metrics tables, design overview
- `CLAUDE.md` — architecture, technical details, latest releases, conventions
- `cmd/skills/healthsync/SKILL.md` — agent skill instructions, gotchas, CLI reference, query patterns
- `cmd/skills/healthsync/references/schema.md` — full SQLite DDL & query patterns
- `website/content/docs/getting-started.md` — installation & quick start
- `website/content/docs/cli-reference.md` — CLI commands, flags, table list
- `website/content/docs/agent-skills.md` — agent skill docs
- `website/content/docs/server-api.md` — HTTP server endpoints
- `website/content/docs/schema.md` — SQLite schema & query examples
- `website/content/docs/metrics.md` — supported & planned metrics
- `website/content/docs/design.md` — architecture & internals
- `website/layouts/index.html` — landing page copy & examples

## Enforcement & Opt-Out

This repo enforces doc updates via `scripts/check-docs.sh` in:
- `.githooks/pre-push` (enabled with `make setup-hooks`)
- `.github/workflows/docs-check.yml` (PR merge check)
- `.claude/settings.json` (`PreToolUse` guard on push / PR commands)

If a code change is strictly internal (e.g., pure refactor, test-only change, or Go patch bump with zero documented impact), explain why in the commit/PR and include `[skip-docs]` in the commit message or PR body (or add the `skip-docs-check` PR label).
