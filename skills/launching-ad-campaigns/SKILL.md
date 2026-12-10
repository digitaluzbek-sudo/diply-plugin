---
name: launching-ad-campaigns
description: Creates and edits ad campaigns through the diply connector as proposals the user confirms - Search, Display and Performance Max campaigns in Google Ads, Meta campaigns with image, video and carousel ads, Yandex Direct search campaigns with images, plus pausing, enabling, budgets, negative keywords and renaming. Use when the user asks to launch, create, pause, enable or edit a campaign or an ad, to add creatives to an ad set, or to use an uploaded image or video in an ad.
---

# Launching and changing ad campaigns

Tool names below are tools of the diply connector that comes with this plugin.

## The rule that does not bend

Every tool that changes or creates something returns a **proposal**, not a change. Show the proposal to the user as it is. Call `admcp_confirm_change` only after the user explicitly agrees to that proposal in this conversation: it changes live advertising and can spend real money. A proposal expires after 15 minutes; if it expired, propose again so the user sees a current preview. If the user says they confirmed in Telegram, check `admcp_list_changes` instead of confirming again.

New campaigns and ads are created paused (in Yandex Direct: as drafts not sent to moderation). Starting them is a separate change, `ads_set_status`, with its own proposal.

## Before proposing

1. `admcp_get_business_context`: the naming rule for campaigns, targets, budget.
2. `admcp_list_accounts`: the account and its currency. Budgets are in that currency.
3. Ask for what is missing rather than inventing it: the landing page, where to show the ads, the budget. Write ad texts in the language of the audience and within the limits each tool states.

## Creatives

Images and videos come from the workspace's media library: `media_list` shows the files with their pixel size and aspect ratio. A file attached in the chat cannot reach the connector. Ask the user to upload it on the Creatives page of the diply dashboard, or import a public address with `media_import_url`. Check the shape before using a file: 1.91:1 landscape, 1:1 square, 4:5 portrait, 9:16 vertical, 16:9 wide.

## Which tool

| Goal | Tool |
|---|---|
| Google search campaign | `google_ads_create_search_campaign`; later `google_ads_add_keywords`, `google_ads_create_search_ad` |
| Google banners on sites and apps | `google_ads_create_display_campaign` (needs a 1.91:1 and a 1:1 image) |
| Google Performance Max | `google_ads_create_pmax_campaign` (needs a 1.91:1 image, a 1:1 image and a square logo; needs working conversion tracking) |
| Meta campaign with ads | `meta_ads_create_campaign` with `ads`: image, video or carousel, up to ten |
| More ads in an existing Meta ad set | `meta_ads_create_ads` |
| Yandex Direct search campaign | `yandex_direct_create_search_campaign` (weekly spend limit, not a daily budget; images show only with `show_in_network`) |
| Pause or enable | `ads_set_status` |
| Daily budget | `ads_set_daily_budget` (not on Yandex Direct) |
| Negative keywords | `ads_add_negative_keywords` |
| Rename | `ads_rename_entity` |

Find IDs and current settings with `ads_list_entities` before proposing an edit.

## After confirming

Report what the platform returned: the new IDs and the state (paused, draft). If the platform rejected the change, say what it said; nothing was modified, or what was created a moment before was removed again, as the error states.
