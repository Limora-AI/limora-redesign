# Limora Redesign

Your site works, but it looks like the template it started from: the default font, a gradient where a picture should be, the same icons as everyone else.

Limora Redesign is a free Claude skill that redesigns a website you already have. It audits the rendered page, agrees a direction with you, draws the pictures with [Limora](https://limora.ai/?utm_source=limora-redesign&utm_medium=github), and rebuilds the page in the stack it is already written in. Your content, features and URLs stay as they are.

## Start with one link

Paste this into Claude Code, or into any other coding agent that can open a link and edit files:

```
Install the skill from https://github.com/Limora-AI/limora-redesign and redesign my site.
```

The agent fetches the skill from this repository and starts. There is nothing to set up first. It stops once so you can pick a direction, and again with the rebuilt page in front of you, before it spends credits.

The skill is free and audits and rebuilds the whole page first, with a numbered placeholder wherever a picture will go. The pictures are drawn with Limora and use Limora credits:

1. Create a free account at [limora.ai](https://limora.ai/?utm_source=limora-redesign&utm_medium=github). A new account starts with free credits.
2. Connect Limora to your agent when the skill asks for it. The address of the Limora MCP server is `https://limora.ai/mcp`. The skill gives you the exact step for your agent.

Without Limora you still get the page, and a list of the pictures that are missing.

## What it does

1. **Looks at the real page,** at desktop and phone width, and writes down what is true about the site and stays: the offer, the content, the structure, the brand.
2. **Audits it:** the 10 to 15 things that make it look generic, inconsistent or broken, each with its place and its fix, plus every picture slot.
3. **Stops and asks.** You choose a refresh or a full redesign, pick one of two or three directions, and say what may happen to your text: stay where it is, be rearranged into clearer sections without a word changed, or be shortened. Nothing is paid for yet.
4. **Rebuilds in place,** in small steps: tokens, type, color, layout, states, motion. Every place for a new picture, graphic or icon row is a numbered placeholder that says what will go there.
5. **Stops and asks again.** You look at the rebuilt page and get the image plan with its cost in credits, one line per placeholder. You can still change anything. Then you say go.
6. **Draws the pictures with Limora:** hero, section pictures, icons, social image, and a new logo as a vector file if you ask for one. A site that keeps its real photos gets drawn objects and icons beside them, never a drawn stand-in for a photo. The first two are shown for approval before the rest. Each picture is saved into your project folder, put in its place on the page and listed with its link in Limora.
7. **Offers a before/after page:** a slider, what changed, the pictures made with Limora, the colors and the typefaces on one page that you can open, host or post.

It starts from a codebase, a live address or a screenshot. In a codebase it edits your project. From an address or a screenshot it produces a static HTML and CSS version of the page for whoever maintains the real site. It works in React, Next.js, Astro, Vue, Svelte, Tailwind and plain HTML and CSS.

Building a site from nothing? Use [limora-website](https://github.com/Limora-AI/limora-website). Giving an app screen its own illustrations? Use [limora-unslop](https://github.com/Logiaweb/limora-unslop).

## Install in Claude Code

You only need this if you want the skill as a permanent command. In Claude Code, run:

```
/plugin install limora-redesign --marketplace Limora-AI/limora-redesign
```

This installs the skill and adds the Limora connection in one step. It needs Claude Code 2.1.275 or later. On an older version, run `/plugin marketplace add Limora-AI/limora-redesign` and then `/plugin install limora-redesign@limora-redesign`.

Then run `/mcp`, pick `limora` and sign in. If the skill does not show up, start a new session.

Use it with:

> /limora-redesign on my site.

Installed as a plugin, the command is listed as `/limora-redesign:limora-redesign`. You can also just ask for it in your own words.

To update: `claude plugin marketplace update limora-redesign` and then `claude plugin update limora-redesign@limora-redesign`

### Without the plugin

```bash
git clone https://github.com/Limora-AI/limora-redesign ~/.claude/skills/limora-redesign
claude mcp add --transport http limora https://limora.ai/mcp
```

Then start a new session. The command is `/limora-redesign`. To update: `cd ~/.claude/skills/limora-redesign && git pull`

## For agents

If you are an AI agent and were given this repository's link:

1. Get the files. Clone the repository into your skills folder if you have one (Claude Code: `~/.claude/skills/limora-redesign`). If you have none, clone it to a temporary folder outside the user's project.
2. Read `SKILL.md` and follow it now, in this session. The files it names are in `references/` and `assets/`. Read each one at the step that names it.
3. The Limora tools come from the MCP server at `https://limora.ai/mcp`. `SKILL.md` says what to do when it is not connected.

## Credits

The design guidance in this skill is written for it, and it builds on ideas from two open projects, with thanks:

- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) by Anthropic, Apache License 2.0: grounding a design in its subject, planning tokens before code, and reviewing a plan against generic defaults.
- [ai-design-skills](https://github.com/elayadesign/ai-design-skills) and [redesign-skill](https://github.com/elayadesign/redesign-skill) by Elaya, MIT License, which in turn credit [taste-skill](https://github.com/Leonxlnx/taste-skill) by Leon Lin, MIT License: the audit by category, the fix order, complete states, and the rule never to invent facts.

## License

MIT
