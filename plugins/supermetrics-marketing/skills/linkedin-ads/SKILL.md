---
name: linkedin-ads
description: 'LinkedIn Ads analysis and changes through Supermetrics: spend, leads and cost per lead by campaign group, campaign and creative, Lead Gen Forms, job function, seniority, industry and company size, reach and frequency, CRM revenue, plus budget, status and targeting updates. Metrics come from the Supermetrics data_query tool. Use for "LinkedIn Ads report", "LinkedIn cost per lead", "who sees our LinkedIn ads".'
---

# LinkedIn Ads

Answer LinkedIn Ads questions with live data, and make campaign changes when asked. Metrics come from the Supermetrics `data_query` tool, after `data_source_discovery` → `accounts_discovery` → `field_discovery`, with `get_async_query_results` when it returns a `schedule_id`. Where tools load on demand (claude.ai), a tool search for `data_query` loads it; if no Supermetrics tools can be found, follow the `get-started` skill first. For comparisons across several ad platforms, use `performance-marketer`; for B2B cost per lead and MQL across platforms, `demand-gen`; for ad spend against CRM pipeline, `crm-pipeline`. Organic Company Page results belong to `linkedin-pages`.

## Data source

- `ds_id`: `LIA` (LinkedIn Ads). Accounts are numeric ad accounts; list them with `accounts_discovery`. A date range is required.
- There is no report type to choose: the fields you request decide the report. `campaignGroupName` gives campaign group rows, `campaignName` campaign rows, `creativeId` ad rows.
- Set `exclude_invalid_accounts: true` in `settings` when querying many accounts, so a disabled account doesn't fail the query.

## Fields that answer most questions

| Need | Field IDs |
|---|---|
| Delivery and cost | `impressions`, `clicks`, `landingPageClicks`, `spend`, `ctr`, `cpc`, `cpm`, `approximateUniqueImpressions` (reach), `audience_penetration` |
| Lead Gen Forms | `oneClickLeads`, `oneClickLeadFormOpens`, `leadFormCompletionRate`, `oneClickLeadsCost` |
| Website conversions | `conversions`, `postClickConversions`, `viewThroughConversions`, `conversionValue`, `conversionCost`, `conversionName` |
| Structure | `campaignGroupName`, `campaignName`, `campaignStatus`, `campaignObjectiveType`, `creativeId`, `creativeDscName`, `creativeType` |
| Who engaged | `memberJobFunction`, `memberSeniority`, `memberIndustry`, `memberCompanySize`, `memberCompanyName`, `memberJobTitle`, `memberCountry` |
| CRM revenue | `rar_revenue_won`, `rar_closed_won_opportunities`, `rar_return_on_ad_spend`, `rar_average_deal_size` (USD, from the CRM linked to LinkedIn) |
| Segments | `date`, `yearWeekIso`, `yearMonth`, `impressionDeviceType`, `accountCurrencyCode` |

Confirm IDs with `field_discovery` (`ds_id: LIA`) before building unusual queries. Use `spend_eur`, `spend_usd` or `spend_gbp` when accounts use different currencies.

## Workflows

1. **Cost per lead by level.** Pull `campaignGroupName`, `campaignName`, `spend`, `clicks`, `ctr`, `cpc`, `oneClickLeads`, `oneClickLeadsCost`, `conversions`, `conversionCost`, then repeat at ad level with `creativeId`, `creativeDscName`, `creativeType`, `oneClickLeadFormOpens` and `leadFormCompletionRate`. A low completion rate with many form opens points at the form, not the ad.
2. **Who the ads reach.** Run one `member*` field per query with `campaignName`, `spend`, `impressions`, `clicks`, `ctr` and leads or conversions. Compare cost per result by seniority, job function, industry or company size against the targeting the campaign was meant to hit; `memberCompanyName` shows which accounts engage (useful for account-based marketing).
3. **Reach and frequency.** Pull `campaignName`, `yearWeekIso`, `impressions`, `approximateUniqueImpressions`, `ctr`. Frequency is impressions divided by reach, worked out per row; rising frequency with falling CTR means the audience is saturated. `audience_penetration` shows the share of the target audience reached.
4. **Conversions to CRM outcomes.** Break conversions out by `conversionName` to see which conversion rules count (an MQL or CRM-stage rule versus a page visit). Where LinkedIn revenue attribution is set up, `rar_revenue_won` and `rar_closed_won_opportunities` sit alongside `campaignName` and `spend`; otherwise use `crm-pipeline` to join spend with CRM deals.
5. **Planning and targeting.** `campaign_and_resource_get` offers `lead_forms` (list, or one form in full with `form_id`), `targeting_search` (by `type`, for example `job_title` or `skill`), `reach_estimate` for a targeting draft, and `audiences` (saved and matched audiences). For a ranked list of what's wrong in the account, `manage_audits_and_monitors` with `action: audit` reviews it over the last 7, 14, 30 or 90 days.
6. **Make changes.** For budgets, status, targeting and ads, read the campaign first with `campaign_and_resource_get`, then use `manage_campaign` (`ds_id: LIA`). Change targeting on existing ad groups through `ad_groups[].targeting`; image ads take a single image. Follow the `campaign-management` skill for approval and safety rules.

## Pitfalls

- `member*` demographic fields can't be combined with each other or with `campaignGroupName` (the query is refused), and reach comes back empty next to them. Use one demographic per query, with `campaignName` at most.
- Lead Gen Form fields (`adformName`, `adformId`) can't be combined with spend or lead metrics. Count leads by campaign or creative, and read form questions with `lead_forms`.
- `audience_penetration` works only when the date range starts within the last 92 days. `ctr`, `cpc`, `cpm`, `oneClickLeadsCost`, `conversionCost`, `leadFormCompletionRate` and reach are calculated by LinkedIn; never sum or average them across rows, request the grouping you need instead.
- A LinkedIn Lead Gen Form lead is auto-filled from the member's profile and lightly qualified; `conversions` counts the account's conversion rules, view-through included. Say which one you report, and judge CTR and CPC against the account's own history and campaign types.

Finish with the answer first, then the evidence. For a recurring LinkedIn Ads report, offer a live dashboard (see `studio-dashboards`).
