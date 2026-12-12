# GMC Agent Skills

Agent Skills for AI agents (Claude Code, OpenAI Codex, Google Antigravity,
Cursor, and other [Agent Skills](https://agentskills.io)-compatible tools) working with
[Game Market Copilot](https://gamemarketcopilot.com) — Steam market
analytics built on observed, regularly collected data.

The `gmc-analysis` skill teaches an agent the proven GMC workflow: cohort
sizing and coverage checks before fan-out, bounded cross-game analysis,
honest handling of missing/locked data, quota etiquette, and — since
v0.3.0 — publish-ready, correctly attributed chart cards (fixed source
label, brand lockup, denominator + observation window on every chart).

## Prerequisites

Connect the GMC MCP server first — the skill is the knowledge layer on top
of that connection. Follow https://gamemarketcopilot.com/connect
(endpoint: `https://gamemarketcopilot.com/mcp`). Your agent signs you in
with OAuth.

**MCP is included on every plan.** A Free workspace has 200 MCP credits a
month, counted apart from its Copilot credits. See
https://gamemarketcopilot.com/plans. The skill itself installs fine without
an account; it just has nothing to talk to until the connection exists.

This repo is the MCP edition of the skill. The `gmc` command-line tool
comes with its own edition; see https://docs.gamemarketcopilot.com.

## Install the skill

### Any Agent Skills-compatible agent (Claude Code, Codex, Cursor, ...)

```bash
npx skills add witchpot-studio/gmc-agent-skills
```

Run it from your project root — the installer writes into the project's
agent skill directories (e.g. `.claude/skills/`, `.agents/skills/`).

### Claude Code plugin (MCP connection + skill in one step)

```
/plugin marketplace add witchpot-studio/gmc-agent-skills
/plugin install game-market-copilot@gmc
```

The plugin bundles the remote MCP server configuration and the skill
together. On first use, sign in with your GMC account when prompted.

### OpenAI Codex plugin (MCP connection + skill in one step)

```bash
codex plugin marketplace add witchpot-studio/gmc-agent-skills
codex plugin add game-market-copilot@gmc
codex mcp login gmc     # OAuth sign-in with your GMC account
```

The plugin registers the remote MCP server and the skill together.

### Google Antigravity plugin (MCP connection + skill in one step)

```bash
agy plugin install https://github.com/witchpot-studio/gmc-agent-skills
```

The plugin registers the remote MCP server and the skill together in the
Antigravity app and CLI. Then sign in with your GMC account:

- **App**: click Customizations in the sidebar, then Installed. Under MCP
  Servers, click Authenticate next to `gmc`, finish the sign-in in your
  browser, and paste the authorization code back into Antigravity.
- **CLI**: run `/mcp`, select `gmc` (marked `[Auth Needed]`), press Enter,
  choose Authenticate, and paste the authorization code in the terminal.

### Upgrading from the `gmc` plugin

Earlier versions named the plugin `gmc`, so an install made with
`gmc@gmc` no longer receives updates. Remove it and install the renamed
plugin: `/plugin uninstall gmc@gmc` then
`/plugin install game-market-copilot@gmc` in Claude Code, or
`codex plugin remove gmc@gmc` then
`codex plugin add game-market-copilot@gmc` in Codex. Your agent may ask
you to sign in to GMC again after the switch.

Prefer separate pieces? Install just the skill with
`npx skills add witchpot-studio/gmc-agent-skills --agent codex` (lands in
`.agents/skills/`, which Codex reads natively), and just the MCP server
with `codex mcp add gmc --url https://gamemarketcopilot.com/mcp`
followed by `codex mcp login gmc`.

### Manual

Copy `skills/gmc-analysis/` into your agent's skill directory, e.g.
`.claude/skills/gmc-analysis/` (project) or `~/.claude/skills/gmc-analysis/`
(global).

## Skills

| Skill | Description |
|---|---|
| [gmc-analysis](skills/gmc-analysis/SKILL.md) | Steam market analysis with GMC: cohort analysis, market sizing, single-title deep dives, and branded chart-card generation. |

## Data usage and attribution

GMC data is observed, not estimated. If you publish numbers or charts
derived from it, follow the citation guidelines: denominator, observation
window, and source type on every figure; no causal claims the data cannot
support. The chart-card reference bundled in the skill produces compliant
charts by construction. Republishing terms: see the GMC Terms of Use
(press/analyst republishing section).

## What the plugin connects to

Nothing in the plugin runs on its own: it has no hooks, commands, scripts,
or local servers. It adds two things to your agent:

- **One remote MCP server**, `gmc`, at `https://gamemarketcopilot.com/mcp`
  (`.mcp.json` for Claude Code and Codex, `mcp_config.json` for
  Antigravity). Your agent sends the MCP requests you make (tool calls and
  their arguments) to that server, signed in with your GMC account through
  OAuth. Tool calls use the monthly credits of your plan.
- **The `gmc-analysis` skill**: Markdown instructions that your agent reads
  locally.

The skill can point your agent to these other places, and only these:

- **The public documentation** at
  [docs.gamemarketcopilot.com](https://docs.gamemarketcopilot.com),
  read as web pages, for questions about plans, credits, and setup. It
  needs no sign-in, and your agent sends only the address of the page it
  reads.
- **Chart cards**, only when you ask for a chart. Your agent writes an HTML
  file on your machine. Opening it in a browser loads fonts from Google Fonts
  (`fonts.googleapis.com`), Chart.js from jsDelivr (`cdn.jsdelivr.net`),
  game cover images from Steam's image server
  (`shared.akamai.steamstatic.com`), and the Game Market Copilot logo from
  `gamemarketcopilot.com`. To turn a card into an image, the skill gives
  `npx playwright screenshot` as one example, which runs only if you or your
  agent choose it.

The plugin sends nothing anywhere else.

## Privacy

Game Market Copilot is operated by Witchpot Inc. How GMC handles account
and request data is described in the
[Privacy Policy](https://gamemarketcopilot.com/legal/privacy). Use of the
service is covered by the
[Terms of Use](https://gamemarketcopilot.com/legal/terms).

## Repository layout

This repo holds the MCP edition of the skill, and it is edited here. The
`@witchpot/gmc` npm package ships the command-line edition, which is kept in
the GMC product repo. Maintainer notes are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See
[NOTICE](NOTICE): the license grants no permission to use the Game Market
Copilot name or logo.

## Support

Issues and feedback: https://gamemarketcopilot.com (contact@witchpot.com)
