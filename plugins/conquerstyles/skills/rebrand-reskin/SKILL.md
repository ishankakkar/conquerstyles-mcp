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
2. Catalogue pieces and kits: `get` with `id` and `kind` if you do not have the files yet, then `restyle` with the same `id` and `kind` and `style_id` (or `client`, or `style` roles, or exact `tokens` from the entry's `token_map`). Only colour and face values change. Other way, without `restyle`: set the variables named in `token_map` to the values from `get_style` yourself, role by role.
3. If the site has ConquerStyles analytics and `analytics_sites` is in your list, send its `site_id` with `restyle` so the change is noted on the site's timeline. Other way: leave it out; nothing else depends on it.
4. The user's own page or code: list every colour, face and radius it uses and map each to the style's tokens by role (ground, ink, accent, faces). Replace the values; leave layout, structure, scripts and animation untouched. If the project wants the tokens as a file, `export_style` with `id` and `kind` (tailwind, dtcg or design-md). Other way: write that file yourself from the values in `get_style`.
5. Logo: use the user's logo file if they have one. With none, `make_brand` gives a wordmark and icon. Never copy another company's logo or exact fonts unless the style was saved as the user's own brand.
6. Copy: replace words only where the user gives new ones. Keep every claim true.
7. Remove only the patterns the user names (for example an eyebrow label, an italic accent, a badge). Clean up nothing else.

## Self-check loop
1. `check_changes` with the new `html` and `css` (or `files`), the old version as `baseline_html` and `baseline_css` (or `baseline_files`), and `style_id`.
2. Fix each new problem and each drift item it lists (a value not in the style: use the nearest style value it names).
3. `check_changes` again with `baseline_id` set to the id of the last check. Repeat until there are no new problems and no open drift.
4. Compare with the old version: nothing should have moved, vanished or stopped animating.

## Tell the user
- What changed (colours, faces, logo, copy) and what stayed (layout, motion).
- Anything removed because they named it.
- What still needs them: a logo file, final copy, the right to use a font.

## Long replies
`get` and `restyle` send the files in one reply when they fit (`complete: true`). When `complete` is false no file has come yet: call the same tool again the same way, once for each line of `fetch_plan`, with `file` set to that line, and write each file at its path. A name ending `#2/3` is part 2 of 3 of one file: join the parts in order with nothing between them (decode base64 parts first). If a reply carries `next` with more files, fetch those too. This costs nothing more. `restyle` sends only the files the style changed: call `get` for the item first, then write the `restyle` files over them.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
