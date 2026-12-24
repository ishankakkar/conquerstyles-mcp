---
name: shopify-theme
description: Use when the user has a Shopify store and wants it to match their saved style, wants theme colours, fonts and settings set from a style, or asks for a Shopify theme. Says plainly what ConquerStyles delivers for Shopify and applies the style to the store theme.
---

# Shopify theme

State the limit first: the ConquerStyles MCP does not return a ready Shopify theme zip. It returns the style as tokens and files that you apply to the user's theme. Do not claim otherwise.

## Steps
1. Pick the style: `list_styles` (or the user's client name).
2. Get the style as files: `export_style` with `id` and `kind` dtcg (the design tokens). Nothing in it is made for Shopify; you map the values in step 4. Other way, without `export_style`: take the same values from `get_style`.
3. Read the theme's settings in the user's theme folder: `config/settings_schema.json` (colour scheme group, font pickers, radius, spacing) and `config/settings_data.json`.
4. Map style roles onto those settings: ground, ink, accent and on-accent to colour scheme values; display and body faces to the font settings; radius and spacing to the shape and layout settings. Set values; add no hard-coded colours in Liquid.
5. A section beyond the theme, if the user wants it: `find` with `query` and `style_id`, show three or four with their previews, then `get` and `restyle` the chosen one with `id`, `kind` and `style_id`, or it arrives in our colours. The files are HTML, CSS and JS: convert to a theme section with a schema and keep copy in settings or blocks. Other way, when it cannot be taken: use the theme's own section for the job and set its settings to the style.
6. Hand the edited theme folder back to the user. Previewing and publishing it in their store is their step, done their usual way; publishing is always their decision.

## Self-check loop
1. Ask the user for a preview link of the theme; open home, collection, product and cart at phone and desktop width.
2. Run `check_page` with each page's HTML and CSS.
3. Fix every failure, reload, run it again until clean.
4. Then run the launch-check skill on the live store.

## Tell the user
- What was set (colours, fonts, shape) and in which files.
- Which sections were converted by hand from catalogue files, and what to review in the theme editor.
- That previewing and publishing the theme is their step and their decision.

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
