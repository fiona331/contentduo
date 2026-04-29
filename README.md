# contentduo

A choreographed SEO + AEO + content workflow for Claude Code. Five specialist skills hand off to each other through human-in-the-loop gates, designed for getting cited in ChatGPT, Perplexity, Claude, and Gemini.

Inspired by [gstack](https://github.com/garrytan/gstack) — but for marketing instead of engineering. Built around the design pattern that worked for AirOps, the AEO research from 199-biotechnologies, and lessons from practitioners running real content operations inside Claude Code.

## What it does

You ask for a piece of content. The plugin runs a five-stage relay:

```
Researcher → [GATE 1] → Strategist → [GATE 2] → Writer → [GATE 3] → Optimizer → Reviewer → [GATE 4]
```

Each agent reads the previous one's output as a structured markdown file, does its one job, and writes its own structured output. You review at four gates: pick the angle, approve the brief, sign off the voice, ship/hold/refine.

The Optimizer and Reviewer score content against per-platform AEO profiles — `chatgpt-authority`, `perplexity-fresh`, `claude-balanced`, `gemini-community` — with citation-lift weighting (+40% for author credentials, +41% for statistics, 3.2x for freshness <30 days).

## Install

```bash
/plugin marketplace add fiona331/contentduo
/plugin install contentduo@fiona331-contentduo
```

Then connect at minimum one tool per category (see `CONNECTORS.md`):

- `~~serp` — keyword + SERP intelligence (Ahrefs, Semrush, DataForSEO)
- `~~traffic-intel` — competitor traffic (SimilarWeb, Semrush Traffic Analytics)
- `~~analytics` — your own performance data (Supermetrics, GA4, Plausible)

Optional: `~~scraper` (Firecrawl, Apify) for competitor page deep-reads.

## First run

```
/voice-bootstrap
```

Point it at 3 of your existing posts and it'll write `voice.md` — your tone, sentence rhythm, vocabulary, hedge patterns. Every Writer run reads from this file. Takes about five minutes.

```
/content-run "your topic or keyword"
```

The orchestrator asks Quick (research + brief only, ~10 min) or Full (end-to-end, ~30 min) and walks you through the gates.

## Slash commands

| Command | What it does |
| --- | --- |
| `/content-run [topic]` | Full pipeline with all four gates |
| `/research [keyword]` | Researcher only — outputs `research.md` |
| `/brief [research-file]` | Researcher → Strategist with one gate |
| `/draft [brief-file]` | Writer only, given an approved brief |
| `/optimize [draft-file]` | Optimizer only — adds schema + citations |
| `/review [url-or-file]` | Reviewer only — audits existing content |
| `/voice-bootstrap` | One-time setup: build `voice.md` from reference posts |

## Industry profile

Defaults to `profiles/b2b-saas.md` — question-led AEO query mining, authority-weighted citation tactics, long-form (1500-2500 words). Swap to `profiles/ecomm.md` (comparison-grid AEO) or `profiles/services.md` by editing one line in `content-context.md` after install.

## File layout it produces

```
content/
  your-topic-slug/
    research.md     ← Researcher output
    brief.md        ← Strategist output (approved at Gate 2)
    draft.md        ← Writer output (approved at Gate 3)
    final.md        ← Optimizer output (with embedded JSON-LD)
    schema.json     ← Standalone schema for CMS injection
    audit.md        ← Reviewer output (Gate 4 happens here)
```

Stop at `final.md` for v1 — copy-paste into your CMS yourself. v2 will add a Publisher agent.

## Design principles

1. **Real handoff, not sequential prompting.** Each agent reads a structured file and writes a structured file. The next agent doesn't see the previous prompt — it sees the previous output.
2. **Human-in-the-loop is a primitive, not a wrapper.** Four gates, each one explicit, each one stops the pipeline until you approve.
3. **Tool-agnostic.** Skills reference categories (`~~serp`) not products (Ahrefs). Wire in your own.
4. **Profile-swappable.** B2B SaaS is the default because that's where AEO patterns are most mature. Ecomm and services profiles are stubs ready for community contribution.
5. **Markdown-first.** No CMS lock-in. Final output is a markdown file you control.

## Contributing

PRs welcome — see `CONTRIBUTING.md`. Particularly wanted: ecomm profile fleshout, additional AEO platform profiles as new engines emerge, citation tracking integration.

## Credits

Architecture borrows from:

- [gstack](https://github.com/garrytan/gstack) by Garry Tan — the orchestration philosophy
- [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) — the parallel subagent spawn pattern
- [199-biotechnologies/claude-skill-seo-geo-optimizer](https://github.com/199-biotechnologies/claude-skill-seo-geo-optimizer) — the AEO platform profiles + citation-lift metrics
- [SNLabat/SEO-GEO-AEO-Skill](https://github.com/SNLabat/SEO-GEO-AEO-Skill) — the upfront scope confirmation pattern
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) — the shared context file pattern
- [AirOps](https://airops.com) — Human Review as a workflow primitive

## License

MIT — see `LICENSE`.
