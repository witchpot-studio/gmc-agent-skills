# GMC Agent Skills

Agent Skills for AI agents (Claude Code, OpenAI Codex, Google Antigravity,
Cursor, and other [Agent Skills](https://agentskills.io)-compatible tools) working with
[Game Market Copilot](https://gamemarketcopilot.com) — Steam market
analytics built on observed, regularly collected data.

The plugin carries one skill per research job: comparable games, what
players praise and complain about, genre supply, release window crowding,
trend position, event impact, and what changed in a saved game list. A
getting-started skill checks the connection and the credits left, and three
longer reviews (launch prep, pitch triage, claim check) run only when you
name them. Every skill reads the same Game Market Copilot data rules first:
Steam only, data that was not collected is never zero, review counts are not
sales, and every number carries its data date.

## Prerequisites

Connect the GMC MCP server first — the skills are the knowledge layer on
top of that connection. Follow https://gamemarketcopilot.com/connect
(endpoint: `https://gamemarketcopilot.com/mcp`). Your agent signs you in
with OAuth.

**MCP is included on every plan.** A Free workspace has 200 MCP credits a
month, counted apart from its Copilot credits. See
https://gamemarketcopilot.com/plans. The skills install fine without an
account; they just have nothing to talk to until the connection exists.

The `gmc` command-line tool installs the same skills, plus a CLI-only
`gmc-analysis` skill, with `gmc skill install`; see
https://docs.gamemarketcopilot.com.

## Install the skills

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

The plugin bundles the remote MCP server configuration and the skills
together. On first use, sign in with your GMC account when prompted.

### OpenAI Codex plugin (MCP connection + skill in one step)

```bash
codex plugin marketplace add witchpot-studio/gmc-agent-skills
codex plugin add game-market-copilot@gmc
codex mcp login gmc     # OAuth sign-in with your GMC account
```

The plugin registers the remote MCP server and the skills together.

### Google Antigravity plugin (MCP connection + skill in one step)

```bash
agy plugin install https://github.com/witchpot-studio/gmc-agent-skills
```

The plugin registers the remote MCP server and the skills together in the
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

Prefer separate pieces? Install just the skills with
`npx skills add witchpot-studio/gmc-agent-skills --agent codex` (lands in
`.agents/skills/`, which Codex reads natively), and just the MCP server
with `codex mcp add gmc --url https://gamemarketcopilot.com/mcp`
followed by `codex mcp login gmc`.

### Manual

Copy every folder under `skills/` into your agent's skill directory, e.g.
`.claude/skills/` (project) or `~/.claude/skills/` (global).

## Updating

Each release raises the plugin version. Your client does not always pick it
up on its own:

- **Claude Code**: `claude plugin marketplace update gmc`, then
  `claude plugin update game-market-copilot@gmc` (or turn on auto-update
  for the `gmc` marketplace under `/plugin`, Marketplaces).
- **Codex**: `codex plugin marketplace upgrade gmc`. Codex does not refresh a
  Git marketplace by itself.
- **Antigravity**: run the install command again:
  `agy plugin install https://github.com/witchpot-studio/gmc-agent-skills`.
- **`npx skills add`**: run the same command again.

Versions before 1.2.0 installed the `gmc-analysis` skill instead of the
eleven skills. The plugin updates above replace it. With `npx skills add`,
running the command again adds the new skills but leaves `gmc-analysis` in
place: remove it with `npx skills remove gmc-analysis`, adding `-g` if you
installed it globally.

Each `SKILL.md` names its version in `metadata.version`, and
[CHANGELOG.md](CHANGELOG.md) lists what each plugin version changed.

## Skills

| Skill | What it does |
|---|---|
| [gmc-get-started](skills/gmc-get-started/SKILL.md) | Checks the connection, the plan and the credits left, the saved game lists, whether there is data for a game, and what an error means. No research. |
| [gmc-comparable-games](skills/gmc-comparable-games/SKILL.md) | Finds Steam games comparable to a game or a pitch and lines them up by play, benchmark, same-window rivals or rising newcomers. |
| [gmc-player-voices](skills/gmc-player-voices/SKILL.md) | Reports what players praise and complain about, by topic, with short quotes. |
| [gmc-genre-supply](skills/gmc-genre-supply/SKILL.md) | Counts monthly releases in a genre or tag and how their prices split into bands. |
| [gmc-release-window](skills/gmc-release-window/SKILL.md) | Shows how crowded a release week or month is: comparable releases, showcases and Steam events. |
| [gmc-trend-position](skills/gmc-trend-position/SKILL.md) | Places a game on day-aligned curves of comparable games: followers, reviews or price. |
| [gmc-event-impact](skills/gmc-event-impact/SKILL.md) | Compares followers and reviews before and after a sale, an update, a showcase or a festival. |
| [gmc-whats-changed](skills/gmc-whats-changed/SKILL.md) | Reports what changed in a saved game list since the last check. |
| [gmc-launch-prep](skills/gmc-launch-prep/SKILL.md) | A launch review for your own game. Runs only when named. |
| [gmc-pitch-triage](skills/gmc-pitch-triage/SKILL.md) | Triages a batch of pitches or titles for a publisher. Runs only when named. |
| [gmc-claim-check](skills/gmc-claim-check/SKILL.md) | Checks one market claim for a writer. Runs only when named. |

All of them are listed with example requests at
https://docs.gamemarketcopilot.com/agents/gmc-skills.

## Data usage and attribution

GMC data is observed, not estimated. If you publish numbers or charts
derived from it, follow the citation guidelines: denominator, observation
window, and source type on every figure; no causal claims the data cannot
support. Republishing terms: see the GMC Terms of Use
(press/analyst republishing section).

## What the plugin connects to

Nothing in the plugin runs on its own: it has no hooks, commands, scripts,
or local servers. It adds two things to your agent:

- **One remote MCP server**, `gmc`, at `https://gamemarketcopilot.com/mcp`
  (`.mcp.json` for Claude Code and Codex, `mcp_config.json` for
  Antigravity). Your agent sends the MCP requests you make (tool calls and
  their arguments) to that server, signed in with your GMC account through
  OAuth. Tool calls use the monthly credits of your plan.
- **The Game Market Copilot skills**: Markdown instructions that your agent
  reads locally.

The skills can point your agent to these other places, and only these:

- **The public documentation** at
  [docs.gamemarketcopilot.com](https://docs.gamemarketcopilot.com),
  read as web pages, for questions about plans, credits, and setup. It
  needs no sign-in, and your agent sends only the address of the page it
  reads.
- **Steam's own pages**, as links in answers (store pages, and Steamworks
  documentation for event dates). Your agent opens them only if you ask.

The plugin sends nothing anywhere else.

## Privacy

Game Market Copilot is operated by Witchpot Inc. How GMC handles account
and request data is described in the
[Privacy Policy](https://gamemarketcopilot.com/legal/privacy). Use of the
service is covered by the
[Terms of Use](https://gamemarketcopilot.com/legal/terms).

## Repository layout

The skills are generated in the GMC product repo from one registry and
copied here on each release; do not edit them here. The `@witchpot/gmc` npm
package ships the same skills. Maintainer notes are in
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See
[NOTICE](NOTICE): the license grants no permission to use the Game Market
Copilot name or logo.

## Support

Issues and feedback: https://gamemarketcopilot.com (contact@witchpot.com)
