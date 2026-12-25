---
name: mobile-app-theme
description: Put the user's saved style into a phone app's theme, for Expo and React Native (NativeWind, Uniwind, Unistyles, Tamagui) or Flutter. Use when asked to theme a mobile app, make an app match the website or brand, or set an app's colours, fonts and corner radius from a style.
---

# Mobile app theme

One theme file that every screen reads, so the app looks like the site.

## When to use
- An Expo, React Native or Flutter app that should follow a saved style.
- A new app that starts from a kit's look.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first.
2. Find out how the app is styled: look at its dependency file and at one screen. That gives the `target`: expo, nativewind, uniwind, unistyles, tamagui or flutter. If the app has no styling library, use expo or flutter; do not add a library the user did not ask for.
3. `export_style` with `id`, `kind` mobile and `target`. To take a kit's own look instead of a saved style, send `kit` (a kit id from `find`) in place of `id`. If the reply is a list of files, call again the same way with `file` set to each line of `fetch_plan`.
4. Read `notes` and `derived_mode` in the reply: they say whether the dark or the light colours were worked out from the other. Tell the user, and change them if the brand has its own.
5. Write each file under its path and follow the guide in the reply's `mobile` folder: where each file goes, how to bundle the faces, and the rules for the screens. If the app already has a theme file, bring the values into it; never overwrite it without showing what goes.
6. Replace the values in the screens with the theme's names, one screen at a time: colours, faces, radius, spacing. No screen keeps a colour or a size typed in.
7. Fonts: use the family names in `faces`. Add the font files the way the app already loads fonts, and keep beside them the text that says how they may be used.

Other way, without `export_style`: write the theme file yourself from `get_style`. One name per role (ground, surface, ink, soft ink, line, accent, text on the accent), light and dark, the two faces, the corner radius, and a spacing scale. Then go on with step 6.

## Self-check loop
1. Search the screens for typed-in colours and font names. Each one left has a reason.
2. Look at three screens in light and in dark, on a small and a large phone: text is readable on every ground (the contrast the accessibility guidelines ask of body text), nothing is cut off with large system text.
3. Buttons and list rows are at least 44 points tall.
4. The app still builds and the screens behave as before; only the look changed.

## Tell the user
- Which files hold the theme and which screens use it now.
- Which colours were worked out rather than given.
- Which fonts they must add, or pay for.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
