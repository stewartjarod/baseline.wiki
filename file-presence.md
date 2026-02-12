# file-presence

Enforces project-level structure by requiring files to exist or forbidding files that shouldn't be committed.

Unlike other rules that scan file contents, `file-presence` operates at the project level — it checks whether specific files exist in the project root.

## Configuration

```toml
[[rule]]
id = "project-hygiene"
type = "file-presence"
severity = "error"
required_files = ["README.md", "LICENSE", ".github/workflows/ci.yml"]
forbidden_files = [".env", ".env.local"]
message = ".env files should not be committed — use .env.example"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `required_files` | No* | Array of file paths that must exist |
| `forbidden_files` | No* | Array of file paths that must NOT exist |

*At least one of `required_files` or `forbidden_files` must be provided.

## Examples

### Require documentation files

```toml
[[rule]]
id = "has-docs"
type = "file-presence"
severity = "warning"
required_files = ["README.md", "LICENSE", "CONTRIBUTING.md"]
message = "Projects must have standard documentation files"
```

### Forbid secret files

```toml
[[rule]]
id = "no-secrets"
type = "file-presence"
severity = "error"
forbidden_files = [".env", ".env.local", ".env.production", "credentials.json"]
message = "Secret files must not be committed — add them to .gitignore"
```

### Combined: require example, forbid real secrets

```toml
[[rule]]
id = "env-hygiene"
type = "file-presence"
severity = "error"
required_files = [".env.example"]
forbidden_files = [".env", ".env.local"]
message = "Commit .env.example but not actual .env files"
```
