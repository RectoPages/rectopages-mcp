# RectoPages MCP

Official developer documentation, integration guides, and server metadata for the **RectoPages Model Context Protocol (MCP)** server.

- **Remote MCP Endpoint:** `https://mcp.rectopages.com/mcp`
- **Transport:** Streamable HTTP (`MCP 2025-03-26`)
- **Website:** [https://www.rectopages.com](https://www.rectopages.com)
- **MCP Overview:** [https://www.rectopages.com/mcp](https://www.rectopages.com/mcp)
- **Business Portal:** [https://business.rectopages.com](https://business.rectopages.com)
- **Help Guide:** [https://www.rectopages.com/help/connect-ai-app](https://www.rectopages.com/help/connect-ai-app)

> **Note:** This repository contains public documentation, configuration examples, and MCP Registry metadata (`server.json`). The production RectoPages MCP server runs on RectoPages' private infrastructure at `https://mcp.rectopages.com/mcp`.

---

## What is RectoPages MCP?

[RectoPages](https://www.rectopages.com) is an India-focused local business directory and digital discovery platform. Through the **Model Context Protocol (MCP)**, AI assistants and agent frameworks can:

1. **Discover local businesses** across India by category, keyword, city, district, or state — **with no sign-in required**.
2. **Assist business owners** (via OAuth 2.0) with checking listing status, measuring profile completeness, proposing updates, managing products and services, suggesting photos, preparing new listings or claims, and designing a RectoPages business website.

## Key Features

- **Zero-Auth Public Discovery:** Search businesses, fetch full listing details, browse official categories, and inspect city/state counts without an account.
- **OAuth 2.0 with PKCE (`S256`):** Secure, scoped authorization (`listings:read`, `listings:submit`, `listings:write`, `catalog:write`, `photos:write`, `websites:write`, `offline_access`) with per-listing consent.
- **Human-in-the-Loop Safety:** AI agents cannot delete listings, transfer ownership, or access passwords, payments, or customer records. Profile edits, new listings, claims, photos, and website designs require explicit owner approval (and staff review for new listings and claims).
- **Streamable HTTP Transport:** Works directly with modern remote MCP clients — no local binary installation required.

## Supported MCP Capabilities

| Capability | Status | Details |
| --- | --- | --- |
| **Transport** | Supported | Streamable HTTP (`POST https://mcp.rectopages.com/mcp`) |
| **Protocol Version** | `2025-03-26` | Standard JSON-RPC 2.0 over HTTP / SSE (`text/event-stream`) |
| **Tools** | 22 Tools | 4 public discovery tools + 18 authenticated business-owner tools |
| **Authentication** | Optional / OAuth 2.0 | `noauth` for public tools; OAuth 2.0 + PKCE (`S256`) for owner tools |
| **Resources / Prompts** | Not exposed | Tool-focused server (`capabilities.tools.listChanged: true`) |

## Quick Connection Instructions

### Claude (Claude Desktop / Claude Web)
1. Open **Settings → Connectors** and add a **custom connector**.
2. Enter the server URL:
   ```
   https://mcp.rectopages.com/mcp
   ```
3. On Team or Enterprise plans, an organization owner must add the connector.

See [docs/claude-desktop.md](docs/claude-desktop.md) for full details.

### ChatGPT
1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), select **+**, and choose **Add custom MCP server**.
2. Enter the server URL:
   ```
   https://mcp.rectopages.com/mcp
   ```

See [docs/chatgpt.md](docs/chatgpt.md) for full details.

### Cursor
Add the remote MCP server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in your project):
```json
{
  "mcpServers": {
    "rectopages": {
      "url": "https://mcp.rectopages.com/mcp"
    }
  }
}
```
See [docs/cursor.md](docs/cursor.md) and [examples/cursor-config.example.json](examples/cursor-config.example.json).

### Custom MCP Clients
Connect any MCP-compatible client using **Streamable HTTP** to `https://mcp.rectopages.com/mcp`. See [docs/installation.md](docs/installation.md) and [docs/api-reference.md](docs/api-reference.md).

---

## Authentication

- **Public Business Discovery:** No authentication required.
- **Business Owner Operations:** Triggered automatically via **OAuth 2.0** when an authenticated tool is called. RectoPages implements RFC 9728 Protected Resource Metadata at `https://mcp.rectopages.com/.well-known/oauth-protected-resource` and OAuth 2.0 Authorization Server Metadata at `https://api.rectopages.com/.well-known/oauth-authorization-server`.

See [docs/authentication.md](docs/authentication.md) for scopes, endpoints, and token revocation.

---

## Available Tools (22 Total)

### 1. Public Business Discovery (No Sign-In Required)

| Tool | Description |
| --- | --- |
| [`search_businesses`](docs/available-tools.md#search_businesses) | Search businesses by category/name query and location (city, district, area, or state). |
| [`get_business_details`](docs/available-tools.md#get_business_details) | Retrieve contact details, address, opening hours, description, and rating for one business. |
| [`get_business_categories`](docs/available-tools.md#get_business_categories) | Look up official RectoPages category names. |
| [`get_business_locations`](docs/available-tools.md#get_business_locations) | Check city/state spellings and business counts across India. |

### 2. Authenticated Business Owner Operations (OAuth 2.0 Required)

| Category | Tools |
| --- | --- |
| **Listing & Insights** | [`get_my_businesses`](docs/available-tools.md#get_my_businesses), [`get_listing_status`](docs/available-tools.md#get_listing_status), [`get_profile_completeness`](docs/available-tools.md#get_profile_completeness), [`suggest_profile_improvements`](docs/available-tools.md#suggest_profile_improvements) |
| **New Listings & Claims** | [`add_business`](docs/available-tools.md#add_business), [`claim_business`](docs/available-tools.md#claim_business), [`get_submission_status`](docs/available-tools.md#get_submission_status) |
| **Profile & Hours Updates** | [`update_business`](docs/available-tools.md#update_business), [`update_business_hours`](docs/available-tools.md#update_business_hours), [`confirm_business_change`](docs/available-tools.md#confirm_business_change), [`get_proposed_changes`](docs/available-tools.md#get_proposed_changes) |
| **Products & Services** | [`get_business_products`](docs/available-tools.md#get_business_products), [`get_business_services`](docs/available-tools.md#get_business_services), [`manage_business_products`](docs/available-tools.md#manage_business_products), [`manage_business_services`](docs/available-tools.md#manage_business_services) |
| **Photos** | [`upload_business_photo`](docs/available-tools.md#upload_business_photo) |
| **Business Website** | [`get_my_website`](docs/available-tools.md#get_my_website), [`propose_website`](docs/available-tools.md#propose_website) |

See [docs/available-tools.md](docs/available-tools.md) for complete input schemas, scopes, example requests, responses, and error handling.

---

## Example Agent Prompts

**Public Discovery:**
- *"Find a restaurant in Kochi on RectoPages."*
- *"What are the opening hours and phone number of Feast - Multicuisine Restaurant on RectoPages?"*
- *"How many businesses in Kerala are on RectoPages?"*

**Business Owner Workflows:**
- *"How complete is my RectoPages listing, and what should I add first?"*
- *"Write a better description for my listing using only the facts already on my profile."*
- *"Change my Sunday hours to 10 am to 2 pm."*
- *"Add a new service called home delivery."*

More examples in [docs/examples.md](docs/examples.md) and [examples/agent-workflows.md](examples/agent-workflows.md).

---

## Documentation Index

- [Introduction](docs/introduction.md)
- [Getting Started](docs/getting-started.md)
- [Installation & Client Setup](docs/installation.md)
- [Claude Desktop Guide](docs/claude-desktop.md)
- [Cursor Guide](docs/cursor.md)
- [ChatGPT Guide](docs/chatgpt.md)
- [Authentication (OAuth 2.0)](docs/authentication.md)
- [Available Tools Reference](docs/available-tools.md)
- [Business Search Guide](docs/business-search.md)
- [Business Management Guide](docs/business-management.md)
- [API & Transport Reference](docs/api-reference.md)
- [Examples](docs/examples.md)
- [Troubleshooting](docs/troubleshooting.md)
- [FAQ](docs/faq.md)

---

## Support & Contact

- **Help Guide:** [https://www.rectopages.com/help/connect-ai-app](https://www.rectopages.com/help/connect-ai-app)
- **Contact & Support:** [https://www.rectopages.com/contact](https://www.rectopages.com/contact)
- **Business Portal:** [https://business.rectopages.com](https://business.rectopages.com)

## Contributing

Contributions to documentation and safe configuration examples are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [SECURITY.md](SECURITY.md) before opening a pull request.

## License

The documentation, examples, and metadata in this repository are licensed under the [MIT License](LICENSE).
