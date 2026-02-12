# ratchet

Counts total occurrences of a pattern across all matching files and enforces a ceiling. The ceiling only goes down over time, preventing regressions while you migrate at your own pace.

This is the signature guardrails rule type — it solves the problem ESLint can't: **"we have 200 legacy calls and the number keeps going up."**

## How It Works

1. You set `max_count` to your current count (e.g., 200)
2. CI fails if the count exceeds `max_count`
3. After each migration sprint, lower `max_count`
4. Any PR that adds new occurrences fails CI
5. Eventually `max_count = 0` — migration complete

## Configuration

```toml
[[rule]]
id = "ratchet-legacy-fetch"
type = "ratchet"
severity = "error"
pattern = "legacyFetch("
max_count = 47
glob = "src/**/*.ts"
message = "Migrate remaining legacyFetch calls to apiFetch"
suggest = "import { apiFetch } from '@company/http'"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `pattern` | **Yes** | Literal string or regex to count |
| `max_count` | **Yes** | Maximum allowed total occurrences |
| `regex` | No | Treat `pattern` as regex (default: `false`) |
| `glob` | No | File glob to scope which files are counted |

## Workflow

### Step 1: Find your current count

Use the `baseline` command:

```bash
guardrails baseline .
```

This writes `.guardrails-baseline.json` with counts per ratchet rule.

### Step 2: Set the ceiling

```toml
[[rule]]
id = "ratchet-legacy-fetch"
type = "ratchet"
severity = "error"
pattern = "legacyFetch("
max_count = 200
glob = "src/**/*.ts"
message = "Migrate remaining legacyFetch calls to apiFetch"
```

### Step 3: Lower over time

```
Sprint 1:  max_count = 180
Sprint 2:  max_count = 150
Sprint 3:  max_count = 120
...
Done:      max_count = 0
```

## Examples

### Ratchet down hex colors

```toml
[[rule]]
id = "ratchet-hex-colors"
type = "ratchet"
severity = "warning"
pattern = "#[0-9a-fA-F]{3,8}"
regex = true
max_count = 20
glob = "**/*.{tsx,jsx,css}"
message = "Migrate hardcoded hex colors to CSS variables"
```

### Ratchet down legacy API usage

```toml
[[rule]]
id = "ratchet-old-api"
type = "ratchet"
severity = "error"
pattern = "oldApi.fetch("
max_count = 47
glob = "src/**/*.ts"
message = "Migrate to newApi.request()"
```

## Output

When a ratchet rule passes, the pretty formatter shows the current count vs. the ceiling:

```
ratchet  ratchet-legacy-fetch  42 / 47 (5 remaining)
```

When it fails (count exceeds `max_count`):

```
error  ratchet-legacy-fetch  Found 50 occurrences (max: 47)
```
