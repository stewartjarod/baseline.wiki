# banned-dependency

Audits package manifest files for banned dependencies. Unlike `banned-import`, this catches packages that are listed in your manifest even if no source file imports them yet.

## Supported Manifests

| File | Sections Checked |
|---|---|
| `package.json` | `dependencies`, `devDependencies`, `peerDependencies`, `optionalDependencies` |
| `Cargo.toml` | `dependencies`, `dev-dependencies`, `build-dependencies` |
| `requirements.txt` | All listed packages |
| `pyproject.toml` | `project.dependencies`, `project.optional-dependencies` |
| `go.mod` | `require` block |

## Configuration

```toml
[[rule]]
id = "no-request"
type = "banned-dependency"
severity = "error"
packages = ["request", "request-promise"]
message = "The 'request' package is deprecated — use 'node-fetch' or 'undici'"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `packages` | **Yes** | Array of package names to ban |
| `manifest` | No | Specific manifest file to check (omit to auto-detect all) |

## Examples

### Ban deprecated HTTP libraries

```toml
[[rule]]
id = "no-request"
type = "banned-dependency"
severity = "error"
packages = ["request", "request-promise", "axios"]
message = "Use the native fetch API or undici"
```

### Ban competing CSS frameworks

```toml
[[rule]]
id = "no-competing-frameworks"
type = "banned-dependency"
severity = "error"
packages = ["bootstrap", "bulma", "@mui/material", "antd"]
message = "Competing CSS framework detected — this project uses Tailwind"
```

### Target a specific manifest

```toml
[[rule]]
id = "no-moment"
type = "banned-dependency"
severity = "error"
packages = ["moment", "moment-timezone"]
manifest = "package.json"
message = "moment.js is deprecated — use date-fns or Temporal API"
```

## Auto-Detection vs Explicit Manifest

By default, `banned-dependency` checks **all recognized manifest files** in the project. Use the `manifest` field to restrict to a specific file:

```toml
# Only check package.json, ignore Cargo.toml etc.
manifest = "package.json"
```

Omit `manifest` to check everything — this is the recommended default.
