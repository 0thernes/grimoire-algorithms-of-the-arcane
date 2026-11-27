# Limitations

Honest limits of GRIMOIRE - Algorithms of the Arcane (`0.9.13-local`). Overclaiming costs more credibility than any limitation. (Build Standard B41.)

## Not implemented / open truth boundaries

- **Native implementation matrix is 103 / 50,000 (0.206%):** Of 50,000 planned language/algorithm cells (1000 algorithms x 50 languages), only 103 cells across 7 algorithms (Boyer-Moore, Jump Consistency Hashing, Reservoir Sampling, Cycle Sort, Stooge Sort, Cocktail Shaker Sort, Knuth-Morris-Pratt) have verified native code; the remaining 49,897 native cells remain planned scaffolds. The 50,000 catalog-adapter cells are generated metadata adapters, not native algorithm implementations.
- **Bibliography slots are `source-class-only` (0 / 1000 filled record-specific citations):** `bibliography/records.json` provides 1000 citation-slot bundles, all currently at `source-class-only` status. Inventor names, first-publication years, and primary deployment claims are intentionally withheld until record-specific bibliographic verification is completed.
- **Generated cards (Volumes II–X and Vol. I apocrypha) are deterministic explanatory visualizations/sonifications**, not standalone executable reference implementations of the named algorithms.
- **Multi-language native test suite requires 16 external compilers/runtimes:** Re-running `node tools/verify-implementations.mjs` end-to-end requires local installations of Node, TypeScript, Python, PowerShell, Java, .NET (C#/F#/VB), C/C++, Fortran, Go, Ruby, Perl, Bash, and Rust.
- **Browser Playwright QA runners were not re-executed live in the 2026-11-27 pass:** Node-side static/hygiene/artifact/bibliography/adapter audits were re-executed and passed; Playwright browser summaries in `output/playwright/` date from the 2026-07-05 browser QA pass.

## Platforms

| OS | Status |
|---|---|
| Linux | GitHub Actions publishes static site to `gh-pages` (`ubuntu-latest`); Node audit scripts are POSIX-compatible |
| Windows | Node audit scripts (`audit-repo-hygiene`, `audit-bibliography-ledger`, `audit-language-catalog-adapters`, `audit-pages-artifact`, `audit-requirement-evidence`) verified locally on Windows x64 |
| macOS | Untested; static HTML/CSS/JS and Node audit scripts have no OS-specific runtime dependencies |

## Sample sizes and statistics

No statistical claims. Counts (1000 catalog records, 50 languages, 50,000 planned cells, 50,000 adapter cells, 103 verified native cells) are exact inventory counts enforced by `tools/audit-*.mjs`.

## Literal versus metaphor

| Term used | Literal meaning in current codebase | Metaphor or boundary? |
|---|---|---|
| "GRIMOIRE / Algorithms of the Arcane" | Thematic framing for a static 1000-record algorithm catalog | Aesthetic metaphor; records catalog real computer science and mathematical techniques |
| "50,000 catalog-adapter cells" | Generated JSON/adapter scaffolds mapping all 1000 records across 50 language folders | **Not** 50,000 native implementations; only 103 native cells are verified |
| "Sonification / Monster chorus" | Deterministic Web Audio oscillator synthesis derived from record metadata | Explanatory audio synthesis, not execution traces (except live sorting-state events on hand-built Vol. I sorting demos) |
| "Proof panels / Math tabs" | Structured UI tabs showing runtime API, metadata, and scheduler formulas | Documentation/inspection surfaces, not machine-checked mathematical proofs |
| "Cryptography / security records" | Explanatory catalog entries | Not a cryptographic library or production security control (see [SECURITY.md](SECURITY.md)) |

## Known issues and owner-only items

- `LICENSE.md` (and `makeLicenseFile()` in `tools/build-implementation-matrix.mjs`) references a legacy LLC name as copyright holder; modifying `LICENSE.md` is reserved for the repository owner.
- Two requirement-evidence blockers remain open in `output/requirement-evidence/requirement-evidence-summary.json` (49,897 remaining native cells and 1000 record-specific bibliography slots).

## Corrections to past claims

- **2026-11-27:** Replaced live non-LICENSE references to the legacy LLC name in `ABOUT.md`, `CITATION.cff`, `CONTRIBUTING.md`, `NOTICE.md`, `docs/LICENSE-POLICY.md`, `tools/build-implementation-matrix.mjs` (non-LICENSE outputs), and `output/playwright/implementation-matrix-audit-runner.js` with Alexander Stephen Donahue (Independent Researcher, Spokane, WA, USA; ORCID `0009-0006-8168-9648`). Standardized `CHANGELOG.md` heading for `0.9.13-local`.
