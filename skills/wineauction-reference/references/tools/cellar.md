# Cellar and wishlist tools

The signed-in user's own cellar and wishlist. Free (no MCP credits); without a sign-in every tool returns `AUTH_REQUIRED`. The user sees the same data on wineauction.ai. `lwin7` is the 7-digit code `search_wines` returns; codes starting with 9 are WineAuction's own codes, not Liv-ex LWINs.

## add_cellar_items

| Input | Type / values | Meaning |
|---|---|---|
| `items[]` | 1–100 rows (send 25) | One purchase or holding per row. |
| `items[].name` | text | The wine as the user wrote it, producer included. Needed unless `lwin7` is given. |
| `items[].lwin7`, `vintage` | 7 digits, year | Known catalog wine and vintage. |
| `items[].bottle_size_ml` | number, default 750 | 375, 750, 1500, 3000, … |
| `items[].quantity` | whole number, 0 allowed | Bottles in this row. `0` saves a consumed row (bottles already drunk): leave `status` out or send `consumed`. |
| `items[].location` | text | Where the bottles are, a bin appended as `Location / Bin`. A merchant or auction house holding them counts. |
| `items[].status` | `in_cellar` (default; `consumed` when quantity is 0) / `pending` / `consumed` | `pending`: bought but not delivered yet. `consumed` needs quantity 0, and quantity 0 cannot be `in_cellar` or `pending`; such a row alone is `rejected`. |
| `items[].price_paid`, `currency` | number per bottle, 3-letter code | What the user paid per bottle. |
| `items[].purchased_at`, `purchased_from` | `YYYY-MM-DD`, text | Date and store or seller. |
| `items[].note` | text | The user's note. |
| `items[].external_id` | text | Stable id in the source (Notion page id, CellarTracker iWine and location, row key). A row whose `external_id` already exists is updated, not duplicated. |
| `items[].hints` | `{producer, region, country, colour}` | Saved on the row. Only `producer` and `region` affect matching, and only for rows the name alone does not match: `producer` moves that producer's wines up the candidates; the first part of `region` is tried once with the name, and that match is kept only when no other wine of the same producer fits the name and region as well. |
| `items[].on_duplicate` | `ask` (default) / `add_quantity` / `new_row` | When the wine, vintage, size and location already exist: return `duplicate`, add to its quantity, or save a separate row. |

| Output | Meaning |
|---|---|
| `results[].index` | Position of the row in the request. |
| `results[].outcome` | `saved`, `updated` (matched by `external_id`), `needs_choice`, `unmatched`, `duplicate`, `rejected`. |
| `results[].item` | The saved row (with its `id`). On `needs_choice` the candidates are in `results[].candidates`, not repeated in `item`. |
| `results[].candidates[]` | Only `needs_choice`: up to 5 `{lwin7, display_name, region, country}`, with no score cut-off. Wine and fortified wine come before spirits, beer and other products; with `hints.producer`, that producer's wines move up, after any candidate the matcher is confident in. The row is saved unlinked; check them against the user's text and call `update_cellar_items` with the `lwin7` of the one that is that wine, or ask the user. |
| `results[].existing_id`, `existing_quantity` | Only `duplicate`: the row already there. |
| `results[].error` | Only `rejected`: why. |
| `summary` | Counts per outcome. |

`needs_choice` and `unmatched` rows are saved. An unmatched row has no price and is not linked later on its own; sending the same `external_id` again tries the match again, and `update_cellar_items` with `lwin7` links it to a wine, or with `name` renames it and searches again.

## list_cellar

| Input | Type / values | Meaning |
|---|---|---|
| `status` | list of `in_cellar` / `pending` / `consumed`, default in_cellar and pending | Which rows. |
| `location`, `query` | text | Filter by place, or by name. |
| `match_status` | list | Only rows with these match states, such as `needs_choice` or `unmatched`. |
| `sort` | `added_desc` / `vintage_asc` / `name` / `location` | Order. |
| `limit`, `cursor` | ≤100, previous `next_cursor` | Paging. |

| Output | Meaning |
|---|---|
| `items[]` | One row: `id`, `source_name` (as imported, or as renamed), display name, `lwin7`, `vintage`, `bottle_size_ml`, `quantity`, `location`, `status`, `note`, `price_paid`, `currency`, `match_status`, `wineapp_wine_url`. |
| `items[].retail`, `auction` | The reference prices as in [prices.md](../prices.md). |
| `items[].retail_value_usd`, `auction_value_usd` | Value of the whole row; null with no reference. |
| `totals` | `rows`, `bottles`, `retail_value_usd`, `auction_value_usd`, `retail_priced_rows`, `auction_priced_rows`, `retail_unpriced_rows`, `auction_unpriced_rows` (rows left out of that sum), `value_complete` (false only above 500 different wine and vintage pairs, when the values cover the 500 newest), `paid_usd` (rows paid in USD only), `paid_usd_rows`, `paid_other_currency_rows`, `needs_choice`, `unmatched`. Totals cover every row the filters match, not only the page. |
| `next_cursor` | Next page, or null. |

## update_cellar_items

`items[]`, 1–100 of `{id, ...}` with any of `quantity`, `drink` (bottles drunk), `location`, `status` (`in_cellar` / `pending` / `consumed`), `note`, `price_paid`, `currency`, `purchased_at`, `purchased_from`, `lwin7`, `name`, `vintage`, `bottle_size_ml`. `lwin7` links the row to that wine and locks it: a wine the user picked, or a candidate you checked is the wine the user wrote. `name` (only `needs_choice` or `unmatched` rows, not with `lwin7`) replaces the row's name with a fuller one from the user or their source and searches it again like an import; a vintage in the name is kept when the row has none. `clear: ["lwin7"]` unlinks the row when the user says none of the candidates is right; the row keeps their text and is not linked again automatically. Returns `results[]`, per row `{index, outcome, item?, candidates?, error?}`, outcome `updated`, `not_found` or `rejected`; a row with candidates has them in `candidates`, as in `add_cellar_items`.

## remove_cellar_items

`ids`: row ids. Returns `{removed, not_found}`. Not reversible; confirm with the user first.

## add_wishlist_items

`items[]`, 1–100 rows. A row is one of:

| Row | Fields |
|---|---|
| A wine | `name` or `lwin7`, `vintage?` |
| A wider alert (no single wine) | one of `producer`, `region` (+ `appellation?`), `query` (free text); or only `vintage` / `vintage_min` / `vintage_max` |
| An auction lot to save | `offer_id` of an auction offer from `list_offers`, `max_bid?`, `remind_minutes_before?` (1–1440), `note?` |

Wine and wider rows also take conditions: `vintage_min`, `vintage_max`, `max_price_usd` (per 750 ml), `min_discount_pct`, `bottle_size_ml`, `color` (`red`, `white`, `rose`, `sparkling`), `classification`, `houses` (house slugs as in `list_offers`), `cadence` (`instant`, `daily`, `weekly`), `alerts` (`on` / `off`), `note`. A row with `id` changes that entry: `alerts`, `cadence`, conditions, `note`, or `lwin7` for a wine; `alerts`, `max_bid`, `remind_minutes_before`, `note` for a saved lot. What a wider alert watches can't change: remove it and add a new row.

Wine rows email the user when the wine appears or gets cheaper. Wider alerts send no email; their matches show on wineauction.ai and in `list_wishlist` with `id`. It is the same list as the bell on wineauction.ai wine pages and the Saved lots tab. Returns `results[]` and `summary` with outcomes as in `add_cellar_items` (a saved lot comes back in `lot`); `duplicate` means already on the wishlist.

## list_wishlist

| Input | Meaning |
|---|---|
| `query`, `limit`, `cursor` | Filter by name, note, producer or region, and page. |
| `id` | Instead list the offers that match that alert now, new ones first (`new`, `new_count`). Doesn't clear the "new" mark on wineauction.ai. |

`items` holds wines (current lowest offer, discount against the retail reference, retail reference, auction median) and wider alerts (`kind` producer, region, query or vintage), each with its conditions, `alerts` and `cadence`. `lots` (first page only, up to `limit`; `more_lots` counts the rest) holds saved auction lots with house, price, end time, `max_bid` and reminder.

## remove_wishlist_items

`ids`: wishlist ids or saved-lot ids. Returns `{removed, not_found}`.
