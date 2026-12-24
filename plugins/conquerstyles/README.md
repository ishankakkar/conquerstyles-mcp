# ConquerStyles plugin

One consistent style across everything your AI makes. This plugin connects your AI to the hosted ConquerStyles MCP server (you sign in in the browser when your AI asks) and adds skills that tell your AI how to use it well. The skills are text only: they run no program of their own. The catalogue, rules and checks stay on the ConquerStyles server.

## Skills
- **start-here**: where you stand, what is switched on, and what your AI can make for you

Your style
- **style-from-site-or-file**: save a look from your own code, a website, pictures or a brand book
- **brand-kit**: make a brand from nothing
- **brand-guide**: a page that shows your brand to others
- **style-in-project-rules**: your style as rules every AI tool in a project reads

Sites and apps
- **build-in-my-style**: pages and screens from finished pieces and kits
- **build-from-collection**: a site from the pieces you collected
- **rebrand-reskin**: an existing site or app in another look
- **mobile-app-theme**: your style as the theme of a phone app
- **wordpress-theme**, **shopify-theme**, **figma-framer-webflow**: your style on those platforms
- **database-recipes**: a safe database behind sign-in, a waitlist, a form or billing
- **anti-slop**: strip generic AI design tells

Everything else in the same style
- **decks-in-my-style**, **docs-and-pdf**, **social-and-ads**, **email-in-my-style**, **charts-and-diagrams**

Launch and after
- **launch-check**: check a site or app before launch
- **share-images-and-icons**: link pictures, favicon, app icons and web manifest, drawn by your AI
- **launch-films-and-screenshots**: launch films, square clips and store screenshots, made on your side
- **content-cms**: change words, prices, lists and posts
- **forms-analytics-abtests**: forms, privacy-friendly analytics and A/B tests
- **uptime-and-status-page**: a warning when your site is down, and a public status page
- **ship-an-app**: updates, licences, flags and beta testers for desktop and phone apps

## Plans
You need a ConquerStyles account. What each plan holds and costs is on https://conquerstyles.com/pricing/. Ask your AI what your account has: the server answers that, never the plugin.

## Keys and sign-in
- You sign in to ConquerStyles in your browser (OAuth) when your AI first connects. Your AI never sees your password, and the plugin stores no keys.
- The plugin never asks for, reads or passes a key or secret for any other service. Settings that need another service's key (such as Cloudflare Turnstile for forms, a payment service or a signing key) are entered by you in the ConquerStyles app, not through your AI.

## Where data goes
- **ConquerStyles** (mcp.conquerstyles.com and api.conquerstyles.com) receives:
  - your requests, and usage records for your account;
  - the styles, brands, items and collections you save;
  - what your AI sends to be read or checked: the text of a stylesheet or theme file, a page, a picture, a document, or your site's content file;
  - what visitors type into a ConquerStyles form you add to your site, which can hold names and email addresses, and is kept for you to read, export and delete;
  - what you set up for watching a site or shipping an app: addresses to check, release files and notes, licence buyers' and testers' email addresses, and crash reports from people who agreed to send them;
  - feedback, when you agree to send it.
- **Analytics**: the snippet you add to your own site sends privacy-friendly visit counts to ConquerStyles, without cookies or personal profiles. Pages your AI takes from ConquerStyles already hold it when your account has a site there; ask your AI to leave it out if you do not want it.
- **Public addresses you name**: the domain, launch and uptime checks open your site as any visitor could. They never sign in and never send a form.
- **Emails ConquerStyles sends**:
  - to you, from the start: a message for each contact form entry, and an alert when a watched site goes down or a domain or certificate runs out. You can switch both off.
  - to people you name, when you ask for it: a licence key, a beta invitation.
  - to your buyers: once you have connected a payment service to an app, each buyer is emailed a licence key by itself.
- **Your own accounts on other services**, only when you ask for that skill's output there, and only by your own hand and sign-in: your Shopify store, WordPress site, Figma, Framer or Webflow project, Supabase project, payment service, or Google Slides and Google Docs.

The skills send your data nowhere else. See the [privacy policy](https://conquerstyles.com/legal/privacy/).

## Help
[Getting started](https://conquerstyles.com/docs/getting-started/) and [support](https://conquerstyles.com/support/).
