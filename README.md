# Google Maps Place Photos MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-google-maps-place-photos/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-google-maps-place-photos) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-google-maps-place-photos%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-google-maps-place-photos&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-google-maps-place-photos)](https://www.npmjs.com/package/@mambalabsdev/mcp-google-maps-place-photos) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-google-maps-place-photos)](https://www.npmjs.com/package/@mambalabsdev/mcp-google-maps-place-photos) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-google-maps-place-photos)](https://github.com/mambalabsdev/mcp-google-maps-place-photos/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-google-maps-place-photos) <a href="https://serverdex.io/server/com-mambabuilt-mcp-google-maps-place-photos?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Google Maps Place Photos: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs Google Maps Place Photos actor on Apify. Google Maps place photos with author credits, through the official Places API on your own key.

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give Google Maps places as place IDs, Google Maps URLs, or a business name and city, and your own Google Maps Platform API key. The actor looks each place up with the official Places API (New), takes up to 10 of its photos, and asks Google for a fresh image URL for each at your chosen width. One row per photo carries the URL, the original size, the rank, the author's name and profile link for the attribution Google requires, and the place's name, address, and Google Maps link. Each photo row is also tagged with its orientation, aspect ratio, and whether the business posted it itself.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-google-maps-place-photos": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-google-maps-place-photos"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `get_place_photos` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Get 5 photos of the Ferry Building Marketplace in San Francisco with author credits."
- "Pull the Google Maps photos for these 20 restaurant place IDs so I can review their storefronts."
- "Which of these hotels has the most photos on Google Maps?"

## Tool

`get_place_photos`. One tool. Example arguments:

```json
{
  "places": [
    "Ferry Building Marketplace, San Francisco"
  ],
  "max_photos_per_place": 5
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `api_key` | string | no | Your own Google API key with Places API (New) enabled and billing turned on for its project. Make one in Google Cloud Console: APIs and Services, Credentials, Create credentials, API key, then enable Places API (New). Google bills your project for each place lookup and each photo URL under its own Maps Platform pricing. The key is stored encrypted by Apify, sent only to places.googleapis.com, and never written to a row or a log. With no key the run writes one free row and reads nothing. |
| `places` | array | no | One place per line: a Google place ID (ChIJ...), a Google Maps URL, or a business name with its city, for example Blue Bottle Coffee, Broadway, Oakland. A name or URL is looked up with Google's text search and the first match is used. Repeats are read once. In Clay, put the column inside a one item list. |
| `max_photos_per_place` | number | no | At most this many photos per place, 1 to 10. Default 10. Google returns at most 10 photos per place. |
| `max_width_px` | number | no | Width of the image URL Google returns, 1 to 4800 pixels. Default 1600. A photo smaller than this comes back at its own size. |
| `resolve_photo_urls` | boolean | no | yes (default) or no. With yes, each photo gets one extra Google call for a fresh image URL. With no, rows carry the photo name, size, and author only, and Google bills only the place lookups. |
| `language` | string | no | Optional. Language for place names and addresses, for example en, de, or pt-BR. Default: Google's choice for the place. |
| `max_places` | number | no | Read at most this many places per run, after repeats are removed. Default 50, up to 1,000. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `photo-row`, one photo of one place | $0.0015 | $0.001425 | $0.00135 | $0.001275 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

A missing or refused key, a quota stop, a place not found, a place with no photos, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/google-maps-place-photos](https://apify.com/mambalabs/google-maps-place-photos)

## License

MIT. See [LICENSE](LICENSE).
