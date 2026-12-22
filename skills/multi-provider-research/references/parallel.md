# Parallel

Skip `web_monitor_*` unless authorised.

## Connection surface

Inspect the live tools. Direct MCP (`https://mcp.parallel.ai/mcp`) can expose registries and Decisions missing from plugins. Keyless access includes search, fetch and fast image search. Sign-in (`?login`) enables research and additional paid options.

## Search, Fetch, and Images

- **`web_search`:** One `objective` + 1–3 keyword `search_queries` (3–6 words; do not repeat the question in both). `site:` on bare domains only, no quotes.
- **`web_fetch`:** Start with `fast` for pages and PDFs (up to 20 URLs). Leave unbounded `full_content` off. Follow a direct item link if available. Check warnings, `final_url` when present and item-specific terms.
- If Fast misses public content behind a control, consider `mode: "advanced"` only when exposed and the higher charge is authorised. It never uses free daily calls. Describe the target in `objective`, e.g. “Annual Pro price behind the monthly/annual toggle.” Respect access restrictions. Reading permission does not cover transactions.
- **Hard filters:** Put preferences in `objective`; hard domain/date rules need `x-parallel-mcp-config`, not `site:`. Avoid date filters that drop still-valid legal authority.
- **`image_search`:** Short queries + visual `objective`; keep direct image URL and source page (keyless = `fast` only).

## Specialised datasets

- Use `find_verticals` before `search_vertical`. Check access, price, ID, inputs and output fields. Refine if schema is missing. Treat analysis as synthesis. Current company size cannot establish growth.
- **Flights:** Compare the whole party’s itinerary total. Confirm currency if omitted. MCP may lack the API currency selector.
- **Hotels:** The price cap is nightly before taxes and fees. Check stay total, occupancy, room type and cancellation terms.
- **Shopping:** Match price and availability to the exact variant and pack size on the seller’s page.
- **Places:** Use weekly hours, `open_now`, rating tier and distance. Look elsewhere for reviews. Confirm service times with the venue.

## Research, Batch, and Decisions

- **`web_decisions`:** Early release. Follow its invocation restrictions. Use ordinary retrieval for factual yes/no checks and exact fields. Verify call-level citations per answer.
- **`web_research`:** Same-call provider synthesis (auth required). Pass `previous_response_id` for follow-ups (not polling; unavailable under ZDR).
- **Task / Deep Research / Task Group / FindAll:** Async via Task MCP, API, or CLI (`FindAll` = entity discovery; `Task Group` = row enrichment). Pilot small; stop without polling if a progress URL says so.
- **Data connectors:** Index Partners run automatically—never pass in `data_sources`. Verify citations for explicit `data_sources`.

Docs: [Parallel MCP](https://docs.parallel.ai/integrations/mcp/quickstart) · [Extract modes](https://docs.parallel.ai/extract/modes) · [Data Connectors](https://docs.parallel.ai/resources/data-connectors) · [FindAll](https://docs.parallel.ai/findall-api/findall-quickstart) · [Pricing](https://docs.parallel.ai/getting-started/pricing)
