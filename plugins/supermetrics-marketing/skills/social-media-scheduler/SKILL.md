---
name: social-media-scheduler
description: 'Schedule social media posts through Supermetrics for Instagram, Facebook Pages, TikTok, LinkedIn company pages and Google Business Profile: plan a content calendar up to 75 days ahead, pick the best time to post, list, reschedule, edit or cancel scheduled posts. Use for "schedule this post for Friday", "social media scheduler", "plan next week''s posts".'
---

# Social media scheduler

Schedule posts with the `manage_social_media` tool: a publish call with `publish_at`. Where tools load on demand (claude.ai), a tool search loads the Supermetrics tools; if none can be found, follow the `get-started` skill first. Platforms, content types and media options are the same as for posting now; see `social-media-publishing`. For comments, see `social-media-comments`.

## Before scheduling

1. Writes must be enabled per account at [hub.supermetrics.com/write-settings](https://hub.supermetrics.com/write-settings), where the account owner also sets the approval level.
2. Check business context with `get_business_context` (with `ds_id` and `account_id`) for brand voice, hashtag and posting rules.
3. **Get explicit approval for each post:** the final caption, media, account and time with its time zone. A scheduled post goes out on its own at that time.

## Scheduling a post

- Use `action: publish` with `publish_at`, 5 minutes to 75 days ahead, leaving time for an approval if the account requires one. Without a UTC offset, also send `timezone` (IANA, for example `Europe/Helsinki`); ask the user for their time zone if unknown.
- Send the call with `validate_only: true` first; it checks parameters, media, access and quota without scheduling anything.
- If the result has `approval_url`, show it to the user and stop; after they approve, `status` with `approval_ref` returns the result.
- Space one account's posts at least 5 minutes apart: Instagram throttles bursts.
- A story sequence (`frames`) can be spread out with `spacing_minutes`.

## Workflows

1. **Content calendar.** Turn the user's plan into a list of posts (account, date and time, caption, media), get approval for the list, then schedule each post and report its `scheduled_id`.
2. **Best time to post.** On Instagram, run `data_query` with `ds_id: IGI`, fields `hour`, `online_followers`, the last 30 days and `timezone` set to the user's zone, then suggest the top hours. For other networks, compare past post performance by hour or day with `social-media-analytics`.
3. **Review what's queued.** `status` without a target lists posts made with `publish_at` on every platform (`state`: `scheduled` by default, or `publishing`, `published`, `failed`, `cancelled`, `all`), filterable by `account_id`.
4. **Change or cancel.** `update_post` with `scheduled_id` changes the time, caption, alt text, title or platform options. To change the media, `cancel_scheduled` and schedule again.
5. **Failed posts.** List with `state: failed`, read the reason, fix it and schedule again; don't retry a failure unless it's marked `retry_safe`.

## Pitfalls

- A time without an offset or `timezone` is ambiguous; never guess the user's zone.
- Only posts scheduled through Supermetrics appear in `status` and can be changed here; posts scheduled in other tools can't.
- TikTok posts always run as a background job and TikTok reviews each one, so the post can appear later than `publish_at`.

Report exactly what was scheduled, with each `scheduled_id` and time.
