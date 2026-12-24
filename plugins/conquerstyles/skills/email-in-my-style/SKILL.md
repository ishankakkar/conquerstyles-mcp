---
name: email-in-my-style
description: Make newsletters and transactional emails (welcome, verify, receipt, invoice, password reset, invite, notification) in the user's saved style, as email-safe HTML. Use when asked to design or write an email template, newsletter or order email that should match the brand.
---

# Email in my style

Emails that look like the site and still render in Outlook, Gmail and Apple Mail.

## When to use
- A newsletter or campaign email.
- A transactional email: welcome, receipt, reset, invite, reminder.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first. Use the user's logo as a PNG at twice the width it shows at.
2. An email that a product sends (welcome, verify email, magic link, password reset, sign-in code, team invite, receipt, invoice, payment failed, trial ending, weekly digest, notification): the catalogue has it ready, tested for email clients, with dark mode and a React Email version.
   - `find` with `query` "password reset email" (or the one you need) and `include_seen` true. Take the single email, or the whole kit when the user wants most of them.
   - `get` with its `id` and `kind`, then `restyle` with the same `id` and `kind` and the `style_id`.
   - Open its page in a browser and press "Copy HTML": that is the email itself, with every value written in place in the user's style. In a project that uses React Email, send `format` react to `get` and use the email's own component instead, with the style's colours and faces passed as its `tokens`.
   - Put in the user's own words, links and address. The sample company is called Tessel: none of it may stay.
3. Other way, and always for a campaign newsletter: write the email yourself. Take the roles from `get_style`: ground, ink, accent, display face, body face. Email has no variables, so write each value in place. Table layout, one column, width 600 px, inline styles, text at least 16 px, buttons as a linked table cell with a solid background colour, images with `alt` text and a fixed width. No script, no CSS grid or flex, nothing that depends on a web font.
4. Fonts: set the style's body face with a web-safe fallback stack (Arial, Helvetica, Georgia, system). Expect the fallback in Outlook; check it still looks right.
5. Dark mode: pick colours that survive inversion, give the logo a version that works on dark, and avoid text baked into images.
6. Copy and numbers from the user. A transactional email states the one thing the person needs, then the action. Include the sender name, a plain-text version and, for marketing mail, the unsubscribe line and postal address the law requires; leave a visible placeholder if you were not given them.
7. Sending setup: follow the domain step of the launch-check skill, so the mail arrives. Run `anti-slop` on the finished email.

## Self-check loop
1. Total HTML under about 100 KB (Gmail clips larger); each image has `alt` and a width.
2. Every colour is in the style; text passes contrast on its ground and on the inverted ground.
3. The one call to action is clear without images loaded.
4. The plain-text version reads on its own.
5. Open the HTML at 600 px and at 375 px wide, with pictures off, and in dark mode. Fix what breaks and look again.

## Tell the user
- The files: HTML and plain text, and where each placeholder or merge field is.
- That their email tool needs the merge fields filled in and a test send to a few inboxes.
- What you could not test (Outlook versions, dark mode in each client).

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
