---
name: ship-an-app
description: Deliver a desktop or mobile app with ConquerStyles Ship. Use for update feeds, staged releases, licence keys, trials, feature flags, beta testers, a download page or crash reports for Electron, Tauri, Expo, React Native, Capacitor, Flutter desktop or native macOS apps.
---

# Ship an app

Releases that reach users step by step, and can be stopped.

## When to use
- An app needs updates, a download page, licences, flags or beta testers.
- A release is out and the user asks how it is doing.

## Before you change anything
Everything below that changes an app reaches real people: publishing, a wider share, taking a release back or stopping updates, a flag, a trial, a licence issued or revoked, an invitation, who may use the beta channel, connecting a payment service. Say what will happen, to which app and to how many users, and do it only after the user says yes to that one step. A yes to a release at 10 percent is not a yes to 100. If nobody answers, prepare everything and leave the step to them.

## Steps
1. The app: `ship_apps` lists them. New: `action` create with `name` and `framework`. The reply gives the public key and the feed addresses; put them into the app's updater and licence check the way the framework's own guide says.
2. A signing key for Expo: `ship_apps` with `action` expo_key gives the page where the user enters it. Never ask for a private key, a signing secret or a webhook secret in the chat, and never write one into a file.
3. A release: put the built files at an https address, then `ship_release` with `action` publish, `app_id`, `version`, `files` and `notes`. Start small with `rollout_pct`, for example 10. Write the notes for users: what is new, in plain words. Over-the-air updates may change scripts and assets only, never native code.
4. Watch: `ship_health` with `app_id` shows crashes; `action` adoption, downloads or stats shows the rest. When it is quiet, ask, then raise the share with `ship_release`, `action` rollout and `rollout_pct`.
5. Something is wrong: `ship_release` with `action` pause and `paused` true holds one release back. `action` yank takes it out of every feed. `ship_apps` with `action` update and `paused` true stops all updates of the app. Name the one you advise and why, and do it on the user's yes.
6. Licences: `ship_licences` with `action` issue, `app_id`, `email` and `tier` makes a key; `send` true emails it to the buyer. `action` revoke with `licence_id` stops a paying customer's app at the device's next check. Sales through a payment service: `action` payments with `app_id` and `provider` gives the webhook address and the page where the user enters the secret. Say before you do it that from then on every purchase sends the buyer a licence key by email, and a refund revokes it. Trials: `action` trial with `trial_days`.
7. Flags: `ship_flags` with `action` set, `app_id`, `key`, `value`, and `rollout_pct` or `rules`. `action` read shows what one device would get. A flag steers a feature; it protects nothing.
8. Beta testers: `ship_testers` with `action` invite and `emails` sends each one an email; `action` access says who may use the beta channel.
9. The download page in the user's style: `ship_apps` with `action` update and `site`. Its tokens are the values from `get_style`.

Other way, without these tools: use the updater the framework already has, with a feed file on the user's own host; publish the release notes as a page in the style; keep the old version's file so a bad release can be taken back.

## Self-check loop
1. `ship_release` with `action` get: the version, the channel, the share and every platform's file are right.
2. Open each file's address: it downloads, and its size matches.
3. Update one real installation from the version before. Then ask whether to raise the share.
4. After a day, `ship_health`: no new crash group for this version.

## Tell the user
- What was published, for which systems, and to what share of users.
- How to stop it, in one sentence.
- What is left for them: signing, a store's review, a key to enter in the app.

## Credits, missing tools and refusals
- Before a job that takes credits, call `account_status` (it costs nothing) and tell the user what the job will take and how many credits are left. Never guess a price, a limit or what a plan has.
- A tool's description says it is switched off: it is off for everybody for now, and nothing the user does turns it on. Say so, and take the way this skill marks "Other way".
- A tool you need is not in your list: call `account_status` and tell the user what it says about it. If the tool belongs to a group that is off, the user turns the group on in the ConquerStyles app under Connect your AI, "Tools your AI has", and a new chat then has it; they do not have to change the connector's address. Meanwhile take the "Other way".
- A reply says `needs_confirm`: nothing was taken. Tell the user its `cost` and `balance`, and send `confirm` true, in the call its `next` names, only after they say yes. If nobody is there to say yes, do not confirm for them.
- Any other refusal: give the user its `message` as written and do what its `next` says, but never spend credits they have not agreed to.
- Something is not part of the user's plan: say only that, and give https://conquerstyles.com/pricing/ if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
