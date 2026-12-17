---
title: "Getting Started"
description: "Install healthsync via Homebrew or Go, then parse your first Apple Health export into a local SQLite database and run your first queries from the command line."
date: 2026-02-12T00:00:00+05:30
lastmod: 2026-02-28T00:00:00+05:30
draft: false
weight: 100
toc: true
---

## Installation

### Homebrew

```bash
brew tap BRO3886/tap
brew install healthsync
```

### Quick install

```bash
curl -fsSL https://healthsync.sidv.dev/install | bash
```

Downloads the latest release for your platform (macOS and Linux, arm64 and amd64) and installs to `/usr/local/bin`.

### Manual download

Download a pre-built binary for your platform from [GitHub Releases](https://github.com/BRO3886/healthsync/releases/latest):

| Platform | Architecture | Download |
|----------|-------------|---------|
| macOS | Apple Silicon | `healthsync-darwin-arm64.tar.gz` |
| macOS | Intel | `healthsync-darwin-amd64.tar.gz` |
| Linux | ARM64 | `healthsync-linux-arm64.tar.gz` |
| Linux | x86_64 | `healthsync-linux-amd64.tar.gz` |

Extract and install:

```bash
tar -xzf healthsync-darwin-arm64.tar.gz
sudo mv healthsync /usr/local/bin/
```

### With `go install`

```bash
go install github.com/BRO3886/healthsync@latest
```

### From source

```bash
git clone git@github.com:BRO3886/healthsync.git
cd healthsync
go build -o healthsync .
```

## Export your Apple Health data

1. Open the **Health** app on your iPhone
2. Tap your profile picture (top right)
3. Scroll down and tap **Export All Health Data**
4. Wait for the export to complete (can take a few minutes)
5. Share the `export.zip` file to your Mac

## Parse the export

```bash
healthsync parse export.zip
```

This will:
- Find the HealthKit XML inside the zip by content, so exports from non-English devices (e.g. `导出.xml` on Chinese) work without renaming
- Stream-parse ~500k+ records in constant memory
- Store data in `~/.healthsync/healthsync.db`
- Deduplicate on re-import (safe to run weekly)

Use `-v` for verbose output with progress rate:

```bash
healthsync parse export.zip -v
```

## Query your data

```bash
# Recent heart rate
healthsync query heart-rate --limit 10

# Steps in a date range
healthsync query steps --from 2024-01-01 --to 2024-06-30

# Workouts as JSON
healthsync query workouts --format json

# Inspect what's in your database
healthsync db info

# Nightly sleep totals (session-grouped)
healthsync query sleep --total --from 2024-01-01

# 40+ tables supported — see CLI Reference or Supported Metrics for the full list
```

## Override database path

All commands accept `--db` to use a custom database location:

```bash
healthsync parse export.zip --db ./my-health.db
healthsync query heart-rate --db ./my-health.db
```
