# tailwind-dark-mode

Scans JSX/TSX/HTML files for Tailwind color utility classes and flags any that don't have a corresponding `dark:` variant in the same class attribute.

## Configuration

```toml
[[rule]]
id = "enforce-dark-mode"
type = "tailwind-dark-mode"
severity = "error"
glob = "**/*.{tsx,jsx}"
message = "Missing dark: variant for color class"
suggest = "Use a shadcn semantic token or add a dark: counterpart"
allowed_classes = ["bg-brand-gradient"]
```

### Fields

| Field | Required | Description |
|---|---|---|
| `glob` | No | File glob to scope (typically `"**/*.{tsx,jsx}"`) |
| `allowed_classes` | No | Array of CSS classes exempt from this check |
| `exclude_glob` | No | Skip specific paths (e.g., `["**/components/ui/**"]`) |

## What It Detects

The rule understands class extraction from:

- `className="..."` (JSX)
- `class="..."` (HTML)
- Utility functions: `cn()`, `clsx()`, `classNames()`, `cva()`, `twMerge()`

It checks Tailwind color utility classes (prefixes like `bg-`, `text-`, `border-`, `ring-`, `divide-`, `outline-`, `shadow-`, `accent-`, `caret-`, `fill-`, `stroke-`, `decoration-`, `placeholder-`) and flags those without a `dark:` counterpart.

## What Passes

```jsx
{/* Passes — dark: variant is paired */}
<div className="bg-white dark:bg-slate-900 text-black dark:text-white">

{/* Passes — semantic tokens handle theming automatically */}
<div className="bg-background text-foreground border-border">

{/* Passes — non-color utilities don't need dark: variants */}
<div className="flex items-center p-4 rounded-lg">
```

## What Fails

```jsx
{/* Fails — hardcoded colors with no dark: counterpart */}
<div className="bg-white text-gray-900 border-gray-200">
```

## shadcn-Aware

The rule **automatically allows all shadcn semantic token classes** because they resolve through CSS custom properties and handle both themes:

`bg-background`, `text-foreground`, `bg-muted`, `text-muted-foreground`, `bg-card`, `bg-primary`, `text-primary-foreground`, `bg-secondary`, `bg-accent`, `bg-destructive`, `text-destructive-foreground`, `border-border`, `ring-ring`, and all sidebar variants.

It also allows special values like `transparent` and `current` (`bg-transparent`, `text-current`, etc.).

## Violation Output

```
7:21  error  Missing dark: variant for color class: 'bg-white'  enforce-dark-mode
  │ <div className="bg-white border border-gray-200 rounded-lg shadow-sm p-6">
  └─ Use 'bg-background' instead — it adapts to light/dark automatically
```

When a semantic token mapping exists, the suggestion includes the specific replacement.

## Skipped Prefixes

Classes with these prefixes are automatically skipped (they already have state context):

- `dark:` — already a dark variant
- `hover:` — interaction state
- `focus:` — focus state
