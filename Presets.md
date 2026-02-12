# Presets

Presets are curated sets of rules you can load with a single line. Use `extends` in the `[guardrails]` section:

```toml
[guardrails]
extends = ["shadcn-strict"]
```

You can combine multiple presets:

```toml
extends = ["shadcn-migrate", "ai-safety"]
```

When presets share rules with the same `id`, later presets override earlier ones.

---

## Available Presets

### `shadcn-strict`

Full enforcement for shadcn/ui + Tailwind projects. All color rules are `error` severity.

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `enforce-dark-mode` | [[tailwind-dark-mode]] | error | Dark variant required for all color classes |
| `use-theme-tokens` | [[tailwind-theme-tokens]] | error | Raw Tailwind colors banned, semantic tokens required |
| `no-inline-styles` | [[banned-pattern]] | warning | `style={{` banned in JSX |
| `no-css-in-js` | [[banned-import]] | error | styled-components, @emotion/* banned |
| `no-competing-frameworks` | [[banned-dependency]] | error | bootstrap, bulma, @mui/material, antd banned |

### `shadcn-migrate`

A gentler version for teams migrating to shadcn. Theme tokens are warnings instead of errors.

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `enforce-dark-mode` | [[tailwind-dark-mode]] | error | Dark variant required for all color classes |
| `use-theme-tokens` | [[tailwind-theme-tokens]] | **warning** | Encourages semantic tokens without blocking PRs |

### `ai-safety`

Bans deprecated packages that AI coding tools frequently reintroduce.

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `no-moment` | [[banned-dependency]] | error | moment, moment-timezone banned |
| `no-lodash` | [[banned-dependency]] | error | lodash banned (use native JS) |
| `no-deprecated-request` | [[banned-dependency]] | error | request, request-promise banned |

---

## Overriding Preset Rules

Any `[[rule]]` in your config with the same `id` as a preset rule **replaces it entirely**:

```toml
[guardrails]
extends = ["shadcn-strict"]

# Override: downgrade theme tokens from error to warning
[[rule]]
id = "use-theme-tokens"
type = "tailwind-theme-tokens"
severity = "warning"
glob = "**/*.{tsx,jsx}"
message = "Use shadcn semantic token instead of raw color"
```

## Adding Rules on Top of Presets

Rules with new IDs are appended after preset rules:

```toml
[guardrails]
extends = ["shadcn-strict"]

# This is a new rule, added alongside the 5 preset rules
[[rule]]
id = "no-console-log"
type = "banned-pattern"
severity = "warning"
pattern = "console.log("
glob = "src/**/*.ts"
message = "Remove console.log before committing"
```

## Combining Presets

Presets are merged left-to-right. If two presets define the same rule ID, the later one wins:

```toml
# shadcn-strict sets use-theme-tokens to "error"
# shadcn-migrate sets use-theme-tokens to "warning"
# Result: use-theme-tokens is "warning" (shadcn-migrate wins)
extends = ["shadcn-strict", "shadcn-migrate"]
```
