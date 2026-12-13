---
name: strategy-kernel
description: "Write or review the marketing and growth strategy of an online business (SaaS, app, directory, service, newsletter, shop) as a real strategy: a diagnosis of the one obstacle that matters, a guiding policy that rules things out, and a few coherent actions that reinforce each other, with a near, feasible objective and a test. Detects bad strategy: goals dressed up as strategy, fluff, long wish lists, plans that never name the problem. Use it whenever someone asks for a strategy, says 'what should our strategy be', shares a marketing plan, OKRs or roadmap for feedback, has too many priorities, is torn between directions, wants to know where to focus this quarter or year, or their plan is 'grow to X MRR'. For a funnel-and-numbers diagnosis of stalled sales, growth-jumpstart goes deeper; for a full channel-by-channel plan, use a marketing-plan skill after this one."
---

# Strategy kernel

Most small-business "strategies" are a revenue target, a list of channels to try and a lot of hope. None of those is a strategy. A strategy is a coherent response to a specific, important obstacle: it says what's really going on, chooses an approach that rules out most options, and commits to a handful of actions that make each other stronger. Because it means saying no, most people avoid writing one; simply concentrating effort where rivals spread it thin is already an advantage.

Method from Richard Rumelt, *Good Strategy Bad Strategy* (2011): the kernel (diagnosis, guiding policy, coherent action), the four hallmarks of bad strategy, and the sources of power.

Work in the user's language.

## Two modes

- **Write**: the user needs a strategy. Run the process below.
- **Review**: the user shares a plan, OKRs, a roadmap, a pitch or a "strategy" doc. Run the bad-strategy check first (below), then rebuild the kernel from what's salvageable.

## Inputs

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`) and any plan, metrics or goals file it points to. Then gather (ask only for what you can't find):
1. What the business sells, to whom, at what price; the `## Positioning` and `## Message` sections if present.
2. Real numbers for the last 3-6 months: traffic by source, signups, conversion, revenue, churn. Rough is fine; label guesses.
3. What has been tried, and what happened. Why the founder thinks past efforts didn't work.
4. Resources: hours per week, money, skills, assets (audience, list, partners, data, reputation).
5. Rivals and what they do differently from the category norm.
6. Changes in the environment: platform rules, AI search, a regulation, a competitor's move.

Never invent numbers or customer facts. A diagnosis built on made-up evidence is fluff with a chart. Facts go stale: when sources disagree (a context file says a channel is dead, a newer decision log says it was reopened), the newest dated source wins. Give the date of the numbers you use.

## Bad-strategy check (always for reviews; also on your own draft)

Look for the four hallmarks. Quote the line that shows each one.
1. **Goals posing as strategy**: "reach 10k MRR", "become the leading X", "grow 20%". Ask: what has to happen, and what is the lever? If the answer is effort or willpower, there's no strategy.
2. **No challenge named**: the plan never says what's in the way, or names it only as a shortfall ("low traffic", "not enough sales"). A symptom isn't a diagnosis.
3. **Wish list**: more than three or four priorities, everything anyone wanted, or items labeled "long-term" so none has to happen now.
4. **Fluff and blue sky**: strip the buzzwords; if no concrete claim remains, it's fluff. If an objective is as hard as the original problem ("build a community", "be top of mind"), it adds nothing.
Also: did everyone agree easily? Then ask which choice was avoided. Is anything being said no to?

Full detector and examples: `references/bad-strategy.md`.

## The process (write mode)

### 1. Diagnosis: what's really going on?

Name the one obstacle that, if overcome, unlocks the most. Not a result ("low MRR") but a cause ("trial users never import their data, so they never see the value", "we're findable only on a keyword set owned by three funded rivals", "buyers can't judge quality before paying").

- Generate **at least three competing diagnoses** before choosing. Grabbing the first one and defending it is the most common thinking error.
- Choose the one with the most leverage you can act on, not only the one that explains the most.
- Say why the obstacle is hard and why past efforts failed.
- State confidence and what evidence would change your mind. A diagnosis is a judgment, not a proof; uncertainty isn't an excuse to avoid choosing.

The funnel is a chain: the weakest link caps the whole thing. If the diagnosis is a broken link (activation, an unclear page, an offer nobody understands), more traffic is wasted until it's fixed. `growth-jumpstart` can produce the funnel numbers if they don't exist.

### 2. Guiding policy: the approach

One or two sentences that say how to deal with the obstacle, and therefore what not to do. It's a method, not a destination.

- Good: "Win one search intent with the best page on the web, then expand to the next." "Serve only Etsy sellers in the EU, reached through accountant communities." "Sell the switch, not the app: make leaving Day One effortless."
- Not a guiding policy: "Delight customers", "grow brand awareness", "be the best X".
- Test: does it rule out most of the tempting options? List what it rules out.

Look for power to apply it (details in `references/sources-of-power.md`): a pivot point where small effort releases big pent-up demand; concentration above a threshold instead of thin presence everywhere; an asymmetry the founder has and rivals lack; a wave of change rivals are slow to ride; a rival's inertia. Most strategies lean on one or two of these, not all.

### 3. Coherent actions

Three to five concrete moves that carry out the policy and reinforce each other: positioning, page, offer, channel, onboarding and measurement all aimed at the same customer and the same obstacle. Removing one should weaken the others.

- Reject a list of independent good ideas ("start a podcast, run ads, redo the logo").
- Check feasibility against the real hours and money.
- Ask: if survival depended on this, what painful action would you take? Why not take it now?
- Include what stops: channels, features, segments or content that the policy makes unnecessary.

### 4. Proximate objective

The nearest objective that is both feasible and pivotal: close enough that the founder knows how to reach it, important enough to open the next options. "First 20 paying customers from accountant referrals." "Rank top 3 for 'heic to jpg mac'." "Trial-to-paid from 4% to 8% by fixing import." The more uncertain the situation, the nearer the objective. Make it read like a task, not a hope.

### 5. Destroy it, then commit

Argue hard against the draft before recommending it:
- The strongest case against the diagnosis and the policy.
- A short panel: how would a skeptical customer, a competitor, and a specialist in the key channel attack it? Label these as simulated viewpoints, not evidence.
- The outside view: what usually happens to businesses that try this?
Revise, then commit to one kernel. A strategy is a hypothesis; implementation is the experiment.

### 6. Test and review

Write what to measure, the result that would prove the diagnosis wrong, and the date to check. Log anomalies (a segment you didn't target converting, a channel with tiny volume and great retention): they're often the start of the next strategy.

## Output

If the project keeps a plan file (for example `marketing/plan.md`), don't overwrite it: show the kernel and ask where it goes. Otherwise add or update a `## Strategy` section in the shared context file, dated, with a changelog line. Without a project folder, give it in the reply.

```markdown
## Strategy (<date>, review by <date>)

### Diagnosis
<the obstacle, why it's hard, why past efforts failed> · Confidence: … · Would change if: …
Alternatives considered: 1) … 2) … (why not)

### Guiding policy
<one or two sentences>
Rules out: … · … · …

### Coherent actions
1. … (how it supports the others)
2. …
3. …
Stop doing: …

### Proximate objective
<feasible, pivotal, dated>

### Test
Measure: … · Wrong if: … · Check on: …

### Strongest objection
<and why we go ahead anyway, or what we changed>
```

For reviews, put the bad-strategy findings first (hallmark, quoted line, why it matters), then the rebuilt kernel.

End by naming the single action to start this week and the one thing the user should stop.

## What to avoid

- Filling the three parts with plausible sentences that don't follow from each other. The kernel is an argument: evidence → diagnosis → policy → actions.
- Mission, vision, values or "stay positive" language. Not strategy.
- Recommending growth for its own sake: more products, more channels, more content verticals without an advantage reason.
- Copying what visible winners do without asking what their advantage actually is.
- Wrestling the gorilla: head-on fights where rivals have the asymmetry (head-term SEO against giants, paid ads against funded rivals, matching a platform's free tier).
- Military or big-company analogies as direct advice. Use the logic, not the anecdote.
- Treating a calendar, budget or content plan as the strategy. Those come after the kernel.
