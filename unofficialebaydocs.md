# The Unofficial eBay API docs (internal endpoints)
## Master table of contents

1. [Terapeak GraphQL (/sh/research/graphql) - GraphQL, POST](#terapeak-graphql)
2. [Search Suggestions (/autosug) - REST, GET](#search-suggestions)
3. [Pricing Research (/sh/cimnext/insights) - REST, GET]
4. [eBay Drafts (/sh/lst/drafts) - REST, GET]
5. [Telemetry (/plsr/mpe/0/DFLT/9) - REST, POST]
6. [Seller Notifications (/gh/notification/pagination) - REST, GET]
7. [User Profile (/gh/user_profile) - REST, GET]
8. [Cart (/gh/cart) - REST, GET]
9. [WebResources (monitor.ebay.com/webresources) - REST, POST]
10. [GlobalHeaderOnLoad (/gh/globalheaderonload) - REST, GET]

Things marked **(unconfirmed)** are theories or have too few observations.


<br>

# Terapeak GraphQL

Endpoint: `POST https://www.ebay.com/sh/research/graphql` (send with `credentials: "include"`, `Content-Type: application/json`)

Body shape: `{ query, variables }`. The query strings live in `src/types/terapeak.ts` (`UNIFIED_SEARCH_QUERY`, etc.), and that file is the source of truth for query text, request types and response types. This doc is for everything those files can't say. `src/lib/terapeak.ts` has the request functions.

---

## Contents

1a. [Overview](#overview) <br>
2a. [Checkout/refund statuses](#checkoutrefund-statuses) <br>
3a. [Shared variables](#shared-variables) <br>
4a. [UnifiedSearch](#unifiedsearch) <br>
5a. [FilterFacets](#filterfacets) <br>
6a. [SoldChartsPerformanceMetrics](#soldchartsperformancemetrics) <br>
7a. [CategoryTreeSold](#categorytreesold) <br>
8a. [SoldChartsPriceTrends](#soldchartspricetrends) <br>
9a. [SoldChartsMarketShare](#soldchartsmarketshare) <br>
10a. [Pagination and limits](#pagination-and-limits) <br>
11a. [Data quirks](#data-quirks) <br>
12a. [Findings](#findings)<br>
13a. [Open questions](#open-questions)

---

## Overview

Subgraphs found:
- `tpresearch` (sold/terapeak data)
- `activeresearchapi` (active listing data)

Queries used:

| Query | Purpose |
|---|---|
| `UnifiedSearch` | Sold aggregates, sold listing rows (comps), active listing count |
| `FilterFacets` | Counts for the filter menus (condition, format, top rated, ...) plus category info |
| `SoldChartsPerformanceMetrics` | Daily sales trend data (avg price, sold count) |
| `CategoryTreeSold` | Sold counts per category and subcategory |
| `SoldChartsMarketShare` | Seller vs sales share |

Request fan-out: `UnifiedSearch`, `CategoryTreeSold`, `SoldChartsPerformanceMetrics` and `SoldChartsMarketShare` are each sent once per checkout/refund combo (5 combos currently), plus one `FilterFacets`. That is **21 requests per page load** as the code stands. `INCOMPLETE -> NO_REFUND` is commented out in `COMBOS`. Adding it adds 4 more requests.

Request parameters throughout `types/terapeak.ts` are filled in with what eBay's own frontend sends.

Modules that do nothing: `moduleContext` (`["aggregates", "searchResults", "resultsHeader"]`) and `queryName` are not used by the server.

---

## Checkout/refund statuses

`checkoutStatus` and `refundStatus` are both arrays in the request. Both are optional, and the API technically accepts several values per array. The extension only ever sends one of each, so the types use a union instead of a vector.

Valid combinations:

```
COMPLETED  -> NO_REFUND | FULL_REFUND | PARTIAL_REFUND
INCOMPLETE -> NO_REFUND
CANCELLED  -> FULL_REFUND | NO_REFUND
```

The valid arrays were found by sending lots of requests and guessing. Nothing is published for these.

| Variable | Values |
|---|---|
| `checkoutStatus` | `["COMPLETED"]`, `["INCOMPLETE"]`, `["CANCELLED"]` |
| `refundStatus` | `["NO_REFUND"]`, `["FULL_REFUND"]`, `["PARTIAL_REFUND"]` |

The native Sold and Active tabs on eBay are hard-coded to Completed -> No refund. The backend may have logic tied to that which is not visible from the frontend.

### What each state means

**Completed -> No refund**
- Normal transactions.
- Sold and completed, no refund or return.

**Completed -> Full refund**
- Seller initiated refunds.
- Normal returns.
- Returns with deductions (unconfirmed).

**Completed -> Partial refund**
- Seller initiated refunds.
- Partial refunds sent due to an open return.
- Returns shouldn't show up here since a partial refund closes them out, but there may be weird situations where a return label is used after a partial refund (unconfirmed).

**Incomplete -> No refund**
- Sold items that have gone unpaid but are not yet cancelled (unconfirmed).
- Theory: this is the middle state before Cancelled -> No refund (due to "buyer hasn't paid", 4 day window).
- The data contradicts this, since there are many old (>1 year) examples still in this state, so something must be keeping them there permanently.
- The data skews to before eBay's crackdown on buyer non-payment, which supports the theory.
- It also skews towards multi-quantity listings.
- This is the largest unanswered question about these two states.

**Cancelled -> Full refund**
- Cancelled after the buyer paid but before the item shipped (the "before shipped" part is unconfirmed).

**Cancelled -> No refund**
- Cancelled before the buyer paid.
- Cancellations for "buyer hasn't paid", but this isn't always the cancellation reason. `NO_REFUND` is not limited to that reason.
- It could maybe happen if a cancellation happens while payment is still processing (unconfirmed).

### Other observations

- `unsoldListingsCount` completely ignores `refundStatus` and `checkoutStatus`. It stays the same regardless of their state.
- Of the 3 examples of returns with deductions that were looked at, all had Completed -> Full refund. It is unknown whether that is eBay stepping in to fully refund the buyer, or whether deductions always go under `FULL_REFUND`.

---

## Shared variables

| Field | Type/Values | Notes |
|---|---|---|
| `SiteCodeType` | string enum | https://developer.ebay.com/devzone/xml/docs/reference/ebay/types/sitecodetype.html |
| `MarketplaceIdEnum` | string enum, `"EBAY_US"` by default | https://developer.ebay.com/devzone/post-order/types/MarketplaceIdEnum.html |
| `categoryId` | string, `"0"` for almost all categories, ebay motors is separate | No listed enum. The list can be retrieved with the `getCategoryTree` call in the taxonomy API. |
| `keywords` / `title` | string | Hard limit is 500 characters. |
| `dateTimeRange` | `{ startDateTime, endDateTime }`, non-extended ISO 8601 strings | Max 3-year window, enforced server-side. `CategoryTreeSold` calls it `dateRange`. |
| `wackoTransaction` | `true` / `false` | Appears to be an outlier flag for unusual and ultra high value transactions (mostly returns high ticket listings). Might have more uses (unconfirmed). Sent as `false` for consistency. |
| `checkoutStatus`, `refundStatus` | arrays | See above. |
| `timezoneId` | IANA string | Only on `SoldChartsPerformanceMetrics`. |

Where `categoryId` lives in the request:
- `CategoryTreeSold`: `variables.categoryInput.categoryId`
- `FilterFacets`: `variables.categoryId`

---

## UnifiedSearch

Returns the sold aggregates, the sold listing rows (comps) and the active listing count, in one query.

### Request variables

| Field | Notes |
|---|---|
| `terapeakResearchInput` | `title`, `marketplaceId`, `dateTimeRange`, `checkoutStatus`, `refundStatus`, `wackoTransaction`. `title` is redundant with `activeResearchInput.title`. |
| `terapeakListingInput.pagination` | `{ limit, offset }`, both i32. Defaults from eBay's frontend are `limit: 50`, `offset: 0`. See [Pagination and limits](#pagination-and-limits). |
| `activeResearchInput` | `{ title }`, redundant. |
| `activeSearchInput` | `{ limit: 20 }`. Does nothing and isn't required, but the query shape can't be modified so it is hard coded. |
| `includeSoldAggregates` | bool, `true` |
| `includeSoldSearchResults` | bool, `true` |
| `includeActiveListingCount` | bool, `true`. Toggles `activeListingsResearch.summary.uniqueListingCount`. |
| `includeActiveAggregates` | bool. **Has to be `false` or the query fails.** |
| `includeActiveSearch` | bool. **Has to be `false` or the query fails.** |
| `includeActiveSearchResults` | bool. Does nothing. Sent as `true`. |

Why the active includes fail: actives are on a separate subgraph (`activeresearchapi`). The error is `(field: "Query.activeListingsResearch.", path: "["activeListingsResearch"]")`.

### Response

Numeric values are strings (ints and floats), except where noted.

`data.terapeakResearch.summary`:
- `dataQuality.resultsTruncated.truncationLimit` — meaning unknown, see [Open questions](#open-questions).
- `soldPrice.avgPrice`, `soldPrice.priorAvgPrice` — `Money`.
- `soldPrice.percentage` — float as a string. Calculated as `(current avg price - previous avg price) / previous avg price * 100`.
- `priceRange.minPrice` / `maxPrice` — `Money`.
- `avgShipping` — `Money`.
- `freeShippingPercent` — float as a string.
- `itemSoldCount`, `soldListingsCount`, `unsoldListingsCount`, `sellerCount` — int as a string.
- `totalRevenue` — `Money`.

`data.activeListingsResearch.summary.uniqueListingCount` — int as a string.

`data.soldSearchResults.listingMetrics`:
- `nextPageAvailable` — boolean.
- `listings[]` — one row per listing (see the rows below).

Per-listing fields:

| Field | Notes |
|---|---|
| `listing.id` | Legacy id (int) as a string |
| `listing.title` | See quirks: can be replaced by the legacy id |
| `listing.image.url` | Can be missing |
| `bidCount`, `itemSoldCount` | int as a string |
| `buyingFormat` | `FIXED_PRICE`, `AUCTION`, or `BEST_OFFER`. Best offers appear to still go under `FIXED_PRICE`, `BEST_OFFER` is kept just in case. |
| `itemOnHold` | int as a string |
| `lastSoldDateTime` | non-extended ISO 8601 |
| `listingReference.listing.listingLifecycle.actualEndAt` | non-extended ISO 8601 |
| `avgSoldPrice`, `avgShipping`, `totalSales` | `Money` |
| `freeShippingPercent`, `emsShippingPercent` | float as a string |

`data.activeTabAggregates.summary` (only when `includeActiveAggregates` is true, which currently fails):
- `listingCount`, `uniqueListingCount` (redundant with `activeListingsResearch.summary.uniqueListingCount`), `averageListingPrice`, `averageShippingPrice`, `freeShippingPercentage`, `promotedListingsPercentage`.

---

## FilterFacets

Returns counts for the filter menus. Variables:

| Field | Notes |
|---|---|
| `terapeakResearchInput` | `title`, `marketplaceId`, `dateTimeRange`, `wackoTransaction`. |
| `categoryId` | string, `"0"` by default |
| `keywords` | redundant with `title`, but both are required |
| `includeAuthenticityGuarantee` | bool, `true` |
| `includeConditionDescrAggr` | bool, `true` |

- `wackoTransaction` is optional here because eBay doesn't include it for this query. It works and is accepted. By default all listings are included in filter counts regardless of its state. It's set to `false` for consistency with the other requests.
- Which field listens to which input:
  - `conditionAggregates` listens to `title`
  - `formatAggregates` and `topRatedAggregates` listen to `title`
  - `authenticityGuaranteeAggregates` listens to `title`
  - `conditionDescriptorAggregates` listens to `title`
  - `categoryRecommendation.categories` listens to `keywords`
- `conditionDescriptorAggregates`: has not been seen populated in the API responses. Turning it on returns a bunch of errors, and `conditionDescriptorValue` is null in each.
- `authenticityGuaranteeAggregates.program` is `AUTHENTICATED` or `NOT_AUTHENTICATED`.
- `categoryRecommendation.categories[].score` is an f64.

---

## SoldChartsPerformanceMetrics

Daily sales trend data. Variables go under `input`:

| Field | Notes |
|---|---|
| `title`, `marketplaceId`, `dateTimeRange`, `checkoutStatus`, `refundStatus`, `wackoTransaction` | As above. |
| `groupBy.intervalUnit` | `"DAY"` in use. The type also lists `"WEEK"`. Other values unconfirmed. |
| `groupBy.intervalValue` | Accepts the i32 range but **only works when it's `1`**. Likely "aggregate every N units". |
| `groupBy.timezoneId` | IANA timezone |

Response: `performanceMetrics` entries with `avgPrice`, `itemSoldCount` and `soldDateTime` (non-extended ISO 8601).

---

## CategoryTreeSold

Sold counts per category. Variables:

```json
{
  "categoryInput": { "categoryId": "<SiteCodeType string>" },
  "filter": {
    "keyword": "<string>",
    "marketplaceId": "<MarketplaceIdEnum>",
    "dateRange": { "startDateTime": "<ISO 8601>", "endDateTime": "<ISO 8601>" },
    "checkoutStatus": ["COMPLETED"],
    "refundStatus": ["NO_REFUND"],
    "wackoTransaction": false
  },
  "isFullTree": true
}
```

`isFullTree` enables the `...category.ancestors` array. Response nodes have `categoryId`, `name`, `leafCategory`, `terapeakSoldCount` (int as a string) and `children`.

---

## SoldChartsPriceTrends

Purpose: Buckets listings into sold price ranges for "Distribution of listing prices" chart

Request Structure:
```json
fetch("https://www.ebay.com/sh/research/graphql", {
  "headers": {
    "accept": "*/*",
    "accept-language": "en-US,en;q=0.9",
    "content-type": "application/json",
    "priority": "u=1, i"
  },
  "referrer": "https://www.ebay.com/sh/research?marketplace=EBAY-US&keywords=dewalt&dayRange=90&endDate=1793170800000&startDate=1785394800000&offset=0&limit=50&tabName=SOLD&tz=America%2FDetroit",
  "body": "{\"query\":\"query SoldChartsPriceTrends($input: TerapeakResearchInput!) {\\n  terapeakResearch(input: $input) {\\n    salesTrends {\\n      priceTrends {\\n        priceRange {\\n          minPrice { amount currency }\\n          maxPrice { amount currency }\\n        }\\n        itemSoldCount\\n      }\\n    }\\n  }\\n}\",\"variables\":{\"input\":{\"title\":\"dewalt\",\"marketplaceId\":\"EBAY-US\",\"dateTimeRange\":{\"startDateTime\":\"2026-07-30T07:00:00.000Z\",\"endDateTime\":\"2026-10-29T06:59:59.000Z\"},\"checkoutStatus\":[\"COMPLETED\"],\"refundStatus\":[\"NO_REFUND\"],\"wackoTransaction\":false}}}",
  "method": "POST",
  "mode": "cors",
  "credentials": "include"
});
```

Response Payload:
```json
{
    "data": {
        "terapeakResearch": {
            "salesTrends": {
                "priceTrends": [
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "0.01",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "650.00",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "209587"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "650.01",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "1300.00",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "225"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "1300.01",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "1950.00",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "42"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "1950.01",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "2600.00",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "19"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "2600.01",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "3250.00",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "4"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "3250.01",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "3899.99",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "0"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "3900.00",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "4549.99",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "0"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "4550.00",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "5199.99",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "0"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "5200.00",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "5849.99",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "0"
                    },
                    {
                        "priceRange": {
                            "minPrice": {
                                "amount": "5850.00",
                                "currency": "USD"
                            },
                            "maxPrice": {
                                "amount": "6500.00",
                                "currency": "USD"
                            }
                        },
                        "itemSoldCount": "3"
                    }
                ]
            }
        }
    }
}
```

---

## SoldChartsMarketShare

Measures seller concentration and sold volume inequality (Pareto distribution) for a given search query.
This reveals whether a niche is dominated by a few high-volume sellers or more broadly fragmented.

Request Structure:
```json
fetch("https://www.ebay.com/sh/research/graphql", {
  "headers": {
    "accept": "*/*",
    "accept-language": "en-US,en;q=0.9",
    "content-type": "application/json",
    "priority": "u=1, i"
  },
  "referrer": "https://www.ebay.com/sh/research?marketplace=EBAY-US&keywords=dewalt&dayRange=90&endDate=1793170800000&startDate=1785394800000&offset=0&limit=50&tabName=SOLD&tz=America%2FDetroit",
  "body": "{\"query\":\"query SoldChartsMarketShare($input: TerapeakResearchInput!) {\\n  terapeakResearch(input: $input) {\\n    salesTrends {\\n      marketShare {\\n        sellersPercentage\\n        salesPercentage\\n      }\\n    }\\n  }\\n}\",\"variables\":{\"input\":{\"title\":\"dewalt\",\"marketplaceId\":\"EBAY-US\",\"dateTimeRange\":{\"startDateTime\":\"2026-07-30T07:00:00.000Z\",\"endDateTime\":\"2026-10-29T06:59:59.000Z\"},\"checkoutStatus\":[\"COMPLETED\"],\"refundStatus\":[\"NO_REFUND\"],\"wackoTransaction\":false}}}",
  "method": "POST",
  "mode": "cors",
  "credentials": "include"
});
```

Response payload:
```json
{
    "data": {
        "terapeakResearch": {
            "salesTrends": {
                "marketShare": [
                    {
                        "sellersPercentage": 10,
                        "salesPercentage": 67
                    },
                    {
                        "sellersPercentage": 25,
                        "salesPercentage": 81
                    },
                    {
                        "sellersPercentage": 50,
                        "salesPercentage": 91
                    },
                    {
                        "sellersPercentage": 75,
                        "salesPercentage": 97
                    },
                    {
                        "sellersPercentage": 90,
                        "salesPercentage": 99
                    },
                    {
                        "sellersPercentage": 100,
                        "salesPercentage": 100
                    }
                ]
            }
        }
    }
}
```

---

## Pagination and limits

- `limit` and `offset` in `terapeakListingInput.pagination` are both i32.
- When either is set to `-1`, `UnifiedSearch` returns aggregates but not results. What those aggregates are is unknown, see [Open questions](#open-questions).
- eBay's frontend only offers up to 50 per page. A `limit` over 50 is omitted from the URL by the frontend, but it still goes through on the GraphQL request. The default resets to 50 on the next page load. Possibly a whitelist of URL values, unconfirmed.
- **There is no hard limit found** (tested 2000+, tested during the day on 2026-10/11). Large limits start to time out at around **6,000-7,000 records** per request:

```json
{"errors":[{"message":"The request to a downstream subgraph timed out.","extensions":{"code":"DOWNSTREAM_SERVICE_TIMEOUT","errorCode":"DOWNSTREAM_SERVICE_TIMEOUT","serviceName":"tpresearch"}}],"data":null}
```

- The timeout depends on load and might be better around 2-4am when there's less traffic (unconfirmed).
- When testing limits, use a search whose real total is larger than the limit, or you can't tell a cap from running out of results. Compare the number of returned rows to `soldListingsCount`.
- Each checkout/refund combo is its own request with its own `offset` and `limit`. A merged page across combos can't be had by splitting a limit evenly.
- The summary fields (aggregates) are computed server-side and do not depend on `limit`.

---

## Data quirks

- **Chart smoothing:** in `SoldChartsPerformanceMetrics`, when `itemSoldCount` is `0`, `avgPrice` holds the previous nonzero day's value instead of returning 0. This appears to be intentional chart smoothing on eBay's end, not a bug. Fix: treat any row with `itemSoldCount === 0` as `avgPrice: null` / exclude it from average calculations (`getValidAvgPrice` in `lib/terapeak.ts`).
- The performance metrics response always covers the full requested date range with zero-filled rows for no-data days (no gaps), so there's no need to gap-fill manually.
- **Legacy id fallback:** transactions on hold replace the title with the legacy id. Missing titles can get replaced with the legacy id. Titles are not missing on the frontend.
- Many listings have the legacy id, title and image missing and it's only a price.
- Items on hold have a mismatch in sold counts between the frontend and terapeak's backend response.
- `unsoldListingsCount` ignores checkout/refund status.

---

## Findings

- `activeListingsResearch.uniqueListingCount` this is just the listing count for the active tab.
- The "Ended" state happens more than 3 months after a sale.
- `GetSellerList`'s requirement of `AdminEndedItemsOnly=true` only working for the requesting seller can be bypassed with `/sh/research/graphql`'s admin ended warnings in the error section.
- The good high listings can be used as an "ultra high value hotlist".

---

## Open questions

- What causes zeroed out listings?
- Many listings have the legacy id, title and image missing and it's only the price. Why?
- What all triggers "admin removed"? VERO? Recalls?
- Items on hold have a mismatch in sold counts between the frontend and terapeak's backend response.
- Missing titles can get replaced with the legacy id, but titles are not missing from the frontend. Suspected emoji encoding issue, with legacy id replacement as a fallback, but it needs more data. The initial find was from 2022.
- What constitutes a full/partial refund? There are 4 refund modes: (full, no return), (partial, no return), (full, with return), (deduction, with return (top rated only)).
- If eBay steps in and refunds both parties, does this affect the data?
- `UnifiedSearch`'s `offset` and `limit` are i32, and it returns aggregates but not results when either is set to `-1`. What are those aggregates?
- In `UnifiedSearch`, what is `terapeakResearch.summary.dataQuality`? (`resultsTruncated.truncationLimit` could be eBay reporting its own cap on the aggregates.)
- In `UnifiedSearch` we have the avg price and the prior avg price. How much time is there from prior to current average?
- What is `soldPrice.percentage`? (Calculated as `(current - prior) / prior * 100`, see above, but the periods are unknown.)
- Why is `uniqueListingCount` in `UnifiedSearch`? (Probably just the active tab's listing count, see [Findings](#findings).)
- Under what conditions does `itemOnHold` go true?
- Verify what `INCOMPLETE` is for `checkoutStatus`.
- Where does auction with BIN go?
- For checkout/refund status, where do replacements go?
- Is the `limit` timeout (6-7k) time-of-day dependent?

---

**Status:** ✅ Working, confirmed stable as of 2026-10-01 (pagination/limit notes added 2026-11-01)

<br>

# Search Suggestions
Endpoint: `GET https://www.ebay.com/autosug` (use `Content-Type: application/json`. <br>
Access token is optional but returns data on the personalization layer when token is included)

Request Parameters (PATH): <br>
`kwd`: User Query (keywords) <br>
`sId`: eBay Site ID<br>
`_ch`: <br>
`_rs`: <br>
`_richres`: <br>
`callback`: <br>
`_ss`: <br>
`_sl`: <br>
`_store`: <br>
`_help`: <br>
`_eprogram`: <br>
`_td_`: <br>
`_nearme`: <br>
`_richsug`: <br>
`_el`: <br>
`_as`: <br>
`_pastorder`: <br>
`_stpos`: User ZIP code <br>


Default request shape:
```json
fetch("https://www.ebay.com/autosug?kwd=fa&sId=0&_ch=0&_rs=1&_richres=1&callback=0&_ss=1&_sl=1&_store=1&_help=1&_richsug=1&_eprogram=1&_td=1&_nearme=1&_el=1&_as=1&_pastorder=1&_stpos=43623-1936", {
  "headers": {
    "accept": "*/*",
    "accept-language": "en-US,en;q=0.9",
    "priority": "u=1, i",
    "x-ebay-c-tracking": "guid=e4601f171a00a67d6c6ab3d9ffff116d,pageid=4624852,cobrandId=0"
  },
  "referrer": "https://www.ebay.com/",
  "body": null,
  "method": "GET",
  "mode": "cors",
  "credentials": "include"
});
```

