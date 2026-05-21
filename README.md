# servagent-plugin

Official Claude Code plugin + marketplace for [ServAgent](https://servagent.ai).

This repository serves two roles:

1. **Marketplace** — `.claude-plugin/marketplace.json` at the root catalogues the ServAgent plugin.
2. **Plugin source** — `plugins/servagent/` contains the actual plugin (manifest, commands, skills, MCP pre-config).

## Install (end users)

```
/plugin marketplace add servagent-ai/servagent-plugin
/plugin install servagent@servagent
```

After install, you can run:

- `/servagent:recommend <task>` — recommend MCP/Skill/Plugin tools for a task
- `/servagent:search <keyword>` — keyword search over 4000+ tools
- `/servagent:install <toolId>` — one-click install with dry-run safety gate

You can also just ask Claude in natural language ("is there an MCP server for Stripe?") — the bundled `tool-discovery` skill will trigger automatically.

The plugin also pre-wires `https://servagent.ai/api/mcp` as an MCP server so search/recommend are reachable through MCP protocol without any slash command.

## Update

```
/plugin update servagent@servagent
```

Versions are pinned to the `version` field in `plugins/servagent/.claude-plugin/plugin.json`. Bumping that field publishes a new release to all marketplace consumers.

## Develop locally

```
git clone https://github.com/servagent-ai/servagent-plugin.git
cd servagent-plugin
/plugin marketplace add .
/plugin install servagent@servagent --scope local
```

Validate the manifest:

```
claude plugin validate plugins/servagent --strict
```

## License

MIT — see [LICENSE](./LICENSE).
