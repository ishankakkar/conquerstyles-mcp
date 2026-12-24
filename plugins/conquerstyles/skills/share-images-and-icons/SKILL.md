---
name: share-images-and-icons
description: Make a site's share images (the picture shown when a link is posted), favicon, app icons and web manifest in the user's saved style. Use when asked for an Open Graph image, social card, link preview, favicon, app icon or web manifest, or when a launch check says one is missing.
---

# Share images and icons

You draw these yourself, as small HTML pages at the exact size, then save them as pictures. ConquerStyles gives the style; no tool makes the pictures.

## When to use
- A link to the site shows no picture, or the wrong one.
- The browser tab or the phone home screen shows no icon.
- A launch check reports a missing share picture, icon or manifest.

## What to make
A file is given here by its name and its ending: "favicon, ending svg" is a file named favicon, then a dot, then svg. All of them sit at the top of the site's public folder.

| File | Size | For |
|---|---|---|
| one PNG for each main page, named after it, in a folder named og | 1200 x 630 | the link picture |
| favicon, ending svg | square | browser tab |
| favicon, ending ico | 48 x 48 | older browsers |
| apple-touch-icon, ending png | 180 x 180, no transparency | iPhone home screen |
| icon-192 and icon-512, ending png | 192, 512 | the site as an app on a phone or computer |
| icon-maskable-512, ending png | 512, mark inside the middle 80 percent | Android round and squircle icons |
| site, ending webmanifest | text | the site as an app: its name, colours and icons |

## Steps
1. Style: `list_styles` (or `client`), then `get_style`. Take ground, ink, accent, the text colour on the accent, and the display and body faces. No style yet: `style-from-site-or-file` or `brand-kit`.
2. Mark: use the user's logo file. With no logo, `make_brand` with `save` false returns wordmarks and a square icon as SVG without adding a style, or use one to three letters of the name in the display face. Never redraw or guess a real logo.
3. Share image: read the reference file in this skill's `references` folder. Pick the one of its three layouts that suits the page: a large headline, words beside a product picture, or one large number. One idea per card: the page's title large (at least 64 px, three lines at most), one short line, the logo and the domain. Keep 72 px clear on every side. The ground, ink, accent and faces come from the style; the words come from the page itself.
4. Turn it into a picture in the way your setup allows:
   - A NextJS app: write the `opengraph-image` file as the reference describes. NextJS draws the picture, so there is nothing to save.
   - A browser you control: open the HTML at 1200 x 630 with a scale of 1, wait until the fonts have loaded, take the screenshot.
   - Neither: give the user the HTML and ask them to save it as a picture, or draw the card as SVG and convert it with a tool the project already has.
5. Icons: draw the mark once as an SVG with a solid ground. It must read at 16 px: one shape or one or two letters, no words. Export the sizes in the table. The reference says how the favicon in ICO form is made from the 48 px picture.
6. Put the files in the site's public folder and write the head tags the reference lists. The picture's address in its Open Graph tag must be a full one, encrypted and with the domain in it.

## Self-check loop
1. Look at every share image at full size and at 300 px wide. The title is still readable, nothing is cut off, no fallback font is showing.
2. Look at the icon at 16 px and 32 px, on a light and a dark tab.
3. Text on the ground reads clearly (contrast of 4.5 to 1 or more).
4. After the site is deployed, open the page's source, and open the full address of each picture and icon it names. Every one opens, and the Open Graph tag of the picture holds a full, encrypted address. If `launch_check` is in your list and not switched off, run it with the site's address as well, and fix what it lists under Search and sharing and under Icons. Other way: the two checks by hand are enough.

## Tell the user
- Which files were made, where they sit, and which pages have their own picture.
- That apps keep old link pictures for a while; a changed picture needs a new file name to show at once.
- Anything that is a stand-in, such as letters in place of a logo.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
