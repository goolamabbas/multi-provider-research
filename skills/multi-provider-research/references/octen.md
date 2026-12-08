# Octen

Interactive search, extraction, and optional `search_agent` synthesis across Octen's MCP tools. Skip all `monitor_*` tools during ordinary research (monitors create recurring billable runs).

## Operation selection

- **`pulse_search`:** Fast lookup for known official sites/docs (no domain, date, or language filters). Default `mode: "lite"` returns schemeless URLs and titles only; `mode: "standard"` adds highlights and optional `full_content` (1st result free). Use `search` or `news_search` for fresh or filtered lookups.
- **`search` vs. `premier_search`:** Use `search` for fast routine lookups and `premier_search` (deeper retrieval/reranking, pricier) for hard-to-find facts or niche pages. Both—and `broad_search`—support `result_type: "dynamic"` and `full_content: {enable: true}` (first 10 results free on pay-as-you-go; every result billed on Search Plans).
- **`broad_search`:** Multi-angle discovery. Pass one self-contained question (resolve pronouns), bound `max_queries` (default 5; each sub-query can bill separately), and deduplicate URLs.
- **`news_search`:** Current reporting. Set `subjects.enable: false` under assistant-only synthesis (storylines are provider summaries on by default and ignore domain filters).
- **`business_search`:** Company/person entity cards, SEC EDGAR filing `records` (on by default; filtered by filing date, not domain/language, and not deduplicated against ranked links), and ranked sources. Cards ignore domain/date/language filters and default to `entities.count: 2` (raise for 3+); corroborate card figures in underlying sources (cards can lag recent releases), or set `entities.enable: false` for source-only provenance.
- **`place_search`:** Local venue cards with address, day-of-week hours, open/closed status, rating, review count, and attributes (no customer review text; enable `web_search: {enable: true}` only when commentary pages are needed). Requires `user_location` or paired coordinates (`radius` needs coordinates); verify live hours on the venue's official site.
- **`design_search`:** Real web pages, sections, mobile app screens, and slides with `design_facts` and section HTML (`snippet`). Pass `images.group_id` for a full page/deck; set `web_search.enable: false` for design references only.
- **`image_search` / `video_search`:** `image_search` accepts one of `query`, `image_url`, or `image_data`; keep source links. `video_search` is invite-only beta—skip if unavailable.
- **`extract`:** Clean content for 1–20 URLs. Leave `query` unset for full text (setting `query` returns highlights). Watch for empty/skeletal output (or `No Main Content` in `page_structure`) on JS/login-walled pages; retry with `mode: "advanced"` or `"auto"`.
- **`search_agent` / `search_agent_result`:** Provider-side multi-step synthesis (`tier`: `auto` default, `low` $0.05 / `medium` $0.20 / `high` $0.50 per task; optional `json_schema`). Exclude under strict assistant-only synthesis; poll pending tasks via free `search_agent_result` with the same `task_id` and pass `previous_task_id` only after a task completes.

Docs: [Octen MCP](https://docs.octen.ai/integrations/octen-mcp-server) · [Pricing](https://docs.octen.ai/overview/pricing)
