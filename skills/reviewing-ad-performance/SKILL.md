---
name: reviewing-ad-performance
description: Reviews paid advertising results across Google Ads, Meta Ads, Yandex Direct and Telegram Ads through the diply connector - spend, conversions, CPA and ROAS against the previous period and the business targets, which campaigns moved, and what to do next. Use when the user asks how the ads are doing, wants a weekly or monthly review, a comparison of platforms or periods, or one total across accounts in a single currency.
---

# Reviewing ad performance

Tool names below are tools of the diply connector that comes with this plugin.

## Before any numbers

1. `admcp_get_business_context`: goals, target CPA or ROAS, monthly budget. A number is good or bad only against these. If the user states a target that is not saved, save it with `admcp_update_business_context`.
2. `admcp_list_connections`, then `admcp_list_accounts`. Never guess an account ID. If several accounts fit and the user named none, ask which one, or cover all with `ads_get_overview`.

## The review

1. Totals and movers: `ads_compare_periods` (`date_range='last_7_days'` for a week, `'last_30_days'` for a month).
2. For a campaign whose spend or CPA moved by more than 20%: `ads_get_performance` with `level='campaign'` and `breakdown='day'` to see when it changed.
3. `admcp_list_changes`: did a change made through diply explain the move?
4. Several accounts or currencies: `ads_get_overview` with `convert_to` (for example `USD`). Do not add up different currencies yourself. Say that converted amounts are approximate and use the Central Bank of Uzbekistan's rate.

Use the raw tools (`google_ads_query`, `meta_ads_get_insights`, `yandex_direct_get_report`) only for a field `ads_get_performance` does not have, such as search queries or placements.

## The answer

- A two-sentence verdict against the target, if one is set.
- A table: spend, conversions, CPA (and ROAS when there is conversion value) for both periods.
- The three most important changes, each with its likely cause.
- At most three next actions, the most valuable first.

Report only numbers the tools returned, in the account's currency. Present actions as suggestions: nothing in the ad accounts changes without the user's explicit yes (see the `launching-ad-campaigns` skill).
