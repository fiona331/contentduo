# Competitor page anatomy

When scraping competitor pages via `~~scraper`, extract these dimensions consistently. The Strategist uses this to outdo them; the Optimizer uses this to match table stakes.

## Per-page extract

For each top-ranking competitor page:

| Dimension | Capture |
| --- | --- |
| URL | full canonical URL |
| Title tag | exact text |
| Meta description | exact text |
| H1 | exact text |
| H2 outline | ordered list of H2s |
| Word count | total |
| Inline links count | total, internal vs. external |
| Inline statistics | count of numerical claims with sources |
| Named experts quoted | count, names |
| Author byline | yes/no, credential included? |
| Publish date | original |
| Last updated date | if shown |
| Schema types present | from JSON-LD inspection |
| FAQ block present | yes/no, # of questions |
| Speakable blocks | yes/no |
| Images count | total, with alt text? |
| Reading level | Flesch or similar |

## Pattern recognition

After capturing, ask:

1. **What's the median word count?** Anything ±20% of median is "expected length." Strategist should target slightly above median.
2. **Schema spread**: which schema types appear on 3+ of top 10? Those are table stakes. Which appear on only 1? Those are differentiation opportunities.
3. **Citation density**: which pages cite the most third-party sources? Those tend to win AI citations themselves.
4. **Author credibility**: which pages have named authors with relevant credentials? In B2B SaaS this is often the difference between top-3 and top-10.
5. **Freshness**: when was each last updated? If top-3 was updated <6 months ago, freshness is a real factor in this SERP.

## What to flag as gaps

- Top 10 pages all have the same H2 structure (= opportunity to break the pattern)
- Top 10 pages all cite the same 2-3 stats (= opportunity to bring fresh data)
- Top 10 pages all skip a question that AEO query mining surfaced (= clean opportunity)
- Top 10 pages have weak FAQ blocks or no Speakable schema (= AEO citation takeover potential)

Surface these in `research.md` § "Content gap".
