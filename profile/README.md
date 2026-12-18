# Voyageur Works

Small, well-tested open-source tools for people who work with AI coding agents.

## Which tool do I need?

- **Hand a task to another agent and get the answer back?** Use handoff-desk.
- **About to make a private repo public?** Run launch-guard first.
- **Want proof that an MCP server really starts in real clients?** Use mcp-proof.

| Tool | What it does | Try it |
|---|---|---|
| [handoff-desk](https://github.com/voyageurworks/handoff-desk) ([npm](https://www.npmjs.com/package/@voyageurworks/handoff-desk)) | MCP server that hands a task from Claude Code, Cursor or Codex to a personal agent through a folder of markdown notes, and reads the answer back. | `npx -y @voyageurworks/handoff-desk setup` |
| [launch-guard](https://github.com/voyageurworks/launch-guard-pack) ([npm](https://www.npmjs.com/package/@voyageurworks/launch-guard-pack)) | Checks a private git repository before you make it public, without printing what it finds. | `npx -y @voyageurworks/launch-guard-pack path/to/your/repo` |
| [mcp-proof](https://github.com/voyageurworks/mcp-proof) ([npm](https://www.npmjs.com/package/@voyageurworks/mcp-proof)) | Proves an MCP server really starts in real clients, with dated, labelled evidence. | `npx -y @voyageurworks/mcp-proof run -- npx -y your-mcp-server` |

You need Node.js 22 or newer. Each repo's README and docs have the full setup, including Windows PowerShell notes.

All three are MIT licensed. Bug reports, ideas and pull requests are welcome on each repo.
