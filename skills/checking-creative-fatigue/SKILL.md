---
name: checking-creative-fatigue
description: Finds ads that are wearing out - rising frequency with falling click-through rate - in Meta Ads and Telegram Ads through the diply connector, and says which creatives to replace first. Use when the user asks which ads are tired, why results on Facebook or Instagram are declining, or what to refresh in the creatives.
---

# Checking creative fatigue

Tool names below are tools of the diply connector that comes with this plugin. Fatigue is a question for Meta Ads and Telegram Ads; search ads do not tire this way.

1. `admcp_list_accounts` with `platform='meta_ads'` (or `telegram_ads`).
2. `ads_get_performance` with `level='ad'` for the last 14 days. Meta rows carry `reach` and `frequency`.
3. For ads with frequency above 3, and for the highest spenders: `ads_get_performance` with `level='ad'`, `breakdown='week'`, `date_range='last_30_days'`. An ad is tired when its CTR falls week after week while frequency rises.

## The answer

- A table of tired ads: frequency, CTR four weeks ago and now, spend.
- Which to replace first, ordered by spend.
- Two or three directions for new creatives, based on what the best-performing ads have in common.

New creatives can be added without leaving the chat: the user uploads images or videos to the media library, and the `launching-ad-campaigns` skill adds them to the ad set as new paused ads.
