# Ecomm profile (stub)

This profile is a stub. PRs welcome — see `CONTRIBUTING.md`.

## What needs to change vs B2B SaaS

### Audience assumptions
- Buyer is comparing products, often price-sensitive, often gift-shopping
- Decision is typically individual, not committee
- Reviews matter more than expert opinion

### AEO query patterns to mine
Comparison- and intent-led, not question-led:
- "best X for Y"
- "X under $100"
- "X for [specific use case]"
- "X comparison"
- "[product A] vs [product B]"

### Citation lift weighting (ecomm — preliminary, needs validation)
- Aggregated review counts: high lift
- Named expert reviews: medium lift (less than B2B SaaS)
- Price + availability data: high lift for shopping queries
- Product schema with `AggregateRating`: required, not optional

### Default content shape
- Word count: 800-1500 for category pages, 400-800 for product comparisons
- Comparison grids/tables, not long-form prose
- Buying guides at category level
- Short, scannable

### Schema
- `Product` + `Offer` + `AggregateRating` instead of `Article`
- `BreadcrumbList`
- `ItemList` for category pages

### Default platform target
Likely `multi-platform` — ecomm queries surface in all four engines roughly equally.

## How to contribute

To flesh this out, run a few real ecomm pieces through contentduo with this profile, capture what breaks, and PR fixes. The Optimizer and Reviewer skills both read the active profile, so most changes happen here, not in the skill files.
