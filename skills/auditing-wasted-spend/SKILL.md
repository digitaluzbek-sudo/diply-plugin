---
name: auditing-wasted-spend
description: Finds advertising money that buys nothing - campaigns, ads and search queries that spend without conversions or cost far more per conversion than the target - and prepares the fixes through the diply connector. Use when the user asks where the budget is being wasted, wants an account audit, asks what to pause or cut, or wants negative keywords from the search-query report.
---

# Auditing wasted spend

Tool names below are tools of the diply connector that comes with this plugin.

## Steps

1. `admcp_get_business_context` for the target CPA or ROAS, then `admcp_list_accounts` for the account.
2. `ads_get_recommendations` for the last 30 days. It returns findings with evidence: spend without conversions, conversions far above the target cost, wasteful search queries, tired creatives, signs of broken tracking.
3. On search platforms, sort the wasteful search queries into three groups: clearly irrelevant, possibly relevant, relevant.
4. For a campaign flagged as spending without conversions: `ads_get_performance` with `level='ad'` (and `level='keyword'` on Google Ads and Yandex Direct) to find what inside it spends.

## The answer

- Spend that produced no conversions, in money and as a share of all spend.
- A table of what to pause or cut, with the money each item wasted in the period.
- A ready negative-keyword list holding only the clearly irrelevant queries.
- What not to touch yet and why: too little data, a campaign younger than two weeks, a learning phase.

## Acting on it

Offer the fixes; do not apply them. When the user agrees to a specific one, propose it with `ads_set_status` or `ads_add_negative_keywords`, show the proposal, and call `admcp_confirm_change` only after an explicit yes. A campaign that looks wasteful may have broken tracking instead: if conversions dropped to zero on a known date, run the `checking-conversion-tracking` skill before pausing anything.
