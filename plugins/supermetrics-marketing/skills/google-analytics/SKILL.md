---
name: google-analytics
description: 'Google Analytics 4 analysis through Supermetrics: sessions, users and engagement by channel group, source/medium and UTM campaign, landing pages, key events and conversion rates, ecommerce revenue and items, Google Ads cost and ROAS in GA4, and GA4 vs ad platform checks. Metrics come from the Supermetrics data_query tool. Use for "GA4 traffic report", "which channels convert", "top landing pages".'
---

# Google Analytics 4

Answer GA4 questions about traffic, engagement and conversions with live data. Metrics come from the Supermetrics `data_query` tool, after `data_source_discovery` → `accounts_discovery` → `field_discovery`, with `get_async_query_results` when it returns a `schedule_id`. Where tools load on demand (claude.ai), a tool search for `data_query` loads it; if no Supermetrics tools can be found, follow the `get-started` skill first. For ad spend across platforms, use `performance-marketer`; for B2B ads → GA4 → leads, `demand-gen`; for content and landing page strategy, `content-marketer`; for store revenue, `ecommerce-marketer`.

## Data source

- `ds_id`: `GAWA` (Google Analytics 4). Accounts are properties; list them with `accounts_discovery`. A date range is required.
- There is no report type to choose: the fields you request decide the report.
- Useful `settings`: `exclude_invalid_accounts: true` when querying many properties; `NO_ROUNDING: true` for unrounded values (the default is 4 decimals); `blanks_to_zero: true` to show blank metric cells as 0. Google leaves out rows where every requested metric is 0.

## Fields that answer most questions

| Need | Field IDs |
|---|---|
| Traffic and engagement | `sessions`, `engagedSessions`, `engagementRate`, `bounceRate`, `totalUsers`, `newUsers`, `activeUsers`, `screenPageViews` |
| Where visits came from | `sessionDefaultChannelGrouping`, `sessionSourceMedium`, `sessionMedium`, `sessionCampaignName` (utm_campaign), `sessionManualTerm` (utm_term), `firstUserDefaultChannelGrouping` (how the user first arrived) |
| Pages | `landingPage`, `landingPagePlusQueryString`, `pagePath` |
| Key events | `conversions` (all key events), `sessionConversionRate`, `c_keyevents_<event>` (one key event; property-specific), `eventName`, `eventCount` |
| Ecommerce | `transactions`, `ecommercePurchases`, `purchaseRevenue`, `totalRevenue`, `averagePurchaseRevenue`, `reportingCurrency` |
| Items | `itemName`, `itemCategory`, `itemsViewed`, `itemsAddedToCart`, `itemPurchaseQuantity`, `itemRevenue` |
| Google Ads in GA4 | `sessionGoogleAdsCampaignName`, `sessionGoogleAdsCampaignType`, `advertiserAdCost`, `advertiserAdCostPerClick`, `advertiserAdCostPerConversion`, `returnOnAdSpend` |
| Segments | `date`, `yearWeekIso`, `yearMonth`, `deviceCategory`, `country`, `newVsReturning` |

Confirm IDs with `field_discovery` (`ds_id: GAWA`) before building unusual queries. GA4 renamed conversions to key events; the total is the field `conversions`. Find a property's per-event fields with `field_discovery` filter `c_keyevents`; each works only for the properties listed in its `account_ids`.

## Workflows

1. **Channel overview.** Pull `sessionDefaultChannelGrouping`, `sessions`, `engagedSessions`, `engagementRate`, `totalUsers`, `newUsers`, `conversions`, `totalRevenue`. Rank channels by key events and conversion rate, not sessions alone; a channel with many sessions and a low `engagementRate` is bringing the wrong visitors.
2. **Campaigns and UTMs.** Pull `sessionSourceMedium`, `sessionCampaignName`, `sessionManualTerm`, `sessions`, `engagedSessions`, `conversions`, `sessionConversionRate`. Add a filter such as `sessionMedium == cpc` for paid traffic. Inconsistent UTM spelling splits one campaign into several rows; point it out and group them.
3. **Landing pages.** Pull `landingPage`, `sessions`, `engagementRate`, `bounceRate`, `conversions`, `sessionConversionRate`. High-traffic pages with low conversion rates are the first to fix; hand content ideas to `content-marketer`.
4. **Which events count.** Pull `eventName`, `eventCount`, `conversions`, `totalUsers` to see every event and which ones are key events (`conversions` is blank for events that aren't). To split one key event by channel, use `sessionDefaultChannelGrouping`, `sessions` and its `c_keyevents_<event>` field.
5. **Google Ads cost in GA4.** Pull `sessionGoogleAdsCampaignName`, `sessionGoogleAdsCampaignType`, `advertiserAdCost`, `advertiserAdCostPerClick`, `sessions`, `conversions`, `advertiserAdCostPerConversion`, `returnOnAdSpend`. Cost only covers linked Google Ads accounts and imported cost. To reconcile GA4 with the ad platforms' own numbers, run `/supermetrics-marketing:tracking-check`; for the full ads → site → conversion path, `/supermetrics-marketing:funnel-audit`.
6. **Ecommerce.** Pull `sessionSourceMedium`, `reportingCurrency`, `sessions`, `transactions`, `ecommercePurchases`, `purchaseRevenue`, `totalRevenue`, `averagePurchaseRevenue` for revenue by source. For products, pull `itemName`, `itemCategory`, `itemsViewed`, `itemsAddedToCart`, `itemPurchaseQuantity`, `itemRevenue` in a separate query.

## Pitfalls

- Some combinations are refused, with "These fields can't be queried together" or "Field X is incompatible with Y". The ad cost fields work with `sessionGoogleAdsCampaignName` but not `sessionCampaignName`. `itemName` is refused with `addToCarts`; use the item metrics (`itemsAddedToCart`) and keep product queries separate from session and user queries. Remove the field the error names, or split the query.
- `totalUsers`, `activeUsers`, `engagementRate`, `bounceRate`, `sessionConversionRate` and `returnOnAdSpend` are calculated by Google. Never sum or average them across rows: a user who visits from two channels counts in both. Request the grouping you need instead.
- Session fields credit the source of each visit; `firstUserDefaultChannelGrouping` credits how the user first arrived. GA4 counts only consenting, tracked visits and credits one session, while ad platforms count their own clicks and views, so GA4 key events are usually lower than platform conversions. Say which view you report.
- `(not set)` appears when GA4 has no value, for example sessions without a page view in `landingPage`, or untagged traffic in campaign fields. Blank cells can mean thresholding (Google hides small counts to protect privacy), not zero. The last day or two can still change while GA4 processes data, so leave them out of trend comparisons.

Finish with the answer first, then the evidence. For a recurring GA4 report, offer a live dashboard (see `studio-dashboards`).
