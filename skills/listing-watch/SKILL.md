---
name: listing-watch
description: Set up listing alerts for one client - save their search on the agent's Placester website and email them new matching homes every day or every week - and change, pause or stop those alerts. Use when a real estate agent says "send Maria new listings automatically", "set up a listing alert", "save this search for my buyer", "notify my client when something comes up", or asks to change or stop a client's alerts. To look at new homes now without setting up emails, use buyer-match or open-house-tour.
argument-hint: "[client] [area] [budget] [daily or weekly]"
---

# Listing watch

Save a client's search, and let Placester email them the new homes that match.
Alerts go to a real person, so agree on everything first.

## 1. Find the client and the website

1. Call `search_people` with the name or email. If two people match, ask which
   one. If nobody matches, offer to add the person with `create_person`, and ask
   for the email address.
2. Read `list_notes` for that person. If a note says that they already bought or
   asked for no contact, say so and stop.
3. Call `list_sites`. A saved search belongs to a website, and its `id` is the
   `site_id`. The `blog_id` does not work here. If there is more than one site,
   ask.
4. Call `list_saved_searches` with the `contact_id`. If the person already has a
   search for the same area, offer to change it. Do not make a second one.

## 2. Agree on the search

Get the area, the top price, the beds and the kind of home. Use what the notes
and the agent already say, and ask only for what is missing. Then call
`search_active_listings` with the same criteria and say how many homes match
today.

- **No match, or very few:** say that the client can wait a long time for an
  email. Offer one wider limit.
- **More than about 100:** the emails can be long. Offer one more limit.

Put each limit in `filters` as a `filter_name` and a `filter_value`:

| The client wants | `filter_name` |
|---|---|
| Towns or cities | `filter_city_names`, with `region_id` for the state |
| ZIP codes | `filter_zips` |
| Price | `min_price`, `max_price` |
| Beds, baths, size | `min_beds`, `min_baths`, `min_sqft` |
| Kind of home | `property_type` |
| To buy or to rent | `purchase_types`: `buy` or `rent` |
| A pool, a basement, a fireplace, new construction | `has_swimming_pool`, `has_basement`, `has_fireplace`, `new_construction`, each with `yes` |

Put commas between two or more towns or ZIP codes. If the tool refuses a name,
leave that limit out, and tell the agent that the alert cannot use it.

## 3. Show the plan and get a yes

Show, in this order: the client's name and email, the search in plain words, how
often the emails go out (`daily` or `weekly`), the website, and the personal
message if there is one. Offer a personal message of one or two sentences. It
goes in every alert, so do not write a date or "this week" in it.

Say these three things:

- The first email can go out in about 5 minutes.
- The emails are about new listings only, not price drops. There are no instant
  alerts.
- Each email goes to the client, not to the agent.

Then ask: "Turn on [daily or weekly] emails to [name] at [email]?" and stop.
Turn alerts on only after a clear yes. If the agent wants only to keep the
search, save it with `notifications` set to `none`.

## 4. Save it

Call `create_saved_search` with the `contact_id`, the `site_id`, the `filters`, a
clear `savedsearch_name`, the `notifications` and the `personal_message`.

Say that the alerts are on only if the answer has `alerts.scheduled` as true. If
the tool refuses, nothing is saved. Give the reason in plain words: the website
is not live or has no MLS connection, or the client has no email address or
unsubscribed. Do not try to go around an unsubscribe.

Give the agent the `permalink`, which shows the same search on the website.
Offer to save a note on the client's record with `create_note`.

## 5. Change or stop alerts

Find the search with `list_saved_searches`, show the current and the new values,
and get a yes. Then call `update_saved_search` with its `id`.

- **Change the search:** the new `filters` replace all the old ones. Send the full
  set, with the limits that stay the same.
- **Change how often:** `notifications` as `daily` or `weekly`.
- **Pause or stop:** `notifications` as `none`. The search stays. This is better
  than a deletion.
- **Delete:** use `delete_saved_searches` only when the agent asks to delete the
  search, and after you name it and get a yes.

If a client wants the emails to stop, do it for that client the same day.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). Build the search only from
the criteria that the client gave. Do not add or remove an area because of race,
color, religion, sex, handicap, familial status or national origin, and do not
guess these from a name. In the personal message, describe homes and places.
