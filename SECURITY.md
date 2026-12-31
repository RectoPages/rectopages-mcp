# Security Policy

## Scope

This repository (`rectopages-mcp`) contains **public developer documentation, configuration examples, and MCP server metadata** for the RectoPages Model Context Protocol (MCP) server.

The production RectoPages MCP server (`https://mcp.rectopages.com/mcp`) and backend infrastructure are operated privately by RectoPages and are not hosted in this repository.

## Built-In Safeguards of RectoPages MCP

- **Public vs. Authenticated Separation:** Public discovery tools (`search_businesses`, `get_business_details`, `get_business_categories`, `get_business_locations`) require no authentication and return only public listing data.
- **OAuth 2.0 with PKCE (`S256`):** Owner tools require OAuth 2.0 authorization via `https://api.rectopages.com`. Users explicitly select which business listings to share with the connected AI app.
- **Human-in-the-Loop Approvals:** AI apps cannot directly delete listings, change ownership, or access passwords, payment details, or customer records. Profile edits, new listings, claims, photos, and website designs require owner approval (and staff review for new listings/claims).
- **Revocation:** Business owners can revoke any connected AI app immediately from **Connected Apps** in the [RectoPages Business Portal](https://business.rectopages.com) or by changing their account password.

## Reporting a Vulnerability

If you discover a security vulnerability in the RectoPages MCP server, OAuth flow, or documentation:

1. **Do not** open a public GitHub issue with sensitive details or proof-of-concept exploits.
2. Report the issue privately through [https://www.rectopages.com/contact](https://www.rectopages.com/contact) or via RectoPages support channels listed on [https://www.rectopages.com/help/connect-ai-app](https://www.rectopages.com/help/connect-ai-app).
3. Include a clear description of the issue, steps to reproduce, and potential impact.

We will acknowledge receipt and investigate promptly.

## Repository Hygiene

Contributors must never commit API tokens, OAuth credentials, `.env` files, private logs, or internal infrastructure details to this repository.
