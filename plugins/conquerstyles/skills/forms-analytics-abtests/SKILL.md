---
name: forms-analytics-abtests
description: Use when a static or hosted site needs a working contact, newsletter or waitlist form without a backend, analytics without cookies, a report on what visitors do, what to fix on a page, or an A/B test of a section or headline. Uses the ConquerStyles forms, analytics and A/B tools.
---

# Forms, analytics and A/B tests

Three jobs that share one group of tools, "Analytics and forms", which the user turns on for their AI. If `forms` or `analytics_sites` is not in your list, start with the last section of this skill.

## Forms
1. `forms` with `action` list. Reuse a form that already fits.
2. Create: `forms` with `action` create, `kind` (contact, newsletter, waitlist, generic), `name`, `allowed_origins` (the site's address), `success_message`. Never ask for or pass any other service's key. If the user wants Cloudflare Turnstile spam protection, send `human_check` true: the reply gives the page in the ConquerStyles app where they enter their own key; pass it on.
3. Wire it: `forms` with `action` get and `form_id`. Follow the attribute it names (data-endpoint on a data-cs-form form, or action on the form marked data-cs-slot="form.action") or use its ready HTML form.
4. Test with one submission that says it is a test, and tell the user first: a contact form mails them, and the test stays in the list. Read it with `form_submissions` (`form_id`, `action` read). Use `status` spam to see held-back posts. `action` export gives CSV.
5. Self-check: if nothing arrives, check that `allowed_origins` matches the page's address, fix with `forms` `action` update, submit again, read again.
6. Other way, without `forms`: build the form in the style and send it to what the user already has: their host's own form handling, their email tool's form address, or a route in their app. With none of these, use a plain mail link and say what is missing.

## Analytics
1. `analytics_sites` lists the user's sites.
2. Add one: `create` true with `domain` and `framework` (html, nextjs-app, nextjs-pages, astro, vite, sveltekit, nuxt, remix, gatsby, hugo, jekyll, wordpress, shopify). It returns the exact tag and where to put it; a domain already added comes back as the same site.
3. Put the tag in the site's code yourself; the owner pastes nothing. Pages from `get`, `get_template` and `build_from_collection` already carry it when the account has a site (the reply's `analytics` says so; send `analytics` off to leave it out). `restyle` does not add it: put it in yourself.
4. After the site is deployed, `analytics_sites` with `check` true and `site_id` (or `domain`): the reply says receiving, tag_found or not_found, with the reason. Fix a not_found (the tag is missing from the live page's head) and check again.
5. Once visitors arrive: `analytics_report` with `site_id` (starts with cs_), `kind` summary and `period`. The tool lists the other kinds (pages, sources, events, funnel with `steps`, sections): take the one that answers the question.
6. What to fix: `analytics_insights` with `site_id`. Give the top findings in plain words.
7. Self-check: if the report is empty, confirm the tag is in the head of the live page, then read `analytics_report` with `kind` realtime.
8. Other way, without these tools: use the analytics the site already has, or leave a marked place in the head for a tag and say so. Never add another company's tracker unasked.

## A/B tests
1. Find the section: `analytics_insights` names sections people leave or never reach, with their `piece_id`.
2. Candidates: `propose_swap` with `site_id`, `piece_id`, `style_id`. Or test two headlines (next step).
3. Start, after a yes: half of the visitors will see something else, so tell the user what and ask. If nobody answers, prepare the test and leave it unstarted. `start_ab_test` with `site_id`, `piece_id`, and `variant_piece_id` (or `kind` content with `value_a`, `value_b`), `goal` (an event from `analytics_report` with `kind` events), `style_id`, `min_sample`. Add the markup and challenger files it returns to the page.
4. Watch: `ab_test_status` with `site_id`, `test_id`. Do not conclude until its verdict says a variant is ahead. A test runs for days: say when to look again and end your turn.
5. End, after a yes: an ended test cannot be taken up again, so give the user the verdict and ask. `conclude_ab_test` with `site_id`, `test_id`, `winner` auto. Use `force` only if the owner picked a winner. Apply the winner's files or value and remove what the reply says to remove.
6. Self-check: reload the page, confirm only the winner remains and `analytics_report` still records the goal event.
7. Other way, without these tools: change one thing at a time, note the date, and compare the same number of days before and after.

## Tell the user
- Form endpoint, where it is wired, and the test submission's result.
- The tag and where it went. Reports need traffic first; say so.
- For tests: what is tested, the goal, the sample needed, and the verdict before concluding.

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
