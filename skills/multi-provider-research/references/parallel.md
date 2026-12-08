# Parallel

Objective-shaped web excerpts (technical, financial, legal, healthcare), clean PDF/JS extraction, live public registries, standalone `web_decisions`, images, and permitted research/batch jobs. Skip `web_monitor_*` tools unless authorized.

## Connection surface

- **1-click directory vs. direct MCP vs. ChatGPT app:** The 1-click directory connector exposes `web_search` and `web_fetch` only (no registries or `web_decisions`). Direct hosted MCP (`https://mcp.parallel.ai/mcp`) adds keyless `web_decisions`, `fast` `image_search`, and `find_verticals`/`search_vertical` (free public registries + `fast` Places); `?login` unlocks `web_research`, full-mode image/Places, and Shopping/Flights/Hotels. ChatGPT app may omit registries. Inspect live tools; if `web_decisions` is missing, tell the user to add `https://mcp.parallel.ai/mcp`.

## Search, Fetch, and Images

- **`web_search`:** Pass one goal `objective` plus 1–3 keyword `search_queries` (3–6 words; never duplicate the raw question in both). Use `site:` on bare domains only, no quoted phrases.
- **`web_fetch`:** Up to 20 URLs/call (clean on PDFs and JS sites). Leave `full_content` off by default—`full_content: true` is unbounded and can overflow client limits.
- **Hard filters:** Put preferences in `objective`; hard domain/date rules require `x-parallel-mcp-config`, not `site:`. Avoid date filters that drop still-valid legal authority.
- **`image_search`:** Short queries + visual `objective`; preserve direct image URL and source page (keyless = `fast` only).

## Public registries & consumer datasets (`find_verticals` -> `search_vertical`)

- For ClinicalTrials.gov, PubMed, bioRxiv, ChEMBL, CMS Medicare, NPI Registry, `fast` **Places**, or authenticated **Shopping/Flights/Hotels**, call `find_verticals`, check ID, input schema, output type, and price, then call `search_vertical`. Refine if input schema is omitted; treat analytical datasets as synthesis.
- **`places.search`:** Returns name, hours, rating, and distance (no review text—confirm time-critical hours on the venue's site).

## Research, Batch, and Decisions

- **`web_decisions`:** Standalone judgment over live web evidence (early release; schema may change; up to 100 typed `noul` (yes/no), `choice`, or `score` answers + citations)—not summaries or exact extraction.
- **`web_research`:** Same-call provider synthesis (auth required). Pass `previous_response_id` for follow-ups (not polling; unavailable under ZDR).
- **Task / Deep Research / Task Group / FindAll:** Async workflows via Task MCP, API, or CLI (`FindAll` = entity discovery; `Task Group` = row enrichment). Pilot a small batch; stop without polling if a progress URL instructs you to.
- **Data connectors:** Index Partners run automatically—never pass in `data_sources`. Verify actual citations for explicit `data_sources`.

Docs: [Parallel MCP](https://docs.parallel.ai/integrations/mcp/quickstart) · [Data Connectors](https://docs.parallel.ai/resources/data-connectors) · [FindAll](https://docs.parallel.ai/findall-api/findall-quickstart) · [Pricing](https://docs.parallel.ai/getting-started/pricing)
