# Exa

Semantic web discovery, structured Exa Library records, Search-integrated Decisions, and permitted Agent/Connect runs.

## Search, Decisions, and Fetch

- Write descriptive queries naming the ideal source and entity rather than terse keywords. Default to `web_search_exa` (still returns structured company records); use `web_search_advanced_exa` for explicit domain, date, category, freshness, or `decisions` controls.
- **`web_search_advanced_exa` access & fallback:** Not enabled by default on bare `mcp.exa.ai/mcp` or 1-click directory connectors (even when signed in)—requires opt-in `?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa` (works keyless, or add `,agent_tools&login` for OAuth + Agent). Never pass `decisions` on `web_search_exa`; if absent, pivot to Parallel `web_decisions` (if permitted) or disclose the opt-in URL.
- **Auto vs. Lite:** Default `auto`; use `lite` (over legacy `fast`/`instant`) only when cached content suffices (`lite` never fetches live and rejects `maxAgeHours`/`subpages`). Ignore deprecated `startCrawlDate`/`endCrawlDate`/`github`; check `warnings`.
- **Data Index (ordinary Search):** Built-in company (`category:company`), people (`category:people`), filings, papers, trials, legal, code, CVE, news, transcripts, and flights. Library fields are not equivalent to a named Connect partner—verify dates and provenance.
- **Exa Decisions (`web_search_advanced_exa` `decisions`):** For **judgment over evidence** (classify, shortlist-screen, or gate follow-ups)—not summaries or exact extraction. Answers 1–100 `noul`/`choice`/`score` questions from top results (`<= 20`, `<= numResults`) at `$0` extra Search fee. Cap `highlightsMaxCharacters` (`200–300`); treat `0.30–0.85` probabilities and `refusal` as unsettled and inspect sources.
- **Podcasts & Flights (ordinary Search):** Use `includeDomains: ["exa.ai/library/podcast"]` where supported (never invent a `podcast` category; preserve speaker/date/timestamps). Flights live at `exa.ai/library/flights/...` (keyless `web_search_exa`, refreshable via Fetch; use route/airport phrasing so trackers do not outrank Exa; reserve `agent_run` + `jinko` for bookable offers).
- **Fetch (`web_fetch_exa`) & Places:** Default `maxCharacters: 20000`, capped at `40,000` bytes split evenly across `urls`; each `offset` continuation bills as a new request. For Library Places, request content during Search rather than Fetch.
- **Direct-API only (not default MCP):** Exa Snapshot (`snapshotAsOf`, paid Developer/Enterprise; Starter returns `403`) and Dynamic Highlights (`Exa-Beta`). Never pass unless in live schema.

## Agent, Ultra, and Connect

Treat `agent_run` (including Connect) as provider synthesis with usage billing.

- **Lifecycle:** Retain `runId` and resume after timeouts (timeouts do not cancel work). Use `previousRunId` only for new billable follow-ups from completed runs (`input.data`, `input.exclusion`).
- **Ultra effort:** Reserve `effort: "ultra"` for comprehensive lists or hard multi-source work. Check live schema budget/stop controls (prompt text is not a cap; default $20) and `stopReason` separately from `status: completed` (`budget_reached`/`time_limit_reached` = partial).
- **Connect partners (check live `dataSources`):** `fiber` (B2B), `similarweb` (traffic), `financial_datasets` (US SEC), `baselayer` (US KYB), `particle` (podcasts), `polymarket` (odds, $0 fee), `macrobond` (macro, $0 fee), `affiliate` (offers), `jinko` (bookable flights/hotels). Verify partner provenance; never backfill with web guesses.

Docs: [Exa MCP](https://exa.ai/docs/reference/exa-mcp) · [Decisions](https://exa.ai/docs/search/decisions) · [Data Index](https://exa.ai/docs/search/data/overview) · [Agent](https://exa.ai/docs/agent/quickstart) · [Connect](https://exa.ai/docs/agent/connect/overview) · [Flights](https://exa.ai/blog/flights)
