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
| `skip_strings` | No | Ignore matches inside string literals and template strings (default: `false`, requires `ast` feature) |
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
skip_strings = true
message = "Do not access private env vars in client components"
```

### Skip matches inside strings

When `skip_strings = true`, matches inside string literals (`"..."`, `'...'`) and template strings (`` `...` ``) are ignored. This prevents false positives when banned patterns appear in documentation strings, error messages, or code examples embedded in your source.

This feature requires the `ast` feature flag (`cargo install code-baseline --features ast`). Without it, `skip_strings` is accepted but has no effect.

```toml
[[rule]]
id = "no-eval"
type = "banned-pattern"
severity = "error"
pattern = "eval("
skip_strings = true     # won't flag: const msg = "don't use eval()"
glob = "src/**/*.{ts,tsx}"
message = "eval() is a security risk"
```

## Literal vs Regex

By default, `pattern` is treated as a literal string match. Set `regex = true` to use full regex syntax:

| Mode | `pattern` | Matches |
|---|---|---|
| Literal (default) | `console.log(` | Exactly `console.log(` |
| Regex | `console\.(log\|warn\|error)\(` | `console.log(`, `console.warn(`, `console.error(` |
| Regex | `:\\s*any\\b` | `: any`, `:  any`, but not `:anything` |
