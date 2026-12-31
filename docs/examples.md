# Examples

This page shows practical prompts and tool-call flows for RectoPages MCP. For multi-step agent workflow patterns, see [examples/agent-workflows.md](../examples/agent-workflows.md).

## Public Discovery Examples

### 1. Find Businesses in a City
**Prompt:** *"Find restaurants in Kochi on RectoPages."*

**Tool Call:**
```json
{
  "name": "search_businesses",
  "arguments": {
    "query": "restaurant",
    "location": "Kochi",
    "page": 1
  }
}
```

### 2. Get Full Business Details
**Prompt:** *"What are the address and opening hours of Feast - Multicuisine Restaurant?"*

**Tool Call:**
```json
{
  "name": "get_business_details",
  "arguments": {
    "business": "feast-multicuisine-restaurant-vilsx8in7gm2"
  }
}
```

### 3. Check Business Counts by Location
**Prompt:** *"How many businesses in Kochi are on RectoPages?"*

**Tool Call:**
```json
{
  "name": "get_business_locations",
  "arguments": {
    "query": "Kochi"
  }
}
```

## Business Owner Examples (OAuth 2.0)

### 4. Audit Profile Completeness
**Prompt:** *"How complete is my RectoPages listing, and what should I add first?"*

**Sequence:**
1. `get_my_businesses` → identify the owner's shared listing `slug`.
2. `get_profile_completeness` → retrieve score out of 100 and missing items.
3. `suggest_profile_improvements` → get prioritized suggestions and current text.

### 5. Update Opening Hours
**Prompt:** *"Change my Sunday hours to 10 am to 2 pm."*

**Sequence:**
1. `update_business_hours` → prepares the proposed hours change and returns a change `id` plus before/after comparison.
2. Owner reviews and confirms in chat.
3. `confirm_business_change` → saves the confirmed hours change within 24 hours.
