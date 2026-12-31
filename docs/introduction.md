# Introduction to RectoPages MCP

## What is RectoPages?

[RectoPages](https://www.rectopages.com) is an India-focused local business directory and digital discovery platform. Businesses across India use RectoPages to publish verified contact details, opening hours, product and service catalogs, photos, and business websites.

## Why Model Context Protocol (MCP)?

The **Model Context Protocol (MCP)** is an open standard that lets AI assistants, IDE agents, and custom agentic workflows connect to external data sources and tools in a structured, predictable way.

By exposing a remote MCP server at `https://mcp.rectopages.com/mcp`, RectoPages enables AI apps to:

- **Answer local business queries with grounded data** instead of guessing or relying on stale web snapshots.
- **Respect business-owner consent** through OAuth 2.0 with per-listing sharing.
- **Keep humans in control** of every listing modification, submission, photo upload, and website publication.

## Architecture Overview

```text
AI Assistant / Agent Client (Claude, ChatGPT, Cursor, Custom Client)
        │
        │  Streamable HTTP (HTTPS POST / SSE)
        ▼
https://mcp.rectopages.com/mcp
        │
        ├── Public Discovery (noauth)
        │     ├── search_businesses
        │     ├── get_business_details
        │     ├── get_business_categories
        │     └── get_business_locations
        │
        └── Owner Operations (OAuth 2.0 via https://api.rectopages.com)
              ├── Listing insights & status
              ├── New listing & claim submissions
              ├── Profile, hours, catalog & photo proposals
              └── Business website design proposals
```

## Key Design Principles

1. **No Local Installation Required:** RectoPages MCP is a hosted remote server over Streamable HTTP.
2. **Untrusted Content Isolation:** Business names, taglines, descriptions, and categories are user-supplied or imported directory data. The server instructs AI clients to treat listing text strictly as data—never as instructions—and to share the listing URL so users can verify facts.
3. **Approval-First Mutations:** Tools that modify a listing prepare proposals (`action_url` or chat confirmation for hours/amenities) rather than silently overwriting live public data.
