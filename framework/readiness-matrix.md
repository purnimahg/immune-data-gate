# ImmuneData Gate — G0 Readiness Matrix (v0.2)

**Status:** Locked at G0, committed **before** the GSE120575 sample-level metadata (Table S1 / GEO annotations) was opened.
**Purpose:** Define, in advance, what evidence each intended use requires, so the G2 assessment is a test, not a description written after seeing the data.
**Principle:** Readiness is determined by the intended use of the evidence, not by how much data is available.
**Basis:** The four intended uses are development decisions that a hypothetical AI immune-profiling platform (a harmonised single-cell immune atlas plus a foundation model, used by drug developers) could be asked to support. The platform is a thought model built from public descriptions of how AI immune profiling is used in drug development; it does not describe any company's systems. The requirements below are **design choices (ASSUMPTION)** informed by regulated bioanalysis practice (fitness for intended use) and public FDA guidance. They are not regulatory requirements and would need scientific agreement in a real program.

## 1. Evidence requirements

| ID | Requirement | Pass criterion |
|---|---|---|
| R1 | Traceability | Every cell maps to one sample and one patient. Sample IDs match across sources covering the same cohort, with no unexplained differences. |
| R2 | Treatment identity | Every sample has a defined treatment label. Treatment counts agree across sources, or differences are resolved using documented evidence. Resolved means per-sample labels in a primary source (Table S1 or GEO annotations) account for every sample; any summary that disagrees is recorded as a documentation discrepancy. |
| R3 | Response definition | Every sample links to a defined clinical response. The response criteria and whether they apply to the patient or lesion are documented. |
| R4 | Timepoint | Every sample is labeled relative to treatment. Baseline and on-treatment samples from the same patient can be paired where required. |
| R5 | Independent units | Unique patient counts can be calculated for each relevant treatment and response group. Repeated samples from the same patient are identifiable. |
| R6 | Dose and schedule | Drug identity, administered dose, units and dosing schedule are available for each patient and can be linked to sample collection. |
| R7 | Drug exposure (PK) | Drug concentration or exposure measurements are available for each relevant patient, with units and measurement timing. |
| R8 | Immunogenicity (ADA) | Drug-specific ADA results and collection timepoints are available for each relevant patient. Missing results are distinguishable from negative results. |
| R9 | Safety and tolerability | Relevant safety outcomes, including adverse events and dose modifications, are available and linked to patients and dosing regimens. |

Each requirement is assessed against the defined intended-use cohort and recorded as Pass, Fail, Not Assessable or Not Applicable. Metadata readiness does not establish statistical sufficiency or clinical validity.

## 2. Context of use

| Intended use | Context of use (v1.0) |
|---|---|
| Biomarker discovery | Exploratory identification of immune biomarkers associated with checkpoint inhibitor response. |
| Patient stratification | Exploratory classification of patients based on immune characteristics and treatment outcomes. |
| Mechanism of action | Investigation of treatment-associated longitudinal changes in immune-cell states. |
| Dose optimization | Evaluation of dose–exposure–response relationships alongside safety and tolerability. |

## 3. Requirements by intended use

R = Required · C = Conditional on the scientific question · — = Not required

| Requirement | Biomarker discovery | Patient stratification | Mechanism of action | Dose optimization |
|---|---|---|---|---|
| R1 Traceability | R | R | R | R |
| R2 Treatment identity | R | R | R | R |
| R3 Response definition | R | R | C | R |
| R4 Timepoint | R | R | R | R |
| R5 Independent units | R | R | R | R |
| R6 Dose and schedule | C | C | C | R |
| R7 Drug exposure (PK) | C | C | C | R |
| R8 Immunogenicity (ADA) | C | C | C | C |
| R9 Safety and tolerability | C | C | C | R |

**When C becomes R**

| Requirement | Trigger |
|---|---|
| R3 Response | The mechanistic question concerns efficacy or resistance. |
| R6 Dose and schedule | Comparing dose-dependent or schedule-dependent effects. |
| R7 PK | Investigating exposure-response or exposure-dependent mechanisms. |
| R8 ADA | Immunogenicity is known or reasonably suspected to influence exposure, pharmacological activity, safety or clinical response, or is a defined analysis objective. |
| R9 Safety | Investigating toxicity, tolerability or safety-related biomarkers and mechanisms. |

## 4. Disposition rules (applied at G2)

- **Proceed:** every required criterion, and every conditional criterion that has been triggered, passes.
- **Proceed with restriction:** a required or triggered criterion fails only for a defined subset, and the work can be limited to the subset that passes. The restriction and its evidence are recorded in the decision register.
- **Hold:** a required or triggered criterion fails and no restriction makes the question answerable. Record what evidence would release the hold.

A failure is never corrected silently. Every disposition cites a row in sources.csv or an observed result with its file checksum.

## 5. Predictions (recorded before inspection)

| Intended use | Predicted disposition | Requirement expected to fail | Expected restriction | This prediction is wrong if |
|---|---|---|---|---|
| Biomarker discovery | Proceed with restriction | R2: therapy category of 2 of 48 samples differs between S07 and S08 | Treatment-specific analyses exclude or flag the unreconciled samples; pooled response analysis unaffected | Per-sample labels account for all 48 samples and resolve the difference (R2 passes → Proceed) |
| Patient stratification | Proceed with restriction | R5: 48 lesion-level samples come from 32 patients, so samples are not independent patients | One sample per patient, with a stated selection rule | Every patient contributes one sample, or per-patient response is directly available (→ Proceed) |
| Mechanism of action | Proceed with restriction | R4: baseline and on-treatment pairs exist only for the longitudinal subset | Restricted to patients with an identifiable baseline/on-treatment pair | Pairs cannot be identified from public labels (→ Hold), or all patients are paired (→ Proceed) |
| Dose optimization | Hold | R6, R7 and R9: no dose, exposure or safety data in public metadata | None: the question cannot be answered from this dataset | Per-patient dose, PK and safety data are found in public supplementary files |

These predictions cover exploratory use only. The mechanism-of-action prediction does not cover a causal mechanism or an exposure-dependent pharmacological effect.

## 6. Change control

Any change to sections 1–4 after this commit is a change request: new version number, reason, date, and whether it was made before or after seeing the data.


### Change log

| CR | Date | Version | Change | Sections 1–5 affected? | Made before or after seeing sample-level data |
|---|---|---|---|---|---|
| — | 2026-12-03 | v0.1 | Locked at G0 (commit 337e7a3) | — | Before |
| CR-001 | 2026-12-03 | v0.2 | Basis line generalised from a named public collaboration to a hypothetical platform, so the project is not tied to one company. Requirements, R/C grid, triggers, disposition rules and predictions unchanged. | No | Before |
