---
name: outrageous-lab
description: "Generate bold, low-budget marketing ideas for any online business (SaaS, app, directory, service, newsletter, shop) and turn the best ones into small, measurable experiments with an owner, a cost, a deadline and a stop rule. Uses idea prompts that beat free brainstorming, a reverse-the-worst-idea drill, a stress test that plays advocate and critic, and an honesty filter. Use it whenever someone is stuck for marketing ideas, wants to stand out in a crowded or boring category, has no budget, wants a launch stunt or PR angle, says their marketing feels bland or 'like everyone else', or asks 'what could I try?'. Also use it to react fast when a competitor slips or a news moment opens."
---

# Outrageous lab

Bland marketing is the real risk for a small business: it only works when you can outspend everyone, and you can't. The alternative is ideas that make people laugh, stop or talk, tested small and cheap so the downside stays tiny. This skill runs a compact idea lab and ends with 1-3 experiments ready to run, not a list of 50 ideas that never happen.

Method from Jon Spoelstra, *Marketing Outrageously* (pushing ideas past comfortable, testing small, one owner per idea, judging by money back). Idea prompts also draw on the creativity templates in Chip and Dan Heath's *Made to Stick*, Jonah Berger's *Contagious* and Seth Godin's *This Is Marketing*. Honesty filter from Robert Cialdini's *Influence* and Godin.

Answer in the user's language.

## Inputs

From `.agents/product-marketing.md` (or `.claude/product-marketing.md`) or the user:
- What the business sells, to whom, at what price (the `## Message` section if it exists).
- The goal for the next 1-3 months, as a number if possible (signups, sales, listings, booked calls).
- Budget in money and in hours per week.
- Channels and assets already available (list, audience, community, partners, the product itself).
- What has been tried, and what happened.
- Current events: competitor moves, platform changes, seasonal moments, news in the niche.

## Process

### 1. Ask the big question

Write: "What would it take to ___ by ___?" with an ambitious target (best in the niche, double signups, #1 in a category), not +5%. List everything it would take, ignoring "we can't". Then put a cost on each line. Money is usually the lazy excuse; many lines cost time, nerve or creativity, not cash. Keep the ones within reach.

### 2. Fill the idea bank

Generate at least 30 ideas using the prompts in `references/idea-prompts.md`, a few per prompt. Prompts beat free brainstorming: studies of award-winning ads found most of them follow a handful of templates, and people trained on templates produce more creative work than people told to "think outside the box".

Include on purpose:
- Ideas that would make the founder slightly nervous.
- At least five that feel ridiculous.
- Ideas that fix something customers hate about the whole category.
- Ideas that do what the market leader structurally can't or won't.

### 3. Reverse the worst ideas

Take the three worst or silliest ideas and twist them: flip them, shrink them, combine them, aim them at a different audience. Bad ideas often hide a good one one step away.

### 4. Shortlist and stress-test

Pick five candidates. For each, run the envelope drill from `references/envelope-and-cards.md`:
- Advocate: what's the upside if it works? Why will people talk?
- Critic: what could go wrong? Who will hate it? (Some people must dislike a bold idea; nobody hating it usually means it's bland.)
- Cost check: a real number for money and hours.
- If it's too expensive, shrink the scope instead of dropping it.
- Honesty filter (below).
Keep the best three. Put the rest in a "vault" list for later; shelved isn't dead.

### 5. Write experiment cards

For each of the final 1-3 ideas, write a card (format in `references/envelope-and-cards.md`): the idea in one line, why it should work, owner, budget cap, deadline, the smallest test that would give a signal, the single success metric and its target, and the stop rule. A small test is the shield against critics and against wasting money: if there's no money, make the test smaller.

## Honesty filter

Bold is good; deceptive is not. Drop or fix any idea that:
- Invents facts, reviews, customers, numbers or urgency.
- Impersonates real people or organizations, or could be mistaken for real news or a real emergency.
- Shows the bad behavior it's fighting as normal (that spreads it).
- Is illegal, unsafe, or harms someone who didn't sign up for the joke.
- Would embarrass the business if customers saw exactly how it works.
Test: the business and the customer both understand what's happening and are glad about it.

## Output

```markdown
## Outrageous lab: <business>

**Goal:** … by …   **Budget:** $… and … h/week

### What would it take?
| Needed | Cost (money / time) | Within reach? |
|---|---|---|

### Idea bank (grouped by prompt)
- **<prompt>:** idea · idea · idea
- …

### Reversed worst ideas
- "<bad idea>" → "<better idea>"

### Shortlist stress test
| Idea | Upside | Risk / who hates it | Cost | Verdict |
|---|---|---|---|---|

### Experiments to run
<1-3 experiment cards>

### Vault
- …
```

End with which experiment to start this week and why. One running experiment beats three planned ones. When an experiment needs a finished creative piece (a video, a manifesto, a stunt page), `creative-process` takes it from idea to done.

## Fast-response mode

When a competitor stumbles (price hike, outage, a feature removed, a privacy scandal), a platform changes rules, or a news moment fits the business, skip the full lab. Produce within one answer: the angle, the page or post to publish (headline and three bullets), the offer (switching help, a discount for their users, a free import), where to post it, and a 48-hour deadline. Keep it honest: compete on your strengths, don't mock the people affected.
