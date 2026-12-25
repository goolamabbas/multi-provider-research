# Changelog

## 0.16.5 — 25 December 2026

Check the edition, date and scope behind a citation. When rounding could change the answer, check the precise figure or say what remains uncertain. Try another permitted reading of the original when critical detail is missing. Distinguish revisions from different measurements and check for contradictions within a single answer. Clarify Exa search versus Agent, Octen corrections and Keenable interpretations.

## 0.16.4 — 25 December 2026

- Before delegating, consider what another assessment would add to sufficient evidence. Keep independent assessments neutral and protect private details. Delegation still requires approval for the operation and spend.
- Check who a rule covers, recalculate decisive limits and look for shared assumptions. Widen a targeted read when an exception could change the answer.
- Reuse an unchanged Perplexity page only when the saved content answers the question. Coordinate Ask, Reason and Research against their shared rate limits.

## 0.16.3 — 24 December 2026

- Start with the relevant passage when a question names one document among several. Check every source when asked.
- Before another lookup, identify what remains unanswered in the original question. Stop when the evidence is sufficient unless further verification was requested.
- Preserve exceptions and limits without adding unsupported dates or thresholds.

The mock tests showed mixed results on extra lookups. This release makes no promise of fewer calls or lower costs.

## 0.16.2 — 24 December 2026

- Start with ordinary Exa Search for relevant passages. Use Advanced Search for custom highlight settings and other advanced controls.

## 0.16.1 — 24 December 2026

- Keep web permission granted inside a delegated run within that run. Separate lookups need their own authorisation.
- Describe useful evidence positively and check mandatory conditions separately.
- Keep podcast discovery open to publisher transcripts. Explicitly request required Exa Connect partners and distinguish their contribution from evidence found elsewhere.

## 0.16.0 — 24 December 2026

- Start with one sufficient connection. Check practical constraints, compare feasible alternatives and distinguish visual evidence from captions.
- Clarify task-wide limits, Exa page completeness and partner attribution, and when to delegate research.
- Lead with assistant installation and retain ZIP and manual options.

## 0.15.0 — 23 December 2026

- Use specialist searches for company lists and original sources for named facts. Verify which fields each partner supplied.
- Narrow lookups before upgrading. Pair Perplexity highlight inputs, revalidate saved pages, check Keenable batches and Octen slide coverage, and trace X replies by author and parent. Keep optional scoring separate from ordinary retrieval.
- Choose tools by the evidence required. Consider dated search with page text, direct reads of known URLs and additional archives when the evidence conflicts.
- Check retrieval restrictions before dispatch. Distinguish a failed connection from a global stop. Keep provider-generated analysis out of assistant-only research.
- Check live spending controls and reserve requests for collecting results. Shorten provider references and remove conflicting instructions for direct API and CLI access.

## 0.14.9 — 23 December 2026

- Use authorised MCP connections and built-in research tools. The skill leaves credentials to the connected tool and keeps direct API programming separate, even when a budget is available.
- Check what each search or page reader supports before using Exa Snapshot or Perplexity Time Machine. Distinguish historical discovery from reading a saved copy. Check coverage when combining related queries and verify professional profiles.
- Keep X connections served by `xurl mcp`. If authentication fails, report it without switching to a shell command.

## 0.14.8 — 23 December 2026

- When you need to know what a page said on a past date, consider Perplexity’s saved copies or Exa Snapshot. Use Exa Snapshot through an authorised API request or an MCP tool that exposes `snapshotAsOf`.
- Distinguish the date you asked about from the date a provider saved the page. Report missing copies and unknown capture times.
- If Exa has no saved copy of a Markdown page, try its verified HTML equivalent at the same cutoff when permitted.

## 0.14.7 — 22 December 2026

- For MCP setup, we recommend signing in or using an API key. One provider is enough, and its free allowance may cover your needs.
- The skill can still use keyless connections on a best-effort basis where providers offer them.
- Report charges in their original currency. Treat missing costs as unknown and avoid guessing how a connection was authenticated.

## 0.14.6 — 22 December 2026

- Consider Parallel’s specialist searches for flights, hotel stays, shopping and nearby places.
- Check the currency and total for everyone travelling, the full cost and terms of a stay, and the exact product variant and pack size.
- Check when the requested service is available. A restaurant may stop taking orders before it closes.

## 0.14.5 — 22 December 2026

- Consider Perplexity Fast Search alongside Octen Web Search for quick lookups.
- When options suit the task equally well, factor in confirmed allowances and likely follow-up reads.
- Check the passages already returned and read promising pages before paying for a more expensive search or switching providers.

## 0.14.4 — 21 December 2026

- Name required locations in Octen queries and check that results cover the right area. Use location settings as hints.
- Request Octen’s raw HTML only when the page structure matters.
- Treat Jinko fares as cached estimates and verify price and availability with the seller.
- Reuse a Keenable session ID only for later calls in the same conversation when the tool supports it.

## 0.14.3 — 21 December 2026

- When reads are limited, choose pages that answer the most important remaining questions.
- Check the final URL after redirects. Verify exact quotations and required domains even when Exa gives no warning.
- Use a named area for Octen place searches and request coordinates when a radius requires them.
- Give Keenable the exact historical cutoff. A date alone means midnight UTC at the start of the day.
- Try a direct link and Fast extraction before considering Parallel Advanced for content behind a control. The extra charge requires permission.

## 0.14.2 — 21 December 2026

- Carry relevant context into a search while keeping private details out of requests. Check supplied evidence and calculations before searching again.
- Distinguish what a historical search could find from what a saved page showed. Follow links to the specific item and check for exceptions.
- Select the specialist source a task requires and check which sources actually contributed. A cached fare alone cannot confirm a booking.
- Report the cost of the operation the user asked about. A free check tells you nothing about the price of an earlier lookup.

## 0.14.1 — 20 December 2026

- Choose a connected search tool by the evidence you need. For example, distinguish what was searchable on a date from what an archived page displayed.
- Use Exa Dynamic Highlights when a long document contains a specific detail. The assistant can search for the document and direct passage selection separately.
- Check whether an operation is available and authorised before using it. Account for parallel requests and failed attempts, and stop when the allowance runs out. Use harness controls for hard spending limits.
- Clarify when Octen Premier Search needs additional permission.

## 0.14.0 — 15 December 2026

- Read exact facts directly. Use structured judgments when they help compare options, and check each answer against the source passage before acting.
- Keep verified evidence across searches and focus follow-ups on missing information. Distinguish missing answers, refusals and numerical uncertainty.
- Read the selected provider’s guidance and validate an unfamiliar request with one real lookup before repeating it. The Exa workflow works without a separate specialist skill.

## 0.13.1 — 11 December 2026

- **`references/exa.md` (Exa Search Best Practices):** Encode four MCP-applicable retrieval practices from `exa.ai/docs/search/best-practices`—positive semantic preference phrasing and the `Prefer a specific primary or official answer page.` prefix on regulatory/filing/clinical/agency queries (omitted on local/product/how-to/specific-page lookups), single content-mode discipline on `web_search_advanced_exa` (no `textMaxCharacters`+`enableHighlights` stacking, no `enableSummary: true` for assistant-written summaries, auto-sized highlights unless pairing with `decisions`), hard-filter vs. `maxAgeHours` discipline, and exact-quote verification in returned text.
- **Evals & verification (`evals/behavioral-evaluations.md`, `VERIFICATION.md`):** Add regulatory best-practices regression case and verify live on both **Codex CLI (`0.175.0`)** and **OpenCode (`v2.5.1`, `opencode-go/deepseek-v4.1-flash`)** before tagging (`2,943` words total).

## 0.13.0 — 11 December 2026

- **Exa 3.1 & Exa Library (`SKILL.md`, `references/exa.md`):** Add explicit schema guard forbidding `objective` on `web_search_advanced_exa` unless exposed in the live schema (while noting `web_search_exa` and REST `/search` accept it); summarize Exa Library's 27 structured collections inside ordinary Search (`includeDomains: ["exa.ai"]`) and route exact real-time ClinicalTrials recruiting counts to Parallel's live registry API over Exa's weekly-updated Library snapshot.
- **Keenable `objective` flip (`references/keenable.md`):** Instruct agents to always populate `objective` (2–3 natural sentences, no field labels or line breaks, max 1,000 chars) on `search_web_pages`, add `objectives` to the privacy note, and note Live Monitors v2 delivery pricing inside the existing monitor negative filter.
- **Parallel for Personal Agents GA (`SKILL.md`, `references/parallel.md`):** Document GA unit pricing (`Places` `$1/1k` `fast` keyless / `$5/1k` `advanced`; authed `Shopping` 46 markets, `Flights`, and `Hotels` at `$5/1k`) and phrase the 1-click directory-plugin caveat honestly pending live testing.
- **Dual-harness live regression checks (`evals/behavioral-evaluations.md`, `VERIFICATION.md`):** Add 3 regression cases and verify `3/3 PASS` on both **Codex CLI (`0.175.0`)** and **OpenCode (`v2.5.1`, `opencode-go/deepseek-v4.1-flash`)** before tagging (`2,819` words total).

## 0.12.17 — 10 December 2026

- **`references/exa.md`:** Document `&login` (OAuth + `$10/mo` credits without billable `agent_tools`) separately from `,agent_tools&login` so agents do not accidentally re-enable `agent_run`.
- **`SKILL.md` & `references/parallel.md`:** Add Octen `Business cards` to strict assistant-only synthesis exclusions, broaden the cost gate to any paid multi-step agent/batch run, and echo the `companies.search` YoY caveat in `references/parallel.md`.
- **CI, packaging & docs:** Harden `scripts/package-release.py` and `.github/workflows/ci.yml` (frontmatter, bidirectional reference parity, stale ZIP link check), add `v0.12.14–v0.12.16` regression rows to `evals/behavioral-evaluations.md`, fix `2 shows` in `VERIFICATION.md`, and update the companion guide title in `README.md`.

## 0.12.16 — 9 December 2026

- **`SKILL.md` (readability & self-checking loop):** Break the dense 165-word calibrated-decisions bullet into three scannable sub-bullets (*Tie-break*, *Thresholds & self-check*, *Missing-tool fallback*) for cleaner adherence on open-weight models, and add the self-checking evidence-sufficiency loop (re-search or widen domains when evidence sufficiency is low).

## 0.12.15 — 9 December 2026

- **`SKILL.md` (company YoY routing fix):** Clarify in the provider-selection table that company/people market maps needing tracked headcount and YoY growth route to Exa (`category:company`), and reserve Parallel `find_verticals`/`search_vertical` for public registries (ClinicalTrials/PubMed) rather than `companies.search` when YoY growth is required. Verified on the controlled OpenCode `DeepSeek-V4.1-Flash` clean-energy brief: Arm D dropped from `17` turns / `31` calls / `116 s` / `$0.0342` / `3/10` YoY growth (`v0.12.14`) to **`6` turns / `10` calls / `41 s` / `$0.0100` / `10/10` YoY growth** with `0` fetch errors.

## 0.12.14 — 9 December 2026

- **`SKILL.md` (behavioral-eval fixes):** Tighten the read-only and cost-gate rule to forbid creating **any** scheduled monitor or recurring automation—provider or local (`monitor_*`, `create_monitor`, `web_monitor_create`, or harness cron/automation tools like `automation.create`)—or launching high-cost agent runs without explicit user confirmation of cadence/budget, and require stopping with plain-text options/estimates when confirmation is missing (including in non-interactive runs). Require displaying returned calibrated probabilities/scores alongside verdicts in user-facing tables.
- **Word-budget trim (`2,924 -> 2,604 words`):** Deduplicate repeated parameter reminders and verbose phrasing across `SKILL.md` and `references/*.md` while preserving all provider capabilities, tool names, auth boundaries, `?tools=` opt-in rules, `noul` glosses, cost gates, retrieval-only guardrails, and negative monitor filters.
- **`VERIFICATION.md`:** Record live behavioral evaluations on Codex CLI (`gpt-6.2-sol`: `6/6 PASS`) and OpenCode (`opencode-go/deepseek-v4.1-flash`: `5/6` on `v0.12.13`, `6/6 PASS` after the `v0.12.14` local-automation and non-interactive cost-gate fix).

## 0.12.13 — 8 December 2026

- **`SKILL.md`:** Add shortlist screening and calibrated yes/no/choice/score checks to frontmatter `description` so agents activate the skill even without named providers; add explicit Exa/Parallel/Perplexity tie-break & Perplexity `choice`/`score`/`>5` fallback; centralize the working-default `0.30–0.85` unsettled band across all three decision providers.
- **`references/exa.md`, `parallel.md`, `keenable.md`:** Clarify signed-in Exa enables billable Agent tools by default (only `web_search_advanced_exa` requires `?tools=` opt-in), disclose Parallel `web_decisions` early-release status, clarify Keenable `get_billing` is listed on every connection (list prices keyless, balance signed in), tighten Keenable default-policy privacy wording, and gloss `noul (yes/no)`.
- **`VERIFICATION.md`:** Fix broken `#connect-provider-map` anchor.

## 0.12.12 — 8 December 2026

- **Calibrated-decision fallbacks & Exa opt-in fix (`SKILL.md`, `references/exa.md`, `references/parallel.md`):** Correct the `web_search_advanced_exa` opt-in rule (requires `?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa`, even when signed in) and add an explicit missing-tool fallback chain so agents never invent `decisions` on `web_search_exa`/`web_search` and either pivot to another permitted decision tool or disclose the opt-in URL.
- **Symmetric routing & Perplexity scope (`SKILL.md`, `references/perplexity.md`):** List Parallel standalone `web_decisions` and Perplexity Context 1–5 yes/no `criteria` scoring symmetrically alongside Exa's Search-integrated Decisions.
- **Word-budget trim (`3,226 -> ~2,860 words`):** Centralize recurring-monitor and SPA nav-shell rules in `SKILL.md` (keeping terse per-provider monitor guards), remove prose `verticals` jargon from `references/parallel.md`, and cut cross-file duplication.

## 0.12.11 — 8 December 2026

- **`SKILL.md`:** Add an explicit intent-triggered routing rule so agents proactively invoke live **Exa Decisions** (`web_search_advanced_exa` `decisions`), **Parallel `web_decisions`**, or **Perplexity Context `criteria`** on shortlist-screening, classification, likelihood-check, or conflicting-rule prompts without requiring the user to name those tools (skipped under strict assistant-only synthesis).

## 0.12.10 — 8 December 2026

- **Exa & Parallel (`references/exa.md`, `references/parallel.md`):** Sharpen the routing boundary for calibrated decision tools (`Exa Decisions` and Parallel `web_decisions`): use them for **judgment over evidence** (classifying, qualifying, threshold-filtering candidate shortlists, or gating follow-up searches), not open-ended summaries or exact factual extraction.

## 0.12.9 — 8 December 2026

- **Exa (`references/exa.md`, `SKILL.md`):** Document newly live **Exa Decisions** on `web_search_advanced_exa` (1–100 typed `noul`/`choice`/`score` questions at $0 extra Search fee, `highlightsMaxCharacters` compact context tip, mid-band `0.30–0.85` and `refusal` handling, and strict assistant-only synthesis exclusion), correct `web_search_advanced_exa` access (`?tools=...,web_search_advanced_exa` without auth as well as sign-in/API key), and note `web_fetch_exa`'s 20,000-char default, 40,000-byte batch split, and `offset` continuation billing.
- **Keenable (`references/keenable.md`, `SKILL.md`):** Update keyless `fetch_page_content` batch limit to 10 URLs (20 with an API key), replace the removed `get_monitor_results` list with a 1-line negative filter for all `*_monitor*` / `get_deliveries` tools, and remove web monitors from the `SKILL.md` routing row.
- **Parallel (`references/parallel.md`, `SKILL.md`):** Clarify Free (`fast`-only `image_search` and Places, plus free public registries) vs. Authenticated (`web_research`, Shopping, Flights, Hotels) MCP surfaces, warn that `web_fetch` `full_content: true` has no size limit, add a 1-line `web_monitor_*` negative filter, and exclude `web_decisions` under strict assistant-only synthesis.
- **Octen (`references/octen.md`, `SKILL.md`):** Update `business_search` for live hosted-MCP SEC EDGAR `records`, update `place_search` for removed `places.max_reviews` (hours, status, rating/review count; `web_search` for commentary), and add provider-side `search_agent` / `search_agent_result` synthesis and cost-gate guidance.
- **Perplexity (`references/perplexity.md`):** Add `perplexity_context` `timeout_ms` (`crawl_timeout`), `criteria` `status: ok` billing, price-neutral `max_tokens_per_page`, and direct Agent API `high`+ Code Mode `snapshot_as_of` constraint.

## 0.12.8 — 4 December 2026

- Update Octen routing (`SKILL.md`, `references/octen.md`) from live MCP schema and doc audit: add a negative filter to skip `monitor_*` tools during ordinary research, distinguish `pulse_search` `lite` vs. `standard` and `search` vs. `premier_search`, add `design_search` routing, note `places.max_reviews` default `0` and REST-only Business Search SEC `records`, and trim duplicated global rules for a net word-count reduction.

## 0.12.7 — 3 December 2026

- Add built-in **Exa Flights** routing (`SKILL.md`, `references/exa.md`) for schedules, airport boards, nonstop/connecting routes, and live flight status via ordinary Search and Fetch (`exa.ai/library/flights/...`, including keyless `web_search_exa`), noting the bare flight-number ranking quirk and clarifying paid Connect `jinko` for real-time bookable airfare offers, hotel rooms/rates, and trip shopping.

## 0.12.6 — 30 November 2026

- Remove the deprecated `search.parallel.ai/mcp` URL from `references/parallel.md`, keeping only the practical distinction between 1-click directory connectors and direct hosted MCP (`https://mcp.parallel.ai/mcp`).

## 0.12.5 — 30 November 2026

- Clarify Parallel's three MCP connection surfaces in `references/parallel.md` (`search.parallel.ai/mcp` directory connector exposes Search + Fetch only, while `mcp.parallel.ai/mcp` exposes keyless vertical registries, `web_decisions`, and `image_search`) and document `places.search` (name, hours, rating, distance; no review text).
- Clarify in `references/exa.md` that keyless Exa MCP exposes `query`, `numResults`, and `objective`, while explicit `category`, domain, and date filters require signing in.

## 0.12.4 — 29 November 2026

- Tighten `SKILL.md` opening routing rule to start with 1–2 primary providers matched to the core evidence need and add more only if a concrete gap remains, avoiding unnecessary turn-1 fan-out across 3+ web providers.
- Extend `references/x-routing.md` to cover truncated long-form X `note_post` posts (follow up with `get_posts_by_ids` + `post.fields: ["note_post"]`) alongside X Articles.

## 0.12.3 — 29 November 2026

- Update `references/exa.md` to reflect Exa's full built-in Data Index (financial filings/earnings calls, clinical trials/FDA, legal/OFAC/gov contracts, code/package registries, cybersecurity CVE/GHSA), add `macrobond` ($0 partner fee alongside `polymarket`) to Exa Connect, and document plan/beta gating for direct-API Exa Snapshot (`snapshotAsOf`) and Dynamic Highlights (`Exa-Beta`).

## 0.12.2 — 29 November 2026

- Broaden Parallel primary-source routing (`SKILL.md`, `references/parallel.md`) to include technical/engineering specs, repositories, and audits alongside financial, legal, and healthcare documents.
- Note Keenable's clean PDF and JS-SPA page fetch (`max_chars` sizing for long/batched reads) and warn in `references/exa.md` and `references/perplexity.md` to inspect returned body length on JS-rendered SPAs rather than trusting `status: ok` shells.
- Note in `references/keenable.md` that `published_after` on fast-moving topics can skew toward syndicated news rewrites, and add a `SKILL.md` evidence hygiene rule not to cite third-party AI-answer mirror pages as primary evidence.

## 0.12.1 — 29 November 2026

- Clarify Exa routing for primary engineering write-ups, technical forums/notes, audits, and conference or podcast transcripts, and frame Octen Search/Broad Search around broad topic/news discovery.
- Add a routing safeguard to pivot to another permitted provider when general web search returns mostly syndicated news rewrites or aggregators instead of primary sources.

## 0.12.0 — 28 November 2026

- Move maintainer behavioral evaluation fixtures out of the shipped skill package (`skills/multi-provider-research/references/behavioral-evaluations.md` -> `evals/behavioral-evaluations.md`) so they are excluded from the installable release ZIP.
- Tighten `SKILL.md` and all provider references (~75% leaner packaged skill), adding clear positive task-to-provider routing and cutting dated probe logs and duplicated schema prose.
- Update Keenable Fetch guidance from legacy `live: true` / indexed-only wording to `max_age_hours` (`0` live, `-1` index-only), automatic live fallback for unindexed URLs, `get_billing`, and Monitors tools.
- Drop the hardcoded nine-operation cap in Octen routing so agents inspect the live schema (including Premier and Design search where exposed).
- Update companion guide links in `README.md`.

## 0.11.3 — 26 November 2026

- Check generated list filters against the requested criteria. When complete coverage matters, check an available authoritative roster for omissions.

## 0.11.2 — 26 November 2026

- Clarify when to use Parallel FindAll to build a new list of entities alongside the guidance for discovering and querying a specific data source.

## 0.11.1 — 26 November 2026

- Recommend the Parallel app for everyday Search and Fetch in ChatGPT desktop.
- Distinguish app-specific fare and product search from the tool list on the direct hosted MCP.
- Explain when to use the hosted dataset tools and how to handle a discovery result that omits its input schema.

## 0.11.0 — 26 November 2026

- Add Perplexity Context for URL reading and point-in-time retrieval when available and permitted.
- Route Parallel fare and product lookups by connector capability, and clarify primary healthcare retrieval and trial registry access.
- Prefer a suitable read-only X MCP connection, extend Exa flight and market data routing, and clarify what to send to Keenable Search.

## 0.10.2 — 20 November 2026

- Document the observed Keenable MCP suffix-exclusion error and how to preserve a required domain restriction.
- Route text-based image discovery to Parallel and explain how to request and attribute image results.
- Clarify the checksum check and project or personal scope for manual installation.

## 0.10.1 — 18 November 2026

- Explicitly disable default-on provider-generated synthesis, including Octen News storylines.
- Correct Keenable MCP Fetch defaults and public-suffix exclusions.
- Document Octen entity-count limits and metric provenance, distinguish content allowances by plan, and include Parallel image discovery.

## 0.10.0 — 11 November 2026

- Cover nine Octen operations with task-based routing, source-only output controls, card/filter provenance boundaries and conditional Video access.
- Add focused behavioral cases. Major version remains zero.

## 0.9.0 — 11 November 2026

- Add Keenable Search/Fetch routing, source-only controls and focused behavioral cases.
- Preserve specialist-source selection and task-specific provider restrictions.

## 0.8.0 — 11 November 2026

- Narrow maintained routing to Octen, Exa, Perplexity, Parallel and authenticated X. Remove Firecrawl and TinyFish references, dedicated evaluations and reporting guidance.
- Keep explicit requests for other providers separate from automatic skill routing.


## 0.7.1 — 11 November 2026

- Clarify that Finance/Legal web-index improvements are separate from specialized dataset operations at the routing decision.
- Require a suitable live discovery match before assuming a finance/legal dataset operation exists; scope missing matches to the observed check.

## 0.7.0 — 11 November 2026

- Route relevant evidence through web retrieval, specialized records or permitted research; distinguish included partners, selected connectors and BYOL access.
- Update unified MCP controls, conditional metadata, source verification and operation lifecycles.
- Add focused behavioral cases and dated live-test limits.


## 0.6.0 — 10 November 2026

- Distinguish Exa Library records, search categories and Connect partners; select by evidence requirements without mandatory Search-first escalation.
- Add collection-aware query guidance, Places search-time content handling and coverage/provenance checks.
- Add twelve Library routing evaluation cases. See VERIFICATION.md for the local validation scope.

## 0.5.0 — 31 October 2026

- Route destination URL lookups to Octen Pulse when available; retain ordinary search for fresh, broad, or filtered research.
- Clarify Exa Auto versus cached-only Lite, deprecated search controls and categories, and warnings about ignored constraints.
- Use ordinary Exa Search/Fetch for indexed podcast transcripts; reserve Particle via Agent for additional structured data, analytics, or explicit requests.
- Add seven routing evaluation scenarios. Dynamic Highlights remains outside this update.

## 0.4.2 — 27 September 2026

- Add a dedicated installable ZIP, SHA-256 checksum, and reproducible packaging script.
- Expose the version in the README and skill metadata; clarify complete-folder installation and updates.
- Move dated provider audit observations and price snapshots to `VERIFICATION.md`. Retain live-schema checks, current-price checks, budget safeguards, evidence qualifications, and lifecycle rules in the active references.
- No intended routing-policy change. Behavioral evaluation scenarios are unchanged; runnable and cross-application evaluations are deferred.

## 0.4.1 — 27 September 2026

- Clarify native-tool permissions and fallback defaults; add maintenance scenarios for those boundaries.

## 0.4.0 — 26 September 2026

- Add optional Exa Agent Ultra effort, budget, and lifecycle guidance.

## 0.3.1 — 23 September 2026

- Correct Alexandria index routes and billing units.

## 0.3.0 — 23 September 2026

- Add cost-aware optional Firecrawl Alexandria routing.

## 0.2.0 — 13 September 2026

- Split provider guidance into selectively loaded references and clarify research completion.

## 0.1.0 — 11 September 2026

- Initial published release.

Historical entries summarize repository history and published releases; they do not imply new validation of those versions.
