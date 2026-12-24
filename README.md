# ConquerStyles MCP server

**One consistent style and design system across everything you and your AI make.**

ConquerStyles is a hosted remote MCP server. Connect it to Claude, ChatGPT, Cursor, Codex, VS Code, Windsurf, Gemini CLI or any MCP client, and your AI can:

- **find** finished, premium web pieces, signature heroes and complete site and app kits;
- **get** their exact files (HTML, CSS, JS, and React, Vue 3 and Svelte 5 components where the catalog has them);
- **restyle** any of them to one saved style, so every page, app screen, share image and export looks like one product;
- check its own work against a rules checklist, measure the site and keep improving it.

You reach ConquerStyles only through the hosted server. Nothing is installed and no code or data ships to you beyond what your AI asks for. **You need a ConquerStyles account; a free one is enough to start.** What each plan holds and costs is on the pricing page of the ConquerStyles website.

```
https://mcp.conquerstyles.com/mcp
```

- Website: https://conquerstyles.com
- Docs: https://conquerstyles.com/docs/getting-started/
- Connect your AI: https://conquerstyles.com/mcp/
- Tool reference: https://conquerstyles.com/docs/mcp-tools/
- Official MCP Registry name: `com.conquerstyles/mcp`

This repository holds the public connection details (this README, `server.json`, `gemini-extension.json` with `GEMINI.md`, `glama.json`) and the Claude plugin with its skills ([plugins/conquerstyles](plugins/conquerstyles/)). The ConquerStyles service and catalog are not part of it.

---

## Contents

- [Claude plugin (skills)](#claude-plugin-skills)
- [What it covers](#what-it-covers)
- [Connect your AI](#connect-your-ai)
- [Tools](#tools)
- [How to use it](#how-to-use-it)
- [Example prompts](#example-prompts)
- [Quality: what your AI checks itself against](#quality-what-your-ai-checks-itself-against)
- [Output formats and integrations](#output-formats-and-integrations)
- [Analytics and A/B tests](#analytics-and-ab-tests)
- [Before launch](#before-launch)
- [Content](#content)
- [Ship Kit for apps](#ship-kit-for-apps)
- [Privacy and safety](#privacy-and-safety)
- [FAQ](#faq)
- [Support](#support)

---

## Claude plugin (skills)

This repository is also a Claude plugin marketplace. The plugin adds the ConquerStyles connection and a set of skills: where you stand and what is switched on, saving a style, making a brand, building pages, re-skinning, WordPress, Shopify, Figma, Framer and Webflow, decks, documents, social posts, emails, charts, share images, launch films, launch checks, content, forms and analytics, uptime, app releases and more.

```
/plugin marketplace add ishankakkar/conquerstyles-mcp
/plugin install conquerstyles@conquerstyles
```

The whole list, and where your data goes: [plugins/conquerstyles](plugins/conquerstyles/).

---

## What it covers

| Area | What your AI can do |
|---|---|
| **Catalog** | Search 2,000+ finished pieces (heroes, sections, components, backgrounds, motion, charts), signature heroes, multi-page templates, **site kits** for whole sites and **flow kits** for app screens, emails, legal pages and launch media. Every entry has a public preview page on conquerstyles.com. |
| **Styles** | Save a style from your own site's or app's code, or from a look you show your AI; make a brand from nothing (palette, type pairing, wordmark, icon); save, version, rename and organise styles, per client if you work for several. |
| **Restyle** | Put any style on any piece or kit. Only colour and type values change; structure, scripts and motion stay exactly as made. Open-licence font files ship with the package. |
| **Build** | Collect pieces into collections and get a full build plan: base kit, pages, sections in order, the restyled code of each pick, swap options, gaps and the rules checklist, for HTML, React, Vue, Svelte or WordPress. |
| **Backend recipes** | Supabase recipes for auth, waitlists, contact and newsletter, billing and dashboard data: migrations, row-level security, seed data, tests, a typed client and billing handlers for Stripe, Paddle, Polar and others. |
| **Self-checks** | Page checks, change checks with style drift, and domain checks. All are advice for your AI, never a gate. |
| **Launch pictures and films** | Your AI draws the share images, icons, store screenshots and launch films itself, in your style, on your side. ConquerStyles gives the style, the designed frames (the Launch media kit) and the step-by-step skills; it makes no pictures or films on its servers. |
| **Hosted forms** | Contact, newsletter, waitlist (with referral codes and place in line) and generic forms for static sites, with spam protection and CSV export. |
| **Analytics and A/B tests** | Privacy-first, cookie-free analytics that knows which catalog section is which, and tests that swap a weak section for another piece or compare two headlines. |
| **Uptime** | Checks on your site, alerts, domain and certificate expiry, and a public status page in your style. |
| **Ship Kit** | Update feeds, staged rollouts, a kill switch, offline licence keys, flags, beta testers and crash reports for desktop and mobile apps. |
| **Exports** | Design tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow, mobile app themes, Office templates, a shareable style guide, builder paste-ins and agent rule packs. A kit in your style also comes as a WordPress theme. |
| **Account** | Account status, connected apps, saved items, collections, community pieces, notifications, weekly drops, docs search and feedback. |

**Not every tool is on from the start.** To keep your AI's tool list short, it begins with the design tools. Analytics and forms, Launch, Uptime and Ship are groups you turn on in the ConquerStyles app, under Connect your AI. Some tools and exports depend on your plan, and taking an item for the first time takes credits. Your AI can ask `account_status` at any time what your account has, what an item takes and what is left.

---

## Connect your AI

There are two ways to sign in:

- **OAuth sign-in** for apps that support it (claude.ai, Claude Desktop, ChatGPT). Give the app the address and sign in to ConquerStyles when asked. No key needed.
- **A key** for coding tools, sent as `Authorization: Bearer <key>`. Sign in at https://conquerstyles.com/mcp/ and choose **Create a key**. The key is shown once: keep it like a password and never commit it. You can revoke it at any time.

Every tool needs a signed-in account. Without one you can look at every entry on conquerstyles.com.

Below, put your key where it says `YOUR_KEY`.

### claude.ai and Claude Desktop

Open the Connectors directory, search for **ConquerStyles** and choose Connect. Or: Settings → Connectors → Add custom connector, address `https://mcp.conquerstyles.com/mcp`. Sign in to ConquerStyles when asked.

### ChatGPT

Settings → Apps and Connectors → Advanced → turn on Developer mode → Create. Enter `https://mcp.conquerstyles.com/mcp`, choose OAuth and sign in to ConquerStyles.

### Claude Code

macOS and Linux:

```
claude mcp add --transport http --scope user conquerstyles https://mcp.conquerstyles.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

Windows PowerShell (PowerShell splits `--header`, so use `add-json`):

```
claude mcp add-json --scope user conquerstyles '{\"type\":\"http\",\"url\":\"https://mcp.conquerstyles.com/mcp\",\"headers\":{\"Authorization\":\"Bearer YOUR_KEY\"}}'
```

Check with `/mcp` in Claude Code.

### Codex

Codex reads the key from an environment variable, so it never sits in a file.

```
codex mcp add conquerstyles --url https://mcp.conquerstyles.com/mcp --bearer-token-env-var CONQUERSTYLES_KEY
```

Then set `CONQUERSTYLES_KEY` (macOS: `echo 'export CONQUERSTYLES_KEY="YOUR_KEY"' >> ~/.zshrc`; Linux bash: `~/.bashrc`; Windows: `setx CONQUERSTYLES_KEY "YOUR_KEY"`) and open a new terminal. Check with `codex mcp list`.

### Cursor

One click: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=conquerstyles&config=eyJ1cmwiOiJodHRwczovL21jcC5jb25xdWVyc3R5bGVzLmNvbS9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgWU9VUl9LRVkifX0%3D), then replace `YOUR_KEY` in Cursor Settings → MCP. Or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "conquerstyles": {
      "url": "https://mcp.conquerstyles.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### VS Code (Copilot agent mode)

Create `.vscode/mcp.json` in your project (or run **MCP: Open User Configuration** for every project). VS Code asks for the key once and keeps it in its secure store.

```json
{
  "servers": {
    "conquerstyles": {
      "type": "http",
      "url": "https://mcp.conquerstyles.com/mcp",
      "headers": { "Authorization": "Bearer ${input:conquerstyles-key}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "conquerstyles-key", "description": "ConquerStyles key", "password": true }
  ]
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`, then press Refresh in the MCP panel:

```json
{
  "mcpServers": {
    "conquerstyles": {
      "serverUrl": "https://mcp.conquerstyles.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### Gemini CLI

Install the extension from this repository:

```
gemini extensions install https://github.com/ishankakkar/conquerstyles-mcp
```

Or add the server yourself (macOS and Linux):

```
gemini mcp add --scope user --transport http conquerstyles https://mcp.conquerstyles.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

On Windows, add an `mcpServers` block with `"httpUrl": "https://mcp.conquerstyles.com/mcp"` and the same header to `%USERPROFILE%\.gemini\settings.json`. Check with `/mcp`.

### Lovable, v0, Bolt, Replit and other app builders

Where the builder lets you add a custom MCP server or connector, give it `https://mcp.conquerstyles.com/mcp` with OAuth or your key. Where it does not, ask any connected AI for a paste-in: `export_style` with `kind: "paste-in"` and `target` set to `lovable`, `v0`, `bolt`, `replit`, `figma-make`, `stitch`, `framer` and others returns your style cut to fit that builder's instruction box.

### Any other MCP client

Use the streamable HTTP transport at `https://mcp.conquerstyles.com/mcp` with an `Authorization: Bearer YOUR_KEY` header, or OAuth where the client supports it.

**Check it works:** ask your AI *"List the ConquerStyles tools you can use."* If they are missing, check the key is current and the address ends in `/mcp`.

---

## Tools

Tools your account cannot use are left out of your AI's list. A tool can be switched off for a time; its description then says so, and the skills name another way.

### Catalog

| Tool | What it does |
|---|---|
| `find` | Search pieces, signature heroes, templates, kits, motion and palettes in plain words; returns a varied shortlist with previews to choose from. With a style, the closest kits come first. |
| `get` | The exact files of one entry, with its token map (which variables each colour and type role sets) and slots (sample copy and images to replace). A large package comes as a file list, fetched in a few calls. |
| `restyle` | The same entry in your style; only colour and type values change. Also as a WordPress theme or plugin. |
| `list_templates` | Older listing of templates and signature heroes; `find` covers it. |
| `get_template` | Older delivery of a template or signature hero; `get` covers most. |
| `community_list` | Browse community-made pieces, newest first. |
| `community_submit` | Submit your own piece to the community library, after a preview and your yes. |
| `community_report` | Report a community piece that breaks the rules. |

### Styles and brands

| Tool | What it does |
|---|---|
| `style_from_code` | Save a style from the code of a site or app you have: stylesheets, a Tailwind config or a component library's theme. Says which name each value was read from. |
| `style_from_file` | Save a style from a brand book, brochure or deck (PDF, DOCX, PPTX), an HTML export, or one to three pictures. Can be switched off for a time. |
| `style_from_site` | Save a style from a finished reading of a site's design. Not open yet: no reading of a site can be started today. |
| `crawl_status` | Status of a site reading. Not open yet. |
| `crawl_result` | Read a finished site reading. Not open yet. |
| `reference` | Measure pictures or a PDF as a style reference. |
| `reference_judged` | Save the choices made on such a reference as a style. |
| `get_definitions` | The definitions of the choices of a reference. |
| `extract_image` | Measure pictures: palette, tone, grain, negative space and more. |
| `make_brand` | A brand from nothing: palette in light and dark, type pairing, outlined SVG wordmark, square icon and BRAND.md, saved as a style. |
| `save_style` | Save a style object you edited by hand. |
| `get_style` | Read a saved style's values and spec. |
| `list_styles` | List saved styles. |
| `new_version` | A new version of a style with changes; the earlier one is kept. |
| `rename_style` | Rename a saved style. |
| `delete_style` | Delete a saved style for good (built pieces are unchanged). |
| `list_clients` | Your clients and the styles kept for each, so "use Acme's style" just works. |
| `export_style` | A style as files for other tools. See [Output formats](#output-formats-and-integrations). |

### Collections and building

| Tool | What it does |
|---|---|
| `collections` | List your collections, open one, or list pieces you liked. |
| `get_collection` | One collection: purpose, style, base kit, pieces per slot, your picks and fit notes. |
| `collection_add` | Add a piece or kit to a collection. |
| `collection_remove` | Take one out. |
| `build_from_collection` | The full build plan: pages, sections in order, restyled code per pick, swap options, gaps, site-wide finish and the rules checklist. |
| `post_collection_results` | Record the built page's address on the collection. |
| `backend_recipe` | A Supabase recipe for auth, waitlist, contact-newsletter, billing or dashboard-data. Nothing is applied for you and no database credentials are asked for. |
| `content_model` | The content model of a site that keeps its words in a content file: every field with label, type, limit and current value. |
| `content_edit` | Edit that content file from a plain request, without touching the design. |

### Checks

| Tool | What it does |
|---|---|
| `check_page` | Check a page's HTML and CSS against the copy and design rules; each fail names the element and a fix. |
| `check_changes` | Compare a changed page with the one before: new and fixed problems, and style drift with the nearest token. Send the text of both; it opens no address. |
| `check_image` | Check a picture against a style that was made from pictures. |
| `launch_check` | Launch readiness from 0 to 100 with a fix per check (group Launch). Can be switched off for a time. |
| `launch_audit` | The longer audit, with the phone layout, speed and broken links (group Launch). Can be switched off for a time. |
| `domain_doctor` | DNS, HTTPS, mail records and headers, each fail naming the exact record to add (group Launch). |

### Analytics, forms and A/B tests (group Analytics and forms)

| Tool | What it does |
|---|---|
| `analytics_sites` | List or add your sites; returns the tag and where it goes, and checks that visits arrive. |
| `analytics_report` | One site's report: traffic, sources, sections, funnels, scroll and click maps, vitals, revenue and more. |
| `analytics_insights` | A short ranked list of what to fix. |
| `propose_swap` | Catalog pieces to try in place of a weak section. |
| `start_ab_test` | Test a section against another piece, or two values such as headlines. Cookie-free split. |
| `ab_test_status` | Read your tests, each with a plain verdict. |
| `conclude_ab_test` | End a test and get the winner's files or value. |
| `forms` | Hosted forms for static sites: the endpoint and a ready HTML form. A spam-protection key is entered in the app, never in a chat. |
| `form_submissions` | Read or export what a form received. |

### Uptime (group Uptime)

| Tool | What it does |
|---|---|
| `uptime_checks` | List a site's checks with their state. |
| `uptime_add_check` | Add a check. |
| `uptime_update_check` | Change or pause one. |
| `uptime_remove_check` | Delete one with its history. |
| `uptime_run_check` | Run one now. |
| `uptime_settings` | Read the alert settings. |
| `uptime_alerts` | Set where alerts go. |
| `uptime_status_page` | Read or publish the status page. |
| `domain_expiry` | When the domain and the certificate run out. |

### Ship Kit (group Ship)

| Tool | What it does |
|---|---|
| `ship_apps` | Your apps: update feeds, minimum version, kill switch, trials, download page in your style. |
| `ship_release` | Publish a release and steer it: staged rollout, pause, yank, notes, package-manager files. |
| `ship_licences` | Offline-checked licence keys: issue, revoke, trials, team licences, payment webhooks. |
| `ship_flags` | Feature flags and remote config. |
| `ship_testers` | Invite and manage beta testers. |
| `ship_health` | Crash groups, launches, downloads and adoption from opt-in reports. |

### Account and help

| Tool | What it does |
|---|---|
| `account_status` | Plan, credits left, what an item takes and what your account does not have. |
| `connections_list` | Your keys and connected apps with when each was last used (never shows a secret). |
| `my_items` | List or read pieces you saved to your account. |
| `save_my_item` | Save your own piece of code as a private item. |
| `notifications` | Your notifications, newest first. |
| `whats_new` | Weekly drops and the changelog. |
| `docs_search` | Search the docs and guides. |
| `send_feedback` | Send feedback to the ConquerStyles team. |

Full inputs for every tool: https://conquerstyles.com/docs/mcp-tools/

---

## How to use it

1. **See where you stand.** `account_status` says what your account has and what is left.
2. **Set the style once.** Read it from your own code (`style_from_code`) or make one (`make_brand`). For a site or a picture you can only look at, your AI writes down its colours, faces and corner radius as a short stylesheet and sends that. If the look is not yours, say `is_own_brand: false`: it is then followed without copying brand assets or exact fonts.
3. **Start from a kit, not a blank page.** `find` with your `style_id` puts the closest kits first. `get` returns the files as made, `restyle` the ones your style changes.
4. **Fill slots, keep structure.** Replace the copy and images marked as slots with real content. Keep the structure, scripts and motion; change look only through the style's tokens.
5. **Use one style everywhere.** Pass the same `style_id` (or `client`) to `restyle` and `start_ab_test`, and as `id` to `export_style`. Share images, icons and films are drawn by your AI from the values in `get_style`.
6. **Check, fix, recheck.** Run `check_page` on what you built, and `check_changes` with your `style_id` on what you changed, with the old page as the baseline.
7. **Measure and improve.** Add analytics with `analytics_sites`, read `analytics_insights`, and swap weak sections with `propose_swap` → `start_ab_test` → `conclude_ab_test`.
8. **Ask before spending.** If a reply asks for a yes (`needs_confirm`), tell the user the cost and what is left, and send `confirm: true` only after they agree. A refusal is final for that call: finish with what is free or already yours and say what was left out.

Tips for your AI:

- When a reply says `complete: false`, call again with `file` set to each line of `fetch_plan`.
- `client: "Acme"` works in place of a `style_id` on most style tools.
- Every check is advice. Report what is still wrong instead of hiding it.
- Unsure how something works? `docs_search` answers from the docs.

---

## Example prompts

- "Use ConquerStyles. Save the look of this project's stylesheet as *Studio*. Then build me a landing page for a ceramics school from the closest kit, in that style."
- "I have no brand yet. Make one for a bike repair shop called Spoke, show me three wordmark options, and save the one I pick."
- "Here are two screenshots of our brand book. Save that look as my style and write it into the project as a Tailwind v4 theme."
- "Find a pricing section with a calm, editorial mood and restyle it to my saved style as a React component."
- "Add a sign-in, empty, loading and error screen to my app from a flow kit, restyled to Acme's style."
- "Give me the Supabase recipe for a waitlist with referral codes, and a hosted waitlist form I can drop into the kit."
- "Check the pages you just built with `check_page`, fix every problem, then check again."
- "Compare the page I changed with the version before and tell me what got worse, including any style drift."
- "Is my site ready to launch? Check it and give me the fixes as code."
- "Draw the share images, favicons and manifest for these five pages in my style, then make a 20-second launch film from the Launch media kit."
- "Which section on my homepage are people leaving at? Propose a replacement and start an A/B test."
- "Change the six-week course price to 260 and add a changelog entry for the new export."
- "Export my style as an agent pack for Cursor so it follows the style without the server."
- "Set up update feeds and licence keys for my Tauri app and publish 1.2.0 to 10 percent of users."

---

## Quality: what your AI checks itself against

ConquerStyles does not gate or grade your work on a server. It delivers a self-sufficient style plus a rules checklist, and your AI checks its own output against them and fixes what fails. Every check returns the element, a plain fix, and the tool or catalog piece that helps.

**The three rules nothing gets past**

1. **The layout holds** at phone, tablet, laptop and desktop widths (390, 768, 1024 and 1440 px): no overlaps, no sideways scroll, edges that line up, comfortable tap targets.
2. **Text stays readable**: contrast holds in light and dark, on every colour the style uses.
3. **Nothing is a placeholder**: no grey boxes or filler text. Every part shows real content, or it is not drawn.

**The usual AI look, kept to a budget**: not banned, used only where it earns its place:

- no default gradient text or glowing buttons unless the style is built on them;
- plain words: stock marketing phrases and vague button labels are flagged;
- motion with a reason, not faded onto every section;
- eyebrow labels, italic accents and pill badges only where the style or you ask for them, one way of stressing words, and no layout repeated down the page.

**Style fidelity** (`check_changes` with a style): colours, faces, radius and spacing off the style's tokens or spacing grid are reported as drift, each with the nearest token to use.

---

## Output formats and integrations

Code comes as HTML, CSS and JS, with **React**, **Vue 3** (script setup) and **Svelte 5** (runes) components where the catalog has them. `restyle` with `format: "wordpress"` gives a kit in your style as a **WordPress block theme**, or one section as a block-pattern plugin. `export_style` turns a style into:

| Target | What you get |
|---|---|
| **Design tokens** | DTCG tokens and app tokens; every token carries a use line and a do-not line |
| **Tailwind** | a v4 `theme.css` with an `@theme` block and the other mode as a `data-theme` override, plus a v3 config |
| **DESIGN.md** | the whole style as one Markdown file |
| **Figma** | Tokens Studio JSON for Figma variables and styles, light and dark, with a roles map |
| **Framer** | colour and text styles, light and dark, a tokens code component, and a paste-in for Framer's AI |
| **Webflow** | variables and utility classes, to enter in the Variables panel |
| **Mobile app themes** | Expo, NativeWind, Uniwind, Unistyles, Tamagui and Flutter `ThemeData`, light and dark; also from a kit's own look |
| **Builder paste-ins** | the style cut for v0, Lovable, Bolt, Figma Make, Stitch, Framer, Replit, Cursor, Windsurf, Copilot, Aider, Continue, Cody or a chat |
| **Agent pack** | an offline bundle plus the rule files coding agents read on their own, for Claude, Codex, Cursor, Cline, Copilot, Windsurf and Gemini |
| **Offline bundle** | STYLE.md, definitions, tokens and CSS, and the checklist in one bundle |
| **Style guide** | a page that shows the style drawn as its own guide, with a public link if you want one |
| **Office** | Word templates and starters, PowerPoint templates and a pitch deck that also imports into Google Slides |

Backend and services: Supabase recipes; billing handlers for Stripe, Stripe managed payments, Paddle, Polar and a Lemon Squeezy migration (Next.js route handlers and Cloudflare Workers); hosted forms with optional Cloudflare Turnstile; Google Search Console in analytics.

---

## Analytics and A/B tests

Privacy-first analytics with one script tag and no cookies, built to know your design: reports name the catalog section people reach, leave or rage-click at.

- **Traffic**: pages, sources, channels (including AI assistants), countries, cities, regions, networks, devices, landing and exit pages, three-step paths, realtime.
- **Behaviour**: section funnels, scroll maps, click maps by screen width, rage and dead clicks, form field drop-off (field names only), web vitals, returning visitors.
- **Search and AI**: Google Search Console queries and landing pages, SEO site checks, AI crawler visits and AI-assistant referral trends.
- **Revenue**: revenue, MRR and churn, net revenue, revenue by first and last channel and by section and A/B variant, from Stripe, Paddle, Lemon Squeezy, Freemius, Gumroad, Polar, Shopify and many other providers, or a webhook or CSV. Channel earnings, affiliate platforms, a built-in `?ref=` tracker and deal-site reports.
- **Change notes**: restyles, content edits and tests file a note on the site's timeline, so reports show before and after.
- **Close the loop**: `analytics_insights` → `propose_swap` → `start_ab_test` → `ab_test_status` → `conclude_ab_test`. The winner comes back as restyled files.

---

## Before launch

Your AI goes through the pages with `check_page` and a list of its own: titles, descriptions, share pictures, icons, robots.txt, the sitemap, the 404 page, links, and the page at phone width. `domain_doctor` looks at the domain and its mail records. When `launch_check` and `launch_audit` are switched on, they do the first part in one go, with a score and a fix for every finding. Pages behind a sign-in are never read.

---

## Content

Some templates keep their words, prices, lists and pictures in `content/content.json` with a model in `content/model.json`, apart from the design files. For those your AI uses `content_model` to see every field and `content_edit` to change content from a plain request ("set the contact email to hi@example.com", "add a blog post about glazing"). Every value is checked against the model, and no keys or passwords are taken. On any other site your AI changes the words in the pages themselves and compares the result with the page before. The server never writes to your repository.

---

## Ship Kit for apps

For Electron, Tauri, Expo and React Native, Capacitor, Flutter desktop and native macOS apps: update feeds per platform, stable and beta channels, staged rollouts that grow over the same devices, pause and yank, a minimum version and a kill switch; offline-checked licence keys with device limits, leases, grace days, trials and team licences; payment webhooks (Stripe, Paddle, Lemon Squeezy, Gumroad, Freemius, Polar, Dodo) that issue keys on purchase and revoke them on refund; flags, beta testers, a download page in your style; and opt-in crash reports and launch stats that identify no one.

---

## Privacy and safety

- Read-only on the web: checks never submit anything and never read pages behind a sign-in.
- No credentials held for your services: database recipes and billing handlers are returned for you to apply. A key another service needs is entered by you in the ConquerStyles app, never given to your AI.
- Analytics is cookie-free; crash reports and launch counts are opt-in, with random install ids kept only as a daily hash.
- `connections_list` shows your keys and connected apps but never a secret. Revoke a key or connected app at any time from your workspace.
- What is sent and kept, in full: the plugin's README, under "Where data goes", and the [privacy policy](https://conquerstyles.com/legal/privacy/).

---

## FAQ

**What is ConquerStyles?**
A hosted MCP server that gives your AI a catalog of finished design pieces and kits, one saved style to put on all of them, and the checks and analytics to ship and improve what it builds.

**Is it "my brand's" design system?**
It is one consistent style across everything you and your AI make. You may have no brand yet (use `make_brand`), work with a client's style, or keep many styles for many clients. The same style then flows into sites, app screens, share images, exports and decks.

**Do I install anything?**
No. You connect your AI to the hosted server. No code or data ships to you beyond the files your AI asks for.

**Which AI tools work?**
Any MCP client: claude.ai, Claude Desktop, Claude Code, ChatGPT, Cursor, Codex, VS Code, Windsurf, Gemini CLI and more. App builders without MCP support can use a paste-in from `export_style`.

**Does restyling change the layout or motion?**
No. Only colour and type values change. Structure, scripts and motion stay exactly as made.

**Can I use it without signing in?**
No tool runs without an account. A free account is enough to connect, search and take the free set of items, and every entry can be seen on conquerstyles.com without one.

**Does it block my AI from shipping?**
No. Every check is advice. Your AI reads the rules checklist, checks its own work and fixes what fails.

**Can I take a style outside ConquerStyles?**
Yes: export it to tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow, mobile app themes, Office templates, or an agent pack your coding tools read on their own.

**A tool I expected is missing. Why?**
Ask your AI to run `account_status`. It may be in a group you have not turned on, not part of your account, or switched off for a time.

**What does it cost?**
There is a free plan, and paid plans for more: see the pricing page of the ConquerStyles website.

**What's new?**
New pieces and kits arrive in weekly drops. Ask your AI to run `whats_new`, or see https://conquerstyles.com/drops/.

---

## Support

support@conquerstyles.com · https://conquerstyles.com · Published by BuyLifetimeApps

The files in this repository are MIT licensed. The ConquerStyles service and catalog are not part of this repository.
