---
name: email-in-my-style
description: Make newsletters and transactional emails (welcome, receipt, password reset, notification) in the user's saved style, as email-safe HTML. Use when asked to design or write an email template, newsletter or order email that should match the brand.
---

# Email in my style

Emails that look like the site and still render in Outlook, Gmail and Apple Mail.

## When to use
- A newsletter or campaign email.
- A transactional email: welcome, receipt, reset, invite, reminder.

## Steps
1. Pick the style: `list_styles` (or `client`), then `get_style`. No style yet: `style-from-site-or-file` or `brand-kit` first. For a logo file at email width, `launch_assets` with `style_id`.
2. Take the style's roles from `get_style`: ground, ink, accent, display face, body face. Email has no variables: write each value in place.
3. Build with email-safe HTML: table layout, one column, width 600 px, inline styles, text at least 16 px, buttons as a linked table cell with a solid background colour, images with `alt` text and a fixed width. No script, no CSS grid or flex, no web-font dependency. No tool exports an email template; do not invent one.
4. Fonts: set the style's body face with a web-safe fallback stack (Arial, Helvetica, Georgia, system). Expect the fallback in Outlook; check it still looks right.
5. Dark mode: pick colours that survive inversion, give the logo a version that works on dark, and avoid text baked into images.
6. Copy and numbers from the user. A transactional email states the one thing the person needs, then the action. Include the sender name, a plain-text version and, for marketing mail, the unsubscribe line and postal address the law requires; leave a visible placeholder if you were not given them.
7. Sending setup: `domain_doctor` with `domain` and `email_provider` checks mail and DNS records. `launch_check` with `html` and `email_provider` includes the email checks. Run `anti-slop` on the finished email.

## Self-check loop
1. Total HTML under about 100 KB (Gmail clips larger); each image has `alt` and a width.
2. Every colour is in the style; text passes contrast on its ground and on the inverted ground.
3. The one call to action is clear without images loaded.
4. The plain-text version reads on its own.
5. Run `launch_check` and fix every fail it lists for email, then run it again.

## Tell the user
- The files: HTML and plain text, and where each placeholder or merge field is.
- That their email tool needs the merge fields filled in and a test send to a few inboxes.
- What you could not test (Outlook versions, dark mode in each client).
