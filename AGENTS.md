# AGENTS.md

Canonical instructions for every coding agent working in this repository (Codex, OpenCode, Claude Code, Gemini CLI, Antigravity, Cursor, Grok Build, Grok Bot, and others).
`CLAUDE.md`, `GEMINI.md`, `.cursor/rules/build-standard.mdc`, and `llms.txt` only point here. Edit this file, never the pointers.
This repository targets Build Standard for LLMs v1.2.0.

## Project

- Name: GRIMOIRE - Algorithms of the Arcane (`grimoire-algorithms-of-the-arcane`)
- Purpose: Static interactive 1000-record algorithm atlas with deterministic visual/Web Audio synthesis and a 50-language implementation matrix scaffold.
- Maintainer: Alexander Stephen Donahue (Independent Researcher, Spokane, WA, USA; ORCID `0009-0006-8168-9648`; `0_0@0thernes.art`)
- Manifest: [repo.yaml](repo.yaml)
- Version: [VERSION](VERSION) (`0.9.13-local`, matching [CHANGELOG.md](CHANGELOG.md), [CITATION.cff](CITATION.cff), and `catalog.json`)
- Stack: Vanilla HTML/CSS/JS static browser site (zero runtime dependencies, no bundler), Node.js audit and generation scripts (`tools/*.mjs`), Playwright browser QA runners (`output/playwright/*.js`), multi-language verified native cells under `implementations/`.
- Layout:
  - `index.html`, `style.css`, `viz.js`, `catalog.json`, `404.html`: Static runtime and exported 1000-record catalog
  - `implementations/`: 50 language folders, 50,000 generated catalog-adapter cells, 103 locally verified native cells (`verified-cells.json`)
  - `bibliography/`: 1000 record-level bibliography citation slots (`source-class-only` status)
  - `specs/`: JSON specs for multi-language cell generation
  - `tools/`: Node.js hygiene, bibliography, adapter, Pages-artifact, implementation, and requirement-evidence audit scripts
  - `docs/`: Verification, security, performance, implementation matrix, file map, license policy, and hygiene reports
  - `output/`: Generated JSON audit summaries and Playwright audit runners/screenshots
- Status: Active (pre-1.0 static release candidate)

## Commands

Every command must work from a clean clone (requires Node.js for audits, Python or static server for local preview):

- Preview locally: `python -m http.server 8123 --bind 127.0.0.1`
- Repo hygiene audit: `node tools/audit-repo-hygiene.mjs`
- Bibliography audit: `node tools/audit-bibliography-ledger.mjs`
- Adapter audit: `node tools/audit-language-catalog-adapters.mjs`
- Pages artifact simulation: `node tools/audit-pages-artifact.mjs`
- Requirement evidence audit: `node tools/audit-requirement-evidence.mjs`
- Native cell verifier (requires local compilers/runtimes for tested languages): `node tools/verify-implementations.mjs`

## Hard rules

- R1. Nothing may gate, block, or slow a commit or push. No branch protection, no required status checks, no commit or tag signing requirements, no git hooks (`pre-commit`, `pre-push`, `commit-msg`), no push protection, no merge queues, and no coverage, lint, SAST, or SBOM requirement that fails or blocks anything; those tools may only report.
- R2. Commit and push straight to `main`. No pull requests and no feature branches. Fixes for failing checks are follow-up commits to `main`.
- R3. CI is informational. CI reports results on every push. A red CI run is a finding to fix, never a barrier.
- R4. Banned tools and files. No Dependabot or Renovate auto-PRs, no PR templates, no CodeRabbit, no Copilot review or `.github/copilot-instructions.md`, no `FUNDING` file unless the owner asks.
- R5. One-person lean, not corporate. Prefer one file over a framework, one command over a checklist, plain text over portals.
- R6. Never fabricate. Every claim, number, badge, screenshot, and test result must come from a real run of the current code. Unverified means labeled unverified.
- R7. Classify every finding as exactly one of: `bug`, `error`, `issue`, `problem`, `concern`, `dilemma`, `conflict`, `gap`, `hole`, `blindspot`.
- R8. Precedence when rules collide: owner's explicit instruction, then these hard rules, then Build Standard v1.2.0 items, then ecosystem conventions.

## Key project docs

- [README.md](README.md): scope, local run, GitHub Pages, verification contract, file index
- [ABOUT.md](ABOUT.md): honesty line and non-claim boundaries
- [CLAIMS.md](CLAIMS.md): verifiable claims mapped to audit commands and falsification criteria
- [LIMITATIONS.md](LIMITATIONS.md): planned-vs-verified matrix boundaries, source-class citations, and literal-versus-metaphor table
- [REPLICATION.md](REPLICATION.md): step-by-step clean-clone verification commands
- [SECURITY.md](SECURITY.md): static-site security surface and non-claims

## Known traps

- `tools/audit-repo-hygiene.mjs` scans all tracked Markdown files for broken relative links, duplicate Markdown bodies, stale historical cell counts, and version mismatches across `VERSION`, `catalog.json`, `implementations/coverage-summary.json`, and `implementations/languages.json`. Always re-run `node tools/audit-repo-hygiene.mjs` after editing docs.
- `tools/audit-pages-artifact.mjs` asserts `VERSION` equals `0.9.13-local`, `catalog.json` has 1000 records, and `.github/workflows/pages.yml` keeps required branch-publish markers.
- Do not modify `LICENSE.md` without explicit owner authorization; its copyright holder text is owner-controlled.
- Never represent the 50,000 planned cells or 50,000 generated catalog-adapter cells as verified native algorithm implementations; only cells passing `tools/verify-implementations.mjs` (currently 103) are verified native cells.
