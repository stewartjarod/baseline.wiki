# Configuration Reference

Everything lives in a single `baseline.toml` at the root of your project.

---

## Global Section

```toml
[baseline]
name = "my-project"
include = ["src/**/*", "app/**/*", "components/**/*"]
exclude = ["**/node_modules/**", "**/dist/**"]
extends = ["shadcn-strict"]
plugins = ["./plugins/react-rules.toml"]
```

### Fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | string | No | — | Optional project name (used in output) |
| `include` | string[] | No | `["**/*"]` | Glob patterns for files to scan |
| `exclude` | string[] | No | See below | Glob patterns for files to skip |
| `extends` | string[] | No | `[]` | [[Presets]] to load (e.g., `"shadcn-strict"`) |
| `plugins` | string[] | No | `[]` | Paths to external [[Plugins]] TOML files |
| `scoped` | array of tables | No | `[]` | [[Presets#scoped-presets-monorepos\|Scoped presets]] for monorepos |

### Default Excludes

These paths are always excluded, even if you don't specify an `exclude` list:

```toml
exclude = [
    "**/node_modules/**",
    "**/target/**",
    "**/.git/**",
    "**/dist/**",
    "**/build/**",
    "**/.next/**",
    "**/vendor/**",
]
```

---

## Rule Definition

Rules are defined as `[[rule]]` entries (TOML array of tables).

```toml
[[rule]]
id = "no-moment"
type = "banned-import"
severity = "error"
packages = ["moment"]
message = "moment.js is deprecated — use date-fns"
suggest = "import { format } from 'date-fns'"
```

### Universal Fields (All Rule Types)

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `id` | string | **Yes** | — | Unique identifier for this rule |
| `type` | string | **Yes** | — | Rule type (see [[Rule Types]]) |
| `severity` | `"error"` / `"warning"` | No | `"warning"` | Severity level |
| `message` | string | **Yes** | — | Human-readable explanation shown in output |
| `suggest` | string | No | — | Fix suggestion shown alongside violations |
| `enabled` | bool | No | `true` | Set to `false` to disable without removing |
| `glob` | string | No | — | File glob pattern to narrow which files this rule checks |
| `exclude_glob` | string[] | No | `[]` | Per-rule file exclusions (overrides `glob`) |
| `file_contains` | string | No | — | Only run rule if file contains this string |
| `file_not_contains` | string | No | — | Only run rule if file does NOT contain this string |

### Type-Specific Fields

| Field | Type | Used By | Description |
|---|---|---|---|
| `packages` | string[] | `banned-import`, `banned-dependency` | Package names to ban |
| `pattern` | string | `banned-pattern`, `required-pattern`, `ratchet`, `window-pattern` | String or regex pattern to match |
| `regex` | bool | Pattern-based rules | Treat `pattern` as regex (default: `false`) |
| `skip_strings` | bool | `banned-pattern` | Ignore matches inside string literals / template strings (default: `false`, requires `ast` feature) |
| `manifest` | string | `banned-dependency` | Specific manifest file to check (omit for auto-detect) |
| `required_files` | string[] | `file-presence` | Files that must exist |
| `forbidden_files` | string[] | `file-presence` | Files that must NOT exist |
| `max_count` | int | `ratchet`, `window-pattern`, `max-component-size`, `prefer-use-reducer`, `no-cascading-set-state` | Maximum allowed occurrences (ratchet), window size in lines (window-pattern), or threshold for AST rules |
| `allowed_classes` | string[] | `tailwind-dark-mode`, `tailwind-theme-tokens` | CSS classes exempt from checks |
| `token_map` | string[] | `tailwind-theme-tokens` | Custom `"raw-class=semantic-class"` mappings |
| `condition_pattern` | string | `required-pattern`, `window-pattern` | Secondary pattern for conditional logic |

---

## File-Context Conditioning

Any rule can be conditionally activated based on file content. This is useful for rules that should only apply to certain types of files (e.g., client vs. server components).

### `file_contains`

Only run the rule if the file contains this string:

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

### `file_not_contains`

Only run the rule if the file does NOT contain this string:

```toml
[[rule]]
id = "server-only-imports"
type = "banned-import"
severity = "error"
packages = ["@tanstack/react-query"]
glob = "src/**/*.ts"
file_not_contains = "'use client'"
message = "React Query is client-only — this appears to be a server component"
```

---

## Per-Rule Exclusions

Use `exclude_glob` to skip specific paths for a single rule, even if they match the global `include`:

```toml
[[rule]]
id = "no-radix-direct"
type = "banned-import"
severity = "error"
packages = ["@radix-ui/react-dialog", "@radix-ui/react-popover"]
exclude_glob = ["**/components/ui/**"]
message = "Import shadcn wrappers, not Radix directly"
```

---

## Preset Override

When using `extends`, any `[[rule]]` with the same `id` as a preset rule replaces the preset version entirely:

```toml
[baseline]
extends = ["shadcn-strict"]

# Override the preset's use-theme-tokens rule (change severity from error to warning)
[[rule]]
id = "use-theme-tokens"
type = "tailwind-theme-tokens"
severity = "warning"
glob = "**/*.{tsx,jsx}"
message = "Use shadcn semantic token instead of raw color"
```

See [[Presets]] for the full list of preset rules and their IDs.

---

## Scoped Presets

Apply a preset only to files under a specific directory. Useful for monorepos where different apps need different rule sets:

```toml
[[baseline.scoped]]
preset = ["nextjs", "shadcn-strict"]
path = "apps/web"

[[baseline.scoped]]
preset = "react-native"
path = "apps/mobile"
```

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `preset` | string \| string[] | **Yes** | Preset name or array of preset names (same values as `extends`) |
| `path` | string | **Yes** | Directory path to scope the preset to |
| `exclude_rules` | string[] | No | Rule IDs to exclude from the scoped presets |

Rule globs, exclude globs, and file-presence paths are automatically prefixed with the scoped `path`. See [[Presets#scoped-presets-monorepos]] for details.
