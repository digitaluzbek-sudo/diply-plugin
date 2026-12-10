---
name: auditing-seo
description: Audits a website's SEO through the diply connector - indexing blockers, on-page issues, a crawl of up to 100 pages, speed and Core Web Vitals, search queries from Google Search Console and Yandex Webmaster, and whether AI assistants can read and cite the site. Use when the user asks for an SEO audit or review of a site or a page, why a page is not indexed, which queries are close to the first page, whether AI crawlers can access the site, or for a content brief.
---

# Auditing SEO

Tool names below are tools of the diply connector that comes with this plugin. The site checks need no connected account.

## Pick the method first

For anything bigger than one lookup, read the method before measuring: `deep_seo_get_playbook` with `name='core'`, then the playbook for the task from `deep_seo_list_playbooks` (full audit, one page, technical, content, schema, local, e-commerce, visibility in AI answers, content brief and more). Follow the playbook: it says what to check, in which order and how to weigh a finding.

## Measuring

- The whole site: `seo_check_site` (robots.txt, sitemap, redirects), then `seo_crawl_site` (up to 100 pages: issues by number of pages, duplicate titles, broken links, pages missing from the sitemap).
- One page: `seo_audit_page`; `seo_get_page_content` when the text itself matters; `seo_get_pagespeed` for speed and Core Web Vitals.
- AI visibility: `seo_check_ai_access` (which search and AI crawlers robots.txt lets in, llms.txt).
- Search data, when connected (`admcp_list_connections`): `seo_find_opportunities`, `gsc_get_search_analytics`, `gsc_inspect_url`, `yandex_webmaster_get_queries`, `yandex_webmaster_get_site_health`.

## The answer

1. Anything that blocks indexing, first and separately.
2. A prioritised fix list: what to change, on which page, and the evidence.
3. The three queries or pages with the most to gain.
4. What could not be checked and why.

Limits to state when they matter: the tools read the page's source HTML, so content that appears only after JavaScript runs is not seen; a crawl stops at 100 pages; there is no backlink or keyword-volume data.
