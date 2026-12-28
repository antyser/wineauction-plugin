# Cellar and wishlist tools

The signed-in user's own cellar and wishlist. Free (no MCP credits); without a sign-in every tool returns `AUTH_REQUIRED`. The user sees the same data on wineauction.ai. `lwin7` is the 7-digit code `search_wines` returns; codes starting with 9 are WineAuction's own codes, not Liv-ex LWINs.

## add_cellar_items

| Input | Type / values | Meaning |
|---|---|---|
| `items[]` | 1–100 rows (send 25) | One purchase or holding per row. |
| `items[].name` | text | The wine in standard form (producer, wine or cuvée, appellation or vineyard), written from the user's words without adding any. Needed unless `lwin7` is given. |
| `items[].original_name` | text | The user's text as written, when `name` rewrites it. Kept and returned. |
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
| `summary` | Counts per outcome. Comes first. |
| `next_step` | Only when rows were saved without a wine: how many, and what to do next (pick a candidate or rename the row with `update_cellar_items`). |
| `results[]` | One per row, the rows saved without a wine first, then the rest. |
| `results[].index` | Position of the row in the request. |
| `results[].outcome` | `saved`, `updated` (matched by `external_id`), `unmatched` (saved without a wine), `duplicate`, `rejected`. |
| `results[].item` | The saved row, short: `id`, `source_name`, `original_name` (when kept), `vintage`, `quantity`, `bottle_size_ml`, `location`, `status`, and `lwin7` + `display_name` once it has a wine. `list_cellar` has every field. |
| `results[].candidates[]` | For a row saved without a wine, when there are any: up to 3 `{lwin7, display_name, colour, producer_written, unwritten_words}`, best first, with no score cut-off. `producer_written`: the producer is in the row's name or `original_name`. `unwritten_words`: words of the wine's name in neither. |
| `results[].same_candidates_as` | In place of `candidates` when an earlier row with the same name and vintage got the same ones: that row's `index`. |
| `results[].existing_id`, `existing_quantity` | Only `duplicate`: the row already there. |
| `results[].error` | Only `rejected`: why. |

A row with `lwin7` is recognised; one without has only the name the user wrote and no price. Nothing re-matches it on its own: rename it with `name` or pick a wine with `lwin7` (`update_cellar_items`), or send the same `external_id` again.

## list_cellar

| Input | Type / values | Meaning |
|---|---|---|
| `status` | list of `in_cellar` / `pending` / `consumed`, default in_cellar and pending | Which rows. |
| `location`, `query` | text | Filter by place, or by name. |
| `without_wine` | boolean, default false | Only rows with no wine yet. |
| `sort` | `added_desc` / `vintage_asc` / `name` / `location` | Order. |
| `limit`, `cursor` | ≤100, previous `next_cursor` | Paging. |

| Output | Meaning |
|---|---|
| `items[]` | One row: `id`, `source_name` (as imported, or as renamed), `original_name` (when kept), display name, `lwin7`, `vintage`, `bottle_size_ml`, `quantity`, `location`, `status`, `note`, `price_paid`, `currency`, `match_candidates` (rows without a wine, when there are any), `wineapp_wine_url`. |
| `items[].retail`, `auction` | The reference prices as in [prices.md](../prices.md). |
| `items[].retail_value_usd`, `auction_value_usd` | Value of the whole row; null with no reference. |
| `totals` | `rows`, `bottles`, `retail_value_usd`, `auction_value_usd`, `retail_priced_rows`, `auction_priced_rows`, `retail_unpriced_rows`, `auction_unpriced_rows` (rows left out of that sum), `value_complete` (false only above 500 different wine and vintage pairs, when the values cover the 500 newest), `paid_usd` (rows paid in USD only), `paid_usd_rows`, `paid_other_currency_rows`, `unmatched` (rows without a wine). Totals cover every row the filters match, not only the page. |
| `next_cursor` | Next page, or null. |

## update_cellar_items

`items[]`, 1–100 of `{id, ...}` with any of `quantity`, `drink` (bottles drunk), `location`, `status` (`in_cellar` / `pending` / `consumed`), `note`, `price_paid`, `currency`, `purchased_at`, `purchased_from`, `lwin7`, `picked_by`, `name`, `vintage`, `bottle_size_ml`. `lwin7` links the row to that wine; add `picked_by: "agent"` when you chose the candidate yourself, and leave it out when the user did. `name` (only rows without a wine, not with `lwin7`) replaces the row's name with a fuller one from the user or their source and searches it again like an import; a vintage in the name is kept when the row has none, and the first rename keeps the previous name as `original_name`. `clear: ["lwin7"]` unlinks the row when the user says none of the candidates is right; the row keeps their text and is not linked again automatically. Returns `results[]`, per row `{index, outcome, item?, candidates?, error?}`, outcome `updated`, `not_found` or `rejected`; a row with candidates has up to 3 in `candidates`, as in `add_cellar_items`.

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

Wine rows email the user when the wine appears or gets cheaper. Wider alerts send no email; their matches show on wineauction.ai and in `list_wishlist` with `id`. It is the same list as the bell on wineauction.ai wine pages and the Saved lots tab. Returns `summary`, then `next_step` when any row is `unmatched`, then `results[]` with the `unmatched` rows first; outcomes as in `add_cellar_items` (a saved lot comes back in `lot`); `duplicate` means already on the wishlist. A row's `item` is the full wishlist entry. An `unmatched` row with `candidates` has up to 5 `{lwin7, display_name, region, country, colour}`: ask the user which wine it is, then send `{id: item.id, lwin7}`.

## list_wishlist

| Input | Meaning |
|---|---|
| `query`, `limit`, `cursor` | Filter by name, note, producer or region, and page. |
| `id` | Instead list the offers that match that alert now, new ones first (`new`, `new_count`). Doesn't clear the "new" mark on wineauction.ai. |

`items` holds wines (current lowest offer, discount against the retail reference, retail reference, auction median) and wider alerts (`kind` producer, region, query or vintage), each with its conditions, `alerts` and `cadence`. `lots` (first page only, up to `limit`; `more_lots` counts the rest) holds saved auction lots with house, price, end time, `max_bid` and reminder.

## remove_wishlist_items

`ids`: wishlist ids or saved-lot ids. Returns `{removed, not_found}`.
