# Exa

## Search, Decisions, and Fetch

- Start with `web_search_exa` for relevant passages. It already returns highlights. Describe the desired page in `query` and the goal in `objective`. Optionally set `numResults`.
- Use `web_search_advanced_exa` for custom highlights, filters, Snapshot or Decisions. For custom highlights set `enableHighlights`, then `highlightsQuery` for a separate focus or `highlightsMaxCharacters` for length. Check context.
- Exa may relax `site:` or quotes (`RESTRICTIONS_RELAXED`). Domain filters narrow results but cannot guarantee redirect safety. Verify hosts, paths and quotations.
- Use `startPublishedDate`/`endPublishedDate` for strict windows only (undated pages may drop). Put softer date preferences in the query. `maxAgeHours` controls freshness. Check costs before combining text and highlights. `enableSummary` adds per-result LLM calls. Check actual length against `highlightsMaxCharacters`. Trimming may change scores.
- Without advanced `decisions`, use permitted retrieval.
- On Advanced Search default to `auto`. Check live inputs for Deep Search or structured output. Agent is a separate operation. Consider `lite` for suitable cached results. It rejects `maxAgeHours`.
- **Exa Library:** On Advanced Search target cards with `includeDomains: ["exa.ai"]`. Look for people (`category:people`), earnings, products, social, transit and local data. Verify growth metrics at both dates. Prefer live registries for recruiting counts.
- For authorised `decisions`, group questions sharing evidence and verify citations and counterevidence.
- **Podcasts:** Keep episode discovery open across publishers. Restrict to Exa Library only for targeted searches. Consider Particle for buried passages when authorised. Check speaker and timestamp against publisher transcripts or audio.
- **Flights:** Use route and airport names. Verify cached fares with the seller.
- **Fetch (`web_fetch_exa`) & Places:** MCP text can omit link targets and silently end early. Verify exact destinations and complete counts against publisher records. Default `maxCharacters: 20000`, capped at `40,000` bytes split across `urls`; each `offset` continuation bills separately. For Library Places, request content during Search, not Fetch.

## Historical evidence

- For [Snapshot](https://exa.ai/docs/search/snapshot), check Search and Fetch independently. When Advanced Search exposes `snapshotAsOf`, use `auto` or `lite` without freshness or publication filters. A date means midnight UTC. Request enough page text to check wording. Highlights alone cannot prove absence.
- Dated Search can cover missing Fetch cutoffs. Verify URL, coverage and version.
- If a Markdown URL returns `CONTENT_NOT_CACHED`, try its verified HTML equivalent at the same cutoff if permitted. Report both outcomes. A missing copy leaves the question open.

## Agent, Ultra, and Connect

Treat `agent_run` (including Connect) as paid provider synthesis.

- **Lifecycle:** Save `runId`. Timeouts do not cancel work. A single free status check exhausts a one-request limit. Use `previousRunId` only for new billable follow-ups (`input.data`, `input.exclusion`).
- **Spend:** Check effort, fixed price or metered cap, minimum and time controls. Skip modes without enforceable limits. Prompts and soft timeouts cannot enforce ceilings. Check `stopReason` for partial coverage.
- **Connect:** When a partner is required, enable it in `dataSources` and explicitly ask Agent to consult it. Check usage and verify sources per field. Flag unmet requirements. Enabling a partner guarantees neither use nor full coverage. A funding stage establishes neither date nor amount. Connect’s `fiber` is company-only. Reassess if a listing operation appears. For vacancies use permitted employer postings or job boards. If restricted to Fiber, explain the gap. Verify `financial_datasets` figures against filings, including period, currency and scale.

Docs: [Exa MCP](https://exa.ai/docs/reference/exa-mcp) · [Highlights](https://exa.ai/docs/search/highlights) · [Best Practices](https://exa.ai/docs/search/best-practices) · [Library](https://exa.ai/library) · [Decisions](https://exa.ai/docs/search/decisions) · [Agent](https://exa.ai/docs/agent/quickstart) · [Connect](https://exa.ai/docs/agent/connect/overview)
