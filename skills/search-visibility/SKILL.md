---
name: search-visibility
description: Improve how the pages of the agent's Placester website appear in search results and in shared links - read each page's search title, description and sharing picture, find the weak or missing ones, write better text, and save it after approval. Use when a real estate agent asks about SEO, "how do I show up on Google", search titles, meta descriptions, or the picture that shows when they share a page. To change the text on the page itself, use website-refresh.
argument-hint: "[page or whole website]"
---

# Search visibility

Write clear search titles and descriptions, so that people who search know what
each page is about.

## 1. Choose the pages

1. Call `list_sites` for the `blog_id`. If there is more than one site, ask.
2. Call `get_site_data` for the pages and their ids.
3. If the agent named a page, use that one. If they said "my website", start with
   up to 10 pages that matter most: the home page, the about page, the pages for
   buyers and sellers, the main area pages and the newest blog posts. Say which
   ones you chose.

## 2. Read what is there

Call `get_page_seo` with the `blog_id` and the `page_id` for each page. For a
page, `live` is what visitors get now and `draft` is what waits to be published.
A blog post that is not published has `current`. An empty value, or `in_use` as
false, means that the website uses its default: the page title, the start of the
page text and the page picture.

To write good text, read the page too, with `get_site_data` and the `page_id`.

Look for:

- a title or a description that is empty, or the same on two pages;
- a title that does not say the place or the topic, such as "Home" or "About";
- a title over about 60 characters, because search engines cut it;
- a description over 160 characters, or one that does not match the page;
- text about another agent or another city, left from a template;
- `hidden_from_search` as true: search engines do not show this page. This skill
  cannot change that. Tell the agent, because it can be on purpose.

## 3. Write the new text

- **Title:** about 50 to 60 characters. Put the topic and the place first, then
  the agent or the business name. The website can add its own tagline after it.
- **Description:** one or two sentences, up to 160 characters. Say what the page
  gives the reader, and what to do next.
- Use words that a client uses. Do not repeat a word to get found, and do not
  list towns.
- Every page gets its own text. Use only facts from the page or from the agent. Do
  not write "best", "number one" or a number of sales without proof from the
  agent.
- Plain text only.
- **Sharing picture:** change it only if the agent asks. Use `image_url` with a
  public picture that the agent has the right to use, best at 1200 by 630 pixels.

Show a table: page, old title, new title, old description, new description. Ask
which ones to save, and stop.

Do not promise a place in the search results or more visitors. Say that a search
engine can take days or weeks to show new text, and can choose its own.

## 4. Save it

For each approved page, call `update_page_seo` with the `blog_id`, the `page_id`
and only the fields that change. An empty text goes back to the default. Check
that `now` has the new text.

The change waits in the website draft. A blog post that is not published is
changed directly.

## 5. Publish

1. Call `get_draft_status` with the `blog_id`. Show every pending change. The
   draft can also hold changes that someone else made, and publishing makes all
   of them public.
2. Ask: "Publish all these changes to your live website now?" Only after a clear
   yes, call `publish_site_draft` with the `blog_id` and the `draft_version`.
3. Read `publish_state` in the answer:
   - **`published`:** the changes are live. Give the `live_url`. If
     `still_pending` is more than 0, say that some changes are not live yet.
   - **`in_progress`:** a large website can need a few minutes. This is not an
     error. Say that it is still publishing. Wait about a minute, call
     `get_draft_status`, and read the `state` in `last_publish`. Never call
     `publish_site_draft` again while it is in progress. If you cannot wait,
     tell the agent to ask you again in a few minutes.
   - **An error, no answer, or `failed`:** some changes can be live already. Call
     `get_draft_status` first. If `last_publish` is in progress, wait. If it
     failed, tell the agent why, show what is still pending, and ask before you
     publish again.

   Say that a change is live only when the state is `published`.

After it is published, you can call `get_page_seo` and check that `live` has the
new text.

If the agent wants more help to get found, suggest one thing at a time: a page
for a town they work in with `community-page`, or an answer to a question that
clients ask with `client-questions`.

## Fair housing

Follow the Fair Housing Act (42 U.S.C. § 3604 and 24 CFR 100.75). A search title is
advertising too. Describe the place, the homes and the agent's services. Never
say who lives there or who it suits, such as "for young families", and never name
race, color, religion, sex, handicap, familial status or national origin.
