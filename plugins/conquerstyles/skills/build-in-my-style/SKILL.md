---
name: build-in-my-style
description: Build a web page or site in the user's ConquerStyles style. Use when asked to make, design or build a landing page, section, hero, pricing page, app screen or whole site, or when a page needs to match a saved style.
---

# Build in my style

Use finished pieces and kits from ConquerStyles as they are, with the style's tokens. Do not redesign them from scratch.

## When to use
- A new page, section or site, or an app screen (sign in, empty, loading, error).
- The user names a saved style or a client, or wants "the same look" as before.

## Steps
1. Pick the style. `list_styles` (add `client` for a client's style). No style yet: use `style-from-site-or-file` or `brand-kit` first. Read it with `get_style` (`id` or `client`).
2. Find what to build from. `find` with `query` in plain words, plus `style_id` (or `client`) so kits come closest to the style first. Narrow with `kind` (piece, signature, composition, kit), `sector`, `mood`, `motion`. Whole site: a kit. One section: a piece.
3. Fetch the files. `get` with `id` and `kind` from `find`. A large package comes as a manifest: fetch each file with `file`, or use `manifest_only`. For another framework send `format` (react, vue, svelte, wordpress).
4. If `get` says the entry is locked or costs credits, tell the user the cost and send `confirm: true` only after they agree.
5. Apply the style. `restyle` with the same `id` and `kind`, plus `style_id` (or `client`). It changes colours and faces only; structure, scripts and motion stay as made. If you set `tokens` yourself, use the names in the `token_map` from `get`.
6. Assemble. Keep the pieces verbatim and in page order. Replace only the `slots` (sample copy and images) with the user's real copy. Do not invent facts, prices or testimonials. Follow the kit's adaptation brief in `kit.json` and any on/off switches the style names (a switch that is off stays off).
7. Limit big moments to one or two per page (a signature hero, a showpiece, a large motion). Everything else stays quiet.
8. Check (below).

## Self-check loop
1. `check_page` with `html`, `css`, and `facts` (the copy the user gave you).
2. Fix every fail it lists, at the element it names. Change the page, not the check.
3. `check_page` again with `recheck_of` set to the earlier `check_id`. Repeat until clean.
4. For edits to an existing site, use `check_changes` with `baseline_id`, and `style_id` to catch colours, faces and spacing that drift from the style.
The checks are advice. If a fail cannot be fixed, say so to the user in plain words.

## Tell the user
- What you built and which style it follows.
- What is left for them: real copy, images, anything you could not fill.
- Anything that cost credits, or still fails a check, in one plain line each.
