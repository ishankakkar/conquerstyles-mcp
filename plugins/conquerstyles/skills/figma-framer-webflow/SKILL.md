---
name: figma-framer-webflow
description: "Use when the user wants their saved style in Figma, Framer or Webflow: Figma variables and styles, Framer colour and text styles, or Webflow variables and utility classes. Also for a paste-in version of the style for Framer's AI. Uses export_style."
---

# Figma, Framer, Webflow

You make the files or the text; the user brings them into the tool. You cannot push into their Figma, Framer or Webflow account.

## Steps
1. Pick the style: `list_styles` (or the user's client name).
2. Export with `export_style`, `id` and `kind`:
   - Figma: `kind` figma. A Tokens Studio file with the variables and styles, light and dark, and a map of which value fills which role. Read `notes` in the reply and tell the user if the dark colours were worked out.
   - Framer: `kind` paste-in with `target` framer, a text for Framer's AI box. `kind` framer gives the colour and text styles and a small code component, for reference.
   - Webflow: `kind` webflow. The variables and utility classes, for reference.
3. Write the returned files to disk and tell the user which file goes where, using `references/import.md`.

Other way, without `export_style`: take the values from `get_style` and give the user one table: role, light value, dark value, headings face, body face, radius. They enter it by hand as Figma variables, Framer styles or Webflow Variables, with the steps of the same reference file.

## Self-check loop
1. Open the returned files and confirm every role has a value, in light and in dark where the style has both.
2. Ask the user to compare one screen in the tool with the saved style; export again to fix any mismatch.
3. If a page is built in the tool, export its HTML and run `check_page`; fix findings in the tool and check again.

## Tell the user
- Which file or text is for which tool and how to bring it in.
- What is not exported: only tokens, styles and the listed files, not layouts or components.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
