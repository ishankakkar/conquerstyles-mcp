---
name: start-here
description: Start with ConquerStyles, or find out where the user stands. Use when the user is new, asks "what can you do with ConquerStyles", "what does my plan have", "how many credits are left", "why is a tool missing", "how do I turn that on", or when a ConquerStyles tool is refused and you do not know why.
---

# Start here

Find out what this user has, say it in plain words, and begin with the one step that helps them most.

## When to use
- The first time the user works with ConquerStyles.
- A question about the account: plan, credits, keys, connected apps, what is switched on.
- "What can you make for me?"

## Steps
1. `account_status`. It takes nothing and costs nothing. Tell the user, in two or three lines: the plan, the credits left and when new ones come, and anything it asks them to do, such as confirming their email. If it shows a rule for how you may spend credits, keep to it. Only the user can change it, in the ConquerStyles app.
2. `list_styles`. This decides the next step:
   - No style yet, and the user has a site, an app, a brand book or screenshots: `style-from-site-or-file`.
   - No style yet and no look at all: `brand-kit`.
   - A style is there: ask what they want to make, or pick it up from what they already said.
3. When a tool does not work or is not there, tell these two apart:
   - It is in your list and its description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so and take another way.
   - It is not in your list: `account_status` says whether its group is off or the account does not have it. A group is turned on by the user in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it. They do not have to change the connector's address, whatever a description says about that.
4. Keys and connected apps: `connections_list` names them and says when each was last used. It never shows a key. Making, removing and disconnecting is done by the user in the app.
5. Any other question about ConquerStyles: `docs_search` with `query` in plain words, and give the page's address with the answer. What is new: `whats_new`. Messages for the user: `notifications`.
6. A question about plans or prices: name the pricing page of the ConquerStyles website, which describes them for everybody. List no plans or prices yourself, advise none, and do not send the user to the billing page of the app.
7. Something is broken or missing: offer to send it with `send_feedback`. Show the user the text first, and send it only after they say yes; it goes to the ConquerStyles team.

## What you can make, and which skill does it
| The user wants | Skill |
|---|---|
| Their look saved from a site, code, pictures or a file | `style-from-site-or-file` |
| A brand from nothing | `brand-kit` |
| A page, a section, a site, an app screen | `build-in-my-style` |
| A site from pieces they have collected | `build-from-collection` |
| An existing page in another look | `rebrand-reskin` |
| Generic-looking work made better | `anti-slop` |
| WordPress, Shopify, or Figma, Framer and Webflow | `wordpress-theme`, `shopify-theme`, `figma-framer-webflow` |
| A phone app's theme | `mobile-app-theme` |
| Every AI tool in a project keeping to the style | `style-in-project-rules` |
| A page that shows the brand to others | `brand-guide` |
| Decks, documents, social posts, emails, charts | `decks-in-my-style`, `docs-and-pdf`, `social-and-ads`, `email-in-my-style`, `charts-and-diagrams` |
| Link pictures and icons, a launch film, store pictures | `share-images-and-icons`, `launch-films-and-screenshots` |
| A site checked before launch | `launch-check` |
| Words, prices and posts changed | `content-cms` |
| Forms, visitor numbers, A/B tests | `forms-analytics-abtests` |
| A warning when the site is down, a status page | `uptime-and-status-page` |
| A desktop or phone app delivered: updates, paid keys, testers | `ship-an-app` |
| A database behind sign-in, a waitlist or billing | `database-recipes` |

Do not read the table out. Name the two or three that fit what the user does.

Other way, when `account_status` does not answer: work with what your tool list has, say that the account could not be read just now, and take nothing that costs credits.

## Self-check
1. Every fact about the plan, the credits or a tool came from `account_status` or `docs_search` in this chat, not from memory.
2. The user knows one clear next step.

## Tell the user
- Where they stand, in two or three lines.
- What you suggest to do first, and why.
- What is off, whether they can turn it on and where, and what you can do meanwhile.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
