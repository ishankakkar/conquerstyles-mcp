# Rendering the frames

Everything here happens on the user's side. You need a browser that you can steer from a script, and for films a tool that joins pictures into a video. Use what the project or your surroundings already have, and write the short script yourself from the steps below. If one is missing, say so and stop at what can be made without it: store pictures need only the browser.

## One page per frame
The kit's preview shows all its screens together. To render one, save the package's files at their own paths and write a small page beside its `index` page. The file list in the reply of `get` has the exact name of every file below:

1. The page's root element (`html`) carries the attribute `data-lm-standalone`, without a value, and the attribute `data-cs-kit` with the value launch-media.
2. Its head loads four stylesheets in this order: the one named fonts, at the top; the kit's shared one, the only css file in the `shared` folder; the frame's own, in the `screen` folder inside `pieces`, whose name ends with the frame's name, such as store-phone; and the one named tokens, at the top. The tokens come last, because they hold the user's colours and faces.
3. After them come two style rules of the page's own:
   - `html` and `body`: no margin, 100% wide and high, overflow hidden, and a transparent background marked important. Without that mark the kit's own ground wins, and a caption would cover the film.
   - the class `lm`: 100vw wide, 100vh high and an automatic aspect ratio, all three marked important.
4. Its body holds the frame: the `div` with the class `lm` from the frame's own HTML file, which sits beside the frame's stylesheet under the same name. Leave out the `figure` around it and its `figcaption`.
5. At the end of the body it loads the kit's script, the only js file in the `shared` folder.

These folders are the kit's. A single screen fetched as a piece has its own two files at the top, beside the fonts and the tokens.

Then fill the frame:
- Slots carry the attribute `data-cs-slot`. Text slots: replace the text. The type fits itself inside the limits in the table of the skill.
- `screenshot`: set its `src` to the user's picture. `logo`: an `img`, or the name as text.
- A slot left empty is hidden and the layout closes up.
- To lay a title or a caption over a recording, take the `src` off its `screenshot` slot. It comes with a sample picture, and left in, that picture covers the film.
- A caption lasts 2.4 seconds as made. To change it, set the attribute `data-lm-dur` on the `lm` element to the length in seconds.
- The fonts stylesheet loads the faces that come with the package. For each name in the reply's `missing_fonts`, load the user's own font file; without it the frame shows a plain face.
- If the fonts or pictures do not load when the page is opened as a file, open it through whatever serves pages in the project.

## What the frame tells you
The kit's script puts three things on the page's global object. Read or call them from your script, through the browser:
- `__csReady` turns true when the fonts are in and the text is fitted. Wait for it before any picture.
- `__csDuration` is the length of a timed frame in seconds, and 0 for a still.
- `__csSeek`, called with a time in seconds, holds every movement and every video in the frame at that moment. It answers when the frame is drawn; wait for the answer.

## A still
1. Open the page in a window of exactly the frame's size, with a scale of 1.
2. Wait for `__csReady`.
3. Save a screenshot as PNG. If a store refuses it for transparency, save it again without an alpha channel.

## A clip
1. Open the page at the film's size and wait for `__csReady`.
2. The number of pictures is `__csDuration` times 30.
3. For each picture, call `__csSeek` with its number divided by 30, wait for the answer, and save a screenshot, numbered in order.
4. Join the pictures in order at 30 frames a second into an MP4 with H264 video and the pixel format yuv420p, which every phone and store plays. Aim for a quality at which type stays sharp.
5. For a caption or title that lies over a recording: tell the browser to leave out its white page background when it takes the screenshot, so the pictures keep their transparency. Then lay them over the film as they are, or join them into a format that keeps transparency, such as ProRes 4444.

## The site or app itself
Step it the same way, so the film never stutters. Work out the page position for each picture first: start slowly, move, end slowly. For each picture set the scroll position without smooth scrolling, wait until the browser has drawn twice, and save a screenshot.

Close cookie banners first, choosing no. Use sample data, and never film a real customer's data. For a phone app, use a screen recording from the simulator or the phone.

## Putting it together
1. Every part must have the same size, frame rate and pixel format.
2. Lay each caption over the recording at its own start time, for its own length. Leave at least half a second between two captions.
3. Join title, recording and end card in that order.
4. Watch the whole film once, then look at the pictures the self-check asks for.
