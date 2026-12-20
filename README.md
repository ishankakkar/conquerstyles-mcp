# ConquerStyles MCP server

**One consistent style and design system across everything you and your AI make.**

ConquerStyles is a hosted remote MCP server. Connect it to Claude, ChatGPT, Cursor, Codex, VS Code, Windsurf, Gemini CLI or any MCP client, and your AI can:

- **find** finished, premium web pieces, signature heroes and complete site and app kits;
- **get** their exact files (HTML, CSS, JS, and React, Vue 3 and Svelte 5 components where the catalog has them);
- **restyle** any of them to one saved style, so every page, app screen, share image and export looks like one product;
- check its own work against a rules checklist, launch the site, measure it and keep improving it.

You reach ConquerStyles only through the hosted server. Nothing is installed and no code or data ships to you beyond what your AI asks for. **The beta is free.**

```
https://mcp.conquerstyles.com/mcp
```

- Website: https://conquerstyles.com
- Docs: https://conquerstyles.com/docs/getting-started/
- Connect your AI: https://conquerstyles.com/mcp/
- Tool reference: https://conquerstyles.com/docs/mcp-tools/
- Official MCP Registry name: `com.conquerstyles/mcp`

This repository holds the public connection details (this README, `server.json`, `gemini-extension.json`, `glama.json`). The ConquerStyles service and catalog are not part of it.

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
- [Launch audits](#launch-audits)
- [Content CMS](#content-cms)
- [Ship Kit for desktop apps](#ship-kit-for-desktop-apps)
- [Privacy and safety](#privacy-and-safety)
- [FAQ](#faq)
- [Support](#support)

---

## What it covers

| Area | What your AI can do |
|---|---|
| **Catalog** | Search 2,000+ finished pieces (heroes, sections, components, backgrounds, motion), signature heroes, multi-page compositions, **site kits** for whole sites and **flow kits** for app screens (sign in, empty, loading and error states, category flows). Every entry has a public preview page on conquerstyles.com. |
| **Styles** | Read a style from a live site, a brand book, a PDF, a slide deck or screenshots; make a brand from nothing (palette, type pairing, wordmark, icon); save, version, rename and organise styles, per client if you work for several. |
| **Restyle** | Put any style on any piece or kit. Only colour and type values change; structure, scripts and motion stay exactly as made. Open-licence font files ship with the package. |
| **Build** | Collect pieces into collections and get a full build plan: base kit, pages, sections in order, the restyled code of each pick, swap options, gaps and the rules checklist, for HTML, React, Vue, Svelte or WordPress. |
| **Backend recipes** | Supabase recipes for auth, waitlists, contact and newsletter, billing and dashboard data: migrations, row-level security, seed data, tests, a typed client and billing handlers for Stripe, Paddle, Polar and others. |
| **Hosted forms** | Contact, newsletter, waitlist (with referral codes and place in line) and generic forms for static sites, with spam protection and CSV export. |
| **Self-checks** | Page checks, change checks with style drift, launch checks and domain checks. All are advice for your AI, never a gate. |
| **Launch** | Social share images, favicons, app icons and web manifest in your style; demo videos, store screenshots, social card videos and mobile app store assets. |
| **Analytics** | Privacy-first, cookie-free analytics that knows which catalog section is which: section drop-off, scroll and click maps, funnels, revenue by channel, AI-assistant referrals, AI crawler visits and Search Console data. |
| **A/B tests** | Swap a weak section for another catalog piece or test two headlines, with a plain verdict before anything is concluded. |
| **Content CMS** | Every kit starter keeps its words, prices and pictures in one content file with a model and an editor; your AI edits content from a plain request without touching the design. |
| **Ship Kit** | Update feeds, staged rollouts, a kill switch, offline licence keys, payment webhooks and crash reports for Electron and Tauri desktop apps. |
| **Exports** | Design tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow, WordPress, static HTML zip, Astro, desktop and mobile app themes, builder paste-ins and agent rule packs. |
| **Account** | Account status, connected apps, saved items, collections, community pieces, notifications, weekly drops, docs search and feedback. |

---

## Connect your AI

There are two ways to sign in:

- **OAuth sign-in** for apps that support it (claude.ai, Claude Desktop, ChatGPT). Give the app the address and sign in to ConquerStyles when asked. No key needed.
- **A key** for coding tools, sent as `Authorization: Bearer <key>`. Sign in at https://conquerstyles.com/mcp/ and choose **Create a key**. The key is shown once: keep it like a password and never commit it. Make one per computer and revoke any of them.

**No sign-in at all:** `find`, `get`, `launch_check`, `whats_new` and `docs_search` also work at `https://mcp.conquerstyles.com/public`.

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

Tools marked **public** also work with no sign-in at the `/public` address. Some tools need a feature your account has turned on; tools you cannot use are left out of your client's tool list.

### Catalog

| Tool | Purpose | Key inputs |
|---|---|---|
| `find` **public** | Search pieces, signature heroes, compositions and kits; returns ids, one-line ideas and preview pages. With a style, kits come first, closest fit first, each with a reason. | `query`, `kind`, `category`, `mood`, `motion`, `sector`, `anchor`, `style_id`, `client`, `limit`, `offset` |
| `get` **public** | Exact files of one entry, with its token map (which variables each colour and type role sets) and slots (sample copy and images to replace). Large packages come as a manifest first. | `id`, `kind`, `format` (`react`, `vue`, `svelte`, `wordpress`), `wp_package`, `file`, `page`, `manifest_only` |
| `restyle` | Apply a style to a piece, hero or kit; only colour and type values change. | `id`, `kind`, `style_id` or `style` (roles) or `tokens`, `client`, `format`, `wp_package`, `site_id` |
| `community_list` | Browse community-made pieces, newest first. | `category`, `handle`, `limit`, `offset` |

### Styles and brands

| Tool | Purpose | Key inputs |
|---|---|---|
| `crawl_design` | Read a site's pages and measure its design; returns a crawl id. | `url`, `max_pages` |
| `crawl_status` | Status of a crawl. | `id` |
| `crawl_result` | Read a finished crawl page by page, or its design summary. | `id`, `offset`, `limit`, `text_offset`, `text_limit`, `artifact` |
| `style_from_site` | Make a saved style from a measured site; returns `style_id` and a compact style reference to paste anywhere. | `crawl_id` or `quick_summary`, `name`, `is_own_brand`, `wait_s` |
| `style_from_file` | Make a saved style from a brand book, brochure or deck (PDF, DOCX, PPTX), an HTML export, or 1 to 3 images. | `file` + `filename`, or `files`, `name`, `is_own_brand` |
| `make_brand` | Make a brand from nothing: palette (light and dark, with contrast per text pair), type pairing, outlined SVG wordmark, square icon and BRAND.md, saved as a style. | `name`, `about`, `direction`, `face`, `treatment`, `layout`, `hue`, `warmth`, `contrast`, `mode`, `variants`, `save` |
| `save_style` | Save a style object under a name. | `style`, `name` |
| `get_style` | Read a saved style's values and spec. | `id` or `client` |
| `list_styles` | List saved styles. | `client` |
| `new_version` | New version of a style with changes; the earlier version is kept. | `id`, `changes` |
| `rename_style` | Rename a saved style. | `id`, `name` |
| `delete_style` | Delete a saved style for good (already-built pieces are unchanged). | `id` |
| `list_clients` | List your clients and the styles kept for each, so "use Acme's style" just works. | none |
| `export_style` | Export a style (or a kit's look) to tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow, WordPress, HTML or Astro starters, desktop and mobile app themes, builder paste-ins, agent packs, a shareable style guide and Office templates. See [Output formats](#output-formats-and-integrations). | `id` or `client` or `kit`, `kind`, `target`, `pages`, `html`, `css`, `platforms` |

### Collections and building

| Tool | Purpose | Key inputs |
|---|---|---|
| `collections` | List your collections, open one, or list pieces you liked. | `id`, `likes`, `limit` |
| `get_collection` | Open one collection: purpose, style, base kit, pieces per slot, your picks and fit notes. | `id` |
| `collection_add` | Add a piece or kit to a collection. | `collection_id`, `slug` or `kind` + `id` |
| `collection_remove` | Remove a piece or kit from a collection. | `collection_id`, `slug` or `kind` + `id` |
| `build_from_collection` | The full build plan for a collection: base kit, pages, sections in order, restyled code per pick, swap options, gaps, site-wide finish and the rules checklist. | `id`, `target` (`html`, `react`, `vue`, `svelte`, `wordpress`) |
| `post_collection_results` | Send the built page's address (and an optional score and notes) back to the collection. | `id`, `url`, `score`, `notes` |
| `backend_recipe` | Supabase recipe for a flow: migration, row-level security, seed, tests, typed client, env vars, setup steps; billing handlers per provider. Nothing is applied for you and no database credentials are asked for. | `flow` (`auth`, `waitlist`, `contact-newsletter`, `billing`, `dashboard-data`) or `kit`, `provider` |
| `forms` | Create and manage hosted forms (contact, newsletter, waitlist, generic) for static sites; returns the endpoint and a ready-made HTML form. | `action`, `kind`, `form_id`, `name`, `allowed_origins`, `notify`, `redirect_url`, `success_message`, `turnstile_secret`, `referral_bonus` |
| `form_submissions` | Read or export a form's submissions (waitlist entries carry place in line and referrals). | `form_id`, `action`, `status`, `limit`, `before`, `q` |

### Self-checks and launch

| Tool | Purpose | Key inputs |
|---|---|---|
| `check_changes` | Re-check only what changed against a baseline (a preview against live, or files at a git ref): new and fixed problems, plus style drift (colours, faces, radius, spacing not in your tokens, each with the nearest token). Can return a GitHub Action that comments on pull requests. | `url` or `html` or `files`, `baseline_id` / `baseline_url` / `baseline_html` / `baseline_files`, `style_id`, `spacing_base`, `github_action` |
| `launch_check` **public** | Launch-readiness score 0 to 100, grouped as Accessibility, Search and sharing, Icons, Error pages, States and Security, with a fix per check. | `url` or `html`, `css`, `email_provider` |
| `launch_audit` | The full audit: every launch check plus the phone layout at 390 px in a real browser, speed, broken links, visible states and the Supabase step, with every fix in your style. Saved in your workspace. | `url` or `html`, `style_id` or `client`, `site_name`, `phone_snapshot`, `save`, `email_provider` |
| `domain_doctor` | DNS, HTTPS redirect, HSTS, MX, SPF, DKIM, DMARC and CAA checks, each fail naming the exact record to add. | `domain`, `email_provider` |
| `launch_assets` | Share images (1200×630 per page) with head tags, favicons, app icons and web manifest, in your style. | `site_name`, `domain`, `style_id`, `logo`, `pages`, `card`, `icon`, `image`, `monogram` |
| `launch_media` | Demo videos (landscape and portrait), store screenshots (phone, tablet, web), a square social card video, and mobile app store assets from your app's screenshots. | `site_name`, `url` or `captures`, `style_id`, `title`, `subtitle`, `cta`, `pages`, `script`, `outputs`, `seconds` |

### Analytics and A/B tests

| Tool | Purpose | Key inputs |
|---|---|---|
| `analytics_sites` | List or add the sites you collect analytics for; adding returns the one-line script tag. | `create`, `domain`, `name` |
| `analytics_report` | One site's report for a date range: summary, pages, sources, channels, geography, devices, paths, events, funnels, sections, vitals, scroll and click maps, friction, forms, revenue and more. | `site_id`, `kind`, `period` or `from`/`to`, `top`, `steps`, `path`, `compare` |
| `analytics_insights` | A short ranked list of what to fix: sections people leave at or never reach, slow pages, 404s, rage and dead clicks, form drop-off, alerts with their likely cause. | `site_id`, `period`, `top` |
| `propose_swap` | For a weak section, catalog pieces of the same kind to try instead, each ready to start as an A/B test. | `site_id`, `piece_id`, `style_id`, `limit` |
| `start_ab_test` | Test the current piece against another piece, or two content values such as headlines. Cookie-free split. | `site_id`, `piece_id`, `kind`, `variant_piece_id`, `value_a`, `value_b`, `goal`, `min_sample`, `style_id` |
| `ab_test_status` | List a site's tests or read one with a plain verdict. | `site_id`, `test_id` |
| `conclude_ab_test` | End a test and get the winner's files (restyled) or winning value, and what to remove from the page. | `site_id`, `test_id`, `winner`, `force` |

### Content CMS

| Tool | Purpose | Key inputs |
|---|---|---|
| `content_model` | The content model of a kit or delivered site: every field with label, type, length limit and current value, plus settings and collections. Optionally validates a content file. | `kit` or `model`, `content` |
| `content_edit` | Edit a site's content from a plain request or exact edits, without touching the design; returns the whole new content file, any new post or entry files, a patch and a change note. | `content`, `request` or `edits`, `kit` or `model`, `add_post`, `add_entry`, `site_id` |

### Ship Kit

| Tool | Purpose | Key inputs |
|---|---|---|
| `ship_apps` | Your Electron and Tauri apps: update feeds, minimum version, kill switch, device limits, download page in your style. | `action`, `app_id`, `name`, `min_version`, `paused`, `device_limit`, `lease_days`, `grace_days`, `analytics_on`, `site` |
| `ship_release` | Publish a release and steer it: staged rollout, pause, yank, notes; stable and beta channels. | `action`, `app_id`, `version`, `channel`, `files`, `notes`, `rollout_pct` |
| `ship_licences` | Offline-checked licence keys: list, issue, revoke, restore, and payment webhooks that issue and revoke keys by themselves. | `action`, `app_id`, `licence_id`, `email`, `tier`, `expires_at`, `device_limit`, `provider` |
| `ship_health` | Crash groups and launch and install stats from opt-in reports. | `action`, `app_id`, `version`, `days` |

### Account and help

| Tool | Purpose | Key inputs |
|---|---|---|
| `account_status` | Plan and status, what it includes and what is used this month. | none |
| `connections_list` | Your keys and connected apps with when each was last used (never shows a secret). | none |
| `my_items` | List or read pieces you saved to your account. | `id`, `kind`, `limit` |
| `save_my_item` | Save your own piece of code as a private item. | `name`, `code` or `files`, `kind`, `description`, `tags` |
| `notifications` | Your notifications, newest first. | `unread_only`, `limit` |
| `whats_new` **public** | Weekly drops and the changelog. | `since`, `limit` |
| `docs_search` **public** | Search the docs and guides. | `query`, `limit` |
| `send_feedback` | Send feedback to the ConquerStyles team. | `text`, `page`, `tool` |

Full inputs for every tool: https://conquerstyles.com/docs/mcp-tools/

---

## How to use it

1. **Set the style once.** Read it from a site (`crawl_design` → `style_from_site`), from a file (`style_from_file`) or make one (`make_brand`). Save it. If the style is your own, pass `is_own_brand: true` to keep exact values; otherwise the look is followed without copying brand assets or exact fonts.
2. **Start from a kit, not a blank page.** `find` with your `style_id` puts the closest kits first. `get` or `restyle` returns the files as made.
3. **Fill slots, keep structure.** Replace the copy and images marked as slots with real content. Keep the structure, scripts and motion; change look only through the style's tokens.
4. **Use one style everywhere.** Pass the same `style_id` (or `client`) to `restyle`, `launch_assets`, `launch_media`, `export_style` and `start_ab_test`, so the site, share images, app theme, decks and tests all match.
5. **Check, fix, recheck.** Run `check_changes` with your `style_id` on what you built and fix every new problem and drift item, then run it again with the returned `check_id` as the baseline. Before launch run `launch_audit`.
6. **Measure and improve.** Add analytics with `analytics_sites`, read `analytics_insights`, and swap weak sections with `propose_swap` → `start_ab_test` → `conclude_ab_test`.
7. **Ask before spending.** If a reply asks for confirmation (`confirm: true`), tell the user what it asks and send it only after they agree.

Tips for your AI:

- Large packages arrive as a manifest; fetch files one at a time with `file`.
- `client: "Acme"` works in place of a `style_id` on most style tools.
- Every check is advice. Report what is still wrong instead of hiding it.
- Unsure how something works? `docs_search` answers from the docs.

---

## Example prompts

- "Use ConquerStyles. Read the style of https://example.com and save it as *Studio*. Then build me a landing page for a ceramics school from the closest kit, in that style."
- "I have no brand yet. Make one for a bike repair shop called Spoke, show me three wordmark options, and save the one I pick."
- "Here's our brand book PDF. Make a style from it and export it as a Tailwind v4 theme and Figma variables."
- "Find a pricing section with a calm, editorial mood and restyle it to my saved style as a React component."
- "Add a sign-in, empty, loading and error screen to my app from a flow kit, restyled to Acme's style."
- "Give me the Supabase recipe for a waitlist with referral codes, and a hosted waitlist form I can drop into the kit."
- "Check the pages you just built against my style with `check_changes`, fix every problem and drift item, then check again."
- "Compare this pull request's preview with the live site and tell me what got worse, including any style drift."
- "Run a full launch audit on https://example.com with my style and give me the fixes as code."
- "Make the share images, favicons and manifest for these five pages, then a 20-second demo video of the live site."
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

**The usual AI look, kept to a budget** — not banned, used only where it earns its place:

- no default gradient text or glowing buttons unless the style is built on them;
- plain words: stock marketing phrases and vague button labels are flagged;
- motion with a reason, not faded onto every section;
- per-style switches for habits such as eyebrow labels, italic emphasis and pill badges, one emphasis method per style, and repeated layout patterns capped.

**Style fidelity** (`check_changes` with a style): colours, faces, radius and spacing off the style's tokens or spacing grid are reported as drift, each with the nearest token to use.

**Launch readiness** (`launch_check`, `launch_audit`, `domain_doctor`):

| Group | Checks |
|---|---|
| Accessibility | language, landmarks, labels and accessible names, contrast |
| Search and sharing | title, description, share tags and picture, robots.txt, sitemap |
| Icons | favicon, app icons, web manifest |
| Error pages | a designed 404 page |
| States | empty, loading and error states |
| Security | items to confirm in code, including Supabase security advisors (run by your own AI through its own Supabase connection) |
| Phone and speed (audit) | 390 px layout in a real browser, picture weight, render-blocking files, largest contentful paint on a slow line, broken links |
| Domain and email | address records, www, HTTPS redirect, HSTS, MX, SPF, DKIM, DMARC, CAA |

---

## Output formats and integrations

Code comes as HTML, CSS and JS, with **React**, **Vue 3** (script setup) and **Svelte 5** (runes) components where the catalog has them. `export_style` turns a style (or a kit's look) into:

| Target | What you get |
|---|---|
| **Design tokens** | DTCG tokens, app tokens and platform packages; every token carries a use line and a do-not line |
| **Tailwind** | v4 `theme.css` with an `@theme` block and the other mode as a `data-theme` override, plus a v3 `tailwind.config.js` |
| **DESIGN.md** | the whole style as one Markdown file |
| **Figma** | Tokens Studio JSON for Figma variables and styles, light and dark, with a roles map |
| **Framer** | colour and text styles, light and dark, and a tokens code component |
| **Webflow** | Variables and utility classes for the Webflow Designer app |
| **WordPress** | block theme zip with `theme.json` v3, bundled fonts, templates, parts and patterns; any piece or kit also comes as a block-pattern plugin or theme |
| **HTML zip** | a working static site that opens offline from `index.html`, built from your pages or the best-fitting kit, restyled |
| **Astro zip** | the same starter as an Astro project |
| **Desktop app starters** | the kit as the UI of a Tauri 2 or Electron app: custom title bar, settings and about screens, icon set and recipes |
| **Mobile app themes** | Expo, NativeWind, Uniwind, Unistyles, Tamagui and Flutter `ThemeData`, light and dark |
| **Builder paste-ins** | the style cut for v0, Lovable, Bolt, Figma Make, Stitch, Framer, Replit, Cursor, Windsurf, Copilot, Aider, Continue, Cody or a chat |
| **Agent pack** | an offline bundle plus the rule files coding agents read on their own: CLAUDE.md, AGENTS.md, GEMINI.md, Cursor, Cline, Copilot and Windsurf rules, a SKILL.md and more |
| **Offline bundle** | STYLE.md, definitions, tokens and CSS, forms and the checklist in one bundle |
| **Style guide** | a shareable link to the style drawn as its own guide: colours, type, spacing, motion, components and the rules checklist |
| **Office** | Word templates and starters, PowerPoint templates and a pitch deck that also imports into Google Slides |

Backend and services: Supabase recipes; billing handlers for Stripe, Stripe managed payments, Paddle, Polar and a Lemon Squeezy migration (Next.js route handlers and Cloudflare Workers); hosted forms with optional Cloudflare Turnstile; a copy-ready GitHub Action for pull request checks; Google Search Console in analytics.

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

## Launch audits

`launch_audit` is the full launch-readiness pass: every launch check, a real-browser phone layout at 390 px, speed, broken links, visible states and the Supabase security step. Each finding comes with a fix in your style: contrast fixes keep your colour roles, share pictures and icons come from `launch_assets`, and a missing 404, empty, loading or error screen is a catalog piece restyled to your style, with the exact code to paste. Reports are kept in your workspace. Pages behind a sign-in are never read.

---

## Content CMS

Every kit starter (HTML zip or Astro zip) keeps its words, prices, lists and pictures in `content/content.json` with a model in `content/model.json`, apart from the design files, and ships with a Keystatic editor at `/admin`. Blog posts and collections such as a changelog, roadmap and ideas live as content files beside it.

Your AI uses `content_model` to see every field and `content_edit` to change content from a plain request ("set the contact email to hi@example.com", "add a blog post about glazing"). Every value is checked against the model: length limits, prices, one-line fields, allowed markup, and no keys or passwords in settings. If a request fits more than one field, it asks which. The server never writes to your repository: you save the returned file and commit, and your host rebuilds.

---

## Ship Kit for desktop apps

For Electron and Tauri apps: update feeds per platform, stable and beta channels, staged rollouts that grow over the same devices, pause and yank, a minimum version and a kill switch; offline-checked licence keys with device limits, leases and grace days; payment webhooks (Stripe, Paddle, Lemon Squeezy, Gumroad, Freemius, Polar, Dodo) that issue keys on purchase and revoke them on refund; a download page and what's-new panel in your style; and opt-in crash reports and launch stats that identify no one. Pair it with `export_style` `kind: "html-zip"` and `target: "tauri"` or `"electron"` for an app starter in your style.

---

## Privacy and safety

- Read-only on the web: crawls, checks, audits and media recordings never submit anything and never read pages behind a sign-in.
- No credentials held for your services: database recipes and billing handlers are returned for you to apply; Supabase advisors run through your own AI's own connection.
- Analytics is cookie-free; crash reports and launch counts are opt-in, with random install ids kept only as a daily hash.
- `connections_list` shows your keys and connected apps but never a secret. Revoke a key or connected app at any time from your workspace.

---

## FAQ

**What is ConquerStyles?**
A hosted MCP server that gives your AI a catalog of finished design pieces and kits, one saved style to put on all of them, and the checks, launch tools and analytics to ship and improve what it builds.

**Is it "my brand's" design system?**
It is one consistent style across everything you and your AI make. You may have no brand yet (use `make_brand`), work with a client's style, or keep many styles for many clients. The same style then flows into sites, app screens, share images, exports and decks.

**Do I install anything?**
No. You connect your AI to the hosted server. No code or data ships to you beyond the files your AI asks for.

**Which AI tools work?**
Any MCP client: claude.ai, Claude Desktop, Claude Code, ChatGPT, Cursor, Codex, VS Code, Windsurf, Gemini CLI and more. App builders without MCP support can use a paste-in from `export_style`.

**Does restyling change the layout or motion?**
No. Only colour and type values change. Structure, scripts and motion stay exactly as made.

**Can I use it without signing in?**
Yes, for `find`, `get`, `launch_check`, `whats_new` and `docs_search` at `https://mcp.conquerstyles.com/public`.

**Does it block my AI from shipping?**
No. Every check is advice. Your AI reads the rules checklist, checks its own work and fixes what fails.

**Can I take a style outside ConquerStyles?**
Yes: export it to tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow, WordPress, mobile and desktop themes, Office templates, or an agent pack your coding tools read on their own.

**What does it cost?**
The beta is free.

**What's new?**
New pieces and kits arrive in weekly drops. Ask your AI to run `whats_new`, or see https://conquerstyles.com/drops/.

---

## Support

support@conquerstyles.com · https://conquerstyles.com · Published by BuyLifetimeApps

The files in this repository (README, `server.json`, `gemini-extension.json`, `glama.json`) are MIT licensed. The ConquerStyles service and catalog are not part of this repository.
## Claude plugin (skills)

This repository is also a Claude Code plugin marketplace. The plugin adds the ConquerStyles MCP connection plus 16 skills (build in your style, take a style from a site or file, re-skin, content, brand, launch checks, WordPress, Shopify, Figma/Framer/Webflow, forms and analytics, anti-slop, decks, docs, social, email, charts).

```
/plugin marketplace add ishankakkar/conquerstyles-mcp
/plugin install conquerstyles@conquerstyles
```

Details: [plugins/conquerstyles](plugins/conquerstyles/).

