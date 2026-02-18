# Rule Types

Baseline ships with 9 regex/string rule types and 11 AST rule types covering imports, patterns, dependencies, file structure, incremental migration, design system enforcement, React correctness, and accessibility.

### Regex/String Rule Types

| Rule Type | Purpose | Scans |
|---|---|---|
| [[banned-import]] | Stop deprecated package imports | Source files |
| [[banned-pattern]] | Block unwanted code patterns | Source files |
| [[required-pattern]] | Enforce that patterns exist in files | Source files |
| [[banned-dependency]] | Audit manifests for banned packages | `package.json`, `Cargo.toml`, `requirements.txt`, `pyproject.toml`, `go.mod` |
| [[file-presence]] | Enforce project structure | Project root |
| [[ratchet]] | Drive incremental refactors | Source files (cross-file counting) |
| [[window-pattern]] | Enforce pattern proximity | Source files |
| [[tailwind-dark-mode]] | Enforce dark mode variant coverage | JSX/TSX/HTML |
| [[tailwind-theme-tokens]] | Ban raw colors, enforce semantic tokens | JSX/TSX/HTML |

### AST Rule Types (tree-sitter)

These rules use tree-sitter for AST-aware analysis of React/TypeScript files (`*.tsx`, `*.jsx`, `*.ts`, `*.js`). They understand component boundaries, hook scopes, and JSX attributes.

| Rule Type | Purpose |
|---|---|
| `max-component-size` | Flag components exceeding a line count threshold |
| `no-nested-components` | Detect component definitions inside other components |
| `prefer-use-reducer` | Flag components with too many `useState` calls |
| `no-cascading-set-state` | Flag `useEffect` callbacks with too many `set*` calls |
| `require-img-alt` | Require `alt` attributes on `<img>` elements |
| `no-outline-none` | Flag `outline-none` without companion `focus-visible:ring*` class |
| `no-div-click-handler` | Flag `<div onClick>` without `role` attribute |
| `no-span-click-handler` | Flag `<span onClick>` without `role` attribute |
| `no-derived-state-effect` | Flag `useEffect` that only calls `set*()` (derived state) |
| `no-regexp-in-render` | Flag `new RegExp()` inside component render bodies |
| `no-object-dep-array` | Flag object/array literals in hook dependency arrays |

---

## Choosing the Right Rule Type

**"I want to ban an import"** → [[banned-import]]
Catches `import`, `require`, `from ... import`, and `use` statements.

**"I want to ban a code pattern"** → [[banned-pattern]]
Matches literal strings or regex in source files.

**"I want to require a pattern exists"** → [[required-pattern]]
Fails if matching files don't contain the pattern.

**"I want to ban a dependency in package.json"** → [[banned-dependency]]
Parses manifest files — catches packages even if no source file imports them yet.

**"I want to enforce project structure"** → [[file-presence]]
Require `README.md`, `LICENSE`, etc. Forbid `.env` files.

**"I want to migrate 200 legacy calls to 0"** → [[ratchet]]
Count-based enforcement with a ceiling that only goes down.

**"I want two patterns to appear near each other"** → [[window-pattern]]
E.g., "every DELETE query must have organizationId within 80 lines."

**"I want Tailwind classes to have dark: variants"** → [[tailwind-dark-mode]]
Flags color classes missing `dark:` counterparts.

**"I want to ban raw Tailwind colors"** → [[tailwind-theme-tokens]]
Enforces shadcn semantic tokens like `bg-background` over `bg-white`.
