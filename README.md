# Limora Redesign

Your site works, but it looks like the template it started from: the default font, a gradient where a picture should be, the same icons as everyone else.

Limora Redesign is a free Claude skill that redesigns a website you already have. It audits the rendered page, agrees a direction with you, draws the pictures with [Limora](https://limora.ai/?utm_source=limora-redesign&utm_medium=github), and rebuilds the page in the stack it is already written in. Your content, features and URLs stay as they are.

## What it does

1. **Looks at the real page,** at desktop and phone width, and writes down what is true about the site and stays: the offer, the content, the structure, the brand.
2. **Audits it:** the 10 to 15 things that make it look generic, inconsistent or broken, each with its place and its fix, plus every picture slot.
3. **Stops and asks.** You choose a refresh or a full redesign, pick one of two or three directions, and confirm the image plan with its cost in credits.
4. **Draws the pictures with Limora:** hero, section pictures, icons, social image. The first two are shown for approval before the rest.
5. **Rebuilds in place,** in small steps: tokens, type, color, pictures, layout, states, motion.
6. **Hands you a before/after page** with a slider that you can open, host or post.

It starts from a codebase, a live address or a screenshot. In a codebase it edits your project. From an address or a screenshot it produces a coded mock-up for whoever maintains the real site. It works in React, Next.js, Astro, Vue, Svelte, Tailwind and plain HTML and CSS.

Building a site from nothing? Use [limora-website](https://github.com/<org>/limora-website). Giving an app screen its own illustrations? Use [limora-unslop](https://github.com/Logiaweb/limora-unslop).

## Install

Paste this repo's link into Claude Code and ask Claude to install the skill. Or run:

```bash
git clone https://github.com/<org>/limora-redesign ~/.claude/skills/limora-redesign
```

Then **start a new session**. Skills load when a session starts.

To update: `cd ~/.claude/skills/limora-redesign && git pull`

Then connect Limora for the pictures:

1. Create a free account at [limora.ai](https://limora.ai/?utm_source=limora-redesign&utm_medium=github). The skill is free. The pictures use Limora credits, and a new account starts with free credits.
2. Run `claude mcp add --transport http limora https://limora.ai/mcp`

## Use it

> /limora-redesign on my site.

The skill stops once to let you pick a direction, and again before it spends credits. Without Limora it still audits and rebuilds, and tells you which pictures are missing.

## Credits

The design guidance in this skill is written for it, and it builds on ideas from two open projects, with thanks:

- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) by Anthropic, Apache License 2.0: grounding a design in its subject, planning tokens before code, and reviewing a plan against generic defaults.
- [ai-design-skills](https://github.com/elayadesign/ai-design-skills) and [redesign-skill](https://github.com/elayadesign/redesign-skill) by Elaya, MIT License, which in turn credit [taste-skill](https://github.com/Leonxlnx/taste-skill) by Leon Lin, MIT License: the audit by category, the fix order, complete states, and the rule never to invent facts.

## License

MIT
