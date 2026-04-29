# Connectors

contentduo is tool-agnostic. Skill files reference tool **categories** with `~~placeholders`, not specific products. When you install the plugin, you map each placeholder to whatever tool you actually have connected.

This keeps the workflow portable — your fork uses Ahrefs, the next person's uses Semrush, neither of you has to edit the skills.

## How tool references work

Every skill that needs external data uses one of these placeholders:

| Placeholder | Used by | What it does |
| --- | --- | --- |
| `~~serp` | Researcher | Keyword volumes, SERP analysis, content gap, ranking pages |
| `~~traffic-intel` | Researcher | Competitor traffic estimates, top-trafficked pages, audience overlap |
| `~~scraper` | Researcher, Reviewer | Fetch competitor page content, render JS-heavy sites |
| `~~analytics` | Reviewer | Your own performance data — sessions, conversions, citation tracking |
| `~~ai-search-monitor` | Reviewer (optional, v0.2+) | Track citations in ChatGPT, Perplexity, Claude, Gemini |

## Connectors for this plugin

### `~~serp` — required

Pick one:

| Tool | Best for | Notes |
| --- | --- | --- |
| Ahrefs | All-around, especially backlink + content gap analysis | Strongest for B2B SaaS use cases |
| Semrush | Competitor keyword research, keyword magic tool | Comparable depth to Ahrefs |
| DataForSEO | API-first, cheaper | What most public Claude Code SEO skills bundle by default |
| Moz | Domain authority signals | Less comprehensive than the above |

### `~~traffic-intel` — required

| Tool | Best for | Notes |
| --- | --- | --- |
| SimilarWeb | Competitor traffic, top pages, audience overlap | Industry standard for traffic intel |
| Semrush Traffic Analytics | If you already pay for Semrush | Bundled with `~~serp` if you go this way |

### `~~scraper` — recommended

| Tool | Best for | Notes |
| --- | --- | --- |
| Firecrawl | LLM-friendly markdown output | Default in most Claude Code SEO skills |
| Apify | Custom scrapers, Reddit/YouTube data | More flexible, more setup |
| BrightData | Heavy-duty scraping | Overkill for most use cases |

### `~~analytics` — required for `/review`

| Tool | Best for | Notes |
| --- | --- | --- |
| Supermetrics | Aggregates GSC + GA4 + social into one feed | What this plugin defaults to in examples |
| GA4 (direct) | Free | Requires more orchestration than Supermetrics |
| Plausible | Privacy-first, simple | Limited search-specific metrics |

### `~~ai-search-monitor` — optional, v0.2+

The category exists for future expansion. As of contentduo v0.1, the Reviewer scores predicted citation probability based on content properties; it does not yet track actual citations in AI engines.

When you're ready, plug in one of:

| Tool | Notes |
| --- | --- |
| Profound | AI search visibility tracking |
| Otterly | LLM citation monitoring |
| Peec.ai | Brand mentions in AI engines |

## Setting it up

After install, these placeholders resolve based on which MCPs/connectors you have active in Claude Code. You don't need to edit anything in the plugin itself — Claude Code handles the routing.

If you have multiple tools in a category, edit `content-context.md` (created on first run) and add a line like:

```
preferred_serp_tool: ahrefs
preferred_traffic_tool: similarweb
preferred_analytics_tool: supermetrics
```

If you don't, the Researcher will ask which one to use the first time it runs.
