# MarketLens

[עברית](README.he.md)

A single-file web app that helps you judge whether a product is worth importing and reselling. It pulls Amazon **Best Sellers** lists from third-party data providers, shows them in a sortable table, and gives a per-product decision summary built from numbers only.

**Principle: zero guesses.** If a number is not in the provider's response, the app shows `—` or says "no data". It never invents a figure.

- One HTML file, no build step, no server. Open it in a browser or host it on GitHub Pages.
- Hebrew, English and Russian, including right-to-left layout.
- Your API keys and data stay in your browser (`localStorage`).

> Amazon publishes neither a sales figure nor the formula behind its ranks. MarketLens relays what the providers return. It does not predict sales or profit.

## Features

- **Market overview:** products loaded, average rating, requested category, top-ranked product, and a searchable, sortable table. A slider keeps the first 50–200 products (step 10).
- **Category comparison:** median price, average rating and median reviews for the categories you have loaded.
- **My categories:** add, hide and manage Best Sellers categories.
- **Product research:** paste an ASIN, an Amazon link or a product name. The app first uses data it already loaded (free). Fetching full details costs one provider request and is optional.
- **Decision summary:** a score out of 100 from profitability, risk, demand, competition and stability. Bands: 75+ Recommended, 55–74 Check again, 35–54 High risk, below 35 Do not enter. Components without data are left out and the rest are rescaled.
- **Profit calculators:** standard and reverse, with fulfillment-method options.
- **Review phrase counter:** paste critical reviews and see repeated 2–3 word phrases. A plain count, no AI.
- **My products:** save products, compare them side by side, copy the comparison as text.
- **Rank history:** repeated snapshots of a product's rank feed the Stability component (3 snapshots or more).
- **Backup and restore:** export or import your settings, saved products and manual sales estimates as JSON.
- **Built-in help:** 23 sections in all three languages.
- **Route visibility:** a line under each provider says whether the last request went direct or through the Worker, and why the first route failed (refused, timed out, network error).
- **Safety nets:** a local request counter per provider, a stale-cache notice (older than 6 hours), an offline banner, and failover between providers.

## How products are ranked

MarketLens does not rank products itself. The number in the Rank column is the rank the provider returns for that category list (fields such as `rank`, `position`, `best_seller_rank`, `sales_rank`, `bsr`).

- If at least half the products have a rank and none of those repeat, the list is sorted from 1 upward. A product without a rank shows — and goes last.
- Otherwise (repeated ranks, or more than half missing) the provider's numbers are ignored and products are numbered 1, 2, 3… in the order the provider returned them. The log says so.
- The sort dropdown (sales, price, rating, reviews) only reorders the products the slider kept. The Rank column keeps its number and is not a sales ranking.
- Sales sort reads the provider's sales text (`100K+` means at least 100,000). Products without a figure come last.
- Results the provider marks as sponsored get a **Sponsored** tag. They stay in the list unless you choose **Hide sponsored** in the **Sponsored** menu (**Only sponsored** shows just the ads). The filter changes the table only.
- Products are saved separately for each marketplace. The category box accepts a Best Sellers link or a category id, not a product page.
- Request addresses are under **Advanced settings** on each provider card (open by itself when an address is missing). Messages appear at the bottom of the screen, a failed load is also explained under the Refresh button, and the sort choice is kept after a reload.
- Every failed attempt is explained in the chain log (route, host, HTTP code, time, reason, what to do, local quota), with a short version under the Refresh button.
- The default SerpApi address includes `page=1`, so loading more than 50 products may use several requests. Not verified against the live service.

## Data providers

The app tries providers in this order and moves to the next on failure.

| # | Provider | Notes |
|---|----------|-------|
| 1 | OpenWeb Ninja | Default request URL included. |
| 2 | APIWren (RapidAPI) | Default addresses are filled in. Israel is not supported. |
| 3 | ScrapeIt | 3,000 free credits a month (a Best Sellers request costs 30, so about 100). At most 2 pages (100 products). Israel is not supported. Needs `api.scrapeit.io` in `EXTRA_HOSTS`. Not tested with a real key. |
| 4 | JWS Amazon-Scraper (RapidAPI) | Subscribe on RapidAPI and paste the request URL from the provider's code snippets. |
| 5 | Canopy API | Needs a key. Its host must be added to `EXTRA_HOSTS` in the Worker. |
| 6 | FlyByAPIs | Paste the request URL from the provider's code snippets. |
| 7 | SearchApi | Default addresses are filled in. Free requests are one-time. Needs `www.searchapi.io` in the Worker's `EXTRA_HOSTS`. |
| 8 | Search1API | Default addresses are filled in. Free credits are one-time. Israel is not supported. Needs `api.search1api.com` in `EXTRA_HOSTS` and the `authorization` header allowed by the Worker. |
| 9 | SerpApi | Returns search results, not an official Best Sellers list. The table says so. |

Limits shown in Settings are 100, 100, 100, 1,000, 100, 100, 100, 100 and 250 requests respectively (SearchApi and Search1API are one-time). APIWren, SearchApi and Search1API were not verified live. The provider's own dashboard is the authority. The app's counter is a local estimate.

**How requests are counted:** a request counts unless there is proof it did not reach the provider. A direct request that fails (for example a CORS block) and is then retried through the Worker therefore counts twice. If a provider needs the Worker, enable **"Use the Worker first; if it fails, try the provider directly"** (Settings → Worker) to avoid the double count. Under each provider the app shows the **last route** a request took (direct or through the Worker, and what happened to the route tried first), so you can see which one is really used.

## Setup

1. Open `index.html` in a browser (or host it, see below).
2. Settings → paste an API key for at least one provider (and a request URL where required).
3. Press **Refresh data**.

Keys are stored in `localStorage` and are sent only to the provider (or to your Worker). **A backup file contains your keys. Keep it private.**

### Optional: Cloudflare Worker (CORS proxy)

Some providers do not allow browser requests (CORS). `worker/marketlens-worker.js` is a small Cloudflare Worker that forwards requests.

- Set `TOKEN` as a secret and `ALLOWED_ORIGINS` to your site, for example `https://USER.github.io`.
- Put the Worker address in Settings. The template must include `&token=...` when a token is set.
- Check it: open the Worker address without parameters and look for `"ok":true`. `"token_required":true` means the template is missing the token.
- Do not press **Test this provider** repeatedly. Each attempt counts as a provider request.

### Deploy to GitHub Pages

1. Export a backup first. `localStorage` does not carry over to a new address, so you will enter your keys again.
2. Upload `marketlens_without_tester.html` as `index.html`.
3. Enable Pages for the repository.
4. Set `ALLOWED_ORIGINS` in the Worker to the Pages address, then test it in the browser.

## Repository layout

```
index.html                       the app (this is marketlens_without_tester.html)
marketlens.html                  development copy with the built-in tester (do not deploy)
worker/marketlens-worker.js      optional CORS proxy
tests/                           offline test scripts (see below)
README.md  README.he.md
```

## Testing

- **Built-in tester** (`marketlens.html`): run it from its panel. *Sim* mode uses simulated providers and costs nothing. *Real* mode sends real requests to your providers, so it uses your quota, with a per-provider cap. The tester keeps its issue log between runs, so a repeated warning is counted again.
- **Full diagnostics** (button *Full diagnostics (live)* in the tester panel): checks every configured provider on both routes (direct and through the Worker), the Worker itself (health, token, CORS preflight for the provider headers, refusal of unknown hosts, latency), data quality of the answers, storage and quota consistency. It sends about 2 real requests per provider and 5 free probes to the Worker, then produces a report in the app language (English or Hebrew) with a verdict (healthy / working with problems / not working / not configured) and, for every problem, the evidence, the likely cause and what to do. Keys and the Worker token are masked in the report.
- **Offline suite** (`tests/`): Python + Playwright + Chromium, no network. Each script is short and independent. Run the parts separately. See `tests/README.txt`.

Rule for every change: syntax check, the tester blocks must strip back to the clean file exactly, and behavior must be compared before and after. A fix is not done until a run proves it.

## Known limitations

- Amazon sales numbers are not available. A "sales" column appears only when a provider returns text such as "1K+ bought in past month". Phrases like "under 50" or "2 months ago" are treated as missing.
- A response with fewer than 3 product objects is rejected and the next provider is tried (this is tested on purpose). GraphQL-style `edges → node` lists are not recognized.
- An ambiguous exchange rate such as `25,000` is rejected with a message. A dot is always a decimal point.
- 17 Amazon marketplaces are listed; Israel is marked as not verified. The UK, Germany, France, Italy and Canada, among others, are not included.
- The JWS, Canopy and FlyByAPIs providers and `page=` pagination against live providers were not verified.
- The Hebrew and Russian texts have not been reviewed by a native speaker.
- Tested in headless Chromium and on Chrome for Android. Other browsers are untested.

## License

No license has been chosen yet. Add a `LICENSE` file before publishing if you want others to reuse the code.
