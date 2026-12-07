# Airside MCP server: airport lounge prices for AI agents

A free, hosted [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants (Claude, ChatGPT, Cursor and other MCP clients) look up airport lounge prices, opening hours, membership entry and family costs from [Airside](https://airsidelounges.com).

It covers **287 lounges at 91 airports** in the UK, Europe, the Middle East, Asia and the US.

**Server URL:** `https://airsidelounges.com/mcp`

- Transport: Streamable HTTP (JSON responses), stateless
- Authentication: none
- Cost: free
- More details: https://airsidelounges.com/mcp-server/

This repository only describes the hosted server. The server itself runs at the URL above, so there is nothing to install.

## Tools

| Tool | What it does |
|---|---|
| `cheapest_pass` | Ranks the lounges at an airport (or one terminal) by what your whole group would pay: adults at the seller price, children at the published child price or free age. |
| `will_i_get_in` | Checks whether you can get into a lounge at your day and time: open or closed, whether your membership (Priority Pass, DragonPass, LoungeKey) or a paid booking gets you in, child rules, published stay limits, and the Airside Crowd Score from visitor reports, including how many visitors were turned away or queued. |
| `find_lounges` | Lists the lounges at an airport or terminal with location, opening hours, memberships that give free entry and the cheapest checked price. |
| `lounge_details` | Full details for one lounge: every seller's price with the date checked, child prices and rules, hours, facilities and sources. |
| `list_airports` | The airports covered, with IATA code, city, country, currency and number of lounges. |

## Honesty rules

- Every price names its seller and the date Airside checked it. Prices are never invented or estimated.
- Children whose price isn't published are reported as "unknown", never guessed.
- Airside has no live occupancy data. Crowd information comes only from visitor reports and is shown only once there are enough reports.
- Affiliate links are marked `ad: true`.

## Connect

**Claude (desktop or claude.ai):** Settings → Connectors → Add custom connector, and paste `https://airsidelounges.com/mcp`.

**Claude Code:**

```
claude mcp add --transport http airside https://airsidelounges.com/mcp
```

**Cursor, VS Code and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "airside": {
      "url": "https://airsidelounges.com/mcp"
    }
  }
}
```

## Example questions

- "What's the cheapest lounge at Gatwick North Terminal for 2 adults and kids aged 5 and 10?"
- "Can I get into the Plaza Premium lounge at Heathrow T5 at 6am with Priority Pass?"
- "Which lounges at JFK Terminal 4 can I pay to enter?"

## Test it

```
curl -s https://airsidelounges.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## About

Airside is an independent airport lounge price comparison site, and a working replacement for LoungeBuddy, which closed in January 2025. Airside doesn't sell lounge passes: you book with the seller.

The data is © Airside. You may use the server's answers in conversations and apps. Bulk copying of the database isn't allowed; see the [terms](https://airsidelounges.com/terms/).

Contact: airsidelounges@proton.me
