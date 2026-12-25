# Octen

Name required places in the query and verify the results cover that area. Where supported, `user_location` is a ranking hint. Avoid sharing personal location.

## Operation selection

- **`pulse_search`:** Known sites/docs without filters. Default `mode: "lite"` returns predicted links and titles. Verify identity. `"standard"` adds highlights and optional `full_content`. Use `search` or `news_search` for fresh/filtered lookups.
- **`search`:** Routine lookups. Try a known domain first. Consider authorised `premier_search` for elusive exact pages. Check charges for `full_content`.
- **`broad_search`:** Multi-angle discovery. Pass one self-contained question, bound `max_queries` (default 5; sub-queries can bill separately), and deduplicate URLs.
- **`news_search`:** Current reporting. Set `subjects.enable: false` for assistant-only synthesis or domain limits. Default storylines ignore domain filters.
- **`business_search`:** Set `entities.enable: false` for assistant-only synthesis or strict filters. Cards ignore domain/date/language filters and may lag. Check default SEC `records` separately. Only filing dates filter them. Disable any uncontrolled sources or skip retrieval. Count sections of one filing once.
- **`place_search`:** A named area (“ramen in Shinjuku”) suffices. Ask for location only if needed. Use `user_location` for a city or coordinates for distance and `radius`. Verify hours on the venue site. Cards lack review text. Use `web_search: {enable: true}` only for commentary.
- **`design_search`:** Find page sections, screens and slides. Check adjacent slides in the original deck when context matters. Use `images.group_id` with `images.count` set to the total needed (default 5). Check positions against the total before claiming completeness. Disable `web_search.enable` for design only.
- **`image_search`:** Supply `query`, `image_url` or `image_data`. Keep source links.
- **`extract`:** Omit `query` for full text. Check `max_age_seconds` for cached pages. Raw HTML can reveal markup but cannot confirm interactive behaviour. Retry empty pages with authorised `advanced` or `auto` mode.
- **Search Agent:** Paid synthesis. Read all returned blocks for corrections and evidence. Check fixed tiers versus metered `auto`. Poll `search_agent_result` by `task_id` within request limits. Never start a second task to collect a result. Use `previous_task_id` only after success for a new paid task.

Docs: [Octen MCP](https://docs.octen.ai/integrations/octen-mcp-server) · [Pricing](https://docs.octen.ai/overview/pricing)
