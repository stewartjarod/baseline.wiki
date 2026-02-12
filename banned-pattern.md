# banned-pattern

Matches literal strings or regex patterns in source files. Use `glob` to scope which files are checked.

## Configuration

```toml
[[rule]]
id = "no-console-log"
type = "banned-pattern"
severity = "warning"
pattern = "console.log("
glob = "src/**/*.ts"
message = "Remove console.log before committing — use the logger"
suggest = "import { logger } from '@company/logger'"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `pattern` | **Yes** | Literal string or regex pattern to match |
| `regex` | No | Treat `pattern` as regex (default: `false`) |
| `glob` | No | File glob pattern to scope the rule |
| `exclude_glob` | No | Skip specific paths |
| `file_contains` | No | Only check files containing this string |
| `file_not_contains` | No | Only check files NOT containing this string |

## Examples

### Ban inline styles in JSX

```toml
[[rule]]
id = "no-inline-styles"
type = "banned-pattern"
severity = "warning"
pattern = "style={{"
glob = "**/*.{tsx,jsx}"
message = "Avoid inline styles — use Tailwind utility classes instead"
suggest = "Replace style={{ ... }} with Tailwind classes"
```

### Ban `any` type with regex

```toml
[[rule]]
id = "no-any-type"
type = "banned-pattern"
severity = "warning"
pattern = ":\\s*any\\b"
regex = true
glob = "src/**/*.ts"
message = "Avoid 'any' — use proper typing or 'unknown'"
```

### Ban private env vars in client components

```toml
[[rule]]
id = "no-private-env-in-client"
type = "banned-pattern"
severity = "error"
pattern = "process.env.SECRET"
glob = "src/**/*.{ts,tsx}"
file_contains = "'use client'"
message = "Do not access private env vars in client components"
```

## Literal vs Regex

By default, `pattern` is treated as a literal string match. Set `regex = true` to use full regex syntax:

| Mode | `pattern` | Matches |
|---|---|---|
| Literal (default) | `console.log(` | Exactly `console.log(` |
| Regex | `console\.(log\|warn\|error)\(` | `console.log(`, `console.warn(`, `console.error(` |
| Regex | `:\\s*any\\b` | `: any`, `:  any`, but not `:anything` |
