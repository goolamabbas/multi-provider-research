# Exa

## Search, Decisions, and Fetch

- Describe ideal sources positively. For regulatory, filing, clinical or agency statistics on `auto`/`lite`, prefix with `Prefer a specific primary or official answer page.` Default to `web_search_exa` for objectives and cards. Use `web_search_advanced_exa` for hard filters, directed highlights or Decisions. Pass `objective` only where exposed.
- **Dynamic Highlights:** Enable `enableHighlights` in advanced Search. Use `query` for documents and `highlightsQuery` for decisive passages. Verify wording (leaving may not allow re-entry). Omit Decisions for passage selection.
- Exa may relax `site:` or quotes (`RESTRICTIONS_RELAXED`). Use domain filters for hard constraints. Always verify hosts, paths and quotations.
- Use `startPublishedDate`/`endPublishedDate` for strict windows only (undated pages may drop). Put softer date preferences in the query. `maxAgeHours` controls freshness. Combining `textMaxCharacters` with highlights can double billing. `enableSummary` adds per-result LLM calls. Check actual length against `highlightsMaxCharacters`. Trimming may change scores.
- If advanced Search or its `decisions` field is missing, use permitted retrieval. Never add `decisions` to `web_search_exa`.
- Default to `auto`. Use `lite` only for cached content. It rejects `maxAgeHours`. Check warnings.
- **Exa Library:** Target cards with `includeDomains: ["exa.ai"]`. Look for people (`category:people`), earnings, products, social, transit and local data. For workforce growth verify the metric and both dates on company cards (`category:company`). Prefer live registries for current recruiting counts over weekly trial data.
- **Decisions** (standard Search charge, no Decisions surcharge). Read exact fields directly. In `web_search_advanced_exa`, use `query` to seek evidence for and against one subject’s eligibility. Put shared source and date rules in `decisions.decisionPrompt`. Group requirements likely answered by the same pages. Give each a named entry under `decisions.questions` with `instructions` and `type` (`noul` for yes/no, `choice` with a `criteria` map, `score` with an ordered `criteria` list).
  - Check redirects and room identity. “Stairs only” rules out step-free access. Silence leaves it open. Distinguish listings from actual conditions.
  - Distinguish outcome probability, rating and evidence strength. A support score cannot independently corroborate the answer.
- **Podcasts & Flights:** Use `includeDomains: ["exa.ai/library/podcast"]` (no `podcast` category; keep speaker/date/timestamps). Flights live at `exa.ai/library/flights/...` (keyless `web_search_exa`, refreshable via Fetch; use route/airport phrasing so trackers do not outrank Exa).
- **Fetch (`web_fetch_exa`) & Places:** Default `maxCharacters: 20000`, capped at `40,000` bytes split across `urls`; each `offset` continuation bills separately. For Library Places, request content during Search, not Fetch.

## Historical evidence

- [Snapshot](https://exa.ai/docs/search/snapshot) can find stored pages or read known URLs. Check each tool separately for Snapshot support (such as `snapshotAsOf`). Publication filters cannot recover earlier wording.
- If unavailable, report the gap. Where permitted, use a historical index for discovery or saved copies for known URLs.
- If a Markdown URL returns `CONTENT_NOT_CACHED`, try its verified HTML equivalent at the same cutoff if permitted. Report both outcomes. A missing copy leaves the question open.

## Agent, Ultra, and Connect

Treat `agent_run` (including Connect) as billed provider synthesis.

- **Lifecycle:** Retain `runId` and resume after timeouts (timeouts do not cancel work). Use `previousRunId` only for new billable follow-ups (`input.data`, `input.exclusion`).
- **Spend:** Enforce approved ceilings through supported budget controls before dispatch. Prompt wording cannot cap spend (default $20). Reserve ultra for warranted depth. Check `stopReason` even on completion. Budget or time stops mean partial coverage.
- **Connect:** Check available `dataSources`. Consider `fiber` for company discovery, `financial_datasets` for filings or `jinko` for cached flight fares. Other routes include `similarweb` (traffic), `baselayer` (US KYB), `affiliate` (offers), `particle` (podcasts), `polymarket` and `macrobond`. Verify availability and total price with the seller before treating a fare as bookable. Give the agent concrete inclusion criteria and ask for evidence per field. Enabled sources may go unused. Check actual attribution and distinguish estimates from confirmed facts.

Docs: [Exa MCP](https://exa.ai/docs/reference/exa-mcp) · [Highlights](https://exa.ai/docs/search/highlights) · [Best Practices](https://exa.ai/docs/search/best-practices) · [Library](https://exa.ai/library) · [Decisions](https://exa.ai/docs/search/decisions) · [Agent](https://exa.ai/docs/agent/quickstart) · [Connect](https://exa.ai/docs/agent/connect/overview)
