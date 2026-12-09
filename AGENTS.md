# Repository Instructions (`multi-provider-research`)

Standing maintenance and release rules for updating this optional routing skill.

## Packaging & Context Budget
- **Package boundary:** `scripts/package-release.py` packs only tracked files under `skills/multi-provider-research/` plus root `LICENSE`. Keep eval fixtures in `evals/behavioral-evaluations.md` and historical logs in `VERIFICATION.md`—never under `skills/multi-provider-research/references/`.
- **Stay lean:** Keep `SKILL.md` plus `references/*.md` under about 3,000 words total—durable routing judgment, task-to-provider guidance, and non-obvious operational gotchas only (no duplicated MCP schemas or probe logs).

## Neutrality, Live Docs & Parity
- **No provider rankings:** Cover **Exa, Parallel, Keenable, Octen, Perplexity**, and authenticated **X** fairly by capability and evidence need.
- **Verify live docs first:** Check current official MCP docs before changing tool names, auth boundaries, fetch/freshness parameters, or cost-gate warnings.
- **When editing install copy or companion links:** Keep `README.md` and `install.md` aligned with onboarding steps and live anchors in `../separate-intelligence-and-search/` (`README.md`, `docs/README.md`, `site/build.cjs`).

## PR & Release Workflow
- **Default ship on green CI:** Work on a feature branch and open a PR; `.github/workflows/ci.yml` verifies version parity (`SKILL.md`, `CHANGELOG.md`, `README.md` header and ZIP/tag links) plus ZIP packaging, SHA-256, and exclusions. Once green, squash-merge, delete the head branch, fast-forward `main`, and (for version bumps) tag, publish the GitHub Release, and sync local installs—stopping at a PR only when a change genuinely requires user review first.
- **Local packaging & live behavioral evals:** Run `python3 scripts/package-release.py --output /tmp/mpr-release-test && (cd /tmp/mpr-release-test && shasum -a 256 -c SHA256SUMS)` when changing packaged files or the release script. Whenever a provider adds a new tool/vertical or routing rules change, run live behavioral checks (`evals/behavioral-evaluations.md`) on both a frontier harness (such as Codex) and an open-weight harness (such as OpenCode)—prose review alone misses live tool-routing and local-automation bypasses.
- **When shipping an authorized version bump:** Because `install.md` installs from the latest **published GitHub Release** (not `main`), merge is incomplete until you tag `vX.Y.Z` on `main`, publish the GitHub Release with the verified ZIP and `SHA256SUMS`, sync the local install (per workspace `AGENTS.md`), and update the live version badge in `../separate-intelligence-and-search/`.
