# Share image and icon files

Replace every value in capitals. Colours and faces come from `get_style`; the words come from the page.

## Three layouts
All are 1200 x 630 with 72 px clear on every side. Use the same layout for pages of the same kind.

1. **Large headline.** For a home page or an article. The title fills the upper two thirds, 84 to 120 px, set tight, flush left. Under it one short line in the softer ink. The logo sits bottom left, the domain bottom right. A band of the accent, 16 px high, runs along the bottom edge. This is the page below.
2. **Words left, product right.** For a product or feature page. The left 520 px hold the logo at the top, the title at 64 to 72 px in the middle, and the domain at the bottom. The right side is a field of the accent from top to bottom, 536 px wide. On it lies a real screen of the product, cropped from its top left corner, with the style's corner radius; it runs off the right and the bottom edge. No device drawing, no tilt.
3. **One large number.** For a page whose point is a figure: a price, a year, a result. The number stands alone at 280 to 360 px in the accent, flush left. Ask for lining figures (`font-variant-numeric: lining-nums`), because some faces hang digits below the line. Under it, at least 32 px lower than the lowest digit, one line of at most eight words at 40 px says what it counts. The logo is at the top left, the domain at the bottom right. Use only a number that is on the page.

If the style's ground is dark, keep it dark. If the brand is loud, layout 1 may stand on the accent, with the text in the colour the style gives for text on the accent.

## The card as a page
```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<style>
  /* load the style's own faces here: the site's font files or its existing font link */
  * { margin: 0; box-sizing: border-box; }
  body { width: 1200px; height: 630px; overflow: hidden; background: GROUND; color: INK; font-family: BODY_FACE, sans-serif; }
  .card { height: 100%; padding: 72px; display: flex; flex-direction: column; justify-content: space-between; border-bottom: 16px solid ACCENT; }
  h1 { font: 700 84px/1.02 DISPLAY_FACE, sans-serif; letter-spacing: -0.02em; max-width: 960px; text-wrap: balance; }
  p { margin-top: 24px; font-size: 32px; line-height: 1.35; color: INK_SOFT; max-width: 820px; }
  footer { display: flex; justify-content: space-between; align-items: center; font-size: 26px; }
  footer img { height: 44px; }
</style>
<div class="card">
  <div><h1>PAGE TITLE</h1><p>ONE SHORT LINE</p></div>
  <footer><img src="LOGO_FILE" alt=""><span>DOMAIN</span></footer>
</div>
</html>
```
A short title: step the size up to 120 px while it stays within three lines. A longer one: step it down (84, 72, 64); never below 64. Take the screenshot only after the page says its fonts are ready.

## favicon.ico
An `.ico` file can hold a finished PNG. If the project already has a tool that writes one, use it. Otherwise write the file yourself: 22 bytes, then the whole 48 x 48 PNG.

| Bytes | Value | Meaning |
|---|---|---|
| 1 to 6 | 0 0 1 0 1 0 | an icon file with one picture |
| 7 to 10 | 48 48 0 0 | width, height, no palette |
| 11 to 14 | 1 0 32 0 | one plane, 32 bits per pixel |
| 15 to 18 | the PNG's length | four bytes, smallest first |
| 19 to 22 | 22 0 0 0 | where the PNG starts |

If you can write no binary file at all, leave the `.ico` and its head tag out: the SVG and the PNG icons cover today's browsers.

## Next.js (app router)
`app/opengraph-image.tsx` is the site's default; the same file in a page's folder gives that page its own.
```tsx
import { ImageResponse } from 'next/og';
import { readFile } from 'node:fs/promises';

export const size = { width: 1200, height: 630 };
export const contentType = 'image/png';
export const alt = 'PAGE TITLE';

export default async function Image() {
  // a .ttf, .otf or .woff file; woff2 is not read here
  const display = await readFile('public/og-fonts/DISPLAY_FILE.ttf');
  return new ImageResponse(
    (
      <div style={{ width: '100%', height: '100%', display: 'flex', flexDirection: 'column', justifyContent: 'space-between', padding: 72, background: 'GROUND', color: 'INK', borderBottom: '16px solid ACCENT', fontFamily: 'Display' }}>
        <div style={{ display: 'flex', fontSize: 84, lineHeight: 1.02, letterSpacing: -2, maxWidth: 960 }}>PAGE TITLE</div>
        <div style={{ display: 'flex', justifyContent: 'space-between', fontSize: 28 }}>
          <span>SITE NAME</span>
          <span>DOMAIN</span>
        </div>
      </div>
    ),
    { ...size, fonts: [{ name: 'Display', data: display, weight: 700, style: 'normal' }] },
  );
}
```
- The font file: ConquerStyles pieces bring `.woff2`, which this renderer cannot read. Take the same family's `.ttf` from where the family is published (for an open-licence family, its page on Google Fonts or its own project), keep its licence beside it, and put both in `public/og-fonts`. If the family is the user's own, ask them for the file. With no file at hand, leave `fonts` out and say the picture uses a stand-in face.
- The path is read from the project's root while the site is built. For a picture drawn at each request, build the full path the way Next.js's own page on opengraph-image shows.
- Every element with more than one child needs `display: 'flex'`; no grid; no CSS variables, so write the colours out.

## Head tags
```html
<meta property="og:title" content="PAGE TITLE">
<meta property="og:description" content="ONE SHORT LINE">
<meta property="og:url" content="https://DOMAIN/PAGE">
<meta property="og:image" content="https://DOMAIN/og/PAGE.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="WHAT THE PICTURE SAYS">
<meta name="twitter:card" content="summary_large_image">
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<meta name="theme-color" content="GROUND">
```
Next.js writes the `og:image` tags itself when `opengraph-image.tsx` is used; set `metadataBase` so the address is a full one.

## site.webmanifest
```json
{
  "name": "SITE NAME",
  "short_name": "SHORT NAME",
  "start_url": "/",
  "display": "standalone",
  "background_color": "GROUND",
  "theme_color": "GROUND",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```
