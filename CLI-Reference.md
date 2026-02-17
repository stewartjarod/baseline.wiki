# CLI Reference

```
baseline <COMMAND>

Commands:
  scan        Scan files for rule violations (default)
  baseline    Count ratchet pattern occurrences and write baseline JSON
  init        Generate a starter baseline.toml for your project
  mcp         Run as an MCP (Model Context Protocol) server over stdio
```

---

## `scan`

The primary command. Scans files for rule violations.

```
baseline scan [OPTIONS] [PATHS]...
```

### Arguments

| Argument | Description |
|---|---|
| `PATHS` | Files or directories to scan (default: `.`) |

### Options

| Flag | Description | Default |
|---|---|---|
| `-c, --config <PATH>` | Path to config file | `baseline.toml` |
| `-f, --format <FORMAT>` | Output format (see [[Output Formats]]) | `pretty` |
| `--stdin` | Read file content from stdin instead of disk | — |
| `--filename <NAME>` | Virtual filename for glob matching when using `--stdin` | — |
| `--changed-only` | Only scan files changed relative to base branch (requires git) | — |
| `--base <REF>` | Base ref for `--changed-only` | Auto-detect or `main` |
| `--fix` | Apply fixes automatically (see [[Auto-Fix]]) | — |
| `--dry-run` | Preview fixes without applying (requires `--fix`) | — |

### Examples

```bash
# Scan with default settings
baseline scan

# Scan specific directories
baseline scan src/ app/ components/

# JSON output for tooling
baseline scan -f json

# Scan a single file from stdin (useful for editor integration)
cat src/BadCard.tsx | baseline scan --stdin --filename src/BadCard.tsx

# Preview auto-fixes without applying them
baseline scan --fix --dry-run

# Only scan files changed in this PR
baseline scan --changed-only --base main
```

---

## `baseline`

Counts occurrences of all ratchet patterns across the codebase and writes a baseline JSON file. Used to initialize ratchet `max_count` values.

```
baseline baseline [OPTIONS] <PATHS>...
```

### Arguments

| Argument | Description |
|---|---|
| `PATHS` | Files or directories to scan (required) |

### Options

| Flag | Description | Default |
|---|---|---|
| `-c, --config <PATH>` | Path to config file | `baseline.toml` |
| `-o, --output <PATH>` | Output file for baseline JSON | `.baseline-snapshot.json` |

### Example

```bash
baseline baseline . -o .baseline-snapshot.json
```

---

## `init`

Generates a starter `baseline.toml` tailored to your project type. See [[Getting Started]] for detection logic.

```
baseline init [OPTIONS]
```

### Options

| Flag | Description | Default |
|---|---|---|
| `-o, --output <PATH>` | Output file path | `baseline.toml` |
| `--force` | Overwrite existing config file | — |

---

## `mcp`

Runs baseline as an MCP (Model Context Protocol) server over stdio. See [[MCP Server]] for setup instructions.

```
baseline mcp [OPTIONS]
```

### Options

| Flag | Description | Default |
|---|---|---|
| `-c, --config <PATH>` | Path to config file | `baseline.toml` |

---

## Exit Codes

| Code | Meaning |
|---|---|
| `0` | No errors found (warnings may be present) |
| `1` | Violations with `error` severity found |
| `2` | Configuration or runtime error |
