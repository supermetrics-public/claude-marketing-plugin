---
name: ad-account-audit
description: 'Ad account audits through Supermetrics: a one-off review of one Google Ads, Meta Ads, Microsoft Advertising, LinkedIn Ads, TikTok Ads or Snapchat account, with findings ranked by severity on tracking, delivery, wasted spend, efficiency, allocation, changes and upside. Use for "audit my Google Ads account", "PPC audit", "what is wrong with my ad account".'
---

# Ad account audit

Run a structured audit of one ad account and turn its findings into a clear, prioritised list. Where tools load on demand (claude.ai), a tool search loads the Supermetrics tools; if none can be found, follow the `get-started` skill first. For custom analysis beyond the audit, use `performance-marketer` or the platform skills (`google-ads`, `meta-ads`, `linkedin-ads`, `tiktok`, `microsoft-ads`). To act on findings, use `campaign-management`.

## How it works

- Start with `manage_audits_and_monitors` (`action: "audit"`, `ds_id`, `account_ids` with exactly one account from `accounts_discovery`, `date_range`, `timezone`). It returns a `run_token`.
- `read_audits_and_monitors` (`action: "audit"`, `run_token`) waits and returns the report. While it says `pending`, call it again with the `run_token` from that response; it can change between calls.
- Sources: Google Ads (`AW`), Facebook Ads (`FA`), Snapchat (`SCM`), LinkedIn Ads (`LIA`), TikTok Ads (`TIK`), Microsoft Advertising (`AC`).
- `date_range` is `last_7_days`, `last_14_days`, `last_30_days` or `last_90_days`; omitted means 30 days. Each period is compared with the one before it.
- The report groups findings under seven angles: trust (can conversion tracking be relied on), delivery, waste, efficiency, allocation, change and upside. Each angle also lists what was checked and found clean.
- Each finding has a `severity`, a suggested action (`do`) and the `threshold` that triggered it. Money is typed as blocked (can't reach users), wasted (no results), inefficient (paid above standard, not lost) or upside (an estimate).
- It does not assess ad copy, creative, landing page relevance, search term intent or why numbers moved (`not_assessed_by_design`). It is not `campaign_and_resource_get` health_check (one campaign) or `marketing_utilities` (UTM, link and page checks).

## Workflows

1. **Choose the period.** Use `last_30_days` by default; `last_7_days` after a recent change, `last_90_days` for low-volume accounts where a short window has too few conversions to judge.
2. **Set the timezone.** Pass the ad account's IANA timezone (for example `America/New_York`). Omitted means UTC, which shifts day boundaries. If you don't know it, ask the user rather than guessing.
3. **Present the findings.** Lead with the account state and totals, then findings by severity (critical, warning, info), each with its evidence: the items, amounts and threshold behind it. Quote each finding's `read_as` meaning and say what was checked and clean, so the user knows what the verdict covers.
4. **Fill the gaps with `data_query`.** The report lists the main campaigns with cost, results and cost per result, but no clicks, impressions, CTR or breakdowns by ad group, device or date. Pull those with `data_query` when the user wants to dig into a finding.
5. **Act on findings.** Turn each finding the user wants to fix into a concrete proposed change (a negative keyword list, a budget move, a paused keyword) and apply it only through the `campaign-management` skill, with explicit approval for each change.

## Pitfalls

- One account per audit. For several accounts, run one audit per account, one at a time, and compare the reports afterwards. Accounts in different currencies can't be added up.
- Follow the report's `do_not` rules. Inefficient amounts overlap and are not money lost or savings, so never add them up or call them savings; upside figures are estimates (often upper bounds), not forecasts. Quote a number shown as `{value, comparable: false, why}` together with its reason.
- Read the trust findings first. If conversion tracking is unreliable, every cost per conversion finding rests on shaky numbers; say so before discussing efficiency.
- State the period dates with the timezone the report gives, and don't compare cost per conversion with another platform unless both count the same event.

Finish with the three findings that matter most and the proposed next step for each. For a recurring check on the same issues, offer a scheduled monitor (see `marketing-alerts`).
