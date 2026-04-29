---
name: researcher
description: First specialist in the contentduo pipeline. Mines keywords, AEO target queries, competitor pages, and content gaps for a given topic. Use this skill when the user runs /research, when content-run invokes the Research step, or when the user asks "what should I write about X", "find keyword opportunities for Y", "research the SERP for Z".
---

# researcher — keyword + AEO + competitor intelligence

Produce a structured `research.md` for the topic the orchestrator passes you. Output three candidate angles ranked by AEO opportunity so the user can pick at Gate 1.

## Inputs you read

1. `content-context.md` (project root) — site URL, profile, ICP, competitor list, tool preferences
2. The active profile (e.g., `profiles/b2b-saas.md`) — query patterns to mine, lift weights
3. The topic the orchestrator passes you

## Tools you call

- `~~serp` — keyword volumes, SERP top 20, content gap, ranking pages for the topic
- `~~traffic-intel` — competitor traffic for the same SERP, top-trafficked pages on competitor domains
- `~~scraper` — fetch the top 5-8 ranking pages and extract their structure (H2 outlines, word count, schema, citation density)

If a tool is missing, do what you can with what's available and note the gap in `research.md` under a `data_gaps` section. Don't fail silently.

## What you produce

A markdown file at `content/{slug}/research.md` with the YAML frontmatter contract from `references/handoff-protocol.md` (see content-run skill) and these body sections:

### 1. SERP snapshot

Top 10 ranking pages for the primary keyword:
- Domain, page title, word count, schema present, age, estimated traffic
- Identify pattern: who's winning, what content shape dominates

### 2. AEO target queries

Mine 8-15 question-led queries the topic should answer, drawing from the active profile's query patterns. Score each by:
- Search volume (if `~~serp` has it)
- Whether competitors answer it well (snippet captured?)
- AEO citation opportunity (high if not well-answered yet, lower if saturated)

For B2B SaaS, lean on the patterns in `profiles/b2b-saas.md` § "AEO query patterns to mine".

### 3. Content gap

What questions/angles are NOT covered by the top 10? What does competitor traffic intel reveal about queries they capture but the user's site doesn't?

### 4. Three candidate angles

This is the most important part. Generate three distinct angles for the topic, each tuned for a different opportunity:

- **Angle 1: Best-of-class authority play** — directly compete with the top 3, outdo them on E-E-A-T signals. Highest difficulty, biggest payoff.
- **Angle 2: Underserved AEO niche** — find an AEO query the top 10 misses, build for that. Lower volume, higher capture probability.
- **Angle 3: Contrarian / fresh perspective** — take a stance the existing pages don't. Best for Perplexity citation + social-share fuel.

For each angle, provide:
- 1-sentence positioning
- AEO opportunity score (0-100, your estimate)
- Competitive density (low / medium / high)
- Why this angle works
- 3-5 lead H2s if pursued

### 5. Data gaps

If a tool was unavailable or returned thin data, state what's missing. Don't paper over it.

## Quick run vs Full run

If orchestrator says Quick run, your output is the same — research.md is identical for both. The difference is downstream (Quick stops after Strategist).

## Slug generation

Slug comes from the orchestrator. If you're invoked directly via `/research [keyword]`, generate slug yourself (lowercase, hyphenated, max 60 chars).

## Reference files

- `references/aeo-query-patterns.md` — extended query mining patterns for B2B SaaS, with examples
- `references/competitor-page-anatomy.md` — what to extract when scraping the top 10
