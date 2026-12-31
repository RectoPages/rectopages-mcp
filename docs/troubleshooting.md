# Troubleshooting

## 405 Method Not Allowed on `www.rectopages.com/mcp`
- **Cause:** `https://www.rectopages.com/mcp` is the human-readable web page (`GET`/`HEAD` only).
- **Fix:** Configure your MCP client with **`https://mcp.rectopages.com/mcp`**.

## 403 Forbidden from Cloudflare on Custom Scripts
- **Cause:** Some default HTTP client User-Agents (such as bare `curl` without a descriptive User-Agent) may be blocked by edge protection.
- **Fix:** Use a standard MCP SDK or set a descriptive `User-Agent` header along with `Content-Type: application/json` and `Accept: application/json, text/event-stream`.

## No Search Results Returned
- **Cause:** Queries containing adjectives or phrases like `"best bakery"` or `"dentist near me"` may not match business names or categories.
- **Fix:**
  1. Use a single singular noun for `query` (e.g., `"bakery"`).
  2. Use `get_business_categories` to find the exact RectoPages category name.
  3. Use `get_business_locations` to verify the city or state spelling.

## A Business Listing Is Missing After Sign-In
- **Cause:** During OAuth sign-in, you choose which listings to share with the AI app.
- **Fix:** Reconnect your account or re-authorize and tick the missing listing.

## A Proposed Change Expired
- **Cause:** Proposals created by `update_business`, `update_business_hours`, and related tools expire after **24 hours**.
- **Fix:** Ask your AI assistant to prepare the proposal again, then approve it promptly.

## Still Need Help?
Contact RectoPages support via [https://www.rectopages.com/contact](https://www.rectopages.com/contact) or visit [https://www.rectopages.com/help/connect-ai-app](https://www.rectopages.com/help/connect-ai-app).
