# ConquerStyles plugin for Claude

One consistent style across everything your AI makes. This plugin connects Claude to the hosted ConquerStyles MCP (`https://mcp.conquerstyles.com/mcp`; you sign in in the browser when Claude asks) and adds skills that tell Claude how to use it well.

## Skills
- `build-in-my-style`: build pages and screens from finished pieces and kits in your saved style
- `style-from-site-or-file`: take a style from a website, image or file
- `rebrand-reskin`: re-skin an existing site or app
- `content-cms`: edit site content
- `brand-kit`: make a brand
- `launch-check`: check a site before launch
- `wordpress-theme`, `shopify-theme`, `figma-framer-webflow`: platform exports
- `forms-analytics-abtests`: forms, analytics and A/B tests
- `anti-slop`: strip generic AI design tells
- `decks-in-my-style`, `docs-and-pdf`, `social-and-ads`, `email-in-my-style`, `charts-and-diagrams`: everything else in the same style

The skills hold workflow only. The catalog, rules and checks stay on the ConquerStyles server.

## Install (Claude Code)
```
/plugin marketplace add ishankakkar/conquerstyles-mcp
/plugin install conquerstyles@conquerstyles
```
