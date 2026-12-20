---
name: launch-check
description: Use before a site or app goes live, or when the user asks "is it ready to launch", for SEO, share images, favicons, 404, phone layout, speed, domain, DNS or email setup, store listing assets, or a launch video. Runs the ConquerStyles launch tools and fixes what they find in the saved style.
---

# Launch check

Advice, never a gate: report findings, fix what is fixable, let the user decide the rest.

## When
- A site is live or on a local preview and the user wants it checked or polished for launch.
- The user needs share images, icons, a web manifest, store screenshots or a demo video.
- The user has a domain and wants DNS, redirect or email records checked.

## Steps
1. Get the live address, a local preview URL, or the page HTML. Get the saved style with `list_styles` (or the user's client name) so fixes stay in one consistent style.
2. Quick pass: `launch_check` with `url` (or `html` and `css`). Add `email_provider` if the user sends domain email.
3. Full pass when a live or local URL exists: `launch_audit` with `url` and `style_id` (or `client`). If it says no browser was available, run the probe it returns in a 390 px window and send the numbers back as `phone_snapshot`.
4. Domain: `domain_doctor` with `domain` (the live domain, never localhost) and `email_provider` if known. Give the user the exact DNS records it names; do not edit DNS yourself.
5. Missing share images, icons or manifest: `launch_assets` with `style_id`, `site_name`, `domain`, `logo`, `pages`. Fetch files with `file` when it returns a manifest. Paste the head tags it returns.
6. Launch media only if asked: `launch_media` with `url`, `style_id`, `site_name`, `title`, `outputs`. Ask for one output per call. For a mobile app use `outputs` app_store with `captures`.

## Self-check loop
1. Apply each fix the report gives (code, tags, files from `launch_assets`).
2. Run `launch_check` or `launch_audit` again on the same input.
3. Repeat until every fixable item passes; stop after three rounds and list what remains.
4. Items marked "to confirm in code" (States, Security, Supabase) are yours to verify in the code. Call Supabase's own advisors through its own connection; never ask the user for a Supabase key.

## Tell the user
- The score, what you fixed, what still fails and why.
- Items that need their action: DNS records, hosting redirects, anything behind a sign-in (never read).
- Files made (share images, icons, manifest, media) and where they went.
- Every fix stays in the saved style, so the whole site stays one consistent style.
