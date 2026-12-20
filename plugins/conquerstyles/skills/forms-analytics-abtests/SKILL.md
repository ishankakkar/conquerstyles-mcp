---
name: forms-analytics-abtests
description: Use when a static or hosted site needs a working contact, newsletter or waitlist form without a backend, privacy-first analytics, a report on what visitors do, what to fix on a page, or an A/B test of a section or headline. Uses the ConquerStyles forms, analytics and A/B tools.
---

# Forms, analytics and A/B tests

These tools need the user to be signed in to ConquerStyles. If a call is refused for that, tell the user to sign in and stop.

## Forms
1. `forms` with `action` list. Reuse a form that already fits.
2. Create: `forms` with `action` create, `kind` (contact, newsletter, waitlist, generic), `name`, `allowed_origins` (the site's address), `success_message`. Never ask for or pass any other service's key. If the user wants Cloudflare Turnstile spam protection, they add it themselves in the form's settings in the ConquerStyles app.
3. Wire it: `forms` with `action` get and `form_id`. Follow the attribute it names (data-endpoint on a data-cs-form form, or action on the form marked data-cs-slot="form.action") or use its ready HTML form.
4. Test with one real submission, then read it with `form_submissions` (`form_id`, `action` read). Use `status` spam to see held-back posts. `action` export gives CSV.
5. Self-check: if nothing arrives, check `allowed_origins` matches the page address, fix with `forms` `action` update, resubmit, read again.

## Analytics
1. `analytics_sites` to list. To add analytics to a site: `create` true with `domain` and `framework` (html, nextjs-app, nextjs-pages, astro, vite, sveltekit, nuxt, remix, gatsby, hugo, jekyll, wordpress, shopify). It returns the exact tag and where to put it (one line for that framework); a domain already added comes back as the same site. Insert the tag in the site's code yourself; the owner pastes nothing. Pages from `get`, `get_template`, `export_style` and `build_from_collection` already carry the tag when the account has a site (the reply's `analytics` says so; send `analytics` off to leave it out).
1a. Deploy, then `analytics_sites` with `check` true and `site_id` (or `domain`): the reply says receiving, tag_found or not_found, with the reason. Fix a not_found (tag missing from the deployed head) and check again.
2. After visitors arrive: `analytics_report` with `site_id` (starts with cs_), `kind` summary, `period`. Use the other `kind` values the tool lists (pages, sources, events, funnel with `steps`, sections) for the question asked.
3. What to fix: `analytics_insights` with `site_id`. Give the top findings in plain words.
4. Self-check: if the report is empty, confirm the script tag is in the head of the live page, then read `analytics_report` with `kind` realtime.

## A/B tests
1. Find the section: `analytics_insights` names sections people leave or never reach, with their `piece_id`.
2. Candidates: `propose_swap` with `site_id`, `piece_id`, `style_id`. Or test two headlines with `kind` content.
3. Start: `start_ab_test` with `site_id`, `piece_id`, and `variant_piece_id` (or `kind` content with `value_a`, `value_b`), `goal` (an event from `analytics_report` with `kind` events), `style_id`, `min_sample`. Add the markup and challenger files it returns to the page.
4. Watch: `ab_test_status` with `site_id`, `test_id`. Do not conclude until its verdict says a variant is ahead.
5. End: `conclude_ab_test` with `site_id`, `test_id`, `winner` auto. Use `force` only if the owner picked a winner. Apply the winner's files or value and remove what the reply says to remove.
6. Self-check: reload the page, confirm only the winner remains and `analytics_report` still records the goal event.

## Tell the user
- Form endpoint, where it is wired, and the test submission result.
- The script tag and where it went. Reports need traffic first; say so.
- For tests: what is tested, the goal, sample needed, and the verdict before concluding.
- New sections stay in the saved style, so the page stays one consistent style.
