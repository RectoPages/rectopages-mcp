# Available MCP Tools

The RectoPages MCP server (`https://mcp.rectopages.com/mcp`) exposes **22 tools**, strictly separated into:

1. **Public Business Discovery (4 tools)** — No authentication required (`noauth`).
2. **Authenticated Business Owner Operations (18 tools)** — Require **OAuth 2.0** (`Authorization: Bearer <token>`) and operate only on listings the owner has authorized.

No administrative tools are exposed on the public MCP endpoint.

---

## 1. Public Business Discovery

### `search_businesses`

- **Title:** Search businesses
- **Purpose:** Find businesses listed on RectoPages (India-focused directory) by category/name query and location. Listings in the target place appear first (verified and highest-rated leading), followed by listings elsewhere that mention the place in their address. Returns up to 10 results per page.
- **Authentication:** None (`noauth`)
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `query` (`string`, optional, max 100 chars): Singular business type (e.g., `"bakery"`, `"dentist"`) or part of a business name. Omit words like `"best"`, `"cheap"`, or `"near me"`.
  - `location` (`string`, optional, max 100 chars): One city, district, area, or state (e.g., `"Kochi"`, `"Kerala"`).
  - `page` (`integer`, optional, min `1`, max `5`, default `1`): Page number.
- **Example Request:**
  ```json
  {
    "jsonrpc": "2.0",
    "id": 10,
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
- **Example Response:**
  ```json
  {
    "results": [
      {
        "name": "Feast - Multicuisine Restaurant",
        "slug": "feast-multicuisine-restaurant-vilsx8in7gm2",
        "url": "https://www.rectopages.com/business/feast-multicuisine-restaurant-vilsx8in7gm2",
        "category": "Restaurant",
        "city": "Kochi",
        "district": "Kochi",
        "rating": { "average": 5, "count": 64 },
        "verified_badge": false,
        "documents_checked": false
      }
    ]
  }
  ```
- **Error Response (Invalid `page`):**
  ```json
  {
    "content": [
      {
        "type": "text",
        "text": "Input validation error: Invalid arguments for tool search_businesses: page: Too big: expected number to be <=5"
      }
    ],
    "isError": true
  }
  ```

---

### `get_business_details`

- **Title:** Get business details
- **Purpose:** Retrieve contact details, address, opening hours, service area, description, rating, and verification flags for one business.
- **Authentication:** None (`noauth`)
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400 chars): The `slug` from `search_businesses` or the full `rectopages.com` business page URL.
- **Example Request:**
  ```json
  {
    "name": "get_business_details",
    "arguments": {
      "business": "feast-multicuisine-restaurant-vilsx8in7gm2"
    }
  }
  ```
- **Example Response:**
  ```json
  {
    "name": "Feast - Multicuisine Restaurant",
    "slug": "feast-multicuisine-restaurant-vilsx8in7gm2",
    "url": "https://www.rectopages.com/business/feast-multicuisine-restaurant-vilsx8in7gm2",
    "tagline": "",
    "description": "Feast - Multicuisine Restaurant is listed in RectoPages under the category Restaurant and located in Kochi. Our address is Tranvancore court, Warriam Rd.",
    "category": "Restaurant",
    "phone": "",
    "whatsapp": "",
    "website": "",
    "address": {
      "street": "Tranvancore court, Warriam Rd",
      "locality": "",
      "city": "Kochi",
      "district": "Kochi",
      "state": "Kerala",
      "postal_code": "",
      "country": "India",
      "street_hidden_by_owner": false
    },
    "service_area": { "travels_to_customers": false, "areas": [] },
    "hours": { "always_open": false, "days": [] },
    "rating": { "average": 5, "count": 64 },
    "verified_badge": false,
    "documents_checked": false,
    "claimed_by_owner": false,
    "updated_at": "2026-12-23T01:28:20.925Z"
  }
  ```
- **Error Response:** Returns `isError: true` if `business` is missing or unrecognized.

---

### `get_business_categories`

- **Title:** Find business categories
- **Purpose:** Look up official RectoPages category names to pass into `search_businesses`, `add_business`, or `update_business`.
- **Authentication:** None (`noauth`)
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `query` (`string`, **required**, max 60 chars): Part of a category name in the singular (e.g., `"clinic"`, `"restaurant"`).
- **Example Request:**
  ```json
  { "name": "get_business_categories", "arguments": { "query": "restaurant" } }
  ```
- **Example Response:**
  ```json
  {
    "categories": [
      {
        "name": "Restaurant",
        "slug": "restaurant",
        "url": "https://www.rectopages.com/category/restaurant"
      }
    ]
  }
  ```

---

### `get_business_locations`

- **Title:** Find places with businesses
- **Purpose:** Check how a city or state is spelled on RectoPages and how many businesses it has. Without `query`, returns all Indian states.
- **Authentication:** None (`noauth`)
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `query` (`string`, optional, max 60 chars): Part of a city or state name (e.g., `"koch"`).
- **Example Request:**
  ```json
  { "name": "get_business_locations", "arguments": { "query": "Kochi" } }
  ```
- **Example Response:**
  ```json
  {
    "cities": [{ "name": "Kochi", "state": "Kerala", "businesses": 296 }],
    "states": []
  }
  ```

---

## 2. Authenticated Business Owner Operations

All tools below require **OAuth 2.0** (`Authorization: Bearer <token>`). Calling any of them without a valid token returns:

```http
HTTP/2 401
WWW-Authenticate: Bearer resource_metadata="https://mcp.rectopages.com/.well-known/oauth-protected-resource/mcp", scope="listings:read"
```
```json
{"jsonrpc":"2.0","error":{"code":-32001,"message":"Sign in to RectoPages to use this tool."},"id":1}
```

### Listing Discovery & Insights

#### `get_my_businesses`
- **Title:** List my businesses
- **Purpose:** Returns the listings belonging to the signed-in owner that they chose to share with this app.
- **Required Scopes:** `listings:read`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:** None (`{}`)

#### `get_listing_status`
- **Title:** Check a listing's status
- **Purpose:** Check whether an owner's listing is live (and if switched off by staff, why), plus claim status, badge, rating, and any open appeal or deletion request.
- **Required Scopes:** `listings:read`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400 chars): Slug from `get_my_businesses` or RectoPages business URL.

#### `get_profile_completeness`
- **Title:** Check how complete a listing is
- **Purpose:** Returns a profile completeness score out of 100, listing what is filled in and what is missing.
- **Required Scopes:** `listings:read`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400 chars): Slug from `get_my_businesses` or RectoPages business URL.

#### `suggest_profile_improvements`
- **Title:** Suggest improvements to a listing
- **Purpose:** Returns prioritized improvement suggestions and current listing text so the assistant can help draft better copy using only verified facts. Saves nothing.
- **Required Scopes:** `listings:read`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400 chars): Slug from `get_my_businesses` or RectoPages business URL.

---

### New Listings & Claims

#### `add_business`
- **Title:** Prepare a new business listing
- **Purpose:** Prepares a new listing for a business not yet on RectoPages. Does not publish; the owner reviews and submits proof on RectoPages for staff review.
- **Required Scopes:** `listings:read`, `listings:submit`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `name` (`string`, **required**, max 120)
  - `category` (`string`, **required**, max 100): Exact name from `get_business_categories`
  - `city` (`string`, **required**, max 100): Exact name from `get_business_locations`
  - Optional: `state` (max 60), `district` (max 100), `locality` (max 100), `address` (max 300), `pincode` (max 6), `phone` (max 20), `whatsapp` (max 20), `email` (max 120), `website` (max 300), `tagline` (max 80), `description` (max 2000), `hours` (`array`), `always_open` (`boolean`), `amenities` (`array`), `travels_to_customers` (`boolean`), `hide_street_address` (`boolean`), `areas` (`array`), `facebook`, `instagram`, `youtube`, `linkedin`, `twitter` (each max 300), `confirmed_not_duplicate` (`boolean`).

#### `claim_business`
- **Title:** Prepare a claim on a listing
- **Purpose:** Starts an ownership claim on an unclaimed RectoPages listing. Changes nothing until the owner provides proof and staff approve.
- **Required Scopes:** `listings:read`, `listings:submit`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400): Slug from `search_businesses` or business URL.
  - `message` (`string`, optional, max 1000): Note for RectoPages staff.

#### `get_submission_status`
- **Title:** Check new listings and claims
- **Purpose:** Check the status and staff response for prepared new listings and claims (latest 20 if `id` is omitted).
- **Required Scopes:** `listings:read`, `listings:submit`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `id` (`string`, optional, max 40): Specific submission ID.

---

### Profile & Hours Updates

#### `update_business`
- **Title:** Propose changes to a listing
- **Purpose:** Prepares profile changes for one of the owner's listings. Nothing is saved immediately; the owner compares before/after on RectoPages and approves there. (Use `update_business_hours` for opening hours.)
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)
  - Optional: `name`, `category`, `city`, `state`, `district`, `locality`, `address`, `pincode`, `phone`, `whatsapp`, `email`, `website`, `tagline`, `description`, `amenities` (`array`, replaces existing), `travels_to_customers`, `hide_street_address`, `areas` (`array`, replaces existing), `facebook`, `instagram`, `youtube`, `linkedin`, `twitter`.

#### `update_business_hours`
- **Title:** Propose new opening hours
- **Purpose:** Prepares updated opening hours (omitted days remain unchanged). Requires owner confirmation via `confirm_business_change` within 24 hours.
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)
  - `hours` (`array`, optional): Only days to update.
  - `always_open` (`boolean`, optional): Open 24/7.

#### `confirm_business_change`
- **Title:** Save hours or amenities the owner agreed to
- **Purpose:** Saves a pending opening-hours or amenities change once, within 24 hours, after the owner explicitly confirms in chat. Other changes must be approved at their `action_url` on RectoPages.
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: true`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)
  - `id` (`string`, **required**, max 40): Proposal ID.

#### `get_proposed_changes`
- **Title:** Check proposed changes
- **Purpose:** Lists recent proposed changes for a listing and whether each was approved, declined, or expired.
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)

---

### Products & Services

#### `get_business_products`
- **Title:** List products
- **Purpose:** Lists up to the latest 100 products (including drafts) for an owner's listing, along with their `id` and `total`.
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:** `business` (`string`, **required**, max 400)

#### `get_business_services`
- **Title:** List services
- **Purpose:** Lists up to the latest 100 services (including drafts) for an owner's listing, along with their `id` and `total`.
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:** `business` (`string`, **required**, max 400)

#### `manage_business_products`
- **Title:** Manage products
- **Purpose:** Add a draft product, or propose updating/removing an existing product (approved on RectoPages).
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)
  - `action` (`string`, **required**, enum: `"add"`, `"update"`, `"remove"`)
  - Optional: `id` (required for `update`/`remove`, max 40), `name` (required for `add`, max 150), `short_description` (max 200), `description` (max 2000), `price` (`number`, INR, `0`–`1000000000`), `price_on_request` (`boolean`), `sale_price` (`number`, `0` ends sale), `unit` (max 30), `brand` (max 60), `category` (max 100).

#### `manage_business_services`
- **Title:** Manage services
- **Purpose:** Add a draft service, or propose updating/removing an existing service (approved on RectoPages).
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)
  - `action` (`string`, **required**, enum: `"add"`, `"update"`, `"remove"`)
  - Optional: `id` (required for `update`/`remove`, max 40), `name` (required for `add`, max 150), `short_description` (max 200), `description` (max 2000), `price` (`number`, INR, `0`–`1000000000`), `price_on_request` (`boolean`), `charged` (enum: `"fixed"`, `"per_hour"`, `"per_project"`), `duration` (max 60), `online` (`boolean`), `at_customer` (`boolean`), `areas` (`array`).

---

### Photos

#### `upload_business_photo`
- **Title:** Suggest a photo
- **Purpose:** Adds a photo to an owner's listing. Without `image_url`, returns a page where the owner can upload from their device. With `image_url` (JPG, PNG, or WebP, max 10 MB), RectoPages fetches it for owner approval before publishing.
- **Required Scopes:** `listings:read`, `listings:write`, `catalog:write`, `photos:write`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)
  - `image_url` (`string`, optional, max 2000)
  - `place` (`string`, optional, enum: `"gallery"`, `"logo"`, `"front"`, `"cover"`, default `"gallery"`)

---

### Business Website

#### `get_my_website`
- **Title:** See the business website
- **Purpose:** Inspects the owner's `name.rectopages.com` website eligibility, current pages, sections, texts, colors, available photos, and supported templates/sections.
- **Required Scopes:** `listings:read`, `websites:write`
- **Annotations:** `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:** `business` (`string`, **required**, max 400)

#### `propose_website`
- **Title:** Design a business website
- **Purpose:** Prepares a `name.rectopages.com` website design or update using RectoPages templates (`classic`, `editorial`, `studio`, `bold`). Nothing is published automatically; the owner previews and publishes at `action_url`.
- **Required Scopes:** `listings:read`, `websites:write`
- **Annotations:** `readOnlyHint: false`, `destructiveHint: false`, `idempotentHint: true`
- **Input Parameters:**
  - `business` (`string`, **required**, max 400)
  - Optional: `template` (enum: `"classic"`, `"editorial"`, `"studio"`, `"bold"`), `theme` (`object`), `search_title` (max 120), `search_description` (max 200), `share_image` (max 200), `photos` (`array`), `pages` (`array`).
