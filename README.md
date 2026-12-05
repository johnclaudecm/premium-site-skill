# premium-site skill

A 9-step agent skill for building a premium-looking website from reference sites:
intake → research → top 10 → pick sections → screenshots → build → hero effect → review → polish → ledger.

The skill itself is [`premium-site/SKILL.md`](premium-site/SKILL.md). It works with OpenCode and with
Claude Code (both use the Agent Skills `SKILL.md` format). The skill starts with a **Step 0** that checks
the tools below and asks before installing anything.

## What each step uses

| Step | Needs | Comes from |
|---|---|---|
| 1, 3, 5, 8 ask the owner | question tool | built in |
| 2 research | subagents, `websearch`, `webfetch` | built in, but `websearch` needs a provider (see Setup step 4) |
| 4 screenshots | a browser tool | Playwright MCP (Setup step 2), or the OpenCode desktop browser pane |
| 5 build | a design skill | **UI/UX Pro Max** (Setup step 3), or **frontend-design**, which is bundled in this repo |

## Setup (OpenCode)

**1. Prerequisites:** Node.js 18+ (for `npx`), Python 3 (UI/UX Pro Max's search scripts) and git.

**2. Add this to `opencode.json`** in your project (or globally in `~/.config/opencode/opencode.json`).
It loads **both** skills from this repo (`premium-site` and `frontend-design`) and adds the Playwright
browser for screenshots:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://raw.githubusercontent.com/johnclaudecm/premium-site-skill/main/"],
  "mcp": {
    "servers": {
      "playwright": {
        "type": "local",
        "command": ["npx", "-y", "@playwright/mcp@latest"]
      }
    }
  }
}
```

Optionally, add a cheaper research subagent for Step 2 under `"agents"`. Use any `provider/model` you
have access to:

```json
"agents": {
  "researcher": {
    "description": "Web research for premium-site Step 2",
    "mode": "subagent",
    "model": "provider/cheaper-model"
  }
}
```

**3. Install UI/UX Pro Max in your project** (run it in the project folder, not globally):

```
npx --yes uipro-cli@2.2.3 init --ai opencode --offline
```

Keep the `@2.2.3` pin and `--offline`. Without `--offline`, `uipro init` downloads the **latest GitHub
release** instead of the packaged copy that was reviewed. If you skip this step, the skill falls back to
the bundled `frontend-design` skill.

**4. Turn on web search.** OpenCode's `websearch` tool needs a provider: OpenCode Web Search (from the
OpenCode Console), or Exa, Tavily, Firecrawl or Parallel with that provider's API key. `webfetch` and
subagents work out of the box.

**5. Run it:** ask the agent `use the premium-site skill` (or `/premium-site`).

**Offline alternative to step 2:** copy the `premium-site` and `frontend-design` folders into
`.opencode/skills/` in your project.

## Setup (Claude Code)

- **Skills:** copy the `premium-site` and `frontend-design` folders to `~/.claude/skills/` (all projects)
  or `.claude/skills/` (one project).
- **UI/UX Pro Max:** `npx --yes uipro-cli@2.2.3 init --ai claude --offline` in the project, then restart Claude Code.
- **Browser:** Claude in Chrome, or the Playwright MCP (`claude mcp add playwright -- npx -y @playwright/mcp@latest`).
- **Web search:** built in.

## Updating

Edit a skill's `SKILL.md`, then bump that skill's `"version"` in `index.json` so OpenCode refreshes its cache.

## Credits

- `frontend-design/` is copied unchanged from [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills/frontend-design),
  © Anthropic, Apache License 2.0 (see `frontend-design/LICENSE.txt`).
- UI/UX Pro Max ([uipro-cli](https://www.npmjs.com/package/uipro-cli), MIT) is installed separately, not bundled.
