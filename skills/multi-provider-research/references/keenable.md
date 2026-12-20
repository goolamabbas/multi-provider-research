# Keenable

High-recall discovery, long-document passages (Dynamic Snippets), date/point-in-time index queries, and clean Markdown fetch. Skip `*_monitor*` and `get_deliveries` unless authorized (Live Monitors v2 bill `$2/1k` non-empty deliveries + `$1/1k` extra results past 10th).

## Privacy note

Keenable logs queries, objectives, URLs, prompts, and results on keyless and default-policy accounts. Limit queries to public facts unless your org has zero data retention.

## Search (`search_web_pages`)

- Describe the ideal page in `query`, and **always populate `objective`** with 2–3 natural sentences (no field labels or line breaks, max 1,000 chars) covering known facts/dates, task context, source rules, and unknowns—ranking uses `query` + `objective` at no extra cost.
- **Modes:** Prefer `pro` for depth when exposed; use `realtime` only for latency (does not guarantee fresher content). Keyless `/mcp-public` may omit `mode`.
- **Assistant-only synthesis:** Set `disable_cards: true` (card URLs expire in 1 day) and omit Fetch `prompt` (runs a page LLM).
- **Dates & point-in-time:**
  - `published_after`/`published_before` filter publication date (undated pages may drop; pair with `site`/`exclude_domains` on breaking topics to curb syndicated rewrites).
  - `acquired_after`/`acquired_before` filter index acquisition date.
  - `query_time` searches the index *as it stood* at a past instant (`"7d"` = as of 7 days ago, not the last 7 days); pair with explicit dates since relative deltas count back from now. A matching index entry does not prove the page text at that time.
- **Domains:** `site` targets one domain; `exclude_domains` excludes hosts/subdomains. Check validation on public suffixes like `.gov`.

## Fetch (`fetch_page_content`)

- Clean Markdown (including PDFs/JS) for up to **10 URLs keyless** or **20 with an API key**; uses indexed copies with automatic live fallback for unindexed URLs.
- `max_age_hours: 0` forces live fetch; `-1` is index-only. Raise `max_chars` above the 20,000-char batch default for long PDFs or multi-URL batches, and check truncation.
- `get_billing` is listed on every connection (list prices keyless; org balance signed in).

Docs: [Keenable MCP](https://docs.keenable.ai/mcp-server) · [Pricing](https://keenable.ai/pricing) · [Search Trajectories](https://keenable.ai/blog/trajectories-in-improvements-out)
