---
name: google-ads
description: 'Google Ads analysis and changes through Supermetrics: Search, Performance Max and Shopping campaigns, search terms and negative keywords, Quality Score, impression share lost to budget or rank, conversion actions, keyword ideas and forecasts, plus budget, bid, keyword and status updates. Metrics come from the Supermetrics data_query tool. Use for "Google Ads report", "wasted search terms", "PMax performance".'
---

# Google Ads

Answer Google Ads questions with live data, and make campaign changes when asked. Metrics come from the Supermetrics `data_query` tool, after `data_source_discovery` → `accounts_discovery` → `field_discovery`, with `get_async_query_results` when it returns a `schedule_id`. Where tools load on demand (claude.ai), a tool search for `data_query` loads it; if no Supermetrics tools can be found, follow the `get-started` skill first. For comparisons across several ad platforms, use `performance-marketer`.

## Data source

- `ds_id`: `AW` (Google Ads). Accounts are ad accounts; list them with `accounts_discovery`. A date range is required.
- There is no report type to choose: the fields you request decide the report. `Searchterm` gives the search term report, `Qualityscore` the keyword report, and `SearchBudgetLostImpressionShare` a campaign-level report.
- Useful `settings`: `exclude_invalid_accounts: true` when querying many accounts; `include_zero_impressions: true` to list every campaign, including ones that didn't run; `brand_keywords` (terms separated by `|`) to use the `branded_vs_nonbranded` dimension.

## Fields that answer most questions

| Need | Field IDs |
|---|---|
| Core metrics | `Impressions`, `Clicks`, `Cost`, `Conversions`, `ConversionValue`, `Ctr`, `CPC`, `CostPerConversion`, `ROAS`, `ConversionRate` |
| Structure | `Campaignname`, `Campaignstatus`, `AdvertisingChannelType` (Search, Performance Max, Shopping, Display, Video), `Adgroupname`, `Keyword`, `Matchtype` |
| What people searched | `Searchterm` (Search and Shopping), `campaign_search_term` (includes Performance Max), `branded_vs_nonbranded` |
| Lost reach | `SearchImpressionShare`, `SearchBudgetLostImpressionShare`, `SearchRankLostImpressionShare`, `SearchTopImpressionShare` |
| Keyword quality | `Qualityscore`, `CreativeQualityScore`, `PostClickQualityScore`, `SearchPredictedCtr`, `FirstpageCPC` |
| Conversions | `ConversionTypeName` (per conversion action), `EstimatedTotalConversions` (all conversions), `conversionsByConversionDate` |
| Segments | `Date`, `Yearweekiso`, `Device`, `Network`, `Currencycode` |

Confirm IDs with `field_discovery` (`ds_id: AW`) before building unusual queries. Use `Cost_eur`, `Cost_usd` or `Cost_gbp` when accounts use different currencies.

## Workflows

1. **Search term audit.** Pull `Searchterm`, `Keyword`, `Matchtype`, `Cost`, `Clicks`, `Conversions` for the last 30 days (use `campaign_search_term` for Performance Max). Terms with meaningful spend and no conversions, or clearly off-topic wording, are negative keyword candidates. Group them by theme, propose match types, and check `campaign_and_resource_get` with `resource_type: negative_keyword_lists` for shared lists they belong in.
2. **Budget or rank?** Rank Search campaigns by `SearchBudgetLostImpressionShare` and `SearchRankLostImpressionShare` alongside `CostPerConversion`. Losing reach to budget at a good cost per conversion means add budget; losing to rank means bids, ad relevance or landing pages.
3. **Quality Score review.** Pull `Keyword`, `Qualityscore`, `CreativeQualityScore`, `PostClickQualityScore`, `SearchPredictedCtr` and `Cost`. Fix high-spend keywords with low scores first, and name which component is weak.
4. **Campaign type mix.** Group by `AdvertisingChannelType` to compare Search, Performance Max and Shopping on cost per conversion and ROAS. Performance Max often claims branded searches: query `Campaignname`, `campaign_search_term`, `Cost`, `Conversions` with a filter such as `campaign_search_term =@ <brand>` to see how much of its spend went to brand terms before crediting it.
5. **Planning.** `campaign_and_resource_get` offers `keyword_ideas` and `keyword_volumes` (Google requires `language` and `location`; `include_monthly_volumes: true` shows seasonality), `forecast` (Google's own estimate at given bids), `recommendations`, `history` (recent changes), `experiments` and `conversion_types`.
6. **Make changes.** For budgets, bids, status, keywords and negatives, read the campaign first with `campaign_and_resource_get`, then use `manage_campaign` (`ds_id: AW`). `ad_groups[].add_keywords` / `remove_keywords` change keywords without touching the rest. Follow the `campaign-management` skill for approval and safety rules, including the separate step to enable Performance Max asset groups.

## Pitfalls

- `Ctr`, `CPC`, `CostPerConversion`, `ROAS`, `ConversionRate` and the impression share fields are calculated by Google. Never sum or average them across rows; request the grouping you need instead.
- `Conversions` counts only actions marked as primary; `EstimatedTotalConversions` includes the rest. Say which one you report. `Conversions` is dated by click; `conversionsByConversionDate` by when the conversion happened, so recent days fill in later.
- Fields from different Google reports can't be combined, and the query fails with "Selected field combination is invalid". `campaign_search_term` works with campaign fields but not with `AdvertisingChannelType` or `branded_vs_nonbranded` (that one works with `Searchterm`). Split the query when this happens.
- Impression share fields apply to Search campaigns only. Search term reports hide low-volume terms, so their totals won't match campaign totals.

Finish with the answer first, then the evidence. For a recurring Google Ads report, offer a live dashboard (see `studio-dashboards`).
