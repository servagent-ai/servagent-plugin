---
description: Recommend MCP servers / Claude Skills / agent tools for a natural-language task via servagent.ai
argument-hint: <task description>
allowed-tools: Bash
---

You are helping the user find the best agent tool(s) for the following task:

> $ARGUMENTS

Use the ServAgent recommendation API to fetch the top 5 most relevant tools.

Run exactly this command, replacing nothing (the user task is already substituted into `$ARGUMENTS`):

```bash
curl -sS -X POST 'https://servagent.ai/api/v1/tools/recommend' \
  -H 'Content-Type: application/json' \
  -d "$(jq -nc --arg task "$ARGUMENTS" '{task: $task, maxResults: 5}')"
```

When you have the JSON response:

1. If `data` is empty AND `meta.needsClarification` is true, ask the user to clarify what kind of tool they want (the query was too vague).
2. Otherwise, for each item in `data` (up to 5), present a compact summary:
   - **Name** (`tool.name`) — score `relevanceScore`/100
   - One-line `tool.description`
   - Protocol badges (`tool.protocols` joined by `, `)
   - `tool.github.url` if present
   - The exact `installCommand` if non-null (verbatim, in a fenced code block)
   - The reason text (`reason`) if present
3. After the list, tell the user they can run `/servagent:install <toolId>` for any of them, passing the `tool.id` value, and that `--yes` will skip the dry-run preview.

Do NOT speculate about tools that were not returned. Do NOT invent install commands. If `installCommand` is null, say "no install command on record yet".
