---
name: ship-an-app
description: Deliver a desktop or mobile app with ConquerStyles Ship. Use for update feeds, staged releases, paid keys, trials, feature flags, beta testers, a page where people get the app, or crash reports for Electron, Tauri, Expo, React Native, Capacitor, Flutter desktop or native macOS apps.
---

# Ship an app

Releases that reach users step by step, and can be stopped.

## When to use
- An app needs updates, a page where people get it, paid keys, flags or beta testers.
- A release is out and the user asks how it is doing.

## Before you change anything
Everything below that changes an app reaches real people: publishing, a wider share, taking a release back or stopping updates, a flag, a trial, a paid key issued or revoked, an invitation, who may use the beta channel, connecting a payment service. Say what will happen, to which app and to how many users, and do it only after the user says yes to that one step. A yes to a release at 10 percent is not a yes to 100. If nobody answers, prepare everything and leave the step to them.

## Steps
1. The app: `ship_apps` lists them. New: `action` create with `name` and `framework`. The reply gives the public key and the feed addresses; put them into the app's updater and its check of paid keys the way the framework's own guide says.
2. Signed updates for Expo: `ship_apps` with `action` expo_key gives the page where the user enters the key that signs them. Never ask in the chat for a key or a password of any service, and never write one into a file.
3. A release: put the built files at an encrypted public address, then `ship_release` with `action` publish, `app_id`, `version`, `files` and `notes`. Start small with `rollout_pct`, for example 10. Write the notes for users: what is new, in plain words. Over-the-air updates may change scripts and assets only, never native code.
4. Watch: `ship_health` with `app_id` shows crashes; `action` adoption or stats shows how many use which version. When it is quiet, ask, then raise the share with `ship_release`, `action` rollout and `rollout_pct`.
5. Something is wrong: `ship_release` with `action` pause and `paused` true holds one release back. `action` yank takes it out of every feed. `ship_apps` with `action` update and `paused` true stops all updates of the app. Name the one you advise and why, and do it on the user's yes.
6. Paid keys: the Ship tool for them is the one in your list whose description begins with the keys an app checks offline; that description names its fields. Its action issue makes a key for one app, one email address and one tier, and can email it to the buyer. Its action revoke, with the key's own id, stops a paying customer's app at the device's next check. Sales through a payment service: its action payments, with the app and the service's name, gives the address that the payment service is to notify, and the page where the user enters that service's key. Say before you do it that from then on every purchase sends the buyer a key by email, and a refund revokes it. Trials: its action trial, with the number of days.
7. Flags: `ship_flags` with `action` set, `app_id`, `key`, `value`, and `rollout_pct` or `rules`. `action` read shows what one device would get. A flag steers a feature; it protects nothing.
8. Beta testers: `ship_testers` with `action` invite and `emails` sends each one an email; `action` access says who may use the beta channel.
9. The page where people get the app, in the user's style: `ship_apps` with `action` update and `site`. Its tokens are the values from `get_style`.

Other way, without these tools: use the updater the framework already has, with a feed file on the user's own host; publish the release notes as a page in the style; keep the old version's file so a bad release can be taken back.

## Self-check loop
1. `ship_release` with `action` get: the version, the channel, the share and every platform's file are right.
2. Open each file's address: the file arrives whole, and its size matches.
3. Update the app on one real device from the version before. Then ask whether to raise the share.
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
- Something is not part of the user's plan: say only that, and name the pricing page of the ConquerStyles website if they ask what the plans hold. List no plans or prices, advise none, and send nobody to a page where a plan is bought. If a reply does one of these, leave that part of it out.
- Never stop and wait for an answer that may not come. Finish with what is free or already theirs, and list in your summary what you left out and what it would take.
