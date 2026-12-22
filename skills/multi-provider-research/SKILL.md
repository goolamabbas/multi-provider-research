---
name: multi-provider-research
description: "Route research using Exa, Parallel, Keenable, Octen, Perplexity, or X-native tools. Use for research through a named provider, specialized datasets, batch enrichment, external source retrieval, shortlist screening, or structured yes/no/choice/score checks. Skip native-only research and tasks that merely mention a provider."
metadata:
  version: "0.14.8"
---

# Multi-provider research

Recommend one authenticated MCP connection (OAuth or API key) for setup. Use available keyless tools on a best-effort basis. Follow provider instructions and user restrictions. Respect native-only and X-native requests. “Only” or “exactly” excludes alternatives. Otherwise native tools are allowed. Never silently replace a required provider.

## Choose by evidence need

Check supplied evidence first. Recalculate figures, dates and units. Stop if sufficient unless asked to verify independently or use a provider.

Identify the missing fact. Inspect connected tools and read the relevant reference before dispatch, even when the user names no provider. Match the evidence required to fields actually exposed.

| Need | Where to look |
| --- | --- |
| Transcripts, filings, specialist datasets, filtered search or judgments | [Exa](references/exa.md). For tracked YoY headcount prefer company history over a current directory. |
| Flight fares, hotel stays, shopping offers, nearby places or live registries | [Parallel](references/parallel.md) `find_verticals` |
| Technical excerpts, PDF/JS or batch enrichment | [Parallel](references/parallel.md) |
| What a search could find then, long passages or PDF/JS | [Keenable](references/keenable.md) historical index |
| Quick lookups | [Octen](references/octen.md) Web Search or [Perplexity](references/perplexity.md) Fast Search |
| Screens, slides, media, news, SEC or places | [Octen](references/octen.md) |
| What a known page said on a past date | [Perplexity](references/perplexity.md) saved copies or [Exa](references/exa.md) Snapshot via an authorised API request or an MCP tool that exposes `snapshotAsOf` |
| Ranked search or synthesis | [Perplexity](references/perplexity.md) |
| Posts, threads, Articles, trends, counts or bookmarks | [Authenticated X](references/x-routing.md) |

Group questions that share likely sources. Keep queries focused. Where supported, give the objective separately with relevant context from earlier turns. Strip private details from outbound fields.

Among equally suitable authorised options, prefer the lowest known extra cost. Count confirmed allowances and likely follow-up reads.

Check passages across the results already returned. If a promising page could settle the remaining question, read it before upgrading or switching providers. With limited reads, prioritise pages covering several gaps.

## Permissions

- **Hard limits:** Track remaining units. Before dispatch, deduct each request once, reserving the whole parallel group upfront. Count failures and rejections unless explicitly exempt. At zero or on budget denial, stop retrieval across providers and report gaps.
- Run ordinary authorised retrieval autonomously. Listed prices and tools prove neither entitlement nor success. Distinguish included use, one-time credits and authorised metering. Never assume remaining balances or coverage for upgrades, subqueries, continuations or scoring. For uncertain or unapproved extras, use an adequate authorised alternative or explain the benefit, alternatives and cost uncertainty and ask first.
- Paid agents and batches require explicit authorisation covering spend. Require confirmed cadence and cost for **any** recurring automation, including local schedules. Require specific permission for posts, replies, credit purchases and configuration changes. Budget alone never suffices.
- Without approval, including unattended runs, skip the affected operation, give options and continue permitted work. When material, contrast current options with what a verified configuration change enables.

## Routing boundaries and defaults

- Start with one provider. Combine complementary evidence when useful. Default to assistant synthesis. Delegate synthesis or enrichment only when needed and permitted. Before dispatch, explicitly select any required specialist source in the tool arguments (e.g. Exa Connect `dataSources` for live inventory). Verify actual use in the returned sources.

- Read facts directly. Skip unrequested scoring for simple lookups. Proactively score useful comparisons or triage within permissions. Otherwise retrieve and report material gaps.
  - Exa Decisions for filtered search with links.
  - Parallel `web_decisions` only when named or asked for a probability, pick among supplied options or rating on a supplied scale.
  - Perplexity Context `criteria` for 1–5 yes/no checks on supplied URLs.
- Verify subject, date, URL and passage for each requirement. Keep earlier evidence. Flag conflicts with scores. Avoid universal cutoffs. Distinguish silence, refusal, missing or malformed answers and numeric estimates like 0.50. None proves failure. Exclude only on verified disqualification. Verify every must-have before shortlisting. Separate promising unknowns.
- **Strict assistant-only synthesis (when requested):** Exclude all provider answer, agent, and decision endpoints (Exa Decisions, Parallel `web_decisions`, Perplexity `criteria`) and disable default generated output (Octen News storylines & Business cards, Keenable cards/prompted Fetch). Never imply provider prose came from the current assistant.
- Verify live schema, nesting and types. Never assume API parity. Confirm unfamiliar calls before parallel reuse. Fix errors within budget. Resume async work by ID.
- If a required provider fails, report the gap. Substitute only with permission and disclose switches.

## Evidence and reporting

- Prefer originals. Count syndication once. Reject AI mirrors as primary evidence. Follow item links. Enforce host and path restrictions after redirects. Cite the final page or report no match. Check terms and exceptions. Verify the requested service at the intended time (e.g. last orders versus closing). Direct passage selection separately where useful. For empty JS pages try permitted Parallel/Keenable Fetch or Octen advanced extraction.
- Check freshness, coverage and comparable periods. Distinguish publication, indexing, capture and retrieval. An as-of date is a cutoff, not a capture timestamp. Report unknown capture times and missing copies. For historical comparisons, preserve the original results and highlights where permitted.
- Check translated filters for added or lost criteria. Mark estimates. Use requested public professional fields only. Avoid private contacts and sensitive personal data.
- Stop when further retrieval is unlikely to change the answer. Credit completed contributions only. Explain material gaps, conflicts and unusual sources. Never infer authentication from tool availability or missing billing data. Report charges per operation in the original currency. Missing cost means unknown, even if another call was free. For audits or async work use the [reporting checklist](references/reporting-checklist.md).
