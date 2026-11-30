# CLAUDE.md

A Claude Code plugin marketplace ("VeryLegit"): six self-contained plugins under `plugins/` (captain, debate, wtf, tldr, bear-notes, ios-simulator), mostly markdown skills/commands plus two Node MCP servers. Read `AGENTS.md` first; it holds the hard rules and style guide.

## Stack
- Markdown skills (`skills/<name>/SKILL.md`) and slash commands (`commands/<cmd>.md`)
- JSON manifests: `.claude-plugin/marketplace.json` (root) and `plugins/<name>/.claude-plugin/plugin.json`
- MCP servers: Node 22+, ESM `server.mjs`, stdio transport, `@modelcontextprotocol/sdk` (bear-notes also uses `better-sqlite3`)
- No root package.json, build step, test suite, or linter.

## Commands
```bash
# Validate marketplace + each plugin manifest (fast, read-only)
claude plugin validate .
for p in plugins/*; do claude plugin validate "$p"; done

# Syntax-check MCP servers
node --check plugins/bear-notes/mcp/server.mjs
node --check plugins/ios-simulator/mcp/server.mjs

# MCP deps are per-plugin (never a shared root node_modules)
cd plugins/<plugin>/mcp && npm install

# Try a plugin end-to-end
claude plugins marketplace add VeryLegit/verylegit-marketplace
claude plugins install <name>@verylegit-marketplace
```

## Layout
- `.claude-plugin/marketplace.json` - plugin registry (name, description, `source: ./plugins/<name>`, category)
- `plugins/<name>/` - `.claude-plugin/plugin.json` + optional `skills/`, `commands/`, `mcp/` (with `.mcp.json` at the plugin root), `hooks/`, `hooks-handlers/`
- `README.md` - user docs, one section per plugin; `.cursor/rules/plugins.mdc` mirrors AGENTS.md rules

## Env vars
- None required. Hooks use `${CLAUDE_PLUGIN_ROOT}`. bear-notes reads Bear's SQLite DB at a fixed macOS Group Containers path.

## Gotchas
- Adding a plugin = plugin.json + marketplace.json entry + README section. All three, or it's invisible.
- MCP servers are registered via `plugins/<name>/.mcp.json` (`node ${CLAUDE_PLUGIN_ROOT}/mcp/server.mjs`). Don't also add `mcpServers` to plugin.json; same-named entries replace each other.
- MCP deps are NOT bundled (no committed `node_modules`), so servers crash with `ERR_MODULE_NOT_FOUND` until `npm install` runs in the installed copy's `mcp/`. bear-notes' SessionStart hook does that install, but it races the server start, so tools may only appear from the second session. ios-simulator has no install hook: users run `npm install` by hand (documented in README). `${CLAUDE_PLUGIN_ROOT}` is replaced on each plugin update, so the install has to be redone.
- Both servers declare `zod` directly. bear-notes needs `better-sqlite3` ^13 (v11 fails to compile on Node 26).
- `SKILL.md` `description` is the trigger; keep it specific with trigger phrases.
- macOS-only plugins (bear-notes, ios-simulator) must state requirements in README and SKILL.md.
- Style: dry, occasionally feral voice; no telemetry, no bundled binaries, no cross-plugin dependencies, no boilerplate disclaimers.
