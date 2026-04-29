---
name: voice-bootstrap
description: One-time setup. Builds voice.md from 3-5 reference posts the user provides. Use this skill when the user runs /voice-bootstrap, asks to "set up voice", "bootstrap voice", "configure brand voice", "teach claude my voice", or any time content-run reports voice.md is missing.
---

# voice-bootstrap — one-time voice configuration

Build a `voice.md` file at the project root from reference content the user provides. Every Writer run reads from this file. Without it, drafts come out generic.

## Step 1: Confirm scope

Tell the user:

> *"Voice bootstrap. I'll read 3-5 of your existing pieces — blog posts, newsletter issues, landing pages, anything where the voice is locked in — and write a voice.md file the Writer reads on every run. Got 3-5 pieces ready?"*

Wait for confirmation.

## Step 2: Collect references

Ask for either:

- URLs (you fetch them)
- File paths (you read them)
- Pasted text (user pastes inline)

Aim for 3-5 pieces, but accept 1-2 if that's all they have. Variety helps — different topics, ideally different lengths.

## Step 3: Analyze

For each reference, extract:

| Dimension | What to capture |
| --- | --- |
| Sentence rhythm | Average sentence length, variance, fragment use |
| Vocabulary tier | Technical/plain/mixed; specific terms used vs avoided |
| Hedge patterns | "Often", "tends to", "we've found" — frequency and form |
| Stance markers | Direct claims vs. caveats; "X is broken" vs "X has tradeoffs" |
| Examples | Named examples vs anonymized; specificity level |
| Humor / tone color | Dry, warm, sardonic, earnest |
| Formatting habits | Headers, lists, callouts, em-dashes, parentheticals |
| Opening patterns | How pieces start — anecdote, claim, stat, question |
| Closing patterns | How pieces end — call-to-action, summary, open question |
| Forbidden words | Words the brand notably never uses |

## Step 4: Produce voice.md

Use the template at `references/voice-template.md`. Fill in every section with specific, observable patterns — not vague descriptors. Bad: "warm and approachable." Good: "Opens with a personal observation, often a contradiction the writer noticed. Sentences average 14 words with frequent 6-8 word punctuation breaks."

Include 5-10 verbatim sentence examples in a "specimen sentences" section so the Writer has texture to imitate.

## Step 5: Show + confirm

Display the generated voice.md to the user. Ask:

> *"This is what I extracted. Does this sound like your voice? Anything to adjust before I save it?"*

Iterate if they want changes. When approved, save to `voice.md` at project root.

## Step 6: Set up content-context.md if it doesn't exist

If `content-context.md` doesn't exist yet, create it from `skills/content-run/references/context-template.md` and ask the user to fill in their site URL, profile choice, and competitor list. They can do this now or later.

## When the user has only 1-2 references

Be honest: voice.md from 1 reference is brittle. Ask if they want to defer — write a stub voice.md based on the one piece, mark it `confidence: low`, and tell them to add more references later by re-running `/voice-bootstrap`. Better to ship something and refine than to perfect-paralyze.

## When the user has 5+ references with conflicting voices

Ask whether to:
- Average them (likely fine if the conflicts are minor)
- Pick a primary voice (if one piece feels most "them")
- Generate per-channel voices (e.g., `voice-blog.md` and `voice-newsletter.md`) — uncommon but supported

## Reference files

- `references/voice-template.md` — the structured template for voice.md output
