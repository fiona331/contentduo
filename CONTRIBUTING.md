# Contributing to contentduo

Thanks for your interest. The biggest way to help is contributing to areas where v0.1 is intentionally thin.

## What we need

### High-priority

1. **Ecomm profile fleshout.** `profiles/ecomm.md` is a stub. The big differences vs B2B SaaS:
   - AEO query mining is comparison-led ("best X for Y under $100"), not question-led
   - Citation lift weighting is different — review density matters more, author credentials less
   - Schema needs `Product`, `Review`, `AggregateRating` instead of `Article` + `FAQPage`
   - Optimizer should generate comparison grids, not long-form prose

2. **Services profile fleshout.** `profiles/services.md` is a stub. Local SEO + maps intelligence + service-area schema.

3. **AI search citation tracking.** v0.1 predicts citation probability. v0.2 should *measure* it. If you've integrated Profound, Otterly, or Peec.ai with Claude Code, a `~~ai-search-monitor` connector pattern would be huge.

4. **Publisher agent.** v0.1 stops at markdown. v0.2 should add a Publisher that pushes to WordPress/Webflow/Notion/Substack — gated, of course.

### Smaller wins

- More AEO platform profiles as new engines emerge (Grokipedia, You.com, etc.)
- Voice bootstrap improvements (richer rubric, multi-author voice handling)
- Schema templates beyond the v0.1 set (HowTo, Recipe, SoftwareApplication, etc.)
- Test fixtures — sample research/brief/draft files for each profile

## How handoff works (read before editing skills)

Every skill output is a markdown file with **YAML frontmatter** that the next skill parses. If you edit a skill, preserve the frontmatter contract — that's what makes the relay actually work instead of being sequential prompting.

Example: Strategist output starts with

```yaml
---
slug: your-topic-slug
target_keyword: your primary keyword
aeo_target_queries:
  - question 1
  - question 2
target_word_count: 1800
target_platform: chatgpt-authority
---
```

Writer reads those fields directly. Don't break the contract.

## Style

Skills are written as instructions **for Claude**, not documentation for users. Imperative voice. Short sentences. Reference files for the long stuff.

## License

By contributing you agree your contributions are licensed under MIT.
