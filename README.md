# CRM Portfolio: mortgage credit risk from source data to IFRS 9 allowance

This is a practical, reader-first study of a US mortgage portfolio. It follows one consistent population through data preparation, portfolio analysis, probability of default (PD), loss given default (LGD), exposure at default (EAD), IFRS 9 staging, expected credit loss (ECL), independent validation, and monitoring.

The project uses the Freddie Mac Single-Family Loan-Level Dataset. It is **not** a simulated-data or credit-card project.

## Results at a glance

At June 2026, **343,769 loans** carry **$86.47bn** of unpaid principal. Model ECL is **$34.12m**; an adverse extrapolation adjustment of **$15.23m** brings the reported allowance to **$49.34m** (**5.71 bps** of balance). Stage 1 / 2 / 3 counts are **320,096 / 21,136 / 2,537**.

See [the portfolio story](STORY.md) and [Notebook 5.09 — Rating](notebooks/5_model_validation/09_findings_and_rating.ipynb) for the component validation ratings (scorecard and EAD **fit with conditions**; the remaining five components and overall allowance **not fit**).

The **not fit** rating shows independent validation working: post-COVID defaults exceed predictions anchored in the 2016–22 history, so the allowance chain should not be used for financial reporting. [Failure diagnosis 7.01](notebooks/7_remediation/01_failure_diagnosis.ipynb) tests the 17 high findings under pre-registered evidence rules: prior arrears raise the current-to-30 DPD hazard **22.98×** (nearly **23×**), relief-era PD retains too-narrow a spread after a common intercept shift (and composition shifts O/E in the opposite direction, while drifted LTV bands remain miscalibrated), and the change-only macro model and cap reverse scenario ordering. Forward PD shrinks Stage 2 by **43.6%**, while the cap requires a **$15.23m** adjustment; LGD evidence remains too thin for firm root-cause attribution, and the next step is to build and revalidate challengers against the sealed 2025+ hold-out.

## Start here

Open [Notebook 1.01 — Data foundation](notebooks/1_data/01_data_foundation.ipynb). The full build requires the Freddie Mac files described below.

The notebooks use two kinds of evidence:

| Label | Meaning |
| --- | --- |
| Development run | A quick run on the configured development sample. Its database and outputs have a `_dev` suffix. |
| Project run | The full reproducible sample of the real source data. This is the evidence used in the portfolio. |

## Setup

Use the project virtual environment in VS Code, or run the following in PowerShell from this folder:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Select **CRM Portfolio PowerShell** for a new VS Code terminal and select the `.venv` interpreter for Jupyter. The project location is found from the notebook location, so do not hard-code an `E:` path in a notebook.

## Source data and local layout

Place the registered Freddie Mac historical archives in `data/raw/freddie/zip/`, or place the extracted quarterly files in `data/raw/freddie/txt/`:

```text
data/raw/freddie/zip/historical_data_2016.zip
data/raw/freddie/txt/orig_2016Q1.txt
data/raw/freddie/txt/perf_2016Q1.txt
```

The active study covers 2016Q1–2026Q2. Raw data and DuckDB databases stay local and are ignored by Git. Notebook 1.01 extracts missing text files, selects a fixed stratified sample, creates `data/db/data_foundation.duckdb`, and writes only aggregate charts and tables under `data/outputs/data_foundation/`.

For field definitions, source terms, and the local database chain, see [the data guide](docs/data-guide.md). You must accept Freddie Mac's data terms before downloading or publishing anything derived from the loan-level files.

## Notebook order

Run notebooks in the order below. A later notebook names the required upstream database if it is absent.

| Order | Notebooks | Main question |
| --- | --- | --- |
| 1. Data | [1.01 Foundation](notebooks/1_data/01_data_foundation.ipynb), [1.02 EDA](notebooks/1_data/02_eda.ipynb) | What is in the data, and what can be observed fairly? |
| 2. Portfolio analysis | [2.01 Vintage](notebooks/2_portfolio_analysis/01_vintage.ipynb), [2.02 Roll rates](notebooks/2_portfolio_analysis/02_roll_rates.ipynb), [2.03 Segmentation](notebooks/2_portfolio_analysis/03_segmentation.ipynb) | Which cohorts deteriorate, cure, or need separate treatment? |
| 3. Model development | [3.01 Scorecard](notebooks/3_model_development/01_origination_scorecard.ipynb), [3.02 12-month PD](notebooks/3_model_development/02_pd_12m.ipynb), [3.03 Lifetime PD](notebooks/3_model_development/03_pd_lifetime.ipynb), [3.04 Scenarios](notebooks/3_model_development/04_scenarios.ipynb), [3.05 LGD](notebooks/3_model_development/05_lgd.ipynb), [3.06 EAD](notebooks/3_model_development/06_ead.ipynb) | Can the bank rank risk and estimate future loss inputs? |
| 4. IFRS 9 allowance | [4.01 Staging](notebooks/4_ifrs9_ecl/01_staging.ipynb), [4.02 ECL](notebooks/4_ifrs9_ecl/02_ecl.ipynb) | Which loans need lifetime ECL, and how much allowance follows? |
| 5. Independent validation | [5.01 Scope](notebooks/5_model_validation/01_scope_and_data.ipynb), [5.02 Scorecard](notebooks/5_model_validation/02_origination_scorecard.ipynb), [5.03 12-month PD](notebooks/5_model_validation/03_pd_12m.ipynb), [5.04 Lifetime PD](notebooks/5_model_validation/04_pd_lifetime.ipynb), [5.05 LGD](notebooks/5_model_validation/05_lgd.ipynb), [5.06 EAD](notebooks/5_model_validation/06_ead.ipynb), [5.07 SICR](notebooks/5_model_validation/07_staging_sicr.ipynb), [5.08 ECL](notebooks/5_model_validation/08_ecl_and_scenarios.ipynb), [5.09 Rating](notebooks/5_model_validation/09_findings_and_rating.ipynb) | Could a second line reviewer approve the models and their use? |
| 6. Monitoring | [6.01 Monitoring](notebooks/6_monitoring/01_monitoring.ipynb) | What changed after deployment, and what needs investigation? |
| 7. Remediation | [7.01 Failure diagnosis](notebooks/7_remediation/01_failure_diagnosis.ipynb) | Which validation failures have confirmed causes, and which need more evidence before challenger development? |

Read the [portfolio story](STORY.md) for the saved aggregate results and limitations. Check [the reference run audit](docs/reference-run-audit.md) before treating those figures as a single fully reproducible release.

All model choices live in [config/settings.toml](config/settings.toml). Change a setting there, re-run the changed notebook and then every dependent notebook. Do not edit a decision silently inside a later notebook.

## Core study rules

- A default is 90+ DPD outside borrower assistance, or a credit-loss exit; three consecutive clean months end an episode.
- The scorecard predicts a default within 60 months of first payment. Behavioural 12-month PD starts only at month-on-book 6.
- Training, test, observation, and outcome windows are fixed in `config/settings.toml` and checked in Notebook 1.01.
- The data has no 2008-style stress period. COVID relief is handled explicitly, and rare default events limit precision. Treat every output as evidence with stated limits, not a production model recommendation.

## Reference material

- [Data guide](docs/data-guide.md): source files, key fields, row grain, database interfaces.
- [Methodology notes](docs/methodology.md): definitions and formulas.
