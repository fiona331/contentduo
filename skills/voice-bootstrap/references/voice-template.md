# voice.md template

```markdown
---
generated_at: 2026-04-29
references_used: 3
confidence: high  # one of: low, medium, high
---

# Brand voice

## Quick characterization
One sentence describing the voice. Specific, not vague.

## Sentence rhythm
- Average length: X words
- Range: Y to Z
- Fragment use: rare / occasional / frequent
- Notable: [e.g., "frequently uses em-dash interruptions for emphasis"]

## Vocabulary
- Tier: technical / plain / mixed
- Signature words: [list 5-10]
- Avoided words: [list 5-10]

## Hedge patterns
- Frequency: rarely / sometimes / often
- Common forms: [e.g., "often", "tends to", "in our experience"]
- Notable absences: [e.g., "never uses 'I think' or 'I believe'"]

## Stance
- Default posture: direct claims / measured caveats / contrarian
- Trade-off acknowledgment: explicit / implicit / absent
- Example: [paste 1-2 sentences showing typical stance]

## Examples + specificity
- Examples: named / anonymized / mixed
- Specificity level: high / medium / low
- Notable: [e.g., "always names companies by full name first reference, abbreviates after"]

## Tone color
[1-2 sentences on the emotional register — dry, warm, sardonic, earnest, etc.]

## Formatting habits
- Headers: how often, what level, casing
- Lists: bullet vs. numbered, frequency
- Callouts: yes/no, what kind
- Punctuation: em-dashes, parentheticals, semicolons

## Opening patterns
[Describe how pieces typically start. Quote 1-2 examples.]

## Closing patterns
[Describe how pieces typically end. Quote 1-2 examples.]

## Forbidden words
List words the brand never uses (5-15 items)

## Specimen sentences
[5-10 verbatim sentences from references, chosen because they're maximally "them"]

1. "..."
2. "..."
...

## Notes for the Writer
[Free-form. Anything else worth telling the Writer agent. E.g., "Avoid em-dashes (overused in v1), prefer commas." Or "Always include one concrete number per major section."]
```

## How the Writer uses this file

The Writer reads `voice.md` at the start of every draft. The "specimen sentences" section is the most important part — Claude pattern-matches those better than abstract descriptions. The "forbidden words" list is checked during draft generation.

The Reviewer also reads this file to score voice match (0-100) on every audit.
