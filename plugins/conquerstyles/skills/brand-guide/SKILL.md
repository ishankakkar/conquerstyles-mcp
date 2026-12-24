---
name: brand-guide
description: Make a brand guide the user can share, a page that shows their saved style with its colours, type, logo use and examples in its own look. Use when asked for a brand guide, brand book, style guide or guidelines to send to a client, a team, a freelancer or a printer.
---

# Brand guide

A page that shows the style to people, in the style itself.

## When to use
- "Send my client the guide."
- A new person or company must work in the user's look.

For rules that AI tools read in a project, use `style-in-project-rules`.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first.
2. Look at it as the reader will: a clear name (`rename_style` if it still has a working title), readable text on every ground, both faces named. Fix values with `new_version` first; the guide shows what is saved.
3. Ask who it is for, and whether it may have a link that anyone can open.
4. `export_style` with `id`, `kind` guide and `share` false. No public link is made; the user opens `owner_guide` while signed in, or passes on the file behind `guide_zip`. Only after they agree to a link that anyone can open, call it again with `share` true: the link in the reply then shows the style with previews only, no code and no files.
5. Tell the user they can switch the link off or give it an end date on the style's page in the ConquerStyles app.
6. What the guide does not have, write as a short page of its own if the reader needs it: how the logo is used, the tone of the words, two or three real examples. Use only what the user told you.

Other way, without `export_style`: make the guide yourself as one HTML page from the values in `get_style`: the name and one line on the feel, each colour with its role, its value and what it is for, the type with real sample lines, corners and spacing, the logo on light and dark, and what to avoid. Build it in the style it describes. Print it to PDF for someone who wants a file.

## Self-check loop
1. Open the link signed out, as the reader will: it opens, and it shows nothing private.
2. Every value in the guide equals the one in `get_style`.
3. A stranger could answer from it: which colour is a button, which face is a heading, what must never be done.

## Tell the user
- The link or the file, and who can open it.
- How to switch the link off.
- What the guide leaves out, such as logo files or photographs.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
