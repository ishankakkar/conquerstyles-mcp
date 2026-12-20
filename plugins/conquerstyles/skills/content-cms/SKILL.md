---
name: content-cms
description: Edit the words, prices, lists, pictures, blog posts and changelog entries of a ConquerStyles kit site without touching its design. Use when the user asks to change copy, update a price or contact email, add a blog post or changelog entry, or check a site's content file.
---

# Content edits

Change a site's content file, never its design. The server never writes to the repository: you save the result yourself.

## When to use
- A site made from a ConquerStyles kit starter (`content/content.json` and `content/model.json`).
- "Change the price to 260", "set the contact email", "add a blog post about glazing", "add a changelog entry".

## Steps
1. Find the model. Kit site: the kit id (from `find`, for example melt). Delivered site: its own `content/model.json`.
2. `content_model` with `kit` or `model`, and `content` (the current `content/content.json`). It lists every field (key, label, type, length limit, current value), the collections, and any problems in the content file. Fix problems first.
3. `content_edit` with `content` (the whole current file), `kit` or `model`, and either `request` in plain words or `edits` as a list of `{field, value}` using keys from `content_model`. Prefer `edits` when the key is known.
4. New post: `add_post` with `title` (and `summary`, `body` in Markdown, `date`). New entry in another collection: `add_entry` with `collection`, `title`, and `fields`, `body`, `date` if needed.
5. If the request fits more than one field, the reply gives candidates: pick one and send `edits` with that key. Do not guess.
6. Write `edited_file` over `content/content.json` and each of `new_files` at its path, then commit. The host rebuilds.
7. On a live site with analytics, send `site_id` (from `analytics_sites`) so the edit is noted on its timeline.

## Self-check loop
1. `content_model` again with `content` set to the new file. It must report no problems.
2. Read the `patch` (from and to): every change must be what the user asked, nothing else.
3. If a value was refused (length, price, one-line field), fix the value and run `content_edit` again.
4. If page markup also changed, run `check_changes` with `baseline_id` from before.

## Tell the user
- The exact changes in plain words (before and after).
- Which files to save and commit, and that the site rebuilds after that.
- Any draft post or entry that still has placeholder text to write.
- Keys, tokens and passwords do not go in content; the tool refuses them.
