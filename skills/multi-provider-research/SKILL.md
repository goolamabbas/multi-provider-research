---
name: multi-provider-research
description: "Route research using Exa, Parallel, Keenable, Octen, Perplexity, or X-native tools. Use for research through a named provider, specialized datasets, batch enrichment, external source retrieval, shortlist screening, or calibrated yes/no/choice/score checks. Skip native-only research and tasks that merely mention a provider."
metadata:
  version: "0.13.1"
---

# Multi-provider research

Maintained routing for Exa, Parallel, Keenable, Octen, Perplexity, and authenticated X; works with any subset. For other explicitly requested providers, follow their own instructions instead of substituting.

Start with 1–2 providers matched to the core evidence need, each with a distinct role; add another only when a concrete gap remains—never fan out across 3+ web providers upfront.

## Choose by evidence need

Read only references relevant to the task and active connections.

| Evidence need | Best fit when connected | Reference |
| --- | --- | --- |
| Semantic discovery, engineering write-ups, technical forums, Exa Library (27 structured collections: companies/YoY via `category:company`, people/jobs, filings/earnings/macro, legal, health/science, places/transit/flights, podcasts), Search-integrated Decisions, or Connect datasets | **Exa** | [references/exa.md](references/exa.md) |
| Technical/financial/legal/healthcare excerpts, PDF/JS fetch, standalone `web_decisions`, live public registries (ClinicalTrials/PubMed; prefer Exa `category:company` over `companies.search` for YoY growth), consumer datasets (Places/Shopping/Flights/Hotels), or batch enrichment | **Parallel** | [references/parallel.md](references/parallel.md) |
| High-recall long-page passages, clean PDF/JS fetch, date windows, or point-in-time index search (`query_time`) | **Keenable** | [references/keenable.md](references/keenable.md) |
| Fast URL lookup (`Pulse`), broad/deeper search (`Premier`), news, business/SEC filings, local places, UI/slide design, images, or `search_agent` | **Octen** | [references/octen.md](references/octen.md) |
| Fast ranked search, archived URL snapshots & yes/no `criteria` scoring (`Context`), or permitted synthesis (`Ask`/`Reason`/`Research`) | **Perplexity** | [references/perplexity.md](references/perplexity.md) |
| Original X posts, threads, X Articles, trends, counts, or saved bookmarks | **Authenticated X** | [references/x-routing.md](references/x-routing.md) |

## Routing boundaries and defaults

- **Precedence:** User inclusions/exclusions and native-only instructions always win (even if auto-loaded). Naming a provider requires its contribution; `"only"` or `"exactly"` makes the set exclusive.
- **Native tools:** Allowed unless excluded, but never use native search/fetch to bypass a required provider, exclusive list, or X-native requirement.
- **Retrieval first, synthesis deliberately:** Default ordinary lookups to search/fetch so the current assistant writes the answer. Use provider synthesis or paid enrichment (Exa Agent/Connect, Parallel `web_research`/Deep Research/`FindAll`, Octen `search_agent`, Perplexity Ask/Reason/Research) only when needed and permitted.
- **Auto-invoke calibrated decisions on judgment intent:** When screening shortlists on shared criteria, classifying options, checking likelihoods, or verifying conflicting rules—unless strict assistant-only synthesis is requested—proactively invoke a calibrated decision tool.
  - *Tie-break:* Pick **Exa Decisions** (`web_search_advanced_exa` `decisions`) when domain, date, category filters, or ranked links matter; otherwise **Parallel `web_decisions`** (standalone, early release); use **Perplexity Context `criteria`** only for 1–5 yes/no (`noul`) checks on supplied URLs (fall back to retrieval for choice, score, or >5 checks and say so).
  - *Thresholds & self-check:* Display calibrated probabilities/scores alongside verdicts in user-facing tables, treat mid-range values (`0.30–0.85`) and refusals as unsettled, verify primary sources, and re-search or widen domains when evidence sufficiency is low.
  - *Missing-tool fallback:* Never invent `decisions` on `web_search_exa` or `web_search`; if absent, pivot to another permitted decision tool or fall back to retrieval and disclose the opt-in URL (`?tools=web_search_exa,web_fetch_exa,web_search_advanced_exa` for Exa; `https://mcp.parallel.ai/mcp` for Parallel).
- **Strict assistant-only synthesis (when requested):** Exclude all provider answer, agent, and decision endpoints (Exa Decisions, Parallel `web_decisions`, Perplexity `criteria`) and disable default generated output (Octen News storylines & Business cards, Keenable cards/prompted Fetch). Never imply provider prose came from the current assistant.
- **Live schema governs:** Inspect callable schemas before first use; never invent direct-API parameters. Skip standalone access probes when the first lookup establishes access.
- **Avoid duplicate work and paid runs:** Do not repeat queries or URL fetches across providers without a coverage or conflict reason. For async runs (Exa Agent, Parallel Task/`FindAll`), retain and resume the run ID instead of launching duplicates.
- **Pivot on syndicated noise:** If search returns mostly news rewrites or aggregators instead of primary docs, audits, specs, or practitioner write-ups, pivot to another permitted provider (Exa, Parallel, or Keenable) rather than retrying.
- **Fallbacks:** If a required provider is unavailable, report the gap without silent substitution and finish other permitted work. For unrestricted tasks, switch to another permitted provider and note it briefly.
- **Read-only & cost gates by default:** Never post, reply, purchase credits, change client config, launch paid multi-step agent or batch runs (`exa.agent_run`, Parallel `web_research`/Deep Research/`FindAll`, Octen `search_agent`) without explicit user request or budget confirmation, or create **any** scheduled monitor or recurring automation—provider or local (`monitor_*`, `create_monitor`, `web_monitor_create`, or harness cron/automation tools like `automation.create`)—without explicit user confirmation of cadence and cost. If confirmation is missing (including in non-interactive runs), stop and return options/estimates in plain text rather than launching.

## Evidence and reporting

- Prefer primary/official sources (filings, docs, transcripts, repos); never cite third-party AI-answer mirrors as primary evidence. Reuse complete excerpts; fetch full pages when truncated or conflicting. On JS pages, check body length for empty nav shells and fall back to Parallel/Keenable Fetch or Octen `mode: "advanced"`.
- For changing facts, check freshness/cache controls and keep publication, reporting-period, and retrieval dates distinct.
- Verify translated list filters did not add or drop criteria. Collect public professional fields when requested; avoid private contact details or sensitive personal data.
- Keep reporting proportional: cite primary links and note gaps/limits concisely. Consult [references/reporting-checklist.md](references/reporting-checklist.md) only when provenance, async runs, or an audit requires detail.
