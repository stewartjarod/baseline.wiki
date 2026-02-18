# Baseline Wiki

**Stop AI from undoing your team's decisions.**

Baseline is a fast, Rust-based CI tool that enforces bans, ratchets, and design system rules that ESLint can't express — so Cursor, Copilot, and Claude stop reintroducing the patterns you already migrated away from.

---

## Quick Navigation

### Getting Started
- **[[Getting Started]]** — Install (`npx code-baseline` or `cargo install code-baseline`), initialize, and run your first scan

### Reference
- **[[CLI Reference]]** — All commands, flags, and output formats
- **[[Configuration Reference]]** — Full TOML schema and every config field
- **[[Presets]]** — Built-in rule sets: `shadcn-strict`, `shadcn-migrate`, `dependency-hygiene`, `security`, `nextjs`, `ai-codegen`, `react`, `react-opinions`, `react-19`, `nextjs-best-practices`, `accessibility`, `react-native`

### Rule Types
- **[[Rule Types]]** — Overview of all rule types (9 regex/string + 11 AST)
  - [[banned-import]] — Stop deprecated package imports
  - [[banned-pattern]] — Block unwanted code patterns
  - [[banned-dependency]] — Audit manifest files for banned packages
  - [[required-pattern]] — Enforce that patterns exist in files
  - [[file-presence]] — Enforce project structure
  - [[ratchet]] — Drive incremental refactors with decreasing ceilings
  - [[window-pattern]] — Enforce pattern proximity (two patterns within N lines)
  - [[tailwind-dark-mode]] — Enforce light + dark theme coverage
  - [[tailwind-theme-tokens]] — Ban raw colors, enforce semantic tokens

### Features
- **[[Output Formats]]** — `pretty`, `json`, `compact`, `github`, `sarif`, `markdown`
- **[[Auto-Fix]]** — Automatic fixes with `--fix` and `--dry-run`
- **[[Plugins]]** — Load rules from external TOML files
- **[[Escape Hatches]]** — Suppress violations with inline comments

### Integration
- **[[CI Integration]]** — GitHub Actions, pre-commit hooks, GitLab CI, Bitbucket
- **[[MCP Server]]** — AI tool integration for Cursor, Claude Code, and others
- **[[Git-Aware Scanning]]** — Only scan changed files with `--changed-only`
