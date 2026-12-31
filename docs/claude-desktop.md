# Using RectoPages MCP with Claude Desktop & Claude Web

RectoPages officially supports Claude via **Custom Connectors** using the remote Streamable HTTP endpoint.

## Recommended Setup (Custom Connector UI)

1. Open **Claude** (Desktop app or [claude.ai](https://claude.ai)).
2. Go to **Settings → Connectors**.
3. Click **Add custom connector**.
4. Enter the RectoPages MCP server URL:
   ```text
   https://mcp.rectopages.com/mcp
   ```
5. Save the connector.

> **Team & Enterprise Plans:** An organization owner must add the custom connector before team members can enable it.

## Optional: `claude_desktop_config.json` (Stdio Bridge)

If your Claude Desktop version does not show **Settings → Connectors** or you prefer file-based configuration, you can use `mcp-remote` in `claude_desktop_config.json`.

See [examples/claude-config.example.json](../examples/claude-config.example.json):

```json
{
  "mcpServers": {
    "rectopages": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.rectopages.com/mcp"
      ]
    }
  }
}
```

Configuration file locations:
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Restart Claude Desktop after saving the file.

## Testing the Connection

Ask Claude:
- *"Find a restaurant in Kochi on RectoPages."*
- *"How many businesses in Kerala are on RectoPages?"*

To use business-owner tools, ask *"List my businesses on RectoPages"* and complete the OAuth 2.0 sign-in prompt.
