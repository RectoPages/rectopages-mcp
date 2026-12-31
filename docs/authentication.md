# Authentication

RectoPages MCP separates **public discovery** (no authentication required) from **business-owner operations** (OAuth 2.0 required).

## Public Discovery (`noauth`)

The four public tools (`search_businesses`, `get_business_details`, `get_business_categories`, `get_business_locations`) require **no sign-in**, API key, or bearer token.

## Business Owner Operations (OAuth 2.0)

All 18 business-owner tools require **OAuth 2.0** with **PKCE (`S256`)** and a `Bearer` token in the `Authorization` header.

### Discovery Metadata

RectoPages publishes standard MCP OAuth discovery documents:

- **Protected Resource Metadata (RFC 9728):**
  `https://mcp.rectopages.com/.well-known/oauth-protected-resource`
  - `resource`: `https://mcp.rectopages.com/mcp`
  - `authorization_servers`: `["https://api.rectopages.com"]`
  - `bearer_methods_supported`: `["header"]`
  - `resource_documentation`: `https://www.rectopages.com/help/connect-ai-app`

- **Authorization Server Metadata (RFC 8414):**
  `https://api.rectopages.com/.well-known/oauth-authorization-server`
  - `issuer`: `https://api.rectopages.com`
  - `authorization_endpoint`: `https://api.rectopages.com/oauth/authorize`
  - `token_endpoint`: `https://api.rectopages.com/oauth/token`
  - `registration_endpoint`: `https://api.rectopages.com/oauth/register`
  - `revocation_endpoint`: `https://api.rectopages.com/oauth/revoke`
  - `jwks_uri`: `https://api.rectopages.com/oauth/jwks`
  - `grant_types_supported`: `["authorization_code", "refresh_token"]`
  - `code_challenge_methods_supported`: `["S256"]`
  - `token_endpoint_auth_methods_supported`: `["none"]`
  - `client_id_metadata_document_supported`: `true`

### OAuth Scopes

| Scope | Purpose |
| --- | --- |
| `listings:read` | Read the owner's shared listings, status, and profile completeness. |
| `listings:submit` | Prepare new business listings (`add_business`), claims (`claim_business`), and check submission status (`get_submission_status`). |
| `listings:write` | Propose profile and opening-hours updates (`update_business`, `update_business_hours`, `confirm_business_change`, `get_proposed_changes`). |
| `catalog:write` | Read and manage draft/proposed products and services (`get_business_products`, `get_business_services`, `manage_business_products`, `manage_business_services`). |
| `photos:write` | Suggest or upload business photos (`upload_business_photo`). |
| `websites:write` | Inspect and propose designs for a `name.rectopages.com` business website (`get_my_website`, `propose_website`). |
| `offline_access` | Request a refresh token for persistent sessions. |

### Unauthenticated Response

Calling an owner tool without a valid `Bearer` token returns **HTTP `401`** with a `WWW-Authenticate` header pointing to the protected resource metadata:

```http
HTTP/2 401
WWW-Authenticate: Bearer resource_metadata="https://mcp.rectopages.com/.well-known/oauth-protected-resource/mcp", scope="listings:read"
Content-Type: application/json

{"jsonrpc":"2.0","error":{"code":-32001,"message":"Sign in to RectoPages to use this tool."},"id":11}
```

## Per-Listing Consent & Revocation

- During OAuth sign-in, business owners explicitly tick **which listings** the AI app may access.
- Owners can disconnect any AI app at any time from **Connected Apps** in the [RectoPages Business Portal](https://business.rectopages.com).
- Changing the RectoPages account password immediately revokes all active AI app connections.
