---
name: social-media-publishing
description: 'Post to social media now through Supermetrics on Instagram, Facebook Pages, TikTok, LinkedIn company pages and Google Business Profile: images, carousels, reels, videos, stories, text and links, with AI or uploaded images, a dry run first and approval links. Use for "post this to Instagram", "publish to our Facebook page", "share on LinkedIn".'
---

# Social media publishing

Publish posts with the `manage_social_media` tool. Posts go out under the user's brand, so treat every write as public. Where tools load on demand (claude.ai), a tool search loads the Supermetrics tools; if none can be found, follow the `get-started` skill first. To post later, see `social-media-scheduler`; for comments and reviews, `social-media-comments`; for results across networks, `social-media-analytics`.

## Platforms

| Platform | `ds_id` | Content types |
|---|---|---|
| Instagram (professional account) | `IGI` (default) | `IMAGE`, `VIDEO` (a reel), `CAROUSEL` (2–10), `STORY` (no caption; `frames` for a sequence) |
| Facebook Page | `FB` | `TEXT`, `LINK`, `IMAGE`, `CAROUSEL`, `VIDEO` (a Reel by default), `STORY` |
| TikTok business account | `TIKBA` | `IMAGE`, `CAROUSEL` (photos), `VIDEO`; `account_id` is the username. Always runs as a background job, and TikTok reviews each post |
| LinkedIn company page | `LIP` | `TEXT`, `LINK`, `IMAGE`, `CAROUSEL` (2–20 images); no video or stories |
| Google Business Profile | `GMB` | `TEXT`, `IMAGE` (one image); caption required, up to 1,500 characters |

Pass the `ds_id` from the table even if the tool's parameter list shows fewer platforms. Get `account_id` from `accounts_discovery` with the same `ds_id`; for Google Business Profile pick a single location. For exact limits and `platform_options` (Instagram user tags and collaborators, TikTok privacy and duet settings, Google event, offer and call-to-action posts), call `supermetrics_guide` with `mode: social_publishing` before the first publish.

## Before writing anything

1. Writes must be enabled per account at [hub.supermetrics.com/write-settings](https://hub.supermetrics.com/write-settings), where the account owner also sets the approval level. A `WRITE_ACCESS_NOT_ENABLED` error includes the link to give the user; only the person who connected the account can turn it on.
2. Check business context with `get_business_context` (with `ds_id` and `account_id`) for brand voice, hashtag and posting rules.

## Safety rules

- **Never publish without explicit approval.** Show the user the final caption, media and account, and wait for a clear yes.
- **Dry-run first.** Send the same call with `validate_only: true`; it checks parameters, media, access and quota without posting. Publish only after it passes.
- **Approval links.** If the account requires approval, the write returns `approval_url`. Show it to the user and stop. After they approve, call `status` with `approval_ref` to get the result.
- **Editing published posts is limited.** On Facebook Pages, `update_post` with `media_id` changes the caption and `delete_post` removes the post (irreversible). On other platforms the user edits or deletes published posts in the platform itself.
- **Don't retry blindly.** Retry only `failures` marked `retry_safe`. Repeating the same publish within 15 minutes returns the first result rather than posting twice.

## Publishing

Use `action: publish` with `content_type`, `caption` and one media source:

- `media_url` (a public https URL), or `upload_ref` from `creative_picker`, which browses, uploads or AI-generates images with a preview. Use `media_prompt` (AI image without preview) only if the user says they don't need to review it. Saved images are also listed by `campaign_and_resource_get` with `resource_type: assets` and `ds_id: IGI`.
- Carousels take several: `media_urls`, `media_prompts` or a comma-separated `upload_ref`.
- AI images, videos, TikTok posts and story sequences run in the background: poll `status` with `job_id` and `wait_seconds`.

Report exactly what was published, with the post link. Analyse results later with `data_query` (`IGI`, `FB`, `TIKBA`, `LIP` or `GMB`) or `social-media-analytics`.
