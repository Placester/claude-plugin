---
name: listing-presentation
description: Prepare for a seller listing appointment or a pricing conversation about one home - the subject property, nearby sold comparables, the active competition, and a draft listing description. Use when a real estate agent says they have a listing appointment, asks for comps for an address, asks how to price a home, or wants a listing description written.
argument-hint: "[address]"
---

# Listing presentation

Prepare a one-page brief for one home. It supports the agent's judgment. It
is not an appraisal.

If the user gave arguments with the command, use them: $ARGUMENTS

## 1. The subject property

1. Call `get_listing_details` with the `address`. If it is an active or
   recent listing, you get its facts.
2. If the home is not in the feed, ask the user for: beds, baths, square
   feet, lot size, year built, condition and notable features.

## 2. Comparable sales

1. Call `search_sold_listings` near the home:
   - `postal_code` or `city` and `state`;
   - beds within one of the subject, and square feet within about 20%;
   - `close_date_start: "NOW-180DAYS"`, `close_date_end: "NOW"`;
   - `home_type` that matches the subject, such as `single_family` or `condo`.
2. If there are fewer than 3 results, widen one filter at a time and say
   which filter you widened.
3. Pick the 3 to 6 closest matches. For each one, show the address, close
   date, close price, beds/baths, square feet and price per square foot.

## 3. Active competition

Call `search_active_listings` with the same area, similar size, the same
`home_type` and `purchase_types: "buy"`. Show the
homes a buyer would compare against: asking price, size and days on market
when present.

## 4. The brief

1. The subject's facts.
2. The comps table and a price-per-square-foot range from the comps.
3. A suggested price band, as a range, with the math that leads to it, and
   the adjustments you could not make (condition, updates, view, lot).
4. The active competition.
5. Talking points for the seller: three strengths and three risks.
6. A draft listing description of 120 to 180 words, if the user asks for one.

State clearly that the agent sets the price and that the brief is based only
on the MLS data on this Placester account.

## Fair housing

The listing description is an advertisement. Follow the Fair Housing Act
(42 U.S.C. § 3604(c) and 24 CFR 100.75):

- Describe the property: rooms, size, features, condition, and the location
  as a place (a street, a neighborhood name, a neutral landmark).
- Never describe the buyer you want, the current residents or the neighbors
  in terms of race, color, religion, sex, handicap, familial status or
  national origin. Do not write "perfect for a young couple" or "great for
  families"; write "three bedrooms" or "fenced yard".
- Phrases such as "master bedroom", "family room", "mother-in-law suite",
  "walk-in closets" and "walk to bus-stop" describe the home and are fine.
