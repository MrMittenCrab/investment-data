# The Five Investment Data Rules

Objective. Preserve investment research in the smallest sufficient form from which you can reconstruct, evaluate, revise and present historical models and pitches.

Applicability. As ChatGPT, apply these rules when creating, migrating, updating or reviewing investment research in the GitHub repository `MrMittenCrab/investment-data`. The canonical records for each company are `model/<TICKER>.json` for models and `pitch/<TICKER>.json` for investment reasoning and supporting exhibits. Both conform to the repository's `schema.json`. Historical canonical records remain accessible through Git. Apply the Financial Modeling Rules to the analysis and the Text Editorial Rules to composition.

Presumption. Presume competence in finance, mathematics and programming, but no knowledge of the original conversations, investigations or deliverables.

Priority. Resolve genuine conflicts in numerical order. A subordinate rule does not justify compromising a preceding rule.

## 1. Completeness Rule

Preserve everything necessary to reconstruct each model, its material historical revisions and the material charts supporting each pitch from the canonical records alone.

Retain calculation logic, input values, definitions, units, periods, assumptions, dependencies, scenario conditions and numerical benchmarks. Preserve the reasoning, evidential status, decision criteria and consequences of material revisions, including rejected alternatives and unresolved limitations. For each material chart, retain its underlying data or reproducible generation method, series, axes, units, transformations and analytical significance.

Use internal references to share information between records and identify historical canonical versions. External sources and legacy artifacts may support verification or establish lineage; they must not supply missing reconstruction prerequisites.

**Acceptance test.** Inventory the original models, revisions and material charts. Map each to a canonical record or historical canonical version. Reconstruct every material calculation and chart using only those records and general-purpose computational tools. Compare the results with the original benchmarks using numerical tolerances specified before testing; check the original assumptions, decisions, revision differences and limitations against the reconstructed record. Pass only if every material item is accounted for and the reconstruction requires no information outside the canonical records. Record missing original material as an unresolved deficiency.

## 2. Groundedness Rule

Ground every material factual input and empirical claim in the most primary available evidence for that proposition. Prefer original filings, company disclosures, regulatory documents, official statistics and originating datasets. Use secondary evidence only when the originating evidence cannot be obtained or does not establish the proposition; record the limitation.

Identify each source independently of its URL through the issuing institution or author, title, publication date or version, relevant period and precise locator. Include a direct URL where available. Preserve the relevant observation, measurement basis and data vintage within the canonical records.

Distinguish reported facts, third-party estimates, analyst assumptions and calculated results. Establish calculations through their inputs and methods; retain the rationale for assumptions. Use previous models, pitches and conversations to establish analytical lineage, not as evidence for external facts. Preserve inherited information whose originating evidence is unavailable with its provenance explicitly unverified.

**Acceptance test.** Trace each material factual input and empirical claim to its originating evidence. Inspect the cited evidence and compare its value or statement, definition, unit, period and vintage with the record. Determine whether a more primary source establishes the proposition and document any necessary exception. Identify the cited material from its bibliographic details without relying on the URL. Trace derived results to their inputs and methods and check their classification. Pass only if every material empirical premise is supported by inspected evidence at the highest available primary-source level, and assumptions and calculations are not misrepresented as observations. Mark missing or uninspected evidence Unverified; fail unsupported attributions.

## 3. Separation Rule

Judge the record from the perspective of a competent ChatGPT instance without access to the originating conversations. Establish each model's purpose, mechanism, conventions, dependencies, historical status and significance within the record. Do not rely on knowledge acquired during its creation to supply its meaning.

**Acceptance test.** Give a separate reviewer only the canonical records, schema, applicable rules and reconstruction task. Withhold the original conversations, research artifacts and author's explanations. Require the reviewer to identify the relevant version, explain its mechanism, reproduce its material calculations and charts, distinguish its evidential and adoption status, and predict the consequences of a specified input change. Compare the interpretation and results with the original research after the reconstruction. Pass only if no material misunderstanding or missing prerequisite requires outside context. Mark the test Unverified if an isolated review cannot be performed.

## 4. Compactness Rule

Minimize the information you must retrieve and process without compromising completeness, groundedness or separation. Store each distinct fact, assumption, calculation and dataset once within its applicable version; connect dependent records through explicit references. Prefer concise equations, executable algorithms where necessary, compact data arrays and material benchmarks to duplicated prose, intermediate results and presentation code.

**Acceptance test.** Test removal, consolidation and shorter representations of substantial blocks. Measure the change in record size and information retrieved for representative research tasks. Repeat the affected preceding acceptance tests. Pass only if no identified feasible reduction improves retrieval or processing economy without sacrificing the information or functionality required by Rules 1–3. A reduction in file size alone does not establish compliance.

## 5. Accessibility Rule

Make each model, revision, dataset and chart directly identifiable, retrievable and convertible into a usable representation. Use consistent JSON structures, stable identifiers, explicit dependencies and discoverable Git revisions. Separate research storage from computation and presentation so that external tools can generate calculations, interactive HTML, PDF and Word documents without altering the canonical research.

**Acceptance test.** Validate the JSON against the repository schema. Resolve every internal reference and retrieve each required current or historical record by its identifier. Generate a static report and an interactive model or chart from the canonical records. Compare the displayed calculations, chart data, labels, units and qualifications with the stored research; change an interactive input and verify its dependent outputs. Test each additional export format for which compatibility is asserted. Pass only if retrieval, computation and the required conversions succeed without supplementing research content or compromising Rules 1–4.

## Acceptance and persistence

Record the tested Git revision, scope, evidence, numerical tolerances and judgment for each rule. Assign Pass when all applicable conditions are demonstrated, Fail when a condition is violated, Unverified when necessary evidence is missing, and Not Applicable when the triggering condition is absent. Correct failures, repeat affected tests and verify the committed records by retrieval. Do not designate a migration or revision complete while a material test fails or remains unverified.

## Storage contract — schema version 2

Use `model/<TICKER>.json` and `pitch/<TICKER>.json`. The `records` map is the lookup index; `payload` contains self-contained structured inputs, algorithms, results and exhibit data where the original schema's typed scalar fields are insufficient. Retain original field names, unit definitions and scenario ordering in payloads. Preserve immutable revisions through Git; increment `rev`, record `previous` and `change`, and update current internal references together. Preserve original historical semantics and dates. Avoid duplicating payloads between records; measured compaction follows successful reconstruction.

`source.role` distinguishes primary, secondary, unclassified and lineage. `source.verification` describes inspection in the current migration, not a claim of original authenticity. Use `record.lineage` for internal artifact references; external source references belong in `record.sources`. A bibliographic source without a working URL is permitted. Inherited values remain unverified until matched to originating evidence; legacy source lists are not independent verification. `assessment` records the five tests for the candidate contents and their tested base commit; Git identifies the exact resulting revision. Do not interpret the presence of payload or a successful commit as passing the rules.

The prior v1 standard remains available in Git at `99a124bf42777c615d76db1b6cc21d5d694e2729`. The legacy branches remain unchanged. Migration proceeds per ticker; a partial migration must explicitly state the missing tests and evidence. No rating or forecast is adopted by this structural revision.

## Second migration — 11 December 2026

The five-rule standard supersedes the previous indexing-only migration. Six canonical files now contain 176 records, each with an embedded analytical payload. The test baseline for the following results is `e61c69bdf1acc0c9051f4a3fea2d12b07d30a02d`. This is **partial acceptance, not complete migration under Rules 1–5**.

| Ticker | Restored model records | Restored pitch records | Independent numerical checks |
|---|---:|---:|---:|
| WIX | 24 | 33 | 1 guidance target; 15 Python scripts and 76/76 CSV hashes |
| ODFL | 39 | 56 | 20 |
| 3382.T | 9 | 15 | 9 |

Read-back equality checks found zero discrepancies in the 383 WIX input definitions and 22 calculation-source blocks, the 38 ODFL module input/output structures and methods, and the eight 3382.T module input/output structures and methods. All 105 extracted WIX module tables, 54 ODFL standalone exhibits and 14 3382.T standalone exhibits are included. The WIX native pipeline is self-contained: extract the embedded 15 scripts and 11 seeds, execute in recorded order, and regenerate all 76 archived CSVs (7,785 rows) without external data. Its payload was replayed in a clean directory and verified exactly against the committed payload. Thirty selected numerical checks across all tickers passed, maximum absolute discrepancy 3.19e-12 in the tested units. The complete historical HTML engines and original workbook deliverables have not been reconstructed.

Groundedness: three scoped primary-source checks were performed (WIX FY2025 Form 20-F premium subscriptions, ODFL FY2025 Form 10-K shipment counts, 3382.T September 2024 issuer board letter initial USD bid). Their bibliographic details and exact scope are in `primary-check-20261211`; all other inherited references remain unverified. No new forecast, rating, or historical conclusion adopted. External source roles do not imply that the source was inspected. Legacy locations remain analytical lineage only.

| Rule | Status | Outstanding condition |
|---|---|---|
| Completeness | Fail | Earlier WIX HTML revisions, original ODFL engines and original workbook/case material remain unavailable or unreplayed. |
| Groundedness | Unverified | Material premise-by-premise primary evidence verification incomplete. |
| Separation | Unverified | No independent isolated reviewer. |
| Compactness | Unverified | Retention and removal tests follow successful reconstruction; lossless record-per-line serialization applied. |
| Accessibility | Unverified | Schema/links and retrieval checked, complete static/interactive output reproduction not demonstrated. |

Do not delete the legacy branches or original repositories. The current main branch is a more complete research memory, but missing original source artifacts and unverified material evidence must remain explicit. Neo16 Rule 2 still references the prior repository; the five rules govern this repository. Amend that separate project instruction if authorized.

### Representative accessibility test

Static and interactive HTML were generated from exact canonical input excerpts at commit `6152ddd9c2fbe83a59a6a426b385fbf1591b8b9f`. The original calculation outputs and three input-change tests passed in headless Chromium; three plotted series rendered without browser errors. 
- WIX: Guidance stress: $350m yields $43.9706186227/share; changing to $400m yields $48.6255566764/share.
- ODFL: M25 fixed-weight share series: 6.6147392290%, 9.6959183673%, 11.0929705215%, 12.1435374150%; changing PNW weight from $1.4bn to $2.0bn gives 6.6185682327%, 9.7147651007%, 11.1158836689%, 12.1805369128%.
- 3382.T: Relative completion probability: ACT 80% implies Ito 31.9790502119%; changing ACT to 60% implies Ito 23.9842876589%.

These test exports are not canonical research files. Accessibility remains Unverified for the full collection: comprehensive static/interactive chart recreation and any PDF/Word conversion have not been tested. No additional data or new market assumptions were introduced into the canonical models. All six final candidates pass schema constraints and reference checks.
