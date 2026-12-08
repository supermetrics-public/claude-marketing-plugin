---
name: search-terms
description: 'Search term analysis for Google Ads and Microsoft Ads (Bing) through Supermetrics: search term reports, wasted spend on terms that never convert, recurring words to exclude, negative keyword ideas, new keywords from converting terms, Performance Max search terms and negatives that block your own keywords. Metrics come from the Supermetrics data_query tool. Use for "search term report", "negative keywords", "which searches waste money".'
---

# Search term analysis

Find what people actually searched before they clicked, what it cost, and which terms to exclude or add. Metrics come from the Supermetrics `data_query` tool, after `data_source_discovery` → `accounts_discovery` → `field_discovery`, with `get_async_query_results` when it returns a `schedule_id`. Where tools load on demand (claude.ai), a tool search for `data_query` loads it; if no Supermetrics tools can be found, follow the `get-started` skill first. For the rest of each account, see `google-ads` and `microsoft-ads`; for wasted spend across every platform, `wasted-spend`.

## Data sources

| | Google Ads (`AW`) | Microsoft Ads (`AC`) |
|---|---|---|
| Search term | `Searchterm` (Search and Shopping), `campaign_search_term` (includes Performance Max) | `SearchQuery` |
| Keyword that matched | `Keyword`, `Matchtype` | `Keyword`, `DeliveredMatchType` |
| Already a keyword or excluded | `QueryTargetingStatus` | n/a |
| Brand vs non-brand | `branded_vs_nonbranded` (with `Searchterm`; set `brand_keywords` in settings, terms separated by `|`) | n/a |
| Metrics | `Cost`, `Clicks`, `Conversions`, `ConversionValue` | `Spend`, `Clicks`, `Conversions`, `Revenue` |
| Structure | `Campaignname`, `Adgroupname` | `CampaignName`, `AdGroupName` |

A date range is required; the last 30 or 90 days give enough volume. `campaign_search_term` works with campaign fields but not with `AdvertisingChannelType` or `branded_vs_nonbranded`.

## Workflows

1. **Search term report.** Pull the search term, keyword, match type, campaign, cost, clicks and conversions. Sort by cost and say what share of spend went to terms with no conversions.
2. **Negative keyword ideas.** Terms with meaningful spend or clicks (for example 20+ clicks) and no conversions, or clearly off-topic wording, are candidates. Leave out brand terms and terms that already match a keyword exactly. Propose a match type for each: exact for one bad term, phrase for a bad word that recurs.
3. **Recurring words.** Split terms into single words and add up cost, clicks and conversions per word. A word that appears in many non-converting terms ("free", "jobs", "login", a competitor's name) is one phrase negative instead of dozens of exact ones.
4. **New keywords.** Terms with 3+ conversions whose `QueryTargetingStatus` isn't `Added` are candidates to add as keywords, usually as exact match.
5. **Performance Max.** Run `Campaignname`, `campaign_search_term`, `Cost`, `Conversions`, and filter with `campaign_search_term =@ <brand>` to see how much PMax spends on brand searches.
6. **Negatives that block your keywords (Microsoft).** `CampaignName`, `AdGroupName`, `Keyword`, `NegativeKeyword`, `NegativeKeywordMatchType`, `ConflictLevel`, `NegativeKeywordList` lists the negatives that stop your own keywords from showing.
7. **Apply.** Shared negative lists (Google) come from `campaign_and_resource_get` with `resource_type: negative_keyword_lists`; the result includes every keyword and campaign in each list and can be very large. To add negatives or keywords, read the campaign with `campaign_and_resource_get`, then use `manage_campaign` (`targeting.negative_keywords`, `ad_groups[].add_keywords`), following `campaign-management` for approval and safety.

## Pitfalls

- Both platforms hide low-volume search terms for privacy, so search term totals are lower than campaign totals. Say so when reporting shares.
- A term with no conversions in 30 days may still convert later or assist; judge on clicks and spend, not on a single zero.
- Excluding a word as phrase or broad match can block good searches that contain it. Check the word against converting terms before proposing it.

Finish with a table of proposed negatives and keywords, each with the evidence (cost, clicks, conversions), and the monthly saving if excluded.
