---
name: market-snapshot
description: Build a market snapshot of one area from recent sold homes and active listings in the agent's MLS feed - median and average sale price, price per square foot, price range, and current inventory - or a monthly market report that compares the month with the one before and saves it as a draft blog post. Use when a real estate agent asks how the market is doing in an area, asks for comps or sold prices, wants numbers for a newsletter or a client conversation, or says "do my monthly market update". To compare two or more areas with each other, use town-compare.
argument-hint: "[city or ZIP] [property type] [last N days or month]"
---

# Market snapshot

Summarize recent sales in an area from the Placester connector, with honest
limits. This is a summary of MLS data, not an appraisal and not a CMA for a
specific home. Use the `listing-presentation` skill for one specific home.

## 1. Define the area and the period

Confirm these values. Use sensible defaults and say what you used:

- area: a city, ZIP code or county;
- property type: default to residential;
- the period: default to the last 90 days. For a monthly report, use section 5;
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

## 5. The monthly report

Use this when the user asks for a monthly update or report, or asks how a month
compares with the one before.

**Periods.** Use the last full calendar month, unless the user names another.
Compare it with the month before, and with the same month one year earlier,
because sales change with the season. Run `search_sold_listings` one time for
each period with the same place, `home_type` and filters, and change only
`close_date_start` and `close_date_end`. Give the first and the last day as
dates, such as `2026-11-01` and `2026-11-30`.

**What to compare.** The number of sales, the median sale price and the median
price per square foot, each with the change as a number and a percentage.

- If a period has fewer than 5 sales, do not give its median or a percentage.
  Offer a longer period, such as three months against the three months before, or
  a larger area. Use the same one for all periods.
- If a period has 5 to 15 sales, give the change, and say that a few sales can
  cause it.
- Some sales of the last few weeks can reach the MLS late. If the month ended
  less than two weeks ago, say that its count can still go up.
- The connector shows only the homes for sale today, not the number a month ago.
  Give today's number with its date. Compare it with last month only if the user
  gives you last month's report.
- If a year ago has no sales in the feed, leave that comparison out and say so.

Say what changed, not why. Do not write "a buyer's market", "prices are falling"
or a forecast from one month of sales.

**Save it as a draft post.** Write the report for clients: a title with the area
and the month, the main facts, the table, a short explanation in plain words, the
line "Based on sales in the MLS feed, as of [date]", and one call to action.
Leave out the addresses of single sales, because some MLSs limit what an agent
can publish about them. Show the post. Then:

1. Call `list_sites` for the `blog_id`. If there is more than one site, ask.
2. Call `create_blog_post` with `title`, `content` (HTML), an `excerpt` and the
   `categories` the user wants, such as "Market updates". If the user already
   asked for a saved draft, save it. If not, ask first.
3. Say that it is an unpublished draft. To publish or schedule it, use the
   `blog-post` skill, which asks first.

Numbers from listings whose ID starts with `DEMOAI` come from Placester sample
homes. Say so, and put "Sample data" in the title of the post.

## Fair housing

If the user wants the snapshot as client-facing copy (an email, a post or a
flyer), follow the Fair Housing Act (42 U.S.C. § 3604(c) and 24 CFR
100.75). Describe homes, prices and places. Never describe an area, its
residents or the buyers you want in terms of race, color, religion, sex,
handicap, familial status or national origin. Neutral phrases such as
"desirable neighborhood" or "quiet streets" are fine.
