---
name: style-in-project-rules
description: Write the user's saved style into a project as rules, so every AI coding tool that works there keeps to it. Use when asked to "make my AI always use my style", add design rules or a DESIGN.md to a repository, or give the style to Cursor, Copilot, Codex, Cline, Windsurf, Gemini, v0, Lovable, Bolt or another builder.
---

# My style in my project's rules

After this, any AI that opens the project reads the style first, without being told.

## When to use
- A repository where AI tools write the interface.
- An AI builder with a box for project instructions.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first.
2. Choose the form with the user:
   - A repository: `export_style` with `id` and `kind` agent-pack. Send `target` when they use one tool (claude, codex, cursor, cline, copilot, windsurf or gemini); leave it out for all of them. It holds the rules in the form each tool reads, the style with its tokens, and a checklist.
   - One file only: `kind` design-md. It is a single DESIGN.md that any tool can be pointed to.
   - An AI builder: `kind` paste-in with `target` (v0, lovable, bolt, figma-make, stitch, framer, replit, cursor, windsurf, copilot, aider, continue, cody or chat). It is a text cut to the size of that tool's instruction box.
3. A long reply comes as a list of files (`complete` false): call again the same way with `file` set to each line of `fetch_plan`, and join a file that comes in parts in order, with nothing between them.
4. Show the user the list of files before you write them, and say which tool reads which. Leave out the files of tools they do not use, and automatic checks they do not want.
5. Write each file at its path. Never overwrite a file the project already has. If one is there, add the style's part under its own heading, below what is there, or put the new file beside it and say so.
6. If a rule in the project says something else about looks, show the user both and let them choose. If nobody answers, leave the project's rule as it is and name the difference in your summary.

Other way, without `export_style`: write one DESIGN.md yourself from `get_style`: the colour of each role in light and dark with what it is for, the faces and sizes, the radius and spacing, the `avoid` list, and the checklist from `style_md`. Then add one line to the project's own rules file that says to read it before any interface work.

## Self-check loop
1. Open the rules file as a new tool would: from that file alone it is clear which colours, faces and radius to use and where the values are.
2. Every value in the files equals the one in `get_style`.
3. Build one small thing from the rules only, such as a button row and a card, and compare it with the style. Fix the rules, not the example, if it drifts.
4. The project's earlier rules are all still there.

## Tell the user
- Which files were added or extended, and which tool reads each.
- That a change to the style needs a fresh export: the files do not update themselves.
- Which files they can delete if they stop using a tool.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and give https://conquerstyles.com/pricing/ if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
