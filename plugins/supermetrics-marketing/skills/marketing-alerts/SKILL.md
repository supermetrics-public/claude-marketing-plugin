---
name: marketing-alerts
description: 'Marketing alerts and scheduled monitors through Supermetrics: metric threshold alerts, broken landing page checks and naming convention checks on Google Ads, Meta Ads, Microsoft Advertising, LinkedIn Ads, DV360 and GA4, with email or Slack notifications. Use for "alert me when CPA goes over", "monitor my landing pages", "spend alerts".'
---

# Marketing alerts and monitors

Set up scheduled checks that notify the user when something needs attention, and manage existing ones. Where tools load on demand (claude.ai), a tool search loads the Supermetrics tools; if none can be found, follow the `get-started` skill first. For a one-off review of an account, use `ad-account-audit`; for custom analysis, `performance-marketer` or the platform skills (`google-ads`, `meta-ads`, `linkedin-ads`, `tiktok`, `microsoft-ads`). To fix what a monitor flags, use `campaign-management`.

## How it works

- Monitor types: `metrics` (threshold rules on metrics), `page_check` (requests the URLs in ads and checks status codes and redirects) and `naming_convention` (checks entity names against a pattern of segments).
- Sources: Facebook Ads (`FA`), Google Ads (`AW`), Microsoft Advertising (`AC`), LinkedIn Ads (`LIA`), GA4 (`GAWA`, metrics only) and DV360 (`DBM`, metrics and naming_convention only).
- `read_audits_and_monitors` (`action: "schema"`, `monitor_type`, `ds_id`) returns the allowed `entities`, `operators`, `severities`, `date_ranges`, `schedule_frequencies` and a worked `config_example`. For page checks it lists `url_field_groups` (the entity and URL fields to check) and the limits for `max_redirects` and `timeout_seconds`.
- `manage_audits_and_monitors` creates (`action: "create"`, with `name`, `ds_id`, `account_ids`, `config`, `schedule`), updates (`update`, `monitor_id`) or runs one now (`run`, `monitor_id`). `read_audits_and_monitors` with `list` shows existing monitors and `get` one monitor's full configuration.
- Schedules are `hourly`, `every6hours`, `daily` or `weekly`, limited to what the schema's `schedule_frequencies` allows for that source. `daily` and `weekly` need `time`, `weekly` needs `day_of_week`, and every schedule needs a `timezone`.
- A `config` has `type`, a `ruleset` (with `schema_version: 1`) and `notifications`; metric and dimension IDs in it come from `field_discovery`, never guessed.
- Notifications go by `email` (`recipients`) or `slack` (full `webhook_urls`), on any of `success`, `failure` and `alert`.

## Workflows

1. **"Alert me when CPA goes over X."** Get the `metrics` schema for the source, confirm metric IDs with `field_discovery`, then build `metric_filter_list` from the example: rules in one inner list are OR, the outer lists are AND. Pick the `entity` (account, campaign, ad group or ad), the `date_range` the rule evaluates and a `severity`.
2. **"Check daily for broken landing pages in my ads."** Get the `page_check` schema, choose `entity` and `url_field` from `url_field_groups`, and set `expected_status_codes` (for example `[200]`), `max_redirects` and `timeout_seconds` within the schema's limits.
3. **"Flag campaigns that break our naming convention."** Get the `naming_convention` schema and describe the name as a `delimiter` plus ordered `segments`; enum and regexp segments need a `value`. Check `manage_business_context` for a convention already on record.
4. **Before creating, state the consequences.** A new monitor is enabled unless `status: "disabled"` is passed, runs on its schedule as soon as it is created, notifies every recipient and webhook in `config`, and is shared with the whole team unless `shared_with_team: false`. Confirm the recipients and schedule with the user, then create it. `run` tests it once and waits for the result.
5. **Change an existing monitor.** `list` to find it, `get` for its current config, then `update`. Name, description, status and sharing can change on their own; `config` (including notifications), `schedule` and `account_ids` each replace the stored value whole, so send the full value from `get` with the change applied.

## Pitfalls

- Never build a config from a `list` result or from another source's schema: entities, URL fields and date ranges differ by `ds_id` and monitor type. Keep `stored:...` references from `get` unchanged. The notifications, thresholds and dimension filter values in `config_example` are placeholders: replace them with the user's own, or send `notifications: []` and drop the filter.
- Conditions are the types in the schema's `metric_condition_types` (for Google Ads, only absolute thresholds), so an "anomaly alert" is a threshold the user chooses. Use recent `data_query` results to suggest a sensible level.
- A monitor checks the accounts listed in its `account_ids` (up to 200). To add accounts, `update` with the full list from `get` plus the new ones, and pass the current `connection` so the same login is used.
- `run` without a `run_token` starts a new run. To keep waiting on one that is still running, pass back its `run_token`.

Finish by stating what the monitor checks, on which accounts, when it runs and who gets notified.
