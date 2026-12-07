# Data guide

## What one row means

| Source | Grain | What it supplies | Stable key |
| --- | --- | --- | --- |
| `orig_YYYYQn.txt` | One row per originated loan | Facts known at origination: credit score, LTV, DTI, term, purpose, occupancy and balance. | `loan_id` |
| `perf_YYYYQn.txt` | One row per loan and reporting month | Delinquency, balance, zero-balance event, borrower assistance and realized loss fields. | `loan_id` + `reporting_month` |

The origination file answers “what did we know when we made the loan?” The performance file answers “what happened afterwards?” Keep that distinction: a feature learned after origination must not appear in the origination scorecard.

## Local data flow

```mermaid
flowchart TD
  A["Freddie Mac source text"] --> B["1.01 Data foundation"]
  B --> C["data_foundation.duckdb"]
  C --> D["1.02 EDA"]
  D --> E["eda.duckdb"]
  E --> F["Portfolio analysis and models"]
  F --> G["Staging and ECL"]
  G --> H["Validation and monitoring"]
```

Each notebook reads completed upstream databases and writes only its own database. Raw data and databases are intentionally local. Published material is limited to aggregate outputs, charts, and notebook explanations.

## Key fields

| Field | Meaning | Model use |
| --- | --- | --- |
| `loan_id` | Freddie Mac loan identifier. Its vintage component identifies the origination quarter. | Join, sampling, vintage analysis |
| `first_payment_date` | First scheduled payment month; used as the practical origination alignment. | Months on book and outcomes |
| `reporting_month` | Month represented by a performance row. | Time ordering and model windows |
| `current_actual_upb` | Reported unpaid principal balance. | EAD and ECL |
| `current_loan_delinquency_status` | Monthly payment state; `03` is 90–119 DPD. | Default episodes, roll rates, PD |
| `zero_balance_code` | Why the balance became zero. `02`, `03`, `09`, and `15` are credit-loss exits in this study. | Default, LGD and exits |
| `zero_balance_effective_date` | Date of the exit event. | LGD resolution timing |
| `borrower_assistance_plan` | Forbearance or modification status. | Excludes relief-plan 90+ DPD from the default flag |
| `credit_score`, `orig_ltv`, `orig_dti` | Core underwriting characteristics. | EDA and origination scorecard |

The pipeline reads the July 2026 Freddie Mac file layout. Always check the field count in Notebook 1.01 before trusting a new release; an old layout or a partial extraction must stop the run.

## Default and cure

A monthly record is a default observation when either condition holds:

1. The loan is at least 90 DPD and is not in an assistance-plan month.
2. Its zero-balance code is `02`, `03`, `09`, or `15`.

Three consecutive clean months end a default episode. A later default after that cure is a re-default. This is an analytical definition for this study; it is not automatically a bank's regulatory definition.

## Sampling and windows

Notebook 1.01 draws a deterministic, stratified sample within every origination quarter. The fixed seed and the sampled loan IDs are saved, then the full monthly history of every selected loan is retained. Sampling a loan but discarding some of its monthly records would bias delinquency, cure, and lifetime-risk measures.

An observation is eligible only when its entire performance window is visible before the final reporting month, **T**. A recent observation without 12 months of follow-up is unknown—not a non-default.

## Data quality checks

Before using an output, confirm these in the relevant notebook:

- expected source files and field counts exist;
- `loan_id` is unique in the origination table;
- `(loan_id, reporting_month)` is unique in the monthly table;
- reporting months are consecutive where a model assumes they are;
- every model observation has its full outcome horizon;
- training labels do not overlap the out-of-time test period;
- the saved table counts match the preceding population counts.

## Source and rights

Freddie Mac publishes the [Single-Family Loan-Level Dataset](https://www.freddiemac.com/research/datasets/sf-loanlevel-dataset) under terms that require registration. Read the release's user guide and terms supplied with the data before downloading, retaining, or sharing data. This repository does not place loan-level files in Git.
