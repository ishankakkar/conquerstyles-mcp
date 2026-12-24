---
name: charts-and-diagrams
description: Make charts, infographics and diagrams in the user's saved style, with honest data rules. Use when asked for a graph, a dashboard figure, an infographic, a flowchart, a process or architecture diagram, or Mermaid that should match the brand.
---

# Charts and diagrams

Visuals in the same colours and faces as everything else, that show the numbers as they are.

## When to use
- A chart, infographic or data table for a page, deck, document or post.
- A diagram: flow, process, org chart, architecture, timeline.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first.
2. Chart colours come from the style: the accent for the one thing that matters, a muted neutral for the rest, then the style's other roles for extra series. No default rainbow palette. Colour is never the only signal; add labels or patterns.
3. Pick the form for the question: change over time, a line; compare amounts, bars; parts of a whole with few parts, one stacked bar (a pie only for two or three parts); relationship, a scatter. Not 3D.
4. Data honesty, always:
   - Bar charts start at zero. A line may start higher only when marked.
   - Every number comes from the data the user gave or a source you can name. Do not invent, round up or smooth values.
   - Show the source and the date under the chart, and units on the axis.
   - Same scale on charts that are compared. Label the end values; no truncated axes without a break mark.
   - Say when data is a sample, an estimate or has gaps.
5. Build with the right tool for the output: inline SVG or a chart library for HTML pages, with the style's values from `get_style` (or `export_style` with `kind` dtcg for a file of the style's values); an image export for decks and documents. No tool here draws charts; do not invent one.
6. Diagrams: Mermaid or SVG with the style's colours and faces set in the theme variables. At most seven boxes per level; arrows have one direction; one colour for the path that matters; labels in plain words. If it needs more, split it in two.
7. The title says the finding ("Sales doubled in 2025"), not the topic. Run `anti-slop` on the finished figure.

## Self-check loop
1. Check each number against the data the user gave; recompute any total.
2. Check the baseline, units, source line and date are all there.
3. Look at the image at the size it will be used (phone, slide, page); every label is readable.
4. Every colour and face is in the style; text passes contrast.
5. If the figure sits in a web page, run `check_page` with `html`, `css` and `facts`, fix, and check again with `recheck_of`.

## Tell the user
- What the chart shows, in one plain line, and where each number came from.
- What the user must supply or confirm: missing data, units, source.
- The file formats made (SVG, PNG) and where.
