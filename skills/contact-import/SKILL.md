---
name: contact-import
description: Add a list of people to the agent's Placester CRM from a spreadsheet, a file or pasted text - tidy the columns, find the people who are already there, show the result, and save only after the agent approves it. Use when a real estate agent says "import my contacts", "add this spreadsheet to my CRM", "here are my past clients, put them in Placester" or "move my contacts from my old CRM". For the sign-in sheet of an open house, use open-house-follow-up. For one person or a note about them, use follow-up.
argument-hint: "[file or pasted list]"
---

# Contact import

Bring a list into the CRM with no duplicates and no surprises.

## 1. Read the list

Accept a file, a pasted table or plain text. Count the rows, and say what you
found: "42 people, 39 with an email".

Match the columns to these fields. The CRM takes nothing else from this skill:

- first name, last name, email, phone;
- type: lead or contact, and buyer, seller or renter;
- lowest and highest price, and ZIP codes of interest;
- everything else that matters, such as a past address or how they met, goes
  into one note.

If a column is not clear, ask. Split a full name into first and last. Trim
spaces. Never guess a letter in an email or a digit in a phone number. Do not
put a government ID, a bank or card number, a birth date or health details into
the CRM. Leave them out and say so.

**Permission.** Ask one time: "Are these people you know or who gave you their
details?" Import only then. If the list was bought, copied from a website or
taken from another company without permission, do not import it. Say why: these
people did not agree to hear from the agent. If a row says "do not contact" or
"unsubscribed", leave it out, unless the agent wants the record with a note that
says so.

## 2. Check the list and the CRM

**In the list:** put rows with the same email together. If their details differ,
show both.

**In the CRM:** for each person, before anything is saved, because the CRM does
not refuse a second record with the same email:

1. `search_people` with the email in `query`.
2. No match: search the last four digits of the phone number, and compare all
   the digits. The CRM keeps a phone number as it was typed, so a search for the
   whole number can miss it.
3. No match: search the full name.

Sort every row into one of these:

- **New:** no match.
- **Already there:** the same email or phone. Do not make a new record. If the
  list has a detail that the CRM does not, offer to add it.
- **Ask:** only the name matches, or the email matches a different name.
- **Cannot add:** no email address. The CRM needs one. Do not make one up.

**Email campaigns that are on:** call `list_drip_campaigns`. If a campaign has
`trigger_on: true`, tell the agent its name: new people in the CRM can start to
get its emails on their own. Ask if that is what they want. If not, stop until
the agent turned it off in Placester Admin, or asks you to turn it off.

With more than 50 people, check and save in groups of 25, and tell the agent
where you are after each group.

## 3. Show the plan and get a yes

Show the totals first: new, already there, ask, cannot add. Then the table: name,
email, phone, type, the note and the result of the check. For a long list, show
the first 20 rows and every row in **ask** and **cannot add**, and offer the
rest.

Use `contact` for past clients, friends and vendors, and `lead` for people who
may buy, sell or rent now. Ask if the list does not say. One answer can cover
the whole list.

Then ask: "Add these [number] people to your CRM?" and stop. Save only after a
clear yes to this plan. "Import this" in the first message is not that yes,
because the agent has not seen the result of the check.

## 4. Save

For each new person:

1. `create_person` with `entity_type`, `first_name`, `last_name`, `email` and
   `phone`, and `lead_type`, `price_lower_bound`, `price_upper_bound` and
   `interested_in_zip_codes` if the list has them.
2. If there is a note, `create_note` with the new `person_id` as the
   `contact_id`, the subject "Imported contact" and the text.

For a person who is already there, use `update_person` only for the changes that
the agent approved. Show the old and the new value first.

If a call fails, go on with the next person. Before you try a failed one again,
search for the email, because the first try can have worked. If 3 calls in a row
fail, stop and tell the agent how far you got.

This connector cannot add tags. If the agent wants a group for this list, they
can tag the people in Placester Admin.

## 5. Report

Give the real result: how many were added, updated and skipped, and each failure
by name with its reason. Say that no email was sent by this import, unless a
campaign from step 2 is on. If something is wrong, `delete_people` can remove
the new records: name them and get a yes first.

Offer one next step, such as choosing who to call first with the `follow-up`
skill.

## Fair housing

Import people by what they asked for, never by who they are. Do not save or sort
by race, color, religion, sex, handicap, familial status or national origin (42
U.S.C. § 3604 and 24 CFR 100.75), and do not guess these from a name. If the
list has a column for one of them, leave it out and say so.
