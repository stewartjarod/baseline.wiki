# Auto-Fix

Baseline can automatically apply fixes for certain violations using the `--fix` flag.

## Usage

```bash
# Apply fixes directly
baseline scan --fix

# Preview what would change without modifying files
baseline scan --fix --dry-run
```

## How It Works

1. Baseline runs the scan as normal
2. For violations that have fix data (an `old` → `new` text replacement), it collects the fixes
3. With `--fix`, it applies all fixes by replacing the old text with the new text in each file
4. With `--fix --dry-run`, it shows what would change without writing to disk

## Which Rules Support Auto-Fix?

Rules that produce structured fix data:

| Rule Type | Auto-Fix Support |
|---|---|
| [[tailwind-theme-tokens]] | Yes — replaces raw classes with semantic tokens |
| [[tailwind-dark-mode]] | Yes — replaces raw classes with semantic tokens (when mapping exists) |
| [[banned-import]] | No |
| [[banned-pattern]] | No |
| [[banned-dependency]] | No |
| [[required-pattern]] | No |
| [[file-presence]] | No |
| [[ratchet]] | No |
| [[window-pattern]] | No |
| AST rules (`max-component-size`, `no-nested-components`, etc.) | No |

## Dry Run

Always preview with `--dry-run` first:

```bash
baseline scan --fix --dry-run
```

This shows each replacement that would be made:

```
[dry-run] src/components/Card.tsx
  Line 7: bg-white → bg-background
  Line 7: text-gray-900 → text-foreground
  Line 12: border-gray-200 → border-border
```

## Important Notes

- `--dry-run` requires `--fix` — it has no effect on its own
- Fixes are applied per-file — if multiple violations exist in the same file, all are applied in a single pass
- After running `--fix`, re-run a normal scan to verify all violations are resolved
- Some violations may not have fix data even in supported rule types (e.g., if no token mapping exists for a particular raw class)
