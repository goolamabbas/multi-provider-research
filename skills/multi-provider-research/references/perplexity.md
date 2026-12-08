# Perplexity

Use for fast ranked web search (`perplexity_search`), clean known-URL reading with optional historical snapshots (`perplexity_context`), or permitted provider-generated synthesis (`perplexity_ask`, `perplexity_reason`, `perplexity_research`).

## Retrieval (`Search` and `Context`)

- **`perplexity_search`:** Returns ranked results without an AI-written answer. When exposed, prefer `search_type: "fast"` ($1/1k) for routine lookups and `"web"` ($5/1k) for difficult or ambiguous questions (`max_tokens_per_page` does not change Search API price). Never invent `search_type` if omitted, and do not confuse Search `"fast"` with `perplexity_ask`'s `fast` preset.
- **`perplexity_context`:** Reads supplied URLs as Markdown or query-focused highlights. Default permits cached copies up to 2 days old; set `max_age_seconds: 0` for a live fetch, and use `timeout_ms` (`1000–110000` ms) to bound slow crawls (timed-out URLs return `crawl_timeout`). Omit `criteria` under assistant-only synthesis (input-token scoring charges apply to `status: ok` pages). `not_modified` carries no body—reuse the prior copy. On JS-rendered SPAs, inspect `status: ok` body length for nav shells and fall back to Parallel or Keenable Fetch when available.
- **Historical snapshots:** Use `snapshot_as_of` on Context (and Search where exposed) for archived copies as of a past cutoff date. Snapshots never fetch live; report missing copies rather than substituting current pages. On the direct Agent API, `high`/`xhigh`/`ultra` Code Mode rejects `snapshot_as_of` (`400`); live MCP `perplexity_research` does not expose `snapshot_as_of`.

## Provider-side synthesis (`Ask`, `Reason`, `Research`)

- Choose at most one synthesis mode per sub-question when synthesis is permitted: **Ask** (`fast` preset, quick cited answer), **Reason** (`medium` preset, criteria-based comparison/trade-offs), or **Research** (`high` preset, deep multi-source report).
- Treat output as provider synthesis using Perplexity's own presets, not the current assistant's model. Inspect primary sources for material claims and report the tool/preset used without guessing the underlying model.

Docs: [Perplexity MCP](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) · [Fast Search](https://docs.perplexity.ai/docs/search/fast-search) · [Context](https://docs.perplexity.ai/docs/context/quickstart) · [Pricing](https://docs.perplexity.ai/docs/getting-started/pricing)
