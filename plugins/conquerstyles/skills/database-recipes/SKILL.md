---
name: database-recipes
description: Put a database behind a flow with ConquerStyles' Supabase recipes. Use when a sign-in, waitlist, contact form, newsletter, dashboard or billing screen needs real data, tables, row-level security, a typed client, or the server side of payments with Stripe, Paddle or Polar.
---

# Database recipes

The screens are there; this puts real, safe data behind them.

## When to use
- A sign-in, waitlist, contact, billing or dashboard screen that still shows sample data.
- A Supabase project that needs tables and access rules for one of these.

For a form without any database, use the forms-analytics-abtests skill.

## Steps
1. Settle the `flow`: auth, waitlist, contact-newsletter, billing or dashboard-data. If the screens come from a ConquerStyles kit, send `kit` with its id instead; the reply names its recipe.
2. `backend_recipe` with `flow` (or `kit`). For billing add `provider`: stripe, stripe-managed-payments, paddle, polar or lemon-squeezy-migration. If the user has not chosen one, explain the difference that matters: with some the user is the seller and handles sales tax, with others the provider is.
3. Read the whole reply before you write anything: its `tables`, its `files`, the steps, the values the project needs, and `self_check`. Compare the tables with what the database already has. Change names where they would collide, in every file.
4. Write the files into the project where it keeps such things. Follow the steps of the reply in their order.
5. Values: the reply says which ones may be in the browser and which stay on the server. The key that opens every row never goes in the browser. The user enters keys in their own project settings; never ask for one in the chat, and never write one into a file.
6. Applying the tables: first to a test copy, never first to the live database. If you have no access of your own, give the user the file and the place in their Supabase dashboard where it goes. Applying it to live data is their decision, after a backup.
7. Connect the screens: replace the sample data with the client from the recipe. Keep the loading, empty and error states.

Other way, without `backend_recipe`: write it yourself to the same rules. Every table has row-level security on. People read and change only their own rows. A public form may add a row and read none. A message from the payment service is checked for its signature before anything else is done with it. Then go through the self-check.

## Self-check loop
1. Run the tests that came with the recipe; every line must pass.
2. Go through each item of `self_check` in the reply. Ask the user to run Supabase's own security and performance advisors in their dashboard and to paste what they say; fix every error.
3. Sign in as two test users: each sees only their own rows. Signed out, nothing can be read.
4. Search the built site for the name of the key that opens every row: it is not there.
5. For billing, go through one purchase, one renewal and one cancellation in the provider's test mode.

## Tell the user
- Which tables were made and who can read what, in plain words.
- Which keys they must enter, and where.
- What is applied and what only exists as a file.
- That nothing was applied by ConquerStyles, and that it holds none of their keys.
