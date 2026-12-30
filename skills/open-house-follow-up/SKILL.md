---
name: open-house-follow-up
description: Follow up after an open house that the agent hosted - turn the sign-in sheet or visitor list into CRM people, notes and follow-up tasks, and draft thank-you emails. Use when a real estate agent pastes or uploads a sign-in sheet, says "I had an open house, here is who came", "add my open house visitors" or "thank the people who came on Sunday". Not for planning which open houses to visit (open-house-tour) or for inviting people before the event (email-campaign).
argument-hint: "[address] [sign-in list]"
---

# Open house follow-up

Take the visitors from an open house to the CRM, with a next step for each one.

## 1. Read the list

Get the address of the open house and the visitor list. The list can be pasted
text, a file or a photo of the sheet. Ask for what is missing.

Show the visitors as a table: name, email, phone, what they said, and
**unclear**. Mark each word that you cannot read with certainty. Never guess a
letter in an email address or a digit in a phone number. Ask the agent.

Call `get_listing_details` with the address, so that the notes and the emails
have the right facts. If the home is not found, use only what the agent says.

## 2. Check who is already in the CRM

For each visitor, call `search_people` with the email in `query`. If there is
no email or no match, search the last four digits of the phone and compare all
the digits, and then search the full name. The CRM keeps a phone number as it was
typed, so a search for the whole number can miss it.

- **Found by email or phone:** use that person. Do not make a new one.
- **Same name only:** show both and ask if it is the same person.
- **Not found:** new person.
- **New, but no email:** the CRM needs an email address. Do not make one up.
  List the person for the agent to call.

## 3. Show the plan and get a yes

Show one table with every visitor: new or already in the CRM, the note, the
task and its due date. Then ask: "Save all of this?" and stop. Save only after
a clear yes to the table. "Add them" in the first message is not that yes,
because the agent has not seen the table yet. If the agent changes a row, show
that row again.

Suggested tasks. The agent can change them:

- asked for a showing or an offer: call on the next business day;
- is looking, with no clear next step: email or call in 2 to 3 days;
- has a home to sell: call on the next business day about a valuation;
- already has an agent: a note, and no task. Do not try to win that person.
- a neighbor or only curious: a note, and no task.

## 4. Save

For each visitor, in this order:

1. New: `create_person` with `entity_type: "lead"`, `first_name`, `last_name`,
   `email`, `phone` and a `lead_type` of buyer or seller if they said it. Use
   the `person_id` that it returns as the `contact_id` below. Already in the
   CRM: keep their record as it is.
2. `create_note` with the `contact_id`, the subject "Open house: [address]" and
   what they said. Put the date of the visit in the note.
3. `create_task` with the `contact_id`, a `subject`, a `due_date` and a
   `task_type`, such as call or email. Give the due date a time and the agent's
   UTC offset, such as `2026-11-02T09:00:00-05:00`. A date alone is saved as
   9:00 AM in the account's time zone.

If a call fails, go on with the next visitor. At the end, report the real
result: how many people are new, how many notes and tasks are saved, and each
failure by name. Do not send a failed call again before you check with
`search_people` that the first one did not work.

Write in a note only what helps the agent with the sale. Leave out remarks about
a visitor's race, color, religion, sex, handicap, family or national origin.

## 5. Draft the thank-you emails

Offer to draft them. Write one short email for each group, such as buyers and
neighbors: thank them, name the home, answer a question they asked if the listing
has the answer, and give one next step. Leave out visitors who already have an
agent, and anyone who asked for no email.

Draft in the chat. Send nothing from this skill. If the agent wants Placester to
send them, use the `email-campaign` skill, which shows the final email and the
recipients and asks first.

A listing whose ID starts with `DEMOAI` is a Placester sample home. Say so, and
do not draft a client email about it.

## Fair housing

Give every visitor the same service. Do not choose who gets a follow-up, or
suggest a different home or area, because of race, color, religion, sex,
handicap, familial status or national origin (42 U.S.C. § 3604 and 24 CFR
100.75). In an email, describe the home and its location, never the residents,
the neighbors or the buyer you want. Phrases such as "family room" and "walk to
bus-stop" are fine.
