---
name: sharing-ad-reports
description: Sets up regular advertising reports and alerts through the diply connector - a scheduled summary in Telegram, a live report page that opens by link without signing in, and monitors that warn when a metric crosses a threshold. Use when the user asks to send a report every day, week or month, to make a report link for a client or a manager, or to be told when spend, CPA or conversions go wrong.
---

# Sharing ad reports and alerts

Tool names below are tools of the diply connector that comes with this plugin.

| The user wants | Tool | Notes |
|---|---|---|
| A summary on a schedule | `admcp_create_report_schedule` | Daily, weekly or monthly, in Russian, Uzbek or English; `currency` puts every account into one currency. Arrives in the workspace's linked Telegram chat. |
| A page to show a client or a manager | `admcp_create_shared_report` | Live totals by a secret link, no sign-in. Anyone with the link sees the totals: tell the user. It gives no access to the ad accounts and can be deleted. |
| A warning when something goes wrong | `admcp_create_monitor` | One metric against a threshold, checked once a day; alerts go to Telegram. Confirm the exact condition before creating. |

`hour_utc` is in UTC: Tashkent is UTC+5, so 4 means 09:00 there.

The reply of each tool says whether a Telegram chat is linked. Without one, a schedule or a monitor is saved but reaches nobody: tell the user to link Telegram on the Monitors page of the dashboard (`dashboard_url` from `admcp_list_connections`).

To see or remove what exists: `admcp_list_report_schedules`, `admcp_list_shared_reports`, `admcp_list_monitors` and the matching `admcp_delete_*` tools. Delete only when the user asks. `admcp_send_report_now` and `admcp_check_monitor` run one immediately, which is the way to show the user what they will receive.
