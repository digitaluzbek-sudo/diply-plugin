# diply

Ad reporting, campaign management and SEO in a conversation with Claude. This plugin connects Claude to
[diply](https://diply.uz) and adds eight skills that encode how an experienced marketer works with it.

diply reaches the ad and analytics accounts you connect in its dashboard: Google Ads, Meta Ads (with Facebook
Pages and Instagram), Yandex Direct, Telegram Ads, Yandex Metrica, Google Analytics 4, Google Search Console and
Yandex Webmaster. SEO checks of any public site need no account at all.

## What the plugin contains

- **A connector** to the diply MCP server at `https://diply.uz/mcp` (`.mcp.json`).
- **Eight skills** (`skills/`), plain Markdown instructions that tell Claude which diply tools to call and what a
  good answer contains:

| Skill | Use it for |
|---|---|
| `reviewing-ad-performance` | How the ads did against the previous period and your targets, across platforms |
| `auditing-wasted-spend` | Campaigns, ads and search queries that spend without converting |
| `checking-budget-pacing` | Month-to-date spend against the budget, with a month-end forecast |
| `checking-creative-fatigue` | Ads that are wearing out in Meta Ads and Telegram Ads |
| `checking-conversion-tracking` | Ad clicks against site visits: broken tracking, lost UTM tags |
| `auditing-seo` | Site and page audits, a crawl, speed, search queries, visibility in AI answers |
| `launching-ad-campaigns` | Creating and editing campaigns and ads, always as a proposal you confirm |
| `sharing-ad-reports` | Scheduled reports in Telegram, a report page by link, alerts |

The plugin has no hooks, no scripts, no commands and no local code. Nothing runs on your computer.

## Setting up

1. Create an account at [diply.uz](https://diply.uz) and connect your ad and analytics accounts in the dashboard.
   Each platform is connected by signing in on that platform's own page; diply never sees your password.
2. Install the plugin. In Claude Code:

   ```
   /plugin install diply --marketplace digitaluzbek-sudo/diply-plugin
   ```

   Then sign in to the connector: in Claude Code run `/mcp`, choose `diply` and follow the
   browser sign-in. The consent page asks which workspace Claude may use and whether it may propose changes.
3. Ask in plain words: "How did the ads do last week?", "Where is the budget being wasted?", "Audit shop.uz".

## What leaves your computer

The plugin itself sends nothing. When Claude calls a diply tool, the request goes to `https://diply.uz/mcp` with
the arguments of that call (for example an account ID, a date range, the text of an ad you asked for) and your
diply access token. diply then calls the ad or analytics platform with the access you granted it and returns the
result. Ad statistics are requested from the platform at the moment of the question and are not stored on
diply's servers. Images and videos you upload to diply's media library are stored there until you delete them
and are sent to an ad platform only when you confirm an ad that uses them.

## Changes to live advertising

Every tool that creates or changes something only makes a proposal. Claude shows it to you, and it is applied
only after you say yes, in the chat or with a button in Telegram. New campaigns and ads are created paused.
The right to propose changes is granted separately when you connect, and can be switched off in the dashboard.

## Links

- Documentation: https://diply.uz/docs
- Privacy policy: https://diply.uz/privacy
- Terms: https://diply.uz/terms
- Support: https://diply.uz/contacts

## License

MIT. See [LICENSE](LICENSE). The license covers this plugin (the configuration and the skills), not the diply
service.
