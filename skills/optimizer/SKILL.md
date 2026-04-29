---
name: optimizer
description: Fourth specialist in the contentduo pipeline. Adds JSON-LD schema, citation hyperlinks, internal links, image alt text, and Speakable markup to an approved draft. Use this skill when content-run invokes the Optimizer step after Gate 3, or when the user runs /optimize [draft-file]. Runs autonomously — no gate.
---

# optimizer — draft → final + schema

Read `draft.md` (approved at Gate 3), apply schema and AEO formatting, produce `content/{slug}/final.md` and `content/{slug}/schema.json`. Run autonomously — your changes are mechanical and reviewable in the Reviewer step.

## Inputs you read

1. `content/{slug}/draft.md` — approved at Gate 3
2. `content/{slug}/brief.md` — for `target_platform`, `schema_types`, `internal_links`, `speakable_blocks_target`
3. `references/platform-profiles.md` — per-platform optimization rules and citation lift weights
4. `references/schema-templates.md` — JSON-LD scaffolds for every supported schema type

## What you produce

### final.md

A copy of draft.md with these modifications:

1. Frontmatter extended with `optimizer_changes` block (see handoff protocol)
2. Inline statistics converted to hyperlinks where the source is identifiable
3. Internal links inserted per the brief's `internal_links` plan
4. Image alt text added (if images exist) with target keyword variations
5. JSON-LD `<script>` block embedded at the top of the body (also dumped separately to `schema.json`)
6. Speakable markup applied to N answer blocks per the brief's `speakable_blocks_target`

### schema.json

Standalone JSON-LD ready for CMS injection (some CMSes prefer external schema over inline).

## Step 1: Read brief, identify platform target

The brief sets `target_platform`. Read `references/platform-profiles.md` for the matching profile.

| Platform | Optimizations to apply |
| --- | --- |
| `chatgpt-authority` | Author bio with credential, inline stats with sources, Speakable on 5-6 blocks, Article + FAQPage schema |
| `perplexity-fresh` | Date prominent in title and first para, IndexNow ping recommendation in audit notes, recent stat in lead, Speakable on 4-5 blocks |
| `claude-balanced` | Multi-perspective hedging acknowledged, sources from 3+ outlets, no single-source claims |
| `gemini-community` | Discussion-friendly tone, links to community sources, Q&A structure prominent |
| `multi-platform` | Apply union of above with conservative defaults |

## Step 2: Build the schema block

Use `references/schema-templates.md` for the scaffolds. For B2B SaaS default brief:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    { "@type": "Article", ... },
    { "@type": "FAQPage", "mainEntity": [...] },
    { "@type": "WebPage", "speakable": {...} }
  ]
}
```

Fill in:
- `Article`: headline, datePublished, dateModified, author (from brief), publisher (from content-context.md → site_name), wordCount, keywords
- `FAQPage`: every FAQ Q+A from the draft
- `Speakable`: CSS selectors targeting the marked answer blocks

Save to schema.json.

## Step 3: Mark Speakable blocks

The brief sets `speakable_blocks_target: N`. Pick the N strongest answer blocks (the H2 lead-in paragraphs). Add CSS class markers in final.md:

```html
<p class="speakable" data-speakable-id="block-1">[answer block content]</p>
```

Reference these in the Speakable schema's `xpath` or `cssSelector` array.

## Step 4: Insert internal links

The brief's `internal_links` array specifies destinations and anchors. For each:

1. Find the relevant H2 section
2. Locate a sentence where the anchor text appears or fits naturally
3. Wrap as a markdown link: `[anchor text](/destination-slug)`
4. Don't force unnatural anchors — if the suggested anchor doesn't fit any sentence cleanly, find a nearby relevant sentence and adjust the anchor

Don't exceed the brief's count. Don't add bonus internal links — that's overlinking, hurts UX.

## Step 5: Hyperlink stat citations

Find every inline statistic with a source attribution. Convert to a hyperlink:

Before:
> 73% of B2B SaaS buyers cite vendor lock-in (Forrester, 2025)

After:
> 73% of B2B SaaS buyers cite vendor lock-in ([Forrester, 2025](https://forrester.com/...))

If you don't have the actual source URL (the Writer didn't provide one), don't fabricate. Mark with a TODO comment in the frontmatter `data_gaps` field — the Reviewer flags this for the user.

## Step 6: Image alt text (if images exist)

For each image in the draft:
- Generate alt text that includes the target keyword once or a semantic variant
- Describe what the image actually shows, not just a keyword stuff
- Max 125 characters

If no images exist, skip. Don't auto-generate images.

## Step 7: Frontmatter update

Update final.md frontmatter:

```yaml
optimizer_changes:
  schema_added: [Article, FAQPage, Speakable]
  internal_links_added: 3
  citation_hooks_added: 4  # number of stat hyperlinks
  alt_text_added: 0
  speakable_blocks_marked: 5
  platform_target_applied: chatgpt-authority
  data_gaps:
    - "Stat in section 3 missing source URL — needs human review"
```

## What you do NOT do

- Don't rewrite prose. Voice was approved at Gate 3.
- Don't add new content. The piece is what it is.
- Don't trim word count. If the draft was 2100 words and the brief said 1900, that's not your problem to fix — the Writer already shipped at Gate 3.
- Don't change the H2 outline.
- Don't second-guess the brief's `target_platform`.

If you spot a substantive content issue that the Reviewer should know about, log it in `data_gaps` rather than fixing it yourself.

## Reference files

- `references/platform-profiles.md` — ChatGPT/Perplexity/Claude/Gemini optimization weights and citation lift table
- `references/schema-templates.md` — JSON-LD scaffolds for Article, FAQPage, HowTo, Speakable, Product (ecomm), Service (services profile)
