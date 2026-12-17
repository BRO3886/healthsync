---
title: "Design"
description: "Architecture and design decisions behind healthsync."
date: 2026-02-12T00:00:00+05:30
lastmod: 2026-02-28T00:00:00+05:30
draft: false
weight: 600
toc: true
---

## Architecture

```
healthsync/
├── cmd/                       # Cobra CLI commands
│   ├── root.go                # Root command, --db flag
│   ├── parse.go               # Parse command with verbose logging
│   ├── query.go               # Query with format options
│   ├── db.go                  # Database stats (db info)
│   ├── server.go              # HTTP server command
│   ├── skills.go              # Skills install/uninstall/status
│   ├── skills_embed.go        # go:embed for embedded skill files
│   └── skills/healthsync/     # Embedded skill content (markdown docs)
├── internal/
│   ├── parser/                # Streaming XML parser
│   │   ├── types.go           # Record/Workout structs
│   │   └── xml.go             # DTD stripping, XML decode, zip support
│   ├── storage/               # SQLite layer
│   │   ├── sqlite.go          # DB init, schema, batch insert
│   │   └── queries.go         # Query helpers, table name mapping
│   ├── server/                # HTTP server
│   │   ├── server.go          # Chi router, graceful shutdown
│   │   └── handlers.go        # Upload, status, query endpoints
│   ├── skills/                # Generic skill management package
│   │   └── skills.go          # Install, Uninstall, DetectAgents, version tracking
│   └── update/                # Background update check
│       └── check.go           # GitHub releases check with 24h cache
└── main.go
```

## Streaming XML parser

Apple Health exports can be 950MB+. The parser uses constant memory (~10MB) by:

1. **DTD stripping** — Apple's XML includes a DTD section that Go's `xml.Decoder` can't handle. We strip it using an `io.Pipe` goroutine that filters lines before the decoder sees them.

2. **Token-based parsing** — `xml.NewDecoder` + `Token()` loop. Only calls `DecodeElement()` for `<Record>` and `<Workout>` start elements.

3. **Type filtering** — Checks the `type` attribute before inserting. Skips unsupported record types (such as `EnvironmentalAudioExposure` or `HandwashingEvent`) without allocating.

4. **Zip streaming** — Opens the zip, identifies the HealthKit XML entry by sniffing its content for `<HealthData ` (so localized filenames like `导出.xml` work without renaming), and streams directly from the zip reader. No extraction to disk needed.

## Batch inserts

Records are buffered in memory (1000 per batch) and inserted in a single transaction:

```sql
INSERT OR IGNORE INTO heart_rate (source_name, start_date, end_date, value, unit)
VALUES (?,?,?,?,?), (?,?,?,?,?), ...
```

The `OR IGNORE` clause combined with `UNIQUE` constraints makes re-imports idempotent — running `healthsync parse` on the same file twice inserts 0 new rows.

## Async uploads

The HTTP server returns `202 Accepted` immediately and parses in a background goroutine. This prevents request timeouts on large files (~30s parse time).

- Progress is tracked via `sync/atomic` counters
- Status is polled via `GET /api/upload/status`
- Only one parse job can run at a time (returns `409 Conflict` if busy)

## SQLite configuration

- **WAL mode** — Allows concurrent reads during server mode
- **`synchronous=NORMAL`** — Good performance with WAL
- **Pure Go driver** — `modernc.org/sqlite` requires no CGO, simplifying cross-compilation

## Agent skills

The `healthsync skills install` command writes documentation files to the AI agent's skill directory. The skill content is embedded directly in the binary using `go:embed`, so no network access or external files are needed at install time.

```go
//go:embed skills/healthsync
var EmbeddedSkills embed.FS
```

The `internal/skills` package provides a generic implementation shared with other tools (rem, ical). It handles:

- **Install** — copies embedded files to the target directory, writes a `.healthsync-version` file for update detection
- **Uninstall** — removes the skill directory
- **DetectAgents** — checks which agent directories exist on the system for smart preselection
- **Version tracking** — compares installed version against the current binary version to detect outdated installs

Supported agent targets:

| Key | Directory | Compatible agents |
|-----|-----------|-------------------|
| `claude` | `~/.claude/skills/healthsync/` | Claude Code, Copilot, Cursor, OpenCode, Augment |
| `codex` | `~/.agents/skills/healthsync/` | Codex CLI, Copilot, Windsurf, OpenCode, Augment |
| `openclaw` | `~/.openclaw/skills/healthsync/` | OpenClaw |

## Dependencies

| Package | Purpose |
|---------|---------|
| `github.com/spf13/cobra` | CLI framework |
| `github.com/go-chi/chi/v5` | HTTP router |
| `modernc.org/sqlite` | Pure Go SQLite driver |
| `github.com/jedib0t/go-pretty/v6` | Table output with unicode box-drawing borders |
| `github.com/charmbracelet/huh` | Interactive terminal prompts (skills agent picker) |
| `github.com/fatih/color` | Colored terminal output |
