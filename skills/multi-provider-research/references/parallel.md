# Parallel

Use for objective-shaped primary web excerpts (technical, financial, legal, healthcare), clean PDF/JS page extraction, specialized dataset lookups, image search, or permitted research and batch enrichment. Skip all `web_monitor_*` tools during ordinary research (monitors create recurring billable runs).

## Connection surface

- **Directory connector vs. direct hosted MCP vs. ChatGPT app:** The 1-click directory connector currently exposes `web_search` and `web_fetch` only. Direct hosted MCP (`https://mcp.parallel.ai/mcp`) exposes `web_search`, `web_fetch`, `web_decisions`, `fast`-only `image_search`, and `find_verticals`/`search_vertical` (free public registries plus `fast`-only **Places**) with no account; signing in unlocks `web_research`, full-mode `image_search`/Places, and **Shopping**, **Flights**, and **Hotels** verticals. The ChatGPT app may expose flight/product tools without public registries. Always inspect the live tool list.

## Search, Fetch, and Images

- **`web_search`:** Supply one self-contained goal `objective` plus 1–3 short keyword `search_queries` (3–6 words each; never pass the raw question as both). Use `site:` only on bare domains, without quoted phrases.
- **`web_fetch`:** Reads up to 20 URLs per call (handles PDFs and JS-heavy pages cleanly). Leave `full_content` off by default—`full_content: true` has **no size limit** and returns the entire page for every URL in the call, risking client tool-output overflow.
- **Domain/date enforcement:** Preferences belong in `objective`. Hard domain rules require a supported source-policy override (`x-parallel-mcp-config`), not just `site:`. Avoid date filters that drop still-valid legal authority.
- **`image_search`:** Give short keyword queries and a visual `objective`; keep direct image URL and source page. No-account calls run `fast` mode only.

## Specialized verticals (`find_verticals` -> `search_vertical`)

- For exact registry or consumer records (free public registries: ClinicalTrials.gov, PubMed, bioRxiv, ChEMBL, CMS Medicare, NPI Registry; free `fast`-only **Places**; authenticated **Shopping**, **Flights**, **Hotels**), call `find_verticals`, inspect the returned ID, input schema, output type, and price, then call `search_vertical`. Refine discovery if a candidate omits its input schema; classify analytical verticals under synthesis restrictions.
- **`places.search`:** Returns venue name, hours, rating, and distance (no customer reviews—verify day-of-week hours on the venue's official site for time-critical plans).

## Research, Task, FindAll, and Decisions

- **`web_research`:** Same-call provider-side synthesis (requires authentication). Retain the response ID; pass `previous_response_id` for follow-ups (not polling; unavailable under ZDR).
- **Task / Deep Research / Task Group / FindAll:** Asynchronous batch/deep workflows via Task MCP, API, or CLI (`FindAll` for criteria-based entity discovery; `Task Group` for structured row enrichment). Test a small batch first; if a tool returns a progress URL and says to stop, report pending status without polling.
- **Data connectors:** Index Partners run automatically—never pass them in `data_sources`. Free/paid connectors use `data_sources` on supporting interfaces; verify actual citations.
- **`web_decisions`:** Use for **judgment over evidence** (classify, score, or threshold-filter candidates with typed probabilities)—not open-ended summaries or exact factual extraction. Exclude under strict assistant-only synthesis.

Docs: [Parallel MCP](https://docs.parallel.ai/integrations/mcp/quickstart) · [Data Connectors](https://docs.parallel.ai/resources/data-connectors) · [FindAll](https://docs.parallel.ai/findall-api/findall-quickstart) · [Pricing](https://docs.parallel.ai/getting-started/pricing)
