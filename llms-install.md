# Installing Fulcra in Cline

Fulcra is a hosted MCP server. There is nothing to clone, build or install.

1. Add this entry to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "fulcra": {
      "type": "streamableHttp",
      "url": "https://mcp.fulcradynamics.com/mcp"
    }
  }
}
```

2. The server uses OAuth with dynamic client registration. On first connection, Cline opens a browser window for the user to sign in to Fulcra (a free account works). No API key is needed. Do not ask the user for one.

3. Confirm the connection by calling `get_user_info`.

Fallback, only if remote servers are unavailable: run it locally over stdio with `uvx` (requires uv).

```json
{
  "mcpServers": {
    "fulcra": {
      "command": "uvx",
      "args": ["fulcra-context-mcp@latest"]
    }
  }
}
```
