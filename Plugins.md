# Plugins

Plugins let you organize rules into separate TOML files and share them across projects.

## Loading Plugins

Add plugin paths to the `[guardrails]` section:

```toml
[guardrails]
plugins = ["./plugins/react-rules.toml", "./plugins/security-rules.toml"]
```

Glob patterns are supported:

```toml
plugins = ["./plugins/*.toml"]
```

## Writing a Plugin File

A plugin file is a standard TOML file containing `[[rule]]` entries — the same format as your main config, but without the `[guardrails]` section:

```toml
# plugins/react-rules.toml

[[rule]]
id = "no-default-export"
type = "banned-pattern"
severity = "warning"
glob = "src/components/**/*.tsx"
pattern = "export default"
message = "Prefer named exports over default exports for better refactoring support"
suggest = "Use 'export function ComponentName' instead of 'export default'"

[[rule]]
id = "error-boundary-in-pages"
type = "required-pattern"
severity = "error"
glob = "src/pages/**/*.tsx"
pattern = "ErrorBoundary"
message = "Page components must include an ErrorBoundary"
suggest = "Wrap your page content with <ErrorBoundary>"

[[rule]]
id = "no-console-in-components"
type = "banned-pattern"
severity = "warning"
glob = "src/components/**/*.{ts,tsx}"
pattern = "console.log("
message = "Remove console.log from production components"
suggest = "Use a proper logging service or remove the debug statement"
```

## How Plugin Rules Merge

Plugin rules are loaded **after** preset rules and **before** user rules. The merge order is:

1. Preset rules (from `extends`)
2. Plugin rules (from `plugins`, in order listed)
3. User rules (inline `[[rule]]` entries in the main config)

If a plugin rule has the same `id` as a preset rule, the plugin overrides the preset. If a user rule has the same `id` as a plugin rule, the user rule wins.

## Use Cases

### Share rules across a monorepo

```
my-monorepo/
├── guardrails-shared/
│   ├── base-rules.toml
│   └── security-rules.toml
├── apps/
│   ├── web/
│   │   └── guardrails.toml    # plugins = ["../../guardrails-shared/*.toml"]
│   └── mobile/
│       └── guardrails.toml    # plugins = ["../../guardrails-shared/*.toml"]
```

### Separate rules by concern

```
plugins/
├── react-rules.toml       # Component patterns
├── security-rules.toml    # Secrets, env vars
├── api-rules.toml         # Backend patterns
└── migration-rules.toml   # Ratchet rules for ongoing refactors
```

### Team-specific overrides

```toml
# Main config loads shared rules
[guardrails]
plugins = ["./shared-rules.toml"]

# Team-specific override
[[rule]]
id = "no-console-in-components"
severity = "error"  # Our team wants this as error, not warning
```
