# ConquerStyles plugin for Claude

One consistent style across everything your AI makes. This plugin connects Claude to the hosted ConquerStyles MCP server (you sign in in the browser when Claude asks) and adds skills that tell Claude how to use it well. The skills hold workflow only; the catalogue, rules and checks stay on the ConquerStyles server.

## Skills
- **build-in-my-style**: build pages and screens from finished pieces and kits in your saved style
- **style-from-site-or-file**: take a style from a website, image or file
- **rebrand-reskin**: re-skin an existing site or app
- **content-cms**: edit the words, prices, lists and posts of a kit site
- **brand-kit**: make a brand from scratch
- **launch-check**: check a site or app before launch
- **wordpress-theme**, **shopify-theme**, **figma-framer-webflow**: your style on those platforms
- **forms-analytics-abtests**: forms, privacy-friendly analytics and A/B tests
- **anti-slop**: strip generic AI design tells
- **decks-in-my-style**, **docs-and-pdf**, **social-and-ads**, **email-in-my-style**, **charts-and-diagrams**: everything else in the same style

## Keys and sign-in
- You sign in to ConquerStyles in your browser (OAuth) when Claude first connects. Claude never sees your password, and the plugin stores no keys.
- The plugin never asks for, reads or passes a key or secret for any other service. Settings that need another service's key (such as Cloudflare Turnstile for forms) are entered by you in the ConquerStyles app, not through Claude.

## Where data goes
- **ConquerStyles MCP** (mcp.conquerstyles.com): your requests, the styles and items you save, and usage records for your account. See the privacy policy on conquerstyles.com.
- **Your own accounts on other services**, only when you ask for that skill's output there, using your own sign-in on those services:
  - shopify-theme: you add the theme files to **your Shopify store** yourself;
  - wordpress-theme: you add the theme or pieces to **your WordPress site** yourself;
  - figma-framer-webflow: style tokens are imported into **your Figma, Framer or Webflow** project;
  - decks-in-my-style, docs-and-pdf, social-and-ads: output can be opened in **Google Slides, Google Docs or Canva** if you choose to.
- **Analytics** (forms-analytics-abtests): the analytics snippet you add to your own site sends privacy-friendly page-view counts (no cookies, no personal profiles) to ConquerStyles.
- No skill sends data anywhere else.
