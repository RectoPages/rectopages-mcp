# Installation & Remote Connection

RectoPages MCP is a **remote MCP server** using the **Streamable HTTP** transport. You do not need to clone a repository, install npm/Python packages, or run a local process unless your client only supports stdio-based MCP servers.

## Server Connection Details

| Property | Value |
| --- | --- |
| **MCP Endpoint URL** | `https://mcp.rectopages.com/mcp` |
| **Transport** | Streamable HTTP |
| **Protocol Version** | `2025-03-26` |
| **Public Auth** | None (`noauth`) |
| **Owner Auth** | OAuth 2.0 Authorization Code + PKCE (`S256`) |
| **Protected Resource Metadata** | `https://mcp.rectopages.com/.well-known/oauth-protected-resource` |

## Client-Specific Guides

- [Claude Desktop & Claude Web](claude-desktop.md)
- [Cursor](cursor.md)
- [ChatGPT](chatgpt.md)

## Connecting a Custom MCP Client

Any client or SDK that supports **Streamable HTTP** (such as the official `@modelcontextprotocol/sdk` for TypeScript or `mcp` for Python) can connect directly to `https://mcp.rectopages.com/mcp`.

### TypeScript (`@modelcontextprotocol/sdk`)

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(
  new URL("https://mcp.rectopages.com/mcp")
);

const client = new Client(
  { name: "my-rectopages-client", version: "1.0.0" },
  { capabilities: {} }
);

await client.connect(transport);
const tools = await client.listTools();
console.log(tools.tools.map((t) => t.name));
```

### Python (`mcp` SDK)

```python
import asyncio
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    async with streamablehttp_client("https://mcp.rectopages.com/mcp") as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            print([t.name for t in tools.tools])

asyncio.run(main())
```

### Bridging for Stdio-Only Clients

If you use an older MCP client that only supports local `stdio` servers and does not support remote Streamable HTTP URLs natively, you can bridge to `https://mcp.rectopages.com/mcp` using `mcp-remote`:

```json
{
  "mcpServers": {
    "rectopages": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.rectopages.com/mcp"]
    }
  }
}
```
