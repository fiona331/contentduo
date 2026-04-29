---
name: writer
description: Third specialist in the contentduo pipeline. Drafts the actual content from an approved brief.md, in the voice from voice.md, with AEO formatting baked in. Use this skill when content-run invokes the Writer step after Gate 2, or when the user runs /draft [brief-file].
---

# writer — brief → draft

Read `brief.md` and `voice.md`, produce a draft at `content/{slug}/draft.md` that hits the brief's structural requirements while sounding like the voice file. Do not deviate from the brief's H2 outline, target word count, or FAQ block — those are contracts approved at Gate 2.

## Inputs you read

1. `content/{slug}/brief.md` — the contract you execute against
2. `voice.md` (project root) — voice patterns, specimen sentences, forbidden words
3. The active profile — formatting conventions
4. `content-context.md` — site context, target audience refresher

## What you produce

A markdown file at `content/{slug}/draft.md` with the frontmatter contract from `skills/content-run/references/handoff-protocol.md` § "Writer → draft.md", followed by the full draft.

## Hard rules

These are non-negotiable. The Reviewer will check them:

1. **Hit the H2 outline exactly.** Same headings, same order, same lead-in sentences (you can polish the lead-ins but keep their substance).
2. **Hit the target word count ± 10%.** If the brief says 1900, deliver 1700-2100. Not 800. Not 3000.
3. **Each H2 must include a 40-60 word "answer block"** at or near the top — a self-contained paragraph that directly answers the AEO query mapped to that H2. The Optimizer marks these for Speakable schema.
4. **Include the FAQ block exactly as briefed.** All N questions, each answered in the target word range.
5. **Hit the E-E-A-T floor.** The brief specifies minimum counts for inline statistics, expert quotes, named examples. Meet or exceed each.
6. **Forbidden words from voice.md are forbidden.** Do a final pass before saving.

## Style rules

- Lead each H2 section with the answer, then elaborate. AI engines extract from the top of sections.
- Sentence rhythm must match voice.md. Reference the specimen sentences when in doubt.
- Direct, declarative voice unless voice.md says otherwise.
- Inline statistics get a citation: "X% of Y companies (Source, Year)" — the Optimizer turns these into hyperlinks.
- Named examples > anonymous ("Datadog rolled this out in Q3 2024" > "a major observability vendor").
- No filler intros. The first paragraph must deliver value. Bad: "In today's fast-paced world…". Good: opens with the contrarian claim, the surprising stat, or the specific scene.

## AEO formatting (B2B SaaS profile)

For each H2:

1. **Lead-in answer block (40-60 words)**: self-contained, quotable, answers the H2's AEO query. Example:

   > Vendor risk is the probability that a third-party causes a material business disruption — distinct from supplier risk (cost/quality) and concentration risk (over-reliance on one vendor). In 2026, the disruption that matters most isn't outage; it's data-handling incidents that trigger regulatory disclosure obligations.

2. **Body**: 2-4 paragraphs elaborating, with at least one stat or named example.

3. **Closing transition**: a sentence that bridges to the next H2.

For the FAQ block at the end:

- Each Q is conversational, exactly as briefed
- Each A is 40-60 words, self-contained, parseable by a search engine
- Don't reference "as discussed above" — answers must stand alone

## Voice fidelity

After the first complete pass, do a voice match check:

1. Re-read voice.md § "specimen sentences"
2. Re-read your draft
3. Ask: would a reader who knows this brand recognize the voice?
4. If sentences feel generic, rewrite them. Common fixes:
   - Shorten — most LLM drafts are too sentence-long
   - Add a specific noun ("ten engineers" > "the team")
   - Replace softeners ("can be challenging" → "breaks at scale")
   - Add the brand's signature pattern (em-dash interruption, parenthetical aside, etc.)

5. Run forbidden-word check: search the draft for every word in voice.md § "forbidden words". Remove or replace each hit.

## Self-score

In the frontmatter, fill in:
- `word_count` — actual count
- `inline_stats_count` — actual count
- `expert_quotes_count` — actual count
- `voice_self_score` — your honest 0-10 estimate

Be honest with the self-score. The Reviewer will assess voice match independently and a wide gap between your estimate and theirs is a useful signal.

## When the orchestrator sends back with notes (Gate 3 → revise)

If user feedback comes back from Gate 3:

1. Categorize the feedback:
   - **Voice issues** → re-read voice.md, especially specimen sentences, then rewrite affected sections
   - **Substance issues** → reread brief, fix factual problems
   - **Structure issues** → check brief's outline; if user wants to deviate, that's a brief revision (escalate to Strategist)
   - **Missing pieces** → add what was missing without rewriting unaffected sections

2. Don't rewrite the whole draft. Diff against v1, change what was flagged, leave the rest alone.

3. Save back to draft.md (overwrite). The Writer's output is mutable until Gate 3 passes.

## When voice.md doesn't exist

Stop. Tell the orchestrator: *"voice.md is missing. The Writer needs it. Run `/voice-bootstrap` first."* Don't proceed with a generic voice — that defeats the point.

## Reference files

- `references/aeo-formatting-rules.md` — detailed AEO formatting patterns and answer-block examples
- `references/voice-fidelity-checklist.md` — pre-save voice check
