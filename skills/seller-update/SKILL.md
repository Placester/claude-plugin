---
name: seller-update
description: Write the regular progress report for the owner of a home that the agent already has on the market - new competing listings, homes that sold or changed near it, days on the market, and what is different since the last report. Use when a real estate agent asks for "an update for my seller", "a weekly seller report", "what should I tell the owner of 12 Oak St" or "what changed around my listing since last time". For winning a listing or setting the first price, use listing-presentation. For numbers about a whole area, use market-snapshot.
argument-hint: "[address or MLS number] [since when]"
---

# Seller update

Tell an owner what happened around their home since the last report, in a page
that takes two minutes to read.

## 1. Find the listing and the last report

1. Call `get_listing_details` with the address or the MLS number.
2. The listing data does not name the listing agent. If the agent did not say
   "my listing" or "my seller", ask "Is this your listing?" and wait.
3. If you know the owner's name, call `search_people`, then `list_notes` with
   the `contact_id`. Look for a note with the subject "Seller update". It holds
   the numbers of the last report.
4. **Period:** from the date of the last report. If there is none, use the last
   14 days, and say that this is the first report, so there is nothing to
   compare with yet.

If the home is not found, ask for its price, beds, baths, square feet, home type
and ZIP code. It can be under a new MLS number, or off the market.

A listing whose ID starts with `DEMOAI` is a Placester sample home. Say that the
report is only an example, and do not write it as a message to a real owner.

## 2. Get the numbers

Use the same area and filters as the last report, if there was one. If not: the
same ZIP code or town, the same `home_type`, beds within one, and a price within
about 15%. Say which filters you used.

- **Competition now:** `search_active_listings` with these filters,
  `purchase_types: "buy"`, `sort_field: "list_date"` and
  `sort_direction: "desc"`. Leave out the owner's own home. Count the homes, and
  keep the ones whose `list_date` is in the period as new.
- **Under contract:** in the same results, the homes with a pending, contingent
  or under contract `status`. Do not count them as homes for sale.
- **Sold:** `search_sold_listings` with the same area, type and size,
  `close_date_start` at the start of the period and `close_date_end: "NOW"`. Do
  not filter by price here. Compare the close price with `ListPrice` only when
  the record has both.
- **If nothing sold in the period,** say so, and show the sales of the last 90
  days as background.

What this data cannot tell you. Do not guess it:

- the number of showings, and what visitors said. Ask the agent, and add it;
- the total number of people who viewed the listing online. Ask the agent for
  the numbers from their MLS or the listing sites;
- the old price of another home. The search shows only the price now. Report a
  price change only if the last report holds the old price.

## 3. Write the report

1. **In short:** two or three sentences: what changed, and what it means for
   this home.
2. **Your home:** price, days on the market, status, and the showings and
   comments that the agent gave you.
3. **New competition:** up to 5 homes: address, price, size, list date, and one
   fact that differs from the owner's home.
4. **Sold or under contract:** up to 5 homes, with price and date.
5. **Since the last report:** each number then and now. Leave this part out of a
   first report.
6. **What we do next:** the agent's plan. Suggest one or two actions with the
   reason in the numbers, and mark them for the agent to accept or change.

Rules:

- Tell the truth when the news is bad. Say it plainly, with the number.
- Never tell the owner that the price is wrong. Show the agent the numbers, and
  let the agent decide about a price change. Put a suggestion about the price
  in a separate note to the agent, not in the report.
- Do not name another home's owner or agent, and do not criticize another home.
- Give no forecast and no promised sale date.

## 4. Save the numbers for next time

Offer to save a note on the owner's record, so that the next report can compare.
Show the note, get a yes, then call `create_note` with the `contact_id`, the
subject "Seller update" and: the date, the address, the filters, the owner's
price, the number of competing homes with their addresses and prices, and the
number of sales. If the owner is not in the CRM, say so, and give the agent the
note to keep.

Offer a task for the next report with `create_task`. Give the due date a time
and the agent's UTC offset, such as `2026-11-02T09:00:00-05:00`.

Send nothing from this skill. The agent can copy the report. If they want
Placester to send it, use the `email-campaign` skill, which shows the final
email and asks first.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). Describe
homes, prices and places. Do not describe the visitors, the likely buyers or the
neighbors by race, color, religion, sex, handicap, familial status or national
origin, even if a visitor comment does. If the owner asks to attract or avoid a
kind of buyer, tell the agent that the law does not allow it.
