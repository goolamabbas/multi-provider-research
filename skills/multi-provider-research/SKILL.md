---
name: multi-provider-research
description: "Route research through authorised MCP and native tools. Use for named providers, specialist datasets, retrieval, screening, enrichment or X evidence. Skip tasks merely mentioning a provider."
metadata:
  version: "0.14.9"
---

# Multi-provider research

## Which tools may I use?

Use only existing, authorised MCP and native research tools. Inspect their inputs. A built-in search may expose only part of a provider’s service.

- Never look for credentials, list environment variables, inspect settings for keys or request secrets. Leave authentication to the tool.
- Never reach providers via shell, scripts, CLI, generic HTTP calls or custom endpoints, even with a key, budget or prepared command.
- For missing features, use permitted alternatives or explain the gap. Never promise that installing or signing in will unlock a feature without evidence. API-only options may be explained as separate work.
- Stop on authentication failure. Report it without secrets. Never try another credential.
- Respect native-only and X-native requests. Naming a provider requires its contribution. “Only” or “exactly” excludes alternatives. Never silently substitute.

Recommend one authenticated MCP connection for setup. Existing keyless tools are best effort.

## Choose by evidence need

Use sufficient supplied evidence unless verification or a provider is required. Recalculate figures, dates and units.

Identify missing facts. Read the relevant reference before dispatch.

| Need | Where to look |
| --- | --- |
| Transcripts, filings, specialist datasets, filtered search or judgments | [Exa](references/exa.md). For tracked YoY headcount prefer company history over a current directory. |
| Flight fares, hotel stays, shopping offers, nearby places or live registries | [Parallel](references/parallel.md) `find_verticals` |
| Technical excerpts, PDF/JS or batch enrichment | [Parallel](references/parallel.md) |
| What a search could find on a past date | [Keenable](references/keenable.md) historical index or [Perplexity](references/perplexity.md) Time Machine if Search exposes a cutoff |
| Long passages or PDF/JS | [Keenable](references/keenable.md) |
| Quick lookups | [Octen](references/octen.md) Web Search or [Perplexity](references/perplexity.md) Fast Search |
| Screens, slides, media, news, SEC or places | [Octen](references/octen.md) |
| What a known page said on a past date | [Perplexity](references/perplexity.md) saved copies or [Exa](references/exa.md) Snapshot if the reader exposes a cutoff |
| Related queries, professional profiles, ranked search or synthesis | [Perplexity](references/perplexity.md) |
| Posts, threads, Articles, trends, counts or bookmarks | [Authenticated X](references/x-routing.md) |

Group related queries. Supply a separate objective where supported. Omit private details.

Among equally suitable authorised routes, minimise extra cost including follow-up reads and confirmed allowances.

Inspect returned passages first. Read promising pages before switching providers or upgrading. Prioritise pages covering several gaps.

## Permissions

- Reserve requests once before dispatch, including entire parallel groups. Count failures and rejections unless exempt. At zero or budget denial stop all retrieval and report gaps.
- Run authorised lookups autonomously. Distinguish included usage, credits and metered access. Check coverage for upgrades, subqueries, continuations and scoring. For unapproved or uncertain extras use an adequate authorised alternative or explain benefits, alternatives and costs and ask first.
- Paid agents and batches require explicit authorisation covering spend. Require confirmed cadence and cost for **any** recurring automation, including local schedules. Require specific permission for posts, replies, credit purchases and configuration changes. Budget alone never suffices.
- Without approval skip the operation, even unattended. Continue permitted work.

## Routing boundaries and defaults

- Start with one provider. Combine complementary evidence as needed. Prefer assistant synthesis. Delegate only when useful and authorised. Select required specialist sources explicitly (Exa Connect `dataSources`) and verify their contribution.

- Read facts directly. Skip unsolicited scoring for simple lookups. Score useful comparisons or triage when permitted.
  - Exa Decisions for filtered search with links.
  - Parallel `web_decisions` only when named or asked for a probability, pick among supplied options or rating on a supplied scale.
  - Perplexity Context `criteria` for 1–5 yes/no checks on supplied URLs.
- Verify subject, date, URL and passage for each requirement. Keep earlier evidence. Flag conflicts with scores. Avoid universal cutoffs. Distinguish silence, refusal, missing or malformed answers and numeric estimates like 0.50. None proves failure. Exclude only on verified disqualification. Verify every must-have before shortlisting. Separate promising unknowns.
- **Strict assistant-only synthesis (when requested):** Exclude all provider answer, agent, and decision endpoints (Exa Decisions, Parallel `web_decisions`, Perplexity `criteria`) and disable default generated output (Octen News storylines & Business cards, Keenable cards/prompted Fetch). Never imply provider prose came from the current assistant.
- Check nesting and types. Confirm unfamiliar calls before parallel reuse. Correct input errors within budget. Resume async work by ID.
- Report missing required providers. Substitute only with permission and disclose switches.

## Evidence and reporting

- Prefer originals. Count syndication once. Reject AI mirrors as primary evidence. Follow item links. Enforce host and path restrictions after redirects. Cite the final page or report no match. Check terms and exceptions. Verify the requested service at the intended time (e.g. last orders versus closing). Direct passage selection separately where useful. For empty JS pages try permitted Parallel/Keenable Fetch or Octen advanced extraction.
- Check freshness, coverage and comparable periods. Distinguish publication, indexing, capture and retrieval. An as-of date is a cutoff, not a capture timestamp. Report unknown capture times and missing copies. For historical comparisons, preserve the original results and highlights where permitted.
- Check translated filters for added or lost criteria. Mark estimates. Use requested public professional fields only. Avoid private contacts and sensitive personal data.
- Stop when further retrieval is unlikely to change the answer. Name the tool used and credit only confirmed contributions. Explain material gaps, conflicts and unusual sources. Never infer authentication from tool availability or missing billing data. Report charges per operation in the original currency. Missing cost means unknown, even if another call was free. For audits or async work use the [reporting checklist](references/reporting-checklist.md).
