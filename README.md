# Applied Marketing Skills

Six agent skills that turn the frameworks from six well-known marketing books into step-by-step work an AI agent can do for any online business: SaaS, apps, directories, services, newsletters and shops.

They work with Claude Code, Claude.ai and any agent that reads `SKILL.md` skills.

## The skills

| Skill | What it does | Main sources |
|---|---|---|
| [`brand-message`](skills/brand-message) | Decides the core message: who it's for, the promise, the position, the one core idea, a story-based message script and the one-liner. Saves them as sound bites the other skills reuse. | *This Is Marketing*, *Made to Stick*, *Building a StoryBrand* |
| [`clarity-check`](skills/clarity-check) | Reviews any page, listing, email or post with four lenses (5-second test, sticky traits, insider jargon, status and tension) and rewrites the weakest lines. | *Building a StoryBrand*, *Made to Stick*, *This Is Marketing* |
| [`page-writer`](skills/page-writer) | Writes homepages, landing pages, service and pricing pages, store and directory listings, onboarding screens and lifecycle emails. | *Building a StoryBrand*, *Marketing Outrageously*, *Made to Stick* |
| [`word-of-mouth`](skills/word-of-mouth) | Audits why people do or don't talk about a business and designs what they'll share, with a backfire check and a way to measure it. | *Contagious*, *This Is Marketing*, *Influence* |
| [`outrageous-lab`](skills/outrageous-lab) | Generates bold low-budget ideas and turns the best into small experiments with an owner, a budget, a metric and a stop rule. | *Marketing Outrageously*, *Made to Stick*, *Contagious* |
| [`growth-jumpstart`](skills/growth-jumpstart) | Diagnoses a stalled business: new-prospect volume first, then the funnel, the ads decision, the offer ladder and the price story, ending in a 4-week plan. | *Marketing Outrageously*, *This Is Marketing*, *Influence* |

Start with `brand-message`: the others read its output.

## Shared context

The skills read and write `.agents/product-marketing.md` in your project, the same context file used by [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills). `brand-message` adds a `## Message` section to it; the other skills use that section so every asset repeats the same message. If the file doesn't exist, the skills ask for what they need or draft it from your repo.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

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

## License

[MIT](LICENSE)
