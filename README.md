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
