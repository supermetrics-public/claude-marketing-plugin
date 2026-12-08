---
name: tiktok
description: 'TikTok analysis through Supermetrics: TikTok Ads spend, CPA and ROAS by campaign, ad group and ad, video views and watch time, creative fatigue, Smart+ and Spark Ads, plus organic video views, followers, engagement, top videos and ads vs organic. Metrics come from the Supermetrics data_query tool. Use for "TikTok Ads report", "best TikTok videos", "are my TikTok ads fatiguing".'
---

# TikTok (ads and organic)

Answer TikTok Ads and organic TikTok questions with live data. Metrics come from the Supermetrics `data_query` tool, after `data_source_discovery` → `accounts_discovery` → `field_discovery`, with `get_async_query_results` when it returns a `schedule_id`. Where tools load on demand (claude.ai), a tool search for `data_query` loads it; if no Supermetrics tools can be found, follow the `get-started` skill first. For comparisons across several ad platforms, use `performance-marketer`; for campaign changes, `campaign-management`. Meta and organic Instagram belong to `meta-ads` and `instagram`.

## Data sources

- `TIK` (TikTok Ads): ad accounts from `accounts_discovery`. A date range is required. There is no report type to choose: the fields decide the level (`ad_name` gives ad rows, `ad_group_name` ad group rows, `smart_plus_ad_id` Smart+ ad rows, `age`/`gender`/`placement` audience rows). Settings: `exclude_invalid_accounts: true` when querying many accounts; `include_deleted_items: true` only when deleted objects matter.
- `TIKBA` (TikTok Organic): the connected TikTok business profile. A report type is required in `settings.report_type`: `profile` (daily profile totals, needs a date range), `videos` (one row per video), `territories` and `gender` (follower split). Each field ID starts with its report type, for example `videos__video_views`.

## Fields that answer most questions

| Need | Source | Field IDs |
|---|---|---|
| Delivery and cost | TIK | `impressions`, `reach`, `frequency`, `clicks`, `ctr`, `cpc`, `cpm`, `cost`, `advertiser_currency` |
| Results and ROAS | TIK | `conversions`, `cost_per_conversion`, `results`, `cost_per_result`, `complete_payment_roas`, `total_complete_payment_rate` (purchase value) |
| Structure | TIK | `campaign_name`, `campaign_objective_type`, `ad_group_name`, `ad_name`, `ad_id`, `ad_identity_type`, `ad_text` |
| Video | TIK | `video_play_actions`, `video_watched_2s`, `video_watched_6s`, `engaged_view`, `average_video_play`, `video_views_p25` to `video_views_p100` |
| Smart+ | TIK | `smart_plus_ad_id`, `main_material_name`, `main_material_type` |
| Audience | TIK | `age`, `gender`, `country_name`, `placement` |
| Profile | TIKBA `profile` | `profile__date`, `profile__video_views`, `profile__reached_audience`, `profile__total_engagement`, `profile__new_followers`, `profile__profile_followers__current_followers`, `profile__profile_views` |
| Videos | TIKBA `videos` | `videos__caption`, `videos__create_date`, `videos__video_views`, `videos__reach`, `videos__likes`, `videos__comments`, `videos__shares`, `videos__average_view_time`, `videos__video_completion_rate` |

Confirm IDs with `field_discovery` before building unusual queries. Use `cost_usd`, `cost_eur` or `cost_gbp` when accounts use different currencies.

## Workflows

1. **Spend, CPA and ROAS.** Pull `campaign_name`, `campaign_objective_type`, `cost`, `conversions`, `cost_per_conversion`, `complete_payment_roas` for the period; swap in `ad_group_name` or `ad_name` to go deeper. Judge each campaign on the result its objective optimises for (`results`, `cost_per_result`), not only on purchases.
2. **Video engagement and creative fatigue.** At ad level, compare `video_watched_2s` and `video_watched_6s` with `video_play_actions` (hook), and `average_video_play` and `video_views_p100` (hold). For fatigue, add `date`, `frequency`, `ctr`, `cpm` and `cost_per_conversion` over the last 28 days; rising frequency and CPM with falling CTR means the creative needs a refresh. `/supermetrics-marketing:ad-fatigue` runs this check.
3. **Smart+ and Spark Ads.** `smart_plus_ad_id` with `campaign_name` and `ad_name` gives Smart+ ad rows; `main_material_name` and `main_material_type` give Smart+ creative rows (the type shows Spark Ads videos). For regular ads, `ad_identity_type` separates Spark Ads (`TT_USER`, `BC_AUTH_TT`) from ads with a custom identity (`CUSTOMIZED_USER`). `campaign_and_resource_get` (`ds_id: TIK`) shows `is_smart_plus` per campaign, and `resource_type: assets` with `asset_type: identity` lists the TikTok accounts authorised for Spark Ads.
4. **Organic performance.** Run `TIKBA` `profile` by `profile__date` for views, reach, engagement and follower growth, and `videos` with the video fields above to rank the best videos. Organic posting and comment moderation belong to `social-media-publishing`.
5. **Ads vs organic.** Run `TIK` (`date`, `video_play_actions`, `likes`, `comments`, `shares`, `follows`) and `TIKBA` `profile` (`profile__date`, `profile__video_views`, `profile__likes`, `profile__comments`, `profile__shares`, `profile__new_followers`) for the same dates. The `TIK` engagement fields count paid engagement only.
6. **Make changes.** Read the campaign first with `campaign_and_resource_get`, then use `manage_campaign` (`ds_id: TIK`). Video creatives must use `asset_id`, not a URL. Follow the `campaign-management` skill for approval and safety rules.

## Pitfalls

- `ctr`, `cpc`, `cpm`, `reach`, `frequency`, `cost_per_conversion`, `complete_payment_roas`, `videos__average_view_time` and `videos__video_completion_rate` are calculated by the platform. Never sum or average them across rows; request the grouping you need instead.
- On `TIK`, audience breakdowns don't combine freely: `age` with `placement` and `placement` with `platform` are refused. Run them as separate queries. `reach`, `frequency` and `conversions` aren't available with these breakdowns.
- The `TIKBA` `videos` report returns each video's lifetime totals; the date range doesn't limit it. Use `videos__create_date` to pick the videos posted in a period.

Finish with the answer first, then the evidence. For a recurring TikTok report, offer a live dashboard (see `studio-dashboards`).
