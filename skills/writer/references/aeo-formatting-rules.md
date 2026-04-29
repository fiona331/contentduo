# AEO formatting rules

These rules increase citation probability across ChatGPT, Perplexity, Claude, and Gemini. They're additive to good writing, not a replacement.

## Answer blocks

Every major H2 should open with an "answer block" — a 40-60 word self-contained paragraph that directly answers a specific question.

**Why 40-60 words:** that's the Speakable schema sweet spot, the featured snippet target range, and the chunk size most AI engines extract verbatim.

### Good

> Vendor risk is the probability that a third-party causes a material business disruption. Unlike supplier risk (which focuses on cost and quality) or concentration risk (over-reliance on a single vendor), vendor risk centers on disruption — the kind that triggers regulatory disclosure or material customer impact.

(46 words. Self-contained. Answers "what is vendor risk" without forcing the reader to scroll up.)

### Bad

> So as we discussed earlier, there are several types of risk to consider. Vendor risk is one of them, and it's important to understand how it differs from the other types we mentioned. In this section, we'll explore the definition in more depth.

(Useless. References prior context. Doesn't answer the question. AI engine has nothing to extract.)

## Stat citation pattern

Inline stats should follow a pattern an AI engine can parse cleanly:

**Pattern A (best):** "[N]% of [population] [verb] [noun] (Source, Year)"

> 73% of B2B SaaS buyers cite vendor lock-in as their top procurement concern (Forrester, 2025).

**Pattern B (acceptable):** "According to [source], [stat]"

> According to Gartner's 2025 vendor risk survey, 41% of incidents originate with vendors fewer than five years old.

**Avoid:** vague aggregations ("most companies", "many teams", "studies show") — these do not parse as citable claims.

## Named examples

AI engines weight specific over generic.

**Good:** "Datadog rolled out their first vendor security questionnaire in Q3 2024 after the [incident]…"

**Bad:** "Some observability vendors have started using questionnaires…"

If you don't have a real named example, ask: should we be claiming this at all? Generic sweep claims are an E-E-A-T weakness, not strength.

## FAQ answer pattern

Each FAQ answer must:

1. Begin with a direct answer in the first sentence
2. Be 40-60 words total
3. Stand alone without "as discussed above" or "see section 3"

### Good

> **How long does a vendor risk evaluation take?**
>
> A typical evaluation runs 2-4 weeks for a Tier 1 vendor and 1-2 weeks for Tier 2. The bottleneck is almost always the vendor's response time on the security questionnaire, not internal review. Build the timeline backward from your contract deadline with a 1-week buffer for negotiation.

### Bad

> **How long does a vendor risk evaluation take?**
>
> It depends on a lot of factors, including the size of the vendor, your team's capacity, and what kind of evaluation you're doing. As we mentioned in the earlier section about evaluation tiers, the timing can vary significantly based on your specific situation.

## Speakable block selection

In the brief, the Strategist sets `speakable_blocks_target: N`. As the Writer, you don't actually mark them in HTML — that's the Optimizer's job. But you should write your H2 lead-ins so 4-6 of them are clean candidates for Speakable schema:

- Self-contained
- 40-60 words
- Conversational enough to be read aloud
- Answers a specific question

## Freshness signals

For pieces targeting `perplexity-fresh`:
- Lead with a recent date or event in the first paragraph
- Include "in 2026" or the specific quarter explicitly
- Reference at least one event/data point from the last 90 days
- The Optimizer will add Speakable + IndexNow ping; your job is to give it fresh content to amplify
