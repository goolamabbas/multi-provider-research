# Parallel

Objective-shaped excerpts (technical, financial, legal, healthcare), PDF/JS fetch, live public registries, consumer datasets (Places/Shopping/Flights/Hotels), standalone `web_decisions`, images, and permitted research/batch jobs. Skip `web_monitor_*` unless authorized.

## Connection surface

- **1-click vs. direct MCP vs. ChatGPT app:** Direct MCP (`https://mcp.parallel.ai/mcp`) exposes keyless `web_search`, `web_fetch`, `web_decisions`, `fast` `image_search`, and `find_verticals`/`search_vertical` (free live registries + `fast` Places); `?login` unlocks `web_research`, `advanced` image/Places, and Shopping/Flights/Hotels. Directory plugins have historically exposed `web_search` and `web_fetch` only—inspect live tools and disclose `https://mcp.parallel.ai/mcp` if registries or `web_decisions` are missing.

## Search, Fetch, and Images

- **`web_search`:** One `objective` + 1–3 keyword `search_queries` (3–6 words; do not repeat the question in both). `site:` on bare domains only, no quotes.
- **`web_fetch`:** Up to 20 URLs/call (clean on PDFs/JS). Keep `full_content` off by default—`full_content: true` is unbounded and can overflow limits.
- **Hard filters:** Put preferences in `objective`; hard domain/date rules need `x-parallel-mcp-config`, not `site:`. Avoid date filters that drop still-valid legal authority.
- **`image_search`:** Short queries + visual `objective`; keep direct image URL and source page (keyless = `fast` only).

## Public registries & consumer datasets (`find_verticals` -> `search_vertical`)

- For live public registries (ClinicalTrials.gov, PubMed, bioRxiv, ChEMBL, CMS Medicare, NPI Registry at `$0`) or GA consumer datasets (**Places** `$1/1k` `fast` keyless / `$5/1k` `advanced`; authed **Shopping** 46 markets, **Flights** itineraries + booking links, and **Hotels** at `$5/1k`), call `find_verticals`, check ID, input schema, output type, and price, then call `search_vertical` (prefer Exa `category:company` over `companies.search` for tracked YoY headcount growth). Refine if input schema is omitted; treat analytical datasets as synthesis.
- **`places.search`:** Weekly hours, `open_now`, rating tier, and distance (no review text—verify critical hours on the venue's site).

## Research, Batch, and Decisions

- **`web_decisions`:** Standalone judgment over live web evidence (early release; schema may change; up to 100 `noul` (yes/no), `choice`, or `score` answers + citations)—not summaries or exact extraction.
- **`web_research`:** Same-call provider synthesis (auth required). Pass `previous_response_id` for follow-ups (not polling; unavailable under ZDR).
- **Task / Deep Research / Task Group / FindAll:** Async via Task MCP, API, or CLI (`FindAll` = entity discovery; `Task Group` = row enrichment). Pilot small; stop without polling if a progress URL says so.
- **Data connectors:** Index Partners run automatically—never pass in `data_sources`. Verify citations for explicit `data_sources`.

Docs: [Parallel MCP](https://docs.parallel.ai/integrations/mcp/quickstart) · [Data Connectors](https://docs.parallel.ai/resources/data-connectors) · [FindAll](https://docs.parallel.ai/findall-api/findall-quickstart) · [Pricing](https://docs.parallel.ai/getting-started/pricing)
