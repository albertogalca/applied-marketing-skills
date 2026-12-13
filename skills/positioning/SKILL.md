---
name: positioning
description: "Decide the positioning of any online business (SaaS, app, directory, service, newsletter, shop): what best-fit customers would use if it didn't exist, what it has that those alternatives lack, the value that unlocks, who cares most, and the market category that makes all of that obvious, saved as a positioning canvas and a sales story. Use it whenever someone asks what category they're in, who their real competitors are, why prospects don't get it or compare them to the wrong thing, why deals stall, churn early or haggle on price, whether to niche down or 'create a category', or before brand-message when the position is unclear. Also use it when a product has drifted from what it was built for, or the market around it has changed."
---

# Positioning

A product is judged by the frame around it. The same app looks expensive next to a free tool and cheap next to hiring someone; the same feature looks essential in one category and odd in another. Most businesses never choose that frame on purpose: they keep the category they had in mind on day one, and then fight the wrong comparisons in every page, sales call and review. This skill chooses the frame deliberately, from evidence, and writes it down so every other asset starts from it.

Method from April Dunford, *Obviously Awesome* (2019): positioning is the context that makes it obvious why a defined group should care, built from five components in a fixed order. The litmus questions at the end come from Marty Neumeier, *The Brand Gap*.

Work in the user's language. Write the canvas in the language the business sells in.

## Where this sits

Positioning comes before the message. This skill decides *what the business is, against what, for whom*. `brand-message` then turns that into a promise, a story and sound bites, and `page-writer` into pages. If a `## Message` section already exists and this skill changes the category or the best-fit customer, tell the user the message needs a pass with `brand-message`.

## Before you start: read the shared context

Look for `.agents/product-marketing.md` (also `.claude/product-marketing.md`).

- **If it exists**, read it first, and any source of truth it points to (a PRODUCT.md, pricing config, customer notes). Reuse what is there about customers, competitors and proof.
- **If it has a `## Positioning` section**, this is a review: ask what triggered it (a new competitor, churn, a product change, a platform shift) and start at the step that trigger affects.
- **If nothing exists**, draft from the repo, site or listing, then ask the user to correct the draft.

Evidence you need (ask only for what you cannot find):
1. The happiest customers: who understood fast, bought without haggling, stayed, recommended it. Reviews, support emails, testimonials, usage or repeat-purchase data.
2. What those customers used before, or say they'd use without it.
3. The product's real capabilities, delivery and business model.
4. Proof: numbers, reviews, ratings, press, named customers.
5. The revenue goal for the next 12 months and the price, for the segment size check.

**Never invent customer facts.** The whole method rests on what real best-fit customers do. When evidence is missing, mark the line as an assumption and name how to check it (five customer emails, an onboarding question "what did you use before?", rival one-star reviews). If there are fewer than about five clearly happy customers, say the positioning is provisional, keep the target broad, and suggest how to test it, instead of inventing a niche.

## The process

Run the steps in this order: each component depends on the one before. For each step, propose your answer with a one-line reason and let the user correct it. Details, examples and pitfalls for every step are in `references/components.md`; read it before step 2.

### 1. Find the customers who love it

List the best-fit customers and what they have in common. The pattern hides in the happy few, not in the whole base. With a small base, use behavior as the signal: bought without a discount, renewed or bought again, replied, referred someone, needed little support. Business-type signals are in `references/business-types.md`.

### 2. Drop the baggage

Write down the category, audience and words the business started with, and mark each as "maybe wrong". Products drift, and markets move. Then argue, briefly and seriously, for two other categories the product could belong to. A solo founder has no workshop to challenge them; this step is the challenge.

### 3. List the real alternatives

Ask: what would the best-fit customers do if this business didn't exist? Use their answer, not the founder's list of rivals. Include doing nothing, doing it by hand, a spreadsheet, a freelancer, a built-in feature, a big all-in-one tool. Rank by how often customers name them and group them into 2-5 clusters. Drop competitors no customer has heard of.

### 4. Isolate the unique attributes

For each cluster, list what the business has that it lacks: features, delivery, business model (pay once, no account, local-only), expertise, data, curation, distribution. List everything, including traits the founder thinks are negative; judge later. Vague claims ("easy", "great support", "high quality") are not attributes: find the provable feature underneath, or drop them.

### 5. Map attributes to value themes

For each attribute write: feature → benefit → value (the goal it serves for the customer). Attach proof to each value: a number, a review, a rating, a third party. Then group the values the way a customer would, into one to four themes (one is common and fine). Position on what drives the first purchase, not on what keeps people later.

### 6. Decide who cares a lot

For each value theme, ask who cares most and why. Describe them by traits you could build a list from or reach in one place: tools they already use, how they work, a community, a job, a search query, a constraint (regulation, privacy, budget). Then run the size check: customers needed this year (revenue goal ÷ yearly value per customer) against how many such people you can actually reach. Target as narrowly as the goal allows. Narrow now is not narrow forever.

### 7. Choose the market category and the style

The category is the frame buyers already understand that makes the value themes obvious. Generate candidates three ways: what kind of product usually has these features and this value; adjacent, growing markets; and how customers describe it (useful but biased toward the obvious). Pick the one that makes the strengths obvious and doesn't trigger assumptions the product fails.

Then pick the style:
- **Big fish, small pond** (the default for a small business): an existing category with a leader, and a reachable sub-segment whose needs the leader misses.
- **Head to head**: only if the category is understood and has no clear leader, and the business can move fast.
- **Create a category**: only if every existing category hides the differentiators and something big changed. It is slow and expensive; treat it as a warning for a bootstrapped business, not an ambition.

Rules, tests and risks for each style: `references/category-styles.md`.

### 8. Layer a trend, or decide not to

A trend answers "why now?". Use one only if the best-fit customers already follow it and it reinforces the value themes. It modifies the category ("local-first journal app"); it never replaces it. If no honest trend fits, write "no trend" and move on. Clear and boring beats trendy and confusing.

### 9. Check it with three questions

Neumeier's litmus test: answer each in one plain sentence.
1. Who are you? (name + category)
2. What do you do? (the value themes)
3. Why does it matter? (to the best-fit customer, against their alternative)

If the third answer could be said by any competitor ("we care about quality"), go back to step 4 or 5. Also check focus: the position should cost something, a group or a feature it gives up. A position that gives up nothing hasn't been chosen.

### 10. Write the sales story

Turn the canvas into the story that every page, demo and pitch follows (details in `references/canvas-and-story.md`):
1. The problem, bounded so the best-fit customer recognizes it.
2. How they solve it today, and where that falls short.
3. What a perfect solution would do: these are the buying criteria, and they should be ones the business wins on.
4. The product, named with its category.
5. Each value theme, with its proof.
6. The main objection and its answer.
7. The next step.

This is not copy yet. It is the order of ideas that `brand-message` and `page-writer` turn into words.

## Output

Write the result to the shared context file in a `## Positioning` section, placed before `## Message` if that exists. Keep the file's conventions: bump its version and add a dated changelog line saying what changed and why. If the file doesn't exist, create `.agents/product-marketing.md` with this section and a short product overview. Without a project folder, give the section in the reply.

```markdown
## Positioning

**Category:** … (style: big fish, small pond / head to head / new category)
**Trend:** … or none
**Confidence:** high / provisional (why, and what would confirm it)

### Best-fit customers
- Traits: … (how to find them: …)
- Size check: need ~N customers this year at $X/yr; reachable: ~M (where)

### Alternatives (ranked)
1. <cluster>: … 2. … 3. …

### Unique attributes → value → proof
| Attribute | Value (customer goal) | Proof |
|---|---|---|

### Value themes
1. … 2. …

### Three questions
- Who are you? … · What do you do? … · Why does it matter? …
- Gives up: … (who or what this position deliberately leaves out)

### Sales story
1. Problem: … 2. Today: … falls short because … 3. Perfect world: … 4. We are: … 5. Value themes: … 6. Objection: … → … 7. Next step: …

### Assumptions to check
- … (how to check)

### Review when
- … (triggers specific to this business: a rival move, a platform change, early churn, a product shift)
```

Then tell the user in a few lines: the category and style you chose, the alternative you think matters most, and the assumption you're least sure of. If the category or best-fit customer changed from what the file said before, list what downstream needs revisiting (the message, the homepage hero, store category, keywords, pricing).

## Signs the positioning is weak (use when reviewing)

- Customers describe the product one way, prospects another, or prospects invent their own label.
- Buyers compare it to things it isn't trying to be, or ask for features from a different category.
- Long consideration, late losses to a rival, people churning soon after buying.
- Constant price pressure: the business looks interchangeable.

Quick test: show the product to a good prospect (not a friend), ask them to describe it, and compare with how happy customers describe it.

## Things this skill does not do

- It doesn't write a fill-in-the-blank positioning statement ("For X who Y, our product is a Z that…"). Dunford argues against it: it records assumptions instead of testing them and says nothing about what to do. The canvas and sales story replace it.
- It doesn't write taglines or page copy. That's `brand-message` and `page-writer`.
