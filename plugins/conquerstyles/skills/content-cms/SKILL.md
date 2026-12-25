---
name: content-cms
description: Edit the words, prices, lists, pictures, blog posts and what's-new entries of a site without touching its design. Use when the user asks to change copy, update a price or contact email, add a blog post or a note on what changed, or check a site's content file.
---

# Content edits

Change a site's words, never its design. The server never writes to the project: you save the result yourself.

## When to use
- "Change the price to 260", "set the contact email", "add a blog post about glazing", "add an entry on what's new".
- A site with its content in files, or a site whose words sit in its pages.

## Which way
Look in the project for the two files that a site with a content file has:
- A site made from a ConquerStyles kit starter (`content/content.json` and `content/model.json`).
- Both are there (some ConquerStyles templates, such as Proof & Pour, and sites exported earlier): follow "With a content file".
- They are not there, which is usual for a site made from a kit: say so and follow "In the pages themselves".

## With a content file
1. `content_model` with `model` (the site's own model file) and `content` (its current content file). It lists every field (key, label, type, length limit, current value), the collections, and any problems in the content file. Fix problems first.
2. `content_edit` with `content` (the whole current file), `model`, and either `request` in plain words or `edits` as a list of `{field, value}` using keys from `content_model`. Prefer `edits` when the key is known.
3. New post: `add_post` with `title` (and `summary`, `body` in Markdown, `date`). New entry in another collection: `add_entry` with `collection`, `title`, and `fields`, `body`, `date` if needed.
4. If the request fits more than one field, the reply gives candidates: take the one the user plainly meant and send `edits` with that key; if it is not plain, ask. Do not guess.
5. Write `edited_file` over the site's content file and each of `new_files` at its path, then commit. The host rebuilds.
6. If the site has ConquerStyles analytics and `analytics_sites` is in your list, send its `site_id` with `content_edit` so the edit is noted on its timeline. Other way: leave it out.

## In the pages themselves
1. Keep a copy of the page as it is.
2. Find every place the words appear: the page, its title and description, other pages, the footer, a data file. Change only the text; keep the markup, classes and scripts.
3. A new post or entry: copy the page or the entry that is most like it, and change its words, date and links. Add it to the list that shows them.
4. `check_changes` with the new `html` and the old page as `baseline_html` (and `css` with `baseline_css` if it changed). It must report nothing new.

## Self-check loop
1. With a content file: `content_model` again with `content` set to the new file. It must report no problems.
2. Read the `patch` (from and to), or your own list of changes: every change must be what the user asked, nothing else.
3. If a value was refused (length, price, one-line field), fix the value and run `content_edit` again.
4. If page markup also changed, run `check_changes` with the old page as `baseline_html`.

## Tell the user
- The exact changes in plain words (before and after).
- Which files to save and commit, and that the site rebuilds after that.
- Any draft post or entry that still has placeholder text to write.
- Keys, tokens and passwords do not go in content; the tool refuses them.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
