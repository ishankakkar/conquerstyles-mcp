# Shopify CLI steps

Install: `npm install -g @shopify/cli` (Node 18 or newer).

From the theme folder:
- Preview on a store: `shopify theme dev --store <store>.myshopify.com`
- Lint: `shopify theme check`
- Back up an existing theme first: `shopify theme pull --theme <id>`
- Upload as a new unpublished theme: `shopify theme push --unpublished --theme "<name>"`
- Publish only when the user says so: `shopify theme publish --theme <id>`

Or zip the theme folder and upload it under Online Store, Themes, Add theme, Upload zip file.

Values written to `config/settings_data.json` appear in the theme editor under Theme settings.
