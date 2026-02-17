# Getting Started

## Installation

### npm (recommended)

Run instantly with no install:

```bash
npx code-baseline scan
```

Or install globally:

```bash
npm install -g code-baseline
baseline scan
```

### Cargo

```bash
cargo install code-baseline
```

### Build from source

```bash
git clone https://github.com/stewartjarod/baseline.git
cd baseline
cargo build --release
```

The binary will be at `target/release/baseline`.

## Initialize a Config

Run `baseline init` in your project root to generate a starter `baseline.toml`:

```bash
baseline init
```

The `init` command auto-detects your project type and generates a tailored config:

| Detected Setup | How It's Detected | What You Get |
|---|---|---|
| **shadcn + Tailwind** | `components.json` exists | `extends = ["shadcn-strict"]` with dark mode + theme token enforcement |
| **Tailwind only** | `tailwind.config.{js,ts,mjs,cjs}` exists | Inline styles ban, CSS-in-JS ban, competing frameworks ban, commented-out Tailwind rules |
| **Generic JS/TS** | `package.json` exists | Commented examples for banned-pattern, banned-import, banned-dependency |
| **Unknown** | None of the above | Same as Generic |

Override the output path or force-overwrite an existing file:

```bash
baseline init -o my-config.toml --force
```

## Run Your First Scan

```bash
# Scan everything
baseline scan

# Scan specific paths
baseline scan src/ app/

# Use a custom config location
baseline scan -c config/baseline.toml
```

## Scan Only Changed Files

In CI or during development, scan only files that changed since the base branch:

```bash
baseline scan --changed-only
```

This uses git to diff against the base branch (auto-detected in CI, defaults to `main` locally). See [[Git-Aware Scanning]] for details.

## Generate a Ratchet Baseline

If you use `ratchet` rules, generate a baseline count of current occurrences:

```bash
baseline baseline .
```

This writes `.baseline-snapshot.json` with counts per ratchet rule. See [[ratchet]] for the full workflow.

## Next Steps

- **[[Configuration Reference]]** — Understand every field in `baseline.toml`
- **[[Rule Types]]** — Browse all 9 rule types with examples
- **[[CI Integration]]** — Set up baseline in your CI pipeline
- **[[Presets]]** — Use built-in rule sets instead of writing rules from scratch
