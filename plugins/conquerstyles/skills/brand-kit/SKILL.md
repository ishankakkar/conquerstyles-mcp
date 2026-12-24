---
name: brand-kit
description: "Make a brand for someone who has none yet, or a fresh look for a new project or client: palette, type pairing and a wordmark, saved as a style. Use when asked for a logo, brand colours, a brand identity, or when the user says they have no brand."
---

# Brand kit

Make a brand and save it as a style, so everything made next shares it.

## When to use
- No brand, no logo, no colours yet.
- A new client or project that needs its own look, apart from the user's other styles.

## Steps
1. Ask for the business name (up to 32 characters, as people say it) and, if known, what it is in plain words (for example a bike repair shop).
2. `make_brand` with `name` and `about`. The reply lists directions (each named for a feel) and wordmark faces.
3. Tell the user the palette (light and dark), the type pairing and the wordmark in plain words, and offer the choices in the reply. To explore: `variants` (0 to 6 other wordmarks) and `save: false` to preview without saving.
4. Tune with the arguments the tool has: `direction`, `face`, `treatment`, `layout`, `hue`, `warmth`, `contrast`, `mode`. Run `make_brand` again after each change.
5. Keep the one they pick (`save` true, the default). The reply gives `style_id`, the wordmark SVGs (light ground, dark ground, one colour), a square icon and BRAND.md. Save these into the project.
6. Name it: `rename_style` with `id` and `name`. Use the client's name for a client's brand.
7. Use it: `build-in-my-style` with that `style_id`. For other tools: `export_style` with `id` and `kind` (tailwind, dtcg, figma, framer, webflow or design-md).

## Self-check loop
1. Read the contrast figures in the reply: every text pair must pass. If not, run `make_brand` again with higher `contrast`, or the other `mode`.
2. Check the wordmark reads at small size and on both light and dark grounds.
3. If the name is long or has awkward letters, try another `face` or `layout`.
4. `get_style` with the `style_id` to confirm it saved.

## Tell the user
- The brand in plain words: feel, colours, type, wordmark.
- Which files they now have and where they were saved.
- That it is a starting point they can change with `new_version`, and that a trademark search is theirs to do before relying on the name.
