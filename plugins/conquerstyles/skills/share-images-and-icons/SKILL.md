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
All of them sit at the top of the site's public folder, under the names browsers look for.

| File | Size | For |
|---|---|---|
| one PNG for each main page, named after it | 1200 x 630 | the link picture |
| the favicon as an SVG | square | browser tab |
| the favicon as an ICO | 48 x 48 | older browsers |
| the touch icon for iPhones, a PNG | 180 x 180, no transparency | iPhone home screen |
| two app icons, PNG | 192 and 512 px square | the site as an app on a phone or computer |
| a maskable app icon, PNG | 512 px square, mark inside the middle 80 percent | Android round and squircle icons |
| the web manifest | text | the site as an app: its name, colours and icons |

## Steps
1. Style: `list_styles` (or `client`), then `get_style`. Take ground, ink, accent, the text colour on the accent, and the display and body faces. No style yet: `style-from-site-or-file` or `brand-kit`.
2. Mark: use the user's logo file. With no logo, `make_brand` with `save` false returns wordmarks and a square icon as SVG without adding a style, or use one to three letters of the name in the display face. Never redraw or guess a real logo.
3. Share image: pick the one of the three layouts below that suits the page: a large headline, words beside a product picture, or one large number. One idea per card: the page's title large (at least 64 px, three lines at most), one short line, the logo and the domain. Keep 72 px clear on every side. The ground, ink, accent and faces come from the style; the words come from the page itself.
4. Turn it into a picture in the way your setup allows:
   - A NextJS app: write the `opengraph-image` file as told below. NextJS draws the picture, so there is nothing to save.
   - A browser you control: open the HTML at 1200 x 630 with a scale of 1, wait until the fonts have loaded, take the screenshot.
   - Neither: give the user the HTML and ask them to save it as a picture, or draw the card as SVG and convert it with a tool the project already has.
5. Icons: draw the mark once as an SVG with a solid ground. It must read at 16 px: one shape or one or two letters, no words. Export the sizes in the table. How the ICO is made from the 48 px picture stands below.
6. Put the files in the site's public folder and write the head tags listed below. The picture's address in its Open Graph tag must be a full one, encrypted and with the domain in it.

## Three layouts
All are 1200 x 630 with 72 px clear on every side. Use the same layout for pages of the same kind.

1. **Large headline.** For a front page or an article. The title fills the upper two thirds, 84 to 120 px, set tight, flush left. Under it one short line in the softer ink. The logo sits bottom left, the domain bottom right. A band of the accent, 16 px high, runs along the bottom edge. This is the card described below.
2. **Words left, product right.** For a product or feature page. The left 520 px hold the logo at the top, the title at 64 to 72 px in the middle, and the domain at the bottom. The right side is a field of the accent from top to bottom, 536 px wide. On it lies a real screen of the product, cropped from its top left corner, with the style's corner radius; it runs off the right and the bottom edge. No device drawing, no tilt.
3. **One large number.** For a page whose point is a figure: a price, a year, a result. The number stands alone at 280 to 360 px in the accent, flush left. Ask for lining figures (the CSS value `lining-nums`), because some faces hang digits below the line. Under it, at least 32 px lower than the lowest digit, one line of at most eight words at 40 px says what it counts. The logo is at the top left, the domain at the bottom right. Use only a number that is on the page.

If the style's ground is dark, keep it dark. If the brand is loud, layout 1 may stand on the accent, with the text in the colour the style gives for text on the accent.

## The large headline as a page
Write one HTML page that holds only the card, 1200 x 630 px with no margin, on the ground, ink and body face of the style, with the style's own font files loaded. The card fills the height with 72 px of padding and a bottom border of 16 px in the accent. The title is in the display face at weight 700 and 84 px, set tight: lines hardly further apart than the letters are high, letters a touch closer than usual, at most 960 px wide, with balanced lines. The line under it stands 24 px lower at 32 px, in the softer ink, at most 820 px wide. The foot is one row at 26 px: the logo 44 px high at the left, the domain at the right.

A short title: step the size up to 120 px while it stays within three lines. A longer one: step it down (84, 72, 64); never below 64. Take the screenshot only after the page says its fonts are ready.

## The favicon in ICO form
An ICO file can hold a finished PNG. If the project already has a tool that writes one, use it. Otherwise write the file yourself: 22 bytes, then the whole 48 x 48 PNG.

| Bytes | Value | Meaning |
|---|---|---|
| 1 to 6 | 0 0 1 0 1 0 | an icon file with one picture |
| 7 to 10 | 48 48 0 0 | width, height, no palette |
| 11 to 14 | 1 0 32 0 | one plane, 32 bits per pixel |
| 15 to 18 | the PNG's length | four bytes, smallest first |
| 19 to 22 | 22 0 0 0 | where the PNG starts |

If you can write no binary file at all, leave the ICO file and its head tag out: the SVG and the PNG icons cover today's browsers.

## NextJS
The framework draws the picture from an `opengraph-image` file in the app folder; one in a page's folder gives that page its own. Write it with the `ImageResponse` helper that comes with the framework, at 1200 x 630 as a PNG, with the page's title as its alt text. Two things trip people up:
- Its renderer knows flex layouts only, no grid and no CSS variables, so write the colours out.
- It reads TTF, OTF and WOFF fonts. ConquerStyles pieces bring WOFF2, which it cannot read: take the same family's TTF from where the family is published, and keep the text that says how it may be used beside it. If the family is the user's own, ask them for the file. With no file at hand, use the stand-in face and say so.

## In the page's head
- The usual Open Graph tags: title, one short line of description, and the picture with its full encrypted address, its width, height and alt text; and the page's own full address.
- The large card for posts on X, and the theme colour, which is the ground.
- Links to the favicon as ICO and as SVG, to the picture for the iPhone home screen, and to the web manifest.

## The web manifest
Name, a short name of at most 12 letters, the start of the site as the start address, standalone display, the ground as background and theme colour, and the three icons with their sizes, the last one marked as maskable.

## Self-check loop
1. Look at every share image at full size and at 300 px wide. The title is still readable, nothing is cut off, no fallback font is showing.
2. Look at the icon at 16 px and 32 px, on a light and a dark tab.
3. Text on the ground reads clearly (the contrast the accessibility guidelines ask of body text, or more).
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
