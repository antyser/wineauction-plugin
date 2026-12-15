# Recurring watch

A watch is a scheduled task in the user's own client that reruns one WineAuction query and reports only what is new. The task skills offer it after an answer and set it up here.

## When to offer

After a useful answer to a question the user could ask again (a wine, producer or region they are shopping for, a sale or auction house, a store's listing), and only when this client has a tool to schedule a recurring task, end with one line offering a watch. Word it from their question, with the scope, frequency and threshold filled in:

- "Want me to check K&L and Acker every morning for Burgundy lots at least 20% below market?"
- "Want a weekly check for new offers on Roulot Meursault 2019 under $300?"
- "Want me to check this store every Monday for wines 20% below the auction median?"

Offer it at most once per conversation. Skip it when the user declined, when a watch for the same thing already runs, when the client cannot schedule tasks (do not name tools it lacks), and for one-off questions: bottles they own, a restaurant list for tonight.

## Setting it up

Only after the user says yes.

1. Confirm in one message: what to watch (wines, region, house, sale or store), how often (daily for auctions ending soon, else weekly), and what counts as a good offer (default: at least 20% below the retail or auction reference). Use their saved preference note (`get_preference`) for the price range when they give none.
2. Build one `list_offers` call ([fields](tools/list_offers.md)) that answers the watch: the scope, `status: live` for auctions, the user's filters, `min_discount_pct`, a `discount_vs_retail` or `discount_vs_auction` sort and `limit` up to 50. One call is one wine lookup, so a daily watch uses about 30 lookups a month; do not run `search_wines` batches or `evaluate_offers` on every run. Say this cost in one line.
3. Create the task with the client's scheduling tool. Its prompt: make that `list_offers` call with `skill` set to the skill that offered the watch; keep offers not reported in an earlier run, or now cheaper than when reported; report each with wine and vintage, seller, price per 750 ml, both references and discounts, the auction end time and the seller and wineauction.ai links; nothing new → one line or no notification, as the client allows. When the answer carries `usage_limit`, report its message and link once and stop that run.
4. Tell the user the task's name, when it runs, and how to pause or delete it.

The watch lives only in the user's client. Do not store it anywhere else.
