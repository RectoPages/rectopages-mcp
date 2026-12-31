# API & Transport Reference

## MCP Endpoint

- **URL:** `https://mcp.rectopages.com/mcp`
- **Transport:** Streamable HTTP (`POST` JSON-RPC 2.0)
- **Protocol Version:** `2025-03-26`
- **Required Headers:**
  - `Content-Type: application/json`
  - `Accept: application/json, text/event-stream`
  - `Authorization: Bearer <token>` *(required only for authenticated owner tools)*

> **Note:** `https://www.rectopages.com/mcp` is the public web information page (`GET`/`HEAD` only). Always point MCP clients to `https://mcp.rectopages.com/mcp`.

## JSON-RPC Lifecycle

### 1. `initialize`

Request:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-03-26",
    "capabilities": {},
    "clientInfo": {
      "name": "example-client",
      "version": "1.0.0"
    }
  }
}
```

Response (`text/event-stream`):
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-03-26",
    "capabilities": {
      "tools": {
        "listChanged": true
      }
    },
    "serverInfo": {
      "name": "rectopages",
      "title": "RectoPages",
      "version": "1.0.0",
      "websiteUrl": "https://www.rectopages.com"
    }
  }
}
```

### 2. `tools/list`

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": {}
}
```

### 3. `tools/call`

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "search_businesses",
    "arguments": {
      "query": "restaurant",
      "location": "Kochi",
      "page": 1
    }
  }
}
```

## OAuth 2.0 Endpoints

- **Protected Resource Metadata:** `GET https://mcp.rectopages.com/.well-known/oauth-protected-resource`
- **Authorization Server Metadata:** `GET https://api.rectopages.com/.well-known/oauth-authorization-server`
- **Authorization Endpoint:** `https://api.rectopages.com/oauth/authorize`
- **Token Endpoint:** `https://api.rectopages.com/oauth/token`
- **Dynamic Client Registration:** `https://api.rectopages.com/oauth/register`
- **Token Revocation:** `https://api.rectopages.com/oauth/revoke`
- **JWKS:** `https://api.rectopages.com/oauth/jwks`

## Error Handling & Rate Limiting

- **Input validation errors:** Returned as MCP tool results with `"isError": true` and a descriptive message (e.g., `Input validation error: Invalid arguments for tool search_businesses: page: Too big: expected number to be <=5`).
- **Authentication required:** HTTP `401` with `WWW-Authenticate: Bearer resource_metadata="https://mcp.rectopages.com/.well-known/oauth-protected-resource/mcp", scope="..."` and JSON-RPC error code `-32001`.
- **Rate limiting:** RectoPages enforces per-user/per-IP rate limits on `https://mcp.rectopages.com/mcp` to keep responses fast for all users.
