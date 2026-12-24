---
name: launch-films-and-screenshots
description: Make a launch film, demo clip, square social clip, App Store or Google Play screenshots, or a Product Hunt gallery for a site or app in the user's saved style. Use when asked for a launch video, product demo, store screenshots, title cards, captions or end cards. Uses the Launch media kit; the pictures and clips are made on the user's side.
---

# Launch films and store screenshots

ConquerStyles supplies the designed frames (the Launch media kit) in the user's style. You fill them with the real product and turn them into pictures and clips on the user's side, with a browser and a video tool. No ConquerStyles tool makes the film. The kit takes credits, and so does a single frame: ask `account_status` what each takes.

## When to use
- A film or clip of a site or app for launch day.
- Store screenshots, a Play feature graphic or a Product Hunt gallery.
- Title cards, captions or an end card for a recording the user already has.

## The frames
A number is the most letters a slot takes. A star marks what must be filled.

| Use | Screen | Size | Slots |
|---|---|---|---|
| App Store | store-phone | 1290 x 2796 | screenshot*, title* 44, subtitle 100, caption 26, logo |
| App Store | store-poster | 1290 x 2796 | screenshot*, title* 48, subtitle 90, cta 24, site 32, logo |
| iPad | store-tablet | 2048 x 2732 | screenshot*, title* 48, subtitle 120, caption 30, site 32, logo |
| Google Play | store-play-phone | 1080 x 1920 | screenshot*, title* 44, subtitle 100, caption 26, logo |
| Google Play | store-feature | 1024 x 500 | title* 40, subtitle 70, screenshot, logo |
| Product Hunt | store-strip | 1270 x 760 | three screenshots* (left, right, front), title* 50, subtitle 80, site 32, logo |
| Film title | title-slab | film size, 3.2 s | title* 40, subtitle 60, site 32, logo, screenshot |
| Film title | title-split | film size, 3 s | title* 36, site 32, logo, screenshot |
| Film title, lower third | title-lower | film size, 4 s | title* 32, subtitle 60 (or site 32), logo, screenshot |
| Film caption | caption-lit, caption-block, caption-type | film size, as long as you set | caption* 80, 60, 64; screenshot |
| Film end | end-cta | film size, 4 s | title* 36, cta 24, site 32, logo, screenshot |
| Film end | end-shrink | film size, 4 s | screenshot*, title* 36, cta 24, site 32, logo |
| Film end | the end card that shows the address large (the third of the end screens) | film size, 4 s | site* 28, title 30, cta 44, logo, screenshot |
| Square clip | social-launch | 1080 x 1080, 6 s | screenshot*, title* 40, caption 22, site 32, logo |
| Square clip | social-zoom | 1080 x 1080, 6 s | screenshot*, title* 36, cta 22, site 32, logo |

Film size is 1920 x 1080 or 1080 x 1920; the frame takes the shape of the window it is opened in.

## Steps
1. Ask what it is for and where it will be posted; that sets the frames. Most launches need one film of 15 to 30 seconds and three to five store pictures. If nobody answers, make the store pictures and one square clip.
2. Style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit`.
3. Kit: `find` with `query` "launch media store screenshots", `kind` kit, `only_kind` true and `include_seen` true. For one or two pictures, search for the screen itself instead, for example "store phone app store screenshot", and take the single piece.
4. `get` it with `id` and `kind`, then `restyle` with the same `id` and `kind` and the `style_id`: the frames, the script and the fonts come from `get`, and `restyle` brings the files the style changed.
5. Other way, when the kit cannot be taken: draw the frames yourself as HTML pages at the sizes in the table, from the values in `get_style`: one ground, one accent, the display face large, the product picture as the main thing. Steps 6 to 10 stay the same.
6. Product pictures: real screens of the user's site or app, with sample data and no personal details. Take them at the size of the frame's screen or larger.
7. Words: from the user or their site only. One benefit per picture, in the order a new customer needs them. No invented numbers, ratings or awards.
8. Render each frame at its exact size, following the reference file in this skill's `references` folder.
9. Film order: title card, the product doing its one main job, two to four captions over it, end card with the address. Record the product at the film's size. Motion comes from the product and the kit's frames; add no other effects.
10. Music only if the user supplies it. The film must make sense with the sound off.

If you cannot run a browser, give the user the filled frame pages and say which need rendering. If you have a browser and no way to make a video, make the stills and say so.

## Self-check loop
1. Open every still at full size: nothing cut off, the right font, the product sharp, the title readable at the width of a phone screen. No sample is left from the kit: its logo and name (Tessel), its address, its "+18% on last year" caption, its app screens.
2. Take six frames across the film, plus the first and the last, and look at each. The first frame must not be blank: many apps show it as the cover.
3. Check each file's size, frame rate and length. Store pictures: exact size, no transparency.
4. All frames share one ground, one accent and the same faces.
5. Fix, render again only what changed, look again.

## Tell the user
- Each file with its size and where it goes. Stores change their sizes; the upload page has the current list.
- Which screens and words were used, and anything they should replace.
- That uploading and posting are theirs.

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
