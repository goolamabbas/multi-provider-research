# Perplexity

## Search and historical evidence

[API documentation](https://docs.perplexity.ai/docs/search/overview) cannot establish MCP support.

- Check inputs independently. For string-only `query`, focus one search and revisit uncovered targets. Where arrays are exposed, up to five queries share a result limit.
- Verify role and affiliation. Never assume a people mode.
- **[Time Machine](https://docs.perplexity.ai/docs/search/time-machine):** Historical discovery requires a Search cutoff. Use `snapshot_as_of` with a time zone, without date or recency filters. Context alone reads known URLs. Check separate total allowances for each API before repeated comparisons. A 429 may signal exhaustion.

## Retrieval (`Search` and `Context`)

- **`perplexity_search`:** Ranked sources. Try Fast for routine facts, narrowing by domain before Web. Verify `search_type` is exposed. Ask’s fast preset generates an answer.
- **`perplexity_context`:** Use `urls` even for one page. For targeted passages send `{"urls":["…"],"formats":["highlights"],"highlights":{"query":"…"}}`. For live reads use `max_age_seconds: 0`.
- **Revalidation:** One URL, `max_age_seconds: 0`, `if_modified_since` set to prior `last_modified` (HTTP IMF-fixdate). On `not_modified`, reuse prior content only if retained and sufficient for this question. The response itself supplies no page text. Both `ok` and `not_modified` can bill per URL.
- **Context `criteria`:** Optional, billable yes/no scoring of supplied pages. This does not provide the standalone Decisions API. Omit for source-only reads.
- For historical Context use `snapshot_as_of` (RFC3339 with zone) without `max_age_seconds`, `cache_only` or `if_modified_since`. Report missing copies.

## Provider-side synthesis (`Ask`, `Reason`, `Research`)

- Pick at most one preset per sub-question when permitted: **Ask** (`fast`) for quick answers, **Reason** (`medium`) for interacting constraints, **Research** (`high`) for broader investigation. Verify primary sources for material claims and name the tool/preset without guessing hidden models.
- Ask, Reason and Research share Agent API rate limits. Coordinate requests against the applicable shared allowance.

Docs: [Perplexity MCP](https://docs.perplexity.ai/docs/getting-started/integrations/mcp-server) · [Fast Search](https://docs.perplexity.ai/docs/search/fast-search) · [Context](https://docs.perplexity.ai/docs/context/quickstart) · [Pricing](https://docs.perplexity.ai/docs/getting-started/pricing)
