# Output Formats

Guardrails supports 6 output formats, selected with `-f` or `--format`:

```bash
guardrails scan -f json
```

---

## `pretty` (default)

Human-readable terminal output with ANSI colors, source context, and suggestions.

```
src/utils/helpers.ts
  1:0     error  no-moment                 moment.js is deprecated — use date-fns or Temporal API
           │ import moment from 'moment';
           └─ import { format } from 'date-fns'

src/components/BadCard.tsx
  7:21    error  enforce-dark-mode         Missing dark: variant for color class: 'bg-white'
           │ <div className="bg-white border border-gray-200 rounded-lg shadow-sm p-6">
           └─ Use 'bg-background' instead — it adapts to light/dark automatically

2 errors
  Scanned 14 files with 8 rules.
```

Ratchet rules show progress:

```
ratchet  ratchet-legacy-fetch  42 / 47 (5 remaining)
```

---

## `json`

Machine-readable JSON for tooling integration.

```bash
guardrails scan -f json
```

```json
{
  "violations": [
    {
      "rule_id": "no-moment",
      "severity": "error",
      "file": "src/utils/helpers.ts",
      "line": 1,
      "column": 0,
      "message": "moment.js is deprecated — use date-fns or Temporal API",
      "suggest": "import { format } from 'date-fns'"
    }
  ],
  "summary": {
    "total": 1,
    "errors": 1,
    "warnings": 0,
    "files_scanned": 14
  }
}
```

---

## `compact`

One violation per line, grep-friendly. Violations go to stdout, summary to stderr.

```bash
guardrails scan -f compact
```

```
src/utils/helpers.ts:1:0 error [no-moment] moment.js is deprecated — use date-fns or Temporal API
src/components/BadCard.tsx:7:21 error [enforce-dark-mode] Missing dark: variant for color class: 'bg-white'
```

Useful for piping to other tools:

```bash
guardrails scan -f compact | grep "error" | wc -l
```

---

## `github`

GitHub Actions workflow annotation format. Violations appear as inline annotations directly on PR diffs.

```bash
guardrails scan -f github
```

```
::error file=src/utils/helpers.ts,line=1,title=no-moment::moment.js is deprecated — use date-fns
::warning file=src/components/BadCard.tsx,line=7,col=21,title=enforce-dark-mode::Missing dark: variant for color class: 'bg-white'
```

See [[CI Integration]] for the full GitHub Actions setup.

---

## `sarif`

[SARIF v2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html) format for GitHub Code Scanning integration. Includes fix information when available.

```bash
guardrails scan -f sarif > results.sarif
```

Upload to GitHub Code Scanning:

```yaml
- name: Upload SARIF
  uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: results.sarif
```

This enables violations to appear in the **Security > Code scanning alerts** tab.

---

## `markdown`

Markdown tables for PR summaries and `$GITHUB_STEP_SUMMARY`. Groups violations by severity, then by file.

```bash
guardrails scan -f markdown
```

```markdown
## Guardrails Report

**2 errors, 1 warning** (14 files scanned, 8 rules loaded)

### Errors

**`src/utils/helpers.ts`**

| Line | Rule | Message | Suggestion |
|---|---|---|---|
| 1 | `no-moment` | moment.js is deprecated — use date-fns or Temporal API | import { format } from 'date-fns' |

### Warnings

**`src/components/Card.tsx`**

| Line | Rule | Message | Suggestion |
|---|---|---|---|
| 7 | `theme-tokens` | Use shadcn semantic token instead of raw color | Use bg-background instead |

### Ratchet Rules

| Rule | Status | Count |
|---|---|---|
| `legacy-api` | PASS | 3 / 5 |
| `old-pattern` | OVER | 10 / 5 |
```

When used with `--changed-only`, the report header shows the diff context:

```markdown
Scanned 3 changed files against `main`
```

Write to GitHub Actions step summary:

```yaml
- name: Guardrails
  run: guardrails scan -f markdown >> $GITHUB_STEP_SUMMARY
```

---

## Choosing a Format

| Use Case | Format |
|---|---|
| Local development | `pretty` |
| Scripting / piping | `compact` |
| CI tooling integration | `json` |
| GitHub Actions inline annotations | `github` |
| GitHub Actions step summary | `markdown` |
| GitHub Code Scanning | `sarif` |
