---
name: open-house-tour
description: Plan a buyer's open house tour or showing day from the agent's MLS feed. Use when a real estate agent asks which open houses to visit this weekend, wants a tour plan for a buyer, asks for homes that match a buyer's criteria, or wants listing cards to share with a client.
argument-hint: "[area] [budget] [beds] [day]"
---

# Open house tour

Build a short, practical tour plan from the Placester connector. Results come
from the agent's own approved IDX feeds.

## 1. Get the criteria

Collect what the buyer needs before you search. Use what the user already said.
Ask only for what is missing and needed:

- area: a city, neighborhood or ZIP code;
- price range;
- bedrooms and bathrooms;
- the day or date range of the tour;
- "must haves", such as a garage or a first-floor bedroom.

If the user gave arguments with the command, use them: $ARGUMENTS

## 2. Search

1. Call `search_open_houses` with the area and filters.
   - Use `place` for a broad area name, such as a neighborhood or ZIP code. Use
     `locality` for an exact city name and `region_id` for the state code.
   - Set `open_house_filter_start` and `open_house_filter_end` (ISO 8601) to
     the tour day or weekend.
   - Set `only_with_images: 1` when the user wants to share the results.
   - Set `home_type` when the user named a kind of home, such as `condo`.
   - Each open house has a `local` time in the home's time zone. Use that
     text in the plan. Do not convert the times again.
2. If there are few open houses, also call `search_active_listings` with the
   same criteria. Mark those homes as "showing by appointment".
3. For the best 3 to 6 homes, call `get_listing_details` with the
   `listing_id` from the search result. Read the description, features and
   open house times.

The search tools show listing cards with photos in apps that support them.
Do not repeat every field from a card in your text.

## 3. Write the plan

Give the plan in this order:

1. A one-line summary: how many homes match, and the date.
2. A table: time window, address, price, beds/baths, square feet, and one
   line on why the home fits the buyer.
3. A suggested visit order. Group homes by city or ZIP code and by open house
   time. Say that it is an estimate, because you do not have drive times.
4. Questions to ask at each home, based on the listing details. For example,
   the age of the roof or the HOA fee, when the listing does not say.

Show only data that the tools returned. If a field is missing, say "not in
the listing". Do not guess prices, taxes, school ratings or commute times.

## 4. Optional follow-ups

Offer these steps. Do each one only when the user asks:

- Save a note on the buyer's CRM record with `search_people` to find the
  buyer, then `create_note`. Show the note text before you save it.
- Add a reminder with `create_task`.
- Draft a short email to the buyer. Do not send it. Sending email is covered
  by the `email-campaign` skill, and it always needs the user's confirmation.

## Fair housing

When you write about a home or a neighborhood for a client, follow the Fair
Housing Act (42 U.S.C. § 3604(c) and 24 CFR 100.75). Describe the property
and its location as a place. Never describe the buyer you want, the current
residents or the neighbors in terms of race, color, religion, sex, handicap,
familial status or national origin. Do not steer: do not choose or rank homes
or areas by who lives there. Ordinary descriptions such as "master bedroom",
"family room" or "walk to bus-stop" are fine.
