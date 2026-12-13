---
name: page-writer
description: "Write the copy for any page or listing of an online business: homepage, landing page, service page, pricing page, App Store / Play Store / Chrome Web Store / directory / marketplace listing, onboarding screens, and the welcome or sales emails that follow. Builds on a story structure (customer as hero, business as guide), a section order that pulls the reader down the page, and proof that people believe. Use it whenever someone asks to write, draft, rewrite or structure a page, listing, store description, subtitle, onboarding flow or lifecycle email, or says 'I need copy for…', even if they don't mention a framework. For reviewing existing copy without rewriting it all, use clarity-check."
---

# Page writer

A page has one job: move a specific reader from "what is this?" to one action. This skill writes pages and listings that do that job, using three ideas:

- **A story structure**: the reader is the hero with a problem; the business is the guide with a plan (Donald Miller, *Building a StoryBrand*).
- **Each line earns the next**: the headline exists to get the subheadline read, the subheadline to get the first paragraph read, and so on down to the button (Jon Spoelstra, *Marketing Outrageously*, drawing on direct-response copywriting).
- **Ideas that stick**: one core, concrete language, believable proof (Chip and Dan Heath, *Made to Stick*).

Answer in the user's language; write the copy in the language the business sells in.

## Step 1: get the message

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`). If it has a `## Message` section (from `brand-message`), use its sound bites word for word: the controlling idea, one-liner, plan, CTAs, stakes and success lines. Consistency across assets is what makes people remember them; don't reinvent the headline on every page.

If there is no message yet:
- For a quick job (one listing, one email), build a mini-script inline: who it's for, their one want, the problem (and how it feels), the 3-step plan, the direct and transitional CTA, the stakes, the success. Say you did this and suggest `brand-message` for later.
- For a full website, run `brand-message` first. A website written without a decided message drifts section by section.

Also collect: the page type and where traffic comes from (search, ad, App Store browse, referral, email), real proof available (testimonials, numbers, customers, press), price, and any platform limits.

## Step 2: pick the format

Read `references/formats.md` for the section order and limits of the format you're writing:
- Homepage or landing page
- Service page (agencies, freelancers, consultants)
- Pricing page
- Store listing (App Store, Play Store, Chrome Web Store, Shopify/WordPress/Figma plugin stores)
- Directory or marketplace listing (and the directory's own homepage)
- Onboarding screens
- Lifecycle emails (welcome, nurture, sales, win-back, testimonial request)

## Step 3: write it

Write the full copy in the format's section order. Rules that apply everywhere:

- **Lead with the reader.** First screen: what it is, how it makes life better, what to do. No company history, no "Welcome to".
- **Each line earns the next.** Headline → subheadline → first lines → proof → plan → CTA. If a line doesn't make someone read the next one, cut or sharpen it. Detail in `references/slippery-slide.md`.
- **Concrete over abstract.** Things the reader can picture, count or check. Replace "powerful", "seamless", "all-in-one" with what actually happens.
- **One direct CTA, repeated with the same words**, plus one transitional CTA for people not ready. Never a lonely "Learn more".
- **Proof that is believed.** Specific details, real customers, numbers at human scale, a standout case, something they can try. How to choose and write proof: `references/proof.md`.
- **Stakes, a little.** Three short lines on the cost of doing nothing, then relief. Honest.
- **Answer the main objection openly.** If there's an obvious negative (price, a missing feature, "isn't this free elsewhere?"), name it and answer it. Hiding it costs more trust than admitting it.
- **Few words.** Write it, then cut it by a third. People read what interests them, but every extra line delays the point.
- **Honest persuasion only.** Real scarcity, real numbers, real reviews. No fake countdowns or invented testimonials.

## Step 4: check it

Before delivering, run a quick self-check (the same lenses `clarity-check` uses):
- The 5-second test passes on the first screen.
- Insider words are gone.
- At least one piece of credible proof sits near the main CTA.
- The controlling idea appears at least twice.
- Platform limits are respected (count characters for store fields).

## Output

Deliver the copy ready to paste, section by section, with short labels:

```markdown
## <Page name>: copy

**Goal:** <the one action>   **Reader arrives from:** <source>

### 1. <Section name>
<copy>

### 2. …

---
**Notes**
- Proof used / proof missing (what to collect to make it stronger)
- 2-3 headline alternatives worth testing
- Character counts (store listings)
```

For store listings, give each field separately with its character count. For onboarding, give each screen as headline, body (one or two lines) and button. For emails, give subject line, preview text, body and PS.

If the user has an existing page, keep what already works (strong lines, real proof, the voice) and say which parts you kept.
