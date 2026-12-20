---
name: rebrand-reskin
description: Re-skin an existing site, page or kit with a different style. Use when asked to rebrand, restyle, re-theme, change colours or fonts, swap the logo, or make an existing page match a new look while keeping its layout and motion.
---

# Rebrand and re-skin

Keep the structure and the motion. Change colours, fonts, logo and copy. Strip only what the user names.

## When to use
- "Make this look like [brand, site or client]."
- An existing page, or a catalogue piece or kit, that needs another look.

## Steps
1. Get the target style. Saved: `list_styles` (or `client`), then `get_style`. New: `style-from-site-or-file` or `brand-kit` first.
2. Catalogue pieces and kits: `restyle` with `id`, `kind` and `style_id` (or `client`, or `style` roles, or exact `tokens` from the entry's `token_map`). Only colour and face values change. For a live site send `site_id` (from `analytics_sites`) so the restyle is noted on its timeline.
3. The user's own page or code: list every colour, face and radius it uses and map each to the style's tokens by role (ground, ink, accent, faces). Replace the values; leave layout, structure, scripts and animation untouched. If the project wants the tokens as a file, `export_style` with `id` and `kind` (tailwind, dtcg or design-md).
4. Logo: use the user's logo file if they have one. With none, `make_brand` gives a wordmark and icon. Never copy another company's logo or exact fonts unless the style was saved with `is_own_brand` true.
5. Copy: replace words only where the user gives new ones. Keep every claim true.
6. Remove only the patterns the user names (for example an eyebrow label, an italic accent, a badge). Clean up nothing else.

## Self-check loop
1. `check_changes` with the new `html` and `css` (or `files`), the old version as `baseline_html` and `baseline_css` (or `baseline_files`), and `style_id`.
2. Fix each new problem and each drift item it lists (a value not in the style's tokens: use the nearest token it names).
3. `check_changes` again with `baseline_id` set to the last `check_id`. Repeat until there are no new problems and no open drift.
4. Compare with the old version: nothing should have moved, vanished or stopped animating.

## Tell the user
- What changed (colours, faces, logo, copy) and what stayed (layout, motion).
- Anything removed because they named it.
- What still needs them: a logo file, final copy, a font licence.
