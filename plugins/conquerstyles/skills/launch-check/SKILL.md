---
name: launch-check
description: Use before a site or app goes live, or when the user asks "is it ready to launch", to check SEO, share images, favicons, the 404 page, the phone layout, speed, the domain, DNS and email records, and to fix what is found in the user's saved style.
---

# Launch check

Advice, never a gate: report findings, fix what is fixable, let the user decide the rest.

## When to use
- A site is live, or its pages are ready, and the user wants it checked or polished for launch.
- The user has a domain and wants DNS, redirect or email records checked.

## Steps
1. Get the live address, or the page's HTML and CSS when nothing is online yet (the tools cannot open a page on the user's own computer). Get the saved style with `list_styles` (or the user's client name), so fixes stay in one consistent style.
2. Check the pages:
   - If `launch_check` is in your list and not switched off, run it with the site's address (or `html` and `css`). Add `email_provider` if the user sends email from the domain.
   - If `launch_audit` is in your list and not switched off, run it after that with the site's address (or `html`) and `style_id` (or `client`). If it says no browser was available, run the probe it returns in a 390 px window and send the numbers back as `phone_snapshot`.
   - Other way: do the check yourself with the list below.
3. Domain: `domain_doctor` with `domain` (the live domain) and `email_provider` if known. Give the user the exact DNS records it names; do not edit DNS yourself. Other way: open the site's unencrypted address, and its address with www in front, and see that both end at the one encrypted address, and look up the domain's MX, SPF, DKIM and DMARC records with any DNS lookup page.
4. Missing share images, icons or manifest: follow the share-images-and-icons skill.
5. A launch film or store screenshots, only if asked: follow the launch-films-and-screenshots skill.

## The check by hand
1. `check_page` with each main page's `html` and `css`, and `facts` (the copy the user gave you).
2. Every page has its own title (about 60 characters) and description (about 155), one main heading, and a language set.
3. The share picture's tag (the Open Graph one for the image) holds a full address, encrypted and with the domain in it, and it opens. The tab icon and the phone's home screen icon open too.
4. The robots file (the text file named robots at the root of the site) lets search engines in, and the sitemap it names opens and lists the real pages.
5. A made-up address gives a real 404 page with a way back, not a blank page and not the front page.
6. At 390 px wide: no sideways scroll, text at least 16 px, buttons at least 44 px tall.
7. Every link on the main pages opens. Forms send, and say so.
8. Pictures have alt text, a size, and are not many times larger than they are shown.

## Self-check loop
1. Apply each fix (code, tags, files).
2. Run the same check again on the same page.
3. Repeat until every fixable item passes; stop after three rounds and list what remains.
4. Items the report marks for you to confirm in the code (states, security) are yours to look up there. If the site uses Supabase, ask the user to run Supabase's own security advisor in their Supabase dashboard; never ask the user for a Supabase key.

## Tell the user
- What was checked and by what: the launch check with its score, or your own list without one.
- What you fixed, what still fails and why.
- Items that need their action: DNS records, hosting redirects, anything behind a sign-in (never read).
- Files made (share images, icons, manifest) and where they went.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
