---
name: cellar-import
description: "Import, track and edit the user's own wine cellar and wishlist in WineAuction. Use when the user wants to import or move their cellar from a Notion database, Excel or CSV sheet, or a CellarTracker, Vivino or InVintory export, or from a photo of bottles or a receipt; says \"import my cellar\", \"add these bottles to my cellar\", \"track my wine inventory\", \"I bought 6 bottles of Ridge Monte Bello 2016, put them in the garage\", \"what's in my cellar\", \"drank a bottle of the 2010 Lafite\", \"move these to WineBank\"; or says \"add to my wishlist\", \"I want to buy\", \"alert me when this is cheaper\". Not for valuing bottles (cellar-valuation) or pricing one wine (wine-info)."
---

# Cellar and wishlist

Save the user's bottles and wanted wines to their WineAuction account, and keep them current. Write to the user in their language. The cellar and wishlist are private to the user. These tools are free (no MCP credits) and need a signed-in account; `AUTH_REQUIRED` → tell the user to sign in to the WineAuction connector in their client's connector settings and stop.

Pass `skill: "cellar-import"` on every WineAuction tool call you make for this skill. It only tells WineAuction which skill made the call; it does not change any answer.

Fields and outcomes of the seven tools are in [cellar.md](../wineauction-reference/references/tools/cellar.md).

## Import

1. **Read the source** with whatever you have. Notion connector: find the database, query it and read every row, following pagination to the end. Spreadsheet or CSV: parse the columns. CellarTracker CSV: `iWine, Wine, Vintage, Size, Quantity, Location, Bin, Price, Note…`. Photo or receipt: read each label. Count the rows before sending, so you can check the totals at the end.
2. **Map each row** to an item:
   - wine name → `name`, the user's text as-is, with the producer in front when it is a separate column; vintage → `vintage`; producer, region, country, type or colour columns → `hints`.
   - size → `bottle_size_ml` (375, 750, 1500, 3000, …; "Magnum" = 1500, "Half" = 375). Leave it out for 750.
   - `quantity` (bottles). Location → `location`, with the bin appended as `Location / Bin`.
   - price per bottle → `price_paid` with `currency`; if the source gives a total for several bottles, divide it. Purchase date → `purchased_at` as `YYYY-MM-DD`; store or seller → `purchased_from`; notes → `note`.
   - a stable source id → `external_id`: the Notion page id, CellarTracker `iWine` plus location, or the spreadsheet's own row key. It makes a second import update rows instead of duplicating them.
   - A merchant or auction house holding the bottles (klwines, Acker, Spectrum, WineBank) is still a `location`. If the source says they are not delivered yet, set `status: "pending"`.
   - Rows the source marks as drunk or consumed, or with 0 bottles left, go in the same calls with `quantity: 0`; leave `status` out.
   - Do not invent a vintage, price or date. Leave out what the source does not give.
3. **Send 25 rows per `add_cellar_items` call**, one call after another. Several source rows that are the same wine, vintage, size and location but different purchases → `on_duplicate: "new_row"`. When the user is adding bottles of something they already have, ask whether to add to the quantity (`add_quantity`) or keep a separate row (`new_row`); with neither, the default `ask` returns `duplicate`.
4. **Report** after the last batch: rows saved, updated, needing a choice, not recognised, duplicates and rejected, and check that they add up to the rows read. Say what was rejected and why.
   - Before reporting, settle `needs_choice` and `unmatched` rows yourself with `update_cellar_items`:
     - When one candidate is the wine the user wrote (same producer and cuvée, vineyard or appellation, allowing spelling, translation and naming variants), send `{id, lwin7}`. Not when the candidate names a cuvée or bottling the user did not write and another candidate fits as well. A mixed lot or a row of several wines is not one wine: leave it.
     - When the name lacks the producer or cuvée and the user's source has it (another column, a note, the receipt), send `{id, name}` with the fuller name. The row is searched again; the reply has its new match or `candidates`, so check again.
     - Never add words the source does not have.
   - Then ask the user once about the rows still open, in one numbered list: lead with the first candidate ("Is it X?"), or say what the name lacks (producer, cuvée). Apply each answer with `{id, lwin7}` or `{id, name}`.
   - `unmatched` rows stay saved with the user's own text and have no price until linked; importing the same `external_id` again tries the match again.
   - `duplicate`: show the existing row (`existing_id`, `existing_quantity`) and ask what to do.
5. Offer a valuation of the saved cellar with the cellar-valuation skill.

## Everyday edits

Find the row id with `list_cellar` and a `query`; if more than one row matches, ask which.

- **Drank a bottle**: `update_cellar_items` `{id, drink: 1}`. `drink` is the number of bottles drunk.
- **Moved bottles**: update `location`. **Arrived**: `status: "in_cellar"`. **Fix a field**: update it.
- **Mistake or sold**: `remove_cellar_items` after the user confirms; it cannot be undone.
- **What's in my cellar**: `list_cellar` (sort and filter as asked), 100 rows per page, following `next_cursor`. Give the totals and the rows grouped as the user asked; mention `needs_choice` and `unmatched` counts if above zero.

## Wishlist

`add_wishlist_items` takes the same wine fields plus an optional `max_price_usd` (per 750 ml) and `note`. It is the same list as the bell on wineauction.ai wine pages, and the user gets email alerts when a wine appears or gets cheaper. Handle `needs_choice` as above. It also takes wider alerts (a producer, region or search text, with conditions such as minimum discount or auction houses), auction lots to save (`offer_id` from `list_offers`), and `alerts: "off"` to pause an entry; see [the tool reference](../wineauction-reference/references/tools/cellar.md). `list_wishlist` shows each wine with its current lowest offer and discount, wider alerts and saved lots; with an entry's `id` it lists the offers matching it now. `remove_wishlist_items` removes entries and saved lots.

"I bought it" → `add_cellar_items` with the details the user gave, then offer `remove_wishlist_items` for that entry.

## Limits

These tools cannot buy, bid or contact a seller. The only things they write are the user's cellar and wishlist.
