---
name: wine-info
description: "Use when the user asks for wine-related information, including retail prices, auction results, restaurant wine list prices, vintage comparisons, critic reviews and where a wine is offered now. Gives retail and auction reference prices and current offers, cheapest first. Examples: \"How much is 2015 Lafite?\"; \"Is there a good deal in this retail offer from my mailing list?\"; \"Scan this wine list and tell me which bottles are fairly priced.\"; \"What did Screaming Eagle 2012 sell for at auction?\"; \"Where can I buy 2019 Roulot Meursault?\"; \"Which Meursault vintage is the best value?\""
---

# Wine info

The user may ask about one wine or many (several vintages, a whole producer). Answer what they asked for every wine; fetch only the parts the question needs.

Pass `skill: "wine-info"` on every WineAuction tool call you make for this skill. It only tells WineAuction which skill made the call; it does not change any answer.

## Steps

1. Turn the request into wine filters: names or `lwin7`, `producer`, `region`, `appellation`, `color`, vintage or vintage range. Up to 10 named wines go in one `wines` list; send a longer list in batches of 10. `search_wines` filters only on wine attributes ([fields](../../shared/references/tools/search_wines.md)).
2. Call `search_wines`. Each wine carries both references and `reviews[]` when available. Page with `cursor` when more wines are wanted. Check `resolved_wines` and say which names were not found.
3. Where it is offered: call `list_offers` ([fields](../../shared/references/tools/list_offers.md)) with the wine's `wine_id` and `vintage`, or, for a producer, region or colour request ("white Burgundy under $200"), with `wines` set to the `lwin7`s of the wines found in step 2 (up to 10 per call); `list_offers` needs `wine_id`, `wines` or a place. Leave `offer_type` out for every type or set it to what the user wants, and add their filters: `max_price_usd`, `bottle_size_ml`, `in_stock`, `pre_arrival`.
4. Past auction results: call `list_offers` with the wine's `wine_id`, `offer_type: auction`, `status: closed`, `sort: recent`, and `vintage` when asked ([fields](../../shared/references/tools/list_offers.md)). Only `auction_status: sold` rows are results. Give the date, house and `price_per_bottle_usd` (per 750 ml, premium included).
5. Read prices with [prices.md](../../shared/references/prices.md).

## In chat

- Per wine and vintage: the retail reference with its listing count, the auction median with its sale count and last sale date, and the wine's wineauction.ai page.
- Reviews: author, the returned text (it often starts with the score) and the link. Say when none are available; never supply a score from elsewhere.
- Offers, cheapest per 750 ml first: seller and city, type, bottles and size, price, the discount vs the retail median (auction lots also vs the auction median) and the seller link. Mark pre-arrival offers and auction end times. When nothing is listed, say so.
- Vintage comparisons as a short table. More than about 10 wines: an HTML page per [report.md](../../shared/references/report.md).
