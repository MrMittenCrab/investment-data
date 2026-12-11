# Investment Data — Research Memory Rules

**Standard:** v1.0 · 11 December 2026 (initial archive-backed migration; full recoverability tests outstanding)

**Objective.** Preserve the minimum sufficient research context from which a new investigator can recover, verify, revise and present previous investment models and pitches without the originating conversations. Optimize retrieval cost and intellectual continuity, not the appearance or executability of the storage file.

**Applicability.** Read this README and `schema.json` before creating, recovering or revising investment research records. Apply Neo16 Financial Modeling Rules to the financial investigation and the Text Editorial Rules to presentation. Once adopted, this standard replaces only the repository path, storage format, and persistence procedure in Neo16 Rule 2 (Model Continuity); its requirements for mathematical continuity, validation and evidence preservation remain in force. It does not supersede other modeling requirements or require HTML as a storage format.

**Priority.** Apply the following rules in numerical order when they genuinely conflict, subject to factual accuracy, mathematical validity, logical consistency, source fidelity and authorization. Priority does not excuse failure of another applicable test. Record Pass only when observable evidence establishes the applicable conditions; otherwise record Fail, Unverified or Not Applicable. A schema-valid record is not thereby a validated financial model.

## 1. Recoverability Rule

Preserve the smallest sufficient record of each economically or financially material model. Preserve its question, causal mechanism, mathematical relationships, assumptions, definitions, units, time basis, computational dependencies, decision-relevant outputs, sources and limitations. Include nontrivial conventions, branches, boundary conditions, scenario construction, allocation and timing where their omission changes results. Distinguish known inputs from results and unresolved variables.

An equation, ordered pseudocode or concise methodological description is preferable to full implementation code when sufficient. Where exact reconstruction depends on code, historical datasets or a complex algorithm, retain an immutable reference to the native artifact with a precise locator and necessary execution instructions. Preserve that artifact in accessible private storage. Do not replace an exact calculation with a plausible interpretation or invent missing inputs. Retain incomplete records with explicit limitations and `unverified` validation.

**Acceptance test.** Starting from the JSON and its referenced dependency closure, reconstruct the original material outputs without the originating conversation; reproduce numerical results within stated tolerances, including representative alternate inputs or edge cases when material. Compare with the original artifact. Record missing dependencies, unperformed tests and discrepancies; never infer reproduction from agreement with one target alone.

## 2. Continuity and Identity Rule

Retrieve the current ticker records and relevant historical revisions before creating or changing models or pitches. Use a stable, descriptive lowercase hyphenated record ID for each distinct analytical object. Preserve the ID through renames and revisions of that object. Assign a new ID to genuinely different mechanisms or simultaneously maintained alternatives; link to related records and explain their relationship. Do not overwrite a distinct model merely because it addresses the same question.

Each record has a positive integer `rev` and an information cutoff `as_of`. Begin at 1 on initial encoding; separately identify original version labels in `change`, sources or text. For a substantive update, increment `rev` by exactly one, set `previous` to the full Git commit SHA containing the preceding revision at its canonical path, and state the material change, its rationale and its quantified effect where available in `change`. Preserve earlier records in reachable Git history. Amend `status` explicitly when adopting, superseding or rejecting a model; keep rejected and superseded models recoverable. Do not delete or silently rewrite historical research, force-push protected history, or reuse identifiers. Do not duplicate entire past snapshots in the current JSON merely to preserve revisions.

Maintain one `principal` per ticker file when a principal model or pitch has actually been adopted; otherwise use null. A principal must identify an extant record of the appropriate type with `status: "adopted"`. Adoption is not synonymous with validation. Do not promote a recovered historical model merely because it was the latest version.

**Acceptance test.** Resolve every revision's predecessor, compare changed mechanisms, inputs and outputs with the prior revision, reconcile material differences and verify that rejected and superseded findings remain recoverable. Check that a fresh investigator can identify the selected model, decision criteria and relevant alternatives. Confirm that no unrelated record was lost.

## 3. Evidential Integrity Rule

Classify numerical and textual values as `reported`, `observed`, `estimate`, `assumption`, `derived`, `reverse-solved` or `unknown`. Record the source of material factual inputs and the reasoning or evidence supporting assumptions. Use `null` only for genuinely unknown values, never zero, an empty string or an invented proxy. Specify currency, scale, unit, period, scenario, accounting basis and definition as necessary to disambiguate the value. Preserve full meaningful precision and distinguish a rounded display figure from the calculation input.

Register material sources once per file under `sources`; cite their IDs at the narrowest useful level. For external documents, record URL and exact page, table, filing item or other locator; include date where material. For original research artifacts, record repository, immutable commit SHA, path and locator (including ZIP member, row, cell or function where applicable). An external URL alone is not an immutable snapshot; retain an original or permissible extract if future recovery depends on it. Do not claim that a historical citation was freshly verified unless it was. Do not store confidential or licensed datasets contrary to access rights.

**Acceptance test.** Trace material factual values and assumptions to their specific evidence or rationale. Verify date, units and accounting basis, distinguish estimates from reported facts, and resolve source IDs and archival locators. Identify missing or contradictory evidence without silently reconciling it.

## 4. Referential Integrity and Model Primacy Rule

The model file owns calculations; the pitch file owns investment interpretation, decision criteria, evidence and postmortems. A pitch may contain material empirical evidence, but must reference model outputs rather than maintain a second implementation of the same calculation. Place a datum in the record where it is authoritative and reference it elsewhere. Preserve the pitch's decision horizon, reference price/date, benchmark, return/risk thresholds, catalyst, conditions, adverse outcomes and disconfirming evidence where consequential. Distinguish a conditional scenario, recommendation, historical result and realized transaction.

Reference a record by `kind`, `id`, `rev` and, if needed, `ticker`, `commit`, `output`. With `commit` omitted, resolve against the working snapshot; if the exact revision is no longer current, follow its `previous` chain at the same canonical path. Pin a known historical revision to an immutable commit when this improves recovery. A reference with a commit must resolve to exactly that version; never fall back to a newer model. A numerical input referring to another record uses `{"ref": { ... }}` with an `output` key and inherits the referenced value's meaning and unit. Do not silently reuse a superseded output. When an upstream revision changes, examine all affected dependent records; explicitly revise and reproduce them, preserve their historical references, or mark the integration unresolved. No cyclical computational dependencies.

**Acceptance test.** Resolve all links, including cross-ticker, historical and output references, and verify unit compatibility and dependency order. Trace material pitch claims to identified evidence or model outputs; verify that the model is not altered merely to satisfy a desired narrative and that historical pitches retain the original information set.

## 5. Economy Rule

Retain an item only when omission would materially impair recovery, interpretation, validation, revision or the investment decision. Prefer equations over boilerplate code, key numerical benchmarks over full derived sensitivity grids, and references over duplicate data. Preserve the economic rationale and rejected hypotheses where they prevent repeated investigation. Keep every material assumption or condition that changes computation or interpretation. Never compress or encode canonical JSON so that an investigator cannot inspect it directly.

Exclude HTML/CSS, presentation scripts, chart styling, repeated prose, incidental intermediate calculations, entire conversation transcripts and original binaries from routine context. Retain native artifacts separately when necessary under Rule 1. Generate HTML, Excel, Python or other outputs on demand. Use one canonical file per ticker per component by default. Split only when measured retrieval cost warrants it, after defining stable locators and an explicit migration of references; do not introduce deeper directory trees speculatively. Before retrieval, identify the relevant ticker and records; retrieve the principal, directly relevant records and required dependency closure rather than an entire repository or archive.

**Acceptance test.** Remove or replace each substantial block and assess the consequent loss of reconstruction or decision context. Eliminate duplication and irrelevant implementation detail. Compare actual record size and scoped retrieval effort with the original representation; verify that reduced context still reconstructs the selected model. Do not certify a compression ratio for work not migrated.

## 6. Representation Rule

Use strict UTF-8 JSON conforming to the common `schema.json` (JSON Schema Draft 2020-12). Reject duplicate keys, nonfinite numbers, unknown fields and unsupported schema versions. Store one model record per stable key in `model/<TICKER>.json` and pitch/evidence/review records in `pitch/<TICKER>.json`. Both use the same envelope and value/reference conventions. Omit optional fields when they do not contribute. Use stable IDs for record, value and source keys, not positional array indices. Use native numbers rather than numeric strings. For percentage inputs choose an explicit unit (`fraction` or `%`) and use the corresponding conversion in equations. Use compact, reviewable formatting with logical field boundaries; do not minify whole files onto one line.

**Acceptance test.** Parse strictly, validate against the checked-in schema and perform semantic checks in Rules 1–5. Exercise valid and invalid examples, revision transitions and dangling references. Check that every retained record is directly readable by a new investigator.

## 7. Validation and Commit Rule

For each new or revised model, distinguish schema validity, numerical reproduction, empirical validity and adoption. `validation.status` is `unverified`, `reproduced`, `pass` or `fail`. `reproduced` means specified material calculations were reproduced against an identified original or benchmark; `pass` means every applicable financial-model acceptance test has supporting evidence, not merely an arithmetic match. State the test scope, evidence, exceptions and tolerance in `validation.evidence` and material `limits`. Revalidate affected downstream calculations and pitch claims.

Read the latest Git head before editing. Stage only the authorized changes, compare with the previous record, check revision increments, schema validity, reference closure, source integrity, material output reconciliation and adoption status. Commit model and affected pitch changes together where possible; use an informative commit message identifying ticker, IDs, revisions and purpose. Protect concurrent changes (fast-forward or expected-head check); on conflict re-read and reconcile rather than force-push. Fetch committed files and verify content before reporting persistence. When repository access is unavailable, return the proposed JSON and explicitly state that it is uncommitted. Never report a proposed change as a commit.

**Acceptance test.** Inspect the diff, validation results, commit identity and re-fetched content; verify unchanged records are preserved and references remain valid. Reject stale writes, malformed JSON or unresolved material discrepancies. If validation remains incomplete, retain the record as historical or candidate with the actual status.

## 8. Migration and Archival Rule

Treat migration as a distinct operation. Inventory original repositories and immutable heads; preserve original commits and native artifacts before transforming content. Map every legacy source to its new record IDs or an explicit retained archive locator with a reason. Distinguish exact transfer, condensed reconstruction, duplicate, unresolved and genuinely absent material. Do not discard the original merely because one output matches. Reconstruct chronological revisions only where the original state can be established; use source-backed historical IDs or mark incomplete lineage otherwise. Preserve full original repository histories on archival branches and retain the old repositories until every material record and reference has been verified. Migration does not authorize a new investment rating or the adoption of an old model.

**Acceptance test.** Compare inventory, commit heads, source-to-record mappings, model outputs and investment claims with originals. Verify complete retention of originals, recovery of representative prior revisions and all material dependencies, and no accidental loss of data. Switch authoritative usage only after the migrated scope passes; mark uncompleted scopes explicitly.

---

## Canonical schema v1

### Repository layout

```text
investment-data/
  README.md
  schema.json
  model/
    WIX.json
    ODFL.json
    3382.T.json
  pitch/
    WIX.json
    ODFL.json
    3382.T.json
```

On the new repository's `main`, only the README, schema and canonical records are required. Do not add generated HTML, raw-data directories, notebooks or renderer projects by default. Archive branches preserve original histories independently of main. Keep the repository private. Local path: `~/Documents/Developer/investment-data/`.

### Envelope (both components)

| Key | Meaning |
|---|---|
| `schema_version` | Required integer `1`. |
| `ticker` | Required canonical security identifier matching filename, including exchange suffix where needed. |
| `kind` | Required `model` or `pitch`; must match directory. |
| `principal` | Required stable record ID or null. |
| `records` | Required map from stable IDs to current records. |
| `sources` | Optional map from stable source IDs to source definitions; omit if empty. |

### Common record

| Key | Meaning |
|---|---|
| `type` | `model`, `evidence`, `pitch` or `review`; model file permits model/evidence, pitch file permits pitch/evidence/review. |
| `rev`, `as_of`, `title`, `status` | Required revision, information cutoff (YYYY-MM-DD), concise title and adoption status (`candidate`, `adopted`, `superseded`, `rejected`, `historical`). |
| `method` | Required for model: ordered equations, algorithm, conventions and consequential conditions, or a precisely located implementation with enough instructions to recover it. |
| `inputs`, `outputs` | Required for model: keyed values or input references; outputs are literal benchmarks. Evidence may contain outputs. Pitch/review may record nonduplicated facts. |
| `text` | Required for pitch/review; optional for other records where needed. State the analytical finding and interpretation. |
| `links` | Optional exact model/evidence/pitch/review references. Pitch/review requires links or sources. |
| `sources`, `limits` | Optional source ID list and material limitations. Required in substance wherever evidence or uncertainty matters. |
| `validation` | Required for model: status and evidence. Optional for other records where useful. |
| `previous`, `change` | Required from rev 2: previous commit SHA and concise revision rationale/financial effect. `change` may appear in rev 1 to identify initial legacy encoding. |

An evidence record must contain text or outputs. A pitch can be one coherent record or several distinct thesis propositions; do not subdivide arbitrarily. A review preserves subsequent evidence and adjudication with its own cutoff date; link to the original pitch rather than rewrite it with hindsight.

### Values and references

A literal value contains `value`, `unit`, `basis` and `class`; optional `sources` and absolute numerical `tolerance` (in the stated unit). Values may be scalars or compact arrays/tables. State column definitions, order and any mixed units in `basis`; do not store an unlabeled array. A literal `unknown` has null value and a meaningful basis. Any variable referenced by a formula must be defined in inputs, outputs, ordered method or a resolvable dependency. For a model test, select tolerances before comparing; use enough precision for reproduction.

```json
{"value":350,"unit":"USDm","basis":"FY2027 adjusted FCF stress input","class":"assumption","sources":["original-model"]}
```

An input reference contains only `ref`. A link has required `kind`, `id`, `rev` and optional `ticker`, `commit`, `output`. `ticker` defaults to the containing ticker. `output` is mandatory inside an input `ref` and optional in a general `links` entry. The `commit` refers to this unified repository; external native artifacts instead use `sources`. Do not rely on mutable branches or on a current record with the wrong revision.

```json
{"ref":{"kind":"model","id":"guidance-stress","rev":1,"output":"target-price"}}
```

Source definition: `locator` plus either `url` or the triplet `repo`, `commit`, `path`; optional `as_of`. Repository is owner/name; commit is a full 40-character SHA. Use a new source ID if the underlying source changes materially. Preserve old source definitions in the corresponding historical snapshot.

The schema controls shape; it cannot establish source truth, filename identity, revision-chain correctness, graph acyclicity, external artifact availability, numerical reproducibility or sufficiency of a model. Apply the operative tests separately. No custom expression interpreter or rendering engine is mandated. A chatbot may implement the equations in a language suited to the task.

### Routine agent workflow

1. Read this README and schema; retrieve `model/<TICKER>.json` and the relevant pitch records from the observed Git head.
2. Identify the principal and relevant model IDs; follow only necessary references and predecessors. Retrieve original artifacts only when required.
3. Calculate or investigate using the chosen tool; reproduce unchanged mechanics before revising them. Record material new models or changes and the investment implications.
4. Validate JSON, reference closure, source basis, model outputs, historical revisions and adoption status. Reconcile dependent records; commit and re-fetch.
5. Generate requested HTML or other views from the retrieved records and validated calculations; the view is disposable, not a second source of truth.

Suggested commit message: `WIX guidance-stress r2: revise persistence; reconcile conditional exit`.

---

## One-time migration plan (audited 11 December 2026)

The two original private repositories contain 77 files at the audited heads. Both original histories are preserved on `legacy-model` and `legacy-pitch`; initial compact migration of all three tickers is committed on `main`. The following bootstrap instructions are retained for recovery/reference, not for repetition. Full recoverability acceptance remains outstanding.

| Legacy repository | Observed main commit | Inventory |
|---|---|---|
| `MrMittenCrab/model-data` | `4d0bdfbe1b936f155a3368d3c792a74e0b7598d4` | 7 files: 3382.T (1), ODFL (3), WIX (3) |
| `MrMittenCrab/pitch-data` | `b82c67e2e8f17fe01f3f44bd6df56cdc35435049` | 70 files: 3382.T (14), ODFL (54), WIX (2) |

Create a **new private** `MrMittenCrab/investment-data` repository. Do not rename, delete or force-push either existing repository. Import the two original commit graphs into new branches `legacy-model` and `legacy-pitch` without rewriting history. Use a separate clean `main` for canonical files. This avoids contaminating ordinary agent context with large legacy files while preserving exact historical commits, paths and binary artifacts. Existing repositories remain accessible as sources during migration. Ensure the GitHub connector has permission to read and write the new private repository.

### Bootstrap on macOS

Download the standard bundle and extract it into `~/Downloads/investment_data_standard/`. The following commands assume Git, an authenticated GitHub CLI (`gh auth login`) and a new empty destination repo; if the repo exists or the local folder already contains work, inspect it before proceeding. The `gh repo create` command requires explicit access and creates a private repository. If not using the CLI, create the empty private repository in GitHub's interface and skip that command.

```bash
# Check authentication first.
gh auth status
# Run only if the new repository does not yet exist.
gh repo create MrMittenCrab/investment-data --private

mkdir -p ~/Documents/Developer/investment-data
cd ~/Documents/Developer/investment-data
git init -b main
git remote add origin https://github.com/MrMittenCrab/investment-data.git
cp ~/Downloads/investment_data_standard/README.md ./README.md
cp ~/Downloads/investment_data_standard/schema.json ./schema.json
git add README.md schema.json
git commit -m 'Establish investment research memory standard v1'
git push -u origin main

# Preserve original histories, not just the latest file contents.
git fetch https://github.com/MrMittenCrab/model-data.git main:refs/heads/legacy-model
git fetch https://github.com/MrMittenCrab/pitch-data.git main:refs/heads/legacy-pitch
git rev-parse legacy-model legacy-pitch
# Compare with the two observed commits above; if either changed, re-inventory before migration.
git push origin legacy-model legacy-pitch
git ls-remote --heads origin
```

Check that `legacy-model` and `legacy-pitch` resolve to the expected source heads, and inspect `git ls-tree -r legacy-model` and `git ls-tree -r legacy-pitch`. The existing archive ZIP and all historical paths should be preserved. Keep legacy branches reachable and protect them against deletion/force-push. Original commit SHAs remain valid in those branches. Keep original source references to the old repos until links are explicitly migrated and verified. Do not assume access to the new branches from the chatbot before testing it.

### Migration order and verification

| Scope | Source | Target |
|---|---|---|
| WIX | `WIX.json`, v0.15 index/ZIP, 2 pitch JSONs | `model/WIX.json`, `pitch/WIX.json` |
| ODFL | `ODFL.json`, `ODFL_M37.json`, `ODFL_M38.json`, 54 pitch JSONs | `model/ODFL.json`, `pitch/ODFL.json` |
| 3382.T | `3382.T.json`, 14 pitch JSONs | `model/3382.T.json`, `pitch/3382.T.json` |

Migrate WIX first, then ODFL and 3382.T. For each ticker, create a compact migration mapping in a retained record or migration commit artifact, covering each original file and each material model/evidence unit. Preserve original versions through reachable commits; verify representative historical revisions, exact material outputs and dependencies, not simply the target price. Validate against the shared schema, review for omissions and commit the two complete ticker files together. Until then, use the original repository as authoritative for the unmigrated scope. Do not copy the partial examples into canonical paths as if they represented the entire ticker.

After all three tickers are accepted, revise the stored Neo16 Rule 2 to point to `investment-data/model/<TICKER>.json` and `investment-data/pitch/<TICKER>.json`, reference this standard, and retain the original mathematical continuity/validation duties. Only then consider making the original repositories read-only; deletion is unnecessary and not authorized here.

## Pilot evidence and limits

The downloadable standard bundle contains two examples, `examples/model/WIX.json` and `examples/pitch/WIX.json`. They cover only the original v0.15 conditional guidance stress submodel and a corresponding historical pitch decision. Both validate against the schema; five malformed examples (missing predecessor, unknown non-null input, missing method, wrong component type, extraneous field) were rejected. Their source IDs and current-snapshot cross-record links resolve. Recomputed original full-precision reference exit ($77.0265887270), guidance-only exit ($69.4906763421) and stressed target ($43.9706186227); reference and target matched the original archived CSVs within 1e-10 USD/share. Sequential re-rating accounts for 77.2025678% of the reference-to-target decline. This is not empirical validation, a new rating, or proof that all Wix models can be reconstructed from the sample. Upstream calculations are referenced to the original ZIP. Complete history traversal and full-ticker migration have not been tested. At the time of the pilot, no GitHub changes had been made. The migration status below supersedes that historical statement; neither original repository nor the Neo16 rules have been altered.


## Migration status — 11 December 2026

Initial archive-backed registration is complete for WIX, ODFL and 3382.T. The six canonical files are now present on `main`. The legacy histories remain reachable at their original heads. This is a compact, source-linked migration, not a declaration that all original computations are recoverable without consulting their dependencies.

| Ticker | Model records | Pitch records | Migration commit | Validation scope |
|---|---:|---:|---|---|
| WIX | 24 | 8 | `0da869386548726e67ab3f69fb2b9e05f37a023c` | Guidance stress target reproduced; all 25 prior HTML modules mapped; original Python pipeline and archive retained. |
| 3382.T | 9 | 15 | `989fa5dab3aef1e675afcbf91fb3c69b2f29a1e6` | All eight modules and 14 exhibits mapped; two completion-probability threshold checks reproduced. |
| ODFL | 39 | 56 | `5cff52864481f4c200cc4d5c4f5dd268384097a3` | M01–M38 and all 54 exhibits mapped; 13 selected CAPM, decision boundary, Part B/C reconciliation, OLS and two-carrier share checks passed. |

All six files were checked against schema constraints and read back from their commits. Original datasets, detailed output grids and source implementations remain at pinned legacy locators where not inlined. ODFL M06, M09, M15, M16, M17, M28 and M32 have benchmarks not inlined; WIX v07-valuation, v07-comparables and v07-risk also require additional extraction. ODFL scalar units were selected from legacy field names where reasonably identifiable; exact original units, definitions, classification and scenario basis must be reviewed against the referenced source before reuse. Relevant model links on pitch exhibits are contextual links, not proof of the exact generation version. Historical workbook/HTML availability and full executable replay remain incomplete. Do not promote any model or pitch to a validated principal based on this migration. Keep both legacy branches and original repositories; use compact records as retrieval entry points and original sources for unmigrated detail. Neo16 Rule 2 has not yet been revised.
