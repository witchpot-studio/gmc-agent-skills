# Contributing to gmc-agent-skills

This repository is the public distribution of the Game Market Copilot plugin
for Claude Code and Codex. These notes are for the people and tools that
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
- The repo is a plugin for both Claude Code and Codex:
  `.claude-plugin/{plugin,marketplace}.json` (Claude Code),
  `.codex-plugin/plugin.json` + `.agents/plugins/marketplace.json` (Codex).
  Both point at the same `skills/` and `.mcp.json`.
- Codex installs resolve from the GitHub default branch (the native
  marketplace manifest uses the repo's git URL). To QA changes before they
  land on main, push a branch and use
  `codex plugin marketplace add witchpot-studio/gmc-agent-skills --ref <branch>`.
- Before pushing, run `claude plugin validate --profile directory --strict .`.
  The directory's own policy review checks more than that command, so read
  the plugin's Review tab in the submission portal after each new version.
- Keep everything in English.
