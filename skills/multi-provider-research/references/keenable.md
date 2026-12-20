# Keenable

Use for historical discovery, Dynamic Snippets and clean page text. Skip monitor and delivery tools unless authorised.

## Privacy and session continuity

Keenable logs queries, objectives, URLs, prompts, and results on keyless and default-policy accounts. Limit queries to public facts unless your org has zero data retention.

Omit `session_id` on the first call. When supported, reuse the returned ID for later Keenable searches and fetches in the same conversation only.

## Search (`search_web_pages`)

- Describe the ideal page in `query`. Always give `objective` in 2–3 natural sentences covering context, dates, source rules and unknowns (1,000 characters maximum, no labels or line breaks).
- **Modes:** Prefer `pro` for depth when exposed; use `realtime` only for latency (does not guarantee fresher content). Keyless `/mcp-public` may omit `mode`.
- **Assistant-only synthesis:** Set `disable_cards: true` and omit Fetch `prompt` (runs a page LLM).
- **Dates & point-in-time:**
  - `published_after`/`published_before` filter publication date (undated pages may drop; pair with `site`/`exclude_domains` on breaking topics to curb syndicated rewrites).
  - `acquired_after`/`acquired_before` filter index acquisition date.
  - `query_time` searches the index as of an instant. A date alone means **00:00 UTC at the start of that day**. For an event use its exact timestamp with time zone. Use absolute filter dates because relative offsets count back from now. An index match cannot establish historical page wording.
- **Domains:** `site` targets one domain; `exclude_domains` excludes hosts/subdomains. Check validation on public suffixes like `.gov`.

## Fetch (`fetch_page_content`)

- Clean Markdown (including PDFs/JS) for up to **10 URLs keyless** or **20 with an API key**; uses indexed copies with automatic live fallback for unindexed URLs.
- `max_age_hours: 0` forces live fetch; `-1` is index-only. Raise `max_chars` above the 20,000-char batch default for long PDFs or multi-URL batches, and check truncation.
- `get_billing` is listed on every connection (list prices keyless; org balance signed in).

Docs: [Keenable MCP](https://docs.keenable.ai/mcp-server) · [Pricing](https://keenable.ai/pricing) · [Search Trajectories](https://keenable.ai/blog/trajectories-in-improvements-out)
