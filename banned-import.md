# banned-import

Detects and bans import statements across multiple languages.

## Supported Syntax

| Language | Syntax |
|---|---|
| JavaScript/TypeScript (ES6) | `import x from 'pkg'` |
| JavaScript/TypeScript (CommonJS) | `const x = require('pkg')` |
| Python | `import pkg` / `from pkg import x` |
| Rust | `use pkg::item` |

## Configuration

```toml
[[rule]]
id = "no-moment"
type = "banned-import"
severity = "error"
packages = ["moment", "moment-timezone"]
message = "moment.js is deprecated — use date-fns or Temporal API"
suggest = "import { format } from 'date-fns'"
```

### Fields

| Field | Required | Description |
|---|---|---|
| `packages` | **Yes** | Array of package names to ban |
| `glob` | No | Narrow which files to check |
| `exclude_glob` | No | Skip specific paths |
| `file_contains` | No | Only check files containing this string |
| `file_not_contains` | No | Only check files NOT containing this string |

## Examples

### Ban deprecated testing libraries

```toml
[[rule]]
id = "no-enzyme"
type = "banned-import"
severity = "error"
packages = ["enzyme", "enzyme-adapter-react-16", "enzyme-adapter-react-17"]
message = "Enzyme is deprecated — use @testing-library/react"
suggest = "import { render, screen } from '@testing-library/react'"
```

### Ban CSS-in-JS in a Tailwind project

```toml
[[rule]]
id = "no-css-in-js"
type = "banned-import"
severity = "error"
packages = ["styled-components", "@emotion/styled", "@emotion/css", "@emotion/react"]
message = "CSS-in-JS libraries conflict with Tailwind — use utility classes instead"
```

### Ban Radix primitives outside UI library

```toml
[[rule]]
id = "no-radix-direct"
type = "banned-import"
severity = "error"
packages = ["@radix-ui/react-dialog", "@radix-ui/react-popover"]
exclude_glob = ["**/components/ui/**"]
message = "Import shadcn wrappers, not Radix directly"
```

### Context-aware: only ban in server components

```toml
[[rule]]
id = "no-react-query-in-server"
type = "banned-import"
severity = "error"
packages = ["@tanstack/react-query"]
glob = "src/**/*.ts"
file_not_contains = "'use client'"
message = "React Query is client-only — this appears to be a server component"
```

## What It Catches

```js
import moment from 'moment';           // ES6 default import
import { format } from 'moment';       // ES6 named import
const moment = require('moment');       // CommonJS require
```

```python
import moment                           # Python import
from moment import format               # Python from-import
```

```rust
use moment::format;                     // Rust use
```
