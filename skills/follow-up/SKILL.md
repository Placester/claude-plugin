---
name: follow-up
description: Follow up on a lead or contact in the Placester CRM - find the person, read their notes, tasks, saved searches and website activity, then suggest the next step, draft a message, and add a note or task. Use when a real estate agent asks who to follow up with, asks about a lead by name, wants a summary of a contact, is about to call someone and wants a quick brief, or wants to log a call.
argument-hint: "[person name, email or phone]"
---

# Lead follow-up

Help the agent take the next useful step with one person, or pick the people
who need attention first.

## 1. Find the person

- For a named person, call `search_people` with `query` (a name, email or
  phone). If more than one person matches, list them and ask which one.
- For "who should I follow up with", call `search_people` with
  `entity_type: "lead"`, sorted by newest (`sort_by`, `sort_dir: "desc"`),
  and filter by `status` when the user names one. Each person has
  `last_active`: put people who were active recently, or never contacted,
  first. Read notes and tasks only for the people you put on the list.

## 2. Read the history

For the chosen person, use their `contact_id` (the person ID):

1. `get_person_details` for contact data, status, source and assigned agent.
2. `list_notes` for the latest notes.
3. `list_tasks` with `status: "open"` and then `status: "overdue"`.
4. `list_saved_searches` with `contact_id` for their saved searches and
   alert frequency.
5. `list_activities` with `contact_id` for recent page views, saved
   properties, email opens and form submissions.

## 3. Summarize and suggest

Give a short brief:

- who the person is and where they came from;
- the last contact, from notes and activity;
- open and overdue tasks;
- what they look at: areas, price range and saved properties;
- one recommended next step, with a reason.

**Before a call.** If the agent is about to call or meet the person, give a
shorter brief that they can read in 20 seconds, and nothing else:

1. **Who:** name, buyer or seller, and how they came to the agent.
2. **Last time:** the date and what was said or promised.
3. **Since then:** the one or two most useful things they did, with dates.
4. **Open:** a late or open task about them.
5. **Ask:** two questions that move things forward, from what is missing in
   their record.
6. **Phone:** the number to call.

If there is no earlier contact, say "First call". Do not fill a line that has no
data. Do not tell the agent to say "I saw you looked at this home": it can feel
like watching. Suggest a question in its place, such as "Which areas are you
looking at now?". After the call, offer to save a note and the next task.

When their activity shows clear interest, you can call
`search_active_listings` with matching criteria and `available_only: 1`, and
suggest 2 or 3 homes to send. A home under contract is not a good suggestion.

## 4. Act, with confirmation

Show the exact text first. Write only after the user says yes.

- `create_note` with `contact_id`, a short `subject` and the `note` text.
- `create_task` with `contact_id`, a `subject`, an optional `due_date`
  and a `task_type` such as call or email. Give the due date a time and the
  agent's UTC offset, such as `2026-11-02T09:00:00-05:00`. A date alone is
  saved as 9:00 AM in the account's time zone.
- `complete_task` when the user says a task is done.
- `update_saved_search` to change a saved search's filters or alert
  frequency (`none`, `daily` or `weekly`). Show the current and the new
  values first. `filters` replaces the whole filter list. This connector
  cannot create a new saved search; the agent can create one in Placester
  Admin.
- `update_person` to change a status or contact field. Show the change
  first.

Draft follow-up emails and texts in the chat. Do not send them. If the user
wants Placester to send an email, use the `email-campaign` skill, which
always asks for confirmation.

Never call `delete_people` or `delete_saved_searches` unless the user asks
for that deletion by name, and confirms it after you show what will be
deleted.

## Fair housing

Messages about homes must follow the Fair Housing Act (42 U.S.C. § 3604(c)
and 24 CFR 100.75). Describe the property and its location. Never describe
the residents, the neighbors or who "fits" a home in terms of race, color,
religion, sex, handicap, familial status or national origin, and do not
steer a person toward or away from an area for those reasons. Phrases such as
"family room" or "walk to bus-stop" are fine.
