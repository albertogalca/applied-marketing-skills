# Applied Marketing Skills

Eleven agent skills that turn the frameworks from eleven well-known marketing, strategy and creativity books into step-by-step work an AI agent can do for any online business: SaaS, apps, directories, services, newsletters and shops.

They work with Claude Code, Claude.ai and any agent that reads `SKILL.md` skills.

## The skills

### Strategy and position

| Skill | What it does | Main sources |
|---|---|---|
| [`strategy-kernel`](skills/strategy-kernel) | Writes or reviews a strategy as a diagnosis of the one obstacle that matters, a guiding policy that rules things out and a few coherent actions, and flags goals, wish lists and fluff posing as strategy. | *Good Strategy Bad Strategy* |
| [`positioning`](skills/positioning) | Decides the frame: what best-fit customers would use instead, what's unique, the value it unlocks, who cares most and the market category that makes it obvious. Saves a positioning canvas and a sales story. | *Obviously Awesome*, *The Brand Gap* |

### Message and brand

| Skill | What it does | Main sources |
|---|---|---|
| [`brand-message`](skills/brand-message) | Turns the position into the core message: who it's for, the promise, the one core idea, a story-based message script and the one-liner. Saves them as sound bites the other skills reuse. | *This Is Marketing*, *Made to Stick*, *Building a StoryBrand* |
| [`brand-identity`](skills/brand-identity) | Makes the name, icon and every touchpoint express the strategy: naming with seven criteria and availability checks, icon briefs, touchpoint audits, and quick tests on real people (swap, hand, concept, field). | *The Brand Gap* |
| [`cultural-brand`](skills/cultural-brand) | For brands people use to say who they are: finds the tension the audience lives with, the story and world the brand speaks from, and the few breakthrough pieces that carry it, as a cultural brief. Says when a product is a utility and shouldn't try. | *How Brands Become Icons* |

### Assets

| Skill | What it does | Main sources |
|---|---|---|
| [`page-writer`](skills/page-writer) | Writes homepages, landing pages, service and pricing pages, store and directory listings, onboarding screens and lifecycle emails. | *Building a StoryBrand*, *Marketing Outrageously*, *Made to Stick* |
| [`clarity-check`](skills/clarity-check) | Reviews any page, listing, email or post with four lenses (5-second test, sticky traits, insider jargon, status and tension) and rewrites the weakest lines. | *Building a StoryBrand*, *Made to Stick*, *This Is Marketing* |
| [`creative-process`](skills/creative-process) | Takes one creative piece (a launch video, a manifesto, a hero, an issue, a voice) from seeds to finished: goes wide, cuts to the essence, breaks the category's formula, sets up blind choices and gets it shipped. | *The Creative Act* |

### Growth

| Skill | What it does | Main sources |
|---|---|---|
| [`growth-jumpstart`](skills/growth-jumpstart) | Diagnoses a stalled business: new-prospect volume first, then the funnel, the ads decision, the offer ladder and the price story, ending in a 4-week plan. | *Marketing Outrageously*, *This Is Marketing*, *Influence* |
| [`word-of-mouth`](skills/word-of-mouth) | Audits why people do or don't talk about a business and designs what they'll share, with a backfire check and a way to measure it. | *Contagious*, *This Is Marketing*, *Influence* |
| [`outrageous-lab`](skills/outrageous-lab) | Generates bold low-budget ideas and turns the best into small experiments with an owner, a budget, a metric and a stop rule. | *Marketing Outrageously*, *Made to Stick*, *Contagious* |

### Where to start

1. `positioning` decides what the business is and what it beats.
2. `brand-message` turns that into the promise and the lines every asset repeats.
3. Everything else reads them.

Use `strategy-kernel` whenever there are too many priorities or the plan is just a target.

## Shared context

The skills read and write `.agents/product-marketing.md` in your project, the same context file used by [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills). Each skill that makes a lasting decision adds its own section: `positioning` writes `## Positioning`, `brand-message` writes `## Message`, `strategy-kernel` writes `## Strategy`, `cultural-brand` writes `## Cultural brief` and `brand-identity` writes `## Brand identity`. The other skills read those sections, so every asset repeats the same decisions. If the file doesn't exist, the skills ask for what they need or draft it from your repo.

## Install

In Claude Code, as a plugin:

```
/plugin install applied-marketing-skills --marketplace albertogalca/applied-marketing-skills
```

Or in two steps, on any version with plugins:

```
/plugin marketplace add albertogalca/applied-marketing-skills
/plugin install applied-marketing-skills@applied-marketing-skills
```

The skills then show as `applied-marketing-skills:<skill>`, such as `/applied-marketing-skills:positioning`, so they never clash with skills of the same name from other sources.

With the [skills CLI](https://github.com/vercel-labs/skills), for any agent:

```bash
npx skills add albertogalca/applied-marketing-skills
```

Or copy the folders you want from `skills/` into `~/.claude/skills/` (Claude Code) or upload them where you manage skills in Claude.ai.

## Sources

The skills paraphrase and adapt ideas from these books. They contain no text copied from them. Read the books; they're worth it.

- Donald Miller, *Building a StoryBrand 2.0* (2025)
- Jonah Berger, *Contagious: Why Things Catch On* (2013)
- Chip Heath and Dan Heath, *Made to Stick* (2007)
- Jon Spoelstra, *Marketing Outrageously Redux* (2010)
- Seth Godin, *This Is Marketing* (2018)
- Robert Cialdini, *Influence: The Psychology of Persuasion*
- Richard Rumelt, *Good Strategy Bad Strategy* (2011)
- April Dunford, *Obviously Awesome* (2019)
- Marty Neumeier, *The Brand Gap* (2006)
- Douglas Holt, *How Brands Become Icons* (2004)
- Rick Rubin, *The Creative Act: A Way of Being* (2023)

## License

[MIT](LICENSE)
