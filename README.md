# Airside MCP server: airport lounge prices for AI agents

A free, hosted [Model Context Protocol](https://modelcontextprotocol.io) server that lets AI assistants (Claude, ChatGPT, Perplexity, Cursor and other MCP clients) look up airport lounge prices from every seller, opening hours, membership entry, layovers and family costs from [Airside](https://airsidelounges.com).

It covers **570+ lounges at 190+ airports** in the UK, Europe, the Americas, the Middle East, Africa and Asia-Pacific. Prices are rechecked every week.

**Server URL:** `https://airsidelounges.com/mcp/` (keep the final slash: some clients don't follow redirects)

- Transport: Streamable HTTP (JSON responses), stateless
- Authentication: none
- Cost: free
- Listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.airsidelounges) as `com.airsidelounges/airside`
- More details: https://airsidelounges.com/mcp-server/

This repository only describes the hosted server. The server runs at the URL above, so there's nothing to install.

## Tools

Start with `search_lounges`. It returns a lounge `id` (for example `LHR/terminal-5/plaza-premium-lounge`) that the other tools accept.

| Tool | What it does |
|---|---|
| `search_lounges` | Lounges at an airport (IATA code or city), cheapest first, then most recently checked. Filters: terminal, membership (Priority Pass, DragonPass, LoungeKey), showers, open 24 hours. |
| `get_lounge_details` | One lounge in full: every seller's price side by side (basis, checked date, booking link), hours by day, stay limits, amenities, memberships, child prices and rules, source. |
| `compare_lounge_prices` | 2–4 lounges side by side: cheapest price, seller, currency, checked date, price range, memberships, hours, showers and standout amenities. Never ranks across currencies. |
| `find_lounges_by_access` | Lounges at an airport open to Priority Pass, DragonPass, LoungeKey or another published entry rule (e.g. Diners Club). Card or airline-status mentions in operator notes are returned separately, marked as unconfirmed. |
| `layover_planner` | Lounges open during the usable part of a layover (after reaching the lounge, until 45 minutes before departure): open spells, usable hours, cheapest pass, cost per hour and stay limits. |
| `get_price_index` | Price index for a country or region (default UK): cheapest lounge at each airport, median and range, walk-in versus pre-booked, breakdown by operator, check dates. Can rank one airport within the region. |
| `get_membership_value` | Is Priority Pass or DragonPass worth it? Annual cost for your visits and guests against paying per visit, break-even visit counts, and plan terms with source and check date, including Priority Pass terms before and from 6 January 2027. |
| `cheapest_pass` | Lounges ranked by what your whole group pays: adults at the seller price, children at the published child price or free age. |
| `will_i_get_in` | One lounge at your day and time: open or closed, whether your membership or a paid booking gets you in, child rules, stay limits, and entry odds and the Crowd Score from visitor reports. |
| `list_airports` | Every airport covered, with IATA code, city, country, currency and number of lounges. |

Older tool names `find_lounges` and `lounge_details` still work, but are no longer listed.

## Honesty rules

- Every price names its seller and the date Airside checked it. Every response also carries `data_checked`. Prices are never invented or estimated.
- Children whose price isn't published are reported as "unknown", never guessed.
- Airside publishes no star ratings, and it has no live occupancy data. Crowd information and entry odds come only from visitor reports, and are shown only once there are enough of them.
- Affiliate links are marked `ad: true`. The cheapest price is always listed first, even when it pays Airside less.
- Results are structured JSON (no HTML or Markdown), so your client can lay them out however it likes.

## Connect

**Claude (claude.ai, desktop and mobile):** Settings → Connectors → Add custom connector, then paste `https://airsidelounges.com/mcp/`.

**Claude Code:**

```
claude mcp add --transport http airside https://airsidelounges.com/mcp/
```

**ChatGPT:** in Settings, turn on developer mode under Apps (connectors), then create a connector with the server URL and no authentication. Menu names change often; ChatGPT's help pages have the current steps.

**Cursor** (`~/.cursor/mcp.json`), **VS Code** and other clients that take a URL:

```json
{
  "mcpServers": {
    "airside": {
      "url": "https://airsidelounges.com/mcp/"
    }
  }
}
```

**Perplexity** and other apps that support remote MCP servers: add a custom connector with the server URL.

**Clients that only run local (stdio) servers,** such as older Claude Desktop setups: use the [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge.

```json
{
  "mcpServers": {
    "airside": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://airsidelounges.com/mcp/"]
    }
  }
}
```

## Prompts to try

| Tool | Prompt |
|---|---|
| `search_lounges` | "What's the cheapest lounge at Heathrow Terminal 5, and who sells it?" |
| `search_lounges` | "Which Dubai lounges are open 24 hours?" |
| `get_lounge_details` | "Show me every seller's price for Plaza Premium at Heathrow T5, and when each was checked." |
| `compare_lounge_prices` | "Compare No1 Lounge at Heathrow T3 with Plaza Premium at T5." |
| `find_lounges_by_access` | "Which Gatwick lounges can I get into with DragonPass?" |
| `layover_planner` | "I land at Manchester at 15:00 on 22 December and fly out at 20:00. Which lounge should I use, and what does it cost per hour?" |
| `get_price_index` | "What's the median airport lounge price in the UK, and how does Bristol rank?" |
| `get_membership_value` | "I fly from Gatwick 8 times a year, with a guest twice. Is Priority Pass worth it after 6 January 2027?" |
| `cheapest_pass` | "Cheapest lounge at Gatwick North for 2 adults and kids aged 5 and 10?" |
| `will_i_get_in` | "Can I get into Plaza Premium at Heathrow T5 at 6am on Saturday with Priority Pass?" |

## Test it

```
curl -s https://airsidelounges.com/mcp/ \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_lounges","arguments":{"airport":"LHR","terminal":"T5"}}}'
```

## About

Airside is an independent airport lounge price comparison site, and a working replacement for LoungeBuddy, which closed in January 2025. Airside doesn't sell lounge passes: you book with the seller.

The data is © Airside. You may use the server's answers in conversations and apps. Bulk copying of the database isn't allowed; see the [terms](https://airsidelounges.com/terms/). For data licensing, email airsidelounges@proton.me.
