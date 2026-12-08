# The audit

What to look for on an existing site. Judge the rendered page at 1440 px and at 390 px, then confirm each finding in the code.

A finding is something that hurts this site: it is generic, it is inconsistent, it is broken, or it works against the page's job. A choice the brand made on purpose is not a finding, even when it appears in a list below.

## Contents

1. How to report
2. Type
3. Color and surfaces
4. Layout and hierarchy
5. Components
6. Pictures and icons
7. Motion and states
8. Copy
9. Code and accessibility
10. What is missing
11. Fix order

## 1. How to report

- Give the 10 to 15 findings that matter most, not every nit. Order them by what a visitor notices first.
- One line each: **what** it is, **where** it sits (section and file or selector), and the **fix** in a few words.
- Mark each finding as *default* (borrowed or generic), *inconsistent*, *broken* or *off-job*.
- Then list what is good and stays. A redesign that cannot name what already works will destroy it.
- Then the image slots (see `limora-images.md` section 1): every picture on the page with a verdict: **keep** (it shows something real), **replace** (stock, generic, a gradient or a placeholder), **add** (a place where a picture would do a job that nothing does now), or **needs the user's material** (people, product, proof). Say in one line which kind of picture this page gets: scenes, or objects and icons beside the photos it keeps.

## 2. Type

- The face is whatever the framework or browser ships with, and nothing about it relates to the subject.
- More than two families, or two that are nearly alike.
- Only regular and bold are in use; hierarchy relies on size alone.
- Sizes off any scale (19 px here, 22 px there), with line heights set independently.
- Headlines without presence: too small, too loose, default tracking at large sizes.
- Body lines longer than about 75 characters or shorter than 45.
- Uppercase tracked labels above every heading; Title Case on headings and buttons.
- A single word left alone on the last line of a heading; numbers in tables that don't line up.
- Text contrast below 4.5:1, most often muted grey on a tinted surface.

## 3. Color and surfaces

- Colors unrelated to the subject or the brand, most often purple-to-blue gradients, glows or blurred blobs.
- More than one accent competing for attention, or an accent used for decoration as well as actions.
- Warm and cool greys mixed; pure grey beside a tinted page.
- Gradient backgrounds standing in for a picture or an idea.
- Shadows in plain low-opacity black, in several strengths, implying several light sources.
- A dark section in the middle of a light page (or the reverse) with no reason in the content.
- Card on card on card: border, shadow and white fill everywhere, so nothing is elevated.

## 4. Layout and hierarchy

- No clear first thing on the first screen: headline, picture and three buttons at the same weight.
- Every section the same pattern, height and rhythm; everything centered.
- Three equal cards as the answer to every list.
- No max-width container, or text running the full width of a wide screen.
- Spacing invented per element; neighbouring sections with unrelated gaps.
- Siblings misaligned: card buttons at different heights, pricing lists starting at different lines.
- Radii chosen by feel; a nested shape with the same radius as its parent.
- `height: 100vh` sections that jump on mobile browsers; fixed pixel widths; sideways scroll at 390 px.
- Numbered markers, dividers or labels that carry no information.

## 5. Components

- Two buttons side by side at equal weight, or more than one primary action on the first screen.
- Navigation with no marker for the current page; a mobile menu that is a cramped dropdown.
- Pricing columns where the recommended tier is marked by height or a ribbon only.
- A footer of four link columns for a site with six pages.
- Testimonials in a carousel with dots that nobody will click.
- Badges, pills and tags on things that are not new, live or categorised.

## 6. Pictures and icons

- A hero made of a gradient, a glow, an abstract shape or a stock photo that could sit on any site.
- Stock photography of people in meetings; the same face used for two people.
- Icons from the default library, with clichéd metaphors or mixed stroke weights; emoji used as icons.
- Image areas filled with a placeholder, a grey box or a colored block.
- Pictures in mixed styles (a 3D render beside a line drawing beside a photo) with no system.
- A drawn or generated picture where a visitor expects the real thing (the food, the room, the product, the people).
- A weak photo of something real. The verdict is keep and frame better, or needs the user's material. Never replace.
- Oversized files, missing `width` and `height`, missing or meaningless alt text.
- One large file served to every screen; a picture whose subject is cut off or shrunk to a strip at 390 px; a headline that sits on the picture and cannot be read on a phone.
- No favicon, no social sharing image.

## 7. Motion and states

- Every section fades or slides in on scroll; every card lifts on hover.
- Default easing, durations under 200 ms, animation of `top`, `left`, `width` or `height`.
- Animation driven by a scroll listener; no handling of reduced motion.
- No hover, pressed or focus states; focus outline removed.
- Spinners where the layout is known; blank panels for empty; `alert()` for errors.
- Links and buttons that go nowhere.

## 8. Copy

- A headline that could sit on any product. Vague verbs: streamline, optimise, empower.
- Filler words: revolutionize, supercharge, seamless, effortless, cutting edge, next level, unlock, world class.
- Features listed with no outcome for the reader.
- Buttons that say "Submit", "Learn more" or "Get started" without saying what happens.
- Proof far from the claim it supports, or proof that looks invented: round numbers, generic names, placeholder logos. Never fix this by inventing better proof. Flag it and ask the user for the real thing.
- Placeholder text left in place.

How the text is laid out is a finding even when no word may change (`design-craft.md` section 7, "Text that already exists"):

- A wall of text: one paragraph of more than about 60 words, or one that covers several topics.
- Facts buried in prose: opening hours, address, phone, prices.
- The same fact twice on one screen.
- Headings, tiles or pictures that name a topic and have no text, while the sentences about that topic stand somewhere else.
- The sentence that says what this is sits in the middle of a paragraph.

## 9. Code and accessibility

- Everything is a `div`; no landmarks; headings out of order or several `h1`.
- Inline styles mixed with classes; arbitrary one-off values; `z-index: 9999`.
- Missing form labels; errors only as color; no skip link.
- Missing `<title>`, description or sharing tags.
- Dead code, commented-out blocks, unused imports, imports of packages the project doesn't have.

## 10. What is missing

Things a finished site has that generated sites often forget: links to the privacy policy and legal notice, a 404 page with a way back, form validation, a favicon, a social image, a marker for the current page, real empty and error states.

## 11. Fix order

Largest visible gain for the least risk first. Check the rendered page after each step.

1. **Tokens:** define color, type, spacing and radius once, and point existing styles at them.
2. **Type:** faces, scale, weights, line length.
3. **Color and surfaces:** palette, one accent, gradients and stray shadows out.
4. **Picture slots:** every slot that gets a new picture becomes a labelled placeholder (`limora-images.md` section 2), borrowed icons out. The pictures themselves are drawn and placed after the user's go on the rebuilt page.
5. **Text and layout:** arrange the text at the level the user chose and write `limora/copy.md`. Then container, spacing rhythm, alignment, the sections whose pattern changes or that are new.
6. **Components and states:** buttons, navigation, cards, hover, pressed, focus, loading, empty, error.
7. **Motion:** remove the scattered effects, add the one moment that earns its place.
8. **Copy:** new wording only where the user agreed to it; otherwise list suggestions in the report.
9. **Finish:** meta tags, favicon, social image, alt texts, the 390 px check.
