# AEO platform profiles

Per-platform optimization profiles. These are the levers that meaningfully change citation probability across the major AI search engines as of 2026.

Source: 199-biotechnologies/claude-skill-seo-geo-optimizer research, AirOps AEO case studies, and observed citation patterns.

## chatgpt-authority

Default profile for B2B SaaS evergreen content.

**Strengths to optimize for:**
- ChatGPT cites long-form, expertise-weighted content
- Author credentials matter (+40% lift)
- Inline statistics with sources matter (+41% lift)
- Recency matters less than for Perplexity (1.4x)

**Apply:**
- Article schema with `author.@type = Person` and `author.jobTitle` set
- FAQPage schema for FAQ block
- Speakable markup on 5-6 answer blocks
- Long-form (1500-2500 words preferred)
- Inline stat hyperlinks for every numerical claim

**Skip:**
- IndexNow ping (low impact for ChatGPT)
- Real-time data sections

## perplexity-fresh

For news-adjacent, opinion-led, or time-sensitive content.

**Strengths to optimize for:**
- Perplexity heavily favors fresh content (3.2x for <30 days)
- Direct quotes from named experts (+28%)
- Multi-source claims (avoid single-source)

**Apply:**
- `dateModified` set to today in schema
- Date prominent in title and first paragraph
- IndexNow ping after publish (recommend in audit notes)
- 3+ external sources cited inline
- Speakable on 4-5 blocks (Perplexity surfaces these in voice answers)
- Author credential present but less critical than ChatGPT

**Skip:**
- Excessive HowTo schema (Perplexity prefers prose flow)

## claude-balanced

For multi-perspective, nuanced topics where strong unilateral claims feel wrong.

**Strengths to optimize for:**
- Claude favors content that acknowledges trade-offs
- Diverse sources (3+ outlets, not 3 articles from same org)
- Hedge-where-appropriate language

**Apply:**
- Article schema
- FAQPage if FAQ block present
- Multi-perspective sources (link to opposing views where relevant)
- Speakable on 4-5 balanced answer blocks
- Author credential

**Skip:**
- Loud contrarian framing (Claude downweights extreme stances)
- Single-source claim chains

## gemini-community

For discussion-led, community-active topics (often Reddit-active in the SERP).

**Strengths to optimize for:**
- Gemini draws heavily from community discussion
- Q&A structure is well-extracted
- Discussion-friendly tone

**Apply:**
- FAQPage schema (very effective for Gemini)
- Q&A structure in body (consider one Q&A block per H2)
- Link to community sources (Reddit, Stack Exchange) where credible
- Speakable on 4-5 Q&A blocks
- Author credential less critical

**Skip:**
- Heavy Article-only schema (FAQPage works better)

## multi-platform

Default when you don't know which platform target fits, or for evergreen content that should rank across all four.

**Apply (union of above):**
- Article + FAQPage + Speakable schema
- Author credential (ChatGPT-strong)
- 3+ diverse sources (Claude-strong, Perplexity-strong)
- Q&A structure in FAQ block (Gemini-strong)
- Speakable on 5 blocks
- Date prominent (Perplexity boost without hurting others)

**Skip:**
- Aggressive freshness signaling (avoid "today, 2026" if the topic is evergreen — feels stale within 6 months)

## Citation lift quick reference

These are the levers each platform actually weighs. Use to prioritize Optimizer work.

| Lift signal | ChatGPT | Perplexity | Claude | Gemini |
| --- | --- | --- | --- | --- |
| Author credential | **+40%** | +18% | +25% | +10% |
| Inline stats with source | **+41%** | +35% | **+38%** | +28% |
| Direct expert quotes | +28% | **+45%** | +30% | +22% |
| Original research/data | **+52%** | **+48%** | **+44%** | +35% |
| Freshness <30 days | +12% | **+220%** (3.2x) | +15% | +30% |
| FAQPage schema | +15% | +20% | +18% | **+32%** |
| Speakable schema | +22% | +18% | +12% | +18% |
| 3+ diverse sources | +18% | +25% | **+33%** | +20% |

**Bold** indicates the platform's strongest lever. Use these to decide where to spend optimization effort when time is tight.
