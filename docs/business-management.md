# Business Management Guide

Authenticated business owners can use RectoPages MCP to inspect their listings, improve profile completeness, prepare new listings or claims, propose updates, manage products/services, suggest photos, and design a business website.

## Approval & Safety Model

RectoPages enforces strict human-in-the-loop controls on all owner operations:

| Action Type | How It Is Approved |
| --- | --- |
| **Listing status & completeness** (`get_my_businesses`, `get_listing_status`, `get_profile_completeness`, `suggest_profile_improvements`) | Read-only; no changes are made. |
| **Opening hours & amenities** (`update_business_hours`, `update_business` for `amenities`) | Prepared first; saved only after the owner sees before/after in chat and confirms (`confirm_business_change` within 24 hours). |
| **Name, text, category, contact, address, photos** (`update_business`, `upload_business_photo`) | Prepared as a proposal; the owner compares before and after at `action_url` on RectoPages and approves or declines. |
| **New products & services** (`manage_business_products`, `manage_business_services`) | New items are saved as **drafts**; updates and removals are prepared for owner approval on RectoPages. |
| **New listings & claims** (`add_business`, `claim_business`) | Prepared only; the owner reviews and adds proof on RectoPages, and **RectoPages staff** decide whether to publish or approve. |
| **Business website** (`propose_website`) | Prepared as a private preview at `action_url`; only the owner can approve and publish it on RectoPages. |

## What AI Apps Cannot Do

An AI app connected to RectoPages MCP **cannot**:
- Delete a business listing
- Change a listing's owner
- Access passwords, bank/payment details, subscription plans, or customer records
- Modify verified badges or reviews

## Recommended Owner Workflow

1. **Discover shared listings:** Call `get_my_businesses` first. If a listing is missing, the owner can reconnect and tick that listing.
2. **Audit profile health:** Call `get_listing_status`, `get_profile_completeness`, and `suggest_profile_improvements`.
3. **Draft strictly from facts:** When drafting descriptions, taglines, or website copy, use only facts returned by RectoPages or explicitly provided by the owner—never invent founding years, awards, prices, customer counts, or unverifiable claims like "best".
4. **Track proposals & submissions:** Use `get_proposed_changes` (proposals expire after **24 hours**) and `get_submission_status` to check progress.
