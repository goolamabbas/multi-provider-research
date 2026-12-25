# Keenable

Delivery requires permission.

## Privacy and session continuity

Use public queries, objectives and URLs even under zero retention. Default logs can include prompts and results.

Omit initial `session_id`. Reuse the returned ID where supported for subsequent searches and fetches in this conversation only.

## Search (`search_web_pages`)

- Keep `query` short with exact identifiers. Always give `objective` in 2–3 natural sentences covering context, dates, source rules and unknowns (1,000 characters maximum, no labels or line breaks).
- Where offered, prefer `pro` for depth or `realtime` for latency, not freshness. Check the actual fields. Endpoint names alone do not establish authentication.
- **Assistant-only synthesis:** Set `disable_cards: true` and omit Fetch `prompt` (runs a page LLM). Verify prompted interpretations against the underlying text, especially table rows.
- **Dates & point-in-time:**
  - `published_after`/`published_before` filter publication date (undated pages may drop; pair with `site`/`exclude_domains` on breaking topics to curb syndicated rewrites).
  - `acquired_after`/`acquired_before` filter index acquisition date.
  - `query_time` searches the index as of an instant. A date alone means **00:00 UTC at the start of that day**. For an event use its exact timestamp with time zone. Use absolute filter dates because relative offsets count back from now. An index match cannot establish historical page wording.
- **Domains:** `site` targets one domain; `exclude_domains` excludes hosts/subdomains. Neither controls Fetch redirects.

## Fetch (`fetch_page_content`)

- Fetch may fall back to live pages. Even index-only text needs dated evidence for historical claims.
- `max_age_hours: 0` forces live retrieval and `-1` is index-only. The default shares 20,000 characters across URLs. Explicit `max_chars` applies **per page**. Size it for the batch and check each result for truncation or errors. Missing index hits cannot prove absence.
- Use `get_billing` when exposed and appropriate. Distinguish list prices from account balances.

Docs: [Keenable MCP](https://docs.keenable.ai/mcp-server) · [Pricing](https://keenable.ai/pricing)
