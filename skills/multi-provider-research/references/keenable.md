# Keenable

Use for high-recall general web discovery, relevant passages from long documents (Dynamic Snippets), date/point-in-time index queries, and clean Markdown page reads. Skip all monitor tools (`*_monitor*`, `get_deliveries`) during ordinary research (monitors create recurring billable runs).

## Privacy note

Keenable uses standard-tier queries, returned snippets, and fetched URLs to improve retrieval. Keep queries to public facts unless on a zero-data-retention plan.

## Search (`search_web_pages`)

- Describe the page and evidence sought rather than stuffing keywords.
- **Modes:** Prefer `pro` for research depth when exposed; use `realtime` only when latency matters most (`realtime` does not guarantee fresher content). Public keyless endpoints (`/mcp-public`) may omit `mode`.
- **Assistant-only synthesis:** Set `disable_cards: true` so Keenable returns web sources instead of provider-written cards (whose URLs expire after one day).
- **Dates & point-in-time search:**
  - `published_after` / `published_before` filter publication date (pages without a known date may drop; pair with `site`/`exclude_domains` on breaking technical topics to curb syndicated rewrites).
  - `acquired_after` / `acquired_before` filter when Keenable indexed the page.
  - `query_time` searches the index *as it stood* at a past instant (`query_time: "7d"` means as of 7 days ago, not the last 7 days). For a past window, pair `query_time` with explicit dates because relative deltas count back from now.
- **Domains:** `site` targets one domain; `exclude_domains` excludes hosts and subdomains. Check live validation if excluding a public suffix like `.gov`.

## Fetch (`fetch_page_content`)

- Returns clean Markdown (including PDFs and JS-rendered pages) for up to **10 URLs keyless** or **20 URLs with an API key**. Defaults to Keenable's indexed copy and falls back to live fetch for unindexed URLs.
- Use `max_age_hours: 0` for a guaranteed live read, or `-1` for index-only reads. Raise `max_chars` above the 20,000-character batch default for long PDFs or multi-URL batches, and check for truncation.
- Omit `prompt` for source-only reading; setting `prompt` runs an LLM over each page and returns an answer instead of source text.
- Authenticated connections may also expose `get_billing` (read-only) for pricing/balance checks.

Docs: [Keenable MCP](https://docs.keenable.ai/mcp-server) · [Pricing](https://keenable.ai/pricing) · [Search Trajectories](https://keenable.ai/blog/trajectories-in-improvements-out)
