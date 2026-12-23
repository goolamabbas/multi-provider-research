# Parallel

Keyless access does not establish price.

## Search, Fetch, and Images

- **`web_search`:** One `objective`. Where supported supply 1–3 distinct `search_queries` (3–6 words). `site:` on bare domains only, no quotes.
- **`web_fetch`:** Start with `fast` for pages and PDFs (up to 20 URLs). Leave unbounded `full_content` off. Follow a direct item link if available. Check warnings, `final_url` when present and item-specific terms.
- If Fast misses public content behind a control, consider `mode: "advanced"` only when exposed and the higher charge is authorised. It never uses free daily calls. Describe the target in `objective`, e.g. “Annual Pro price behind the monthly/annual toggle.” Respect access restrictions. Reading permission does not cover transactions.
- **Hard filters:** Use an existing enforceable source policy or another permitted tool. Neither `site:` nor `objective` enforces domain or date limits. Never change configuration to work around missing filters.
- **`image_search`:** Give short queries and a visual objective. Choose `fast` explicitly when adequate. Signed-in calls can default to costlier `advanced`. Keep image and source page URLs.

## Specialised datasets

- Use `find_verticals` before `search_vertical`. Check current ID, schema, price and fields. Treat analysis as synthesis. Use `companies.search` for leads when offered. Verify identity, dates, latest stage and size with issuers. Current size cannot establish growth.
- **Flights:** Compare the whole party’s itinerary total. Confirm currency if omitted. MCP may lack the API currency selector.
- **Hotels:** The price cap is nightly before taxes and fees. Check occupancy, room, cancellation, breakfast charges and final stay total.
- **Shopping:** Match price and availability to the exact variant and pack size on the seller’s page.
- **Places:** Distance cannot establish walking time. Check hours and `open_now`. Look elsewhere for reviews. Confirm service times with the venue.

## Delegated work

- `web_decisions` is separate from search. Use only for authorised Parallel Decisions requests following the tool’s conditions. Retrieve facts with ordinary search.
- **`web_research`:** Signed-in provider synthesis. Check completion and `effort_used`. Use `previous_response_id` for follow-ups, not polling (unavailable under ZDR).
- **Task MCP:** If available and authorised, use FindAll for discovery and Task Group for row enrichment. Pilot small. Honour instructions to return a progress URL without polling.
- **Data connectors:** Index Partners run automatically—never pass in `data_sources`. Verify citations for explicit `data_sources`.

Docs: [Parallel MCP](https://docs.parallel.ai/integrations/mcp/quickstart) · [Extract modes](https://docs.parallel.ai/extract/modes) · [Data Connectors](https://docs.parallel.ai/resources/data-connectors) · [FindAll](https://docs.parallel.ai/findall-api/findall-quickstart) · [Pricing](https://docs.parallel.ai/getting-started/pricing)
