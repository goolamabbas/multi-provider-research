# Perplexity

Fast ranked search (`perplexity_search`), known-URL reading with snapshots and yes/no scoring (`perplexity_context`), and permitted synthesis (`perplexity_ask`/`reason`/`research`).

## Retrieval (`Search` and `Context`)

- **`perplexity_search`:** Ranked results only. Prefer `search_type: "fast"` ($1/1k) for routine lookups and `"web"` ($5/1k) for harder questions (`max_tokens_per_page` does not change price). Never invent `search_type` if omitted; do not confuse it with `perplexity_ask`'s `fast` preset.
- **`perplexity_context`:** Reads 1–50 known URLs as Markdown or highlights (if passing `highlights`, include `"highlights"` in `formats`). Default cache is 2 days; set `max_age_seconds: 0` for live fetch and `timeout_ms` (`1000–110000`) to bound crawls (`crawl_timeout` on expiry). `not_modified` carries no body—reuse the prior copy.
- **Context `criteria`:** Scores 1–5 **yes/no (`noul`) questions only** over supplied URLs (no `choice`/`score`; bills Decisions input tokens on `status: ok` pages).
- **Historical snapshots:** `snapshot_as_of` returns archived copies as of a past RFC 3339 timestamp (never live; report missing copies rather than substituting current pages). Direct Agent API `high`/`xhigh`/`ultra` Code Mode rejects `snapshot_as_of` (`400`); MCP `perplexity_research` omits it.

## Provider-side synthesis (`Ask`, `Reason`, `Research`)

- Pick at most one preset per sub-question when permitted: **Ask** (`fast`), **Reason** (`medium`), or **Research** (`high`). Inspect primary sources for material claims and report the tool/preset without guessing hidden models.

Docs: [Perplexity MCP](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) · [Fast Search](https://docs.perplexity.ai/docs/search/fast-search) · [Context](https://docs.perplexity.ai/docs/context/quickstart) · [Pricing](https://docs.perplexity.ai/docs/getting-started/pricing)
