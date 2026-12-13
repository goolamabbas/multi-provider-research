# Repository Instructions (`multi-provider-research`)

Standing maintenance and release rules for updating this optional routing skill.

## Packaging & Context Budget
- **Package boundary:** `scripts/package-release.py` packs only tracked files under `skills/multi-provider-research/` plus root `LICENSE`. Keep eval fixtures in `evals/behavioral-evaluations.md` and historical logs in `VERIFICATION.md`—never under `skills/multi-provider-research/references/`.
- **Stay lean:** Keep `SKILL.md` plus `references/*.md` under about 3,000 words total—durable routing judgment, task-to-provider guidance, and non-obvious operational gotchas only (no duplicated MCP schemas or probe logs).

## Neutrality, Live Docs & Parity
- **No provider rankings:** Cover **Exa, Parallel, Keenable, Octen, Perplexity**, and authenticated **X** fairly by capability and evidence need.
- **Verify live docs first:** Check current official MCP docs before changing tool names, auth boundaries, fetch/freshness parameters, or cost-gate warnings.
- **When editing install copy or companion links:** Keep `README.md` and `install.md` aligned with onboarding steps and live anchors in `../separate-intelligence-and-search/` (`README.md`, `docs/README.md`, `site/build.cjs`, `site/home-data.cjs`).

## PR & Release Workflow
- **Default ship & version bumps on green CI:** Work on a feature branch and open a PR; `.github/workflows/ci.yml` verifies version parity (`SKILL.md`, `CHANGELOG.md`, `README.md` header and ZIP/tag links, `agents/openai.yaml`), bidirectional `SKILL.md` ↔ `references/*.md` parity, ZIP packaging, SHA-256, and exclusions. Once green, squash-merge, delete the head branch, and fast-forward local `main`—pausing at a PR only when user review is genuinely needed. Because `install.md` installs from the latest **published GitHub Release** (not `main`), an authorized version bump is incomplete until you package from a clean, committed release commit, tag `vX.Y.Z` on `main`, publish the GitHub Release (`ZIP` + `SHA256SUMS`), sync the local install (per workspace `AGENTS.md`), and update live `SKILL_VERSION` across `../separate-intelligence-and-search/` (`site/home-data.cjs`, `README.md`, `docs/README.md`, `docs/research-prompts.md`).
- **Local packaging & live behavioral evals:** Run `python3 scripts/package-release.py --output /tmp/mpr-release-test && (cd /tmp/mpr-release-test && shasum -a 256 -c SHA256SUMS)` when changing packaged files or the release script (`package-release.py` lists tracked paths via `git ls-files` but reads working-tree bytes, so confirm a clean working tree before release packaging). Whenever a provider adds a new tool/vertical or routing rules change, run live behavioral checks (`evals/behavioral-evaluations.md`) on both a frontier harness (such as Codex) and an open-weight harness (such as OpenCode)—prose review alone misses live tool-routing and local-automation bypasses.
