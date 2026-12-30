---
name: property-page
description: Make a page on the agent's Placester website for one of their own active MLS listings - price, facts and photos come live from the MLS, and the agent gets a headline and a short introduction - or change the words on that page. Use when a real estate agent asks for a listing page, a property page, a single property website or a landing page for their listing. For something to print, use property-flyer. For a social media post, use social-post.
argument-hint: "[address or MLS number]"
---

# Property page

Give one of the agent's own listings its own page on their website.

## 1. Find the listing

Call `get_listing_details` with the `address` or the `listing_id` (the MLS
number). If it is not found, say so. The home must be active on the MLS now. A
private, coming-soon or sold home cannot have this page.

**Ask "Is this your own listing?"** and wait for a yes, unless the agent already
said that it is. Placester also checks the agent's MLS id on the listing. If the
listing belongs to another agent, do not make the page. Offer the `social-post`
or `open-house-tour` skill if it helps.

If the listing's ID starts with `DEMOAI`, it is a Placester sample home, not a
real one. Say so.

## 2. Write the words

The page shows the price, the beds, the photos and the MLS notice live from the
MLS. You cannot change them here, and they stay correct when the MLS changes. You
write only:

- `headline`: up to about 60 characters. One true thing about the home, or its
  address;
- `description`: two to four sentences of plain text, up to 1500 characters. Use
  only facts from the listing or from the agent;
- `title`: the name of the page in the website editor. Leave it out to use the
  address.

Do not put the price, the status or an open house time in these words, because
they change and this text does not. Do not say "just listed".

Show the headline and the introduction. Ask the agent to approve them, and stop.

## 3. Make the page

1. Call `list_sites` for the `blog_id`. If there is more than one site, ask.
2. Call `create_listing_page` with the `blog_id`, the `listing_id`, the approved
   words, and `confirmed_own_listing` as true only if the agent said so.
3. Read the answer:
   - **`created` is true:** the page is in the website draft. If `status` is
     `public`, tell the agent that it is already public.
   - **`created` is false:** the website already has a page for this home. Give
     the `page_id`, and offer to change that page.
   - **The MLS connection has no agent id:** Placester Support can add it. Give
     the agent that step. Do not try another listing id.

Compare `mls_facts_shown` with the listing. If something is wrong, the agent must
correct it in the MLS.

**To change the words later,** call `update_listing_page` with the `blog_id`, the
`page_id` and only what changes. Show the old and the new text first.

Tell the agent that the page stops showing the home when it leaves the MLS.

## 4. Publish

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

After it is live, offer a search title with the `search-visibility` skill, a post
with `social-post`, or a flyer with `property-flyer`.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). The page is an
advertisement. Describe the home and its location as a place. Never describe the
buyer you want, the residents or the neighbors, and never use race, color,
religion, sex, handicap, familial status or national origin. "Primary suite",
"family room" and "walk to bus-stop" are fine. "Perfect for a young family" is
not.
