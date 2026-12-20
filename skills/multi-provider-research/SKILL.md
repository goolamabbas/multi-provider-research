---
name: multi-provider-research
description: "Route research using Exa, Parallel, Keenable, Octen, Perplexity, or X-native tools. Use for research through a named provider, specialized datasets, batch enrichment, external source retrieval, shortlist screening, or structured yes/no/choice/score checks. Skip native-only research and tasks that merely mention a provider."
metadata:
  version: "0.14.1"
---

# Multi-provider research

One connection suffices. Follow other providers’ instructions.

## Choose by evidence need

Respect user restrictions first, including native-only. Native tools are allowed unless excluded. Never bypass a requested provider or X-native requirement. “Only” or “exactly” makes the set exclusive.

Stop if supplied evidence suffices unless independent verification or provider use is requested. Otherwise identify missing evidence. Check live tools and references for unnamed opportunities. Exclude private details from logged queries.

| What would help? | Connected provider and limits |
| --- | --- |
| What did someone say? Seek the original interview or earnings call. For YoY headcount prefer Exa company search over Parallel companies. | [Exa](references/exa.md) · transcripts, semantic search, Library (companies, jobs, filings, macro, legal, health, science, places, podcasts), filtered Decisions, Connect |
| Is a trial recruiting now? Check the live registry. | [Parallel](references/parallel.md) · registries, shopping, travel, places, technical excerpts, PDF/JS fetch, batch enrichment |
| What was discoverable then? Search the historical index. | [Keenable](references/keenable.md) · index time differs from publication date. Also long passages and PDF/JS fetch |
| How did the app explain this? Inspect actual screens or recover the deck around a slide. | [Octen](references/octen.md) · design, images, news, SEC records, local places, fast URL lookup |
| What did this URL say then? Seek an archived copy. | [Perplexity](references/perplexity.md) · a missing snapshot leaves a gap. Also ranked search and permitted synthesis |
| What was actually posted? | [Authenticated X](references/x-routing.md) · posts, threads, Articles, trends, counts, bookmarks |

## Permissions

- **Hard limits:** Track remaining units. Before dispatch, deduct each request once, reserving the whole parallel group upfront. Count failures and rejections unless explicitly exempt. At zero or on budget denial, stop retrieval across providers and report gaps.
- Run ordinary authorised retrieval autonomously. Listed prices and tools prove neither entitlement nor success. Distinguish included use, one-time credits and authorised metering. Never assume remaining balances or coverage for upgrades, subqueries, continuations or scoring. For uncertain or unapproved extras, use an adequate authorised alternative or explain the benefit, alternatives and cost uncertainty and ask first.
- Paid agents and batches require explicit authorisation covering spend. Require confirmed cadence and cost for **any** recurring automation, including local schedules. Require specific permission for posts, replies, credit purchases and configuration changes. Budget alone never suffices.
- Without approval, including unattended runs, skip the affected operation, give options and continue permitted work. When material, contrast current options with what a verified configuration change enables.

## Routing boundaries and defaults

- Start with one provider, two for complementary evidence. Expand for concrete gaps only. Default to retrieval and assistant synthesis. Use provider synthesis or enrichment only when needed and permitted.
- Read facts directly. Skip unrequested scoring for simple lookups. Proactively score useful comparisons or triage within permissions. Otherwise retrieve and report material gaps.
  - Exa Decisions for filtered search with links.
  - Parallel `web_decisions` only when named or asked for a probability, pick among supplied options or rating on a supplied scale.
  - Perplexity Context `criteria` for 1–5 yes/no checks on supplied URLs.
- Verify subject, date, URL and passage for each requirement. Keep earlier evidence. Flag conflicts with scores. Avoid universal cutoffs. Distinguish silence, refusal, missing or malformed answers and numeric estimates like 0.50. None proves failure. Exclude only on verified disqualification. Verify every must-have before shortlisting. Separate promising unknowns.
- **Strict assistant-only synthesis (when requested):** Exclude all provider answer, agent, and decision endpoints (Exa Decisions, Parallel `web_decisions`, Perplexity `criteria`) and disable default generated output (Octen News storylines & Business cards, Keenable cards/prompted Fetch). Never imply provider prose came from the current assistant.
- Check live schema fields, nesting and types. Never assume API parity. For unfamiliar calls confirm one real lookup succeeds before parallel reuse. Recheck schema errors within budget without extra probes.
- Repeat queries or fetches only for coverage or conflicts. Resume async jobs by ID to avoid duplicate charges.
- Count syndicated copies as one source. Seek the original through a domain constraint, specialised collection or another permitted provider. If a required provider fails, report the gap without substituting unless authorised. Disclose switches.

## Evidence and reporting

- Prefer original filings, docs, transcripts and repositories. Never treat AI-answer mirrors as primary. Inspect existing passages before searching again. Read the page for scope, exceptions or missing context. When language differs across long sources, consider directing passage selection separately from retrieval. Check JS bodies for empty shells and try permitted Parallel/Keenable Fetch or Octen `mode: "advanced"`.
- Stop when evidence suffices or further work is unlikely to change the answer. Report unresolved conflicts.
- For changing facts, check freshness/cache controls and keep publication, reporting-period, and retrieval dates distinct.
- Verify translated list filters did not add or drop criteria. Collect public professional fields when requested; avoid private contact details or sensitive personal data.
- Cite primary links. Credit only completed contributions. Briefly explain material gaps or an unusual source that changed the answer. For detailed provenance, async work or audits see the [reporting checklist](references/reporting-checklist.md).
