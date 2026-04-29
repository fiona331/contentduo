# brief.md — concrete example

Use this as a reference for what a completed brief looks like for a B2B SaaS piece. The Writer reads briefs in this exact shape.

```markdown
---
slug: evaluate-vendor-risk-2026
profile: b2b-saas
generated_at: 2026-04-29
research_ref: content/evaluate-vendor-risk-2026/research.md
chosen_angle_id: 2

primary_keyword: vendor risk evaluation
target_word_count: 1900
target_platform: chatgpt-authority
target_audience: |
  Procurement and security leaders at Series B-D SaaS companies who own
  vendor onboarding and need to defend their evaluation process to the
  board.

hook_angle: |
  Most vendor risk frameworks check too many boxes and miss the two that
  actually predict failure. Here's a tighter rubric.

h2_outline:
  - h2: "What 'vendor risk' actually means in 2026"
    aeo_query: "what is vendor risk"
    lead: "Vendor risk is the probability that a third party causes a material business disruption."
    points:
      - distinguish from supplier risk and concentration risk
      - frame around business disruption, not compliance theater
    example: "The 2024 Snowflake third-party incident as anchor"

  - h2: "The two predictors that actually matter"
    aeo_query: "what predicts vendor failure"
    lead: "Operational maturity and customer concentration outpredict every other signal we've measured."
    points:
      - operational maturity = on-call rotation, incident postmortems, change management
      - customer concentration = top 5 customers > 40% of revenue
    example: "Anonymized data from 200 vendor evals"

  # ... 4-6 more H2s

faq_questions:
  - q: "How long does a typical vendor risk evaluation take?"
    a_target_words: 50
  - q: "Who should own vendor risk in a 100-person company?"
    a_target_words: 55
  - q: "Is SOC 2 enough?"
    a_target_words: 45
  - q: "What's the difference between vendor risk and third-party risk?"
    a_target_words: 50
  - q: "How often should we re-evaluate existing vendors?"
    a_target_words: 50
  - q: "What's the single biggest evaluation mistake?"
    a_target_words: 55

eeat_signals:
  inline_statistics: 4
  expert_quotes: 2
  named_examples: 5
  author_credential: "Required — security or procurement leader byline"

schema_types:
  - Article
  - FAQPage
  - Speakable

internal_links:
  - to: /pillars/security-program
    anchor: "running a security program"
    h2_target: 1
  - to: /posts/soc2-survival-guide
    anchor: "SOC 2 doesn't tell you what you think it does"
    h2_target: 4

speakable_blocks_target: 5
---

# Brief: Evaluate vendor risk 2026

## Why this angle

Research showed the top 10 ranking pages all use the same 12-criterion framework copy-pasted from a 2019 Gartner white paper. Our chosen angle (#2 from research) attacks the underserved AEO query "what predicts vendor failure" — currently has no quality answer in the SERP. AEO opportunity score: 88.

## Hook

[1 paragraph elaboration on the hook_angle]

## Tone

Direct, slightly contrarian. The piece is making a sharp claim ("most frameworks miss the two predictors") so it needs the confidence to back it up. Avoid hedging on the central thesis. Hedge appropriately on edge cases.

## Target reader's question

"How do I make vendor risk evaluation actually predictive instead of theater?"

## What this piece must avoid

- Doesn't replicate the 12-criterion framework everyone else uses
- Doesn't make the piece about a specific tool (vendor-neutral)
- Doesn't bury the contrarian thesis below 800 words

## H2 outline

[the structured outline above, expanded to prose if helpful]

## FAQ block target

[the 6 questions, with target answer length and a 1-line guide for what each answer should contain]

## E-E-A-T floor

[the eeat_signals table, expanded with where each lands in the piece]

## Internal links

[the internal_links table, expanded]

## Schema

Apply Article + FAQPage. Mark 5 Speakable blocks (the 5 lead-in sentences from each H2). Don't apply HowTo — this isn't a procedural piece.
```

The Writer reads frontmatter for structure, body prose for nuance.
