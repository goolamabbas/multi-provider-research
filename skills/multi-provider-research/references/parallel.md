# Parallel

Use for objective-shaped primary web excerpts (technical/engineering specs, repos, audits, and financial, legal, or healthcare docs), clean PDF/JS page extraction, specialized vertical lookups, image search, or permitted research and batch enrichment.

## Connection surface

- **Directory connector vs. direct hosted MCP vs. ChatGPT app:** Tool lists differ by connection. The 1-click directory connector (`https://search.parallel.ai/mcp`) exposes only `web_search` and `web_fetch`. Direct hosted MCP (`https://mcp.parallel.ai/mcp`) exposes `web_search`, `web_fetch`, `web_decisions`, `image_search`, `find_verticals`, and `search_vertical` keyless (including free public registries), plus `web_research` when authenticated. The ChatGPT app may expose dedicated flight/product tools without dataset tools. Always inspect the live tool list.

## Search, Fetch, and Images

- **`web_search`:** Supply one self-contained goal-style `objective` plus 1–3 short keyword `search_queries` (3–6 words each; never pass the raw question as both). Use `site:` only on bare domains, without quoted phrases.
- **`web_fetch`:** Reads up to 20 URLs per call, handling PDFs and JS-heavy pages cleanly. Reuse sufficient Search excerpts before fetching; request `full_content` only when excerpts miss needed context.
- **Domain/date enforcement:** Preferences belong in `objective`. Hard domain restrictions require a supported source-policy override (`x-parallel-mcp-config`), not just a `site:` query. Avoid date filters that drop still-valid legal authority.
- **`image_search`:** Give short keyword queries and a visual `objective`. Preserve both the direct image URL and source page for attribution and reuse checks. Keyless connections run `fast` mode only.

## Specialized verticals

- When exact registry or dataset records matter (for example, ClinicalTrials.gov by NCT ID, PubMed, bioRxiv, ChEMBL, CMS Medicare, or NPI Registry at `$0`), call `find_verticals`, inspect the returned operation ID, input schema, output type, and price, then call `search_vertical`. If a candidate omits its input schema, refine discovery before calling. Classify any analytical vertical under synthesis restrictions.
- **`places.search` vertical:** Returns structured venue name, hours, rating, and distance (not customer reviews—use Octen Place Search or web search when review excerpts matter, and verify day-of-week hours on the venue's official site for time-critical plans).

## Research, Task, FindAll, and Decisions

- **`web_research`:** Same-call provider-side synthesis (requires authentication). Retain the response ID; pass `previous_response_id` for follow-ups (not polling; unavailable under ZDR).
- **Task / Deep Research / Task Group / FindAll:** Asynchronous batch/deep workflows via Task MCP, API, or CLI (`FindAll` for criteria-based entity discovery; `Task Group` for repeated structured enrichment across rows). Test a small batch before scaling. If a tool returns a progress URL and directs you to stop, report pending status and do not poll unless requested.
- **Data connectors:** Index Partners are selected automatically on eligible runs—never pass them in `data_sources`. Free/paid connectors use `data_sources` on supporting research interfaces; verify actual citations rather than assuming an enabled connector contributed.
- **`web_decisions`:** Produces typed probability/choice judgments; exclude under retrieval-only instructions.

Docs: [Parallel MCP](https://docs.parallel.ai/integrations/mcp/quickstart) · [Data Connectors](https://docs.parallel.ai/resources/data-connectors) · [FindAll](https://docs.parallel.ai/findall-api/findall-quickstart) · [Pricing](https://docs.parallel.ai/getting-started/pricing)
