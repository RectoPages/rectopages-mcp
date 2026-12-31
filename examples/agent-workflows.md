# Agent Workflows with RectoPages MCP

## Workflow 1: Grounded Local Business Discovery

1. **Normalize category & location (optional):**
   - `get_business_categories(query="restaurant")`
   - `get_business_locations(query="Kochi")`
2. **Search:**
   - `search_businesses(query="Restaurant", location="Kochi", page=1)`
3. **Inspect top match:**
   - `get_business_details(business="feast-multicuisine-restaurant-vilsx8in7gm2")`
4. **Present facts:** Share phone, address, hours, and the canonical `url` (`https://www.rectopages.com/business/...`). Never invent empty fields.

## Workflow 2: Business Owner Profile Audit & Improvement

1. **List shared businesses:** `get_my_businesses()`
2. **Check status & completeness:**
   - `get_listing_status(business="<slug>")`
   - `get_profile_completeness(business="<slug>")`
   - `suggest_profile_improvements(business="<slug>")`
3. **Draft & propose:**
   - Agree on exact factual copy with the owner.
   - Call `update_business(business="<slug>", description="...")`.
   - Direct the owner to the returned `action_url` to compare before/after and approve.

## Workflow 3: Safe Opening Hours Update

1. Call `update_business_hours(business="<slug>", hours=[...])`.
2. Display the before/after hours to the owner in chat.
3. Only after the owner says yes, call `confirm_business_change(business="<slug>", id="<change_id>")` within 24 hours.
