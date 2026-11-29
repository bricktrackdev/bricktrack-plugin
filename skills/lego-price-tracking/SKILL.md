---
name: lego-price-tracking
description: Track LEGO set prices on LEGO.com with BrickTrack. Use only for LEGO sets sold on LEGO.com, when the user wants to find a set, follow a set's price, judge whether a price is good, see what dropped on their BrickTrack watchlist, or set a target price or a drop alert.
---

# Track LEGO prices with BrickTrack

BrickTrack checks the price of each LEGO set on the user's watchlist on a schedule (daily on the free plan, down to every 5 minutes on paid plans), keeps every check as price history (the free plan reads its last 30 days and makes 200 requests a month: `get_account` says how many are left) and emails the user when a price drops, reaches their target or the set is back in stock. It covers LEGO.com in the United States (`com`, US dollars), the United Kingdom (`co.uk`, pounds), Germany (`de`) and France (`fr`, both in euros).

BrickTrack's tools cover LEGO.com sets and the BrickTrack watchlist only. When other price trackers are connected too and the user asks about "my watchlist" without saying which, ask which one, or answer for each by name.

## Track a set

1. BrickTrack adds sets by their set number (4 to 7 digits, like `75192`, printed on the box and at the end of a LEGO.com product link) or by a LEGO.com link. If the user names a set or a theme without either, call `search_sets` with the name, theme or number: it returns matching official sets with their set number, name and picture, but no price. Confirm the right set with the user before tracking it.
2. Call `track_product` with the set number or the LEGO.com link, and `marketplace` when the user shops on another LEGO.com country store than their default. It checks the price right away and returns it. Set `target_price` or `interval_minutes` only when the user asks for them.
3. If `last_error` is `product_not_found` and `found_on` lists other marketplaces, tell the user where the set is sold and offer to track it there.

## Answer questions about prices

- "Is this a good price?" or "how has it moved?": call `get_set_history`. It uses no credit and works on any set number, tracked or not, but only has prices for sets someone tracked. Compare the latest price with the lowest, highest and average price of the period.
- For a tracked set, `get_price_history` returns every check of that set.
- Questions about the whole watchlist: call `list_products` with `filter` set to `drops` (what got cheaper), `target` (what reached its target), `out_of_stock` or `attention` (anything wrong).

Prices are in the marketplace's currency. A `null` price means the set wasn't for sale at that check. `search_sets` results carry no price: a set's price is read once it's tracked. Never invent a price that isn't in a tool's result, and don't claim a set is retiring or when unless the user or a tool result says so.

## Credits and changes

Each scheduled price check costs 1 credit, and so does `check_product`. Say so before calling a tool that spends credits. `get_account` shows the plan and the remaining credits. When credits run out, tell the user they can see the plans at https://www.bricktrack.dev/pricing.

Each alert email (a drop, a target price reached or back in stock) costs credits too: 20 on the free plan, 10 with credit packs, 10 on Starter, 3 on Pro and 1 on Business; without enough credits, it isn't sent. On the free plan, alerts email only for the first 5 sets with an alert set; the others stay tracked without emails (`alerts_paused: true`). Say so when you set a target price or a drop alert.

`untrack_product` removes a set and its price history: ask the user to confirm first. Use `update_product` to change a target price, drop alerts, the check interval or to pause a set.

When a tool fails, its text ends with the error code in parentheses, such as `(product_limit)`. Explain the error in plain words.
