---
name: budget-pacing
description: 'Budget pacing across ad platforms: month-to-date spend against budget, with a month-end forecast per channel. Analysis only. Metrics come from the Supermetrics data_query tool. Use for "budget pacing", "are we on track with spend", "will we overspend this month".'
argument-hint: "[monthly budget or channel budgets, optional]"
---

Run the marketing-leader skill's "Budget pacing and financial forecasting" workflow. Budget info from the user: $ARGUMENTS. If no budget is given, ask for it once, then continue. Analysis only: change nothing. At the end, offer once to apply budget changes with the campaign-management skill, after the user approves each one.
