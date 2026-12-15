---
name: multi-provider-research
description: "Route research using Exa, Parallel, Keenable, Octen, Perplexity, or X-native tools. Use for research through a named provider, specialized datasets, batch enrichment, external source retrieval, shortlist screening, or structured yes/no/choice/score checks. Skip native-only research and tasks that merely mention a provider."
metadata:
  version: "0.13.1"
---

# Multi-provider research

Maintained routing for Exa, Parallel, Keenable, Octen, Perplexity, and authenticated X; works with any subset. For other explicitly requested providers, follow their own instructions instead of substituting.

Start with 1–2 providers matched to the core evidence need, each with a distinct role; add another only when a concrete gap remains—never fan out across 3+ web providers upfront.

## Choose by evidence need

Before constructing a specialized request, read the selected provider’s reference below. For example, read [references/exa.md](references/exa.md) before using Exa Decisions.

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
- **Choose the simplest useful check.** Read exact facts directly, even in mixed tasks. Proactively score when useful for comparison or triage, subject to user, tool and spending restrictions.
  - Match the task to the live schema: Exa Decisions for filtered search with ranked links, Parallel `web_decisions` only when named or asked for a probability, a pick among supplied options or a rating on a supplied scale, Perplexity Context `criteria` for 1–5 yes/no checks on supplied URLs. Default to permitted retrieval if scoring is unavailable. Explain material gaps.
  - Check each requirement against the correct subject, date, URL and passage. Keep earlier findings and sources. Separate scores from evidence. Flag discrepancies. Avoid universal cutoffs. Distinguish silence, refusal, missing answers, malformed responses and numeric estimates like 0.50. None proves failure. Exclude only on a verified disqualifier. Require support for every must-have before shortlisting.
  - Inspect passages first. Target material gaps for the same subject. Go deeper when warranted within permissions. Stop when evidence suffices, further work is unlikely to change the decision or the limit is reached. Report unresolved conflicts.
- **Strict assistant-only synthesis (when requested):** Exclude all provider answer, agent, and decision endpoints (Exa Decisions, Parallel `web_decisions`, Perplexity `criteria`) and disable default generated output (Octen News storylines & Business cards, Keenable cards/prompted Fetch). Never imply provider prose came from the current assistant.
- **Validate unfamiliar requests before reuse.** Check required fields, nesting and types against the live tool schema. Never assume direct API parameters apply. Send the first real lookup alone. Confirm the tool accepted it before repeating the structure in parallel. On a schema error, stop and recheck within budget. No extra probe.
- **Avoid duplicate work and paid runs:** Do not repeat queries or URL fetches across providers without a coverage or conflict reason. For async runs (Exa Agent, Parallel Task/`FindAll`), retain and resume the run ID instead of launching duplicates.
- **Pivot on syndicated noise:** If search returns mostly news rewrites or aggregators instead of primary docs, audits, specs, or practitioner write-ups, pivot to another permitted provider (Exa, Parallel, or Keenable) rather than retrying.
- **Fallbacks:** If a required provider is unavailable, report the gap without silent substitution and finish other permitted work. Switch only to an independently suitable, permitted provider and disclose it.
- **Read-only & cost gates by default:** Never post, reply, purchase credits, change client config, launch paid multi-step agent or batch runs (`exa.agent_run`, Parallel `web_research`/Deep Research/`FindAll`, Octen `search_agent`) without explicit user request or budget confirmation, or create **any** scheduled monitor or recurring automation—provider or local (`monitor_*`, `create_monitor`, `web_monitor_create`, or harness cron/automation tools like `automation.create`)—without explicit user confirmation of cadence and cost. If confirmation is missing (including in non-interactive runs), stop and return options/estimates in plain text rather than launching.

## Evidence and reporting

- Prefer primary/official sources (filings, docs, transcripts, repos); never cite third-party AI-answer mirrors as primary evidence. Reuse complete excerpts; fetch full pages for material gaps within budget. On JS pages, check body length for empty nav shells and fall back to Parallel/Keenable Fetch or Octen `mode: "advanced"`.
- For changing facts, check freshness/cache controls and keep publication, reporting-period, and retrieval dates distinct.
- Verify translated list filters did not add or drop criteria. Collect public professional fields when requested; avoid private contact details or sensitive personal data.
- Keep reporting proportional: cite primary links and note gaps/limits concisely. Consult [references/reporting-checklist.md](references/reporting-checklist.md) only when provenance, async runs, or an audit requires detail.
