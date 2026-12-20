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
   - PowerPoint or Google Slides: `export_style` with `id` and `kind` office. It returns download links for a PowerPoint template and a pitch deck that imports into Google Slides. It works for a style saved in a workspace; if the reply says it does not apply, use the tokens route below.
   - Keynote: build the PowerPoint file and open it in Keynote (Keynote imports .pptx). There is no direct Keynote export.
   - HTML slides (reveal.js, Slidev): `export_style` with `id` and `kind` design-md, or dtcg, and set the theme's CSS variables from the tokens.
   - Tokens route for any other tool: `get_style`, then use its colours, faces, sizes and spacing by role (ground, ink, accent, display face, body face). No tool exports a deck for these; do not invent one.
3. Plan the story first: one message per slide, a title that states it, then the content. Real numbers and copy from the user only; do not invent facts, prices or logos.
4. Build with the style: one ground colour, one accent, the display face for titles, the body face for text, the style's spacing scale. Large type: titles at least 40 pt, body at least 20 pt. One idea per slide, at most six lines.
5. Keep the template's master slides; do not hand-colour each slide. Put the logo on the master. `make_brand` gives a wordmark and icon when none exists.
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
