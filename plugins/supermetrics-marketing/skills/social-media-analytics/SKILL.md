---
name: social-media-analytics
description: 'Cross-network organic social media analytics through Supermetrics: compare Instagram, Facebook Pages, TikTok, LinkedIn Pages and YouTube on reach, engagement, follower growth and top posts, plus best time to post. Metrics come from the Supermetrics data_query tool. Use for "social media report", "which social network works best", "top posts across channels".'
---

# Social media analytics (cross-network, organic)

Compare organic social results across networks with live data. Metrics come from the Supermetrics `data_query` tool, after `data_source_discovery` → `accounts_discovery` → `field_discovery`, with `get_async_query_results` when it returns a `schedule_id`. Where tools load on demand (claude.ai), a tool search for `data_query` loads it; if no Supermetrics tools can be found, follow the `get-started` skill first. For a deep dive on one network, use `instagram`, `facebook-pages`, `tiktok`, `linkedin-pages` or `youtube`; for planning and publishing posts, `social-media-scheduler` and `social-media-publishing`; for replying to comments, `social-media-comments`. Paid social belongs to `meta-ads`, `tiktok` and `linkedin-ads`.

## Data sources

| Network | `ds_id` | Report type (`settings.report_type`) | An account is |
|---|---|---|---|
| Instagram | `IGI` | none, but profile and post fields go in separate queries | a business or creator profile |
| Facebook | `FB` | none | a Page |
| TikTok organic | `TIKBA` | required: `profile` (daily totals) or `videos` (one row per video) | a business profile |
| LinkedIn | `LIP` | none, but new followers, the follower total and post statistics go in separate queries | a company page |
| YouTube | `YT2` | required: `ChannelTotals` or `LatestVideos` | a channel |

## Fields that answer most questions

| Concept | IGI | FB | TIKBA | LIP | YT2 |
|---|---|---|---|---|---|
| Followers now | `followers_count` | `page_followers` (daily, by `Date`) | `profile__profile_followers__current_followers` | `follower_count` | `channel_subscribers` (`yesterday` only) |
| Follower growth | `follower_count` (new, last 30 days) | change in `page_followers` | `profile__new_followers` | `followers_gain_total`, `followers_gain_organic` | `subscribersGained` minus `subscribersLost` |
| Reach (unique) | `reach` | `page_total_media_view_unique` | `profile__reached_audience` | none at page level | none |
| Views / impressions | `profile_views` (content views) | `page_media_view` | `profile__video_views` | `page_impressions` | `views` |
| Engagements | `interactions` (per post), `accounts_engaged` (people) | `page_post_engagements` | `profile__total_engagement` | `page_engagements` | `likes`, `comments`, `shares` |
| Engagement rate | calculate | calculate | calculate | `page_engagement_rate` | calculate |
| Top posts | `media_permalink`, `timestamp`, `media_product_type`, `media_views`, `media_reach`, `interactions` | `post_ID`, `post_message`, `post_type`, `post_media_views`, `post_reactions_total`, `post_comments_on_post`, `post_shares_on_post` | `videos__share_url`, `videos__caption`, `videos__create_datetime`, `videos__video_views`, `videos__likes`, `videos__comments`, `videos__shares` | `update_url`, `update_share_comment`, `page_impressions`, `page_engagements`, `page_engagement_rate` | `video_title`, `video_published_at`, `views`, `engaged_views`, `likes`, `comments` (`LatestVideos`) |

Date dimensions: `date` (IGI, LIP, YT2 `ChannelTotals`), `Date` (FB), `profile__date` (TIKBA); by month `yearMonth` (IGI, LIP), `Yearmonth` (FB), `yearMonth_channel_totals` (YT2). Every source needs a date range and accounts from `accounts_discovery`; run one query per network and combine the results. Confirm IDs with `field_discovery` before building unusual queries.

## Workflows

1. **Monthly social report.** Per network, followers now, follower growth, views, reach and engagements for last month and the month before, then one table with a row per network and the change between months. Lead with growth and engagement rate, not raw size.
2. **Which network works best.** Engagements divided by views (or by reach where the network has it) per network for the same period, next to follower growth and posting volume (post count from each top-posts query). A small network with a high rate and rising followers can deserve more effort than the biggest one.
3. **Top posts across networks.** Run each network's top-posts fields for the period, calculate engagements per view for every post, and rank within each network first; then show the top three per network side by side with links, so formats and themes that work everywhere stand out.
4. **Follower growth trend.** Growth fields by month for the last six months per network (Instagram new followers cover the last 30 days only; `yesterday` for the current YouTube total). On Facebook, split `page_followers` by `Date` and compare first and last day.
5. **Best time to post.** Instagram: `dayOfWeekName`, `hour`, `online_followers` with the user's `timezone` (otherwise US Pacific), last 30 days. Other networks have no audience-activity field; compare engagement per view by posting hour from `post_created_time_of_day` (FB), `videos__create_datetime` (TIKBA) and `video_published_at` (YT2). LinkedIn has no posting-time field for regular posts.

## Pitfalls

- Networks define reach, views and engagement differently: Instagram counts content views, Facebook `page_media_view` includes paid views (`page_media_view_organic` doesn't), TikTok and YouTube count video plays, LinkedIn counts impressions. Compare trends and rates, never raw totals across networks.
- Follower totals are snapshots. Facebook `page_followers` grouped by month adds up every day's total; split by `Date` and read the last day. YouTube `channel_subscribers` can't be calculated over a multi-day range; query it with `date_range_type: yesterday`.
- Post metrics cover different windows: TikTok `videos` returns lifetime totals for each video whatever the date range, while YouTube `LatestVideos` counts views within the range, including for older videos. Filter by the publish date field to compare posts from the same period.
- `reach`, `page_total_media_view_unique`, `accounts_engaged` and `page_engagement_rate` are calculated by the platform. Never sum or average them across rows or networks.

Finish with the answer first, then the evidence. For a recurring cross-network social report, offer a live dashboard (see `studio-dashboards`).
