---
name: cultural-brand
description: "Build a cultural strategy for a business people use to express who they are (indie and lifestyle apps, tools for makers and creators, newsletters, communities, premium or craft shops, opinionated SaaS): find the tension the audience lives with, the story that eases it, the world the brand speaks from, and the voice and few breakthrough pieces that carry it, written as a cultural brief. Includes a fit check that says when a product is a pure utility and shouldn't try. Use it whenever someone wants their brand to mean something, asks why people love a rival 'for what it stands for', wants a manifesto, a stance, a founder story, a brand voice with a point of view, or says their brand is forgettable, generic or 'just features'. Also use it when a brand that used to resonate has gone stale. For the functional position (category, alternatives), use positioning first."
---

# Cultural brand

Some products are bought for what they do. Others are also bought for what they say about the person using them: the journal app that says "my inner life isn't a data source", the newsletter that says "I'm not falling for the hype", the tool that says "I build things properly". For these, a list of benefits isn't enough, and the usual fixes (more emotion, a "brand personality", a viral push) treat effects as causes. What makes these brands matter is a story that eases a real tension in how their audience lives, told from a world the audience admires, by someone who belongs to it.

Method from Douglas Holt, *How Brands Become Icons* (2004): identity myths, cultural contradictions, populist worlds, the cultural brief, authority, and loyalty as a network of followers, insiders and feeders. Holt studied giant American brands with TV budgets; this skill keeps the logic and translates the channels for small businesses. Treat it as a lens that generates hypotheses, not as a formula with guaranteed results.

Work in the user's language.

## Step 0: Fit check (do this first, and be honest)

Cultural strategy pays off only when people use the product to express identity. Ask:
1. Would a customer mention using it to signal something about themselves? Does it come up in how they describe who they are?
2. Is there a scene, craft or worldview around the category?
3. Can the founder take a real stand that some people will dislike?
4. Is the founder actually part of the world the brand would speak from, or able to become literate in it honestly?

**Don't use it, or use only a light touch, when:**
- The product is a pure utility judged on function, price and reliability (converters, monitors, invoice tools, many developer tools). A clear voice and a stance on how the business behaves are enough; don't invent a movement.
- The category is about trust and risk (health, money, legal, safety): clarity and reliability come first.
- The business is still validating whether anyone has the problem.
- The only available "world" belongs to a group the founder isn't part of. Borrowing it is appropriation, and insiders punish it.

Say clearly which case applies. For a utility, offer the light version (stance, voice, one founder-story piece) and point to `positioning` and `brand-message`.

## Inputs

Read `.agents/product-marketing.md` (or `.claude/product-marketing.md`), especially audience, customer language, brand voice, positioning and message, plus any brand or values files it points to. Then gather:
- Who the core customers are in social terms: their work, life stage, the scene they belong to, what status means there.
- Their own words: reviews, emails, replies, forum posts. How they describe themselves, not just the product.
- What the founder and the brand have already said publicly that people valued (essays, launches, posts, policies).
- The category's defaults: how every rival talks and looks.
- What's happening in the audience's world: backlash, fatigue, a platform shift, a cultural mood they react to.

Never invent cultural signals. A tension claimed without evidence is a guess; label it, and name where to look for confirmation (threads, shows, essays, comments the audience shares).

## The process

### 1. The constituency

Describe the core audience by social position and life situation (how they work, what they're expected to want, which scene they're in), not by feature wishes or a persona's age. "Independent designers paid by the project, told to post daily and grow an audience" says more than "creatives 25-40".

### 2. The script and the tension

- **The script**: what the dominant culture around them says a good, successful life or practice looks like right now (scale, hustle, optimization, being always online, AI everything, growth at any cost).
- **The tension**: where their real lives fall short of or chafe against that script, creating anxiety, resentment or longing. This is the raw material. It's personal but widely shared, because many people face the same shift.
- **Evidence**: where the tension already shows up in culture (essays, memes, shows, subreddits, rival brands, books). Every tension draws stories that compete to ease it; the brand is entering that competition, usually not first.

### 3. Authority: what has the brand earned?

List the stories the brand and founder have already told that people valued, and for whom. That's authority: permission to tell similar stories. It also rules things out: a brand can't credibly jump to a world with no link to its past. A new brand borrows its authority from the founder's real history.

### 4. The world it speaks from

Pick a world the audience sees as acting from conviction rather than money or status: makers who do it for the craft, people who left the cloud, independent publishers, the old-school community of a hobby. The audience usually doesn't live there full time; the story lets them borrow its values.

Prefer a world the business is truly inside (Holt calls this organizational populism: the company lives the ethos it talks about). For a small business that's the main advantage over big rivals, who can only stage it. Never fake membership.

### 5. Write the cultural brief

The brief replaces a positioning statement for this purpose: it's specific enough that most campaigns would fail it. Components (details and examples in `references/cultural-brief.md`):
1. **Myth treatment**: a short synopsis. The tension, the characters, the setting, how the story resolves the tension, and what it rejects. The product is a prop in the story, not the plot.
2. **Literacy**: the idioms, references, codes and details that show the brand really knows the world. An insider should find no errors.
3. **Fidelity**: what the business will sacrifice to stay true, even at the cost of reach or revenue. Policies count: no dark patterns, no AI training on user data, no growth hacks, saying who it's not for.
4. **Charismatic aesthetic**: a distinctive way of speaking and looking, drawn from the world, not from category norms. List what every rival does and where this brand breaks from it.
5. **Ritual**: how using the product re-lives the story in small moments (onboarding, empty states, export, release notes, the receipt).
6. **Who it provokes**: the people who hold the opposite script and will dislike it. If nobody would mind, it isn't saying anything.

### 6. Breakthrough pieces, not a calendar

Holt found that a handful of standout performances made the brands; most output was filler. Propose 2-3 pieces that perform the myth in full, sized to the business: a manifesto page, a founder essay, a launch with a stance, a product decision made public, a short film, a teardown of the script the audience resents. For each: the idea, where it lives, why insiders would respect it, and who it will annoy.

Then how to extend them without milking: a serial (a recurring format with fixed characters and an evolving plot) or an auteur series (loosely linked pieces with the same signature code). Details in `references/network-and-renewal.md`.

### 7. The network: followers, insiders, feeders

- **Followers**: the core who identify with the story. Study them; design for them.
- **Insiders**: the few who truly live in the world. Often lukewarm about any brand, but they grant or withdraw legitimacy. Earn at least their tolerance; never insult or exploit their world.
- **Feeders**: casual buyers who come for status or because others do. Often the majority, and they arrive on their own when the core is devoted. Don't set strategy by what feeders ask for.
Community is a consequence of a story worth gathering around, not a tactic to start with.

## Output

Add a `## Cultural brief` section to the shared context file (bump version, changelog line), after `## Message` if it exists. Without a project folder, give it in the reply.

```markdown
## Cultural brief

**Fit:** full / light touch / not a fit — why
**Constituency:** …
**Script they live under:** …
**Tension:** … (evidence: …)
**Authority earned:** … (rules out: …)
**World we speak from:** … (we are inside it because …)

### Myth treatment
<5-8 sentences: tension, characters, setting, resolution, what it rejects; the product's role as prop>

### Literacy
- …
### Fidelity (what we give up)
- …
### Charismatic aesthetic
- Category default → our break: …
### Ritual moments in the product
- …
### Who it provokes
- …

### Breakthrough pieces
1. <idea> · where · why insiders respect it · who it annoys
2. …
**Extend as:** serial / auteur series — …

### Network
- Followers: … · Insiders: … (how we earn their nod) · Feeders: …

### Signals it's working
- Customers retell the story in their own words · insiders approve or share · price tolerance · flaws forgiven · the core grows faster than casual users
```

Then say in a few lines which tension you chose, why the brand has the right to speak to it, and the risk you see (usually: the stand alienates someone it shouldn't, or the evidence for the tension is thin).

## When a brand has gone stale

Brands fade when the culture shifts and the old story stops easing anything. Don't hold on for consistency's sake: Holt's point is that what must stay consistent is whom the brand speaks for, not the story. Re-read the authority, find the new tension the same constituency faces, and tell a new story from the same world. Signals and steps: `references/network-and-renewal.md`.

## What to avoid

- Archetype storytelling (hero, outlaw, sage). Holt's myths are tied to a specific, current tension, not universal templates.
- A brand-personality sheet of three adjectives. That's the abstraction this method replaces.
- Coolhunting, influencer seeding or trend-riding as the main lever. Talk without meaning fades with the fad.
- "Emotional" content as a goal. Strong feelings are an effect of a useful story.
- Copying a famous case (Harley, Nike, Apple). Several were unmanaged one-offs.
- Faking a world, or borrowing a marginalized group's identity for style.
- Provocation for its own sake. It counts only when it comes from a real stance the audience needs.
- Forgetting the product. Quality, delivery and service are the entry ticket; the story doesn't rescue a product that fails the basics.
