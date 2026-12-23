# Exa

## Search, Decisions, and Fetch

- Describe the primary page you need. Use `web_search_exa` for ordinary objectives. Check `web_search_advanced_exa` for Snapshot, domain filters (including Library), directed highlights or Decisions.
- **Dynamic Highlights:** Use `query` to find documents. Set `enableHighlights` and direct passage selection with `highlightsQuery`. Check wording in context. No Decisions needed.
- Exa may relax `site:` or quotes (`RESTRICTIONS_RELAXED`). Domain filters narrow results but cannot guarantee redirect safety. Verify hosts, paths and quotations.
- Use `startPublishedDate`/`endPublishedDate` for strict windows only (undated pages may drop). Put softer date preferences in the query. `maxAgeHours` controls freshness. Check costs before combining text and highlights. `enableSummary` adds per-result LLM calls. Check actual length against `highlightsMaxCharacters`. Trimming may change scores.
- If advanced Search or its `decisions` field is missing, use permitted retrieval. Never add `decisions` to `web_search_exa`.
- Default to `auto`. Consider `lite` for suitable cached results. It rejects `maxAgeHours`.
- **Exa Library:** Target cards with `includeDomains: ["exa.ai"]`. Look for people (`category:people`), earnings, products, social, transit and local data. Verify growth metrics at both dates. Prefer live registries for recruiting counts.
- **Optional search judgments:** Advanced Search can answer named questions over retrieved evidence. Use `decisions` only if permitted. Group questions sharing evidence, check citations and look for contrary evidence.
- **Podcasts & Flights:** Use `includeDomains: ["exa.ai/library/podcast"]` for transcripts. Check speaker and timestamp. For flights use route and airport names. Verify cached fares with the seller.
- **Fetch (`web_fetch_exa`) & Places:** Default `maxCharacters: 20000`, capped at `40,000` bytes split across `urls`; each `offset` continuation bills separately. For Library Places, request content during Search, not Fetch.

## Historical evidence

- For [Snapshot](https://exa.ai/docs/search/snapshot), check Search and Fetch independently. When Advanced Search exposes `snapshotAsOf`, use `auto` or `lite` without freshness or publication filters. A date means midnight UTC. Request enough page text to check wording. Highlights alone cannot prove absence.
- A dated search can return the needed page even when Fetch lacks a cutoff. Verify the URL, coverage and version. Publication dates cannot recover earlier wording.
- If a Markdown URL returns `CONTENT_NOT_CACHED`, try its verified HTML equivalent at the same cutoff if permitted. Report both outcomes. A missing copy leaves the question open.

## Agent, Ultra, and Connect

Treat `agent_run` (including Connect) as paid provider synthesis.

- **Lifecycle:** Save `runId`. Timeouts do not cancel work. A single free status check exhausts a one-request limit. Use `previousRunId` only for new billable follow-ups (`input.data`, `input.exclusion`).
- **Spend:** Check the exposed effort, fixed price or metered cap, minimum and time controls. A prompt cannot enforce a limit. Skip modes that cannot respect the approved ceiling. A soft timeout is not a hard stop. Check `stopReason` for partial coverage.
- **Connect:** Request required partners via `dataSources`. Enabling a partner neither ensures use nor exposes its full catalogue. Check fees and partner records field by field. A funding stage establishes neither date nor amount. A `fiber` company match does not verify a vacancy. Check the employer’s posting. Verify `financial_datasets` figures against filings, including period, currency and scale.

Docs: [Exa MCP](https://exa.ai/docs/reference/exa-mcp) · [Highlights](https://exa.ai/docs/search/highlights) · [Best Practices](https://exa.ai/docs/search/best-practices) · [Library](https://exa.ai/library) · [Decisions](https://exa.ai/docs/search/decisions) · [Agent](https://exa.ai/docs/agent/quickstart) · [Connect](https://exa.ai/docs/agent/connect/overview)
