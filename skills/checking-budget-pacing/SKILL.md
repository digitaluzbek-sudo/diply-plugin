---
name: checking-budget-pacing
description: Checks month-to-date advertising spend against the monthly budget through the diply connector and forecasts where the month will end. Use when the user asks whether the budget will last, whether the ads are over- or underspending, or how much can be spent per day for the rest of the month.
---

# Checking budget pacing

Tool names below are tools of the diply connector that comes with this plugin.

1. `admcp_get_business_context`. If it has no monthly budget, ask the user for the amount and its currency and offer to save it with `admcp_update_business_context`.
2. `ads_get_pacing`: spend so far this month, the projected month-end spend and each account's pace.

## The answer

- Spent so far, the projected month-end spend, and the gap to the budget in money and in percent.
- Which accounts run ahead of an even pace and which run behind.
- If the projection misses the budget by more than 10%: the daily spend the rest of the month needs to land on it.

The projection assumes the recent daily rate continues. Say so, and name anything that will break the assumption (a sale, a campaign about to end). A budget change is only a suggestion until the user asks for it; propose it with `ads_set_daily_budget` and confirm it only after an explicit yes.
