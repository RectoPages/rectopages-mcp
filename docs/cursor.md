# Using RectoPages MCP with Cursor

Cursor supports remote MCP servers over **Streamable HTTP** directly via `mcp.json`.

## Configuration

Add the following to your global Cursor config (`~/.cursor/mcp.json`) or your project's `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rectopages": {
      "url": "https://mcp.rectopages.com/mcp"
    }
  }
}
```

A ready-to-copy example is available at [examples/cursor-config.example.json](../examples/cursor-config.example.json).

## Steps in Cursor

1. Open **Cursor Settings → Tools & MCP** (or edit `~/.cursor/mcp.json` directly).
2. Add the `rectopages` server entry above.
3. Verify that `rectopages` shows a green/active status and lists the 22 available tools.
4. If you call a business-owner tool (such as `get_my_businesses`), Cursor will initiate the OAuth 2.0 login flow in your browser.

## Example Prompts in Cursor Chat

- *"Use RectoPages to look up the official category name for dental clinics and search for them in Kochi."*
- *"Check the profile completeness of my RectoPages listing and suggest improvements."*
