# Presets

Presets are curated sets of rules you can load with a single line. Use `extends` in the `[baseline]` section:

```toml
[baseline]
extends = ["shadcn-strict"]
```

You can combine multiple presets:

```toml
extends = ["shadcn-migrate", "dependency-hygiene"]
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

### `dependency-hygiene`

Bans deprecated packages that AI coding tools frequently reintroduce. (Alias: `ai-safety` for backward compatibility.)

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `no-moment` | [[banned-dependency]] | error | moment, moment-timezone banned |
| `no-lodash` | [[banned-dependency]] | error | lodash banned (use native JS) |
| `no-deprecated-request` | [[banned-dependency]] | error | request, request-promise banned |

### `security`

Catches common security anti-patterns: hardcoded secrets, XSS vectors, insecure URLs, and committed env files.

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `no-env-files` | [[file-presence]] | error | `.env`, `.env.local`, `.env.development`, `.env.production`, `.env.staging` forbidden |
| `no-hardcoded-secrets` | [[banned-pattern]] | error | Regex detects `api_key`, `password`, `secret_key`, etc. assigned to string literals (8+ chars) |
| `no-eval` | [[banned-pattern]] | error | `eval()` banned |
| `no-dangerous-html` | [[banned-pattern]] | error | `dangerouslySetInnerHTML` banned |
| `no-innerhtml` | [[banned-pattern]] | error | `.innerHTML =` / `.innerHTML +=` banned |
| `no-console-log` | [[banned-pattern]] | warning | `console.log()` / `console.debug()` banned (excludes test files) |
| `no-document-write` | [[banned-pattern]] | error | `document.write()` banned |
| `no-postmessage-wildcard` | [[banned-pattern]] | error | `postMessage(…, '*')` banned — specify target origin |
| `no-outerhtml` | [[banned-pattern]] | error | `.outerHTML =` / `.outerHTML +=` banned |
| `no-http-links` | [[banned-pattern]] | warning | Insecure `http://` URLs in string literals banned (excludes test files) |

### `nextjs`

App Router best practices. Catches patterns that break or degrade Next.js applications.

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `use-next-image` | [[banned-pattern]] | warning | `<img` in JSX — use `next/image` for automatic optimization |
| `no-next-head` | [[banned-import]] | error | `next/head` banned in `app/**` — use the Metadata API |
| `no-private-env-client` | [[banned-pattern]] | error | Private `process.env.*` vars in `'use client'` files (only `NEXT_PUBLIC_*` works client-side). Uses `skip_strings` to ignore matches inside string literals. |
| `require-use-client-for-hooks` | [[required-pattern]] | error | Files in `app/**` using React hooks must include `'use client'` directive |
| `use-next-link` | [[banned-pattern]] | warning | `<a href="/"` in JSX — use `next/link` for client-side navigation |
| `no-next-router-in-app` | [[banned-import]] | error | `next/router` banned in `app/**` — use `next/navigation` |
| `no-sync-scripts` | [[banned-pattern]] | warning | `<script` in JSX — use `next/script` for optimized loading |
| `no-link-fonts` | [[banned-pattern]] | warning | Google Fonts `<link>` tags — use `next/font` for zero layout shift |

### `ai-codegen`

Guards against common AI code generation mistakes: placeholder text, weak types, debug leftovers, and suppression comments.

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `no-placeholder-text` | [[banned-pattern]] | warning | `lorem ipsum` detected (case-insensitive) |
| `no-unresolved-todos` | [[banned-pattern]] | warning | `TODO`, `FIXME`, `HACK`, `XXX` in comments |
| `no-type-any` | [[banned-pattern]] | error | `: any`, `<any>`, `, any` type annotations banned (excludes `.d.ts`) |
| `no-empty-catch` | [[banned-pattern]] | error | Empty `catch (e) {}` blocks banned |
| `no-console-log` | [[banned-pattern]] | warning | `console.log()` / `console.debug()` banned (excludes test files) |
| `no-ts-ignore` | [[banned-pattern]] | error | `@ts-ignore` banned — use `@ts-expect-error` |
| `no-as-any` | [[banned-pattern]] | error | `as any` type assertion banned |
| `no-eslint-disable` | [[banned-pattern]] | warning | `eslint-disable` comments banned |
| `no-ts-nocheck` | [[banned-pattern]] | error | `@ts-nocheck` banned — fix type errors instead |
| `no-var` | [[banned-pattern]] | error | `var` declarations banned — use `let` / `const` (excludes `.d.ts`) |
| `no-require-in-ts` | [[banned-pattern]] | warning | `require()` in TypeScript — use ES module `import` |
| `no-non-null-assertion` | [[banned-pattern]] | warning | Non-null assertion `!.` / `![` banned — use optional chaining or null checks |

### `react`

18 correctness rules that prevent bugs, crashes, and SSR failures in React applications. Uses AST analysis for component-aware detection.

Key rules include: `no-array-index-key`, `no-conditional-render-zero`, `no-nested-component-def`, `no-dangerous-html`, `no-derived-state-effect` (AST), `no-fetch-in-effect`, `no-lazy-state-init`, `no-object-dep-array` (AST), `no-default-object-prop`, `no-unsafe-createcontext-default`, `no-usestate-browser-api`, `no-clone-element`, `no-react-children-api`, `no-direct-document-query`, `max-component-size` (AST), `prefer-use-reducer` (AST), `no-cascading-set-state` (AST), `no-new-function`.

### `react-opinions`

12 style, performance, and bundle size rules. These are valuable but opinionated — separate from correctness rules so teams can opt in independently.

Key rules include: `no-full-lodash-import`, `no-moment`, `no-moment-dep`, `no-transition-all`, `no-layout-animation`, `no-sequential-await`, `no-regexp-in-render` (AST), `no-lucide-barrel`, `no-mui-barrel`, `no-mui-icons-barrel`, `no-react-icons-barrel`, `no-date-fns-barrel`.

### `react-19`

2 rules for React 19-specific patterns. Only use this preset if your project is on React 19+.

| Rule ID | Type | Severity | Description |
|---|---|---|---|
| `no-forwardref` | [[banned-pattern]] | warning | `forwardRef` deprecated in React 19 — use ref prop directly |
| `no-use-context` | [[banned-pattern]] | warning | `useContext` deprecated in React 19 — use `use()` |

### `nextjs-best-practices`

21 rules covering images, routing, scripts/fonts, server/client boundaries, SEO metadata, server actions (auth + validation), hydration, component size, and nested components.

### `accessibility`

9 rules using AST analysis for accurate accessibility checks. Flags interactive elements missing ARIA roles, focus indicators removed without alternatives, and common a11y anti-patterns.

Key rules include: `no-div-click-handler` (AST), `no-span-click-handler` (AST), `no-outline-none` (AST), `require-img-alt` (AST), `no-user-scalable-no`, `no-unrestricted-autofocus`, `no-transition-all`, `no-hardcoded-date-format`, `no-onclick-navigation`.

### `react-native`

13 rules for React Native projects. Bans deprecated components (Touchable*), legacy shadows, and common performance anti-patterns.

---

## Overriding Preset Rules

Any `[[rule]]` in your config with the same `id` as a preset rule **replaces it entirely**:

```toml
[baseline]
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
[baseline]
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

## Scoped Presets (Monorepos)

In a monorepo with multiple apps, you can apply different presets to different directories using `[[baseline.scoped]]`. Each entry takes a `preset` name (or array of names) and a `path` to scope it to:

```toml
[baseline]
extends = ["react", "security"]   # applied globally

[[baseline.scoped]]
preset = ["nextjs", "shadcn-strict"]
path = "apps/web"

[[baseline.scoped]]
preset = "react-native"
path = "apps/mobile"
```

The `preset` field accepts either a single string or an array of strings, so these are equivalent:

```toml
# single preset
preset = "nextjs"

# multiple presets in one entry
preset = ["nextjs", "shadcn-strict"]
```

### How it works

- Each scoped preset's rule globs are automatically prefixed with the `path`. For example, a rule matching `**/*.tsx` in the `nextjs` preset becomes `apps/web/*.tsx` when scoped to `apps/web`.
- Rules with no glob get a catch-all `{path}/**` glob so they only match files under that directory.
- `exclude_glob`, `required_files`, and `forbidden_files` are also prefixed with the scoped path.
- User-defined `[[rule]]` entries with the same `id` as a scoped preset rule will override it, just like with global presets.

### When to use scoped vs global presets

| Scenario | Use |
|---|---|
| Rule applies everywhere | `extends = ["preset"]` |
| Rule applies to one app in a monorepo | `[[baseline.scoped]]` |
| Same preset globally + scoped | Don't put it in both — use `[[baseline.scoped]]` only for the directory that needs it |
