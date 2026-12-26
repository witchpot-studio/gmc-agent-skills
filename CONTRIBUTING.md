# Contributing to gmc-agent-skills

This repository is the public distribution of the Game Market Copilot plugin
for Claude Code, Codex and Google Antigravity. These notes are for the people and tools that
maintain it.

- The skills under `skills/` are the eleven Game Market Copilot registry
  skills, generated in the GMC product repo
  (`GMC/packages/gmc-cli/skill-registry/`) and copied here with
  `GMC_AGENT_SKILLS_DIR=<this checkout> npm run skill:sync` in
  `GMC/packages/gmc-cli` (`-- --check` reports drift). Do not edit them
  here: change the registry and sync. They work through the Game Market
  Copilot MCP connection the plugin ships (`.mcp.json`), which the client
  signs in to with OAuth, and never tell an agent to run the gmc
  command-line tool or read a credential from the user's machine. The CLI
  `gmc-analysis` skill is not shipped here.
- Every release raises `version` in all four manifests
  (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`
  `metadata.version`, `.codex-plugin/plugin.json`,
  `.antigravity-plugin/plugin.json`) to the same value, and adds a
  `CHANGELOG.md` entry. Installed copies are refreshed only when the version
  changes. The ChatGPT plugin uses the same version number.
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
- Codex installs the plugin from the GitHub default branch: the native
  marketplace manifest names the repo's git URL without a ref, so
  `codex plugin marketplace add ... --ref <branch>` still installs main's
  plugin. Check a branch with `claude plugin validate` and
  `agy plugin validate`, and check Codex after the merge with a fresh
  `CODEX_HOME`.
- Before pushing, run `claude plugin validate --profile directory --strict .`
  and `agy plugin validate .`. The second reports one expected warning: it
  ignores `.mcp.json`, Claude Code's file. Fix any other finding.
  The directory's own policy review checks more than that command, so read
  the plugin's Review tab in the submission portal after each new version.
- Keep everything in English.
