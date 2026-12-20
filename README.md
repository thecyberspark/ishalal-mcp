# IsHalal MCP server

Check whether food, drink and cosmetic products are halal, explain ingredients and E-numbers, find halal
restaurants and shops in the UK, compare what the schools of thought say, and get today's zakat nisab, from inside
Claude, ChatGPT, Gemini, Cursor, VS Code or any other MCP client.

[IsHalal](https://is-halal.com) is a hosted service. This repository holds no code: it describes the remote MCP
server at

```
https://api.is-halal.com/mcp
```

for the [MCP Registry](https://registry.modelcontextprotocol.io) (`server.json`), as a Gemini CLI extension
(`gemini-extension.json`) and for the people connecting to it (this file). There is nothing to install.

- **Transport:** Streamable HTTP
- **Sign-in:** none. Every tool is public and read-only.
- **Registry name:** `com.is-halal/mcp`

![The product card in ChatGPT: Haribo Goldbears, Haram for the Hanafi school, with the deciding ingredient and a link to the full answer](card.png)

## What it does

Ask your assistant about a product, an ingredient or a place, and it answers from IsHalal's data: the same
verdicts, reasons and pages as the website and the app.

- **Products:** by barcode, or search by name or brand (UK and worldwide). The verdict for your school of thought,
  the ingredients that decide it, the certifier if there is one, and a link to the product's page.
- **Ingredients and E-numbers:** what one ingredient is and where the schools differ, or a whole pasted ingredient
  list checked at once.
- **Places:** halal restaurants, takeaways and shops near a UK town, area or postcode, nearest first, each with how
  sure we are (certified, the owner says halal, listed, not checked).
- **Schools of thought:** Hanafi (the default), Shafi'i, Maliki, Hanbali, Ahl-e-Hadith, Shia (Ja'fari) and a
  Strict setting.
- **Zakat:** today's nisab in pounds, by gold and by silver.

IsHalal gives information to help people choose, not a fatwa: for a personal ruling, ask a scholar you trust.
Nothing can be bought through the server, and no tool changes or deletes anything.

## Connect

### Claude

1. **Settings → Connectors → Add custom connector**.
2. Name: `IsHalal`, Remote MCP server URL: `https://api.is-halal.com/mcp`.
3. **Add**. There is no sign-in. In a chat, turn IsHalal on in the tools menu.

### ChatGPT

1. **Plugins → Add → Add custom MCP server** (custom servers depend on your plan).
2. Name: `IsHalal`, Server URL: `https://api.is-halal.com/mcp`, Authentication: **No authentication**. Tick the
   box, then **Create as a plugin** → **Connect IsHalal**.
3. In a chat, type `@IsHalal` and ask, for example, "Check barcode 4001686305409".

### Gemini

- **Gemini app** (web, signed in with a personal Google account; Google allows custom apps in the US only, for
  now): **Settings → Connected Apps → Add a custom app**, MCP server URL `https://api.is-halal.com/mcp`, **Next**.
- **Gemini CLI:**

```bash
gemini extensions install https://github.com/thecyberspark/ishalal-mcp
```

### Claude Code

```bash
claude mcp add --transport http ishalal https://api.is-halal.com/mcp
```

### Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "ishalal": {
      "url": "https://api.is-halal.com/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "ishalal": {
      "type": "http",
      "url": "https://api.is-halal.com/mcp"
    }
  }
}
```

### Other clients

Any client that speaks Streamable HTTP can connect to `https://api.is-halal.com/mcp` without a token.

## What to ask

- "Is barcode 4001686305409 halal?"
- "Are Haribo sweets halal? Show me some halal alternatives."
- "Check this ingredient list: sugar, glucose syrup, gelatine, citric acid, carmine."
- "What is E471, and do the schools differ on it?"
- "Certified halal restaurants near Manchester."
- "What do the schools say about prawns?"
- "What is the zakat nisab today?"

## Tools

| Tool | What it does | Changes anything? |
| --- | --- | --- |
| `check_product` | A product's verdict by barcode for a school of thought, why, the certifier and its page | No |
| `search_products` | Products by name or brand, each with its verdict and barcode | No |
| `find_halal_alternatives` | Similar products that are halal or have no haram ingredients | No |
| `check_ingredients` | A pasted ingredient list: anything haram or doubtful, and which ingredients decide it | No |
| `explain_ingredient` | One ingredient or E-number: what it is, its status, and where the schools differ | No |
| `find_halal_places` | Halal restaurants, takeaways and shops near a UK town, area or postcode | No |
| `compare_schools` | Where the schools of thought differ on food (gelatine, rennet, alcohol in flavourings and more) | No |
| `get_zakat_nisab` | Today's nisab in pounds, by gold and by silver | No |

## What it can access

Nothing of yours: there is no account and no sign-in. The server receives what your assistant asks it (a barcode,
a product name, an ingredient list, a town or postcode) and sends back the answer. We count, per day, how many tool
calls each assistant makes; nothing about the person using it is kept.

What you ask your assistant, and the answers sent back to it, are also processed by that assistant's provider under
its own terms. Our [privacy policy](https://is-halal.com/privacy) covers what we do with data; using the service
means agreeing to our [terms](https://is-halal.com/terms).

## Also on

- Website: [is-halal.com](https://is-halal.com)
- Android: [IsHalal on Google Play](https://play.google.com/store/apps/details?id=com.ishalal.app&utm_source=github&utm_medium=mcp-repo)
- iPhone: coming soon to the App Store

## Support

[info@cyberspark.uk](mailto:info@cyberspark.uk). Report a problem with this listing, or a wrong verdict, as a GitHub
issue, or with **Suggest an edit** on the product's web page (or **Report** in the app).
