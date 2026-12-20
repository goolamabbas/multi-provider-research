# Octen

Skip `monitor_*` unless authorised. Name required places in the query and verify the results cover that area. Where supported, `user_location` is a ranking hint. Avoid sharing personal location.

## Operation selection

- **`pulse_search`:** Known sites/docs without filters. Default `mode: "lite"` returns schemeless URLs/titles; `"standard"` adds highlights and optional `full_content` (1st result free). Use `search` or `news_search` for fresh/filtered lookups.
- **`search` vs. `premier_search`:** `search` for routine lookups; `premier_search` (deeper retrieval/reranking, pricier) for niche pages only if exposed and its higher price is authorised. Both and `broad_search` support `result_type: "dynamic"` and `full_content: {enable: true}` (first 10 free PAYG; all billed on Search Plans).
- **`broad_search`:** Multi-angle discovery. Pass one self-contained question, bound `max_queries` (default 5; sub-queries can bill separately), and deduplicate URLs.
- **`news_search`:** Current reporting. Set `subjects.enable: false` under assistant-only synthesis (storylines are default-on summaries ignoring domain filters).
- **`business_search`:** Company/person cards, SEC EDGAR `records` (default on; filtered by filing date only, not deduplicated against links), and ranked sources. Cards ignore domain/date/language filters and default to `entities.count: 2` (raise for 3+); verify card figures in sources (cards can lag), or set `entities.enable: false` for source-only provenance.
- **`place_search`:** A named area (“ramen in Shinjuku”) suffices. Ask for location only if needed. Use `user_location` for a city or coordinates for distance and `radius`. Verify hours on the venue site. Cards lack review text. Use `web_search: {enable: true}` only for commentary.
- **`design_search`:** Web pages, sections, mobile screens, and slides with `design_facts` and HTML `snippet`. Pass `images.group_id` for a full page/deck; set `web_search.enable: false` for design references only.
- **`image_search` / `video_search`:** `image_search` takes `query`, `image_url`, or `image_data`; keep source links. `video_search` is invite-only beta—skip if unavailable.
- **`extract`:** Omit `query` for full text. Request `include_html: {type: "raw"}` only for markup or metadata missing from text. HTML cannot confirm interactive behaviour. Retry empty pages with authorised `advanced` or `auto` mode.
- **`search_agent` / `search_agent_result`:** Provider synthesis (`tier`: `auto`, `low` $0.05 / `medium` $0.20 / `high` $0.50; optional `json_schema`). Poll via free `search_agent_result` (`task_id`); use `previous_task_id` only after completion.

Docs: [Octen MCP](https://docs.octen.ai/integrations/octen-mcp-server) · [Pricing](https://docs.octen.ai/overview/pricing)
