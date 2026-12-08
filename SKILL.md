---
name: limora-redesign
description: Redesigns a website the user already has. Audits the rendered page, agrees a direction and an image plan, draws the pictures with Limora (hero, section pictures, icons, social image), can redesign the logo as a vector file when asked, and rebuilds the page in its existing stack while content, features and URLs stay as they are. Rebuilds first with every picture slot marked, and draws the pictures after the user has seen the page and said go. Ends with a before/after page to share. Use it when someone wants to redesign, refresh, modernise, upgrade or polish an existing site or landing page, says it looks dated, cheap, generic, templated or AI-made, or wants better pictures on their site. Starts from a codebase, a live address or a screenshot and works in React, Next.js, Astro, Vue, Svelte, Tailwind or plain HTML and CSS. For a site that does not exist yet use limora-website. For giving an app screen or dashboard its own illustrations use limora-unslop.
license: MIT
metadata:
  author: Limora
  site: https://limora.ai
---

# Limora Redesign

Most sites that need a redesign are not wrong. The offer is real, the content took work, the pages rank and the forms convert. What lets them down is everything nobody decided: the font the framework shipped with, a gradient where a picture should be, icons from the same library as everyone else, spacing invented one element at a time.

This skill separates the two. It finds what is true about the site and keeps it, finds what is default and replaces it with choices made for this subject, and has Limora draw the pictures the site never had.

The order is fixed: the page is rebuilt first, with every slot for a new picture marked. The user sees the real page, its colors and its type, and says go. Only then are the pictures drawn.

The rule behind everything: **keep what is true, replace what is default.** Content, offer, working structure, URLs, features and real brand assets are true. Anything that would look the same on a neighbour's site is default.

## Files in this skill

Read each one at the step that names it, not before.

- `references/audit.md`: what to look for, how to report it, the fix order. Step 3 and step 5.
- `references/design-craft.md`: how to reach a direction, build it well and arrange existing text. Step 4 and step 5.
- `references/limora-images.md`: which kind of picture, slots, prices, the drawing style, calls and file handling. Section 1 at step 3, section 5 at step 4, the rest at steps 5, 6 and 7.
- `references/logo.md`: offering, briefing, drawing and placing a logo. Only when a logo or a logo redesign is on the table: steps 6 and 7.
- `assets/compare.html`: the optional before/after page. Step 9.
- `scripts/`: plain Node helpers with nothing to install. `sample-color.mjs` measures a picture's edge color, `split-sheet.mjs` cuts a sheet of objects into single files. Step 7.

## Before you start: check Limora

Call `limora_whoami`.

- **Connected:** note `credits.total` and the plan, and carry on.
- **Not connected:** do steps 1 to 6 anyway (they are free, and the user ends up with the rebuilt page and its picture slots), then show this message before step 7 and wait:

> The next step draws your site's pictures with Limora, an AI image tool for designers.
> 1. Create a free account: https://limora.ai/?utm_source=limora-redesign&utm_medium=skill New accounts start with free credits.
> 2. Connect it. In Claude Code, run `/mcp`, pick `limora` and sign in. If `limora` is not in the list, run `claude mcp add --transport http limora https://limora.ai/mcp` first. In Claude.ai or Claude Desktop, add a custom connector with the URL `https://limora.ai/mcp`. In any other agent, add an MCP server with that URL in its settings.
> 3. Tell me when it's done and I'll carry on.

If the user doesn't want Limora, finish with the pictures they already have, leave the remaining slots as quiet placeholders without labels, and say plainly in the report which pictures are missing.

## 1. Get the site in front of you

Judge the site by how it renders, never by reading code alone.

- **A codebase:** identify the framework, the styling method and its version (Tailwind v3 or v4, CSS modules, plain CSS), and how the project runs. Start it and open the page.
- **A live address only:** you cannot change that site. Save the page into a new folder as a static copy (`index.html`, one stylesheet, `images/`) and work there. Tell the user now that the result will be a static HTML and CSS version of the page, with the new pictures in place, for whoever maintains the real site.
- **A screenshot only:** rebuild the page as closely as you can in a new folder, with the same three parts. That is the starting point, and the result is a static HTML and CSS version too.

Scope is **one page** unless the user names more: the page they pointed at, otherwise the homepage. Further pages follow once this one is approved, with the same tokens.

Take a full-page screenshot at 1440 px wide and save it as `limora/before.png`. Scroll through the whole page first, slowly: many sites load pictures lazily or reveal sections with a scroll animation, and a screenshot taken without scrolling shows them empty. A cookie window or popup that covers the page stays in `before.png`, because a visitor sees it too; say so in the audit, and leave it out of the static copy. The `limora/` folder in the project root holds the skill's working files and is not part of the site. Take one at 390 px too. If you have no way to render a page, ask the user for a screenshot and say that you are working from code and their image.

## 2. Find what is true

Write these down in a few lines and show them to the user with the audit:

- **Subject:** what the site offers, to whom, and the one thing a visitor should do.
- **World:** where and when people meet this site, and the objects, places and words of that world. This is where pictures and direction will come from.
- **Stays:** the logo, established brand colors, real photos, real proof, the navigation and page structure, every URL, every feature. When in doubt whether something is deliberate, ask.
- **Text:** the page's text as a list of passages with the topic of each, in their order. This is the start of the text map (`design-craft.md` section 7).

## 3. Audit

Read `references/audit.md` and audit the rendered page with it. Report in its format: the 10 to 15 findings that matter, what is good and stays, and the image slots with a verdict each (keep, replace, add, needs the user's material). Read `references/limora-images.md` section 1 for the verdicts: it says which kind of picture a page gets, and that a real photo is never replaced by a drawn one.

If Limora is connected and the site is live, you may offer `limora_scan_site` with `purpose: "own"` and `max_pages: 1` for Limora's own verdict on each image. It costs 1 credit per page, so it is a line in the plan, never a silent call.

## 4. Agree depth and direction (stop and wait)

Read `references/design-craft.md`.

**Depth.** Offer two and recommend one:
- **Refresh:** same brand, same layout. New type system, cleaned colors, spacing, states and pictures. Right when the brand is established or the structure works.
- **Redesign:** a new visual direction. Sections may change their pattern, and a section that carries several topics may be split. Content and the order of topics stay. Right when nothing about the look was ever chosen.

**Direction.** Two or three directions that differ in more than color, each grounded in the lines from step 2. For a refresh, the directions are variations inside the existing brand. Each is a short block:
- **Name:** two words from the subject's world.
- **Color:** four to six named hex values, with the brand's own colors kept where they exist.
- **Type:** the faces and their roles.
- **Layout:** one sentence and a small ASCII wireframe of the first screen.
- **Pictures:** which kind (scenes, or objects and icons beside the photos that stay, as `limora-images.md` section 1 decides), and what the largest one shows.
- **Drawing:** line, shapes, shading and number of colors in one line, and the real reference it is taken from (`limora-images.md` section 5).
- **Signature:** one small recurring detail that belongs to this subject alone.
- **Why this site:** one line that would not be true of a competitor.

Before you show them, run the review from `design-craft.md` section 4 and replace whatever came out generic.

**Text.** Offer the three levels from `design-craft.md` section 7 and recommend one from the audit:
- **Keep:** every word stays where it is.
- **Rearrange:** every word stays, but long blocks are split into sections, facts such as opening hours become their own elements, and repeats on the same screen go. The default.
- **Shorten:** rearrange, then cut, with every cut shown beside its original before it goes on the page.

New wording is a separate yes. Without it, copy findings go into the report as suggestions.

**References.** If a design reference tool is connected (Refero, Mobbin or similar), say so and use it for the directions. If none is, carry on; do not ask the user to install one.

Ask the user to pick depth, direction and the text level, with the question tool if you have one. This stop costs nothing and nothing is drawn yet. Do not edit files before the answer. If the user said "just do it" at the start, choose the direction you recommend and the text level rearrange, and say what you chose.

## 5. Rebuild in place, with every picture slot marked

Follow the fix order in `references/audit.md` section 11 and build to `references/design-craft.md`. Read sections 1 and 2 of `references/limora-images.md` first: they say how a slot looks before its picture exists.

- **Stay in the stack.** No new framework, no new styling library, no new dependency without asking. Check the dependency file before importing anything.
- **Tokens first.** Define color, type, spacing and radius once in the project's own system, then point existing styles at them. Later steps only use tokens.
- **Change how it looks, not what it does.** Routes, links, form actions, analytics, tracking attributes, `id`s that scripts or anchors use, structured data, and the wording of the text (unless agreed) stay exactly as they are.
- **Arrange the text** at the level the user chose, as `design-craft.md` section 7 describes, and keep `limora/copy.md` as you go. Every passage of the original is in it, with where it went.
- **Mark the slots.** A picture with the verdict keep stays on the page; it may be cropped, resized or moved, never dropped without a word. If one photo stood on the page twice, keep it once and close the layout around the other place. Every slot with the verdict replace or add becomes a numbered, labelled placeholder in its final shape and size, on a wide screen and on a phone, as `limora-images.md` section 2 describes. The old image files stay in the project.
- **Small steps.** One fix-order step at a time, each leaving the site working. Render and look after each one. If the project has tests, a linter or a build, run them before you call a step done.
- **Do not touch what stays.** The list from step 2 is binding. The logo stays in place for now.
- **Leave the user's git alone.** No commits, branches or pushes unless asked. If the working tree had uncommitted changes when you started, say so before the first edit.

## 6. Show the page and the image plan (stop and wait)

Read `references/limora-images.md` section 3.

Look at the page yourself first, at 1440 px and at 390 px, and fix what is off. Then hand it over:

- **The page.** Tell the user how to open it and what they are looking at: the rebuilt page with its colors and type, and a numbered placeholder wherever a new picture, graphic or icon row will go. If you can show a screenshot, show one.
- **The text map.** What moved where, in a few lines, with new headings and every shortened passage beside its original. The full list is `limora/copy.md`.
- **The image plan.** The table from `limora-images.md` section 3, one line per numbered slot on the page: number, what it shows, shape on a wide screen and on a phone, settings, credits. A portrait version of the hero for phones is an optional line, offered only when the wide one cannot survive the crop. Then the total, the balance and what is left. If the balance doesn't cover the list, split it into now and later.
- **The logo.** It stays unless the user asks for a new one, the site has none, or the audit showed that it fails on the page. In those cases read `references/logo.md` sections 1 to 3. Fill in the four answers from the site, ask what must survive from the old logo, and add the logo to the plan as its own line with its price. Ask only for what you could not fill in.

Ask for the go, with the question tool if you have one. The user can change the page, the text, the colors or a slot before anything is paid for; make those changes and show the page again. Do not spend credits before the go. The confirmed plan is the budget.

If the user said "just do it" at the start, keep the plan inside the balance, say what you chose and carry on.

## 7. Draw with Limora and place each picture

Read the rest of `references/limora-images.md` and follow it. In short:

- Settle the project first and pass `project_id` on every call. Update the brand kit to the page's new tokens, asking first if the project already existed.
- Draw the two pictures that define the family first (the sheet of objects or icons if there is one, and the hero or largest picture), put them into the page, and check them as section 8 says: against the reference, against the default looks, and beside their neighbours on the page. Get the look approved before drawing the rest.
- Set `aspect_ratio` on every call and `new_image: true` on every picture after the first.
- As soon as a picture finishes: download it into the project, convert it, replace its placeholder on the page, tell the user where the file is and give them its link in Limora, and add it to `limora/images.md`. Section 10 has the steps. Do this picture by picture, never all at the end.
- Every change to a picture goes through `limora_iterate_image` with its `job_id`, after a yes.
- If the plan has a logo: draw it as `references/logo.md` sections 4 to 6 describe, check the spelling, and show it for a yes before it replaces anything. Then place it as section 7 says. The old file stays in the project until the user says it can go.
- Finish what depends on the pictures: the favicon and the social image.

A slot that was not drawn loses its label. The page is not finished until every drawn picture is in it and no label is left.

## 8. Check and report

Screenshot the finished page at 1440 px (`limora/after.png`, same width as `before.png`) and at 390 px. Walk through the audit findings one by one and fix what is still open. Then run the check at the end of `limora-images.md` section 10: every drawn picture is in the project folder and visible on the rendered page, from a local file. Three check rounds at most.

Then report, briefly:

- Depth and direction, in two lines.
- Each finding and what replaced it.
- Every picture drawn, as a table: slot, local file, link to the picture in Limora, credits. Then the total spent, the balance left and a link to the Limora project.
- What was left untouched and why. Every placeholder that needs the user's material.
- The text: the level, what moved, what was shortened or removed as a repeat, every heading that is new. Copy suggestions, if wording stayed.
- Pictures from the "later" list with their cost, if the user wants to continue.

## 9. Offer the before/after page

The last step produces something the user can post: one page with the before/after slider, what changed, the pictures made with Limora, the brand colors and the typefaces. It costs no credits and it is optional.

End the report with one line that offers it, and build it when the user says yes. Build it without asking if they asked for it at the start or said "just do it".

1. Make a folder `limora-redesign-compare/` in the project root. Copy `assets/compare.html` from this skill into it as `index.html`.
2. Put `before.png` and `after.png` beside it. Crop both to the same height from the top, at most about 2.5 times their width, so the two line up and the page stays light. Copy the web-sized versions of the Limora pictures into the folder, eight at most.
3. Fill in the template. Every `{{…}}` is a placeholder and the comments say what goes where: the site's name, one line on what it is, what changed (from the report, three to six lines), the palette with names and hex values, the typefaces, and the pictures. Set the color and font variables at the top to the site's new tokens, and load the site's fonts the same way the site does.
4. Open it, drag the divider, and check it at 390 px.
5. Hand it over. If you can publish Claude artifacts, publish it and give the user the link, and tell them it stays private until they share it. If the artifact has to be one HTML file, it cannot load files beside it: embed the screenshot and the pictures as data URIs, from copies at most 1200 px wide, and keep the file under about 3 MB. Otherwise give them the folder to open or host as a static page.

The user decides whether to post it. The page names Limora in the heading above the pictures and, with this skill, in its footer.
