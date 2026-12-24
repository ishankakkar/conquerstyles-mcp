# Share image and icon files

Colours and faces come from `get_style`; the words come from the page.

## Three layouts
All are 1200 x 630 with 72 px clear on every side. Use the same layout for pages of the same kind.

1. **Large headline.** For a front page or an article. The title fills the upper two thirds, 84 to 120 px, set tight, flush left. Under it one short line in the softer ink. The logo sits bottom left, the domain bottom right. A band of the accent, 16 px high, runs along the bottom edge. This is the card described below.
2. **Words left, product right.** For a product or feature page. The left 520 px hold the logo at the top, the title at 64 to 72 px in the middle, and the domain at the bottom. The right side is a field of the accent from top to bottom, 536 px wide. On it lies a real screen of the product, cropped from its top left corner, with the style's corner radius; it runs off the right and the bottom edge. No device drawing, no tilt.
3. **One large number.** For a page whose point is a figure: a price, a year, a result. The number stands alone at 280 to 360 px in the accent, flush left. Ask for lining figures (the CSS value `lining-nums`), because some faces hang digits below the line. Under it, at least 32 px lower than the lowest digit, one line of at most eight words at 40 px says what it counts. The logo is at the top left, the domain at the bottom right. Use only a number that is on the page.

If the style's ground is dark, keep it dark. If the brand is loud, layout 1 may stand on the accent, with the text in the colour the style gives for text on the accent.

## The large headline as a page
Write one HTML page that holds only the card, and give it these values:

| Part | Values |
|---|---|
| Page | 1200 x 630 px, no margin, nothing overflows; ground, ink and body face of the style; the style's own font files loaded |
| Card | the full height, 72 px of padding, a bottom border of 16 px in the accent; its two groups at the top and the bottom |
| Title | display face, weight 700, 84 px, line height 1.02, letter spacing of minus 0.02 em, at most 960 px wide, lines balanced |
| Line under it | 24 px lower, 32 px, line height 1.35, softer ink, at most 820 px wide |
| Foot | one row at 26 px: the logo 44 px high at the left, the domain at the right |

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
A file named `opengraph-image.tsx` in the `app` folder is the site's default; the same file in a page's folder gives that page its own.

1. Import `ImageResponse` from `next/og`, and `readFile` from Node's own file module.
2. Export three constants: `size` with width 1200 and height 630, `contentType` with the value image/png, and `alt` with the page's title.
3. The default export is an async function. It reads the display face from the project, for example from `public/og-fonts`, and returns a new `ImageResponse` of two things: the card as JSX, and the options.
4. The card is one outer `div` as wide and high as the picture, with the values of the table above written as inline styles, and two inner ones: the title, and the row with the site's name and the domain.
5. The options are the `size` and a `fonts` list with one entry: `name`, `data` (what was read), `weight` 700 and `style` normal. The card's `fontFamily` is that name.

What this renderer needs:
- Every element with more than one child has `display` set to flex. No grid, and no CSS variables, so write the colours out.
- The font file is `.ttf`, `.otf` or `.woff`. ConquerStyles pieces bring `.woff2`, which it cannot read. Take the same family's `.ttf` from where the family is published (for a free family, its page on Google Fonts or its own project), and keep beside it the text that says how it may be used. If the family is the user's own, ask them for the file. With no file at hand, leave `fonts` out and say the picture uses a stand-in face.
- The path is read from the project's root while the site is built. For a picture drawn at each request, build the full path the way Next.js's own page on this file shows.

## Head tags
Every page's head holds these, each as a `meta` element with `property` (or `name` for the last two) and `content`:

| Name | Content |
|---|---|
| `og:title` | the page's title |
| `og:description` | one short line |
| `og:image` | the picture's full address, encrypted and with the domain in it |
| `og:image:width` | 1200 |
| `og:image:height` | 630 |
| `og:image:alt` | what the picture says |
| `twitter:card` | summary_large_image |
| `theme-color` | the ground |

One more of the same family holds the page's own full address.

And four `link` elements, each with `rel` and `href`:

| `rel` | `href` | Also |
|---|---|---|
| icon | `/favicon.ico` | `sizes` 48x48 |
| icon | `/favicon.svg` | `type` image/svg+xml |
| apple-touch-icon | `/apple-touch-icon.png` | |
| manifest | `/site.webmanifest` | |

Next.js writes the `og:image` tags itself when `opengraph-image.tsx` is used; set `metadataBase` so the address is a full one.

## site.webmanifest
A JSON object with these fields:

| Field | Value |
|---|---|
| `name` | the site's name |
| `short_name` | a short form, at most 12 letters |
| the field for the address the app starts at | a single slash |
| `display` | standalone |
| `background_color` | the ground |
| `theme_color` | the ground |
| `icons` | a list of three, each with `src`, `sizes` and `type` image/png: `/icon-192.png` at 192x192, `/icon-512.png` at 512x512, and `/icon-maskable-512.png` at 512x512 with `purpose` maskable |
