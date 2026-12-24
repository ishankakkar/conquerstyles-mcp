---
name: anti-slop
description: Strip generic AI design tells from anything the AI made, in the user's saved style. Use when output looks samey or templated, when asked to make it less "AI", to polish a draft before showing it, or as the last check on any page, deck, document, post, email or chart.
---

# Anti-slop

Remove the marks that make AI work look generic, and keep the saved style's own choices. Run it on your own draft before the user sees it.

## When to use
- Before showing any finished work: page, deck, document, social post, email, chart, image.
- The user says it looks generic, templated, "AI-made" or flat.

## Steps
1. Read the style: `list_styles` (or `client`), then `get_style`. Read its `avoid` list and the checklist in `style_md`. If the user has said they want or do not want eyebrow labels, italic accents or pill badges, keep to that.
2. Go through the self-check below on the draft. List each hit with where it is.
3. Fix each hit with the style's own values (its colours, faces, spacing, radius), not a new invention. Change only what the list names.
4. For a web page, run `check_page` with `html`, `css` and `facts`; for a change to an existing site, `check_changes` with the new `html` and `css`, the old page as `baseline_html` and `baseline_css`, and `style_id`. For a generated picture, compare it by eye with the style's colours; use `check_image` (one picture a call, as `b64`, with `style_id`) only when the style itself was made from a picture.
5. Run the list again on the fixed draft.

## Self-check loop
Answer each question about the draft. Any "yes" is a fail to fix.
1. More than one emphasis method in use (colour, italic, underline, highlight, bold all on headings)? Keep the one the style uses.
2. Default purple or blue gradient, glowing blob, mesh orb or glass card where the style has none?
3. Emoji as bullets, icons in circles above every card, or a row of three identical cards as the only layout?
4. A tell used past its budget: eyebrow label on every section, pill badge on every hero, the same layout pattern more than once on a page?
5. Filler copy: "Unlock", "Elevate", "Seamless", "Revolutionize", "all-in-one", invented numbers, invented testimonials, lorem ipsum?
6. Colours or fonts that are not in the style's tokens? Pure black on pure white, or grey text that fails contrast?
7. Everything the same size and weight, with no clear first thing to read?
8. More than one or two big moments (large motion, showpiece, full-bleed effect) on a page?
9. Stock-looking images where the user gave real ones, or text baked into an image?
If the style's own rules say otherwise on any point, the style wins.

## Tell the user
- What you changed, in one plain line per fix.
- What you left because the style asks for it.
- Anything still failing a check that you could not fix.
