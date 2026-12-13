---
name: growth-jumpstart
description: "Diagnose why an online business (SaaS, app, directory, service, newsletter, shop) has stalled and build a weekly plan to restart growth: checks how many new people it actually reaches before blaming the product, maps the funnel with simple unit economics, decides whether paid ads make sense yet, designs an offer ladder so the best customers can pay more, and tells the price as part of the story. Use it whenever someone says sales, signups or growth are flat or slow, nobody is buying, they don't know what to work on, the product 'isn't good enough yet', they're thinking of running ads or lowering prices, or they want a growth plan. For full pricing research or ad-account management, dedicated skills go deeper."
---

# Growth jumpstart

When growth stalls, founders usually blame the product and go back to building. Often the real cause is simpler: too few new people hear about it, the steps from first visit to payment leak, there's nothing for the best customers to buy more of, or the price tells the wrong story. This skill checks those causes in order, cheapest to fix first, and ends with a plan for the next four weeks.

Sources:
- **Fix the "feet" first** (Jon Spoelstra, *Marketing Outrageously*). Before blaming the product or the strategy, look at the selling: how many new prospects are contacted, how well the product is shown, whether people believe in it. Also: market the product you have, and give your best customers a premium way to spend more ("levels of cream").
- **Funnel math, permission and price as a story** (Seth Godin, *This Is Marketing*).
- **Price framing** (Jonah Berger, *Contagious*; Robert Cialdini, *Influence*).

Answer in the user's language.

## Inputs

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`) for product, audience, pricing and goals. Then ask for whatever numbers exist. Rough numbers are fine; say which ones are guesses.
- Last 30-90 days: visitors (or impressions), signups or leads, trials, paying customers, churn or refunds.
- Price and what a customer is worth over time (average months × monthly price, or repeat purchases).
- Where new people come from today, with rough shares.
- What the founder does each week to reach **new** people (posts, emails, outreach, partners), and how many.
- Who the best customers are and what they'd value more of.
- Any paid spend and its results.

If numbers are missing, don't stop: run the diagnosis with what exists and make "get this number" a task in week 1.

## Process

### 1. Feet check: is anyone new hearing about it?

Most stalled small businesses are under-reaching. Check, with numbers:
- **Volume of new prospects.** How many new people saw it, or were personally contacted, last week? Compare to what the goal needs (see funnel math). Time spent talking only to existing users doesn't count.
- **The demo.** Can the founder show the value in under two minutes? Is there a recording, a live example, a free sample? A great product shown badly sells like a bad one.
- **Morale.** Is the founder waiting for "the next version" before selling? That's the most common reason for low volume. Market the product as it is; lead with its one gem.
- **Capacity.** Is there time in the week for reaching new people, or does building eat all of it? Prescribe a daily revenue action: one outbound contact before any building.

### 2. Funnel and unit economics

Map the steps from first touch to repeat purchase. For each: count, conversion to the next step, and where it leaks. Use `references/funnel-math.md` for the math and the six levers for fixing leaks.

Compute:
- Customers needed per month to hit the goal, and therefore visitors or contacts needed at current conversion.
- Customer value over time vs. cost to acquire one.
- The **ads gate**: paid ads only make sense when you can see the whole funnel and a customer is worth clearly more than the cost to acquire one. Otherwise fix the funnel first and grow through owned channels.

### 3. Offer ladder

Small businesses often have one price for everyone, so the most enthusiastic customers can't give more. Design a ladder from free or low-commitment to a premium tier. Patterns by business type are in `references/offer-ladder.md`. Rules:
- The top tier has real extras (direct access, done-for-you setup, priority, early access, recognition) rather than "more of the same".
- Find the best customers through behavior (usage, repeat purchases, replies), because they rarely announce themselves, and offer the top tier to them personally.
- Split-cost or shared packages (team, family, partner bundles) can unlock customers who find the full price too much.

### 4. Price as a story

Check that the price matches the position. Use `references/pricing-story.md`.
- A price signals who it's for. Cheap promises "the same but cheaper", which is a hard story for a small business to win.
- Margin funds marketing; run the simple math.
- Don't cut the price because a few people said it was "too expensive"; check whether they're the audience first.
- Discounts don't buy trust. Reference points and framing matter more than the number.

### 5. The plan

Turn the diagnosis into four weeks, at most three focus areas, ordered by expected impact per hour:
- Week 1 always includes getting any missing numbers and starting the daily revenue action.
- Each focus area has a weekly target number.
- One channel to dominate rather than five to sprinkle.
- One experiment at a time; for ideas, suggest `outrageous-lab`. For copy fixes, `page-writer` or `clarity-check`. If the diagnosis shows an unclear message, `brand-message` first. If the real problem is no focus (too many priorities, no agreed obstacle), `strategy-kernel` before the plan.

## Output

```markdown
## Growth jumpstart: <business>

### Diagnosis (one paragraph)
<the main constraint and why, with numbers>

### Feet check
| Check | Finding | Fix |
|---|---|---|
| New prospects per week | | |
| Demo / showing value | | |
| Founder waiting on product? | | |
| Time for outreach | | |

### Funnel
| Step | Count | Conversion to next | Leak / fix |
|---|---|---|---|
Customer value: $… · Cost to acquire: $… (or unknown) · **Ads gate:** open / closed because …
To hit the goal you need: … customers/month → … trials → … visitors/contacts per month.

### Offer ladder
| Tier | For whom | Price | What's in it |
|---|---|---|---|

### Price story
- Current price says: … · It should say: … · Change: …

### 4-week plan
| Week | Focus | Actions | Target |
|---|---|---|---|

**Daily revenue action:** …
**Channel to dominate:** … (why this one)
```

Be direct about the main constraint. If the honest answer is "nobody new is hearing about it", say that clearly rather than listing twenty tactics.
