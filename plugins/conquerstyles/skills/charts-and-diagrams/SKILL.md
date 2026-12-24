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
   - A map of India uses the official Government of India outline.
5. For a web page, look in the catalogue first: `find` with `query` such as "ranked bar chart" or "line chart". Show the user two or three with their previews, then `get` and `restyle` the one they choose, both with its `id` and `kind`. Put the user's own numbers in; the sample numbers must all go.
   Other way, and for everything that is not a web page: draw it yourself, as inline SVG or with a chart library the project already has, with the values from `get_style`. For decks and documents, save it as a picture.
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

## Long replies
`get` and `restyle` send the files in one reply when they fit (`complete: true`). When `complete` is false no file has come yet: call the same tool again the same way, once for each line of `fetch_plan`, with `file` set to that line, and write each file at its path. A name ending `#2/3` is part 2 of 3 of one file: join the parts in order with nothing between them (decode base64 parts first). If a reply carries `next` with more files, fetch those too. This costs nothing more. `restyle` sends only the files the style changed: call `get` for the item first, then write the `restyle` files over them.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
