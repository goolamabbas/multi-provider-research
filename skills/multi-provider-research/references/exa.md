# Exa

Semantic discovery, Exa Library records, Search-integrated Decisions, and permitted Agent/Connect runs.

## Search, Decisions, and Fetch

- Write descriptive queries naming the ideal source/entity. Default to `web_search_exa` (returns structured company records); use `web_search_advanced_exa` for domain, date, category, freshness, or `decisions`.
- **`web_search_advanced_exa` access & fallback:** Keyless and 1-click connections omit `web_search_advanced_exa`; signed-in connections enable billable Agent tools by default. Opt in via `?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa` (keyless; append `&login` for OAuth/$10/mo credits without Agent, or `,agent_tools&login` only if you want Agent). Never pass `decisions` on `web_search_exa`; if absent, pivot to Parallel `web_decisions` (if permitted) or disclose the opt-in URL.
- **Auto vs. Lite:** Default `auto`; use `lite` (over legacy `fast`/`instant`) only when cached content suffices (`lite` never fetches live and rejects `maxAgeHours`/`subpages`). Ignore deprecated `startCrawlDate`/`endCrawlDate`/`github`; check `warnings`.
- **Data Index (ordinary Search):** Built-in `category:company`, `category:people`, filings, papers, trials, legal, code, CVE, news, transcripts, and flights. Library fields differ from Connect partners—verify dates and provenance.
- **Exa Decisions (`web_search_advanced_exa` `decisions`):** Judgment over evidence (classify, shortlist-screen, gate follow-ups)—not summaries or exact extraction. Answers 1–100 `noul` (yes/no), `choice`, or `score` questions from top results (`<= 20`, `<= numResults`) at `$0` extra Search fee. Cap `highlightsMaxCharacters` (`200–300`) for compact context.
- **Podcasts & Flights:** Use `includeDomains: ["exa.ai/library/podcast"]` (no `podcast` category; keep speaker/date/timestamps). Flights live at `exa.ai/library/flights/...` (keyless `web_search_exa`, refreshable via Fetch; use route/airport phrasing so trackers do not outrank Exa; reserve `agent_run` + `jinko` for bookable offers).
- **Fetch (`web_fetch_exa`) & Places:** Default `maxCharacters: 20000`, capped at `40,000` bytes split across `urls`; each `offset` continuation bills separately. For Library Places, request content during Search, not Fetch.
- **Direct-API only:** Snapshot (`snapshotAsOf`, Developer/Enterprise; Starter returns `403`) and Dynamic Highlights (`Exa-Beta`). Pass only if in live schema.

## Agent, Ultra, and Connect

Treat `agent_run` (including Connect) as billed provider synthesis.

- **Lifecycle:** Retain `runId` and resume after timeouts (timeouts do not cancel work). Use `previousRunId` only for new billable follow-ups (`input.data`, `input.exclusion`).
- **Ultra effort:** Reserve `effort: "ultra"` for comprehensive lists or hard multi-source work. Check budget/stop controls (prompt text is not a cap; default $20) and `stopReason` separately from `status: completed` (`budget_reached`/`time_limit_reached` = partial).
- **Connect partners (check `dataSources`):** `fiber` (B2B), `similarweb` (traffic), `financial_datasets` (US SEC), `baselayer` (US KYB), `particle` (podcasts), `polymarket` (odds, $0), `macrobond` (macro, $0), `affiliate` (offers), `jinko` (bookable flights/hotels). Verify provenance; never backfill with web guesses.

Docs: [Exa MCP](https://exa.ai/docs/reference/exa-mcp) · [Decisions](https://exa.ai/docs/search/decisions) · [Data Index](https://exa.ai/docs/search/data/overview) · [Agent](https://exa.ai/docs/agent/quickstart) · [Connect](https://exa.ai/docs/agent/connect/overview) · [Flights](https://exa.ai/blog/flights)
