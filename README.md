# premium-site skill

A 9-step agent skill for building a premium-looking website from reference sites:
intake → research → top 10 → pick sections → screenshots → build → hero effect → review → polish → ledger.

The skill itself is [`premium-site/SKILL.md`](premium-site/SKILL.md). It works with OpenCode and with
Claude Code (both use the Agent Skills `SKILL.md` format).

## Use it in OpenCode

**Option A: load it straight from GitHub (stays up to date).** Add this to `opencode.json`
(in the project, or globally in `~/.config/opencode/opencode.json`):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://raw.githubusercontent.com/johnclaudecm/premium-site-skill/main/"]
}
```

**Option B: copy it into a project.** Put the folder at `.opencode/skills/premium-site/SKILL.md`.

Then ask the agent: `use the premium-site skill` (or `/premium-site`).

## Use it in Claude Code

Copy the `premium-site` folder to `~/.claude/skills/premium-site/` (all projects) or
`.claude/skills/premium-site/` (one project).

## Updating

Edit `premium-site/SKILL.md`, then bump `"version"` in `index.json` so OpenCode refreshes its cache.
