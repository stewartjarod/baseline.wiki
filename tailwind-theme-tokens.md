# tailwind-theme-tokens

Goes further than `tailwind-dark-mode`: **bans raw Tailwind color classes entirely** and requires the use of shadcn semantic token classes. Ships with a comprehensive default mapping of 130+ raw-to-semantic conversions.

## Configuration

```toml
[[rule]]
id = "use-theme-tokens"
type = "tailwind-theme-tokens"
severity = "warning"
glob = "**/*.{tsx,jsx}"
message = "Use shadcn semantic token instead of raw color"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `glob` | No | File glob to scope (typically `"**/*.{tsx,jsx}"`) |
| `token_map` | No | Custom `"raw-class=semantic-class"` mappings to extend defaults |
| `allowed_classes` | No | Array of raw classes to exempt from checks |
| `exclude_glob` | No | Skip specific paths |

## Default Token Map (Partial)

The rule ships with 130+ default mappings. Here are the most common:

| Raw Tailwind Class | Semantic Token |
|---|---|
| `bg-white` | `bg-background` |
| `bg-gray-50`, `bg-slate-100` | `bg-muted` |
| `text-gray-900`, `text-black` | `text-foreground` |
| `text-gray-500`, `text-slate-400` | `text-muted-foreground` |
| `border-gray-200`, `border-slate-300` | `border-border` |
| `bg-red-500`, `bg-red-600` | `bg-destructive` |
| `text-red-500` | `text-destructive` |
| `bg-slate-900` | `bg-primary` |
| `text-white` (on dark bg) | `text-primary-foreground` |
| `ring-slate-200` | `ring-ring` |

## Extending with Custom Tokens

Add your own brand tokens via the `token_map` field:

```toml
token_map = [
    "bg-indigo-600=bg-brand",
    "text-indigo-50=text-brand-foreground",
    "border-indigo-300=border-brand",
]
```

Custom mappings are **added to** the defaults, not replacing them.

## Exempting Specific Classes

Some classes are intentionally unthemed (e.g., status indicators). Use `allowed_classes`:

```toml
allowed_classes = ["bg-green-500", "text-red-600", "bg-yellow-100"]
```

## What It Detects

Same class extraction as [[tailwind-dark-mode]]:

- `className="..."` (JSX)
- `class="..."` (HTML)
- Utility functions: `cn()`, `clsx()`, `classNames()`, `cva()`, `twMerge()`

## Violation Output

```
5:18  warning  Use shadcn semantic token instead of raw color: 'bg-white'  use-theme-tokens
  │ <div className="bg-white rounded-lg p-4">
  └─ Use 'bg-background' instead
```

## Auto-Fix Support

This rule supports `--fix`. When a mapping exists, guardrails can automatically replace the raw class with the semantic token:

```bash
guardrails scan --fix
```

See [[Auto-Fix]] for details.
