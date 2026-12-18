---
name: mosaic-launch
description: Check a Placester Mosaic website and take it live - validation, phone layout, leftover placeholder text, site icon, listing grids, MLS disclosures and contact details - then launch after the agent says yes, and prove that the contact form delivers a lead. Use when an agent asks "is my site ready?", "check my website", "go live", "launch my site", "make it public" or "why am I not getting leads from my site?".
argument-hint: "[check, launch or test leads]"
---

# Check and launch a Mosaic website

Find problems before visitors do, launch on a clear yes, then test the lead
form. If the agent asks only for a check, stop after step 2.

## 1. Read the state

1. Find the site with `mosaic_site_status`. If there is no Mosaic site, the
   agent may have a classic Placester website; use `website-refresh`.
2. Call `mosaic_get_account_access`, `mosaic_get_site_settings` and
   `mosaic_get_publication`. Note `can_publish`, `launched`, the selected
   feeds and the `draft_revision` that you check.
3. If `can_publish` is false, still do the check. Then explain that going live
   needs a paid plan, which the agent chooses in Placester Admin, under Plan &
   Billing. Never ask for card details in chat.

## 2. Check the site

Run `mosaic_validate_draft`. It reads the page code only. It does not see the
page, so a clean result is not the whole check. Read the pages with
`mosaic_read_file` and check each item:

| Check | What to look for |
|---|---|
| Real details | No "replace with", sample phone numbers, empty bio or initials in place of a photo. Read the hidden comments too. |
| Contact facts | Read the name, brokerage, phone and email back to the agent and ask if they are right. Point out a phone area code that does not match the office. |
| Claims | The agent confirms every award, sales figure and review. |
| Site icon | Every page links to an icon that exists. |
| Listing grids | A grid that promises homes sets `property-type`. Without it, land and apartment buildings can show. |
| Market | `search_active_listings` finds homes for each grid's city and price. |
| Feeds | Each selected feed has `ready: true`. Give the reason for one that does not. |
| MLS disclosures | `pl-attribution` is on every page with listings, and no style hides it. |
| Search and property pages | `search.html` and `homes/index.html` exist, and the menu works from both. |
| Phone | At 390 px wide, the header takes at most two lines, nothing covers the title, and no page scrolls sideways. |

If you can open web pages, look at the preview at 390 px wide and at desktop
width. If you cannot, ask the agent to open the preview on their phone, and
tell them what to look at: the menu, the first screen, one search and one
property page. The Placester thumbnail shows the desktop size only, so it does
not prove the phone layout.

Report in three groups: **must fix**, **should fix** and **you need to
confirm**. Offer to fix the first two with `mosaic-edit`. Fixes change the
draft, so check the changed pages again.

## 3. Launch

1. Show the `live_url`. The agent can pick a friendlier free address with
   `mosaic_set_site_subdomain`. Confirm the exact name first. This also
   removes a custom domain that is connected. To connect the agent's own
   domain, use the domain tools and the rules in `mosaic_get_design_guide`.
2. Call `mosaic_get_publication` and `mosaic_get_site_settings` again. If the
   `draft_revision` is not the one you checked, review what changed. Launch
   publishes the draft as it is at that moment.
3. Ask: "Make your website public now at <live_url>?"
4. Only after a clear yes, call `mosaic_set_site_launch` with
   `launched: true` and the current settings `revision`.
5. Read the settings again. Say that the site is live only when `launched` is
   true.

If the site is already live and only has new edits, publish them with
`mosaic-edit` instead.

## 4. Test the lead form

Forms in the preview never deliver leads. After launch:

1. Ask the agent to open the live site in their normal browser and send the
   contact form with their own name and an email that they can recognize. Do
   not send it for them: the form blocks automated browsers.
2. Look for the new person with `search_people` and that `email`.
3. If the person is there, say that leads arrive in the Placester CRM. Offer
   to delete the test person; `delete_people` needs a clear yes.
4. If not, ask what the form said on the screen and which address they used. A
   preview address is the most common cause. Do not say that the form works
   until you find the person. If it still fails on the live address, send the
   agent to support@placester.com.

Use the `follow-up` skill for real leads after that.

## Fair housing

Website text about homes and neighborhoods is advertising. Follow the Fair
Housing Act (42 U.S.C. § 3604(c) and 24 CFR 100.75). Describe the agent's
services, the homes and the places. Never describe the clients you want, the
residents or the neighbors in terms of race, color, religion, sex, handicap,
familial status or national origin.
