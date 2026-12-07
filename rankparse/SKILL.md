---
name: rankparse
description: Run SEO audits, Search Console/Bing/Yandex analytics, rank tracking, AI answer checks, backlink research, and guided SEO Playbooks via RankParse MCP.
version: 1.1.0
author: abhibavishi
license: MIT-0
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [seo, backlinks, mcp, search-console, site-audit, rank-tracking, ai-answers, playbooks]
    category: research
    related_skills: [duckduckgo-search, scrapling]
---

# RankParse Skill

RankParse exposes **160 SEO & workflow tools** and **6 guided SEO Playbooks** over MCP (`https://mcp.rankparse.com/mcp` supporting both OAuth with **149 tools** and `X-API-Key` for all **160 tools**, plus `https://connect.rankparse.com/mcp` read-only OAuth connector with **31 read-only tools**):

- **Playbooks & Site Context:** `get_seo_playbook` (`seo_audit`, `competitor_analysis`, `keyword_research`, `link_prospecting`, `ai_visibility_audit`, `weekly_report`), `whoami`, `get_site_context`, `update_site_context`, `get_client_report`, `get_action_plan`, `update_action_item`
- **Multi-page Site Audits & Issues:** `run_site_audit`, `get_site_audit`, `get_site_audit_issues`, `get_site_audit_pages`, `list_site_issues`, `get_ai_visibility`
- **Google Search Console, Bing & Yandex Webmaster:** top queries/pages, `get_gsc_quick_wins`, `get_gsc_cannibalization`, URL inspection, crawl health (free with connected property)
- **Rank Tracking, Data Wallet & Content Briefs:** tracked keyword positions, `import_tracked_keywords`, `check_live_serp`, `get_serp_history`, `get_competitor_keywords`, `enrich_keyword_metrics` (BYO **SE Ranking** & **DataForSEO** Data Wallet), `analyze_content_gap`, `generate_content_brief`, `list_content_briefs`, plus AI Answers citation checks (BYO Claude/ChatGPT/Azure OpenAI/Perplexity Sonar)
- **Link Graph, Link Building & Live Page Checks:** backlinks, domain authority, tech stack, `get_site_platform`, `competitor_compare`, `get_roundups`, `get_broken_backlinks`, `get_link_context`, competitor link gap/overlap, anchor text, `get_page_seo`, `get_page_performance`, `get_schema_markup`, `get_site_health`, `get_sitemap`, `get_crawl_history`

## When to Use

Use this skill when the user asks about:

- Running a full technical **SEO audit** or finding **quick-win keywords** on an owned site
- Checking **Google Search Console**, **Bing Webmaster Tools**, or **Yandex Webmaster** clicks, impressions, cannibalization, or indexing status
- Tracking **keyword rankings** or checking **AI Answers** citations in Claude/ChatGPT
- Backlinks, referring domains, anchor text, or competitor link gap / overlap
- Tech stack, page metadata, domain authority, or outreach prospecting with Inbox approval (`propose_outreach_send`, `propose_indexnow_submit`)

## Prerequisites

1. Get a free API key (100 credits) at https://rankparse.com/signup
2. Add the MCP server to your Hermes config:

```json
{
  "mcpServers": {
    "rankparse": {
      "url": "https://mcp.rankparse.com/mcp",
      "headers": {
        "X-API-Key": "rp_your_key_here"
      }
    }
  }
}
```

Or add via CLI:

```bash
hermes mcp add rankparse --url https://mcp.rankparse.com/mcp --header "X-API-Key: rp_your_key_here"
```

No local install required. All tools run server-side.

## How to Run

Once the MCP server is connected, call tools directly:

```
get_domain_authority(domain: "example.com")
get_backlinks(domain: "example.com", limit: 50)
get_domain_overlap(domains: ["competitor-a.com", "competitor-b.com"])
```

The agent selects the right tool based on the user's request. No manual tool selection needed.

## Quick Reference

| Tool | Input | Credits |
|---|---|---|
| `get_domain_authority` | `domain` | 1 |
| `get_backlinks` | `domain`, `limit` | 2 |
| `get_referring_domains` | `domain`, `limit` | 2 |
| `get_anchor_text` | `domain` | 2 |
| `get_top_pages` | `domain`, `limit` | 2 |
| `get_outbound_links` | `domain`, `limit` | 2 |
| `get_domain_rank` | `domain` | 2 |
| `get_site_explorer` | `domain` | 10 |
| `get_page_seo` | `url` | 3 |
| `get_page_performance` | `url`, `strategy` | 3 |
| `get_schema_markup` | `url` | 2 |
| `get_tech_stack` | `domain` | 2 |
| `get_site_platform` | `domain` | 1 |
| `get_site_health` | `domain` | 2 |
| `get_sitemap` | `domain`, `limit` | 2 |
| `get_crawl_history` | `domain` | 2 |
| `competitor_compare` | `domain`, `vs` | 10 |
| `get_roundups` | `domain`, `vs` | 5 |
| `get_broken_backlinks` | `domain` | 8 |
| `get_link_context` | `domain`, `from_url` | 1/page |
| `get_domain_overlap` | `domains[]` | 5 |
| `get_link_intersect` | `domain_a`, `domain_b` | 5 |
| `get_similar_domains` | `domain`, `limit` | 5 |
| `whoami` | — | Free |
| `get_seo_playbook` | `name` | Free |
| `record_playbook_run` | `playbook`, `site_id` | Free |
| `get_site_context` | `site_id` | Free |
| `run_site_audit` / `get_site_audit` | `site_id` | Included (Pro/Agency/Paid) |
| `get_gsc_top_queries` / `get_gsc_quick_wins` | `site`, `startDate`, `endDate` | Free (connected GSC) |
| `get_bing_top_queries` / `get_yandex_top_queries` | `site` | Free (connected Bing/Yandex) |
| `list_tracked_keywords` / `list_ai_answer_questions` | `site_id` | Free |

## Procedure

### Guided workflows (recommended)

Start by calling `whoami()` and `get_site_context(site_id)` for owned websites, or fetch a step-by-step recipe with `get_seo_playbook(name: "seo_audit" | "competitor_analysis" | "keyword_research" | "link_prospecting" | "ai_visibility_audit" | "weekly_report")`.

### Competitor link gap analysis

Find domains linking to competitors but not to you:

1. Call `get_backlinks` for your domain
2. Call `get_backlinks` for each competitor
3. Call `get_domain_overlap` with all domains as input
4. Call `get_domain_authority` on gap domains to rank by authority

### Backlink profile audit

1. Call `get_referring_domains` — unique domains linking in
2. Call `get_anchor_text` — check for over-optimized anchors
3. Call `get_backlinks` — inspect top individual links

### Outreach prospecting

1. Call `get_similar_domains` on a target site
2. Call `get_link_intersect` between two competitors
3. Call `get_domain_authority` to filter by DA threshold

### Site technical audit

1. Call `get_tech_stack` — CMS, CDN, analytics, frameworks
2. Call `get_page_seo` on key URLs — title, meta description, canonical, robots, headings, OG tags, schema
3. Call `get_crawl_history` — first seen, last crawled

## Pitfalls

- Data is sourced from Common Crawl snapshots (~quarterly). It is not real-time — very recently acquired or lost links may not appear.
- `get_domain_overlap` and `get_link_intersect` cost 5 credits each. For large competitor lists, call `get_referring_domains` first and intersect manually to save credits.
- `get_site_explorer` costs 10 credits — use for full overviews only, not for single-metric lookups.
- Domains with no crawl history return `200` with an empty `data` array, not a 404.
- The `limit` parameter defaults to 100, max 1000. Large limits on high-authority domains can be slow.

## Verification

Check that the MCP server is connected and tools are available:

```
get_domain_authority(domain: "rankparse.com")
```

Expected: returns a JSON object with `score`, `referring_domains`, `total_host_count`, `registered_at`, `registrar`, `popularity_rank`, `health_score`, and `risk_flags`. If the tool is not found, verify the MCP server URL and OAuth / API key configuration.
