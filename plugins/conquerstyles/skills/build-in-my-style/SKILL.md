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
2. Find what to build from. If the user keeps a collection (`collections`, `get_collection`), look there first and offer from it; to build the whole collection, follow `build-from-collection`. Otherwise `find` with `query` in plain words (for example "bold hero section"), plus `style_id` (or `client`) so kits come closest to the style first. Leave `kind` out: a section word (hero, navbar, footer, pricing, testimonial, cta, faq, features) searches signature heroes, components, templates and kits together. Send `kind` with `only_kind: true` only when the user asked for exactly one kind. Whole site: a kit. One section: any kind that holds it. If the reply has a `free_note`, or `account_status` says the account takes code from the free set only, send `free_only` true.
3. Show options, do not pick. `find` returns a varied shortlist with a preview for each, in no order of preference. Show the user three or four with their previews and one line each, and let them choose. Pick for them only when they asked you to, or when nobody is there to answer: then take the best fit from what is free or already theirs, and say why. If none suit, call `find` again for a fresh set (what they were shown before is left out), or change `mood` or `sector`.
4. Take it. `get` with the chosen `id` and `kind`. For another framework send `format` (react, vue, svelte). To see what a piece holds before taking it, send `manifest_only` true: that is a preview, costs nothing and brings no files.
5. Apply the style. `restyle` with the same `id` and `kind`, plus `style_id` (or `client`). It changes colours and faces only; structure, scripts and motion stay as made. Other way, without `restyle`: set the variables named in `token_map` (from `get`) to the values from `get_style`, role by role, in the piece's tokens stylesheet (the css file named `tokens` in its file list). A whole template keeps its own colours: change the values in its tokens file the same way.
6. Assemble. Keep the pieces verbatim and in page order. Replace only the `slots` (sample copy and images) with the user's real copy. Do not invent facts, prices or testimonials. Follow the kit's adaptation brief in `kit.json` and any on/off switches the style names (a switch that is off stays off).
   Go through the checklist in the style's `style_md` as well.
7. Limit big moments to one or two per page (a signature hero, a showpiece, a large motion). Everything else stays quiet.
8. Check (below).

Other way, when a piece or kit cannot be taken: choose another from the free set, or build the section yourself from the style's values in `get_style`, and name in your summary the piece the user wanted.

## Self-check loop
1. `check_page` with `html`, `css`, and `facts` (the copy the user gave you).
2. Fix every fail it lists, at the element it names. Change the page, not the check.
3. `check_page` again with `recheck_of` set to the earlier `check_id`. Repeat until clean. If it says there are no more rounds for now, stop there and list what is left.
4. For edits to an existing site, use `check_changes` with the new `html` and `css`, the old ones as `baseline_html` and `baseline_css`, and `style_id` to catch colours, faces and spacing that drift from the style. It opens no address: send the page's text.
The checks are advice. If a fail cannot be fixed, say so to the user in plain words.

## Tell the user
- What you built and which style it follows.
- What is left for them: real copy, images, anything you could not fill.
- Anything that took credits, or still fails a check, in one plain line each.
- When a page carries the ConquerStyles analytics tag: say so, and that you can take it out. Pages from `get` hold it when the account has a site there; `analytics` off leaves it out.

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
