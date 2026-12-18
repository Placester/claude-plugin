# Placester plugin for Claude

![Placester](assets/placester-logo-512.png)

Placester is a website, IDX and CRM platform for real estate agents and
brokerages. This plugin connects Claude to your Placester account and adds
skills for everyday real estate work: tour planning, market snapshots, lead
follow-up, listing presentations, email campaigns, blog posts, website
updates and brokerage roster management.

The plugin has two parts:

- **The Placester connector**, a remote MCP server at
  `https://mcp.placester.com/mcp`. It gives Claude the Placester tools.
- **Skills**, which tell Claude how to use those tools well and safely for
  real estate tasks.

## Requirements

- A Placester account on the Agent Plus plan or higher.
- Claude Code, Claude Desktop, Cowork or claude.ai.

## Install

### Claude Code

```bash
claude plugin marketplace add Placester/claude-plugin
claude plugin install placester@placester
```

Or, inside a session:

```text
/plugin marketplace add Placester/claude-plugin
/plugin install placester@placester
```

### claude.ai, Claude Desktop and Cowork

Add the Placester plugin from the directory. Then open the plugin and connect
the **Placester** connector under **Connectors**.

## Connect and sign in

The first time Claude uses a Placester tool, it asks you to sign in. Use your
normal Placester login, then click **Allow**. In Claude Code, you can also run
`/mcp`, select `plugin:placester:placester`, and choose **Authenticate**.

The connector uses OAuth 2.1 with PKCE. The plugin stores no password, token
or key. To disconnect, remove the connector in your Claude settings.

Help article:
<https://support.placester.com/article/verc9msssn-connect-placester-to-an-ai-assistant>

## Skills

Each skill loads when your request matches it. You can also run it by name.

| Command | What it does |
|---|---|
| `/placester:open-house-tour` | Finds open houses and active listings for a buyer and plans a tour. |
| `/placester:market-snapshot` | Summarizes recent sales and inventory in an area, with honest limits. |
| `/placester:follow-up` | Reviews a lead's history and suggests the next step; adds notes and tasks. |
| `/placester:listing-presentation` | Prepares a seller appointment: subject home, comps, competition, description. |
| `/placester:email-campaign` | Drafts listing emails, templates and drip campaigns; sends only on your say-so. |
| `/placester:blog-post` | Writes a blog post as a draft; publishes or schedules only on your say-so. |
| `/placester:website-refresh` | Plans website edits, applies them to the draft, and publishes after review. |
| `/placester:brokerage-roster` | Manages agents, offices, groups and invitations for a brokerage. |

## Safety

- Claude asks before it sends email, turns on a drip campaign, publishes a
  blog post or the website draft, deletes anything, or invites an agent.
- Claude tells you before a step that uses your account's AI credits, such as
  a blog post that Placester writes, or AI-written website edits.
- Skills that write ad copy follow the Fair Housing Act advertising rule
  (42 U.S.C. § 3604(c), 24 CFR 100.75). They describe the property, not the
  people.
- Market numbers come only from the MLS feeds on your account. They are not
  an appraisal.

## Data

The plugin itself runs no code and stores no data. Your requests go to the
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
