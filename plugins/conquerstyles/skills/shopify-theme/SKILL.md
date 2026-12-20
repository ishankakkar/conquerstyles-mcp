---
name: shopify-theme
description: Use when the user has a Shopify store and wants it to match their saved style, wants theme colours, fonts and settings set from a style, or asks for a Shopify theme. Says plainly what ConquerStyles delivers for Shopify and applies the style to the store theme.
---

# Shopify theme

State the limit first: the ConquerStyles MCP does not return a ready Shopify theme zip. It returns the style as tokens and files that you apply to the user's theme. Do not claim otherwise.

## Steps
1. Pick the style: `list_styles` (or the user's client name).
2. Get the style as files: `export_style` with `id`, `kind` offline and `platforms` true. Read what the platform packages hold before using them. If nothing for Shopify is inside, use `kind` dtcg or all for tokens.
3. Read the theme's settings in the user's theme folder: `config/settings_schema.json` (colour scheme group, font pickers, radius, spacing) and `config/settings_data.json`.
4. Map style roles onto those settings: ground, ink, accent and on-accent to colour scheme values; display and body faces to the font settings; radius and spacing to the shape and layout settings. Set values; add no hard-coded colours in Liquid.
5. A section beyond the theme, if the user wants it: `find` with `query` and `style_id`, then `get` with `id` and `kind`. The files are HTML, CSS and JS: convert to a theme section with a schema and keep copy in settings or blocks.
6. Hand the edited theme folder back to the user. Previewing and publishing it in their store is their step, done their usual way; publishing is always their decision.

## Self-check loop
1. Ask the user for a preview link of the theme; open home, collection, product and cart at phone and desktop width.
2. Run `check_page` with each page's HTML and CSS.
3. Fix every failure, reload, run it again until clean.
4. Then run the launch-check skill on the live URL.

## Tell the user
- What was set (colours, fonts, shape) and in which files.
- Which sections were converted by hand from catalogue files, and what to review in the theme editor.
- That previewing and publishing the theme is their step and their decision.
- One consistent style across the storefront and everything else the AI makes.
