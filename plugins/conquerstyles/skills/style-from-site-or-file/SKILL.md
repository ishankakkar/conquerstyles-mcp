---
name: style-from-site-or-file
description: Make a saved ConquerStyles style from a site or app's own code, or from a look the user shows you (a website, screenshots, a brand book, a brochure, a deck). Use when the user has a codebase, gives an address or a file and wants everything made to look like it, or asks to save a look.
---

# Style from code, a site or a file

Turn an existing look into a saved style, so everything the AI makes next shares it.

## When to use
- A site or app whose code you can read: the best source, because the values are exact.
- A site you only have the address of.
- A brand book, brochure, deck, document or one to three pictures (screenshots, a poster, a photo).

## Steps
First settle whose look it is. Ask once if unclear: is this the user's own (or their client's) look to keep exactly, or a look to follow? Send the answer as `is_own_brand` in every call below: true keeps the exact values, false follows the look without copying brand assets or exact fonts. Always send it, because the tools do not share one default.

From code:
1. Find the files that set colours, fonts and corners: the main stylesheet (CSS variables, a Tailwind theme block), the Tailwind theme file, a component library's theme file (MUI, Chakra, Mantine, shadcn/ui), the file that loads the fonts. Never send files that hold keys, passwords or customer data.
2. `style_from_code` with `files` (a list of path and text), `name`, `is_own_brand`, and `save` false. Nothing is saved yet; the reply says which name in the code each role was read from, and what it could not tell.
3. Compare `read_as` with how the site looks: page background, text, the button colour, headings, body text. If a role is wrong, send `roles` with the right name or value, for example accent set to the name of the brand colour in the code.
4. Call it again without `save` to keep the style.

From an address, when the code is not at hand:
1. If you can read the page's stylesheet, save its text and follow "From code".
2. If your list has a ConquerStyles tool that reads the design of a site from its address, you can use it instead. Follow its description, and when the read is finished send its id as `crawl_id` to `style_from_site` with `name` and `is_own_brand`.
3. Other way: open the page, or ask the user for one to three screenshots (the first screen, a middle section, the footer), and follow "By eye".

From a file or pictures:
1. If `style_from_file` is in your list and not switched off, send `file` (base64) with `filename`, or one to three pictures as `files`, with `name` and `is_own_brand`. It saves the style.
2. Other way: look at the pages or pictures yourself and follow "By eye".

By eye, which always works:
1. Note the page background, the cards, the text, the softer text, the lines, the button colour and the text on it, the corner radius, and the two typefaces (headings and body). Take each colour from the picture itself if you can measure it.
2. Write them as a short stylesheet: one `:root` block with variables named background, card, foreground, muted-foreground, border, primary, primary-foreground, radius, font-display and font-body.
3. Send that text to `style_from_code` as one file, for example `look.css`, with `name`, `is_own_brand` and `save` false. Check `read_as`, then call again without `save`.
4. Tell the user the values were read by eye.

Afterwards:
1. The reply gives `style_id`. Tell the user the main colours and faces in plain words.
2. Rename: `rename_style` with `id` and `name`. Change values: `new_version` with `id` and `changes` (the earlier version is kept).
3. Use `save_style` only for a style object you edited by hand; the tools above already save.

## Self-check loop
1. `get_style` with the style's id as `id`. Confirm ground, ink, accent and faces look sensible: readable text on every ground, a real accent.
2. If something is off, `new_version` with the fix, then `get_style` again. Repeat until it reads right.
3. If the source was thin (one screenshot, a file with few colours), ask for the code or more screenshots instead of guessing. If nobody answers, keep what you could read and say what you guessed.
4. Prove it: `find` with `style_id`; kits should come back closest to the style first. To show the user, build one section with `build-in-my-style`.

## Tell the user
- The style's name and what it holds (colours, type, shape) in plain words.
- Whether it follows the look or keeps the exact brand values, and why.
- That every later page or file can use it: say "use my style".
- Anything the source did not say, such as a dark mode or a second face.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
