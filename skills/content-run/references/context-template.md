# content-context.md template

This file is the shared mutable state every contentduo skill reads. Create it at the project root on first run.

```yaml
---
site_url: https://your-site.com
site_name: Your Brand
active_profile: b2b-saas
voice_file: voice.md

# Tool preferences (only needed if multiple connectors active per category)
preferred_serp_tool: ahrefs
preferred_traffic_tool: similarweb
preferred_analytics_tool: supermetrics
preferred_scraper_tool: firecrawl

# Default AEO platform target
default_target_platform: chatgpt-authority

# Optional: target ICP description (helps Researcher prioritize)
target_icp: |
  B2B SaaS buyers at Series B-D companies, 50-500 person teams,
  evaluating tools for [your category]. Often arriving via Google
  search comparing 2-5 alternatives.

# Optional: pillars / topic areas you cover (helps Strategist with internal linking)
content_pillars:
  - pillar-one
  - pillar-two
  - pillar-three

# Optional: competitors to scan when researching
key_competitors:
  - https://competitor-a.com
  - https://competitor-b.com
  - https://competitor-c.com
---
```

Every specialist skill reads this file at the start of its run. The orchestrator updates it across runs (e.g., adding new pillars when content gets shipped, recording keyword coverage).
