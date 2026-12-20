# ConquerStyles plugin

One consistent style across everything your AI makes. The plugin connects your AI to the ConquerStyles MCP (sign in in the browser when the client asks) and adds skills that say how to use it.

Skills: `build-in-my-style`, `style-from-site-or-file`, `rebrand-reskin`, `content-cms`, `brand-kit`, `launch-check`, `wordpress-theme`, `shopify-theme`, `figma-framer-webflow`, `forms-analytics-abtests`, and (wave 2) `anti-slop`, `decks-in-my-style`, `docs-and-pdf`, `social-and-ads`, `email-in-my-style`, `charts-and-diagrams`.

Install: add this folder as a plugin marketplace, then install `conquerstyles`. The skills hold workflow only; the catalogue, rules and checks stay on the server.

Maintainers: a tool change in `mcp/tools.json` updates the affected skills in the same commit. Run `node check-skills.mjs`.

## Where data goes
- **ConquerStyles MCP** (`mcp.conquerstyles.com`): your requests, the styles and items you save, and usage records for your account. See the [privacy policy](https://conquerstyles.com/legal/privacy/).
- **Your own accounts on other services**, only when you ask for that skill's output there, using your own sign-in on those services:
  - `shopify-theme`: the Shopify CLI pushes or publishes the theme to **your Shopify store**;
  - `wordpress-theme`: the theme or pieces go to **your WordPress site**;
  - `figma-framer-webflow`: style tokens are imported into **your Figma (Tokens Studio plugin), Framer or Webflow** project;
  - `decks-in-my-style`, `docs-and-pdf`, `social-and-ads`: output can be opened in **Google Slides, Google Docs or Canva** if you choose to.
- **Analytics** (`forms-analytics-abtests`): the analytics snippet you add to your own site sends privacy-friendly page-view counts (no cookies, no personal profiles) to ConquerStyles.
- No skill sends data anywhere else.
