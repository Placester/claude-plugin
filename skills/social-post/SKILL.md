---
name: social-post
description: Turn one of the agent's own listings into a social media post - a caption for Facebook, Instagram or another network from the MLS facts, plus the listing's own photos - for a new listing, an open house, a price change or a sale. If a social posting app is also connected, post or schedule it after the agent says yes. Use when a real estate agent asks for a social post, a caption, an Instagram or Facebook post, or says "promote my listing" or "announce my sale".
argument-hint: "[address or MLS number] [just listed, open house or sold]"
---

# Social post from a listing

Write a ready-to-post caption and pick the photos for one listing. Use only
the facts in the listing.

## 1. Find the listing

- For sale or open house: call `get_listing_details` with the `address` or
  the `listing_id` (the MLS number).
- Sold: call `search_sold_listings` with the address in `text_search`. The
  details tool reads active listings only.
- If the agent gives no address, ask which listing. If more than one matches,
  show them and ask.
- If nothing matches, say so. Do not write the caption from memory.

**Confirm that it is the agent's own listing.** The listing data does not name
the listing agent. If the agent already said "my listing" or "I sold", go on.
If not, ask "Is this your listing?" and stop there. Do not write a caption
before the answer. If it belongs to another broker, do not write a post
that promotes it. Say that advertising it needs that broker's permission. If
the agent says that they have the permission, continue and name the listing
broker in the caption.

A listing whose ID starts with `DEMOAI` is a Placester sample home. Say so. You
can write an example, but never post it.

## 2. Pick the photos

- Use the listing's own photos, from `images` or `image_url`. Suggest up to 5,
  in the listing's order, and give the link to each one. You know the order of
  the photos, not what they show, unless you can see them. Do not describe a
  photo that you did not see.
- Do not make or change a picture of the home with AI.

## 3. Write the caption

Give one caption. Offer a shorter version only if the agent wants it.

1. A first line that says what is new: just listed, open house, new price or
   sold.
2. The address, price, beds, baths and square feet. `baths` counts the half
   baths too: 3 `baths` with 1 `half_baths` is "2.5 baths".
3. Two or three real features from the description.
4. For an open house, the day and time from the `local` text. Use only times
   that have not passed. If there is none, say so and ask.
5. One call to action, such as "Message me for a tour".
6. The credit line: the agent's name and brokerage. Ask for the brokerage name
   if you do not know it. Do not guess. Some MLSs and states need more, such as
   a license number: ask the agent to check their rule.
7. Three to five hashtags about the place and the home.

Rules for the facts:

- Do not invent or round a fact. Leave out what the listing does not say.
- For a price change, ask for the old price. The listing has only the current
  price.
- For a sale, ask before you show the sale price. Some states and MLSs do not
  allow it. Say "I represented the seller" only if the agent told you.
- Write your own sentences. A listing description can hold words that an ad
  must not use, so do not copy it.

## 4. Post it

Look at the tools you have. The Placester connector has no tool that posts to
social media.

**If another connected app can post or schedule to social media**, offer to use
it. First show all of this together and ask "Post this now?" or "Schedule
this?":

- the final caption;
- the photos;
- the networks and the account or page names;
- the date, time and time zone, if it is scheduled.

Post or schedule only after a clear yes to exactly that set. A reply that adds
or changes something, such as "schedule it for tomorrow at 9", is not the yes.
Show the final set again, with the new time and its time zone, and ask. If the
home is in another time zone than the agent, give both times.

- Attach the photos by their links if the app accepts a link. Some apps want
  the photo uploaded first, and then attached.
- If the app does not take a photo, do not post without it. Give the agent the
  caption and the photo links, or save a draft in the app if they want one, so
  that they can add the photo by hand.
- Afterward, say which app posted it, and give the link or the status that the
  app returned. Never say that Placester posted it. If the app returned an
  error, say that it is not posted.

**If there is no such app**, give the caption in a block that is easy to copy,
and the photo links. Say one time that if they connect a social posting app to
this assistant, you can post for them.

## Fair housing

A social post about a home is an advertisement. Follow the Fair Housing Act
(42 U.S.C. § 3604(c) and 24 CFR 100.75). Describe the home and its location as
a place. Never describe the buyer you want, the current residents or the
neighbors in terms of race, color, religion, sex, handicap, familial status or
national origin. Do not write "perfect for a young family" or "adults only". The
same rule covers hashtags and audience choices: do not pick who sees the post
by those characteristics. Phrases such as "family room", "master bedroom" and
"walk to bus-stop" are fine.
