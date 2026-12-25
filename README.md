# WineAuction plugin

Compare presented wine offers with retail and auction market prices, and find wine prices, historical auction sales, current offers, and available critic reviews. The data comes from [WineAuction](https://wineauction.ai).

## What it adds

- **WineAuction connector** (`https://wineauction.ai/api/mcp`): you sign in with your WineAuction account the first time you use it.
- **Skills**, one per use case:
  - `restaurant-wine-list`: a restaurant wine list you bring (photo, PDF, link or text), or a named restaurant. Shows the markup of each bottle over retail and auction prices.
  - `merchant-offer-check`: a merchant email, newsletter, futures offer, price list or a single quoted price. Judges each price against the market.
  - `auction-lots`: an auction sheet or lots you bring, or a named auction or house. Lots below market, lots ending soon, sale results, and a recurring watch.
  - `wine-info`: a wine, producer, vintage or region: retail and auction prices, past sales, critic reviews and where it is currently offered.
  - `cellar-valuation`: a list of bottles you own. Value per bottle and in total, at auction and at retail.
  - `cellar-import`: import your cellar from Notion, a spreadsheet, a CellarTracker or Vivino export or a photo, keep it current (drank a bottle, moved bottles) and keep a wishlist with price alerts. Free; needs sign-in.
  - `wine-preferences`: remember, show, change or clear your saved wine preference note: how you buy wine, your usual budget and the wines you like or avoid.
  - `setup`: run it once after installing ("Set up WineAuction"). It asks what wine, price or list you are looking at, or shows a live auction lot below market, answers with real prices, offers to remember how you buy wine and your budget as your preference note, and suggests three next questions. On request it sets up a recurring check of your inbox for good merchant deals in your own client.
  - `wineauction-reference`: shared tool fields, price-reading rules, list parsing and the HTML report renderer that the skills above link to.

Version 1.5.1 tells agents that `auction_slug` or `house` alone lists auction lots, that a house's results read fastest with `status: closed` and `sort: recent`, and that `offer_type: auction` with `status: live` and no place lists live lots across every sale. Version 1.5.0 adds the `cellar-import` skill and seven tools (`add_cellar_items`, `list_cellar`, `update_cellar_items`, `remove_cellar_items`, `add_wishlist_items`, `list_wishlist`, `remove_wishlist_items`) for your own cellar and wishlist; `cellar-valuation` values your saved cellar when you do not paste a list. The OpenAI package leaves `cellar-import` out. Version 1.4.4 rewrites the OpenAI package's wine-info description: wine price information at retail, at auction and on restaurant lists, with English examples. Version 1.4.2 makes a watch run at most daily on a monthly allowance, with every watched wine in one call, and says up front how long the allowance covers it. Version 1.4.1 has the price skills offer a scheduled watch after an answer (one `list_offers` query that reports only new offers) when the client can schedule tasks. Version 1.4.0 adds Gemini: a Gemini CLI extension (`gemini-extension.json`) and an Antigravity plugin (`.antigravity-plugin/plugin.json`, `mcp_config.json`) with the same skills and connector. Version 1.3.4 rewords the OpenAI package's skill descriptions without comparisons to other sources and leaves the settings line out of that package. Version 1.3.3 offers one optional line for your assistant's settings (Claude: Your Claude > Instructions; ChatGPT: Custom instructions) so it checks WineAuction in every chat, after setup or after saving preferences. Version 1.3.2 makes the skills trigger on wine price, value and where-to-buy questions that never name WineAuction. Version 1.3.1 adds the `wine-preferences` skill. Version 1.3.0 added the `setup` skill and two tools, `get_preference` and `save_preference`, for your wine preference note.

## Install

Claude Code:

```
/plugin marketplace add antyser/wineauction-plugin
/plugin install wineauction@wineauction
```

Then run `/mcp` and sign in to `wineauction`, and say "Set up WineAuction" to save your preferences.

Codex:

```
codex plugin marketplace add antyser/wineauction-plugin
```

Then install **WineAuction** from the plugin directory and sign in when asked.

Gemini CLI:

```
gemini extensions install https://github.com/antyser/wineauction-plugin
```

Then run `/mcp auth wineauction` in Gemini CLI and sign in with your WineAuction account.

Antigravity (app and CLI):

```
agy plugin install https://github.com/antyser/wineauction-plugin
```

Antigravity opens a browser to sign in the first time the WineAuction server connects.

Gemini app (gemini.google.com, connector only): open Settings, then Connected Apps, click Add a custom app, paste `https://wineauction.ai/api/mcp`, click Next and sign in with your WineAuction account. Google currently offers custom apps to personal accounts in the US, in English. Type `@WineAuction` in a prompt to use it.

Claude (web, desktop and Cowork), connector only: open Customize > Connectors, search for **WineAuction** in the directory, click Connect and sign in with your WineAuction account.

Claude with the skills: go to Customize > Plugins, add the marketplace `antyser/wineauction-plugin`, then install **WineAuction**. Open the plugin's Connectors tab and connect the WineAuction connector, signing in with your WineAuction account.

ChatGPT (connector only, until the plugin is listed in ChatGPT's directory): open chatgpt.com/plugins, click Add, then Add custom MCP server. Name it WineAuction, paste `https://wineauction.ai/api/mcp`, keep Authentication on OAuth, tick "I understand and want to continue", click Create as a plugin, and sign in with your WineAuction account.

The repo carries one manifest set per client: `.claude-plugin/` and `.mcp.json` for Claude, `plugin.json`, `mcp.json` and `.agents/plugins/` for OpenAI, `gemini-extension.json` for Gemini CLI, and `.antigravity-plugin/plugin.json` with `mcp_config.json` for Antigravity. The skills in `skills/` are shared.

Step-by-step instructions for every app are at [wineauction.ai/mcp](https://wineauction.ai/mcp).

## Data

The plugin does not collect anything itself. Each tool call sends your query (wine names, filters, or the prices you ask it to evaluate) to `https://wineauction.ai/api/mcp` and returns results. All tools only read data, except `save_preference`, which saves the preference note you approve in the setup skill; you can view or edit it at https://wineauction.ai/settings. The inbox deal watch runs in your own client: your emails are not sent to WineAuction, only the wine names and prices being compared. The HTML report is generated locally and loads Google Fonts when viewed with network access; without it, system fonts are used. See the [privacy policy](https://wineauction.ai/privacy) and [terms](https://wineauction.ai/terms).

## Support

Open an issue at [github.com/antyser/wineauction-plugin/issues](https://github.com/antyser/wineauction-plugin/issues).

## Notes

- Prices are USD per 750 ml. Auction prices include the buyer's premium.
- `evaluate_offers` judges up to 25 rows per call in the skills; long lists are sent in batches.
- The tools cannot bid, buy or contact anyone. The only thing they write is your preference note.

## Build and verify a release

All versioned manifests (`plugin.json`, `.claude-plugin/plugin.json`, `gemini-extension.json`, `.antigravity-plugin/plugin.json`) and `server.json` use the same release version. `server.json` is the official MCP Registry entry; `.github/workflows/mcp-registry.yml` publishes it when it changes on `main`, and the registry only accepts a new version. The portable package keeps `plugin.json`, `mcp.json`, `skills/` and `assets/` at the repository root; the Claude marketplace manifests remain available alongside them. The 30-row newsletter under `review/fixtures/` is synthetic supplied-price input for workflow review, not a set of real merchant offers or market references.

Natural-language skill-routing examples are kept separately in `review/trigger-cases.json`, one per task skill; the OpenAI review cases continue to cover the six connector tools and the existing workflow examples.

After committing the release candidate, build the ZIP from tracked files with:

```
python3 scripts/build_release.py
```

The default output is `~/Downloads/wineauction-plugin-1.4.4.zip`. To verify a candidate commit and its packaged renderer, run:

```
scripts/local_ci.sh "$(git rev-parse HEAD)"
```

The local check requires a clean checkout at the supplied commit, validates the manifests and review cases, builds and inspects the ZIP, and exercises the renderer from the archive. It uses Python 3 and Node.js.

### OpenAI package

OpenAI's plugin review does not accept two skills, so the ZIP uploaded to OpenAI is a variant of the full plugin, built from the same commit:

- `python3 scripts/build_release.py` builds the full plugin for Claude and Codex (all seven task skills and `skills/wineauction-reference`).
- `python3 scripts/build_openai_package.py` builds `~/Downloads/wineauction-plugin-1.5.1-openai.zip`. It drops `skills/auction-lots`, `skills/setup` and `skills/cellar-import` (the connector there is read-only) (app onboarding is not accepted for broad discovery; `wine-preferences` carries the preference note instead), moves `skills/wineauction-reference` to a root `shared/` folder without its `SKILL.md` and `agents/`, rewrites the `../wineauction-reference/` links to `../../shared/`, keeps only `plugin.json`, `mcp.json`, `LICENSE`, `assets/`, `skills/` and `shared/`, and applies the files under `openai/` over the result (same paths as in the package): the app-name `plugin.json`, an `mcp.json` without its own OAuth block, an OpenAI-specific `README.md`, the task `SKILL.md` files that need neutral wording (including `wine-preferences` without the every-chat settings line) (the overlay never holds a dropped skill, and its `plugin.json` has no `onboardingSkill`) and the shared references that use neutral price-research wording. The full plugin ZIP also carries `openai/`; the repo has no `.gitattributes` export rules because the Claude directory rejects them.

The OpenAI build checks that no file links to a missing path, that nothing still references `auction-lots` or `wineauction-reference`, and that no secret-like material is packaged. Both builds run in `scripts/local_ci.sh`. Edit the `openai/` copy, not the tracked file, to change what OpenAI receives.
