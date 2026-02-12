# Git-Aware Scanning

Guardrails can scan only files that changed relative to a base branch, making CI runs faster and output more relevant.

## Usage

```bash
# Auto-detect base branch
guardrails scan --changed-only

# Specify base branch explicitly
guardrails scan --changed-only --base develop
```

## How It Works

1. Guardrails runs `git diff --diff-filter=ACMR base...HEAD` to find changed files
2. Only files that were Added, Copied, Modified, or Renamed are included
3. The scan runs only on those files, applying all configured rules
4. Deleted files are excluded

## Base Ref Resolution

When `--base` is not specified, guardrails attempts to detect the base ref automatically:

| Source | Environment Variable | Priority |
|---|---|---|
| GitHub Actions | `GITHUB_BASE_REF` | 1st |
| GitLab CI | `CI_MERGE_REQUEST_TARGET_BRANCH_NAME` | 2nd |
| Bitbucket Pipelines | `BITBUCKET_PR_DESTINATION_BRANCH` | 3rd |
| Fallback | — | Defaults to `main` |

## Ref Resolution Fallbacks

If the base ref can't be found locally (common in CI with shallow clones), guardrails:

1. Tries the ref as-is (e.g., `main`)
2. Tries with `origin/` prefix (e.g., `origin/main`)
3. Attempts a shallow fetch: `git fetch --depth=1 origin <ref>`
4. Retries after fetch
5. Fails with a clear error if the ref still can't be found

## CI Setup Notes

### GitHub Actions

For `--changed-only` to work, you need history beyond a single commit:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0  # Full history for accurate diffs
```

Or fetch just enough:

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 50  # Last 50 commits usually enough
```

The provided GitHub Action (`action.yml`) handles this automatically when `changed-only` is set to `"auto"` — it enables `--changed-only` only on pull request events where `GITHUB_BASE_REF` is available.

### GitLab CI

GitLab CI sets `CI_MERGE_REQUEST_TARGET_BRANCH_NAME` automatically on merge request pipelines. Ensure your pipeline uses:

```yaml
rules:
  - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

## Local Development

Use `--changed-only` locally to only check your uncommitted/unpushed changes:

```bash
# Check files changed since main
guardrails scan --changed-only

# Check files changed since a feature branch
guardrails scan --changed-only --base feature/auth
```
