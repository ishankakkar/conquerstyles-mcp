---
name: style-from-site-or-file
description: Make a saved ConquerStyles style from a website or a file. Use when the user gives a URL, brand book, brochure, deck, DOCX, PPTX, HTML export or screenshots and wants everything made to look like it, or asks to save a look.
---

# Style from a site or file

Turn an existing look into a saved style, so everything the AI makes next shares it.

## When to use
- A site address to take the look from.
- A PDF, DOCX, PPTX, HTML export (zip or .html) or 1 to 3 images (screenshots, a poster, a photo).

## Steps
Ask once if unclear: is this the user's own (or their client's) look to keep exactly, or a look to follow? That sets `is_own_brand`.

From a site:
1. `crawl_design` with `url` (starts with https://), and `max_pages` if the user wants fewer. It returns an id.
2. `crawl_status` with `id` until it is done.
3. `style_from_site` with `crawl_id`, `name` and `is_own_brand`. `false` (the default) follows the look without copying brand assets or exact fonts; `true` keeps the exact values.

From a file:
1. `style_from_file` with `file` (base64) and `filename`, or `files` (1 to 3 base64 images). Add `name` and `is_own_brand`.

Then:
2. The reply gives `style_id` and a `spec` (a compact style reference). Tell the user the main colours and faces in plain words.
3. Rename: `rename_style` with `id` and `name`. Change values: `new_version` with `id` and `changes` (the earlier version is kept).
4. Use `save_style` only for a Style object you edited by hand; the two tools above already save.

## Self-check loop
1. `get_style` with the `style_id`. Confirm ground, ink, accent and faces look sensible: readable text on every ground, a real accent.
2. If something is off, `new_version` with the fix, then `get_style` again. Repeat until it reads right.
3. If the crawl was thin (few pages, blocked), run `crawl_design` again with a larger `max_pages`, or ask for a file instead.
4. Prove it: `find` with `style_id`; kits should come back closest to the style first. To show the user, build one section with `build-in-my-style`.

## Tell the user
- The style's name and what it holds (colours, type, shape) in plain words.
- Whether it follows the look or keeps the exact brand values, and why.
- That every later page or file can use it: say "use my style".
- If the site could not be read fully, what was missing.
