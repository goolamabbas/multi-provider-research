# Perplexity

Fast ranked search (`perplexity_search`), known-URL reading with snapshots and yes/no scoring (`perplexity_context`), and permitted synthesis (`perplexity_ask`/`reason`/`research`).

## Retrieval (`Search` and `Context`)

- **`perplexity_search`:** Ranked results only. Prefer `search_type: "fast"` ($1/1k) for routine lookups and `"web"` ($5/1k) for harder queries (`max_tokens_per_page` is price-neutral). Never invent `search_type` if omitted, or confuse it with `perplexity_ask`'s `fast` preset.
- **`perplexity_context`:** Reads 1–50 URLs as Markdown or highlights (with `highlights`, include `"highlights"` in `formats`). Default 2-day cache; set `max_age_seconds: 0` for live fetch and `timeout_ms` (`1000–110000`) to bound crawls (`crawl_timeout` on expiry). `not_modified` omits body—reuse prior copy.
- **Context `criteria`:** Scores 1–5 **yes/no (`noul`) questions only** on supplied URLs (no `choice`/`score`; bills Decisions input tokens on `status: ok`).
- **Historical snapshots:** `snapshot_as_of` returns archived copies at a past RFC 3339 timestamp (never live; report missing copies rather than substituting current pages). Direct Agent API `high`/`xhigh`/`ultra` Code Mode rejects `snapshot_as_of` (`400`); MCP `perplexity_research` omits it.

## Provider-side synthesis (`Ask`, `Reason`, `Research`)

- Pick at most one preset per sub-question when permitted: **Ask** (`fast`), **Reason** (`medium`), or **Research** (`high`). Verify primary sources for material claims and name the tool/preset without guessing hidden models.

Docs: [Perplexity MCP](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) · [Fast Search](https://docs.perplexity.ai/docs/search/fast-search) · [Context](https://docs.perplexity.ai/docs/context/quickstart) · [Pricing](https://docs.perplexity.ai/docs/getting-started/pricing)
