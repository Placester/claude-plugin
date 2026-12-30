# Changelog

## 1.4.0 — not released yet

- Adds ten skills: `buyer-decision-brief`, `town-compare`, `seller-update`,
  `property-flyer`, `client-questions`, `contact-import`, `listing-watch`,
  `search-visibility`, `community-page` and `property-page`. The last four need
  the connector tools for listing alerts, search text, area facts and listing
  pages.
- `website-refresh` and the new website skills check a slow publish and never
  publish again while it is in progress.
- `town-compare` and `blog-post` get facts about a place from Placester, with
  the source.
- `market-snapshot` makes a monthly report. It compares the month with the one
  before and with a year earlier, and saves it as a draft blog post.
- `buyer-match` can make a digest of new homes for each client.
- `open-house-tour` starts more reliably when an agent asks to find homes for one
  buyer.
- `blog-post` researches a town or neighborhood before it writes, and names its
  sources. It explains how categories work, and says that it cannot set tags.
- `follow-up` gives a short brief before a call.
- `open-house-follow-up` finds a visitor by the last four digits of the phone
  number. The CRM keeps a number as it was typed, so a search for the whole
  number missed people who were already there.
- `follow-up` and `open-house-follow-up` say what a task with a date and no time
  does now: it is due at 9:00 AM in the account's time zone.

## 1.3.2 — 2026-12-24

- Leaves out the `mosaic-listings` skill for now. `mosaic-edit` covers listing
  grids with the design guide that Placester returns.

## 1.3.1 — 2026-12-24

Not published in the directory. It changed only `mosaic-listings`.

## 1.3.0 — 2026-12-24

Not published in the directory. Version 1.3.2 includes these changes, except `mosaic-listings`.

- Adds four skills: `social-post`, `morning-briefing`, `buyer-match` and
  `open-house-follow-up`.
- `social-post` writes the caption and picks the listing's own photos. It can
  post through a separate social posting app if one is connected, and asks
  first.
- `follow-up` gives each task a due time in the agent's time zone. A date alone
  was saved as the day before in the United States.
- `blog-post`, `website-refresh` and the README say in plain words when
  Placester's AI writes the text. Claude still tells you first.
- If you ask, `blog-post` and `website-refresh` tell you that Placester's AI
  writing and website work has no extra charge.
- The Mosaic skills no longer hold a sample web address, an email address or
  a code sample. The directory's text check refused 1.2.0 for them.

## 1.2.0 — 2026-12-22

Not published in the directory. Version 1.3.2 includes these changes, except `mosaic-listings`.

- Adds five skills for Mosaic websites, which an agent designs in the chat and
  Placester hosts: `mosaic-build`, `mosaic-edit`, `mosaic-launch`,
  `mosaic-listings` and `mosaic-domain`.
- `website-refresh` is for classic Placester websites. It checks for a Mosaic
  website first.

## 1.1.11 — 2026-12-22

- The plugin has the same content as 1.1.9. Version 1.1.10 was not
  published in the directory, and its icon file change is removed.

## 1.1.9 — 2026-12-18

- The manifest names the Placester icon, so the directory listing shows
  it. The icon was in the plugin, but no field pointed to it.

## 1.1.8 — 2026-12-18

- The README no longer shows command lines. It tells you to add the plugin
  from the plugin directory in Claude. The directory's text check refused
  the command lines.
- The README lists each skill by its name, not as a slash command.
- The skills no longer hold an argument placeholder. Claude still gets the
  words the user typed with the skill.
- The changelog no longer names files or shows a command line.

## 1.1.7 — 2026-12-18

- The manifest sets the directory listing links: documentation (the setup
  article), support (support.placester.com) and terms of service.
- The homepage is placester.com.

## 1.1.6 — 2026-12-18

- The manifest sets `privacyPolicyUrl` again. The plugins reference says the
  directory reads the listing links from The manifest only.

## 1.1.5 — 2026-12-18

- The manifest no longer sets `privacyPolicyUrl`. The directory portal
  reports that field as an unknown key, and it reads the same privacy link
  from the README.

## 1.1.4 — 2026-12-18

- The manifest sets `privacyPolicyUrl`, so the directory does not read it
  from the README.
- The icon is the vector navy-tile mark from the Placester brand kit, so the
  directory can check it as text.

## 1.1.3 — 2026-12-18

- The icon is in the standard place, where the directory finds it
  without an `icon` field.
- The listing links (documentation, privacy policy, support, terms) are set
  in the directory listing form, not in The manifest, so the directory
  validator reports no warnings.

## 1.1.2 — 2026-12-18

- The plugin icon is the Placester site icon (navy tile, white P), the same
  one Claude shows for the Placester connector.

## 1.1.1 — 2026-12-18

- The marketplace entry names Placester, Inc. as the author, with the
  homepage, repository, license and keywords, so the Claude app does not
  show "Unknown developer".

## 1.1.0 — 2026-12-18

- `market-snapshot`, `listing-presentation` and `open-house-tour` use the new
  `home_type` filter, and keep rentals out of sale numbers.
- `market-snapshot` uses `price_stats` and says which areas the MLS feed
  covers when an area has no results.
- `open-house-tour` uses the local open house time from the search.
- `website-refresh` reads one page as short text with `get_site_data`.
- `follow-up` ranks people by `last_active` and suggests only homes that are
  still available (`available_only`).
- `email-campaign` finds new listings with `sort_field: "list_date"`.
- `blog-post` picks images from the photo grids of `list_media` and
  `search_stock_photos`.

## 1.0.0 — 2026-12-17

First release.

- Bundles the Placester connector (`https://mcp.placester.com/mcp`).
- Adds eight skills: `open-house-tour`, `market-snapshot`, `follow-up`,
  `listing-presentation`, `email-campaign`, `blog-post`, `website-refresh`
  and `brokerage-roster`.
- Every skill that writes ad copy includes Fair Housing Act guidance.
- Every skill asks before it sends, publishes, deletes or spends AI credits.
- Adds a marketplace file, so Claude Code can add the plugin from this
  repository.
