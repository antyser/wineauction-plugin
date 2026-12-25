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
| `results[].candidates[]` | Only `needs_choice`: up to 5 `{lwin7, display_name, region, country}`, with no score cut-off. Wine and fortified wine come before spirits, beer and other products; with `hints.producer`, that producer's wines move up, after any candidate the matcher is confident in. The row is saved unlinked; ask the user, then call `update_cellar_items` with `lwin7`. |
| `results[].existing_id`, `existing_quantity` | Only `duplicate`: the row already there. |
| `results[].error` | Only `rejected`: why. |
| `summary` | Counts per outcome. |

`needs_choice` and `unmatched` rows are saved. Candidates come best first. An unmatched row has no price until it is linked; Search tries every unlinked row again each day and links it when it is sure (never a row the user confirmed or unlinked). `update_cellar_items` with `lwin7` links a row to the wine the user picked.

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
| `items[]` | One row: `id`, `source_name` (as imported), display name, `lwin7`, `vintage`, `bottle_size_ml`, `quantity`, `location`, `status`, `note`, `price_paid`, `currency`, `match_status`, `wineapp_wine_url`. |
| `items[].retail`, `auction` | The reference prices as in [prices.md](../prices.md). |
| `items[].retail_value_usd`, `auction_value_usd` | Value of the whole row; null with no reference. |
| `totals` | `rows`, `bottles`, `retail_value_usd`, `auction_value_usd`, `retail_priced_rows`, `auction_priced_rows`, `retail_unpriced_rows`, `auction_unpriced_rows` (rows left out of that sum), `value_complete` (false only above 500 different wine and vintage pairs, when the values cover the 500 newest), `paid_usd` (rows paid in USD only), `paid_usd_rows`, `paid_other_currency_rows`, `needs_choice`, `unmatched`. Totals cover every row the filters match, not only the page. |
| `next_cursor` | Next page, or null. |

## update_cellar_items

`items[]`, 1–100 of `{id, ...}` with any of `quantity`, `drink` (bottles drunk), `location`, `status` (`in_cellar` / `pending` / `consumed`), `note`, `price_paid`, `currency`, `purchased_at`, `purchased_from`, `lwin7`, `vintage`, `bottle_size_ml`. `lwin7` links the row to that wine; use it only for a wine the user picked. `clear: ["lwin7"]` unlinks the row when the user says none of the candidates is right; the row keeps their text and is not linked again automatically. Returns `results[]`, per row `{index, outcome, item?, error?}`, outcome `updated`, `not_found` or `rejected`.

## remove_cellar_items

`ids`: row ids. Returns `{removed, not_found}`. Not reversible; confirm with the user first.

## add_wishlist_items

`items[]`, 1–100 of `{id?, name?, lwin7?, vintage?, bottle_size_ml?, max_price_usd?, note?}`. `max_price_usd` is per 750 ml; the user is emailed when the wine appears or gets cheaper. It is the same list as the bell on wineauction.ai wine pages. Returns `results[]` and `summary` with outcomes as in `add_cellar_items`; `duplicate` means already on the wishlist. A row with `id` edits that entry.

## list_wishlist

| Input | Meaning |
|---|---|
| `query`, `limit`, `cursor` | Filter by name and page. |

Each item has the wine, its current lowest offer, the discount against the retail reference, the retail reference, the auction median, `max_price_usd`, `note` and alert information. `other_rules` counts alert rules that are not wishlist entries.

## remove_wishlist_items

`ids`: wishlist ids. Returns `{removed, not_found}`.
