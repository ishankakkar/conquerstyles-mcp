# ConquerStyles MCP server

ConquerStyles is a hosted remote MCP server: a catalog of 2,000+ premium web pieces, 30 signature heroes and 16 complete site kits that your AI can **find**, **get** as exact files (HTML, CSS, JS, React) and **restyle** to one saved style, so everything it builds looks like one product.

This repository holds the connection details only. The server runs at:

```
https://mcp.conquerstyles.com/mcp
```

- **Sign-in:** OAuth (claude.ai, ChatGPT and other clients that support it), or an API key sent as `Authorization: Bearer <key>`. Get a key at https://conquerstyles.com/mcp/.
- **No sign-in:** `find` and `get` work at `https://mcp.conquerstyles.com/public`.
- **Price:** free during the beta.
- **Official MCP Registry:** `com.conquerstyles/mcp`

## Tools

| Tool | What it does |
|---|---|
| `find` | Search the catalog by need, category, mood, motion, sector or kit. |
| `get` | Exact files of one piece, hero or kit, with its token map and copy and image slots. |
| `restyle` | Apply a saved style to a piece, hero or kit. Colours and fonts change; structure and motion stay. |
| `style_from_site` | Read a website and return its colours, fonts, radius and motion. |
| `style_from_file` | Read a screenshot, image or PDF and return its style. |
| `save_style`, `get_style`, `list_styles` | Keep styles in your account. |
| `export_style` | Export as design tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow or WordPress. |

## Connect

**Claude Code**

```
claude mcp add --transport http --scope user conquerstyles https://mcp.conquerstyles.com/mcp
```

**Cursor, Windsurf and other JSON configs**

```json
{
  "mcpServers": {
    "conquerstyles": { "url": "https://mcp.conquerstyles.com/mcp" }
  }
}
```

Full steps for every client: https://conquerstyles.com/docs/connect-mcp/

## Support

support@conquerstyles.com · Published by BuyLifetimeApps

The files in this repository (README, server.json, glama.json) are MIT licensed. The ConquerStyles service and catalog are not part of this repository.

## Gemini CLI

```
gemini extensions install https://github.com/ishankakkar/conquerstyles-mcp
```
