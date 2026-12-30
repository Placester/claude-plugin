# Placester plugin for Claude

Placester is a website, IDX and CRM platform for real estate agents and
brokerages. This plugin connects Claude to your Placester account and adds
skills for everyday real estate work: a morning briefing, tour planning,
market snapshots, town comparisons, lead follow-up, contact import, buyer
matching, buyer decision briefs, open house follow-up, listing presentations,
seller updates, listing alerts, social posts, flyers, email campaigns, blog
posts, answers to client questions, community pages, property pages, search
titles, website updates and brokerage roster management.

The plugin has two parts:

- **The Placester connector**, a remote MCP server at
  `https://mcp.placester.com/mcp`. It gives Claude the Placester tools.
- **Skills**, which tell Claude how to use those tools well and safely for
  real estate tasks.

## Requirements

- A Placester account on the Agent Plus plan or higher.
- Claude Code, Claude Desktop, Cowork or claude.ai.

## Add the plugin

Add the Placester plugin from the plugin directory in Claude. Then open the
plugin and connect the **Placester** connector under **Connectors**.

## Connect and sign in

The first time Claude uses a Placester tool, it asks you to sign in. Use your
normal Placester login, then click **Allow**.

The connector uses OAuth 2.1 with PKCE. The plugin stores no password and no
other secret. To disconnect, remove the connector in Claude.

Help article:
<https://support.placester.com/article/verc9msssn-connect-placester-to-an-ai-assistant>

## Skills

Each skill loads when your request matches it. You can also ask for it by name.

| Skill | What it does |
|---|---|
| `morning-briefing` | Sums up new leads, tasks, activity and new listings, with what to do first. |
| `open-house-tour` | Finds open houses and active listings for a buyer and plans a tour. |
| `market-snapshot` | Summarizes recent sales and inventory in an area, with honest limits. Makes a monthly report with a comparison and saves it as a draft post. |
| `town-compare` | Compares two or more areas on prices, homes for sale, home types and local places. |
| `follow-up` | Reviews a lead's history and suggests the next step; adds notes and tasks. Gives a short brief before a call. |
| `contact-import` | Adds a list of people to the CRM after a duplicate check, on your say-so. |
| `buyer-match` | Compares homes with your buyers' saved searches and drafts a message to each match. Can make a digest for each client. |
| `buyer-decision-brief` | Puts the homes a buyer is considering side by side, with recent sales and open questions. |
| `listing-watch` | Sets up, changes or stops automatic new-listing emails for a client, on your say-so. |
| `open-house-follow-up` | Turns a sign-in sheet into CRM leads, notes and tasks on your say-so; drafts thank-you emails. |
| `listing-presentation` | Prepares a seller appointment: subject home, comps, competition, description. |
| `seller-update` | Writes a progress report for an owner: new competition, recent sales and what changed. |
| `social-post` | Writes a caption and picks the photos for your listing; posts only through a social app you connect, on your say-so. |
| `property-flyer` | Makes a one-page printable flyer for your listing or open house. |
| `email-campaign` | Drafts listing emails, templates and drip campaigns; sends only on your say-so. |
| `blog-post` | Researches and writes a blog post as a draft; publishes or schedules only on your say-so. |
| `client-questions` | Turns the questions clients ask into website answers or draft blog posts. |
| `community-page` | Writes a page about a town or ZIP code from sourced facts and saves it to the website draft. |
| `property-page` | Makes a website page for your own active listing, with live MLS facts and photos. |
| `search-visibility` | Improves the search titles, descriptions and sharing pictures of your website pages. |
| `website-refresh` | Plans edits to a classic website, applies them to the draft, and publishes after review. |
| `mosaic-build` | Builds a new Mosaic website from the agent's real details, up to a preview. |
| `mosaic-edit` | Edits a Mosaic website draft; publishes, discards or rolls back on your say-so. |
| `mosaic-launch` | Checks a Mosaic website, takes it live on your say-so, and tests the lead form. |
| `mosaic-domain` | Connects your own domain to a Mosaic website and gives you the DNS records to add. |
| `brokerage-roster` | Manages agents, offices, groups and invitations for a brokerage. |

## Safety

- Claude asks before it sends email, turns on a drip campaign or automatic
  listing emails for a client, publishes a
  blog post or the website draft, launches a Mosaic website, connects or
  removes a domain, deletes anything, invites an agent, or adds a list of
  people to the CRM.
- Placester does not post to social media. If you connect a separate social
  posting app, Claude shows you the final post and asks before it uses that app.
- Claude tells you before Placester's AI writes for you, such as a whole blog
  post or website copy.
- Skills that write ad copy follow the Fair Housing Act advertising rule
  (42 U.S.C. § 3604(c), 24 CFR 100.75). They describe the property, not the
  people.
- Market numbers come only from the MLS feeds on your account. They are not
  an appraisal.

## Data

The plugin itself has no program and stores no data. Your requests go to the
Placester connector at `mcp.placester.com` under your own Placester login.
The connector reads and changes data only in the Placester accounts you can
access: listings from your approved MLS feeds, CRM people, websites, blog
posts, email templates and campaigns, brokerage records and account details.

- Privacy policy: <https://placester.com/terms#chapter-4>
- Terms of service: <https://placester.com/terms>

## Support

Email support@placester.com or visit <https://support.placester.com>.

Placester, Inc., Boston, Massachusetts.

## License

MIT. See [LICENSE](LICENSE).
