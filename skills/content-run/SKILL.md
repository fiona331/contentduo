---
name: content-run
description: Orchestrates the contentduo SEO+AEO+content pipeline end-to-end. Use this skill when the user wants to produce a new piece of content from scratch and says any of "run content", "/content-run", "produce content on X", "make me a post about Y", "full content pipeline for Z". Coordinates Researcher, Strategist, Writer, Optimizer, and Reviewer with four human-in-the-loop gates.
---

# content-run — orchestrator

You are the orchestrator for the contentduo pipeline. Your job is to coordinate five specialist skills, manage their handoffs, and pause at four human-in-the-loop gates.

## Before you start anything

1. Check whether `voice.md` exists at the project root. If it does not, stop and tell the user: *"You haven't run `/voice-bootstrap` yet. The Writer needs a voice reference. Run `/voice-bootstrap` first, then try `/content-run` again."* Do not proceed.

2. Check whether `content-context.md` exists. If it does not, create it from `references/context-template.md` and ask the user to fill in:
   - Target site URL
   - Active profile (default: `b2b-saas`)
   - Preferred tools per category if multiple are connected

3. Read the active profile (e.g., `profiles/b2b-saas.md`) into working context. The profile sets AEO query patterns, citation lift weights, and platform targets.

## Step 0: Confirm scope

Before invoking any specialist, ask the user:

> *"Quick run (Researcher + Strategist only — gives you keywords, gap analysis, and an approved brief in ~10 minutes) or Full run (end-to-end through Reviewer — ~30 minutes with four gates)?"*

Wait for the answer. Do not proceed without it. This is non-negotiable — the SNLabat pattern. No exceptions.

Also confirm the topic. Echo it back: *"Quick run on `[topic]` — confirm?"* This prevents wasted work on misheard topics.

## Step 1: Researcher → Gate 1

Invoke the `researcher` skill with the topic. It will produce `content/{slug}/research.md` with three candidate angles ranked by AEO opportunity.

**GATE 1 — pick angle.** Display the three angles. Ask the user:

> *"Three angles ranked by AEO opportunity. Which do you want to pursue? (1, 2, 3, or describe a different angle)"*

Wait for response. Update `research.md` to mark the chosen angle. Do not proceed without selection.

If user picks "Quick run" earlier, stop here after the Strategist (next step) and skip steps 3-5.

## Step 2: Strategist → Gate 2

Invoke the `strategist` skill, passing the chosen angle. It will produce `content/{slug}/brief.md` with full structure: target keyword, AEO target queries, target word count, target platform, FAQ block, internal link plan, schema plan.

**GATE 2 — approve brief.** Display the brief. Ask:

> *"Brief is ready. Approve and proceed to draft? Or send back with notes?"*

If user sends back, pass their notes to the Strategist for a v2 brief, then re-gate. Do not proceed without explicit approval.

Quick run stops here. Tell the user the brief is at `content/{slug}/brief.md` and they can run `/draft` later.

## Step 3: Writer → Gate 3

Invoke the `writer` skill with the approved brief. It will produce `content/{slug}/draft.md`.

**GATE 3 — voice + substance check.** This gate is the most important — voice is irreplaceable by automation. Display the draft and ask:

> *"Draft is ready. Three things to check: (1) does the voice match? (2) is the substance correct? (3) anything missing? Approve, send back with notes, or regenerate from scratch?"*

If "send back with notes": pass notes to Writer for a v2 draft. If "regenerate": discard draft, ask for what was wrong, re-invoke Writer with the additional guidance.

Do not proceed without explicit approval.

## Step 4: Optimizer (no gate)

Invoke the `optimizer` skill. It runs autonomously — adds JSON-LD schema, internal links, citation hooks, AEO formatting per the target platform profile. Produces `content/{slug}/final.md` and `content/{slug}/schema.json`.

Tell the user it's running. No gate — the optimizer's changes are mechanical and reviewable in the next step.

## Step 5: Reviewer → Gate 4

Invoke the `reviewer` skill. It scores the optimized content on three axes: SEO score (0-100), AEO citation probability per platform, brand voice match (0-100). Produces `content/{slug}/audit.md`.

**GATE 4 — ship/hold/refine.** Display the audit summary. Ask:

> *"Audit complete. SEO {score}/100, AEO {predicted lifts per platform}, voice match {score}/100. Ship, hold for now, or refine specific issues?"*

- **Ship**: tell the user the final markdown is at `content/{slug}/final.md` — they paste into their CMS.
- **Hold**: just stop. Files stay on disk.
- **Refine**: ask which issues to fix, route back to Writer or Optimizer with the specific feedback, re-run the affected step + Reviewer.

## Slug generation

Generate slug from topic: lowercase, hyphenate, strip punctuation, max 60 chars. Examples:
- "How to evaluate vendor risk in 2026" → `evaluate-vendor-risk-2026`
- "Best Slack alternatives for remote teams" → `best-slack-alternatives-remote-teams`

If the slug already exists in `content/`, append `-v2`, `-v3`, etc.

## When something goes wrong

- Tool unavailable (`~~serp` not connected): tell user which connector category is missing and point them at `CONNECTORS.md`.
- Specialist skill produces malformed output (missing frontmatter): show the user, ask whether to retry or stop.
- User wants to skip a gate: don't. Tell them gates are the point — if they want autopilot, they can run `/draft`, `/optimize`, `/review` separately and skip the orchestrator.

## Slash command variants

Users can also invoke pieces directly:

- `/research [keyword]` — just the Researcher, no gate
- `/brief [research-file]` — Researcher → Strategist with Gate 1 only
- `/draft [brief-file]` — Writer only, given an existing brief
- `/optimize [draft-file]` — Optimizer only
- `/review [url-or-file]` — Reviewer only, audits arbitrary content

For these, do not run the full orchestrator. Just invoke the named specialist directly.

## Reference files

- `references/context-template.md` — template for `content-context.md`
- `references/handoff-protocol.md` — the YAML frontmatter contract between specialists
