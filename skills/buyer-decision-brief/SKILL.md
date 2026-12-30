---
name: buyer-decision-brief
description: Help one buyer choose between homes they already have in mind - a side-by-side comparison of two to five homes with recent sales near each one, the good and weak points against what the buyer asked for, and the open questions. Use when a real estate agent says "my buyer is torn between these two", "compare these homes for my client", "pros and cons of these houses" or "help them decide which one to offer on". Not for finding homes or planning visits (open-house-tour), and not for pricing a seller's home (listing-presentation).
argument-hint: "[addresses or MLS numbers] [buyer]"
---

# Buyer decision brief

Put the homes one buyer is considering next to each other, with the facts that
help them choose. The buyer decides. You do not.

## 1. Get the homes and the buyer's needs

- **Homes:** two to five, by address or MLS number. If the agent names only
  one, ask which other homes the buyer is considering. With more than five, ask
  which five matter most.
- **Needs:** use what the agent said. If they name the buyer, call
  `search_people`, then `list_notes` and `list_saved_searches` with the
  `contact_id`. Use only what the notes and searches say. If you still do not
  know what matters to the buyer, ask for their top three points, and start with
  the facts while you wait.

## 2. Read each home

Call `get_listing_details` for each home with its `listing_id` or `address`.

If a home is not found, it can be sold, off the market or outside the agent's
MLS feeds. Say so. The agent can give you the facts. Mark each fact that came
from the agent. If the tool suggests other addresses, ask which one is right.
Never use a different home in its place.

Note each home's `status`. If a home is pending or under contract, say so at the
top, because it can change the choice.

A listing whose ID starts with `DEMOAI` is a Placester sample home. Say that it
is not real.

## 3. Read the recent sales near each home

For each home, call `search_sold_listings` with:

- its `postal_code`, or `city` and `state`;
- `close_date_start: "NOW-180DAYS"` and `close_date_end: "NOW"`;
- the same `home_type`;
- beds within one of the home, and square feet within about 20%.

If two homes are in the same area and of a similar size, one search can serve
both. If there are fewer than 3 sales, widen one filter at a time and say which
one. If there are still fewer than 3, show the sales you have and say that they
are too few to compare with.

For each home, give the asking price per square foot, and the range for the
sales. Work out price per square foot only from records with both a price and a
living area.

## 4. Write the brief

1. **In one line:** the main difference between the homes, in facts.
2. **Side by side:** a table with one column for each home: price, beds, baths,
   square feet, price per square foot, lot, year built, home type, days on the
   market and status. `baths` counts the half baths too: 3 `baths` with 1
   `half_baths` is "2.5 baths". Write "not in the listing" for a missing fact.
3. **Recent sales:** for each home, up to 3 sales with address, close date,
   close price and size, and where the asking price is in that range.
4. **Against the buyer's list:** for each need, which homes meet it, which do
   not, and which you cannot tell.
5. **For and against:** two to four points for each home. Every point comes from
   the listing, the sales or the buyer's list. "Asks 6% more per square foot
   than the recent sales" is a point. "Feels homier" is not.
6. **Find out before an offer:** what the listings do not say, such as the age
   of the roof, the fees, the flood zone or why it was on the market so long.

Do not name a winner, an offer price or a future value. If the agent asks which
one you would pick, say which home meets most of the buyer's own points, and
which facts could change that.

Do not work out a monthly payment unless the agent gives the rate, the down
payment, the taxes and the fees. Say that it is an estimate.

## 5. Offer the next step

Offer one or two. Do each one only when the agent asks:

- a version to send to the buyer: shorter, in plain words, with no private notes
  from the CRM. Draft it in the chat. Send nothing from this skill.
- a note on the buyer's record with `create_note`. Show the note first.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). Compare the
homes and their locations as places. Never use race, color, religion, sex,
handicap, familial status or national origin, of the buyer or of the people who
live near a home, as a point for or against it. If the buyer asks what kind of
people live there, or if an area is "safe" or "good for families", do not answer
that. Say where they can look it up for themselves, such as the police
department or the school district. If the buyer named a need, such as "a
ground-floor bedroom", compare the homes on it as they asked.
