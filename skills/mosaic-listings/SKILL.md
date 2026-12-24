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

Call `mosaic_get_design_guide` for the current tags, filters and their exact
form, then edit the draft as the `mosaic-edit` skill describes. For example, a
featured row of homes over 750,000 dollars in Raleigh is one `pl-listing-grid`
with the city Raleigh, the state NC, a minimum price of 750000, the property
types single-family, condo and townhouse, a limit of 6 and no paging.

- **Set `property-type` on every grid that promises homes.** A price limit
  alone also shows land, apartment buildings and commercial listings.
- For several towns in one state, put them all in the city filter, separated
  with semicolons. For towns in two states, make one grid for each state.
- Turn paging off for a featured row. Use paging with buttons for a results
  page. A grid shows at most 24 listings at a time.
- On the search page, let the grid take its filters from the visitor's search,
  as the guide shows. Leave out the city and state, so that visitors can
  search every area the feeds cover.
- For a grid of only the agent's own listings or their office's listings, or
  for a neighborhood, call `mosaic_get_search_filters` first. Use the
  listed-by filter only where `listed_by` says true. Use only the neighborhood
  names that it returns. Never write an agent or office ID into a page.
- For one listing, use `pl-listing` with the listing ID and the feed ID. Copy
  both from a real Placester result. If you do not have both, do not guess.
- The heading must match the filters. Do not write "All homes in Raleigh"
  over a row of six expensive homes.
- Keep `pl-attribution` visible on every page with listings.

## 3. Say what is not available

Say so plainly. Do not build a lookalike:

| Request | Answer |
|---|---|
| My own or my office's listings, when `listed_by` says false | Not available for this account now. Single listings can be featured by ID. They need a manual change when the home sells. |
| Sold or pending homes | Mosaic shows active listings only. The `market-snapshot` skill can give sold numbers in chat. |
| School or county grids | Not available as a filter. Offer the city, the ZIP codes or a neighborhood. |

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
