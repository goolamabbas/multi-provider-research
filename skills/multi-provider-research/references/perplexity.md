# Perplexity

## Search and historical evidence

The [Search API](https://docs.perplexity.ai/docs/search/overview) describes possibilities. Never infer MCP support from it.

- **Related queries:** If `query` accepts an array, up to five searches share one result limit. With a string, try one focused query. Either way, keep covered results and follow up only on missing targets.
- **Profiles:** Use `search_type: "people"` only if offered. Otherwise use ordinary search. Verify role and affiliation.
- **[Time Machine](https://docs.perplexity.ai/docs/search/time-machine):** Historical discovery needs a cutoff on Search. Where supported, use `snapshot_as_of` with a time zone, without date or recency filters. A cutoff on Context alone supports reading known URLs, not historical discovery. Never recommend connecting Perplexity for historical discovery without verifying Search support.

## Retrieval (`Search` and `Context`)

- **`perplexity_search`:** Ranked results only. Prefer `search_type: "fast"` ($1/1k) for routine lookups and `"web"` ($5/1k) for harder queries (`max_tokens_per_page` is price-neutral). Never invent `search_type` if omitted, or confuse it with `perplexity_ask`'s `fast` preset.
- **`perplexity_context`:** Reads 1–50 URLs as Markdown or highlights (with `highlights`, include `"highlights"` in `formats`). Default 2-day cache; set `max_age_seconds: 0` for live fetch and `timeout_ms` (`1000–110000`) to bound crawls (`crawl_timeout` on expiry). `not_modified` omits body—reuse prior copy.
- **Context `criteria`:** Scores 1–5 **yes/no (`noul`) questions only** on supplied URLs (no `choice`/`score`; bills Decisions input tokens on `status: ok`).
- For saved copies use Context’s `snapshot_as_of` when available. Report missing copies. Never substitute live pages.

## Provider-side synthesis (`Ask`, `Reason`, `Research`)

- Pick at most one preset per sub-question when permitted: **Ask** (`fast`), **Reason** (`medium`), or **Research** (`high`). Verify primary sources for material claims and name the tool/preset without guessing hidden models.

Docs: [Perplexity MCP](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) · [Fast Search](https://docs.perplexity.ai/docs/search/fast-search) · [Context](https://docs.perplexity.ai/docs/context/quickstart) · [Pricing](https://docs.perplexity.ai/docs/getting-started/pricing)
