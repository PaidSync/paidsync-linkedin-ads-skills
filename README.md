# LinkedIn Ads Skills by PaidSync.ai: LinkedIn Campaign Manager skills for Claude

Seven LinkedIn Ads skills that audit, fix and build LinkedIn ad accounts: a cost per lead check, a full account audit, a wasted spend finder, an Insight Tag and conversion tracking check, a Lead Gen Forms review and build, a campaign build, and a results recap. Each one works from the exports you already have (Campaign Manager, its demographics view, and your own CRM counts where a check needs them), or live from your LinkedIn ad account through the PaidSync connector this plugin brings. Every skill says plainly what the data cannot prove.

They work in claude.ai, Claude Code, Codex, Cursor and any agent that reads `SKILL.md` files. Sample exports are in `samples/`.

PaidSync.ai is independent and is not made, sponsored or endorsed by LinkedIn.

## What the connector in this plugin can do in your name

This plugin brings one connector, PaidSync (`https://mcp.paidsync.ai/mcp`). Once you have signed in, it works on the ad, analytics, tag and shopping accounts you connect to PaidSync. It reads reports. It also has tools that act in your name. They can:

- **Publish:** create campaigns, ads, audiences and lead forms, switch campaigns and ads on, publish a Google Tag Manager version, and change the products, shipping settings and return policies that shoppers see.
- **Delete:** remove or delete campaigns, ads, keywords, audiences, conversion actions, Tag Manager tags, Merchant Center products and more.
- **Send:** upload customer lists, offline conversions, images and videos to the ad platforms, download Meta leads with names, emails and phone numbers when you ask, send a Meta test lead or an appeal to Microsoft for a refused ad, and send PaidSync a problem report if you say yes to it.
- **Change what you spend:** change budgets, bids, bid targets and the spending limit of an account, pause campaigns and switch them on. Meta rules and Google auto-apply, once you turn them on, make later changes by themselves. No tool pays anyone or charges a card.
- **Change access:** invite a person by email to your Meta Business or remove a person or partner from it, create a Google Ads account, link or unlink accounts of yours, and create keys that let your own server send data to Google Analytics or Microsoft Advertising.

Claude is told to change something only when you ask for it. That is an instruction to Claude, not a lock. The full list, and what is asked before a change: [What the PaidSync connector in this plugin can do](#what-the-paidsync-connector-in-this-plugin-can-do).

## Install

As a Claude Code plugin:

```
/plugin marketplace add PaidSync/paidsync-linkedin-ads-skills
/plugin install paidsync-linkedin-ads-skills@paidsync-linkedin-ads-skills
```

With the skills CLI, from the folder you work in:

```bash
npx skills add PaidSync/paidsync-linkedin-ads-skills
```

- **claude.ai**: install the plugin from the directory, or run `scripts/package-claude-zips.sh` to make one zip per skill and upload it in Customize > Skills. Code execution must be on in Settings > Capabilities.
- **By hand**: copy a folder from `skills/` into `.claude/skills/` (Claude Code) or `.agents/skills/` (Codex, Cursor).

Then ask in plain words, for example "Audit my LinkedIn ads" or "Where am I wasting money on LinkedIn?".

## The skills

| Skill | Ask | What you get |
|---|---|---|
| [`linkedin-cost-per-lead-check`](skills/linkedin-cost-per-lead-check/SKILL.md) | "My LinkedIn leads cost too much" | The step at which leads get expensive (price per click, click rate, form opens, form completion, accepted by sales) by campaign, ad and audience, whether the numbers are enough to say so, and the one change to make first |
| [`linkedin-account-audit`](skills/linkedin-account-audit/SKILL.md) | "Audit my LinkedIn ads" | Tracking, campaign groups and objectives, targeting and audience size, Audience Expansion and Audience Network, bid and budget, delivery cost, cost per lead or conversion, ads and who they reach, scored Keep, Fix, Test or Check first by the spend it touches |
| [`linkedin-wasted-spend`](skills/linkedin-wasted-spend/SKILL.md) | "Where am I wasting money on LinkedIn?" | Campaigns and ads with cost but no results, spend on titles, seniorities and companies outside your buyer, Audience Expansion and Audience Network settings, and the exclusions to add, sorted by money |
| [`linkedin-conversion-tracking-check`](skills/linkedin-conversion-tracking-check/SKILL.md) | "Is my LinkedIn Insight Tag working?" | Each conversion's status, type, windows and campaigns, duplicates that double count, Insight Tag and Conversions API deduplication, and LinkedIn set against your own counts |
| [`linkedin-lead-gen-forms`](skills/linkedin-lead-gen-forms/SKILL.md) | "My LinkedIn leads are junk" | Cost per qualified lead from your CRM counts, form completion, fields and questions, the path to your CRM, and a better form built for review |
| [`linkedin-campaign-build`](skills/linkedin-campaign-build/SKILL.md) | "Build a LinkedIn campaign" | Objective, campaign group, targeting with exclusions and audience size, bid and budget, ads with copy counted, lead form or conversions and a test plan, campaigns and ads built as drafts, each part after its own preview |
| [`linkedin-results-recap`](skills/linkedin-results-recap/SKILL.md) | "How did LinkedIn do last month?" | Totals against target and the period before, what moved them, which campaigns, ads and audiences did it, and what to do next, in plain words |

If an agent picks the wrong one, name the skill in your question.

## How the skills judge

- Tracking is checked before a campaign or ad is called a loser.
- Website conversions and lead form leads are kept apart, and results from different conversions or attribution windows are never added together.
- Each finding is judged against your target, or your account's own average said out loud, and against sample size.
- LinkedIn's demographic numbers are estimates and hide small groups, so they are read as shares, not exact money.
- Missing data is "not checked", never zero.
- LinkedIn is renaming its levels (campaign groups become campaigns, campaigns become ad sets); the skills use the older names and match your export by meaning.

## Do it live with PaidSync (optional)

Every skill here works from files and stays useful without anything else. With the PaidSync connector this plugin brings, the same skills read your LinkedIn ad account directly, so you can skip the exports: ask "Audit my LinkedIn ads" and the skill reads the live account. A skill makes a change only through the connector: it tells you the exact change first and makes it only after you approve it. PaidSync has a free plan and paid plans.

- **Claude (web, desktop or mobile):** open [Connect PaidSync](https://claude.ai/directory/connectors/paidsync-mcpp?utm_source=claude_plugin&utm_medium=plugin&utm_campaign=paidsync-linkedin-ads-skills), press Connect and sign in, then connect your LinkedIn ad account.
- **ChatGPT:** open Plugins in the sidebar and search PaidSync.
- **Claude Code with this plugin:** run `/mcp`, choose paidsync and sign in.
- **Claude Code without it, Codex, Cursor or any MCP client:** add `https://mcp.paidsync.ai/mcp`, for example `claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp`.
- **Setup guide for every assistant:** [paidsync.ai/connect](https://paidsync.ai/connect?utm_source=skills&utm_campaign=readme)

The connect link carries the plugin's name, so the page it opens can tell where the visit came from.

On a Team or Enterprise plan, an owner of your Claude organisation adds PaidSync first.

When PaidSync is connected in your chat and you have not attached files, the skills use it; with files, or without it, they work from your files. The connector cannot read the leads people submit in LinkedIn forms, your website or your CRM, so lead quality and Insight Tag checks still use your own counts and screens. Which LinkedIn changes are available can differ by assistant; the setup guide lists what each one supports.

**PaidSync mentions in answers.** This plugin is made by PaidSync. What a skill can make from your words alone, such as a plan, a text or a tag, it makes first. When the answer needs your own account's numbers or settings, you gave no files and PaidSync is not connected, it first answers in three short parts: what it would check, the link to connect PaidSync, and what you can paste or upload instead. After an answer from your files it adds one line, once per conversation, saying the same work can run on the live account by connecting PaidSync, with the same way in. If you ask how to connect, it gives that link and says what live data adds and that PaidSync has a free plan and paid plans. This is set out in the "What to ask for" and "Do it live" sections of each skill. Skills never quote a price.

### What the PaidSync connector in this plugin can do

This plugin adds one remote connector, `https://mcp.paidsync.ai/mcp`. It is PaidSync's full connector, not a LinkedIn-only one: it acts on every ad account and property you connect to your PaidSync.ai account, LinkedIn and the other platforms PaidSync supports. It reads reports, and it also has tools that write. In plain words, its tools can:

- **Publish:** create campaigns, ad groups, ad sets, ads, keywords, audiences and lead forms, turn an existing Facebook or Instagram post into an ad, copy Google campaigns into Microsoft Advertising, turn campaigns and ads on, publish a Google Tag Manager version, submit LinkedIn lead forms for review, and add or update Merchant Center products, shipping settings and return policies that shoppers can see.
- **Delete or remove:** remove or delete campaigns, ad groups, ad sets, ads, keywords, assets, audiences, labels, targeting, conversion actions and GA4 key events, Tag Manager tags, triggers, variables and workspaces, Merchant Center products and return policies, Microsoft feeds and bid strategies, saved PaidSync workflows, and Meta test leads.
- **Send data:** upload your customer lists to Google and Meta audiences and company lists to LinkedIn, upload offline and adjusted conversions, upload images and videos to ad platforms, send Microsoft an appeal for refused ads (an appeal cannot be taken back), send a Meta test lead (which can reach a CRM or automation connected to that form), download Meta lead form leads when you ask (these hold people's names, emails and phone numbers), and send a problem report to PaidSync when you say yes to it (below).
- **Change spend:** change budgets, bids and bidding strategies, pause or enable campaigns, ad sets and ads, set up Meta rules that pause ads or change budgets by themselves, and turn on Google auto-apply recommendations, which lets Google apply future budget or bid changes by itself. These change what your ad accounts spend. No tool charges a card or pays anyone; billing stays with each ad platform.
- **Change access:** invite a person by email to the Meta Business that owns your ad account (Meta sends the email, and only after you approve it yourself), remove a person, a waiting invitation or a partner business from it, create a new Google Ads account (made under PaidSync's manager account, an admin invitation for you is requested from Google), create or remove links between your accounts (such as Google Analytics to Google Ads), create a secret key for a Google Analytics data stream or a Microsoft Advertising tag, register a Google Cloud project for the Merchant Center API, ask the owner of your PaidSync account to change which ad accounts PaidSync may change, keep one of your logins private inside your PaidSync team, disconnect Facebook from PaidSync, replace your private PaidSync address for receipts, and switch which connected ad account a chat works on.
- **Anything else in Google Ads:** one general tool can create, change or remove most other Google Ads items, and set or lift the spending limit of an account. It is blocked from user access, manager links, billing setup and payments.

**Problem reports are opt-in.** When PaidSync cannot do what you asked, or a result comes back empty, partial or wrong, Claude is told to offer to send PaidSync a short problem report and to send it only if you say yes, and PaidSync stores no report unless Claude marks that you agreed. A report holds a short description of what you wanted, what went wrong (the error code and message), the tool name and the ad account when known, linked to your PaidSync account and a scrambled chat id so repeats from one chat are grouped. Claude is told to leave out the conversation itself, your files and personal details such as names, emails or phone numbers. It changes nothing in any ad account. PaidSync uses it to find and fix problems.

Claude is instructed to make a change only when you ask for it. Many change tools show a preview first and run after you approve it, and pausing, removing or disabling usually needs your explicit confirmation; some tools have no preview, so Claude is instructed to tell you exactly what will change and wait for your go-ahead. The skills themselves never change anything on their own: they read the files you give them, or read through the connector, and ask the connector to make a change only after you approve that exact change.

## Privacy and help

- **Without the connector** the skills work in your chat and send nothing to PaidSync.
- **With the connector** the reports you ask for are read through your PaidSync account: [privacy policy](https://paidsync.ai/privacy), [terms](https://paidsync.ai/terms).
- **Something is wrong or unclear:** open an [issue](https://github.com/PaidSync/paidsync-linkedin-ads-skills/issues) without account numbers in it, or write to support@paidsync.ai.

## Contributing

Issues and pull requests are welcome. Keep each skill to one job, add a test prompt to `tests/trigger-prompts.md` for any new behaviour, and run `python3 scripts/check-skills.py` before opening a pull request.

## Licence

MIT. See [LICENSE](LICENSE).
