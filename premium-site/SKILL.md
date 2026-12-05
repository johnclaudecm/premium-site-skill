---
name: premium-site
description: Reference-driven premium website build ("$10k site" workflow). Intake (niche, shop, style) → 2 research subagents find reference sites → ranked top 10 → owner picks → section screenshots → build prompt with clarifying questions → signature hero effect → review pass → polish pass → ledger update. Use when the user types /premium-site or asks to build a premium / expensive-looking website from reference sites.
---

# /premium-site

Builds a site that looks premium and expensive by borrowing the best sections from several
reference sites. Never copy one site exactly; borrow what works from each.

**Tools:** wherever this says "ask", use your question tool if you have one (multiple-choice is best),
otherwise ask in chat and wait. "Subagent" means your task/subagent tool. If you have none, do that
research step yourself.

**Ledger:** `docs/reference/premium-site-ledger.md` in the project lists the reference sites used,
liked and disliked in earlier runs. If it doesn't exist, create it with three headings: Used, Liked,
Disliked. Read it at the start and update it at the end.

**No-copy rule:** take layout, motion and hover behaviour from references. Never take their text, logos, photos, award names
or brand names. They are real businesses.

## Step 0: Check your tools (before anything else)

This skill needs three things. Check each one, then tell the owner in one short list what is ready and what is missing.

1. **A design skill** for Step 5. Prefer `ui-ux-pro-max`. If it isn't installed, use `frontend-design`,
   which ships in this same repo. If neither is loaded, ask before installing UI/UX Pro Max into the
   project (project only, never global):
   `npx --yes uipro-cli@2.2.3 init --ai opencode --offline`
   (use `--ai claude` in Claude Code). Keep the version pin and `--offline`. Without `--offline` it
   downloads the latest GitHub release instead of the reviewed packaged copy. It needs Node.js and Python 3.
2. **A browser tool** for Step 4 screenshots, e.g. the Playwright MCP server (`npx -y @playwright/mcp@latest`).
   Other options are the OpenCode desktop browser pane, or Claude in Chrome in Claude Code. If there is none,
   the owner can take the screenshots instead (see Step 4).
3. **Web search** for Step 2 (`websearch` plus `webfetch`). In OpenCode, `websearch` needs a provider:
   OpenCode Web Search, or Exa / Tavily / Firecrawl / Parallel with an API key. If it's off, ask the owner
   to turn it on (see the repo README). Do not run the research step on memory alone.

Never install anything without the owner's OK. Never pipe a remote script into a shell.

## Step 1: Intake (ask, before any research)

Read the ledger first. Then ask:
1. **Niche** (required), e.g. auto detailing, roofing, med spa.
2. **Shop:**
   - Real shop: the owner gives name, phone, city, area, hours and services. Ask for anything missing.
   - Demo shop with the owner's details: they give the name and city, plus any extras.
   - Generate a demo shop: invent a believable name, city, phone, hours and services, then show them for OK.
3. **Style / mood:** dark cinematic · light editorial · bold colour · minimal luxury ·
   **"agent's recommendation"** (pick from the niche and the ledger's likes, and say why in one line).
4. **Must-include / avoid URLs.** First show the ledger's Used / Liked / Disliked lists so the owner can
   reuse a liked site or exclude a disliked one. Disliked sites are always excluded.

## Step 2: Research (2 subagents, cheaper model if available)

First tell the owner: **"Spawning 2 research subagents."** Then launch both at the same time. Each
brief contains: niche, style, the exclusion list (ledger Disliked + Used + the owner's avoid list),
and these rules word for word:

> Only search your assigned domains. Scan up to 25 candidates from search results, then fully
> fetch only your top 8. Judge: does it look premium and expensive, motion quality, mobile quality,
> fit for a <niche> business. Return exactly 8 items: URL, then max 3 bullets (what makes it premium,
> which section is worth borrowing, any weakness). No other prose.

- **Agent A, design galleries only:** awwwards.com, cssdesignawards.com, godly.website,
  land-book.com, siteinspire.com, lapa.ninja. Return the live site URL, not the gallery page.
- **Agent B, live business sites only:** the top real businesses in the niche worldwide, plus
  luxury brands in nearby fields (e.g. auto detailing → Porsche, ceramic-coating brands, PPF studios).
  Must NOT search Agent A's domains.

## Step 3: Merge → top 10

Dedupe by URL (normalise: strip `www.`, trailing `/`, query). Rank all candidates and show a **top 10** table:

| # | Site (URL) | Premium | Motion | Mobile | Niche fit | Borrow (section) |

Scores are 1–10. Mark **your recommended 5** with ⭐, each with one line on why and which section to take
(e.g. "hero from #2, pricing cards from #5, footer from #7"). Then ask the owner which references and
which sections to take from each (allow multiple picks).

## Step 4: Capture references

For each picked section, open the site in a browser tool (Playwright MCP by default) and screenshot ONLY that section:
section by section, never the full page. If a reference lacks a section we need (e.g. pricing),
suggest another site for that one section and capture it separately.

Save the screenshots numbered in `docs/reference/<template-name>/` (or `reference/` if the project
has no docs folder), e.g. `1.png` hero, `2.png` services. Write `REFERENCE.md` next to them:
number → source URL → what to borrow, plus the no-copy rule.

If you have no browser tool, ask the owner to take the screenshots and drop them in that folder.

## Step 5: Build prompt

Start the build by loading the design skill from Step 0: `ui-ux-pro-max` if it is installed, otherwise
the bundled `frontend-design`. Use it for the style, palette, font pairing and UX checks, then follow
this skill for the references and content.
Then write the prompt:

> Build a premium website for <shop> (<niche>, <city>). It should look expensive, modern and
> technically impressive, with elegant animations that load well on any device. Use the design
> references in <folder>: 1.png is the hero section, 2.png is …, … Use <shop's real/demo
> content>. Ask me any clarifying questions you need before building.

**The last line matters.** Ask the owner 4–6 questions (fonts, sections, animation level, copy tone,
hero idea) and wait for the answers. Save the answers to `docs/reference/<template-name>/BUILD.md`.
Plan, then build.

**Project rules:**
- Follow the project's own conventions (AGENTS.md / README / templates README) for where the site lives.
- Mobile-first is a hard requirement. No new npm dependencies unless the owner OKs them.
- Use free-licence stock media only (e.g. Pexels, Unsplash) and list every file's source in a `CREDITS.md`.
- Never deploy or push unless the owner says ship it. Commit locally.

## Step 6: Signature hero effect

A plain hero is boring. Propose ONE restrained interaction that matches the references (e.g. a
cursor-spotlight reveal, or a scroll-linked gauge). Keep it crisp, not gimmicky: no pulsing glows or
liquid-metal effects. It must have a touch/mobile fallback and respect `prefers-reduced-motion`.
Describe the effect precisely (radius, easing, layers), then build it.

## Step 7: Review pass

Ask the owner to scroll the site and list everything that feels off. Fix ALL of it in one batch and
commit it as one group. Common items: abrupt page transitions, laggy cursor effects, overflow on
mobile, fonts that don't match the reference.

## Step 8: Polish pass

Grade the site honestly, 1–10 with one line each, on:
- **Typography:** any overused AI fonts like Inter?
- **Colour:** is the palette restrained?
- **Hierarchy:** does text sizing guide the eye?
- **Animation:** is it smooth and intentional?
- **Mobile:** designed for phones, or just shrunk?
- **Copy:** specific, or generic AI filler?

The owner picks which points to fix (don't fix ones they disagree with), then fix them in one batch.
Optional afterwards: a 2-critic loop (one sales critic, one design critic) for scored rounds.

## Step 9: Update the ledger

Add every site the owner was shown and what happened to it:
- **Used:** with the sections taken.
- **Liked:** with the features they liked.
- **Disliked:** with the reason.

Add the date and niche. Keep one line per site, and update the line if the site is already listed.
