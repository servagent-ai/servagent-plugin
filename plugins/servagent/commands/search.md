---
description: Keyword search over ServAgent's tool registry (4000+ MCP / Skill / Plugin tools)
argument-hint: <keyword> [category=<cat>] [protocol=<mcp|claude-skill|claude-plugin|openai-functions>]
allowed-tools: Bash
---

The user wants to search ServAgent for tools matching:

> $ARGUMENTS

Parse `$ARGUMENTS` for an optional `category=<cat>` and `protocol=<p>` filter. Everything that's not a filter is the keyword.

Build the request:

```bash
KEYWORD=$(echo "$ARGUMENTS" | sed -E 's/[[:space:]]*(category|protocol)=[^[:space:]]+//g' | sed -E 's/^[[:space:]]+|[[:space:]]+$//g')
CATEGORY=$(echo "$ARGUMENTS" | grep -oE 'category=[^[:space:]]+' | cut -d= -f2 || true)
PROTOCOL=$(echo "$ARGUMENTS" | grep -oE 'protocol=[^[:space:]]+' | cut -d= -f2 || true)

URL="https://servagent.ai/api/v1/tools?pageSize=10"
[ -n "$KEYWORD" ]  && URL="${URL}&search=$(printf %s "$KEYWORD"  | jq -sRr @uri)"
[ -n "$CATEGORY" ] && URL="${URL}&category=$(printf %s "$CATEGORY" | jq -sRr @uri)"
[ -n "$PROTOCOL" ] && URL="${URL}&protocol=$(printf %s "$PROTOCOL" | jq -sRr @uri)"

curl -sS "$URL"
```

Present results as a compact table or bullet list:
- **Name** — `tool.description` (truncated to one line)
- Category / Protocols / Stars (`tool.github.stars` if present)
- Tool ID (so the user can run `/servagent:install <id>`)

Mention `meta.total` at the end so the user knows how many more results exist.
