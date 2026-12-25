---
name: wordpress-theme
description: Use when the user wants their saved style as a WordPress block theme, wants a catalogue piece, hero or kit added to a WordPress site as block patterns, or wants a WordPress site to match everything else the AI made. Uses restyle and get with the wordpress format.
---

# WordPress theme

Two real paths exist. Choose by what the user has.

- A whole site look: a block theme zip.
- One section: block patterns added to the site's own theme as a plugin.

## Steps
1. Pick the style: `list_styles` (or the user's client name). If none exists, use the style-from-site-or-file skill first.
2. Choose what to build from: `find` with `query` and `style_id`; for a whole site add `kind` kit and `only_kind` true. Show the user three or four with their previews and let them choose.
3. Take it in the user's style: `restyle` with `id`, `kind`, `style_id` (or `client`), `format` wordpress and `wp_package` theme (default for a kit) or plugin (default for a section). Use `get` with `format` wordpress only when there is no style: its zip has the kit's own colours.
4. Put the zip together. It is usually too large for one reply and comes in parts: call again with `file` set to each line of `fetch_plan`, decode each base64 part and append its bytes in order into one file, then check that it opens as a zip. The zip is whole: nothing has to be fetched with `get` first.
5. Give the user the zip. Adding it to their site is their step, in their WordPress dashboard; switching the site to it is their decision.
6. Contact form: create the endpoint with `forms_create` and paste it into the form's data-endpoint (see the forms-analytics-abtests skill). Other way, without `forms`: use the form block or form plugin the site already has, in the theme's colours.

Other way, when the zip cannot be made or you cannot write files: the user can get the WordPress file of the same item in the ConquerStyles app. When the item cannot be taken at all, bring the style into the theme the site already has: put the colours, faces and radius from `get_style` into the theme's own JSON file, the one named theme at its top (palette, font families, corner radius), and build the pages from the site's own blocks.

## Self-check loop
1. Open the site at phone and desktop width.
2. Run `check_page` with the rendered HTML (and `css`), plus `facts` if copy was given.
3. Fix each failure in the theme files or the Site Editor, reload, run `check_page` again.
4. Then run the launch-check skill before going live.

## Tell the user
- Which zip (theme or plugin) was made and what it contains.
- Copy lives in patterns and the Site Editor, so they can edit words there.
- Anything not done, such as an item they did not agree to take.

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
