---
name: community-page
description: Build a page about a town, city, neighborhood or ZIP code for the agent's Placester website - collect sourced facts about parks, shops, transit and schools, write the page, and save it to the website draft as an area page. Use when a real estate agent asks for a community page, an area page, a neighborhood page or a town page, or wants a page for each town they serve. For a blog article about a place, use blog-post. To compare two towns for a client, use town-compare.
argument-hint: "[town, city, neighborhood or ZIP code]"
---

# Community page

Write a useful page about a place, with facts that have a source, and put it in
the website draft.

## 1. Agree on the place

1. Get the town, city, county or ZIP code, and the state.
2. Call `list_sites` for the `blog_id`, then `get_site_data`. If the website
   already has a page for this place, show it. Offer to improve it with the
   `website-refresh` skill. Do not make a second page.
3. Ask for one or two things that only a local agent knows, such as a favorite
   walk or how the streets differ. This makes the page theirs. Go on without them
   if the agent has none, and do not invent them.

Make one page at a time. For more places, finish the first one, so that the agent
can say what to change.

## 2. Get the facts

Call `get_area_facts` with the `place` and the `state`. It gives parks, food,
shops, culture, recreation, transit, public schools and home sale numbers, each
group with its source.

- **Several towns with the same name:** ask which county, and send `county`.
- **A neighborhood:** the tool covers only towns, cities, counties and ZIP codes.
  Ask which ZIP code or town it is in. Use the facts of that area only as
  "nearby", and ask the agent which places are really in the neighborhood.
- **`available` is false for a group:** leave that part out and tell the agent.
- **A list can be incomplete.** Never write that a place has no park or no train.
- A shop or a restaurant can be closed now. Ask the agent to check the names that
  you use, and use only a few.

Use only these facts, and what the agent tells you. If you use web search for one
more fact, prefer an official source and show it to the agent.

## 3. Write the page

Use simple HTML: headings, short paragraphs and lists. About 300 to 600 words:

1. **Opening:** where the place is, and what it is known for as a place.
2. **Homes:** the kinds of homes, only if the agent or the MLS data says so.
3. **Parks and recreation**, **food and shops**, **getting around**: 3 to 5 names
   in each, with a few words. Leave out a part that has no facts.
4. **Schools:** the names of the public schools and the district. Say that the
   reader must ask the district which school serves an address. Give no scores and
   no opinion.
5. **Local tip:** the words of the agent, if they gave one.
6. **Contact:** one line that invites the reader to ask the agent.

If you name a place from `local_places`, put the text of `attribution_to_show` in
small letters as the last line of the page. It is a condition of the map data.

Do not put prices or numbers of homes in the text. They get old, and MLS rules can
limit how they are shown.

**Live sections.** Look at the inputs of `create_edit_plan` first. If a page in
`supplied_pages` has no `live_area` input, the page has text only. Then do not offer
or promise live market numbers, a map or a list of homes. If the agent asks for
them, say that you cannot add them from this chat.

If the input is there, the website can add market numbers above your text, and a
map and the homes for sale below it. They come from the agent's MLS and stay up to
date. Offer them only if both of these are true:

- The website has an approved MLS connection.
- `search_active_listings` finds homes with the exact place name that you plan to
  use. The MLS can use another name for the place. With no match, the page shows
  an empty map and no homes.

If one of them is not true, make the page with text only and say why.

Show the page with a list of the facts and their sources, and say which live
sections it gets. Ask the agent to approve it, and stop.

## 4. Put it in the website draft

Call `create_edit_plan` with:

- `blog_id` and a short `user_request`, such as "Add this area page as written";
- `content_only` as true;
- `supplied_pages` with one page: `page_type` as `area`, the `title`, the approved
  text in `body` without any change, and a `summary` of one sentence if the agent
  approved it. Set `add_to_navigation` to true only if the agent wants it in the
  menu;
- `live_area` in that page, only if the tool has that input and the agent approved
  the live sections. It has a `place_type` (`city`, `county`, `zip_code` or
  `neighborhood`), one `place` without its state, and the two-letter `state`. A
  ZIP code needs no state. Send `sections` only if the agent does not want all
  three: `market`, `map` and `listings`.

This uses the approved text as it is. Placester's AI writes nothing. Always keep
`content_only` as true, also when you try again. Do not use a backslash in the
title, the text or the summary.

If the answer has `live_area_note`, the page gets text only. Tell the agent, and ask
if they still want it, before you call `execute_edit_plan`. Do not say that the page
shows live homes.

If the status is `planning`, call `get_execution_status` with the `execution_id`
every few seconds until it is `plan_ready` or `failed`. Do not send the plan
again. When it is ready, check that it makes only this page. Then call
`execute_edit_plan` with the `execution_id` and the `approved_edit_ids`, and
call `get_execution_status` until the status is `complete`. If it is `failed`, tell
the agent and stop.

The page is in the draft, not public. The agent can add a picture in Site Edit in
Placester Admin. Offer a search title and description with the
`search-visibility` skill before the page goes live.

## 5. Publish

1. Call `get_draft_status` with the `blog_id`. Show every pending change. The
   draft can also hold changes that someone else made, and publishing makes all
   of them public.
2. Ask: "Publish all these changes to your live website now?" Only after a clear
   yes, call `publish_site_draft` with the `blog_id` and the `draft_version`.
3. Read `publish_state` in the answer:
   - **`published`:** the changes are live. Give the `live_url`. If
     `still_pending` is more than 0, say that some changes are not live yet.
   - **`in_progress`:** a large website can need a few minutes. This is not an
     error. Say that it is still publishing. Wait about a minute, call
     `get_draft_status`, and read the `state` in `last_publish`. Never call
     `publish_site_draft` again while it is in progress. If you cannot wait,
     tell the agent to ask you again in a few minutes.
   - **An error, no answer, or `failed`:** some changes can be live already. Call
     `get_draft_status` first. If `last_publish` is in progress, wait. If it
     failed, tell the agent why, show what is still pending, and ask before you
     publish again.

   Say that a change is live only when the state is `published`.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). A community page is
advertising. Describe the place: parks, streets, shops, transit and homes. Never
describe who lives there or who it suits, and never use race, color, religion,
sex, handicap, familial status or national origin. Do not write "family-friendly",
"safe" or "good schools". Do not use a place of worship as a sign of who lives
there. Phrases such as "quiet streets" and "walk to bus-stop" are fine.
