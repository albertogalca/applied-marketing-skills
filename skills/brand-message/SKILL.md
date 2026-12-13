---
name: brand-message
description: "Build the core message of any online business (SaaS, app, directory, service, newsletter, shop): who it is for, the promise, the position against alternatives, the one core idea, a story-based message script and the one-liner, saved as reusable sound bites. Use it whenever someone asks how to describe their business, what their tagline or headline should be, who their product is for, why people don't get what they do, or before writing any page, listing, pitch or campaign when no clear message exists yet. Also use it when a business tries to speak to everyone, lists features instead of a promise, or sounds like every competitor. If the category or the real competitors are still undecided, run positioning first."
---

# Brand message

Most marketing fails before the first word is written: the business has no single, clear answer to "who is this for and what does it promise them?" Every page, ad and email then improvises its own answer, and the market hears noise. This skill fixes that once. It produces a small set of decided sound bites that every other asset repeats word for word.

It combines three ideas that fit together:
- **Pick a small, specific audience and make them a promise** (Seth Godin, *This Is Marketing*).
- **Find the one core idea and say it concretely** (Chip and Dan Heath, *Made to Stick*).
- **Tell it as a story where the customer is the hero and the business is the guide** (Donald Miller, *Building a StoryBrand*).

Work in the user's language. Write the sound bites in the language the business sells in.

## Before you start: read the shared context

Look for `.agents/product-marketing.md` (also `.claude/product-marketing.md`) in the project. It is the shared marketing context that other marketing skills read.

- **If it exists**, read it first. Reuse what it already says about audience, problems, competitors and customer language. Do not ask for what is already there.
- **If it has a `## Positioning` section** (written by the `positioning` skill), build on it: its best-fit customers, alternatives, value themes and category are decided. Don't redo them; turn them into a promise and a story.
- **If it has a `## Message` section**, this is an update: show the current sound bites and ask what changed (new audience, new offer, poor results) before redoing anything.
- **If it does not exist**, gather the inputs below. If there is a codebase, website or listing, draft from it first and ask the user to correct, because reacting to a draft is faster than answering a blank questionnaire.

Inputs you need (ask only for what you cannot find):
1. What the business sells and its price model.
2. Who buys today, in their own words if possible (reviews, emails, support tickets, testimonials).
3. The alternatives buyers use instead, including "do nothing" and "do it by hand".
4. Proof available: numbers, named customers, results, press, the founder's story.
5. The minimum the business needs to earn to be worth running (for the audience math).

## The process

Run the steps in order. Each step forces one decision; do not move on with three options still open, because undecided messages are what this skill exists to remove. Propose your best answer for each step with a one-line reason, then let the user correct it.

### 1. The change and the smallest viable audience

Ask: what change does this business make in someone's life or work? Then define the smallest group it can thrive on.

- Define the audience by **worldview** (what they believe, want and fear), not only demographics. "Freelance designers who hate chasing invoices" beats "small businesses".
- Do the **minimum math**: minimum yearly revenue ÷ yearly value per customer = how many true customers are needed. Usually it is a few hundred or a few thousand, which proves the business does not need "everyone".
- Write a short **not-for list**: who this is deliberately not for. Saying no is what makes the message sharp for the people it is for.
- Test: "Who would miss this if it disappeared tomorrow?" If there is no clear answer, the audience is still too vague.

If `## Positioning` names best-fit customers, start from them and add the worldview; don't pick a different audience without saying why.

Details and the worldview checklist: `references/audience-and-promise.md`.

### 2. The promise

Fill the three-sentence promise:

> This is for people who believe ___. It focuses on people who want ___. Using it will help you get ___.

The last blank is a feeling or a status, not a feature: more control, less worry, respect from clients, time back.

### 3. The position

The position says what the business is and what it beats. It's decided by the `positioning` skill (category, alternatives, unique value), not here.

- **If `## Positioning` exists**, carry it over in one line: "Unlike <the top alternative>, we <the main value theme>." Keep its category name; the message must not quietly reframe it.
- **If it doesn't exist and the position is genuinely unclear** (prospects compare the business to the wrong thing, the category is undecided, the founder names five different competitors), say so and recommend running `positioning` first. A message built on an undecided position gets rewritten later.
- **Otherwise**, use the quick version: list the real alternatives the buyer weighs, pick two axes buyers care about where the business sits at an extreme others avoid (for example: speed and privacy, depth and simplicity, price and hand-holding), and write "Unlike ___, we ___." The claim must be true and visible in the product. Axis list and rules: `references/audience-and-promise.md`.

### 4. The core idea

Find the single most important thing. Ask: "If customers remember only one thing, it must be ___." Then:

- **Three whys**: ask "why does that matter to them?" three times until you reach something concrete and emotional.
- Make it **concrete**: something a stranger could picture or check ("ships in 24 hours", "one page, no login"), not an abstraction ("seamless", "powerful", "all-in-one").
- Optionally a **comparison pitch** that borrows a known idea: "X for Y" ("Notion for recipes", "a concierge for your inbox"). Use it only if the comparison is honest and the audience knows X.
- Use it as a **filter**: which features, pages or claims does this core make unnecessary? List what to cut or demote.

Tests and failure modes: `references/core-idea.md`.

### 5. The message script (story)

Fill each beat with one decided line. The rules behind each beat are in `references/message-script.md`; read it before writing this step, because most bad scripts break the same few rules (several villains, the brand as hero, no stakes).

1. **Hero and want**: the customer and the one thing they want, tied to a basic drive (save time or money, gain status, belong, feel safe, find meaning).
2. **Villain**: the single root cause of the problem, personified if it helps.
3. **Problem on three levels**: external (the tangible problem), internal (how it makes them feel), philosophical (why it is unfair: "you shouldn't have to…"). Buyers pay to solve the internal one.
4. **Guide**: one empathy line ("we know how it feels to…") and the strongest proof of competence.
5. **Plan**: three steps to buy or use it, plus the promises that remove the main fears (refund, no lock-in, data stays yours).
6. **Calls to action**: one direct ("Start free trial", "Book a call", "List your business") and one transitional for people not ready yet (free guide, template, demo, sample).
7. **Stakes**: three short things they keep suffering or risk if they do nothing. Honest, never invented fear.
8. **Success**: what life or work looks like after, concretely.
9. **Identity shift**: "From ___ to ___", how they would like others to describe them after.
10. **Controlling idea**: the one phrase that sums up the story. Usually it merges with the core idea from step 4.

### 6. The one-liner

Three parts, in this order: **problem → solution → result**. Open with the problem, because the problem is what makes people lean in. Example shape: "Most freelancers lose a day a month chasing invoices. Paidly sends the reminders for you, so you get paid on time without the awkward emails."

Test it out loud: a stranger should be able to repeat it and ask "how do I get it?", not "what do you mean?".

## Output

Write the result in the shared context file, in a `## Message` section, so every other marketing skill picks it up. If the file exists, keep its conventions: bump its document version and add a dated changelog line saying what changed and why. If it does not exist, create `.agents/product-marketing.md` with this section and a short Product Overview.

Use this structure for the section:

```markdown
## Message

**One-liner:** …
**Controlling idea:** …   (the phrase every asset repeats)
**Promise:** This is for people who believe … It focuses on people who want … Using it will help you get …
**Smallest viable audience:** … (worldview). Needed: ~N customers at $X/year.
**Not for:** …
**Position:** Unlike …, we … (axes: … / …)

### Message script
| Beat | Line |
|---|---|
| Hero wants | … |
| Villain | … |
| External problem | … |
| Internal problem | … |
| Philosophical problem | … |
| Empathy | … |
| Proof | … |
| Plan (3 steps) | 1 … 2 … 3 … |
| Promises that remove fear | … |
| Direct CTA | … |
| Transitional CTA | … |
| Stakes | … / … / … |
| Success | … |
| Identity | From … to … |

### Cut or demote
- … (features, claims or pages the core idea makes unnecessary)

### Sound bites to reuse
- Headline: …
- Subheadline: …
- 3-step plan: …
- CTA buttons: …
```

Then tell the user, in a few lines, the decisions you made and the one you are least sure about, so they can push back where it matters.

If there is no project folder (for example a chat about a business idea), give the same section in the reply.

## How to use the message afterwards

Repetition is the point. The audience needs to meet the same phrases many times before they remember them, and the founder gets bored long before the market does. Tell the user to change sound bites when results say so, not when they feel tired of them.

Upstream, `positioning` decides the category and competitive frame this message builds on, and `strategy-kernel` decides where the business focuses. Other skills in this set read the `## Message` section:
- `clarity-check` reviews any asset against it.
- `page-writer` turns it into pages, listings, onboarding and emails.
- `word-of-mouth`, `outrageous-lab` and `growth-jumpstart` use the audience, promise and position.
- `brand-identity` checks that the name, icon and every touchpoint express it; `cultural-brand` adds the story and stance for brands people use to express who they are; `creative-process` makes individual creative pieces from it.

## Examples by business type

Short worked examples for a SaaS, a directory, a service business, a consumer app and a newsletter are in `references/examples.md`. Read the one closest to the user's business before step 1 if the business type is unusual.
