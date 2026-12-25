---
name: brand-kit
description: "Make a brand for someone who has none yet, or a fresh look for a new project or client: palette, type pairing and a wordmark made of type (no drawn symbol), saved as a style. Use when asked for a logo, brand colours, a brand identity, or when the user says they have no brand."
---

# Brand kit

Make a brand and save it as a style, so everything made next shares it.

## When to use
- No brand, no logo, no colours yet.
- A new client or project that needs its own look, apart from the user's other styles.

## Steps
1. Ask for the business name (up to 32 characters, as people say it) and, if known, what it is in plain words (for example a bike repair shop).
2. `make_brand` with `name`, `about` and `save` false, so nothing is kept yet. The reply lists directions (each named for a feel) and wordmark faces.
3. Tell the user the palette (light and dark), the type pairing and the wordmark in plain words, and offer the choices in the reply. To explore: `variants` (0 to 6 other wordmarks).
4. Tune with the arguments the tool has: `direction`, `face`, `treatment`, `layout`, `hue`, `warmth`, `contrast`, `mode`. Run `make_brand` again after each change, still with `save` false: every run without it saves one more style.
5. Keep the one they pick: run `make_brand` once more with the same choices and `save` left out. If nobody is there to pick, keep the direction that fits the business best and say how to change it. The reply gives `style_id`, the wordmark SVGs (light ground, dark ground, one colour), a square icon and a sheet with the brand in words. Save these into the project.
6. Name it: `rename_style` with `id` and `name`. Use the client's name for a client's brand.
7. Use it: `build-in-my-style` with that `style_id`. For other tools: `export_style` with `id` and `kind` (tailwind, dtcg, figma, framer, webflow or design-md). Other way, without `export_style`: write the values from `get_style` into the project's own theme file.
8. Share images and icons: draw them yourself in this style with the share-images-and-icons skill. Ignore any mention of another tool for them.

## Self-check loop
1. Read the contrast figures in the reply: every text pair must pass. If not, run `make_brand` again with a higher `contrast` (it runs from -1, softer, to 1, crisper), or the other `mode`.
2. Check the wordmark reads at small size and on both light and dark grounds.
3. If the name is long or has awkward letters, try another `face` or `layout`.
4. `get_style` with the new style's id as `id`, to confirm it saved.

## Tell the user
- The brand in plain words: feel, colours, type, wordmark.
- Which files they now have and where they were saved.
- That it is a starting point they can change with `new_version`, and that a trademark search is theirs to do before relying on the name.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
