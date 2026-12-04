# ImmuneData Gate

**Is a published clinical immunology dataset fit for the decision an AI model will be asked to support?** A readiness test on a public melanoma immunotherapy dataset (GSE120575), with the acceptance criteria locked before the data were opened.

> Independent portfolio project using public data only. Not affiliated with, endorsed by, or produced for any company. Source data belong to their original authors and are not redistributed here.

## At a glance

- **The question:** a dataset can pass technical quality control and still be unfit for a specific drug development decision. This project tests one public dataset against four decisions an AI platform might support.
- **The approach:** like a validated lab assay, the acceptance criteria and predicted outcomes were written and committed *before* looking at the data, so the result is a test, not a description written afterwards.
- **Status:** criteria and predictions locked (3 Dec 2026). The per-sample assessment is in progress.

## Why this matters

Picture an AI immune-profiling platform (a single-cell immune atlas plus a foundation model) that drug developers use for four decisions: biomarker discovery, patient stratification, mechanism of action and dose optimization. This platform is hypothetical: a thought model built from public descriptions of the field, not a description of any company's systems.

**Hypothesis (assumption):** on such a platform, a common avoidable delay is finding out late that the data are not fit for the decision they are meant to support. Treatment labels, response definitions, sampling timepoints and missing pharmacology data surface as problems after the computational work is committed, and cause rework.

## Predictions and results

| Decision the data would support | Predicted (locked before data) | Observed | Deciding requirement | Evidence |
|---|---|---|---|---|
| Biomarker discovery | Proceed with restriction | pending | | |
| Patient stratification | Proceed with restriction | pending | | |
| Mechanism of action | Proceed with restriction | pending | | |
| Dose optimization | Hold | pending | | |

**Proceed with restriction** = usable for a defined subset only. **Hold** = cannot answer the question with this dataset. Full rules: [readiness matrix](framework/readiness-matrix.md), section 4.

## What I check, and why it matters for an AI model

I'm a regulated bioanalysis scientist (PK and immunogenicity). These are the checks a standard QC pipeline does not make. Each one is tested on its own.

| Check | The question | What goes wrong if it is missed |
|---|---|---|
| R2 Treatment identity | The paper reports 35 anti-PD-1 / 11 combination / 2 anti-CTLA-4 samples; the registry reports 37 / 11. Which label does each of the 48 samples carry? | The model learns treatment-specific signals from mislabelled samples |
| R5 Independent patients | 48 samples come from 32 patients. Which patients contribute more than one? | Samples from one patient land in both training and test sets, so the model looks more accurate than it is |
| R3 Response definition | Response is assigned per tumor lesion, not per patient. Do any patients have lesions labelled both responder and non-responder? | A model meant to stratify patients is trained on lesion-level labels |
| R4 Timepoint | Which before- and during-treatment biopsies can be paired within a patient? | A "treatment effect" that is really a difference between patients |
| R6, R7, R9 Dose, drug exposure (PK), safety | Is any dose, exposure or safety data linked to the samples? | A dose recommendation with no exposure data behind it. In bioanalysis, an on-treatment sample without time since last dose cannot be interpreted for exposure. |

## Data sources

**The dataset.** A 2018 study in *Cell* (Sade-Feldman et al., PMC6641984) took tumor biopsies from 32 patients with advanced melanoma receiving immunotherapy (checkpoint inhibitors: anti-PD-1, anti-CTLA-4, or both). It measured gene activity in 16,291 individual immune cells from 48 biopsies, to see which immune-cell states go with response (S06, S07).

**Three public records describe the same patients, at different levels of detail:**

| Record | What it is | What it tells us |
|---|---|---|
| GEO GSE120575 (S09) | The public data file | Which biopsy and patient each cell came from |
| The paper's Table S1 | The supplementary table | Each biopsy's treatment, response, and whether it was taken before or during treatment |
| dbGaP phs001680 (S08) | The registry summary | Headline counts only |

The paper confirms that the GEO and dbGaP records belong to this study (S17). The raw genetic data are restricted to approved researchers (S16), so this project uses only the public records.

**Why three records matter.** If they agree, a team can trust the label on every sample. They don't fully agree: the paper counts 35 anti-PD-1 biopsies and the registry counts 37 (S07, S08). Finding out which label each biopsy carries is the first test.

Codes in brackets (S06, S07...) point to rows in [sources.csv](sources.csv), each with the link, a quote and the retrieval date.

## Methods

**Pre-specified acceptance criteria.** Before the per-sample files were opened, nine evidence requirements (R1–R9) were defined and assigned as required or conditional for each of the four decisions, and a predicted outcome was recorded for each. Both were committed before data inspection ([commit 337e7a3](https://github.com/purnimahg/immune-data-gate/commit/337e7a3); [readiness matrix](framework/readiness-matrix.md)). Any later change is logged as a change request, with its date and whether it was made before or after the data were seen.

**Assessment.** Each requirement is tested on its own against the per-sample records and scored Pass, Fail, Not assessable or Not applicable for each decision. The outcome (Proceed, Proceed with restriction, Hold) follows the pre-specified rules and is compared with the prediction.

**Discrepancies.** Disagreements between sources are recorded with both sources cited, never silently corrected. A sample's label changes only when a per-sample primary source supports the change.

**Data handling.** Source files are not redistributed. Their checksums and retrieval dates will be recorded here. No gene-expression analysis or model training is performed.

## How this would scale (proposal, untested)

In a drug development program, the same gate would run across functions, each owning the requirements it is qualified to judge:

| Role | Owns |
|---|---|
| Clinical or translational scientist | The context of use for each decision, and when a conditional requirement becomes required |
| Clinical pharmacology and bioanalysis | R6–R9: dose, PK, immunogenicity (ADA) and safety, including sample timing relative to dosing |
| Clinical data management or curation | R1–R5: traceability, treatment labels, response definitions, timepoints, patient counts |
| Computational biology and ML | Using only data cleared for their decision, and flagging new intended uses |
| Quality or compliance | Reviewing change requests and the audit trail |
| Scientific project manager | Running the gate, the decision log and the risk log; escalating Holds |

- **One matrix per program,** agreed before analysis, so the evidence requirements are fixed up front.
- **R1–R5 automated** on each data delivery, so specialists review only the exceptions.
- **Decisions per use, not per dataset.** One delivery can clear biomarker work while dose work waits, so teams aren't blocked by issues that don't affect them.
- **Change control when the intended use changes.** Moving from exploratory to decision-supporting use triggers reassessment, not silent reuse.
- **Portfolio view:** open Holds rolled up across programs, so leadership sees which decisions have fit-for-purpose evidence behind them.

**Expected benefit (hypothesis, not measured):** unfit data are found before computing work and partner timelines are committed, not after, reducing rework and late disagreement over what the data can support.

## Limitations

One public dataset, one reviewer, metadata only. Metadata readiness does not establish statistical sufficiency or clinical validity. The approach has not been tested on a live program or with a team.

## Repository contents

| File | What it is |
|---|---|
| [framework/readiness-matrix.md](framework/readiness-matrix.md) | Acceptance criteria, decision rules and predictions, locked before the data were opened |
| [sources.csv](sources.csv) | Every public fact: link, quote, retrieval date, verification status |
| [Project board](https://github.com/users/purnimahg/projects/1/views/1) | Tasks and status |

The assessment results, risk log and check script will be added when the per-sample assessment is complete.

## How I used AI

I used AI assistants (Claude and ChatGPT) as a project-management coach: to learn and apply PM techniques (stage gates, risk logs, change control, Kanban) and to pressure-test my plan.

The science is mine. I chose the dataset, verified each cited source on its primary page, confirmed the cross-source treatment discrepancy, defined the context of use for each decision, and revised the readiness matrix: I added the safety requirement (R9) and the rules for when a conditional requirement becomes required. AI drafted first versions of some documents and code; I edited them and checked every number against its source. One source an AI cited turned out to describe an unrelated study, and I caught it on re-check (S15).
