---
name: town-compare
description: Compare two or more towns, neighborhoods or ZIP codes side by side on prices, homes for sale, home types, recent sales and local places such as parks, transit and schools by name. Use when a real estate agent asks "how does Hingham compare with Norwell?", "which of these areas gives my buyer more for 600k?", "compare these three towns" or wants an area comparison for a relocation client. For the numbers of one area, use the market-snapshot skill. For two or more specific homes, use the buyer-decision-brief skill.
argument-hint: "[area 1] vs [area 2] [budget] [home type]"
---

# Town compare

Compare areas with the same measures for each one, so that the client can
choose. Report facts. Do not say which area is better.

## 1. Set the comparison

Agree on these. Use the defaults and say what you used:

- two to five areas, each with its state. If the agent names only one, ask what
  to compare it with;
- the home type and size: all homes for sale, unless the agent says more;
- the budget, if there is one;
- the period for sales: the last 180 days.

Use exactly the same filters and dates for every area. If you must change a
filter for one area, change it for all.

## 2. Get the numbers

For each area:

1. **Recent sales:** `search_sold_listings` with `city` and `state` or
   `postal_code`, `close_date_start: "NOW-180DAYS"`, `close_date_end: "NOW"` and
   the `home_type` if one is set. Use `price_stats` for the count, the median
   and the middle range (`p25` to `p75`).
2. **Homes for sale:** `search_active_listings` with `locality` and `region_id`
   or `postal`, `purchase_types: "buy"`, `available_only: 1` and the same
   filters. `total_results` is the number for sale.
3. **Median asking price:** call the same search again with
   `sort_field: "price"`, `sort_direction: "asc"`, `search_num_results: 1` and
   `search_start_offset` at half of `total_results`, rounded down. The price of
   that home is close to the median. With 25 homes or fewer, read them all.
4. **Home types:** if no type is set, repeat the count for `single_family`,
   `condo`, `townhouse` and `multi_family` with `search_num_results: 1`.
5. **In budget:** if there is a budget, the count of homes for sale with
   `max_price`.

If a neighborhood name finds nothing, try it as `place` for homes for sale, and
ask for its ZIP code for the sales.

If a search returns 0 results and `feed_coverage`, the agent's MLS feed does not
cover that area. Say so, and leave its numbers empty. Do not fill them from
another source, because they would not compare.

If the results are listings whose ID starts with `DEMOAI`, they are Placester
sample homes. Say that the numbers are only an example.

## 3. Get the local facts

Only if the agent wants more than prices, or asked for local places. Call
`get_area_facts` one time for each area. It gives parks, shops, food, transit and
public schools with their sources. A list can be incomplete, so do not count the
places to compare two areas. For the rest, such as tax rates and travel times, use
web search if this assistant has it. If it does not, ask the agent, or leave that
part out and say so.

Good facts, the same ones for each area:

- parks, beaches, trails, libraries and shops, by name;
- train, bus and ferry lines, and the scheduled time to a place that the client
  named;
- the name of the school district, and where to look up its public reports;
- the property tax rate, from the town or the county.

Give the source and its date for each fact. Prefer the town, the county, the
transit agency or the school district. If you cannot confirm a fact, leave it
out. Do not give a school score or a "best schools" claim, a crime figure or a
"safe" claim, and do not describe who lives in an area.

## 4. Write the comparison

1. **In short:** two or three sentences with the largest differences, in
   numbers.
2. **The table:** one column for each area, one row for each measure: median
   sale price, middle range of sale prices, number of sales, homes for sale,
   median asking price, home types and homes in budget. Put the number of
   records next to each median. If an area has fewer than 5 sales, write "too
   few sales" in place of the median.
3. **Local places:** a short list for each area, with sources.
4. **What this does not show:** the numbers come only from the MLS feeds on this
   Placester account; a small number of sales moves a lot; the homes that sold
   can differ in size and age, so a lower median is not the same as better value.

Offer to put it in a blog post with the `blog-post` skill, or in an email with
the `email-campaign` skill, when the agent wants to share it.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). Comparing
areas is where steering happens, so be strict:

- Never describe, compare or rank an area by the race, color, religion, sex,
  handicap, familial status or national origin of the people who live there. Do
  not give population make-up, even if a source has it.
- Do not say which area suits a client, or a kind of person, such as "better for
  families". Give each area the same facts and let the client choose.
- Do not leave an area out, or add one, because of who the client is.
- If the client asks about safety, the people or how good the schools are, say
  that you cannot advise on that, and name the public source where they can
  look: the police department, the census or the school district.
- Name places of worship only if the client asked for one by name.
