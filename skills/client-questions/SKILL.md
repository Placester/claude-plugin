---
name: client-questions
description: Collect the questions that clients ask the agent again and again, and turn them into clear answers for the website - a questions-and-answers page, or a blog post for each question. Use when a real estate agent says "clients keep asking me about closing costs", "turn these questions into content", "make an FAQ for my website", "what do my leads ask about?" or "answer my buyers' common questions on my blog". For a blog post on a topic the agent already chose, use the blog-post skill.
argument-hint: "[questions, or a topic]"
---

# Client questions

Turn real questions into answers that visitors can find on the agent's website.

## 1. Collect the questions

Start with what the agent gives you: a list, an email or a chat they paste.

If they ask what their clients want to know, look in Placester:

1. `list_activities` with no `contact_id`. A form on the website can hold a
   `question` in its `info`. Read the last 90 days, or up to 200 events.
2. `search_people` with `entity_type: "lead"`, newest first. Then `list_notes`
   for up to 15 of them. Use only what a note says that the person asked.

Say how many forms and notes you read. If there are few or no questions, say so.
Do not present your own ideas as questions that clients asked. You can offer a
list of common questions, and call it that.

**Keep clients private.** Take out names, addresses, prices, dates and any
detail that could show who asked. Turn "Can I still buy after my divorce in
March?" into "How does a divorce affect buying a home?".

## 2. Choose

Group questions that need the same answer. Show a short table: the question,
how many times you found it, and where it fits best:

- **A short answer on a questions page:** the answer is under about 120 words.
- **Its own blog post:** it needs steps, an example or local detail.

Suggest up to 8, the most asked first. Ask the agent which ones to answer, and
whether they want a page, posts or both.

## 3. Write the answers

- Answer in the first sentence. Then give the reason or the steps.
- Use plain words. Explain a term such as "escrow" the first time.
- **Local or changing facts**, such as tax rates, closing costs, loan limits or
  deadlines: use web search if this assistant has it, and prefer a government or
  official source. Give the source and the date in the text. If you cannot
  confirm a fact, ask the agent or write around it. Do not give a number from
  memory.
- **How the agent works**, such as fees, areas or services: ask. Do not guess.
  Never write that a commission is standard or fixed. It can be negotiated.
- **Law, tax and loan questions:** give general information, and say which
  professional to ask. Do not advise on one person's case.
- End with one line that invites the reader to contact the agent.

Show every answer to the agent. They must approve the facts before you save.

## 4. Put them on the website

Save only what the agent approved.

- **Blog posts:** follow the `blog-post` skill. Call `list_sites` for the
  `blog_id`, then `create_blog_post` one time for each post, with the question
  as the `title`. It saves an unpublished draft. You can put all the posts in
  one category with `categories`. Publish or schedule only when the agent says
  so.
- **A questions page:** use the `website-refresh` skill to add the page. Give it
  the approved text to use exactly as written, so that Placester does not
  rewrite it. The page goes into the website draft first, and the agent reviews
  it before it is public. If the website already has a questions page, show what
  is on it, and add to it. Do not make a second one.

Report what you saved, and that nothing is public yet.

## Fair housing

Answers about homes, areas and loans can be advertising. Follow the Fair Housing
Act (42 U.S.C. § 3604(c) and 24 CFR 100.75). Never answer a question about who
lives in an area, or which area suits a kind of person. If clients ask "is it
safe?" or "are the schools good?", write how to look it up: the police
department, the school district or the state's reports. Do not describe the
readers, the residents or the neighbors in terms of race, color, religion, sex,
handicap, familial status or national origin.
