---
name: figma-framer-webflow
description: "Use when the user wants their saved style in Figma, Framer or Webflow: Figma variables and styles, Framer colour and text styles, or Webflow variables and utility classes. Also for a paste-in version of the style for Framer's AI. Uses export_style."
---

# Figma, Framer, Webflow

Each export is a file the user loads with that tool's own plugin or app. You cannot push into their Figma, Framer or Webflow account.

## Steps
1. Pick the style: `list_styles` (or the user's client name).
2. Export with `export_style`, `id` and `kind`:
   - Figma: `figma`. Tokens Studio JSON for variables and styles, light and dark, plus a roles map.
   - Framer: `framer`. Colour and text styles, light and dark, and a tokens code component, for the Framer plugin. For Framer's AI box use `kind` paste-in with `target` framer.
   - Webflow: `webflow`. Variables and utility classes for the Webflow Designer app.
3. Write the returned files to disk and tell the user which file goes where, using `references/import.md`.
4. To export a delivered plan's style instead of a saved Style, send `plan` instead of `id`.

## Self-check loop
1. Open the returned files and confirm every role has a value in light and dark.
2. Ask the user to import and compare one screen against the saved style; re-export to fix any mismatch.
3. If a page is built in the tool, export its HTML and run `check_page`; fix findings in the tool and check again.

## Tell the user
- Which file is for which tool and how to import it.
- What is not exported: only tokens, styles and the listed files, not layouts or components.
- One consistent style across the design tool, the site and the code.
