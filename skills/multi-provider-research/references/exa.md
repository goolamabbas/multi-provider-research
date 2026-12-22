# Exa

## Search, Decisions, and Fetch

- Describe ideal sources positively (negated keywords can attract matches). For regulatory, filing, clinical, or agency-stat queries on `auto`/`lite`, prefix with `Prefer a specific primary or official answer page.` (omit on local, product, how-to, or specific-page lookups). Default to `web_search_exa` (accepts `objective` and returns structured company/Library cards); use `web_search_advanced_exa` for hard domain/date/category/freshness filters, directed highlights or `decisions`. **Do not pass `objective` on `web_search_advanced_exa`** unless exposed in the live schema.
- For **Dynamic Highlights** request adaptive excerpts in advanced Search with `enableHighlights: true`. Find documents with `query` (relaxed performance guides). Optionally direct `highlightsQuery` towards decisive passages (“leaving and returning during the show”). Inspect the passage. Permission to leave does not establish re-entry. Omit `decisions` for passage selection alone.
- Exa may relax `site:` or quoted phrases when nothing matches. Look for `RESTRICTIONS_RELAXED` if exposed. For mandatory domains use `includeDomains` or `excludeDomains` where available. Verify mandatory hosts, paths and quotations against the source even without a warning.
- Use `startPublishedDate`/`endPublishedDate` for strict windows only (undated pages may drop). Put softer date preferences in the query. `maxAgeHours` controls freshness. Combining `textMaxCharacters` with highlights can double billing. `enableSummary` adds per-result LLM calls. Check actual length against `highlightsMaxCharacters`. Trimming may change scores.
- **`web_search_advanced_exa` access & fallback:** Default keyless and 1-click connections omit `web_search_advanced_exa`; signed-in connections enable billable Agent tools by default. Opt in via `?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa` (keyless; append `&login` for OAuth/$10/mo credits without Agent, or `,agent_tools&login` only if you want Agent). If advanced Search or its `decisions` field is absent, default to permitted retrieval. Never add `decisions` to `web_search_exa`.
- Default to `auto`. Use `lite` only for cached content. It rejects `maxAgeHours`. Check warnings.
- **Exa Library:** Target cards with `includeDomains: ["exa.ai"]`. Look for people (`category:people`), earnings, products, social, transit and local data. For workforce growth verify the metric and both dates on company cards (`category:company`). Prefer live registries for current recruiting counts over weekly trial data.
- **Decisions** (standard Search charge, no Decisions surcharge). Read exact fields directly. In `web_search_advanced_exa`, use `query` to seek evidence for and against one subject’s eligibility. Put shared source and date rules in `decisions.decisionPrompt`. Group requirements likely answered by the same pages. Give each a named entry under `decisions.questions` with `instructions` and `type` (`noul` for yes/no, `choice` with a `criteria` map, `score` with an ordered `criteria` list).
  - Example: search “Riverside Oak Room entrance stairs ramp lift”. Ask “Does the named listing document a step-free route to Oak Room?” Check redirects and room identity. “Stairs only” supports no. Silence leaves access open. Cite the listing separately from actual conditions.
  - Distinguish outcome probability, rating and evidence strength. A support score cannot independently corroborate the answer.
- **Podcasts & Flights:** Use `includeDomains: ["exa.ai/library/podcast"]` (no `podcast` category; keep speaker/date/timestamps). Flights live at `exa.ai/library/flights/...` (keyless `web_search_exa`, refreshable via Fetch; use route/airport phrasing so trackers do not outrank Exa).
- **Fetch (`web_fetch_exa`) & Places:** Default `maxCharacters: 20000`, capped at `40,000` bytes split across `urls`; each `offset` continuation bills separately. For Library Places, request content during Search, not Fetch.
- Filtered searches accept `objective` via REST. Use only fields exposed by the connected tool.

## Historical evidence

- [Snapshot](https://exa.ai/docs/search/snapshot) requires authorised API access unless MCP exposes `snapshotAsOf`. Publication filters cannot recover old versions. Developer and Growth cover the last eight months, Enterprise all stored history. Starter is excluded. Snapshot is unavailable on the EU endpoint.
- Discover sources with `/search` (`auto` or `lite`, `contents.snapshotAsOf`). Check a known URL with `/contents` (top-level `snapshotAsOf`). For date-only cutoffs use midnight UTC. Omit `livecrawl`, `livecrawlTimeout`, `maxAgeHours` and `subpages` entirely.
- If a Markdown URL returns `CONTENT_NOT_CACHED`, try its verified HTML equivalent at the same cutoff if permitted. Report both outcomes. A missing copy leaves the question open.

## Agent, Ultra, and Connect

Treat `agent_run` (including Connect) as billed provider synthesis.

- **Lifecycle:** Retain `runId` and resume after timeouts (timeouts do not cancel work). Use `previousRunId` only for new billable follow-ups (`input.data`, `input.exclusion`).
- **Spend:** Enforce approved ceilings through supported budget controls before dispatch. Prompt wording cannot cap spend (default $20). Reserve ultra for warranted depth. Check `stopReason` even on completion. Budget or time stops mean partial coverage.
- **Connect:** Check available `dataSources`. Consider `fiber` for company discovery, `financial_datasets` for filings or `jinko` for cached flight fares. Other routes include `similarweb` (traffic), `baselayer` (US KYB), `affiliate` (offers), `particle` (podcasts), `polymarket` and `macrobond`. Verify availability and total price with the seller before treating a fare as bookable. Give the agent concrete inclusion criteria and ask for evidence per field. Enabled sources may go unused. Check actual attribution and distinguish estimates from confirmed facts.

Docs: [Exa MCP](https://exa.ai/docs/reference/exa-mcp) · [Highlights](https://exa.ai/docs/search/highlights) · [Best Practices](https://exa.ai/docs/search/best-practices) · [Library](https://exa.ai/library) · [Decisions](https://exa.ai/docs/search/decisions) · [Agent](https://exa.ai/docs/agent/quickstart) · [Connect](https://exa.ai/docs/agent/connect/overview)
