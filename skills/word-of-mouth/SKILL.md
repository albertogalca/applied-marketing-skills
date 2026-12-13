---
name: word-of-mouth
description: "Make an online business spread through its own customers: audit why people do or don't talk about it, and design what they'll share, when they'll remember it, and what they can see others using. Works for SaaS, apps, directories, services, newsletters and shops. Covers share-worthy moments, everyday reminders, visible use, useful things to pass on, stories that carry the brand, insider and status mechanics, and the ways word of mouth backfires. Use it whenever someone asks how to get referrals or recommendations, why nobody shares or talks about their product, how to go viral, how to grow without ads, or wants to design share features, badges, invites, 'made with' links or launch buzz. For paid referral and affiliate program mechanics (commissions, payouts), a dedicated referral-program skill is a better fit."
---

# Word of mouth

People share things that make them look good, that come to mind often, that stir them up, that they can see others using, that help their friends, and that come wrapped in a good story. A business can design for each of these. This skill audits a business against them and designs the few changes that would most increase how often customers mention it.

Main framework: **STEPPS** from Jonah Berger, *Contagious*. Supported by Seth Godin's "people like us do things like this" (*This Is Marketing*) and Robert Cialdini's social proof (*Influence*).

Answer in the user's language.

## Inputs

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`) for the audience, promise and position. Then find out, from the user or the product:
- The moment of value: when does a customer feel "this is great"?
- What customers produce or achieve with it (a file, a page, a result, a booking, a listing).
- Where and how often the customer's day touches the problem.
- What customers already say about it (reviews, tweets, support emails), in their words.
- What already exists: share buttons, invites, referral rewards, badges, public pages.

## Process

### 1. Audit against STEPPS

Score each principle 0-3 with evidence, using the questions in `references/stepps.md`:

- **Social currency.** Does talking about it make the person look smart, cool, generous or in-the-know? Is there something remarkable to tell? Any visible achievement or insider feeling?
- **Triggers.** What everyday cue reminds people of it? Is the cue frequent and tied mainly to this business? Does it fire near the moment of use or purchase?
- **Emotion.** Does it make people feel something with energy: awe, excitement, amusement, or even justified anger? Calm contentment and sadness rarely get shared.
- **Public.** Can others see people using it? Does the product leave visible traces (links, footers, badges, exported files, public pages)?
- **Practical value.** Does sharing it help the friend? Is there useful know-how or an outstanding deal that's easy to pass on?
- **Stories.** Is there a story people want to tell where the business is essential to the plot, so it can't be retold without it?

Not every principle is needed; they're toppings, not a recipe. But the easy ones (practical value) are rarely enough on their own, and the harder ones (social currency, triggers) usually have the most upside.

### 2. Check the backfire list

Before recommending anything, check `references/backfires.md`. The common traps: paying people to share (it crowds out the real reasons and the buzz stops when the money stops), scarcity that feels snobbish, publicizing a bad behavior as normal ("most people don't pay for…"), stunts people remember without the brand, and angry reactions left unattended.

### 3. Design the top changes

Pick the 3-5 changes with the most expected impact for the effort. For each:
- What it is, concretely (the screen, the email, the footer line, the badge, the guide).
- Which principle it uses and why it fits this audience (what it lets them say about themselves).
- What the customer would actually say to a friend after it. Write the sentence.
- How to tell if it's working (see Measurement below).

Ideas by business type are in `references/mechanics-by-business.md`. Use them as starting points, but derive the final designs from this business's real moment of value and audience, because borrowed mechanics without a reason to share go nowhere.

### 4. Write the "what will they tell a friend" line

One sentence a happy customer would say, and why they'd want to say it. If you can't write it convincingly, the business has a remarkability problem before it has a sharing problem: say so, and suggest what would make it remarkable (often a sharper position from `brand-message` or a bolder idea from `outrageous-lab`).

## Output

```markdown
## Word of mouth: <business>

**Moment of value:** …
**What they'd tell a friend today:** "…" (or "nothing yet: …")

### STEPPS audit
| Principle | 0-3 | Evidence | Biggest opportunity |
|---|---|---|---|
| Social currency | | | |
| Triggers | | | |
| Emotion | | | |
| Public | | | |
| Practical value | | | |
| Stories | | | |

### Top changes (ranked)
1. **<name>** (principle). What: … Why it fits: … They'd say: "…" Measure: …
2. …

### Backfire check
- …

### Target sentence
After these changes, a customer would say: "…"
```

## Measurement

Most word of mouth happens offline and in private messages, where share counters can't see it. Measure it with:
- A "How did you hear about us?" field at signup or checkout, with "a friend or colleague" as an option and a free-text field.
- Referral links or codes on shared artifacts (footer links, share cards, exported files).
- Direct and branded-search traffic over time.
- Asking a few customers: "Have you mentioned us to anyone? What did you say?" Their words are also great copy.
