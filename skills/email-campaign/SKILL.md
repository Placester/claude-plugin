---
name: email-campaign
description: Draft and manage Placester email marketing - a weekly new-listings email, a market update, an open house invitation, reusable email templates, and drip campaigns. Sends an email blast only after explicit confirmation. Use when a real estate agent asks to email their contacts, write a newsletter, build a drip campaign, or create an email template.
argument-hint: "[topic or audience]"
---

# Email campaign

Write good real estate email, save it in Placester, and send it only when the
user clearly says to send.

If the user gave arguments with the command, use them: $ARGUMENTS

## Safety rules

- `send_email_blast` sends real email to real people. It cannot be undone.
  Before you call it, show the user the subject, the full body, the number
  of recipients and their names, and ask "Send this now?". Call it only after
  a clear yes for that exact email. A yes to a draft is not a yes to send.
- Turning a drip campaign on (`update_drip_campaign` with `active: true`)
  starts sending email. Confirm it the same way.
- `delete_email_template` and `delete_drip_campaign` remove data. Call them
  only when the user names the item and confirms.

## 1. Plan the email

Agree on these points before you write:

- the purpose: new listings, open house invitation, market update or a
  personal check-in;
- the audience: find recipients with `search_people` (by `tags`, `status`,
  `lead_source` or a name). You need their contact IDs.
- the content source: listings from `search_active_listings` (use
  `available_only: 1` and `sort_field: "list_date"` for "new listings") or
  `search_open_houses`, market numbers from the `market-snapshot` skill, or
  the user's own text.

## 2. Write

- A subject line under 60 characters.
- A short HTML body: a greeting, 3 to 5 listings or points, one clear call to
  action, and the agent's sign-off. Use simple `<p>`, `<h2>`, `<ul>` and
  `<a>` tags.
- Use only facts from the tools. Link to listing pages only when the tool
  result gives the address.

Show the draft and revise it until the user approves it.

## 3. Save or send

- Reusable email: `create_email_template` with `name`, `subject`, `body` and
  `template_type` (`email`, `autoresponder` or `email_blast`). Edit with
  `update_email_template`. Look up templates with `list_email_templates`
  and `get_email_template`.
- Drip campaign: create each template first, then call
  `create_drip_campaign` with `name` and `steps` (each step has a
  `template_document_uuid` and a `wait` in `days`, `weeks` or `months`).
  The campaign is created turned off. Read campaigns with
  `list_drip_campaigns` and `get_drip_campaign`.
- One-time send: after confirmation, call `send_email_blast` with
  `contact_ids` (comma-separated), a `name` for the blast, `subject` and
  `body`. Tell the user the blast is queued, and that `list_email_blasts`
  shows past blasts.

## Fair housing

Email about homes is advertising. Follow the Fair Housing Act (42 U.S.C.
§ 3604(c) and 24 CFR 100.75). Describe the homes and their locations.
Never describe the buyers you want, the residents or the neighbors in terms
of race, color, religion, sex, handicap, familial status or national origin.
Do not pick recipients, or leave people out, because of those
characteristics. Ordinary phrases such as "master bedroom", "family room"
and "walk to bus-stop" are fine.
