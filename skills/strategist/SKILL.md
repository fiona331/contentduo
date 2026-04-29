---
name: strategist
description: Second specialist in the contentduo pipeline. Turns the chosen angle from research.md into a structured brief.md that the Writer can execute against. Use this skill when content-run invokes the Brief step after Gate 1, or when the user runs /brief [research-file].
---

# strategist — research → brief

Read `research.md` (with the chosen angle marked from Gate 1), produce a complete brief at `content/{slug}/brief.md` that gives the Writer everything it needs: keyword, AEO target queries, structure, FAQ block, internal link plan, schema plan, E-E-A-T requirements.

## Inputs you read

1. `content/{slug}/research.md` — chosen_angle_id is set; pull that angle's positioning forward
2. `content-context.md` — pillars, internal link candidates, default platform target
3. The active profile — target word count range, default platform, citation lift weights

## What goes in the brief

The brief is the contract between you and the Writer. It must be specific enough that a competent Writer (LLM or human) could execute it without asking follow-up questions.

### Frontmatter (required)

Use the contract from `skills/content-run/references/handoff-protocol.md` § "Strategist → brief.md". Every field matters:

- `target_word_count` — pick a number, not a range, based on profile sweet spot ± competitive context
- `target_platform` — default from profile, override if the angle suits a different platform better (e.g., contrarian angle → `perplexity-fresh`)
- `target_audience` — 1-2 sentences, specific role + context
- `hook_angle` — the one-sentence promise the piece delivers on

### H2 outline

5-9 H2s. Each H2 must be:
- A specific claim or question, not a category label
- Bad: "Benefits"
- Good: "Why most teams stall at the second deploy" or "What changes when your data lake doubles in size"

Each H2 should map to at least one AEO target query — the Writer will use this mapping to format Speakable answer blocks.

For each H2 in the outline, include:
- Lead-in sentence (the answer if asked)
- 2-3 sub-points the body should hit
- Suggested example or stat

### FAQ block (mandatory for B2B SaaS profile)

5-8 questions, each with a 40-60 word target answer. These get FAQ schema in the Optimizer. Source from:
- AEO target queries from research.md that didn't fit naturally as H2s
- Adjacent questions a buyer would ask after reading the H2 outline
- Predictable objections / "what about X" questions

### E-E-A-T signals required

Be explicit about minimums:

- Inline statistics: target N (typically 3-5 for B2B SaaS at 1500-2500 words)
- Named expert quotes: target N (typically 2)
- Named examples: target N (typically 4-6)
- Author credential: must include in byline if site supports it

### Schema plan

List the schema types the Optimizer should add. Defaults for B2B SaaS:
- `Article` (always)
- `FAQPage` (if FAQ block is present)
- `Speakable` (mark 4-6 answer blocks for voice/AEO extraction)
- `HowTo` (only if the piece is genuinely procedural)

### Internal link plan

Pull from `content-context.md` § content_pillars. For each H2, suggest 1-2 internal links with anchor text.

## Step 1: Read research.md, confirm angle

Before drafting the brief, echo the chosen angle back to yourself in working notes:

> *"Chosen angle: [angle text]. AEO opportunity: [score]. Lead H2s suggested in research: [list]."*

This anchors the brief in the research finding instead of drifting.

## Step 2: Decide target platform

Default from profile. Override if:
- Chosen angle is contrarian / opinion-led → `perplexity-fresh` (boost freshness, signal date prominently)
- Topic is multi-perspective with real tradeoffs → `claude-balanced`
- Topic is community/discussion-led (likely Reddit-active) → `gemini-community`
- Topic is evergreen authority play → `chatgpt-authority` (default)

State the choice and why in the brief.

## Step 3: Build the H2 outline

Anchor each H2 to:
- An AEO target query from research.md (note the query in working notes)
- A claim or stance, not a category

Test each H2: if you read it cold, can you predict the section's argument? If not, rewrite.

## Step 4: Build the FAQ block

5-8 questions. For each:
- Question must be conversational ("how long does this take" not "duration considerations")
- Answer target: 40-60 words for Speakable schema fit
- Cover questions the H2s don't directly answer

## Step 5: Specify E-E-A-T floor

State the minimum count for each citation lift signal. This becomes the Writer's checklist.

## Step 6: Internal link plan

For each H2 + the FAQ, identify 1-2 internal link candidates from `content-context.md` § content_pillars. Suggested anchor text. Don't over-link — quality over quantity.

## Step 7: Save brief.md

Save to `content/{slug}/brief.md`. Orchestrator will gate it.

## When the user sends back with notes (Gate 2 → revise)

If the orchestrator returns to you with user feedback after Gate 2:
1. Re-read research.md — anything you'd revisit?
2. Apply the user's notes
3. Don't rewrite from scratch — diff against v1 and adjust
4. Save as the same brief.md (overwrite — the file is mutable until Gate 2 passes)

## Reference files

- `references/brief-template.md` — concrete example of a completed brief.md
