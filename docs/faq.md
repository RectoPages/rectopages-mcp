# Frequently Asked Questions (FAQ)

### What is the RectoPages MCP server?
It is a remote Model Context Protocol (MCP) server at `https://mcp.rectopages.com/mcp` that lets AI apps search public business listings on RectoPages and, when signed in, help business owners manage their own listings.

### Do I need an account to use it?
No. Searching and reading public business listings (`search_businesses`, `get_business_details`, `get_business_categories`, `get_business_locations`) works without signing in. An account is only required for business-owner tools.

### Does RectoPages charge for using the MCP server?
No. RectoPages provides the MCP server free of charge, subject to rate limits so it remains fast for everyone. Note that your AI client (such as Claude or ChatGPT) may require a paid plan to add custom remote MCP connectors.

### Which AI apps work with RectoPages MCP?
Any AI app or agent framework that supports remote MCP servers over **Streamable HTTP**, including Claude, ChatGPT, Cursor, and custom clients built with the official MCP TypeScript or Python SDKs.

### Can an AI app change or delete my listing without asking me?
No. AI apps cannot delete a listing, change its owner, or access passwords, payments, or customer records. Profile edits, photos, and website designs require your explicit approval on RectoPages (or confirmation in chat for opening hours and amenities). New listings and claims also require staff review.

### How do I disconnect an AI app?
Open **Connected Apps** in the [RectoPages Business Portal](https://business.rectopages.com) and click **Disconnect** to revoke access immediately. Changing your RectoPages password also ends all active connections.

### Why doesn't my AI app use RectoPages automatically?
After connecting `https://mcp.rectopages.com/mcp`, mention **RectoPages** in your prompt (for example, *"Find a restaurant in Kochi on RectoPages"*).
