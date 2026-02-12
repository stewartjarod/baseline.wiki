# MCP Server

Guardrails includes a built-in [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server, allowing AI tools like Cursor, Claude Code, Windsurf, and others to run guardrails checks programmatically.

## Starting the Server

```bash
guardrails mcp --config guardrails.toml
```

The server runs over stdio using line-delimited JSON-RPC.

## Available Tools

The MCP server exposes two tools:

### `guardrails_scan`

Scan files or inline content for rule violations.

**Input parameters:**

| Parameter | Type | Description |
|---|---|---|
| `paths` | string[] | File or directory paths to scan |
| `content` | string | Inline file content to scan (alternative to paths) |
| `filename` | string | Virtual filename for glob matching when using `content` |

**Returns:** JSON with `violations` array and `summary` counts, including fix data when available.

### `guardrails_list_rules`

List all configured rules and their descriptions.

**Input:** No parameters required.

**Returns:** JSON with `rules` array containing `id`, `type`, `severity`, `glob`, and `message` for each configured rule.

## Configuring in AI Editors

### Claude Code

Add to your project's `.claude/settings.json` or global Claude Code settings:

```json
{
  "mcpServers": {
    "guardrails": {
      "command": "guardrails",
      "args": ["mcp", "--config", "guardrails.toml"]
    }
  }
}
```

### Cursor

Add to your `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "guardrails": {
      "command": "guardrails",
      "args": ["mcp", "--config", "guardrails.toml"]
    }
  }
}
```

### Claude Code Hooks

You can also run guardrails as a hook that executes after file writes. See `examples/claude-code-hooks.json` in the repository for an example configuration that automatically checks files after Claude Code modifies them.

## Protocol Details

The server implements MCP protocol version `2024-11-05` with the following methods:

| Method | Description |
|---|---|
| `initialize` | Handshake — returns server info and capabilities |
| `tools/list` | Returns the list of available tools |
| `tools/call` | Executes a tool by name with arguments |
| `notifications/initialized` | Acknowledged silently |
| `notifications/cancelled` | Acknowledged silently |

## Example Interaction

```json
→ {"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
← {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":"2024-11-05","capabilities":{"tools":{}},"serverInfo":{"name":"guardrails","version":"0.1.0"}}}

→ {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"guardrails_scan","arguments":{"content":"import moment from 'moment';","filename":"test.ts"}}}
← {"jsonrpc":"2.0","id":2,"result":{"content":[{"type":"text","text":"{\"violations\":[...],\"summary\":{...}}"}]}}
```
