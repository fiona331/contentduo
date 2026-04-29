# Voice fidelity checklist

Run this before saving draft.md. Five minutes, catches most of the failure modes.

## 1. Sentence length spot check

Pick three random paragraphs from your draft. Compute average sentence length. Compare to voice.md § "Sentence rhythm".

| If your draft says | voice.md says | Action |
| --- | --- | --- |
| 22 words avg | 14 words avg | Cut. Most LLM drafts run long. Look for sentences with two ideas — split them. |
| 8 words avg | 14 words avg | Combine. You may have over-corrected. |
| ±2 words | within tolerance | Move on |

## 2. Forbidden word search

Open voice.md § "Forbidden words". Search the draft for each. If you find a hit:
- Replace with the closest acceptable synonym
- If no clean replacement exists, restructure the sentence

Common forbidden-word offenders LLMs reach for:
- "leverage" (almost universally banned)
- "robust"
- "seamless"
- "delve"
- "tapestry"
- "navigate"
- "in today's fast-paced world"

If voice.md is silent on these, default to caution — most brands ban most of them.

## 3. Specimen sentence comparison

Read voice.md § "Specimen sentences" out loud. Then read three of your strongest sentences out loud. Do they feel like the same writer?

If not — pick the most "off" sentence and rewrite it. Then re-read. Iterate until 80%+ of paragraphs pass the ear test.

## 4. Opening pattern check

voice.md § "Opening patterns" tells you how this brand starts pieces. Does your first paragraph match?

Common openers by brand archetype:

| Archetype | Opener pattern |
| --- | --- |
| Contrarian | "Most teams [common belief]. They're wrong." |
| Anecdote | "In [year], [specific scene]. We learned [lesson]." |
| Stat | "[Number] [unit] of [population] [verb]. Here's why that matters." |
| Question | "[Provocative question]?" |
| Direct claim | "[Strong assertion in first sentence, no setup]." |

If your opener doesn't match the brand's pattern, rewrite. The first paragraph determines whether voice feels right for the rest of the read.

## 5. Closing pattern check

Same drill for voice.md § "Closing patterns". Common closers:

| Archetype | Closer pattern |
| --- | --- |
| Call to action | One specific next step the reader can take |
| Open question | A question that invites reflection or response |
| Summary punchline | One-sentence distillation that crystallizes the argument |
| Resource pointer | "More on [adjacent topic]: [link]" |

## 6. Stance consistency

Did you hedge on the central claim? voice.md § "Stance" tells you how confident this brand is. If the brief made a sharp claim ("most frameworks are wrong") and your draft softens it ("some frameworks may have limitations"), rewrite.

## 7. Structural elements

Did you use the brand's formatting habits?
- Em-dash use (frequent / occasional / never)
- Parenthetical asides (yes / no)
- Bullet lists (when, what kind)
- Callouts / blockquotes (yes / no, what for)

Match voice.md § "Formatting habits".

## When you're done

Update the frontmatter `voice_self_score` field. Be honest:

- 9-10: You're confident this is indistinguishable from a top-tier brand piece
- 7-8: Solid but not perfect — flag specific paragraphs you want the Reviewer to look at
- 5-6: Working draft, voice match is shaky in places, would benefit from human revision
- <5: Stop. Don't save. Re-run the checklist before submitting to Gate 3.
