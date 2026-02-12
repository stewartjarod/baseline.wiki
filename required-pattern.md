# required-pattern

The inverse of `banned-pattern`. Fails if a matching file does **not** contain the specified pattern. Useful for enforcing that certain boilerplate, safety checks, or annotations exist.

## Configuration

```toml
[[rule]]
id = "error-boundary-in-pages"
type = "required-pattern"
severity = "error"
glob = "src/pages/**/*.tsx"
pattern = "ErrorBoundary"
message = "All page components must wrap content in an ErrorBoundary"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `pattern` | **Yes** | String or regex that must be present |
| `regex` | No | Treat `pattern` as regex (default: `false`) |
| `glob` | No | File glob pattern to scope which files are checked |
| `condition_pattern` | No | Only enforce if the file also contains this pattern ("if X then Y") |
| `exclude_glob` | No | Skip specific paths |
| `file_contains` | No | Only check files containing this string |
| `file_not_contains` | No | Only check files NOT containing this string |

## Examples

### Require ErrorBoundary in all pages

```toml
[[rule]]
id = "error-boundary-in-pages"
type = "required-pattern"
severity = "error"
glob = "src/pages/**/*.tsx"
pattern = "ErrorBoundary"
message = "All page components must wrap content in an ErrorBoundary"
suggest = "Wrap your page content with <ErrorBoundary>"
```

### Conditional: POST handlers must validate input

The `condition_pattern` field enables "if X then Y" logic — the rule only fires on files that contain the condition pattern:

```toml
[[rule]]
id = "validate-post-handlers"
type = "required-pattern"
severity = "error"
glob = "src/api/**/*.ts"
pattern = "validateInput"
condition_pattern = "app.post("
message = "POST handlers must validate input"
```

This rule only checks files in `src/api/` that contain `app.post(`. If such a file doesn't also contain `validateInput`, it fails.

### Require copyright headers

```toml
[[rule]]
id = "copyright-header"
type = "required-pattern"
severity = "warning"
glob = "src/**/*.ts"
pattern = "Copyright"
message = "Source files must include a copyright header"
```
