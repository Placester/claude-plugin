---
name: property-flyer
description: Make a one-page printable flyer or handout for one of the agent's own listings or its open house, with the listing's facts, its own photos and the agent's contact details, laid out for letter paper. Use when a real estate agent asks for a flyer, a brochure, a one-pager, a property sheet, a handout for an open house or "something to print for my listing". For a social media post use social-post, and for an email use email-campaign.
argument-hint: "[address or MLS number] [listing or open house]"
---

# Property flyer

Make one page that the agent can print and hand out. Use only the facts in the
listing.

## 1. Find the listing

Call `get_listing_details` with the `address` or the `listing_id` (the MLS
number). If it is not found, say so and ask for the MLS number. Do not make a
flyer from memory.

**Confirm that it is the agent's own listing.** The listing data does not name
the listing agent. If the agent said "my listing", go on. If not, ask "Is this
your listing?" and stop there. If it belongs to another broker, say that
advertising it needs that broker's permission. If the agent has it, name the
listing broker on the flyer.

If the `status` is pending, under contract or sold, say so before you make it.

A listing whose ID starts with `DEMOAI` is a Placester sample home. You can make
an example, but put "Sample - not a real listing" on it.

## 2. Get what the listing does not have

Ask for these in one message, and only for the ones you do not know:

- the agent's name, phone and email. `get_account` can have them: show what you
  found, and ask if it is right for print;
- the brokerage name, as it must appear in an ad;
- a license number or other line that their state or MLS wants in print. The
  agent must check that rule. You do not know it.

If the agent wants to see the page first, leave a clear blank such as
"[Brokerage name]" for each missing item, and list the blanks. Never guess one.

For an open house, use the day and time from the `local` text, and only times
that have not passed. If there is none, ask.

## 3. Write the words

- **Headline:** the address, or one real feature, in under 8 words.
- **Facts line:** price, beds, baths, square feet, lot and year built. `baths`
  counts the half baths too: 3 `baths` with 1 `half_baths` is "2.5 baths". Leave
  out what the listing does not say.
- **Features:** 5 to 7 short points, each from the listing.
- **Description:** 40 to 70 words, in your own sentences. The listing's
  description can hold words that an ad must not use, so do not copy it.
- **Open house:** the day, date and time, if the flyer is for one.
- **Contact:** the agent, the brokerage, and the MLS number.
- **Small print:** "Information is from the MLS and is not guaranteed." Add the
  line the agent gave you.

Do not add a fact, a distance, a school rating or a payment that you were not
given.

## 4. Lay out the page

If this app can make a file or a page, make one. Prefer a format that prints
well, such as a PDF, a document or a web page set to print.

- One side of US letter paper, 8.5 by 11 inches, upright, with half-inch
  margins. It must fit on one page.
- One large photo at the top, then two to four small ones. Use the listing's own
  photos from `images`, in their order. The first one is the main photo.
- Headline and price large enough to read at arm's length. Body text of 10
  points or more. Dark text on a light background.
- The agent's own colors, if they gave them. If not, one quiet color.
- No picture made or changed by AI. No clip art of people.

**Check it before you show it:** one page, no cut-off text, and every photo
loads. Some apps block photos from another website. If a photo does not load,
leave a frame of the same size, number it, and give the photo links in the same
order, so that the agent can place them. Say this plainly. Never fill the frame
with another picture.

If this app cannot make a file, give the words in the order of the page, and the
photo links, ready to paste into the agent's own template.

## 5. Finish

Show the page and ask what to change. Tell the agent to read the price, the
times and the names one more time before they print. If the price or the open
house changes, the flyer must be made again: it does not update.

Offer a caption for the same listing with the `social-post` skill, if they want
one.

## Fair housing

A flyer is an advertisement. Follow the Fair Housing Act (42 U.S.C. § 3604(c)
and 24 CFR 100.75). Describe the home and its location as a place. Never
describe the buyer you want, the current residents or the neighbors in terms of
race, color, religion, sex, handicap, familial status or national origin. Do not
write "perfect for a young family", "adults only" or "near" a place of worship
to signal who lives there. The same rule covers the choice of pictures, and
where the agent hands the flyer out. Phrases such as "family room", "master
bedroom" and "walk to bus-stop" are fine.
