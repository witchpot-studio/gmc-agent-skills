# Contributing to gmc-agent-skills

This repository is the public distribution of the Game Market Copilot plugin
for Claude Code, Codex and Google Antigravity. These notes are for the people and tools that
maintain it.

- The plugin's skill (`skills/gmc-analysis/`) is the MCP-only edition. It
  works through the Game Market Copilot MCP connection the plugin ships
  (`.mcp.json`), which the client signs in to with OAuth. It must never tell
  an agent to run the gmc command-line tool, read a stored login, or read any
  other credential from the user's machine: the Claude plugin directory
  refuses a plugin that does.
- The skill is no longer mirrored from the GMC repo. The sync there
  (`npm run skill:sync` in `GMC/packages/gmc-cli`) is paused: from 0.19.0
  that copy is the CLI and chart-card skill, and this repo keeps its own
  MCP-only edition. Edit the skill here. Do not run that sync with
  `--force`: it would replace the MCP-only edition with the CLI skill.
- Keep `version` in every manifest equal to the skill's frontmatter
  `metadata.version`, and add a CHANGELOG entry for each version.
- This repo is public. Only distribution content belongs here: skill docs,
  plugin and marketplace manifests, the remote MCP client config, the logo,
  and the license files. No scripts or other code, and no `AGENTS.md`,
  `CLAUDE.md` or `.claude/rules` files: the Claude plugin directory accepts
  those only from verified organizations. No product code, no collection
  internals, no secrets, no tokens.
- The repo is a plugin for Claude Code, Codex and Google Antigravity:
  `.claude-plugin/{plugin,marketplace}.json` (Claude Code),
  `.codex-plugin/plugin.json` + `.agents/plugins/marketplace.json` (Codex),
  `.antigravity-plugin/plugin.json` (Antigravity). All three use the same
  `skills/`. Claude Code and Codex read the MCP server from `.mcp.json`;
  Antigravity reads it from `mcp_config.json`. Keep the two files naming
  the same server.
- Antigravity cuts a preloaded `SKILL.md` body at 24,000 bytes, and
  `agy plugin validate` warns above that. Keep `SKILL.md` under that and put
  topic detail in `references/`.
- Codex installs resolve from the GitHub default branch (the native
  marketplace manifest uses the repo's git URL). To QA changes before they
  land on main, push a branch and use
  `codex plugin marketplace add witchpot-studio/gmc-agent-skills --ref <branch>`.
- Before pushing, run `claude plugin validate --profile directory --strict .`
  and `agy plugin validate .`. The second reports one expected warning: it
  ignores `.mcp.json`, Claude Code's file. Fix any other finding.
  The directory's own policy review checks more than that command, so read
  the plugin's Review tab in the submission portal after each new version.
- Keep everything in English.
