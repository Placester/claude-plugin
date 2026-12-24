---
name: mosaic-listings
description: Add or fix MLS listings on an agent's Placester Mosaic website - featured home grids, area and price pages, the search page, single listings, and which MLS feeds the site uses. Use when an agent with a Mosaic site says "show homes in my area", "add a luxury listings page", "why is land showing up?", "my listings are empty", "feature this listing" or "turn on my other MLS".
argument-hint: "[area, price or home type]"
---

# Listings on a Mosaic website

Placester supplies every listing from the agent's approved MLS feeds. You
choose which listings show and where. Never type a listing, price, photo or
MLS disclosure into a page by hand.

## 1. Know what the site can show

1. Find the site with `mosaic_site_status`. For a classic Placester website,
   use `website-refresh`.
2. Call `mosaic_get_site_settings`. Look at `integrations`: which feeds are
   `selected`, and which are `ready`.
3. Test the agent's idea with `search_active_listings`: the area in
   `locality` or `postal`, the price limits, and `home_type`. Look at the
   count and at a few results. This search uses every feed on the account. The
   site uses only its selected feeds, so the numbers can differ.

Results whose ID starts with `DEMOAI` are Placester sample homes. The site shows
them, with a "Sample home" label, only while the account has no approved MLS
feed. Tell the agent that they are not real, and that their own listings replace
them when the MLS approves. Never describe one as a real home.

If nothing matches, tell the agent and suggest a wider price or a nearby area.
Do not publish an empty grid.

## 2. Build the grid

Call `mosaic_get_design_guide` for the current filters, then edit the draft as
the `mosaic-edit` skill describes. For example, a featured row of homes over
750,000 dollars in Raleigh is one `pl-listing-grid` tag with these attributes:

| Attribute | Value |
|---|---|
| `city` | `Raleigh` |
| `state` | `NC` |
| `min-price` | `750000` |
| `property-type` | `single-family; condo; townhouse` |
| `limit` | `6` |
| `paging` | `none` |

Write a separate closing tag. Do not self-close the tag.

- **Set `property-type` on every grid that promises homes.** A price limit
  alone also shows land, apartment buildings and commercial listings.
- For several towns in one state, separate them with semicolons:
  `city="Cary; Apex"`. For towns in two states, make one grid for each state.
- Use `paging="none"` for a featured row and `paging="buttons"` for a results
  page. A grid shows at most 24 listings at a time.
- On `search.html`, use `from-url` and leave out the city and state, so that
  visitors can search every area the feeds cover.
- For one listing, use `pl-listing` with the listing ID and the feed ID. Copy
  both from a real Placester result. If you do not have both, do not guess.
- The heading must match the filters. Do not write "All homes in Raleigh"
  over a row of six expensive homes.
- Keep `pl-attribution` visible on every page with listings.

## 3. Say what is not available

Say so plainly. Do not build a lookalike:

| Request | Answer |
|---|---|
| Only my own or my office's listings | Not available yet. Single listings can be featured by ID. They need a manual change when the home sells. |
| Sold or pending homes | Mosaic shows active listings only. The `market-snapshot` skill can give sold numbers in chat. |
| Neighborhood, school or county grids | Not available as a filter. Offer the city or ZIP codes. |

## 4. Change the feeds

1. Show the approved feeds by name and the ones the site uses now.
2. `mosaic_set_site_idx` **replaces** the whole selection. Send the full list
   of feed IDs to keep, not only the new one. An empty list removes every
   listing from the site.
3. This change does not wait for a publish. It can change a live site at once.
   Ask for a clear yes before you call it.

A feed with `ready: false` cannot be selected. Give the agent the reason from
the settings. To add a new MLS, the agent uses Placester Admin; a new feed
needs MLS approval before it can show.

## 5. Check

Run `mosaic_validate_draft`, then give the agent the preview link. Ask them to
open a grid, run one search and open one property page. Publish with
`mosaic-edit` after a clear yes.

If a grid is empty, check in this order: the city's spelling, the property
type and price limits, the selected feeds, then the feed's `ready` state.

## Fair housing

Grid headings and area pages are advertising. Follow the Fair
Housing Act (42 U.S.C. § 3604(c) and 24 CFR 100.75). Describe the agent's
services, the homes and the places. Never describe the clients you want, the
residents or the neighbors in terms of race, color, religion, sex, handicap,
familial status or national origin.
