---
name: market-snapshot
description: Build a market snapshot from recent sold homes and active listings in the agent's MLS feed - median and average sale price, price per square foot, price range, and current inventory. Use when a real estate agent asks how the market is doing in an area, asks for comps or sold prices, or wants numbers for a newsletter, a blog post or a client conversation.
argument-hint: "[city or ZIP] [property type] [last N days]"
---

# Market snapshot

Summarize recent sales in an area from the Placester connector, with honest
limits. This is a summary of MLS data, not an appraisal and not a CMA for a
specific home. Use the `listing-presentation` skill for one specific home.

If the user gave arguments with the command, use them: $ARGUMENTS

## 1. Define the area and the period

Confirm these values. Use sensible defaults and say what you used:

- area: a city, ZIP code or county;
- property type: default to residential;
- the period: default to the last 90 days;
- optional filters: bedrooms, price band or square feet.

## 2. Get the data

1. Call `search_sold_listings`:
   - `city` and `state`, or `postal_code`, or `county`;
   - `close_date_start` (for example `NOW-90DAYS`) and `close_date_end`
     (`NOW`);
   - `home_type` when the user asked about one kind of home (`single_family`,
     `condo`, `townhouse`, `multi_family`, `manufactured`, `land`);
   - leave `purchase_types` unset for sales. Rentals are left out by default.
     Set `purchase_types: "rental"` only for a rent report;
   - `limit` up to 100, and page with `offset` when there are more results.
   - Use the `price_stats` and `note` in the result. The note says how many
     records were scanned and how many duplicates were removed.
2. Call `search_active_listings` for the same area and filters, to see the
   current inventory and the asking prices. Use the same `home_type`, and
   `purchase_types: "buy"` so that rentals do not lower the asking prices.
3. If a search returns 0 results and includes `feed_coverage`, tell the user
   which areas the MLS feed covers. Do not invent numbers for the area.

## 3. Calculate

Calculate only from the records the tools returned:

- the count of sales;
- the median and average close price;
- the low and high close price;
- the median price per square foot, only from records that have both a close
  price and a living area;
- the count of active listings and their median asking price;
- days on market, only if the records include it.

Show the count of records behind each number. Leave out a number when it
comes from fewer than 5 records, and say why.

## 4. Present

1. Three to five bullets with the main facts.
2. A small table of the numbers above.
3. Up to 5 example sales: address, close date, close price, beds/baths and
   square feet.
4. Caveats, in plain words:
   - the data covers only the MLS feeds on this Placester account;
   - small samples move a lot from month to month;
   - a median is not a home's value; a home's value needs a CMA or an
     appraisal.

Do not predict prices. Do not describe an area as "up and coming",
"declining" or similar. Report the numbers.

## Fair housing

If the user wants the snapshot as client-facing copy (an email, a post or a
flyer), follow the Fair Housing Act (42 U.S.C. § 3604(c) and 24 CFR
100.75). Describe homes, prices and places. Never describe an area, its
residents or the buyers you want in terms of race, color, religion, sex,
handicap, familial status or national origin. Neutral phrases such as
"desirable neighborhood" or "quiet streets" are fine.
