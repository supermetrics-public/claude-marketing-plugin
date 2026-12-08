---
name: meta-ads
description: 'Meta Ads (Facebook and Instagram ads) analysis and changes through Supermetrics: campaign, ad set and ad results, purchases, leads and ROAS by attribution window, frequency and creative fatigue, placements, age and gender, quality rankings and budget planning, plus budget, status and ad updates. Metrics come from the Supermetrics data_query tool. Use for "Facebook Ads report", "Meta ROAS", "which ads are fatiguing".'
---

# Meta Ads (Facebook and Instagram ads)

Answer Meta Ads questions with live data, and make campaign changes when asked. Metrics come from the Supermetrics `data_query` tool, after `data_source_discovery` → `accounts_discovery` → `field_discovery`, with `get_async_query_results` when it returns a `schedule_id`. Where tools load on demand (claude.ai), a tool search for `data_query` loads it; if no Supermetrics tools can be found, follow the `get-started` skill first. For comparisons across several ad platforms, use `performance-marketer`; organic Facebook Page and Instagram results belong to `facebook-pages` and `instagram`.

## Data source

- `ds_id`: `FA` (Facebook Ads, which covers all Meta placements: Facebook, Instagram, Messenger, Audience Network). Accounts look like `act_123456`; list them with `accounts_discovery`. A date range is required.
- There is no report type to choose: the fields you request decide the level. `ad_name` gives ad-level rows, `adset_name` ad set rows.
- Useful `settings`: `conversion_window` sets attribution (for example `7D_CLICK;1D_VIEW`; empty uses the account default); `exclude_zero_impressions: true` for faster ad-level queries; `include_deleted_items: true` only when old ads matter; `exclude_invalid_accounts: true` when querying many accounts.

## Fields that answer most questions

| Need | Field IDs |
|---|---|
| Delivery and cost | `impressions`, `reach`, `Frequency`, `cost`, `CPM`, `action_link_click`, `link_CTR`, `CPLC` |
| Purchases | `offsite_conversions_fb_pixel_purchase` (website), `action_omni_purchase` (all channels), `purchase_conversion_value`, `cost_per_website_purchase`, `website_purchase_roas`, `ROAS` |
| Leads | `offsite_conversions_fb_pixel_lead` (website), `onsite_conversion.lead_grouped` (instant forms), `cost_per_website_lead` |
| Structure | `adcampaign_name`, `campaignobjective`, `adset_name`, `ad_name`, `ad_id` |
| Where and who | `publisher_platform`, `placement`, `device_platform`, `Age`, `Gender`, `Countryname`, `user_segment_key` (Advantage+ new vs existing customers) |
| Creative | `creative_title`, `creative_body`, `creative_call_to_action_type`, `creative_thumbnail_url`, `quality_score_organic_text`, `quality_score_ectr_text`, `quality_score_ecvr_text` |
| Video | `video_thruplay_watched_actions`, `cost_per_thruplay`, `video_average_watch_time` |

Confirm IDs with `field_discovery` (`ds_id: FA`) before building unusual queries; custom conversions appear there per account. Use `cost_eur`, `cost_usd` or `cost_gbp` when accounts use different currencies.

## Workflows

1. **Creative fatigue.** Pull `ad_name`, `Date`, `Frequency`, `link_CTR`, `CPM` and the main result for the last 28 days. Rising frequency with falling CTR and rising cost per result means the creative needs a refresh. `/supermetrics-marketing:ad-fatigue` runs this check.
2. **Creative performance.** At ad level, add the creative fields and the three quality rankings. Below-average rankings explain a high CPM or a low conversion rate better than the creative's own CTR does. Meta rates only ads with at least 500 impressions; the rest show "No rating".
3. **Placements and audiences.** Split results by `publisher_platform` and `placement`, then separately by `Age` and `Gender`. Meta allows only some breakdown combinations; if a query fails, run the breakdowns separately.
4. **Purchase and ROAS check.** Report purchases and ROAS together with the attribution window used. When numbers differ from GA4 or the store, compare the same days with `conversion_window: 7D_CLICK` before suspecting tracking (see `/supermetrics-marketing:tracking-check`).
5. **Planning.** `campaign_and_resource_get` offers `campaign_planner` (expected results for a budget, benchmarked on similar advertisers, EUR), `forecast` (Meta's own delivery estimate), `reach_estimate`, `targeting_search`, `audiences`, `lead_forms`, `pages` and `posts` (to promote an existing post).
6. **Make changes.** For budgets, status, ad sets and ads, read the campaign first with `campaign_and_resource_get`, then use `manage_campaign` (`ds_id: FA`). Budget sits on the campaign with campaign budget optimisation and on each ad set without it; ads need `page_id` in `platform_settings`. Follow the `campaign-management` skill for approval and safety rules.

## Pitfalls

- `reach`, `Frequency`, `CPM`, `link_CTR`, `ROAS` and every cost-per field are calculated by Meta. Never sum or average them across rows; people reached on several days aren't additive. Request the grouping you need instead.
- Changing `conversion_window` changes purchases, leads and ROAS. Say which window you report and keep it the same when comparing periods.
- Website purchases count pixel events only; omni purchases add app and on-Meta purchases. Pick one and say which.

Finish with the answer first, then the evidence. For a recurring Meta Ads report, offer a live dashboard (see `studio-dashboards`).
