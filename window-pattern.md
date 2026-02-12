# window-pattern

Enforces that two patterns appear within a specified number of lines of each other. When the trigger pattern is found, the rule checks that the required pattern also appears within a window of N lines.

This is useful for enforcing safety invariants like "every DELETE query must scope by organizationId" or "every async handler must have error handling."

## Configuration

```toml
[[rule]]
id = "org-scoped-queries"
type = "window-pattern"
severity = "error"
pattern = "DELETE FROM"
condition_pattern = "organizationId"
max_count = 80
glob = "src/**/*.ts"
message = "DELETE queries must include organizationId within 80 lines"
suggest = "Add WHERE organizationId = $orgId to scope the query"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `pattern` | **Yes** | Trigger pattern — the pattern that starts the window |
| `condition_pattern` | **Yes** | Required pattern that must appear within the window |
| `max_count` | **Yes** | Window size in lines (how far to search for `condition_pattern`) |
| `regex` | No | Treat both patterns as regex (default: `false`) |
| `glob` | No | File glob to scope which files are checked |

## How It Works

1. Guardrails finds each occurrence of `pattern` (the trigger)
2. From that line, it looks forward up to `max_count` lines
3. If `condition_pattern` is NOT found within that window, a violation is reported
4. If `condition_pattern` IS found, the check passes for that occurrence

## Examples

### DELETE queries must be org-scoped

```toml
[[rule]]
id = "org-scoped-queries"
type = "window-pattern"
severity = "error"
pattern = "DELETE FROM"
condition_pattern = "organizationId"
max_count = 80
glob = "src/**/*.ts"
message = "DELETE queries must include organizationId within 80 lines"
suggest = "Add WHERE organizationId = $orgId to scope the query"
```

### Async handlers need try/catch

```toml
[[rule]]
id = "async-try-catch"
type = "window-pattern"
severity = "warning"
pattern = "async ("
condition_pattern = "try {"
max_count = 10
regex = true
glob = "src/api/**/*.ts"
message = "Async handlers should have try/catch within 10 lines"
```

### Database connections must be closed

```toml
[[rule]]
id = "close-db-connection"
type = "window-pattern"
severity = "error"
pattern = "db.connect()"
condition_pattern = "db.close()"
max_count = 50
glob = "src/**/*.ts"
message = "Database connections must be closed within 50 lines"
suggest = "Add db.close() in a finally block"
```
