# AEO query patterns (B2B SaaS, extended)

When mining AEO queries, walk through these patterns systematically. Don't stop at the obvious "what is X" — the long-tail question variants are where citation opportunity actually lives.

## Pattern 1: Definitional

- "what is [topic]"
- "what does [topic] mean"
- "[topic] definition"
- "[topic] explained"
- "[topic] in plain english"
- "[topic] for beginners"

**Citation opportunity:** moderate. Often saturated. Look for definitional gaps where competitors define X but not adjacent terms.

## Pattern 2: Comparison / differentiation

- "[X] vs [Y]"
- "difference between X and Y"
- "how is X different from Y"
- "X or Y — which is better"
- "when to use X vs Y"

**Citation opportunity:** high. AI engines love clean comparison content — easy to cite a single sentence answering "X is faster, Y is more flexible."

## Pattern 3: Evaluative

- "best [topic] for [use case]"
- "best [topic] in 2026"
- "top [topic] tools"
- "[topic] alternatives"
- "is X worth it"
- "should I use X"

**Citation opportunity:** very high. Especially when the answer includes a structured ranking with named picks.

## Pattern 4: Procedural

- "how to do [topic]"
- "how to set up [topic]"
- "[topic] step by step"
- "[topic] tutorial"
- "[topic] best practices"
- "[topic] checklist"

**Citation opportunity:** high for HowTo schema, moderate for prose. AEO engines parse numbered/structured steps very well.

## Pattern 5: Cost / pricing

- "how much does [topic] cost"
- "[topic] pricing"
- "is [topic] free"
- "[topic] vs [topic] price"

**Citation opportunity:** moderate. Often time-sensitive, so freshness matters (Perplexity boosts).

## Pattern 6: Troubleshooting

- "why is [topic] not working"
- "[topic] errors"
- "[topic] common mistakes"
- "how to fix [topic] when X"

**Citation opportunity:** high. Underserved category. Strong fit for FAQ schema + Speakable blocks.

## Pattern 7: Outcome / aspirational

- "how to [achieve outcome] with [topic]"
- "case studies of [topic]"
- "examples of [topic]"
- "[topic] in [industry]"

**Citation opportunity:** moderate. Strong for E-E-A-T signaling (named examples, real numbers).

## Pattern 8: Future / strategic

- "[topic] in 2026"
- "[topic] trends"
- "is [topic] dying"
- "future of [topic]"
- "[topic] vs [emerging alternative]"

**Citation opportunity:** high for Perplexity (freshness), moderate for ChatGPT.

## How to weight your mined queries

Score each candidate query by:

1. **Volume** (from `~~serp`): >100 monthly searches = good signal, but don't ignore zero-volume questions if they're real ("zero-volume" often means "not yet trackable")
2. **Competitor coverage**: do top 5 ranking pages answer this query directly? If yes, opportunity is lower. If no, opportunity is higher.
3. **Snippet ownership**: if the SERP shows a featured snippet, who owns it? Is it weak/incomplete? That's a takeover opportunity.
4. **Platform fit**: definitional + procedural = ChatGPT-strong; evaluative + outcome = Perplexity-strong; troubleshooting + comparison = both.

## Output format

In `research.md` § "AEO target queries", produce a table:

| Query | Pattern | Volume | Competitor coverage | Snippet owner | AEO opportunity score |
| --- | --- | --- | --- | --- | --- |
| "what is X" | definitional | 1200 | strong | competitor.com (weak) | 62 |
| "X vs Y for B2B" | comparison | 90 | weak | none | 88 |
| ... | | | | | |

Surface the top 8-15 queries by opportunity score.
