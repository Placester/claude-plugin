---
name: mosaic-build
description: Build a real estate agent's first Placester Mosaic website from start to preview - check access, collect the agent's real details, design the home, search and property pages with live MLS listings, validate, and create a hosted preview. Use when an agent says "build me a website", "make me a real estate site", "design my own site with AI" or "turn this design into my Placester site". Not for changes to a website that already exists.
argument-hint: "[style, market or example]"
---

# Build a Mosaic website

Mosaic is the Placester website that you design with the agent in this chat.
You write the pages. Placester hosts them and supplies the listings, search,
property pages, lead forms and MLS disclosures. The result of this skill is a
preview, not a public site.

## 1. Check access and existing sites

1. If no `mosaic_*` tools are available, say that Mosaic is not available on
   this account yet. Stop there. Do not write files for another host.
2. Call `mosaic_get_account_access` and `mosaic_site_status` (no `site_id`).
3. Act on the answer:
   - A Mosaic site already exists: an account has one Mosaic site. Use the
     `mosaic-edit` skill. Never delete a site to make room unless the agent
     asks for that.
   - `can_edit` is false: explain the `reason` in plain words. The agent
     changes a plan or fixes billing in Placester Admin, under Plan & Billing.
   - `idx_integration_present` is false: the agent needs an approved MLS feed
     first. They set it up in Placester Admin.
   - `can_publish` is false: say now, before any work, that the agent can
     build and preview, but going live needs a paid plan.

Never ask for card details in chat.

## 2. Collect real details

Call `get_business_profile` first, so that the agent does not type what
Placester already knows. Some of its values were read from an old website. Show
the ones you plan to use and ask the agent to correct them.

Then ask, in one short message, for what is still missing:

- name, brokerage, phone, email and license number, if their state needs it;
- a short bio and a headshot;
- the cities or ZIP codes they serve;
- the look they want: colors, a logo, or a site they like the feel of.

Use only these details. Never invent a bio, award, review, sales figure or
credential. If the agent does not have an item, leave that part out of the
page. Do not write "replace with" text or a sample phone number. Use an
example site for its feel only; do not copy its text, photos or logo.

## 3. Design the pages

Call `mosaic_get_design_guide` and follow it. It is the current list of tags,
filters and limits, and it wins over this skill if they differ. Write:

- `index.html`: who the agent is, featured homes, and a contact form;
- `search.html`: the search form and results;
- `homes/index.html`: the property page;
- any other page the agent asks for, with the same header and footer.

Get these right the first time:

- **Phone header.** At 390 px wide, show the brand and a menu button, or at
  most three short links. It must not wrap to three lines or cover the title.
- **Site icon.** Add `favicon.svg` and link it from every page.
- **Listings.** Check the market with `search_active_listings` before you set
  a city. Results whose ID starts with `DEMOAI` are sample homes, shown only
  until the account has an approved MLS feed. Set `property-type` on every grid
  that promises homes. The `mosaic-listings` skill has the details.
- **Disclosures.** Keep `pl-attribution` visible on every page with listings.
- **Property page.** It already has an inquiry form. Do not add a second one.

## 4. Validate and create the preview

1. Call `mosaic_validate_site` with the name and all files. Fix every error.
   Fix each warning too, unless it only describes how previews work.
2. Call `mosaic_publish_site` once. Despite its name, it creates a preview and
   does not make the site public.
3. Add large photos after that with `mosaic_upload_file`, one at a time. Pass
   the `draft_revision` that each result returns to the next upload. Tell the
   agent that photos can take a minute or two.

If a call times out or says the save is unconfirmed, look before you try
again: `mosaic_site_status` for a new site, `mosaic_list_files` for a file.
The save often worked.

## 5. Hand over the preview

Give the agent the `preview_url` and ask them to open it on their phone and on
a computer. Anyone who has the link can open it. Say clearly:

- the site is not public yet;
- forms in the preview do not send leads. They work after launch.

Say which checks you did and which the agent must do. Do not say that the site
looks good on a phone if you have not seen it at that size.

Then offer the next step: changes (`mosaic-edit`) or going live
(`mosaic-launch`).

## Fair housing

Website text about homes and neighborhoods is advertising. Follow the Fair
Housing Act (42 U.S.C. § 3604(c) and 24 CFR 100.75). Describe the agent's
services, the homes and the places. Never describe the clients you want, the
residents or the neighbors in terms of race, color, religion, sex, handicap,
familial status or national origin.
