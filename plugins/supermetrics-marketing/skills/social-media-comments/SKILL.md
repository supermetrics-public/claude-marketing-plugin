---
name: social-media-comments
description: 'Social media comment and review management through Supermetrics on Instagram, Facebook Pages, TikTok, LinkedIn company pages and Google Business Profile: list new comments, reply, hide or delete, turn comments off, and answer Google reviews. Use for "reply to comments on our latest post", "unanswered Google reviews", "hide spam comments".'
---

# Social media comments and reviews

Read, answer and moderate comments with the `manage_social_media` tool. Replies are public and posted under the user's brand. Where tools load on demand (claude.ai), a tool search loads the Supermetrics tools; if none can be found, follow the `get-started` skill first. For posting, see `social-media-publishing` and `social-media-scheduler`.

## Before replying

1. Writes must be enabled per account at [hub.supermetrics.com/write-settings](https://hub.supermetrics.com/write-settings), where the account owner also sets the approval level.
2. Check business context with `get_business_context` for brand voice and any reply rules.
3. **Show each reply's final text and get explicit approval** before sending it. If the result has `approval_url`, show it to the user and stop.

## Finding comments

- `list_comments` with `account_id` and `media_id`, the post's ID from `data_query`: `IGI` (media id), `FB` (`post_ID`), `TIKBA` (`video_id`) or `LIP` (`update_id`; include today in the date range for new posts). On TikTok, omit `media_id` to get comments on the latest posts.
- Google Business Profile: `list_comments` without `media_id` lists the location's reviews with their `rating`. On `accounts/<account id>` it lists reviews for all locations, each with the `account_id` to reply with.
- Page through long lists with `limit` and `cursor`.

## Workflows

1. **Reply to new comments.** List comments on recent posts, draft replies in the brand voice, get approval, then send each with `action: comment` and `comment_id`.
2. **Answer Google reviews.** List reviews, start with low ratings and those without an owner reply, draft responses, get approval, then reply. A new reply replaces the previous one.
3. **Moderate.** `moderate_comment` with `hidden: true` hides a comment (Instagram, Facebook, TikTok; not LinkedIn or Google), `hidden: false` unhides it, and `delete: true` deletes it.
4. **Turn comments off.** `update_post` with `media_id` and `comments_enabled` (not TikTok or Facebook; on TikTok, set it when publishing).

## Pitfalls

- Deleting a comment is irreversible; prefer hiding when the user is unsure. On Google, deleting removes only the owner's reply, not the review.
- LinkedIn threads replies one level deep, can't hide comments and shows commenters as LinkedIn IDs, not names. Pass comment ids exactly as `list_comments` returns them.
- Repeating the same reply within 15 minutes returns the first result rather than posting twice; retry only `failures` marked `retry_safe`.

Report what was replied to, hidden or deleted, with the comment ids.
