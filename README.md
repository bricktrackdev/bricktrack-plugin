# BrickTrack

![BrickTrack](./assets/logo.png)

BrickTrack tracks LEGO set prices on LEGO.com for you. Find a set by name, theme or set number, or use its LEGO.com link, add it to your watchlist, and BrickTrack checks its price on a schedule, keeps every price as history and emails you when it drops, reaches your target or is back in stock. Ask how a set's price has moved before you buy, or which tracked sets got cheaper. It works on LEGO.com in the United States, the United Kingdom, Germany and France, with prices in each store's currency.

## What you need

A BrickTrack account. Sign up for free at [bricktrack.dev](https://www.bricktrack.dev): the free plan tracks up to 50 sets, checked daily, with the last 30 days of price history and 200 requests a month from the plugin. The first time you use the plugin, you log in to BrickTrack and allow access.

## Install in OpenClaw

```bash
openclaw plugins install clawhub:@bricktrack/bricktrack
```

The plugin adds the BrickTrack connector and its skill. On first use, sign in to BrickTrack with the **Sign in** button OpenClaw shows in a direct chat, or run `openclaw mcp login bricktrack` while the Gateway runs.

## What you can ask

- "Which sets on my watchlist dropped in price?"
- "Is now a good time to buy LEGO set 75192? Check the price history."
- "Track this LEGO.com set and email me when it goes under $700."
- "Find the LEGO Eiffel Tower set and track it on the French store."
- "What's out of stock on my watchlist?"
- "Pause the sets I haven't looked at in a month."

Searching finds official LEGO sets by name, theme or set number, with their name and picture but no price: a set's price is read once you track it.

## What's inside

- **BrickTrack connector**: BrickTrack's MCP server at `https://www.bricktrack.dev/api/mcp`. It finds LEGO sets, manages your watchlist and reads price history.
- **lego-price-tracking skill**: teaches the agent when to use each tool, which ones spend credits, and to confirm before removing a set.

## Data and privacy

The plugin talks only to BrickTrack's server at `www.bricktrack.dev`. It sends what you ask the agent to look up or change: search words, LEGO set numbers and LEGO.com links, target prices and alert settings. BrickTrack stores your watchlist and its price history in your account; it never sees your LEGO account or your orders. Read the [privacy policy](https://www.bricktrack.dev/privacy-policy) and the [terms](https://www.bricktrack.dev/terms).

Each price check of a tracked set costs 1 credit, and a set checked daily uses about 30 credits a month. Each alert email costs credits too, from 20 on the free plan down to 1 on Business, and the free plan emails alerts for 5 sets. The agent tells you before running a tool that spends credits.

## Support

Write to [contact@bricktrack.dev](mailto:contact@bricktrack.dev) or visit [bricktrack.dev/support](https://www.bricktrack.dev/support). Full documentation: [bricktrack.dev/docs](https://www.bricktrack.dev/docs).

LEGO® is a trademark of the LEGO Group of companies which does not sponsor, authorize or endorse this plugin.
