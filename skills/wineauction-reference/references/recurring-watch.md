# Recurring watch

A watch is a scheduled task in the user's own client that reruns one WineAuction query and reports what is worth their attention. The task skills offer it after an answer and set it up here.

## When to offer

After a useful answer to a question the user could ask again (a wine they are shopping for, live lots in a sale or house, a store's listing), and only when this client has a tool to schedule a recurring task, end with one line offering a watch. Word it from their question, with the scope, frequency and threshold filled in:

- "Want me to check Acker every morning for Burgundy lots at least 35% below market?"
- "Want a weekly check for offers on Roulot Meursault 2019 under $300?"
- "Want me to check this store every Monday for wines at least 35% below market?"

Offer it at most once per conversation; a watch suggested among the setup skill's next questions counts as that offer. Skip it when the user declined, when a watch for the same thing already runs, when the client cannot schedule tasks (do not name tools it lacks), and for one-off questions: bottles they own, a restaurant list for tonight, past auction results.

## Setting it up

Only after the user says yes.

1. Confirm in one message: what to watch, how often, and the threshold. Default to once a day, or weekly for a store; never more often than daily unless the account has no monthly limit (`usage.period` is `day`). Use their saved preference note (`get_preference`) for the price range when they give none.
2. Build one `list_offers` call ([fields](tools/list_offers.md)). It needs a scope: a `wine_id`, a `wines` list (up to 10 `lwin7`s), one place (`auction_slug` or one `house`, or a `merchant_id` with `offer_type`), or every live auction lot (`offer_type: auction`, `status: live`, no place). Add the user's filters (`region`, `color`, `max_price_usd`, `mixed_lot`).
   - A price threshold ("under $300"): `max_price_usd` and `sort: price_asc`, no discount floor.
   - A deal threshold: `min_discount_pct` (default 35; it matches offers that far below the retail median, and auction lots that far below either median) with a `discount_vs_retail` sort, or `discount_vs_auction` for auction lots.
   - `limit` 25 is enough for one report.

   One call is one wine lookup however many wines it lists, so put every watched wine in one `wines` list rather than one call per wine. A daily watch uses about 30 lookups a month; a watch over two houses or sales is two calls per run. Do not run `search_wines` batches or `evaluate_offers` on every run.

   Check the cost against the account: the last WineAuction answer's `usage` gives `remaining_lookups`, `limit` and `resets_at`. With a monthly limit, say in one line how many lookups the watch uses a month and whether what is left covers it until `resets_at`. If the user asks for hourly runs, say how many days the allowance would last (calls per run × runs per day) and suggest daily instead.
3. Create the task with the client's scheduling tool. Its prompt:
   - Make that `list_offers` call with `skill` set to the skill that offered the watch.
   - Leave out mixed lots without references and rows whose reference rests on one or two offers or sales ([prices.md](prices.md)).
   - When the previous run's report is available in the task's history, report only offers whose `offer_id` is new or whose `price_per_bottle_usd` dropped; otherwise report the current top five and say they may repeat.
   - For each: wine and vintage, seller, price per 750 ml, both references, the discount vs the retail median (auction lots also vs the auction median), the auction end time, and the seller and wineauction.ai links. Nothing to report → one line or no notification, as the client allows.
   - When the answer's `usage` shows a monthly limit with fewer `remaining_lookups` than the runs left before `resets_at`, say once that the watch will stop when they run out and suggest running it less often.
   - When the answer has a `usage_limit` object (the account's lookups are used up until `resets_at`), report its `message`, `resets_at` and `upgrade_url` once and stop that run.
4. Tell the user the task's name, when it runs, and how to pause or delete it. For a single sale, give its end date and say to delete the task after it, or have the task stop reporting once every lot has ended.

The watch lives only in the user's client. Do not store it anywhere else.
