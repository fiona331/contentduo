# Audit rubric

Detailed scoring criteria. Use these tables when computing the SEO, AEO, and voice scores.

## SEO scoring (100 points total)

| Line item | Points | Criteria |
| --- | --- | --- |
| Title tag | 15 | 50-60 chars, primary keyword present, click-worthy. -5 per shortcoming. |
| Meta description | 10 | 140-160 chars, keyword + value prop, CTA verb. -3 per shortcoming. |
| H1 | 5 | One H1, contains primary keyword variant, distinct from title tag. |
| H2 hierarchy | 10 | 5-9 H2s, each supports a query, logical order. -2 per problematic H2. |
| Internal links | 15 | 3+ internal links, diverse anchors, links go to related pillar/post pages. -3 per missing target from brief plan. |
| External links | 10 | 2+ external citations to credible sources, varied domains, no single-source dependency. -3 if all from same domain. |
| Image alt text | 5 | All images have descriptive alt; at least one includes keyword variant. -1 per missing alt. |
| Schema markup | 15 | All schema types from brief present, valid JSON-LD, no errors. -5 per missing required type. |
| Word count | 10 | Within ±10% of brief target, comparable to competitive median (±20%). -5 if drift >20%. |
| Freshness signals | 5 | datePublished + dateModified present in schema, date visible in rendered page if `perplexity-fresh` target. |

**Threshold:** ≥75 = ship-eligible; 60-74 = ship_with_fixes; <60 = hold or refine.

## AEO citation probability scoring

For each platform (ChatGPT, Perplexity, Claude, Gemini), compute as follows:

### Step 1: identify present signals

Walk the final.md and check each:

- [ ] Named author with credential in byline
- [ ] Author Person schema with `jobTitle`
- [ ] Inline statistics (count: ___)
- [ ] Stat hyperlinks to sources (count: ___)
- [ ] Direct expert quotes (count: ___)
- [ ] Original research / proprietary data
- [ ] Date published <30 days ago
- [ ] Date modified within 90 days
- [ ] FAQPage schema present
- [ ] Speakable schema with N blocks marked (count: ___)
- [ ] 3+ external sources from diverse domains

### Step 2: apply platform-specific lifts

Use the lift table from `optimizer/references/platform-profiles.md`. For each present signal, apply the platform multiplier.

Example for ChatGPT:
- Author credential present: +40%
- 4 inline stats with sources: +41% × 1 (the lift caps at "present", not per-instance)
- 5 Speakable blocks: +22%
- 3 diverse sources: +18%

Aggregate as a probability score (max 100). Calibration target: a piece with all signals + strong execution should score 80-90 on its strongest platform.

### Step 3: identify missed signals

For each platform, list the top 2-3 missed signals where adding them would lift score most. These become the high-priority issues.

## Voice match scoring (100 points total)

| Line item | Points | Criteria |
| --- | --- | --- |
| Sentence length match | 25 | Average sentence length within ±2 words of voice.md target. -3 per word of drift. |
| Forbidden word count | 25 | Zero forbidden words = full points. -5 per hit. Floor: 0. |
| Specimen resonance | 30 | Sample 5 random sentences, compare to voice.md specimens. Score subjective 0-30. |
| Opening pattern | 5 | First paragraph matches voice.md opening pattern. |
| Closing pattern | 5 | Final paragraph matches voice.md closing pattern. |
| Stance consistency | 10 | Confidence/hedge ratio matches voice.md. -5 if substantially different. |

**Threshold:** ≥80 = ship-eligible; 70-79 = flag for human review; <70 = refine.

## Issue templates

Use these standard issue types so the orchestrator can pattern-match severity:

| Type | Severity | Typical fix template |
| --- | --- | --- |
| `missing_author_bio` | high | "Add named author with credential to byline. +40% ChatGPT lift." |
| `weak_title` | high | "Title is N chars / missing keyword / weak CTA. Suggested rewrite: '...'" |
| `single_source_claim` | high | "Claim in section X cites only one source. Add a second source from a different outlet." |
| `missing_schema_X` | high | "Schema type X required by brief but not present in final.md." |
| `forbidden_word_used` | medium | "voice.md forbids 'leverage'. Replace with [alternative] in section X." |
| `missing_speakable` | medium | "N Speakable blocks targeted, M present. Mark M-N more answer blocks." |
| `weak_internal_links` | medium | "Internal link to /pillar-page-slug missing. Brief specified anchor 'X'." |
| `unsourced_stat` | medium | "Stat in section X has no source link. Add or remove." |
| `weak_h2_3` | low | "H2 #3 'Benefits' is a category label, not a claim. Consider rewording." |
| `weak_meta_description` | low | "Meta description is N chars / missing CTA verb." |

Custom issue types are fine — these are starting templates.

## Final formatting

audit.md should open with the three scores prominent:

```markdown
# Audit: {slug}

**SEO**: 86/100
**AEO citation probability**:
- ChatGPT: 72/100
- Perplexity: 58/100
- Claude: 70/100
- Gemini: 64/100
**Voice match**: 88/100

**Recommendation**: ship_with_fixes

## Top 3 high-impact fixes

1. [issue + fix + expected lift]
2. [...]
3. [...]

## Full issue list

[...]
```

Make the top of the file scannable. The user reads the top 200 words and decides ship/hold/refine.
