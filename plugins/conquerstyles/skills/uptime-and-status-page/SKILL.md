---
name: uptime-and-status-page
description: Watch a site and warn the user when it goes down, publish a status page in their style, and say when the domain or the SSL certificate runs out. Use when asked for uptime monitoring, downtime alerts, a status page, an incident history or domain expiry.
---

# Uptime and status page

Know before the customers do, and tell them in the same look as the site.

## When to use
- "Tell me when my site is down."
- A public status page.
- "When does my domain run out?"

## Steps
The tools are in two groups, "Uptime" and "Analytics and forms", and this skill needs both: the site's id and the history come from the second. If one is missing, name both to the user at once.

1. The site: `analytics_sites` lists the user's sites with their `site_id`. Not there yet: `analytics_add_site` with `domain` and `framework`, and follow the forms-analytics-abtests skill for the tag.
2. What is watched now: `uptime_checks` with `site_id`.
3. Add a check: `uptime_add_check` with `site_id`, the address to watch (on the site's own domain), `name` (as it shall read on the status page), and `interval_minutes`. Add `keyword` with a word the page must hold, so that an error page with a normal status is caught. Start with the front page and the one page that earns money. Set `expect_status` only when the page answers something other than a normal success.
4. Try it: `uptime_run_check` with `site_id` and `check_id`. If it fails while the site is fine, correct the address or the word with `uptime_update_check`.
5. Alerts: `uptime_settings` shows where they go. Emails to the owner are on from the start; tell the user, and switch them with `uptime_alerts` and `alert_email`. For Slack or Discord send `chat_alerts` true: the reply gives the page where the user enters the address themselves. Never ask for that address in the chat.
6. Status page, if wanted: `uptime_status_page` with `site_id` alone reads it. Show the user what will be public and ask. Publish with `uptime_status_page_set`: `enabled` true, a `slug`, a `title` and `style_id` for the look only after they say yes; if nobody answers, leave it off and say so. An address of their own, a name such as status in front of their domain, goes in `domain`; the reply names the DNS record they must add. The site has to be verified first; if it is not, do what the refusal says.
7. Domain and certificate: `domain_expiry` with `site_id`.
8. History: `analytics_report` with `site_id` and `kind` uptime or incidents.

Pausing is `uptime_update_check` with `enabled` false. `uptime_remove_check` deletes a check with its history for good: do it only when the user asks for exactly that, after saying so.

Other way, without these tools: check the site's address yourself now and say what it answered. For a lasting watch, name what the user already has: many hosts and domain sellers send such alerts. A status page can be a simple page in the style, kept away from the site it reports on, with the words changed by hand.

## Self-check loop
1. `uptime_checks` again: every check is on, and its last result is good.
2. `uptime_settings`: the alerts go where the user expects.
3. Open the status page's address: it is public, in the style, and shows no internal name or address.

## Tell the user
- What is watched, how often, and who is told.
- That an incident opens after two failures in a row, so one hiccup sends no alarm.
- The status page's address, and any DNS record that is theirs to add.
- When the domain and the certificate run out.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
