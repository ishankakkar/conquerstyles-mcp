---
name: build-from-collection
description: Build a site, app screens or emails from a ConquerStyles collection the user has put together. Use when the user says "build from my collection", names a collection, or has saved pieces they want turned into pages. Uses build_from_collection.
---

# Build from my collection

The user has already chosen. Build what they picked, in the order the plan gives, and say plainly where something was left open.

## When to use
- The user names a collection or asks to build what they saved.
- A collection is there and the user wants a whole site, a set of app screens or a set of emails from it.

For one section, or when there is no collection, use `build-in-my-style`.

## Steps
1. `collections` lists them. If more than one could be meant, ask which. `get_collection` with `id` (its id or name) shows its purpose, style, base kit, the pieces in each slot and the user's own picks and notes. Read it before anything is taken.
2. Say what the collection has and what it lacks: the style, the base kit, slots with several candidates, slots with none. A new collection, its style and its base kit are set by the user in the ConquerStyles app. To add a piece they chose: `collection_add` with `collection_id`, `kind` (piece or kit) and the `id` that `find` gave. Never send `slug` here: the build would not see the piece. Adding takes no credits; building does. If the reply says it was not found, it cannot be in a collection: take the piece on its own with `get`, as the user chose it, and say so.
3. `build_from_collection` with `id` and `target` (html, react, vue, svelte or wordpress). Picks the user does not have yet are taken once and take credits; building again is free. Tell the user first, because a small build is taken without a question, and go on when they agree. If nobody answers, do not call it: build only from what is already theirs, by the "Other way" below. The reply is the build plan.
4. Read the plan before writing a file:
   - `pages` and `section_order` say what goes where.
   - Each section is `picked` (its code is there), `undecided` (a recommendation and other candidates), `all` (build each one) or `gap` (nothing chosen).
   - `site_wide_finish` is the button and card finish for every page. Apply it through the shared tokens, not section by section.
   - `rules_checklist` is what the finished pages must meet.
   - Where `code` says it was left out, make the call that `call` names: it brings the code and costs nothing.
   - The base kit comes as a file list. Fetch its files with `get`, `id` and `kind` kit, then `restyle` with the same `id` and `kind` and the collection's `style_id` when it has one, or the kit's sections stay in our colours beside the user's. For react, vue or svelte send the same `format` to both. For wordpress `restyle` alone is enough, with `format` wordpress: its zip is whole.
5. An undecided slot: show the user the recommendation and one or two others, and let them choose. If nobody answers, take the recommendation and say why.
6. A gap: use the base kit's own section when the plan says so. Otherwise look with `find` and offer two or three, or make a quiet section from the style's values.
7. Assemble the pages. Keep every piece as it is; replace only the sample words and pictures with the user's own. Do not invent facts, prices or testimonials. One or two big moments a page.
8. When the site is online and the user agrees, `post_collection_results` with `id` and the site's address records it on the collection.

Other way, when `build_from_collection` is missing or a pick cannot be taken: read the collection with `get_collection`, take the picks one by one with `get`, set the variables in each `token_map` to the values from `get_style`, and put them together in the same order. Fill the rest from the free set (`find` with `free_only` true).

With nobody there to agree, spend nothing: ask for each pick with `get` and `manifest_only` true first. A pick that is already the user's answers with its file list; take only those. Any other answers as a preview or locked: leave it, make that section yourself from the style's values, and name it in the summary.

## Self-check loop
1. Every pick of the user is on the page, and nothing replaced a pick without being said.
2. `check_page` with each page's `html`, `css` and `facts`. Fix every fail, then check again with `recheck_of`. If it says there are no more rounds for now, stop there and list what is left.
3. Go through `rules_checklist`.
4. Buttons and cards look the same on every page.

## Tell the user
- The pages you built and which pick went where.
- What you chose for them and why, and what they can swap in.
- The gaps, the words and pictures still missing, and what took credits.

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
