---
name: buyer-match
description: Match listings to the people in the agent's CRM - compare new listings, or one home, with the saved searches of all their buyers, then draft a message to each match. Use when a real estate agent asks "who would want this listing?", "do any of my buyers match?", "which buyers should see the new listings?" or "match my buyers to what came on the market", or wants a digest or a short list of new listings for each client, or for one client by name ("anything new for Maria this week?"). It starts from the whole buyer list. To plan home visits for one buyer, use the open-house-tour skill.
argument-hint: "[address, or area and period]"
---

# Buyer match

Find which buyers in the CRM fit which homes, and draft the messages.

## 1. Read what the buyers want

Call `list_saved_searches` with `searchtype: "all"` and no contact. It returns
the searches of the whole account, each with a contact name, email and
`criteria`. If `total_num` is more than the records you have, page with
`offset` until you have all of them. For a large account, tell the agent how
many you read.

If the agent names a buyer who has no saved search, call `search_people`, then
`list_notes` with that `contact_id`, and use only what the notes say that they
want. If there are no saved searches at all, say so. Offer to match the buyers
that the agent names.

If a search result has a `note` that says its values disagree, show the two
values and ask which one is right.

## 2. Get the homes

- **One home:** call `get_listing_details` with its `address` or `listing_id`.
- **New listings:** for each different area in the saved searches, call
  `search_active_listings` with that area, `available_only: 1`,
  `sort_field: "list_date"` and `sort_direction: "desc"`. Use the last 7 days
  unless the agent gives a period, and keep only the homes whose `list_date` is
  in it. Put two buyers with the same area in one search.

If no home is new in the period, say so, and offer a longer period. If a search
finds nothing and returns `feed_coverage`, the MLS feed does not cover that
area. Say so.

A listing whose ID starts with `DEMOAI` is a Placester sample home. You can show
it as an example, but say that it is not real, and never draft a message about it
to a client.

## 3. Match

Compare each home with each buyer's criteria: area, price, beds, baths, home
type and size.

- **Match:** the home meets every criterion that you can check.
- **Close:** it misses one criterion by a little, such as a price up to 5% over
  the limit. Always say which one it misses.
- Do not show the rest.

Match only on what the buyer asked for. Never add a guess about the person.

`baths` counts the half baths too: 3 `baths` with 1 `half_baths` is "2.5 baths".
If a buyer asked for 3 baths, that home is close, not a match.

Show a table: buyer, home, price, beds and baths, and why it fits. Put full
matches first. Then say in one line how many buyers had no match. If a criterion
is not in the listing data, write "not in the listing". Do not count it as met.

Before you suggest a message, call `list_notes` for each matched buyer. A note
can say that the person already bought, or asked for no contact. Leave that
person out and say why.

### If the agent wants a digest for each client

Group the result by buyer, not by home. Give each buyer their own part:

1. the name, and what they asked for in one line;
2. **New for them:** up to 5 homes that match, newest first: address, price,
   beds and baths, list date and the reason it fits;
3. **Close:** up to 2 homes, with the one thing that each one misses;
4. **Next step** for the agent, such as "send these two" or "call: nothing new
   in 30 days, ask if the budget changed".

Put buyers with new matches first. Name the buyers with nothing new in one line
at the end. For more than 10 buyers with matches, show the first 10 and offer
the rest. If the agent names one client, make the digest for that person only.

A part of the digest is for the agent. If the agent wants to send it, write the
client's version as in section 4: no notes from the CRM, and no other client's
name.

## 4. Draft the messages

Offer to draft. For each buyer, write one short, personal message about at most
three homes: the address, the price, and the reason it fits their search. Give
only facts from the listing. Do not promise that a home is still available.

Draft in the chat. Send nothing from this skill. If the agent wants Placester to
send the email, use the `email-campaign` skill, which shows the final email and
the recipients and asks first. Placester cannot send a text message from here.
The agent can copy the text.

After the agent sends a message, offer to save a note with `create_note`. Show
the note first.

This connector cannot create a saved search. The agent can create one in
Placester Admin.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). Choose homes
for a person only by the criteria that they gave. Never match, leave out or
steer a person because of race, color, religion, sex, handicap, familial status
or national origin, and do not guess these from a name. In a message, describe
the home and its location, never the residents or the neighbors. Phrases such as
"family room" and "walk to bus-stop" are fine.
