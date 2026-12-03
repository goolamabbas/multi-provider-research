# Exa

Use for semantic web discovery—especially primary engineering write-ups, technical forums/notes, audits, and conference/podcast transcripts—structured company/people/paper/podcast records in Exa Library, or permitted Exa Agent and Connect workflows.

## Search and Fetch

- Write a descriptive query naming the ideal source type, entity, and qualifying details rather than terse keywords. Use regular Search by default; use Advanced Search only when explicit domain, date, category, or freshness controls matter.
- **Auto vs. Lite:** `auto` is the default. Choose `lite` only when cost/latency matter and cached content suffices—Lite never fetches live and rejects freshness (`maxAgeHours`) and subpage parameters. Prefer `lite` over legacy `fast` / `instant`.
- Ignore deprecated `startCrawlDate`, `endCrawlDate`, and `github` category even if still exposed; inspect returned `warnings` for ignored or relaxed filters.
- **Built-in Data Index (ordinary Search, no Connect needed):** Covers companies (`category:company`), people (`category:people`), financial filings/earnings calls, research papers/patents/clinical trials/FDA, legal/OFAC/government contracts, code/package registries, cybersecurity (CVE/GHSA), news, transcripts, and live flight schedules/status. Keyless MCP search exposes `query`, `numResults`, and `objective` (still returning structured company records); explicit `category`, domain, or date filters require signing in (`?login` or API key). Library fields are not equivalent to a named Connect partner's data; check dates and provenance.
- **Podcast transcripts:** Ordinary Search/Fetch can retrieve indexed Library transcripts (`includeDomains: ["exa.ai/library/podcast"]` where supported; do not invent a `podcast` category). Library coverage is strongest on recent episodes, so a miss is not proof an episode doesn't exist. Preserve speaker, date, and timestamps.
- **Flights (ordinary Search, no Connect needed):** Built-in flight data covers schedules, airport boards, nonstop/connecting routes (up to 2 stops), and live status/gates/delays at `exa.ai/library/flights/...` (template-rendered from Exa's flight graph, refreshable via Fetch on the same URL; works on keyless `web_search_exa`). Bare flight-number status queries can still rank third-party trackers ahead of Exa's URL, so use route/airport phrasing or fetch the returned `exa.ai/library/flights/...` URL directly. Reserve paid `agent_run` + Connect `jinko` for real-time bookable airfare offers, hotel rooms/rates, and trip shopping.
- **Places quirk:** Request content during Search where supported—Exa documents that later Fetch on Places records is unreliable.
- Reuse sufficient Search highlights; call Fetch only for known URLs or missing context. On JS-rendered SPAs, Fetch can succeed with only a short navigation shell—inspect returned body length and fall back to Parallel or Keenable Fetch when available.
- **Direct-API gated features (not default MCP):** Exa Snapshot (`snapshotAsOf`) requires paid Developer (rolling 5-month window, 100-request cap) or Enterprise—Starter returns `403`. Dynamic Highlights (`highlights: { dynamic: true }`) is a direct-API beta requiring `Exa-Beta: dynamic-highlights-2026-08-28`. Do not pass either on MCP unless the live schema exposes it.

## Agent, Ultra, and Connect

Treat `agent_run` (including Connect) as provider-side synthesis and usage-based billing.

- **Lifecycle:** Retain `runId` and resume active runs after timeouts; timeouts do not cancel provider work. Use `previousRunId` only to start a new billable follow-up from a completed run, with `input.data` for rows to enrich and `input.exclusion` for entities already found.
- **Ultra effort:** Reserve `effort: "ultra"` for comprehensive list-building or hard multi-source research where completeness outweighs latency and cost. Inspect whether the live schema exposes budget/stop controls before starting—a dollar limit in prompt text is not an enforced cap (default Ultra cap is $20). Check `stopReason` separately from `status: completed` (`budget_reached` / `time_limit_reached` means partial coverage).
- **Connect partners (inspect live `dataSources` enum before calling):**
  - `fiber` (B2B firmographics/people), `similarweb` (web traffic/competitors), `financial_datasets` (US public-company financials/SEC), `baselayer` (US business verification/KYB), `particle` (podcast analytics/sentiment), `polymarket` (prediction-market odds/history; $0 partner fee), `macrobond` (global macroeconomic time series; $0 partner fee), `affiliate` (product/merchant offers), `jinko` (real-time bookable airfare offers, hotel rooms/rates, and trip shopping).
  - Verify completed output for actual partner contribution and provenance; never fill missing partner fields with generic web guesses.

Docs: [Exa MCP](https://exa.ai/docs/reference/exa-mcp) · [Data Index](https://exa.ai/docs/search/data/overview) · [Search](https://exa.ai/docs/search/quickstart) · [Library](https://exa.ai/library) · [Agent](https://exa.ai/docs/agent/quickstart) · [Connect](https://exa.ai/docs/agent/connect/overview) · [Flights](https://exa.ai/blog/flights)
