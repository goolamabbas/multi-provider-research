# Multi-provider research

Version **0.14.9** · [Changelog](CHANGELOG.md) · [Maintainer evals](evals/behavioral-evaluations.md) · [Historical verification log](VERIFICATION.md)

A portable research-routing skill for any AI app or agent supporting the open [Agent Skills](https://agentskills.io/) standard or single-skill ZIP uploads. It selects the smallest useful set of available research providers, uses structured judgments when they help compare options or prioritize review, respects provider and synthesis restrictions, verifies source evidence, and reports material gaps.

The skill covers Octen, Keenable Search/Fetch, Exa Search/Agent/Connect, Perplexity, Parallel, and authenticated X interfaces. One provider is enough.

**Recommended setup** — Connect a provider through MCP by signing in (OAuth) or using an API key. Your account may include free searches. Check your allowance and what happens when you reach it.

Some providers also allow searches without signing in or supplying a key. The skill can use these keyless connections on a best-effort basis. Available tools and usage limits may differ.

Start with a connected provider and a copyable prompt in the [research guide](https://goolamabbas.github.io/separate-intelligence-and-search/). Install this optional skill when your assistant supports skills and you want reusable guidance for selecting and using the research tools it can reach.

**Privacy & what’s in the package:** This release contains plain-text files only (`SKILL.md`, `references/*.md`, `agents/openai.yaml`, and `LICENSE`)—zero executable code, zero scripts, zero telemetry, and no server or proxy run by the author. Your prompts and search queries stay strictly between your AI app and the search providers you connect, under their own plans and privacy policies. You can unzip the release (and verify its `SHA256SUMS`) to read every line before loading it.

## Install

### Option 1: Point-and-click ZIP upload (GUI apps, no terminal needed)

1. Download [multi-provider-research-v0.14.9.zip](https://github.com/goolamabbas/multi-provider-research/releases/download/v0.14.9/multi-provider-research-v0.14.9.zip) from the [release](https://github.com/goolamabbas/multi-provider-research/releases/tag/v0.14.9) (and optionally verify its SHA-256 against `SHA256SUMS`).
2. Upload the ZIP directly in any GUI app that accepts single-skill ZIP uploads.
   - **Claude (Web, Desktop, or Cowork — on plans that support skill uploads):** Enable **Create and edit files** under **Settings → Capabilities** (or **Organization settings → Plugins & skills** on Team/Enterprise), then open **Customize → Skills → `+` → `+ Create skill` → `Upload a skill`** and select the ZIP.
3. Toggle the skill on, start a fresh chat, and connect at least one suitable research provider separately.

### Option 2: Any app or agent with local file access

In **OpenCode, Command Code, Claude Code, Codex, ChatGPT Desktop, Cursor, Droid, Windsurf**, or any other app supporting the open Agent Skills standard, paste:

```text
Install the multi-provider-research skill for all my projects by following https://raw.githubusercontent.com/goolamabbas/multi-provider-research/main/install.md
```

Omit `for all my projects` to install only in the current project folder. The agent checks its supported skills directory and may ask for permission to write there. Provider connections are separate.

<a id="manual-installation"></a>
### Option 3: Manual folder installation

1. Download [multi-provider-research-v0.14.9.zip](https://github.com/goolamabbas/multi-provider-research/releases/download/v0.14.9/multi-provider-research-v0.14.9.zip) from the [release](https://github.com/goolamabbas/multi-provider-research/releases/tag/v0.14.9). Download `SHA256SUMS` from the same release and verify the ZIP’s SHA-256 against its entry before extracting.
2. Extract the ZIP. Its single top-level folder is `multi-provider-research/`, containing `SKILL.md`, `references/`, and `agents/`.
3. Copy the entire folder into your application’s project skills directory for use in this project, or its personal skills directory for use across projects. Consult your application's current instructions for its skills directory and discovery behavior.
4. Start a fresh task or reload skills as your application requires.
5. Connect and test at least one suitable research provider separately.

If another version is installed, back up the complete existing folder, then replace it with the complete new folder rather than merging files. Preserve local customizations separately and review them before reapplying.

The dedicated release ZIP is ready to copy. GitHub's automatically generated source ZIP instead contains the repository: install only its inner `skills/multi-provider-research/` folder. Cloning the repository uses that same inner folder.

`agents/openai.yaml` supplies optional OpenAI-specific interface metadata. Its invocation syntax is environment-specific; the plain-language example below is the portable entry point. The installed version is recorded in `SKILL.md` under `metadata.version`.

## Use

```text
Use the multi-provider-research skill.

Research question: [YOUR QUESTION]
```

State any required or excluded providers and whether provider-generated analysis is permitted. Naming a provider requires its contribution; “only” or “exactly” restricts the permitted set.

Your assistant normally reads the sources and combines the evidence. The skill uses authorised MCP connections and native research tools already in your assistant. It leaves authentication to those tools. It does not look for keys or run commands to reach a provider.

For example, a built-in search may use Exa but offer no way to retrieve last month's copy of a page. The assistant can use another permitted archive or explain what is missing. If you require Exa, it needs your permission to substitute another provider. Direct API work is separate from this skill.

Exa Agent Ultra is an optional effort for comprehensive list-building and difficult multi-source research. The skill checks available budget controls, preserves run IDs, and distinguishes limited findings from exhaustive coverage. It does not make Ultra the default or claim independently measured superiority. See [when to use Ultra](https://goolamabbas.github.io/separate-intelligence-and-search/guide/choosing-providers/#when-agent-ultra-is-worth-it) and the [budgeted deep-investigation prompt](https://goolamabbas.github.io/separate-intelligence-and-search/guide/research-prompts/#run-a-deep-multi-source-investigation-with-a-budget-check).

The skill supplies instructions. It does not install providers, supply API keys, enforce permissions, or guarantee that a named operation is available.

[Read the skill](skills/multi-provider-research/SKILL.md) for the complete routing rules.

## Guide

[Choosing research tools for your AI assistant](https://goolamabbas.github.io/separate-intelligence-and-search/guide/) — the detailed companion guide, provider reference, connection guidance, and copyable research prompts.

## License

[MIT](LICENSE). External provider services retain their own terms.

## Maintainer packaging

Run `python3 scripts/package-release.py --output /path/to/release-directory` from the repository root. The script reads the version from `SKILL.md`, packages tracked skill files plus the MIT license under one `multi-provider-research/` folder, and writes the ZIP and `SHA256SUMS`. Commit the reviewed changes before tagging and publishing the matching release. Changelog and historical verification notes remain repository documentation rather than research-time references.
