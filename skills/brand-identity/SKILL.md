---
name: brand-identity
description: "Bridge the gap between a business's strategy and how it actually looks, sounds and behaves: name a product or business with seven criteria and availability checks, brief and judge a logo or icon, audit every touchpoint (site, store listing, onboarding, emails, receipts, support replies, cancellation) for whether it matches the position, and validate names, icons and taglines with quick tests on real people (swap test, hand test, concept test, field test). Works for SaaS, apps, directories, services, newsletters and shops. Use it whenever someone needs a name, is choosing between names or logos, asks if their branding is consistent or 'feels off', wants a brand audit, says their site looks like everyone else's, or wants to test a name, logo or tagline before launch. Not for picking colors or fonts in a UI; this is about whether the identity expresses the strategy."
---

# Brand identity

A brand is not the logo. It's the gut feeling one person has about a business, and the business can only influence it, never control it. That feeling forms from symbols and behavior: the name, the icon, how the site reads, what the receipt says, how a refund request is handled. Small businesses often have a sharp strategy that dies at the first touchpoint (a generic name, a template site, a cold cancellation flow), or a pretty identity that says nothing in particular. This skill closes that gap: it makes the expression carry the strategy, and tests it on real people before money and habit lock it in.

Method from Marty Neumeier, *The Brand Gap* (2006): branding is good strategy joined to good creativity, and either one alone fails. The five disciplines (differentiate, collaborate, innovate, validate, cultivate) are scaled down here for a founder with no agency.

Work in the user's language. Names and copy go in the language the business sells in.

## Before you start

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`), especially `## Positioning` and `## Message`, plus any brand or design files it points to (DESIGN.md, a style guide, a brand folder).

Expression needs a strategy to express. Check the three questions first (Neumeier's litmus test):
1. Who are you?
2. What do you do?
3. Why does it matter?

If the third answer is missing or generic ("we care about quality"), stop and say so: run `positioning` (or `brand-message`) first, or answer them together with the user in a few lines before going on. Naming or designing without them produces something pretty that means nothing.

Then pick the job the user needs. Most requests are one of these four:

## Job 1: Name

1. **Brief**: the three answers, the category, the audience, the feeling the name should create, languages and markets, names of competitors (to avoid sounding like them), and constraints (domain, length, store character limits).
2. **Generate widely**: 30-60 candidates across kinds: real words used out of context, compounds, invented words, people or place names, metaphors, sound-symbolic words. Names with strong imagery (plain, concrete words) are easier to remember than abstract coined Latin-sounding ones.
3. **Score the shortlist** (8-12) on the seven criteria in `references/naming.md`: distinctive, brief, appropriate, easy to spell and say, likable, extendible, protectable. A name that would fit another company just as well fails "appropriate".
4. **Check availability**: domain, store name, social handles, an obvious trademark search in the main markets, and a scan for meanings in other languages. Do the checks you can with the tools you have; for the rest, list what the user must check and where. Never present a name as "available" or "safe to trademark" without a check; say what was checked.
5. **Recommend 3** with a one-line reason each, and the test to run before deciding (Job 4).

## Job 2: Icon and visual identity brief

The mark is the name plus a visual symbol that signals the position, not decoration. Write a brief, don't pretend to design the final logo:
- What the icon must carry (the one idea from the position).
- Where it must work: app icon at small sizes, favicon, social avatar, store screenshots, in motion if relevant.
- What competitors look like, so it can zag: if every rival uses a blue gradient and a checkmark, that's the thing to avoid.
- Push just past familiar, not into strange: the most advanced option the audience will still accept. Novelty that confuses fails; novelty with relevance wins.
- Sound or motion assets if the product has them (an app sound, a launch animation).

Judge existing or proposed marks with the swap test and the five validation criteria (Job 4).

## Job 3: Touchpoint audit

Every place someone meets the business writes part of the story: the brand is behavior, not just looks. Ask for alignment, not uniformity: tone can shift between a store listing and a support reply, as long as the defining traits hold.

1. List touchpoints in three groups (full checklist in `references/touchpoints.md`):
   - Before buying: search result, social profile, homepage, store listing, directory entry, reviews, founder's posts.
   - Buying: pricing, checkout, trial start, first-run, emails that confirm.
   - After: onboarding, product UI copy, receipts, updates, support replies, error messages, renewal, refund, cancellation, the goodbye email.
2. For each one you can see (open URLs, read files in the repo, read email templates), check:
   - **Hand test**: cover the name and logo. Could someone who knows the brand tell it's this business? If it could be anyone's, flag it.
   - Does it express the position and message, or contradict it? (A privacy-first app with five trackers on its homepage. A "calm" app sending three urgent emails.)
   - Natural reading order (for pages, listings, packaging): notice → what is it → why should I care → support for that → details. Leading with features tells people your features matter more than their interests.
   - Clutter: anything to subtract.
3. Rank fixes by how many people see the touchpoint and how badly it breaks the promise. Behavior gaps (a refund that takes a week) outrank visual ones.

## Job 4: Validate

Feedback before launch turns a guess into an educated guess. Keep it small, fast and qualitative. Protocols in `references/tests.md`.

- **Swap test** (icon, name): swap your name or symbol with a competitor's. If either brand looks as good with the other's, the mark is weak.
- **Hand test** (any page, email, ad, listing): cover the logo; is it still recognizably this business?
- **Concept test** (names, icons, taglines, promises): 2-3 prototypes, at least 10 people from the real audience, one at a time, open questions and "why?" after every answer. Never ask "which do you like?"; ask what it means and what they'd expect from the company behind it.
- **Field test**: put the prototype in its real context next to competitors (a mock store listing among real search results, a subject line in a real inbox, a name in a list of rivals).
- **Score** every candidate on the five criteria: distinctive, relevant, memorable, extendible, deep.

The agent can prepare the prototypes, the interview script and the scoring sheet, and can run the swap and hand tests itself. It can't be the audience: concept and field tests need real people. Present test results as insight, not proof, and never fabricate respondents.

## Output

Adapt to the job; always end with a decision or a next test.

```markdown
## Brand identity: <business> · <job>

### Three questions
- Who are you? … · What do you do? … · Why does it matter? …

### <Job-specific section>
(Name: scored table + availability checked + top 3 · Icon: brief · Audit: touchpoint tables by stage · Validate: test plan + script + score sheet)

For an audit, one table per stage, so gaps in the journey show:

#### Before buying
| Touchpoint (source) | Matches the position? | Hand test | Finding (quoted) |
|---|---|---|---|
#### Buying
| … |
#### After buying
| … |

#### Fixes, ranked
1. … (who sees it, how badly it breaks the promise)

#### Not checked
- … (touchpoints you couldn't see, and how the user can check them)

### Do next
1. … (owner, by when)
```

If there's a project folder and the work produces durable decisions (the chosen name, the icon brief, the brand compass), add a short `## Brand identity` section to the shared context file with the decision, the date and the reason. Don't change site files unless the user asks.

## Brand compass

When an audit or naming job ends, offer a half-page compass: the three answers, what the brand always does, what it never does, and the one question to ask before shipping anything ("will this help or hurt how our best customers feel about us?"). It's the scaled-down version of a brand council: something the founder, a freelancer or an agent can check a decision against.

## What to avoid

- Treating brand as palette and fonts. Visual choices matter only as carriers of the position.
- Uniformity as the goal. Alignment beats consistency; a living brand changes clothes without changing character.
- Novelty for its own sake. Attention without relevance is wasted.
- Agency-scale processes (brand councils, manuals, chief brand officers) for a business of one. A compass and a checklist do the job.
- Extensions that blur the focus. Before adding a product, a sub-brand or a "for everyone" tier, ask what the brand will stand for afterwards.
