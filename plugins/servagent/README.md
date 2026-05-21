# ServAgent for Claude Code

Discover, recommend, and install agent tools — MCP servers, Claude Skills, plugins — directly from your Claude Code session.

## What this gives you

| | |
|---|---|
| `/servagent:recommend <task>` | Natural-language tool recommendation. Returns the top 5 most relevant tools from servagent.ai for any task. |
| `/servagent:search <keyword>` | Keyword search over 4000+ indexed tools. Supports `category=` and `protocol=` filters. |
| `/servagent:install <toolId>` | One-click install for any tool. Default dry-run; add `--yes` to actually execute. Includes safety gates against destructive commands. |
| `tool-discovery` skill | Claude auto-invokes this when you ask things like "is there a tool for X?" or "what MCP server should I use for Y?" — no slash command required. |
| ServAgent MCP server | Pre-wired (`https://servagent.ai/api/mcp`). Search and recommend tools directly via MCP protocol, no command needed. |

## Install

```
/plugin marketplace add servagent-ai/servagent-plugin
/plugin install servagent@servagent
```

## Update

```
/plugin update servagent@servagent
```

Claude Code checks the marketplace for new versions automatically; the command above forces a refresh.

## Privacy

This plugin only talks to `servagent.ai`. No telemetry, no third-party calls. The recommendation API is rate-limited (100 req/min per IP) and does not require an account for read-only operations.

## Source

- Homepage: <https://servagent.ai>
- Issues / contributions: <https://github.com/servagent-ai/servagent-plugin>
- License: MIT
