---
name: blog-post
description: Write a real estate blog post for the agent's Placester website - a neighborhood guide, a market update or a seasonal home tip - save it as a draft, and schedule or publish it only after confirmation. Use when a real estate agent asks for a blog post, wants content for their website, wants a post scheduled, or asks if Placester's AI blog writing costs extra.
argument-hint: "[topic]"
---

# Blog post

Help the agent put a useful post on their website. Every post starts as an
unpublished draft.

## 1. Find the website

Call `list_sites` and use the site's `blog_id`. If there is more than one
site, ask which one.

## 2. Choose who writes the post

There are two ways. Ask when the user does not say:

- **Claude writes it** (default). Write the post in the chat, show it, and
  revise it until the user approves. Then call `create_blog_post` with
  `blog_id`, `title`, `content` (HTML), an optional `excerpt`, `slug` and
  `categories`. To show images, use `<img>` tags only with public image
  addresses that the user has the right to use, or images from the media
  library. Placester copies them into the media library. To pick an image,
  call `list_media` (the user's photos) or `search_stock_photos` (free stock
  photos). Both show a photo grid in apps that support cards. Keep the
  photographer credit that `search_stock_photos` returns.
- **Placester writes it.** With `generate_blog_post`, Placester's AI writes
  the whole post. Tell the user that before you call it, and call it only
  after they agree. Pass `blog_id`, `topic` and optional `length`,
  `tone`, `audience_notes`, `keywords`, `categories` and `image_style`. It
  returns a `job_id`. Call `get_blog_generation_status` every 15 to 20
  seconds until the status is `done` or `failed`. Do not start a second job
  for the same topic.

If the user asks whether Placester's AI writing or website work costs extra,
answer: "There is no extra charge." This covers only Placester's own AI
features. Do not bring it up first. Do not discuss plan prices or what this
chat app charges.

**Categories.** Use the `categories` that the user names, or suggest one or two.
A name that does not exist yet is created, so ask which names the blog already
uses, and copy the spelling. This connector cannot set tags. If the user asks for
tags, say so. Do not put them in the text, and do not save them as categories
unless the user agrees.

## 3. Research a neighborhood or town article

Do this before you write about a place.

1. Agree on the exact place, and what the article is for.
2. Find the facts. Call `get_area_facts` for the town or ZIP code. If you name a
   place from its `local_places`, put the text of `attribution_to_show` at the end
   of the post. For the rest, use web search if this assistant has it. If it does
   not, ask the user for the facts, and use only those. Prefer the town, the
   county, the parks department, the transit agency and the places' own websites.
   Useful facts: parks and trails, main streets and shops by name, train and bus
   lines, yearly events, landmarks, and how and when the area was built.
3. Check that each place is still open and that each date is for this year. Use a
   fact only if you found it in a source. If two sources disagree, leave it out.
4. For homes and prices, use the `market-snapshot` skill, not a website.
5. Ask the user for one or two things only a local agent knows, such as a
   favorite walk. This makes the article theirs. Do not invent it.
6. Write it in your own words. Show the user the draft with a list of the facts
   and their sources, so that they can check them. If they asked you to save it
   first, save it as a draft, and then give them the same list. Say also what you
   changed from their request, such as an opening time that does not fit. Link a
   source in the post only when it helps the reader.

Leave out school scores, crime figures and population make-up, even if a source
has them. You can name the school district and say where to look up its reports.

## 4. Make it good

- Use real local facts. For a market update, use the `market-snapshot`
  skill for the numbers. For listings, use `search_active_listings`.
- Use a clear title, short paragraphs, `<h2>` subheadings and one call to
  action, such as contacting the agent.
- Do not invent statistics, school ratings, crime figures or quotes.

## 5. Publish or schedule

`publish_blog_post` makes the post public. Call it only after the user says
to publish or gives a time:

- Publish now: `blog_id` and `post_id`.
- Schedule: also `publish_at`, an ISO 8601 date and time with a time zone,
  for example `2027-01-04T09:00:00-05:00`.

Confirm the post title and the time before you call it. To cancel a
schedule, use `unschedule_blog_post`. To change a post, use
`update_blog_post`.

## Fair housing

A post about homes or a neighborhood can be advertising. Follow the Fair
Housing Act (42 U.S.C. § 3604(c) and 24 CFR 100.75). Describe places:
parks, streets, shops, transit and the homes. Never describe the residents,
the neighbors or the readers you want in terms of race, color, religion, sex,
handicap, familial status or national origin. Do not call an area right or
wrong for a group of people. Phrases such as "walk to bus-stop", "quiet
streets" and "jogging trails" are fine.
