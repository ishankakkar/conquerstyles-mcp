---
name: docs-and-pdf
description: Make documents, reports, proposals, one-pagers, invoices and PDFs in the user's saved style. Use when asked for a Word document, a PDF, a report, a brochure, a one-pager or print material that should match the brand.
---

# Docs and PDF

Documents that look like the same company as the site: same colours, faces and spacing, set for reading and print.

## When to use
- A report, proposal, one-pager, invoice, handout or brochure.
- A Word file, or a PDF made from HTML.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first.
2. Pick the route:
   - Word: `export_style` with `id` and `kind` office. Give the user the links to what fits the job: the Word template (`dotx`), or a ready letterhead (`docx-letterhead`), invoice (`docx-invoice`), proposal (`docx-proposal`) or report (`docx-report`): they open them while signed in to ConquerStyles and hand you the file. Without the file, take the tokens route. Use the file's own styles (Title, Heading 1 to 3, Body, Caption, Table); do not format by hand.
   - PDF: write the document as HTML with print CSS (page size and margins, page numbers, no break inside a table row, a heading never last on a page), take the style's values from `get_style`, and print it to PDF.
   - Other way, the tokens route, for any tool (Word without the template, Google Docs, Pages): `get_style`, then map its roles to the tool's own styles.
3. Structure first: a title, a short summary at the top, headings that say what the section decides, then detail. A one-pager has one message and one action.
4. Set type for reading: body 10 to 12 pt, line length 60 to 80 characters, one display face for headings and one body face, a clear step between heading levels. Tables with a header row, right-aligned numbers, and a caption.
5. Use real copy, figures and names from the user. Do not invent facts, prices, dates or signatures. Invoices and proposals: leave a visible placeholder for anything you were not given.
6. Logo at the top of the first page and, small, in the footer. Charts and diagrams: `charts-and-diagrams`. Run `anti-slop` on the finished document.

## Self-check loop
1. Every colour and face is in the style; body text passes contrast on white and on any tinted box.
2. Export the file, open page one and the longest page as images, and look. Fix a heading alone at the foot of a page, split tables and overflow.
3. Totals, dates and names match the facts the user gave.
4. Fonts are embedded in the PDF; the file keeps its look in another viewer.
5. If the document is HTML, run `check_page` with `html`, `css` and `facts`, fix, and check again with `recheck_of`.

## Tell the user
- Which files they have and how to edit them.
- What is a placeholder.
- That the fonts need to be on the computer that edits the Word file.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
