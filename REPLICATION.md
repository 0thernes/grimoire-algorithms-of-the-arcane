# Replication protocol

How anyone can reproduce the verified static-site, catalog, adapter, bibliography, and hygiene audits of GRIMOIRE (`0.9.13-local`) on a clean clone. (Build Standard B43, B44.)

## Requirements

- Hardware: Any standard CPU, >= 512 MB RAM.
- OS: Windows, Linux, or macOS.
- Toolchain: Node.js 20+ (tested on Node `v25.8.2`) for audit scripts; any modern browser + static HTTP server (`python -m http.server`) to run the interactive atlas.

## Steps

```bash
git clone https://github.com/0thernes/grimoire-algorithms-of-the-arcane.git
cd grimoire-algorithms-of-the-arcane
node tools/audit-bibliography-ledger.mjs
node tools/audit-language-catalog-adapters.mjs
node tools/audit-pages-artifact.mjs
node tools/audit-requirement-evidence.mjs
node tools/audit-repo-hygiene.mjs
```

To inspect the live browser application locally:

```bash
python -m http.server 8123 --bind 127.0.0.1
# Open http://127.0.0.1:8123/
```

## Expected results

| Command | Expected outcome | Tolerance | Typical runtime |
|---|---|---|---|
| `node tools/audit-bibliography-ledger.mjs` | `recordCount: 1000`, `filledCitationSlots: 0`, `issues: 0`, exit 0 | Exact | < 1 s |
| `node tools/audit-language-catalog-adapters.mjs` | `languageCount: 50`, `adapterFiles: 50`, `adapterCells: 50000`, `issues: 0`, exit 0 | Exact | < 2 s |
| `node tools/audit-pages-artifact.mjs` | `version: "0.9.13-local"`, `plannedCells: 50000`, `verifiedCells: 103`, `issues: 0`, exit 0 | Exact | ~2 s |
| `node tools/audit-requirement-evidence.mjs` | `requirements: 17`, `issues: 0`, `openItems: 2`, exit 0 | Exact | < 1 s |
| `node tools/audit-repo-hygiene.mjs` | `verifiedCells: 103`, `issues: 0`, exit 0 | Exact | ~1 s |

## Reporting

Open an issue on GitHub with your OS, Node.js version, and command output, classified as `bug`, `error`, or `problem`.

## Replication log

| Date | Who (person or independent agent) | Machine and OS | Version | Outcome | Link |
|---|---|---|---|---|---|
| 2026-11-27 | Automated hardening audit agent | Windows x64, Node v25.8.2 | 0.9.13-local | Pass: all 5 Node audit scripts exit 0 with 0 issues (`1000` records, `50` languages, `50000` adapter cells, `103` ledger-verified cells) | `output/repo-hygiene/repo-hygiene-summary.json`, `output/pages-artifact/pages-artifact-audit-summary.json` |
