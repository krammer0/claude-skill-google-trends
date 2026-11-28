---
name: google-trends
description: Get Google Trends data (interest over time, interest by region and city, related queries) or today's trending searches for a country, as JSON. Use when the user asks about search popularity, search interest, search trends, trending searches, keyword demand, seasonality of a keyword, or wants to compare keywords - or says "what is trending", "Google Trends for X", "which keyword is more popular". Not for social media trends or stock market data.
---

# google-trends

Get Google Trends data with the [Google Trends Scraper](https://apify.com/krammer/google-trends-scraper?utm_source=github&utm_medium=claude-skill) Actor over the Apify API. It handles search-term mode and trending-searches mode.

## Setup

```sh
test -n "$APIFY_TOKEN" || echo "set it: export APIFY_TOKEN=<token from Apify Console > Settings > API & Integrations>"
```

## How to call it

```sh
curl -sS -X POST "https://api.apify.com/v2/acts/krammer~google-trends-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchTerms": ["python"], "geo": "US", "timeRange": "today 3-m"}'
```

## Input fields

From the Actor input schema. Use only these keys.

| Field | Type | Default | Notes |
|---|---|---|---|
| `mode` | string | `keyword` | `keyword` (search terms) or `trending` (today's trending searches). |
| `searchTerms` | array | `[]` | The terms. Required in keyword mode unless `startUrls` is set. |
| `isMultiple` | boolean | `false` | Compare terms: each entry is split on commas into one group of up to 5. |
| `startUrls` | array | — | Google Trends explore URLs; their q, geo, date override the fields. |
| `timeRange` | string | `""` | `""` (past 12 months), `now 1-H`, `now 4-H`, `now 1-d`, `now 7-d`, `today 1-m`, `today 3-m`, `today 5-y`, `all`. |
| `customTimeRange` | string | — | `YYYY-MM-DD YYYY-MM-DD`; overrides `timeRange`. |
| `geo` | string | `""` | Country code (for example `US`) or region (for example `US-CA`). Empty = worldwide. |
| `category` | integer | `0` | Google Trends category id; 0 = all. |
| `property` | string | `""` | `""` (web), `news`, `images`, `youtube` or `froogle`. |
| `maxItems` | integer | `0` | Cap on terms or countries processed; 0 = no limit. |
| `trendingGeos` | array | `["US"]` | Country codes for trending mode. Each country is one charged item. |
| `viewedFrom` | string | `""` | Compatibility field; only `US` or empty. |

## Output fields

Keyword mode, per term: `searchTerm`, `interestOverTime_timelineData` (list of `{time, formattedTime, value[], hasData[]}`), `interestOverTime_averages`, `interestBySubregion`, `interestByCity`, `interestByMetro` (US only), `interestBy` (worldwide only), `relatedQueries_top`, `relatedQueries_rising`.

Trending mode, per trending search: `geo`, `title`, `approxTraffic`, `pubDate`, `picture`, `pictureSource`, `news`.

`[]` means the data does not exist for the query; `null` means Google did not return it.

## Examples

Compare three terms in one chart (one comparison group):

```sh
curl -sS -X POST "https://api.apify.com/v2/acts/krammer~google-trends-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"searchTerms": ["python,java,rust"], "isMultiple": true, "geo": "US", "timeRange": "today 3-m"}' \
  | jq '.[] | {searchTerm, interestOverTime_averages}'
```

Today's trending searches in the US and GB:

```sh
curl -sS -X POST "https://api.apify.com/v2/acts/krammer~google-trends-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "trending", "trendingGeos": ["US", "GB"]}' \
  | jq '.[] | {geo, title, approxTraffic}'
```

## Errors

- HTTP 401: the token is missing or wrong.
- A run failure (non-200): show the error text. Terms with no data and failed terms are not charged.
- Empty list: the term has no data for that geo and range. Try a wider `timeRange` or `geo: ""`.

## Cost

Each call uses the user's Apify quota. You pay per search term or comparison group that returns data, plus per country in trending mode. Start with `maxItems` set to a small number, or one term. Price depends on the plan; see the Actor page.
