---
name: checking-conversion-tracking
description: Compares ad clicks with site visits and conversions through the diply connector to find broken conversion tracking, lost UTM tags and suspicious traffic. Use when conversions suddenly dropped or disappeared, when the ad platform and analytics disagree, before launching a conversion-based campaign, or when the user asks whether tracking works.
---

# Checking conversion tracking

Tool names below are tools of the diply connector that comes with this plugin.

1. `ads_get_performance` with `level='campaign'` for the last 30 days: clicks and conversions as the ad platform sees them.
2. The same campaigns in the connected analytics:
   - Yandex Metrica: `yandex_metrika_get_report` grouped by UTM source and campaign; `yandex_metrika_list_goals` for the goals.
   - Google Analytics 4: `ga4_get_report` grouped by `sessionSource` and `sessionCampaignName`.
3. `utm_check_redirects` on the landing page of the highest-spending campaign: do the UTM tags survive the redirects?
4. If conversions stopped on a particular day: `ads_get_performance` with `breakdown='day'` to find the date, and `admcp_list_changes` to see what changed then.

## Reading the gap

- Site visits within 10-20% of ad clicks: normal. Clicks and visits are counted differently.
- Visits under 70% of clicks: tags are lost on the way, the analytics counter is missing on the landing page, or the clicks are not people.
- The ad platform reports conversions that analytics does not see, or the reverse: the goal or the pixel event is set up differently on the two sides.

## The answer

A table of ad clicks against site visits per campaign with the gap in percent, the campaigns outside the normal range, and one specific fix for each. Say which comparison was skipped because no analytics is connected.
