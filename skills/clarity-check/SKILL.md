---
name: clarity-check
description: "Review any marketing asset (homepage, landing page, App Store or directory listing, pricing page, service page, sales email, ad, launch post, pitch, onboarding screen) for whether people instantly understand it, remember it, believe it and act on it. Scores it through four lenses (the 5-second test, six traits of sticky ideas, insider jargon, status and tension), then rewrites the weakest lines. Use it whenever someone asks to review, critique, improve or 'make clearer' marketing copy, asks why a page or post isn't converting or getting replies, or pastes copy or a URL and asks what you think, even if they don't say 'clarity'. Not for UI usability of app screens; this is about the message."
---

# Clarity check

Most copy fails for the same few reasons: the reader can't tell what is offered in the first seconds, the writer uses insider words, the claims are abstract and unproven, and nothing gives the reader a reason to care or act. This skill finds those failures by name and fixes the worst ones, instead of giving vague advice like "make it punchier".

It uses four lenses from four books:
1. **The 5-second test** (Donald Miller, *Building a StoryBrand*).
2. **Six traits of sticky ideas** (Chip and Dan Heath, *Made to Stick*).
3. **The curse of knowledge**: insider language (Heath brothers).
4. **Status, worldview and tension** (Seth Godin, *This Is Marketing*).

Answer in the user's language. Keep rewrites in the language of the asset.

## Inputs

- **The asset.** Pasted text, a file, a screenshot or a URL. For a URL, fetch the page and read the text as a first-time visitor would see it, top to bottom. Note what is visible before scrolling.
- **The audience and goal.** Who is it for and what should they do? Look in `.agents/product-marketing.md` first (also `.claude/product-marketing.md`). If it has a `## Message` section (from `brand-message`), use it as the yardstick: the asset should repeat those sound bites. If nothing is available, infer audience and goal from the asset, state your assumption in one line, and go on. Don't block on questions.

## The four lenses

Read `references/lenses.md` for the full checks of each lens before scoring. Summary:

### 1. The 5-second test
A stranger glancing at the top of the asset should be able to say: (1) what is offered, (2) how it makes their life better, (3) what to do next. Pass or fail each one. Also check: is there one obvious call to action? Is the customer the hero, or is the business talking about itself? Are there stakes (cost of doing nothing) and a picture of success? Is there a simple plan (3 steps)?

### 2. Six traits of sticky ideas
Score 0-2 each:
- **Simple**: one core message up front, not five.
- **Unexpected**: breaks an assumption or opens a question the reader wants answered.
- **Concrete**: things a person could picture, count or check.
- **Credible**: proof the reader can believe or verify (details, specific results, real people, testable claims), not adjectives.
- **Emotional**: makes this specific reader care; speaks to "you" and to a benefit beyond the feature.
- **Story**: a person, a before and after, or a specific case.
A message with almost none of these is forgettable. Not all six are needed; fix the weakest ones that matter for this asset's job.

### 3. Insider language
List every word or phrase a newcomer wouldn't understand or that says nothing (platform, solution, seamless, leverage, AI-powered, robust, all-in-one, internal feature names). For each, give the concrete swap.

### 4. Status and tension
Does it match what this audience believes and measures? Does it signal "people like you use this" (who else uses it, how many, what kind)? Is there honest tension (what they miss or risk) with relief? Would a reader know what to tell a friend about it? Flag manipulation (fake scarcity, invented fear, fake social proof) as a defect, not a feature.

## Output

Use this structure:

```markdown
## Clarity check: <asset name>

**Assumed audience and goal:** … (or "from product-marketing.md")

### Verdict
<2-3 sentences: does it work, and the single biggest problem.>

### 5-second test
| Question | Pass? | What a stranger would actually say |
|---|---|---|
| What is offered? | ✅/❌ | … |
| How does it make life better? | ✅/❌ | … |
| What do I do next? | ✅/❌ | … |
Missing beats: … (stakes / plan / success / proof / single CTA)

### Sticky traits
| Trait | 0-2 | Evidence from the asset |
|---|---|---|
| Simple | | |
| Unexpected | | |
| Concrete | | |
| Credible | | |
| Emotional | | |
| Story | | |

### Insider language
| Phrase | Problem | Say instead |
|---|---|---|

### Status and tension
- …

### Top 3 fixes (most impact first)
1. **<problem>.** Before: "…" → After: "…"  (why it works, one line)
2. …
3. …

### Rewritten <headline / first screen / opening paragraph>
<the rewritten top section, ready to paste>
```

Rules for the fixes:
- Rank by impact on the asset's goal, not by how easy they are.
- Every fix quotes the original line and gives a ready-to-paste replacement. Advice without a rewrite isn't useful.
- Prefer reordering and cutting over adding. Many rewrites only move the real point to the top.
- Use the business's real proof. If proof is missing, say what proof to get (a number, a named customer, a demo) instead of inventing it.
- Keep the voice of the original unless the voice is the problem.

For long assets (a full landing page, a long email sequence), check the first screen with full depth and the rest with the "Symptoms and fixes" table in `references/lenses.md`.

## When the message itself is the problem

If the asset fails because the business has no clear audience or promise (the copy changes its mind every section, or no single core exists), say so plainly and suggest running `brand-message` first. Polishing lines on top of an undecided message wastes time.
