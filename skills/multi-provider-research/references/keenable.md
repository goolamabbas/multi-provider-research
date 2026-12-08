# Keenable

High-recall web discovery, long-document passages (Dynamic Snippets), date/point-in-time index queries, and clean Markdown page reads. Skip `*_monitor*` and `get_deliveries` unless authorized.

## Privacy note

Keenable logs queries, URLs, prompts, and results on keyless and default-policy accounts. Keep queries to public facts unless your organization has zero data retention.

## Search (`search_web_pages`)

- Describe the page and evidence sought rather than stuffing keywords.
- **Modes:** Prefer `pro` for research depth when exposed; use `realtime` only when latency matters most (`realtime` does not guarantee fresher content). Public keyless endpoints (`/mcp-public`) may omit `mode`.
- **Assistant-only synthesis:** Set `disable_cards: true` (card URLs expire after one day) and omit Fetch `prompt` (which runs a page LLM).
- **Dates & point-in-time search:**
  - `published_after` / `published_before` filter publication date (pages without a known date may drop; pair with `site`/`exclude_domains` on breaking technical topics to curb syndicated rewrites).
  - `acquired_after` / `acquired_before` filter when Keenable indexed the page.
  - `query_time` searches the index *as it stood* at a past instant (`query_time: "7d"` means as of 7 days ago, not the last 7 days). For a past window, pair `query_time` with explicit dates because relative deltas count back from now.
- **Domains:** `site` targets one domain; `exclude_domains` excludes hosts and subdomains. Check live validation if excluding a public suffix like `.gov`.

## Fetch (`fetch_page_content`)

- Returns clean Markdown (including PDFs and JS-rendered pages) for up to **10 URLs keyless** or **20 URLs with an API key**. Defaults to Keenable's indexed copy and falls back to live fetch for unindexed URLs.
- Use `max_age_hours: 0` for a guaranteed live read, or `-1` for index-only reads. Raise `max_chars` above the 20,000-character batch default for long PDFs or multi-URL batches, and check for truncation.
- `get_billing` is listed on every connection (public list prices keyless; organization balance once signed in).

Docs: [Keenable MCP](https://docs.keenable.ai/mcp-server) · [Pricing](https://keenable.ai/pricing) · [Search Trajectories](https://keenable.ai/blog/trajectories-in-improvements-out)
