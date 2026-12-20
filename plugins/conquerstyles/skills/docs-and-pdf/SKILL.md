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
   - Word: `export_style` with `id` and `kind` office. It returns download links for Word templates and starters (.dotx and .docx). Use the template's styles (Title, Heading 1 to 3, Body, Caption, Table); do not format by hand. It needs a style saved in a workspace; if the reply says it does not apply, use the tokens route.
   - PDF: write the document as HTML with print CSS (page size and margins, page numbers, no break inside a table row, a heading never last on a page), take the style's tokens from `export_style` with `kind` dtcg or design-md, and print it to PDF.
   - Tokens route for any other tool (Google Docs, Pages): `get_style`, then map roles to the tool's styles. No tool exports those; do not invent one.
3. Structure first: a title, a short summary at the top, headings that say what the section decides, then detail. A one-pager has one message and one action.
4. Set type for reading: body 10 to 12 pt, line length 60 to 80 characters, one display face for headings and one body face, a clear step between heading levels. Tables with a header row, right-aligned numbers, and a caption.
5. Use real copy, figures and names from the user. Do not invent facts, prices, dates or signatures. Invoices and proposals: leave a visible placeholder for anything you were not given.
6. Logo at the top of the first page and, small, in the footer. Charts and diagrams: `charts-and-diagrams`. Run `anti-slop` on the finished document.

## Self-check loop
1. Every colour and face is in the style; body text passes contrast on white and on any tinted box.
2. Export the file, open page one and the longest page as images, and look. Fix orphan headings, split tables and overflow.
3. Totals, dates and names match the facts the user gave.
4. Fonts are embedded in the PDF; the file keeps its look in another viewer.
5. If the document is HTML, run `check_page` with `html`, `css` and `facts`, fix, and check again with `recheck_of`.

## Tell the user
- Which files they have and how to edit them.
- What is a placeholder.
- That fonts must be installed on the machine that edits the Word file.
