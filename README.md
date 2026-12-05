# Keyword Planner: Search Volume, CPC & Ideas

Keyword research: Google search volume, competition and top of page bids by country or city, ideas from keywords or a website, autocomplete expansion, Bing figures, monthly trend, intent. Up to 10,000 keywords per run. No login or cookies needed.

**[Run it on Apify](https://apify.com/pomlabs/keyword-search-volume?utm_source=github&utm_medium=readme&utm_campaign=keyword-search-volume)**: no install, free credit on a new Apify account.

Google Ads Keyword Planner figures for any list of keywords, in any country, city or region: monthly search volume, competition level and index, and low and high top of page bids. Plus keyword ideas from a keyword or a website, autocomplete expansion, Bing search volume, search intent and monthly trend. No login or cookies needed from you, and no Google Ads account.

**$0.30 per 1,000 keywords**, less on paid Apify plans. Keywords with no figures are free. You can cap the cost of every run.

## What you get for each keyword

- `searchVolume`, `competition` (LOW, MEDIUM, HIGH), `competitionIndex` (0 to 100)
- `lowTopOfPageBid` and `highTopOfPageBid`, in USD or in your currency
- Up to 10 `relatedKeywords` with their own figures
- `trendDirection`, `momChangePercent` (with the monthly history), `spellingSuggestion` for misspelled keywords, `searchNetwork`, `fromCache`
- `searchIntent`: informational, commercial, transactional or navigational (rule based: the words of the keyword, then its competition)
- `bingSearchVolume`, broad volume, weekly series and trend from Bing
- `estimatedSearchVolume` and `estimatedCpc`: a second estimate to compare
- `includeGoogle: false` for a faster run with estimates only, `includeSpellCheck` to add the corrected spelling to every keyword
- Optional `monthlySearches` (12 to 48 months) with 3-month and year-over-year change, estimated from search interest and marked `monthlySearchesAreEstimates`

Rows never invent a figure. When the planner has no number for a keyword (it withholds some restricted topics), the row is free and says so.

## Four ways to use it

| Mode | You send | You get |
|---|---|---|
| `metrics` (default) | `keywords` | One row per keyword and location |
| `ideas` | `keywords` | Up to 20,000 related keywords per seed (set `maxIdeasPerSeed`), with figures |
| `domain` | `domains` | Keywords for each website, plus a free overview with estimated search traffic and keyword counts in the top 3, 10, 50 and 100 |
| `autocomplete` | `keywords` | What people type: suggestions for the keyword, the alphabet (`appendAlphabet`) and your own patterns, up to 500 per keyword (`maxSuggestionsPerKeyword`), each with figures |

Where: `location` or `locations` take a country code or name, a city or region ("Austin, Texas", "Paris, France"), a Google location id, or `Worldwide`. Up to 30 per run.

Filters and order: `minVolume`, `maxVolume`, `competition`, `includeWords`, `excludeWords`, `sortBy`. Up to 10,000 keywords per run.

## Input examples

```json
{"keywords": ["running shoes", "coffee maker"], "country": "US"}
```

```json
{"mode": "ideas", "keywords": ["standing desk"], "location": "Germany", "maxIdeasPerSeed": 200, "sortBy": "search_volume", "currency": "EUR"}
```

```json
{"domains": ["allbirds.com"], "maxIdeasPerSeed": 100}
```

```json
{"keywords": ["plumber"], "location": "Austin, Texas", "includeMonthlySearches": true}
```

```json
{"mode": "autocomplete", "keywords": ["protein powder"], "appendAlphabet": true, "expansionPatterns": ["best {keyword}", "{keyword} for"]}
```

## Output example

```json
{
  "keyword": "coffee maker",
  "type": "keyword",
  "country": "US",
  "location": "United States",
  "locationId": 2840,
  "currency": "USD",
  "searchVolume": 201000,
  "competition": "HIGH",
  "competitionIndex": 92,
  "lowTopOfPageBid": 0.23,
  "highTopOfPageBid": 1.51,
  "hasData": true,
  "dataSource": "keyword-planner",
  "status": "ok",
  "relatedKeywords": [
    {"keyword": "espresso machine", "searchVolume": 368000, "competition": "HIGH", "competitionIndex": 100, "lowTopOfPageBid": 0.35, "highTopOfPageBid": 1.27}
  ],
  "estimatedSearchVolume": 201000,
  "estimatedCpc": 0.76,
  "bingSearchVolume": 3619,
  "bingBroadSearchVolume": 44981,
  "bingTrendPercent": 33.8,
  "searchIntent": "commercial",
  "searchVolumeRange": "100K-1M",
  "fetchedAt": "2026-12-05T14:39:18Z"
}
```

## Good to know

- Figures are for Google Search and cover all languages of the location. Search partners, adult keywords and a language filter are not offered.
- For a city or region, planner figures are local; Bing, the second estimate and the history are for the whole country, and the row says so.
- If the planner cannot be read, the run still answers with estimates, marked `dataSource: "estimate"` and charged at the lower estimate price.
- Answers are kept for a few days; send `bypassCache` for fresh ones.

## Price

Prices on the free plan; paid Apify plans pay less per event.

| Event | Price |
|---|---|
| Keyword with planner figures | $0.30 per 1,000 |
| Keyword with estimated figures only | $0.18 per 1,000 |
| Autocomplete suggestion without figures | $0.05 per 1,000 |
| Keywords with no figures, invalid or unavailable | free |

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~keyword-search-volume/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["running shoes", "coffee maker", "project management software"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/keyword-search-volume").call(run_input={"keywords": ["running shoes", "coffee maker", "project management software"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add keyword-search-volume "https://mcp.apify.com?tools=pomlabs/keyword-search-volume" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=keyword-search-volume)
