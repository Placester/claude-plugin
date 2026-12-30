---
name: website-refresh
description: Review and update the agent's classic Placester website, the one edited in Site Edit (not a Mosaic website) - read pages and navigation, plan edits from a plain-language request, apply approved edits to the draft, show what is waiting in the draft, and publish it only after the user reviews it. Use when a real estate agent wants to change their website text, add a page such as "my services", update their bio or refresh the home page, asks to publish their website changes or if those changes are live, or asks if Placester's AI website work costs extra.
argument-hint: "[what to change]"
---

# Website refresh

Change the website safely: plan, approve, write to the draft, review, then
publish.

## 1. Read the site

This skill is for a classic Placester website. If the `mosaic_site_status`
tool is available, call it first. If the account has a Mosaic website, use the
`mosaic-edit` skill for it. If the account has both kinds, ask which one to
change and show both addresses.

1. Call `list_sites` and pick the site's `blog_id`. Ask if there is more than
   one site.
2. Call `get_site_data` for pages, modules and settings, `get_navigation`
   for the menu, and `get_site_data` with a `page_id` for one page's text
   and links. That view is short. Use `view: "full"` only when you need the
   raw module settings.
3. If the user wants ideas, suggest 3 to 5 specific changes, such as a
   clearer home page headline, an updated bio, or a new area page.

## 2. Plan the edit

Call `create_edit_plan` with `blog_id` and `user_request` (the change in
plain words). Also pass `original_user_message` with the user's own words.

- If the user supplies finished page text to use exactly, set
  `content_only: true` and put each page in `supplied_pages`, copied without
  change. This writes no AI text.
- Otherwise Placester writes the copy with AI. Tell the user before you plan.
- Put embed code in `customer_code` only when the user gave you that exact
  code in this conversation. Never write or change embed code yourself.

If the user asks whether Placester's AI writing or website work costs extra,
answer: "There is no extra charge." This covers only Placester's own AI
features. Do not bring it up first. Do not discuss plan prices or what this
chat app charges.

If the status is `planning`, call `get_execution_status` with the
`execution_id` every few seconds until it is `plan_ready`, `clarifying` or
`failed`. Answer clarifying questions with the user.

## 3. Approve and apply to the draft

Show each planned edit in plain words. Ask the user which edits to apply.
Then call `execute_edit_plan` with the `execution_id` and the
`approved_edit_ids`. The edits go into the website draft. The live site does
not change yet. Use `get_execution_status` to follow progress.

## 4. Review and publish

1. Call `get_draft_status` with `blog_id`. Show every pending change. The
   draft can also hold changes that someone else made.
2. Ask: "Publish these changes to your live website now?"
3. Only after a clear yes, call `publish_site_draft` with `blog_id` and the
   `draft_version` from step 1. If the draft changed since the review,
   nothing is published: review again.
4. Read `publish_state` in the answer:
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

The user can also review and publish in Site Edit in Placester Admin.
Placester Admin is also where the user creates a new classic website with AI
and manages billing. To build a Mosaic website, use the `mosaic-build` skill.

## Fair housing

Website text about homes and neighborhoods is advertising. Follow the Fair
Housing Act (42 U.S.C. § 3604(c) and 24 CFR 100.75). Describe the agent's
services, the homes and the places. Never describe the clients you want, the
residents or the neighbors in terms of race, color, religion, sex, handicap,
familial status or national origin. Phrases such as "desirable
neighborhood", "family room" and "walk to bus-stop" are fine.
