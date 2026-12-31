# Business Search Guide

Public business discovery on RectoPages requires **no authentication** and uses four read-only tools:

1. `search_businesses`
2. `get_business_details`
3. `get_business_categories`
4. `get_business_locations`

## Best Practices for Search

### 1. Keep `query` Singular and Clean
`search_businesses` matches `query` against the business name or category.
- **Good:** `"bakery"`, `"dentist"`, `"restaurant"`
- **Avoid:** `"best bakery"`, `"cheap dentist near me"`

### 2. Normalize Categories First
If you are unsure of the exact category name RectoPages uses, call `get_business_categories` with a singular keyword (for example, `{"query": "clinic"}`), then pass one of the returned category names into `search_businesses`.

### 3. Check City and State Spellings
Call `get_business_locations` with a partial city or state name (for example, `{"query": "koch"}`) to confirm how the place is written on RectoPages and how many businesses are listed there. Calling `get_business_locations` with no `query` returns all Indian states.

### 4. Inspect Results & Fetch Full Details
- `search_businesses` returns up to **10 results per page** (`page` 1 to 5).
- Listings located directly in the requested place appear first (verified and highest-rated leading), followed by listings elsewhere that mention the place in their address—always check the `city` field.
- Pass the `slug` (or full `https://www.rectopages.com/business/...` URL) to `get_business_details` to retrieve phone numbers, WhatsApp, website, street address, opening hours, service areas, and verification flags.
- Empty fields mean the information is not known—do not guess missing phone numbers or hours, and share the listing `url` so users can verify details directly.
