# CI Integration

Guardrails is designed for CI-first enforcement. It provides multiple integration options.

---

## GitHub Actions

### Using the Composite Action

The simplest setup — uses the provided `action.yml`:

```yaml
jobs:
  guardrails:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: stewartjarod/guardrails@main
        with:
          config: guardrails.toml
          paths: .
          changed-only: auto      # Enables --changed-only on PRs
          fail-on-warning: false
```

#### Action Inputs

| Input | Default | Description |
|---|---|---|
| `config` | `guardrails.toml` | Path to config file |
| `paths` | `.` | Paths to scan (space-separated) |
| `changed-only` | `auto` | `"auto"` enables on PRs, `"true"` / `"false"` to force |
| `base` | — | Base ref for diff (auto-detected from `GITHUB_BASE_REF`) |
| `fail-on-warning` | `false` | Fail the check if warnings are found |
| `version` | `latest` | Version of guardrails to install |

#### Action Outputs

| Output | Description |
|---|---|
| `errors` | Number of errors found |
| `exit-code` | Exit code (0 = clean, 1 = violations) |

### Manual Workflow Setup

For more control, install and run guardrails directly:

```yaml
jobs:
  guardrails:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for --changed-only

      - name: Install Rust
        uses: dtolnay/rust-toolchain@stable

      - name: Install guardrails
        run: cargo install guardrails

      - name: Run guardrails
        run: guardrails scan --format github --changed-only
```

The `--format github` flag produces annotations that appear inline on PR diffs:

```
::error file=src/utils/helpers.ts,line=1,title=no-moment::moment.js is deprecated — use date-fns
::warning file=src/BadCard.tsx,line=7,col=21,title=enforce-dark-mode::Missing dark: variant
```

### SARIF for Code Scanning

Upload results to GitHub Code Scanning for a richer experience:

```yaml
      - name: Run guardrails (SARIF)
        run: guardrails scan --format sarif > results.sarif
        continue-on-error: true

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: results.sarif
```

---

## Pre-commit Hook

### Using pre-commit framework

Add to your `.pre-commit-config.yaml`:

```yaml
repos:
  - repo: https://github.com/stewartjarod/guardrails
    rev: main
    hooks:
      - id: guardrails
```

This runs guardrails on staged JS/TS/HTML/JSON files with `--format compact`.

### Manual git hook

Create `.git/hooks/pre-commit`:

```bash
#!/bin/sh
guardrails scan --format compact
```

```bash
chmod +x .git/hooks/pre-commit
```

---

## GitLab CI

```yaml
guardrails:
  stage: test
  script:
    - cargo install guardrails
    - guardrails scan --format compact --changed-only
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

Guardrails auto-detects the base ref from `CI_MERGE_REQUEST_TARGET_BRANCH_NAME`.

---

## Bitbucket Pipelines

```yaml
pipelines:
  pull-requests:
    '**':
      - step:
          name: Guardrails
          script:
            - cargo install guardrails
            - guardrails scan --format compact --changed-only
```

Guardrails auto-detects the base ref from `BITBUCKET_PR_DESTINATION_BRANCH`.

---

## CI Environment Auto-Detection

When `--changed-only` is used without `--base`, guardrails auto-detects the base ref from CI environment variables:

| CI Provider | Environment Variable |
|---|---|
| GitHub Actions | `GITHUB_BASE_REF` |
| GitLab CI | `CI_MERGE_REQUEST_TARGET_BRANCH_NAME` |
| Bitbucket Pipelines | `BITBUCKET_PR_DESTINATION_BRANCH` |
| Fallback | `main` |

If the ref can't be found locally, guardrails attempts a shallow fetch (`git fetch --depth=1 origin <ref>`) before failing.
