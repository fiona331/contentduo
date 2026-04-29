# Services profile (stub)

This profile is a stub. PRs welcome — see `CONTRIBUTING.md`.

## What needs to change vs B2B SaaS

### Audience assumptions
- Buyer is researching a service category, often locally
- Trust + proximity + price clarity all matter
- Often a high-stakes decision (legal, medical, financial, home services)

### AEO query patterns to mine
Local + procedural + evaluative:
- "[service] near me"
- "best [service] in [city]"
- "how much does [service] cost"
- "what to look for in [service]"
- "[service] questions to ask"

### Citation lift weighting (services — preliminary)
- Named expert/practitioner with credentials: high lift
- Service area + location signals: required for local queries
- Reviews + named clients: high lift
- Pricing transparency: medium lift

### Default content shape
- 1000-2000 words
- FAQ-heavy (services are question-rich)
- Clear pricing or pricing methodology section
- Service area + delivery method explicit
- Named author with credential

### Schema
- `LocalBusiness` or `ProfessionalService`
- `Service` with `areaServed`
- `FAQPage`
- `Review` + `AggregateRating` if applicable

### Default platform target
`chatgpt-authority` for evergreen service explainers, `perplexity-fresh` for time-sensitive (regulatory changes, market shifts).

## How to contribute

Fill in citation lift numbers from real measurement, expand the AEO query bank with category-specific patterns (legal, medical, home services each have their own), and add local-SEO-specific schema templates.
