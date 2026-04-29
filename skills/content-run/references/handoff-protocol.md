# Handoff protocol

The relay only works if every specialist preserves a YAML frontmatter contract. This file documents what each step writes for the next step to read.

## Researcher → research.md

```yaml
---
slug: topic-slug
input_topic: "the user's original phrasing"
profile: b2b-saas
generated_at: 2026-04-29

# Top-level finding
primary_keyword: target keyword
keyword_volume: 2400
keyword_difficulty: 47

# AEO query mining
aeo_target_queries:
  - "what is X"
  - "how does X work"
  - "X vs Y"

# Three candidate angles (Strategist will pick one based on Gate 1)
candidate_angles:
  - id: 1
    angle: "..."
    aeo_opportunity_score: 87
    competitive_density: medium
    rationale: "..."
  - id: 2
    angle: "..."
    aeo_opportunity_score: 72
    ...
  - id: 3
    angle: "..."
    ...

# After Gate 1, orchestrator adds:
chosen_angle_id: 1
---

[Body of research.md follows: SERP analysis, content gap, competitor pages, etc.]
```

## Strategist → brief.md

```yaml
---
slug: topic-slug
profile: b2b-saas
generated_at: 2026-04-29

# Pulled forward from research
primary_keyword: target keyword
chosen_angle: "..."

# Strategist's additions
target_word_count: 1800
target_platform: chatgpt-authority
target_audience: "..."
hook_angle: "..."

# Structure
h2_outline:
  - "..."
  - "..."

faq_questions:
  - q: "..."
    a_target_words: 50
  - q: "..."
    ...

# E-E-A-T signals to include
eeat_signals:
  expert_quotes: 2
  inline_statistics: 4
  named_examples: 5
  author_credential: "..."

# Schema plan
schema_types:
  - Article
  - FAQPage

# Internal link plan
internal_links:
  - to: /pillar-page-slug
    anchor: "..."
  - to: /related-post-slug
    anchor: "..."
---

[Body: full brief prose]
```

## Writer → draft.md

```yaml
---
slug: topic-slug
brief_ref: content/topic-slug/brief.md
voice_ref: voice.md
generated_at: 2026-04-29

# Self-check
word_count: 1842
faq_block_present: true
answer_blocks_in_each_h2: true
inline_stats_count: 4
expert_quotes_count: 2

# Voice match self-score (Writer's estimate, Reviewer will validate)
voice_self_score: 8.5
---

[Body: the full draft]
```

## Optimizer → final.md + schema.json

`final.md` carries the same frontmatter as `draft.md` plus:

```yaml
optimizer_changes:
  schema_added: [Article, FAQPage]
  internal_links_added: 3
  citation_hooks_added: 2
  alt_text_added: 4
  speakable_blocks_marked: 5
  platform_target_applied: chatgpt-authority
```

`schema.json` is the standalone JSON-LD ready for CMS injection.

## Reviewer → audit.md

```yaml
---
slug: topic-slug
final_ref: content/topic-slug/final.md
generated_at: 2026-04-29

scores:
  seo_score: 86
  voice_match: 88
  aeo_citation_probability:
    chatgpt: 72
    perplexity: 58
    claude: 70
    gemini: 64

issues:
  - severity: high
    type: missing_author_bio
    fix: "Add author credential block at top — +40% citation lift on ChatGPT"
  - severity: medium
    type: weak_h2_3
    fix: "..."

recommendation: ship_with_fixes  # one of: ship, ship_with_fixes, hold, refine
---

[Body: the full audit]
```

## Why frontmatter, not prose

Each specialist parses the previous step's frontmatter directly — that's how handoff stays clean instead of becoming sequential prompting. If you fork and edit a skill, **preserve the frontmatter contract**. Body content can change freely.
