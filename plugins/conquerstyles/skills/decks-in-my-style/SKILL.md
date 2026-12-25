---
name: decks-in-my-style
description: "Make a presentation deck in the user's saved style: PowerPoint, Google Slides, Keynote, or HTML slides (reveal.js, Slidev). Use when asked for slides, a pitch deck, a talk, a proposal deck or a presentation that should match the brand."
---

# Decks in my style

One deck with the same colours, faces and spacing as the user's site and documents.

## When to use
- A new deck, or restyling an existing one.
- The user names a saved style or client, or wants a deck "like the website".

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first.
2. Pick the format with the user:
   - PowerPoint or Google Slides: `export_style` with `id` and `kind` office. Give the user the links to the PowerPoint template (`potx`) and the pitch deck (`pptx-deck`, which also imports into Google Slides): they open them while signed in to ConquerStyles and hand you the file. Without the file, take the tokens route.
   - Keynote: build the PowerPoint file and open it in Keynote (Keynote imports .pptx). There is no direct Keynote export.
   - HTML slides, whatever tool makes them: set the theme's CSS variables from the values in `get_style`, or from `export_style` with `id` and `kind` dtcg for the same values as a file.
   - Other way, the tokens route, for any tool: `get_style`, then use its colours, faces, sizes and spacing by role (ground, ink, accent, display face, body face). Build the file with whatever your setup has for making slides.
3. Plan the story first: one message per slide, a title that states it, then the content. Real numbers and copy from the user only; do not invent facts, prices or logos.
4. Build with the style: one ground colour, one accent, the display face for titles, the body face for text, the style's spacing scale. Large type: titles at least 40 pt, body at least 20 pt. One idea per slide, at most six lines.
5. When you have the template, keep its master slides; do not hand-colour each slide. Put the logo on the master. `make_brand` gives a wordmark and icon when none exists.
6. Charts and diagrams on slides: use `charts-and-diagrams`. Run `anti-slop` on the finished deck.

## Self-check loop
1. Every colour and face is in the style; contrast passes on every ground, including photo overlays.
2. No slide has more than one emphasis method, a default gradient, or emoji bullets.
3. Titles are the same size and position on every slide of the same kind.
4. Export a few slides as images and look at them, including the longest-text slide. Fix overflow and cut text.
5. If the deck is HTML slides, run `check_page` with `html`, `css` and `facts`, fix, and check again with `recheck_of`.

## Tell the user
- Which file they have and how to open it (PowerPoint, Google Slides import, Keynote).
- What is a placeholder: images, numbers, names.
- That the style lives in the master slides, so a new look is one change there.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
