# gmc-analysis skill changelog

## 0.18.3 - 2026-12-07

- The skill reads the product documentation as web pages only (`llms.txt`
  and per-page `.md`). The Game Market Copilot server in `.mcp.json` is the
  only MCP server the plugin uses.
- The README names only the one MCP address the plugin declares.
- Entries before 0.18.2 are removed from this file. They described the
  command-line edition this repository used to mirror; this repository's
  git history keeps them.

## 0.18.2 - 2026-12-07

- MCP-only edition. The plugin's copy of the skill works through the Game
  Market Copilot MCP connection alone, which the client signs in to with
  OAuth. Every step that ran the command-line tool is gone, including the
  sign-in check, so the skill no longer uses a login stored on the user's
  machine. The command-line tool ships its own edition.
- The setup check is now a connection check, with `credit_balance` for the
  credits left. Workflows, recipes, pitfalls, quota and chart mapping name
  MCP tools and their inputs. Pitfall P4 (command-line sign-in) is retired;
  the other numbers are unchanged.
- The repository's maintainer notes moved from `AGENTS.md` to
  `CONTRIBUTING.md`.

