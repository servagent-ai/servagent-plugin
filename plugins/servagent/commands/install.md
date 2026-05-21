---
description: One-click install for a tool from servagent.ai (dry-run by default; pass --yes to actually run)
argument-hint: <toolId> [--yes]
allowed-tools: Bash
---

The user wants to install ServAgent tool with ID:

> $ARGUMENTS

Parse `$ARGUMENTS`:
- The tool ID is the first non-flag token
- `--yes` means: actually execute the install command (otherwise: dry-run only)

Step 1 — fetch tool detail:

```bash
TOOL_ID=$(echo "$ARGUMENTS" | awk '{for(i=1;i<=NF;i++)if($i!~/^--/){print $i; exit}}')
YES_FLAG=$(echo "$ARGUMENTS" | grep -qE '(^| )--yes( |$)' && echo 1 || echo 0)

if [ -z "$TOOL_ID" ]; then
  echo "Usage: /servagent:install <toolId> [--yes]"
  exit 1
fi

curl -sS "https://servagent.ai/api/v1/tools/$(printf %s "$TOOL_ID" | jq -sRr @uri)"
```

Step 2 — inspect the response:

- If HTTP is 404 or `success: false`, tell the user the tool ID was not found and stop.
- Extract `data.installCommand` (string or null), `data.name`, `data.protocols`, `data.github.url`, `data.provider.url`.

Step 3 — **safety gate**:

- If `installCommand` is null/empty, tell the user there's no recorded install command. Show the GitHub URL + provider URL so they can install manually. Stop here.
- If `installCommand` is present, **first** present the dry-run preview:

  ```
  ▸ Tool       : <name> (<protocols joined>)
  ▸ Source     : <github.url or provider.url>
  ▸ Will run   : <installCommand>
  ▸ Working dir: <current shell pwd>
  ```

- If `YES_FLAG == 0`: stop here. Tell the user to re-run with `--yes` to actually execute, or copy/paste the command if they want manual control. **Do not run the command.**
- If `YES_FLAG == 1`: run the install command with the user's current shell, surface stdout/stderr in full, and report the exit code:

  ```bash
  bash -lc "<installCommand>"
  ```

Step 4 — post-install:

- If the install command added an MCP server config, remind the user that the ServAgent MCP endpoint (`https://servagent.ai/api/mcp`) is already wired by this plugin and most tools are reachable through it without additional setup.
- If the install command modified `package.json` or `claude_desktop_config.json`, list the new entries.

Refuse to run install commands that look like `rm -rf`, `curl ... | sh` to a non-servagent.ai/non-github.com URL, or anything writing outside the user's home directory — call those out to the user and ask for explicit confirmation instead.
