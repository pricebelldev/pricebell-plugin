---
name: google-shopping-price-tracking
description: Track Google Shopping prices with PriceBell. Use only for Google Shopping products, when the user wants to find a product on Google Shopping, follow its price in one or more countries, judge whether a price is good, see the sellers, see what dropped on their PriceBell watchlist, or set a target price or a drop alert.
---

# Track Google Shopping prices with PriceBell

PriceBell checks the price Google Shopping shows for each product on the user's watchlist on a schedule (daily on the free plan, down to every 5 minutes on the largest plans), keeps every check as price history and emails the user when the price drops, reaches their target or the product is offered again. It covers 33 countries, and prices stay in each country's currency. The free plan tracks up to 5 products, reads the last 30 days of history and makes 200 requests a month: `get_account` says how many are left.

PriceBell's tools cover Google Shopping and the PriceBell watchlist only. When other price trackers are connected too and the user asks about "my watchlist" without saying which, ask which one, or answer for each by name.

## Find and track a product

1. If the user names a product without a Google Shopping link, call `search_google_shopping` in the right country and confirm the right result with them before going further. Searching is free, up to 30 searches an hour.
2. Call `track_product` with the Google Shopping link, or with the product ID of a search result. It returns the product with its current price. Set a target price or a check interval only when the user asks for them.
3. To follow the same product in other countries, call `track_in_regions`. Each country becomes its own product on the watchlist, with its own checks and credits.

## Answer questions about prices

- "Is this a good price?" or "how has it moved?": call `get_google_product_history` for any product ID, tracked or not, or `get_price_history` for a tracked product. Compare the latest price with the lowest, highest and average price of the period.
- "Who sells it cheapest?": call `get_google_shopping_sellers` for a tracked product.
- "Where is it cheapest?": call `compare_google_shopping_regions` for a product tracked in several countries. `update_comparison` sets the currency and the "cheaper in another country" alert.
- Questions about the whole watchlist: call `list_products`, with `filter` when the user asks for drops, targets reached or products that need attention.

A `null` price means there was no offer at that check. Never invent a price that isn't in a tool's result.

## Credits and changes

One credit is one price check of one product in one country; a product checked daily uses about 30 credits a month, hourly about 720. `check_product` runs a check right away and costs 1 credit. Each alert email uses 1 more credit. Say so before calling a tool that spends credits. When credits run out, tell the user they can see the plans at https://www.pricebell.dev/pricing.

On the free plan, alerts email only for the first 5 products; say so when you set a target price or a drop alert.

`untrack_product` removes a product and its price history: ask the user to confirm first. Use `update_product` to change a target price, drop alerts, the check interval or to pause a product, and `leave_comparison` to take a product out of a country comparison.

When a tool fails, explain the error in plain words.
