---
name: morning-briefing
description: Give a real estate agent a short start-of-day briefing from their whole Placester account - new leads, tasks due today and overdue, recent website and email activity, and new listings in their area - with the first three things to do. Use when an agent asks "what's on today?", "give me my morning briefing", "what did I miss?", "what's new since yesterday?" or asks for a daily summary. For one person, or only a list of who to follow up with, use the follow-up skill.
argument-hint: "[since when] [area]"
---

# Morning briefing

Give the agent a one-minute read of their day. This skill only reads. It
changes nothing.

## 1. Set the period

Use the time since yesterday morning. On a Monday, use the time since Friday
morning. Use another period if the agent asks for one, and say which one you
used. Use the agent's time zone: `list_tasks` returns it as `time_zone`. Its
`today` and each task's `due_day` are already in that zone. The other times,
such as `due_date` and the activity times, are in UTC, so convert them. If you
do not know the time zone, say which one you used.

## 2. Read the account

Make these calls together. If one fails, give the rest and say what is missing.

1. **New leads:** `search_people` with `entity_type: "lead"`,
   `sort_by: "create_date"`, `sort_dir: "desc"`. Keep the ones whose
   `create_date` is in the period.
2. **Tasks:** `list_tasks` with `status: "overdue"`, and `list_tasks` with
   `status: "open"` and `due_to` set to tomorrow's date. Keep the tasks that
   are due today or late in the agent's time zone. Count each task one time.
3. **Activity:** `list_activities` with no `contact_id`. Keep the events in the
   period. Group them by person. Saved homes, forms and return visits matter
   more than one page view.
4. **New listings:** `search_active_listings` with `sort_field: "list_date"`,
   `sort_direction: "desc"` and `available_only: 1`. Use the area that the
   agent names, or the `operating_areas` in `get_business_profile`. Keep the
   homes whose `list_date` is in the period. If there is no area, skip this
   part and ask for one at the end.

If a list has more records than the first page and the older ones are still in
the period, read the next page.

**Showings and appointments** are not in Placester. If a calendar is also
connected to this assistant, read today's events and add them. If not, leave
the part out. Say one time that a connected calendar would add appointments.

## 3. Write the briefing

Start with one line, such as "2 new leads, 3 tasks due and 1 late."

Then use these parts, in this order. Leave out an empty part, and name the empty
ones together in one line at the end.

1. **Do first:** at most three actions, each with a reason from the data. A new
   lead that nobody contacted comes before a late task. A late task comes before
   a task that is due today.
2. **Appointments**, only from a connected calendar.
3. **New leads:** name, source, what they want, phone or email.
4. **Tasks:** late ones first, with the person's name.
5. **Activity:** the people who did something that matters.
6. **New listings:** at most five, with price, beds, baths and address.

Keep it short enough to read on a phone. Rules for the facts:

- Say what the data shows. A listing's update date does not say what changed,
  so do not call it a price drop.
- "No activity" is a good answer. Do not fill space.
- A listing whose ID starts with `DEMOAI` is a Placester sample home. Leave it
  out, and say that the account shows sample homes until its MLS feed is
  approved.

## 4. Offer the next step

Offer one or two actions that fit the briefing. Do one only when the agent asks:

- review a person and draft a message, with the `follow-up` skill;
- find buyers for the new listings, with the `buyer-match` skill;
- mark a task done with `complete_task`. Name the task and get a yes first.

## Fair housing

Put leads in order by what they did and when, never by race, color, religion,
sex, handicap, familial status or national origin (42 U.S.C. § 3604). Describe
listings by the home and its location, not by who lives there.
