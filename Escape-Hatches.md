# Escape Hatches

Sometimes a specific violation is intentional. Baseline supports inline comments to suppress violations on a case-by-case basis.

## Syntax

### Suppress a specific rule on the current line

```js
const color = "bg-red-500"; // baseline:allow-enforce-dark-mode
```

### Suppress all rules on the current line

```js
import moment from 'moment'; // baseline:allow-all
```

### Suppress a specific rule on the next line

```js
// baseline:allow-next-line enforce-dark-mode
<div className="bg-white">
```

## Summary

| Comment | Scope |
|---|---|
| `// baseline:allow-{rule-id}` | Current line, specific rule |
| `// baseline:allow-all` | Current line, all rules |
| `// baseline:allow-next-line {rule-id}` | Next line, specific rule |

## Best Practices

- **Prefer specific rule IDs** over `allow-all` — it documents *why* the exception exists
- **Use sparingly** — if you find yourself suppressing the same rule everywhere, consider adjusting the rule configuration (e.g., `allowed_classes`, `exclude_glob`, or lowering severity)
- **Add context** — include a brief explanation after the suppression comment:

```js
// baseline:allow-next-line enforce-dark-mode — status indicator, intentionally unthemed
<span className="bg-green-500 rounded-full w-2 h-2" />
```

## Language Support

The escape hatch comments work in any language that uses `//` comments:

- JavaScript / TypeScript
- JSX / TSX
- Rust
- Go
- C / C++

For HTML, use HTML comments:

```html
<!-- baseline:allow-enforce-dark-mode -->
<div class="bg-white">
```
