# B2B SaaS profile

This is the default profile for contentduo. It encodes the assumptions, query patterns, and AEO weighting that work for B2B SaaS content.

## Audience assumptions

- Buyer is researching a category, evaluating tools, or trying to solve a workflow problem
- Often arriving via search, often comparing 2-5 alternatives
- Decision involves a team — content has to survive being forwarded to a colleague
- Trust signals matter heavily (case studies, named customers, expert authors)

## AEO query patterns to mine

The Researcher should prioritize question-led queries in these patterns:

### Definitional / educational
- "what is X"
- "what's the difference between X and Y"
- "how does X work"

### Evaluative
- "best X for Y"
- "X vs Y"
- "alternatives to X"
- "is X worth it"

### Procedural
- "how to do X"
- "how to set up X"
- "X best practices"

### Troubleshooting
- "why is X not working"
- "X errors"
- "X common mistakes"

## Citation lift weighting (B2B SaaS)

Per 199-biotechnologies research, AI engines cite B2B SaaS content with these multipliers:

| Signal | Lift |
| --- | --- |
| Named author with relevant title | +40% |
| Inline statistics with sources | +41% |
| Direct quotes from named experts | +28% |
| Original research/data | +52% |
| Freshness (<30 days old) | 3.2x for Perplexity, 1.4x for ChatGPT |
| Schema.org `Article` + `FAQPage` | +18% |
| Speakable schema (40-60 word answer blocks) | +22% for voice + ChatGPT |

The Optimizer uses this table to score and prioritize edits.

## Default content shape (B2B SaaS)

- Word count: 1500-2500 (sweet spot for ChatGPT-authority profile)
- Structure: H2-led, with FAQ block at the bottom for FAQ schema
- Answer blocks: 40-60 words at the top of each major section, optimized for snippet/voice extraction
- Citations: at least 3 inline links to credible third-party sources per 1000 words
- Author bio: 50-80 words with credential, displayed at top and bottom

## Default platform target

Use `chatgpt-authority` profile by default. Override per piece by setting `target_platform` in the brief frontmatter.

| Platform | When to use it |
| --- | --- |
| `chatgpt-authority` | Default. Long-form, expertise-weighted, evergreen |
| `perplexity-fresh` | News-adjacent, time-sensitive, opinion-led |
| `claude-balanced` | Multi-perspective topics, nuanced takes |
| `gemini-community` | Discussion-led, Reddit-adjacent topics |
| `multi-platform` | When you don't know — averages across all four |

## Tone defaults

- Direct, declarative sentences
- Hedge sparingly ("often" beats "we believe it might be the case that")
- Specifics > generalities
- Acknowledge tradeoffs explicitly
- Use named examples, not "a major vendor"
