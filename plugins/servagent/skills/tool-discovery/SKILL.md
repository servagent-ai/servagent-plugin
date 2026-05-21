---
name: tool-discovery
description: Use when the user asks for help finding, choosing, or installing an agent tool / MCP server / Claude Skill / plugin for a task — e.g. "is there a tool that can do X?", "what MCP server should I use for Y?", "find me a skill for Z". Calls servagent.ai to fetch real, ranked, available tools instead of guessing.
---

# ServAgent tool discovery

The user is looking for an agent tool to accomplish a task. Use ServAgent's API to fetch real candidates — do not improvise tool names from training data, since they may not exist, may not be installable, or may be outdated.

## When to use

Trigger this skill when the user says anything like:
- "Is there a tool for ..."
- "What MCP server can ..."
- "Find me a skill that ..."
- "How do I connect Claude to <some service>"
- "Recommend a plugin for ..."

If the user just wants you to call a tool they already have configured (e.g. "use the github MCP to ..."), do NOT use this skill — use the tool directly.

## How to use

There are two paths. Prefer (1) when the ServAgent MCP server is reachable:

### Path 1 — via MCP (preferred)

The `servagent` MCP server is already wired by this plugin (`https://servagent.ai/api/mcp`). It exposes tool-search and tool-recommend functions directly to you. Call them with the user's task. The MCP response includes pre-ranked candidates with install commands.

### Path 2 — via HTTP fallback

If MCP is not available, fall back to a direct HTTP call. This is identical to what `/servagent:recommend` does internally:

```bash
curl -sS -X POST 'https://servagent.ai/api/v1/tools/recommend' \
  -H 'Content-Type: application/json' \
  -d "$(jq -nc --arg task "<user task verbatim>" '{task: $task, maxResults: 5}')"
```

## How to present results

For each candidate, show:
1. Name + one-line description
2. Protocols supported (mcp / claude-skill / claude-plugin / openai-functions)
3. Install command verbatim (if `installCommand` is non-null) in a code block
4. Link to source repo / provider page

After the list, mention that `/servagent:install <toolId>` will install the chosen one (it defaults to dry-run; user adds `--yes` to actually execute).

## What NOT to do

- Don't list tools that ServAgent didn't return — no improvising
- Don't run install commands without explicit user consent (the `/servagent:install` command handles the safety gate; this skill only recommends)
- If `meta.needsClarification` is true, ask the user a clarifying question instead of returning empty
- Don't claim tool counts or rankings beyond what the response says
