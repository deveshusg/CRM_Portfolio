# CRM Portfolio: End-to-End Mortgage IFRS 9 Allowance

![Python](https://img.shields.io/badge/Python-3.12%2B-blue)
![DuckDB](https://img.shields.io/badge/DuckDB-2.0-yellow)
![Notebooks](https://img.shields.io/badge/Notebooks-23%20end--to--end-brightgreen)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

An end-to-end IFRS 9 expected credit loss (ECL) modelling suite built on the Freddie Mac Single-Family Loan-Level Dataset (2016Q1–2026Q2). A 3% stratified sample (**577,065 loans**, **26.44M loan-months**) flows through one reproducible DuckDB pipeline—from raw data ingestion and vintage analysis to PD, LGD, EAD, SICR staging, multi-scenario ECL, independent validation, and ongoing monitoring.

## Results at a glance

At the **June 2026** reporting date, the active portfolio comprises **343,769 loans** carrying **$86.47bn** of unpaid principal balance. Probability-weighted model ECL across Base (60%), Upside (15%), and Downside (25%) scenarios totals **$34.12M** (**3.95 bps**); a **$15.23M** adverse scenario-extrapolation post-model adjustment (PMA) brings the reported allowance to **$49.34M** (**5.71 bps**).

| IFRS 9 Stage | Loans (share) | Balance ($M) | Balance share | Model ECL ($M) | Reported Allowance ($M) | Reported Coverage |
| --- | --- | --- | --- | --- | --- | --- |
| **Stage 1** (12m ECL) | 320,096 (93.1%) | $81,242.16M | 93.96% | $2.92M | $12.07M | 1.49 bps |
| **Stage 2** (Lifetime ECL, SICR) | 21,136 (6.1%) | $4,572.03M | 5.29% | $12.54M | $18.61M | 40.71 bps |
| **Stage 3** (Defaulted / Impaired) | 2,537 (0.7%) | $653.08M | 0.76% | $18.66M | $18.66M | 285.68 bps |
| **Total** | **343,769 (100%)** | **$86,467.28M** | **100.00%** | **$34.12M** | **$49.34M** | **5.71 bps** |

![Stage share of live balance versus modeled ECL and coverage at June 2026](data/outputs/ecl/ecl_by_stage.png)

### End-to-end pipeline

```mermaid
flowchart LR
  D["1. Data & EDA<br/>(1.01–1.02)"] --> P["2. Portfolio Analysis<br/>(2.01–2.03)"]
  P --> M["3. Component Models<br/>Scorecard, 12m/Lifetime PD,<br/>Scenarios, LGD, EAD (3.01–3.06)"]
  M --> E["4. IFRS 9 Staging & ECL<br/>SICR, Multi-Scenario ECL, PMA<br/>(4.01–4.02)"]
  E --> V["5. Independent Validation<br/>Reconciliation, Backtesting,<br/>Stability & Sensitivity (5.01–5.09)"]
  V --> O["6. Monitoring<br/>PSI/CSI & Calibration Tracking<br/>(6.01)"]
```

23/23 notebooks executed sequentially from [config/settings.toml](config/settings.toml) (`mode = "full"`), with 0 error cells.

## Pipeline overview (notebook order)

Run notebooks in the order below. Every choice lives in [config/settings.toml](config/settings.toml), and each notebook names the required upstream database if it is absent.

| Stage | Notebooks | What each stage tests and produces |
| --- | --- | --- |
| 1. Data | [1.01 Foundation](notebooks/1_data/01_data_foundation.ipynb), [1.02 EDA](notebooks/1_data/02_eda.ipynb) | Draws the 3% stratified sample, builds default/cure episodes, defines model windows, cleans sentinel missing codes, and profiles 24m/60m outcomes. |
| 2. Portfolio analysis | [2.01 Vintage](notebooks/2_portfolio_analysis/01_vintage.ipynb), [2.02 Roll rates](notebooks/2_portfolio_analysis/02_roll_rates.ipynb), [2.03 Segmentation](notebooks/2_portfolio_analysis/03_segmentation.ipynb) | Tracks cumulative default curves (confirming the 60m scorecard window), compares pre-/during-/post-COVID transition rates, and tests segment splits. |
| 3. Model development | [3.01 Scorecard](notebooks/3_model_development/01_origination_scorecard.ipynb), [3.02 12-month PD](notebooks/3_model_development/02_pd_12m.ipynb), [3.03 Lifetime PD](notebooks/3_model_development/03_pd_lifetime.ipynb), [3.04 Scenarios](notebooks/3_model_development/04_scenarios.ipynb), [3.05 LGD](notebooks/3_model_development/05_lgd.ipynb), [3.06 EAD](notebooks/3_model_development/06_ead.ipynb) | Fits the 60m origination scorecard, 12m behavioural PD (2022 recalibrated), 8-state Markov lifetime PD, WLS macro scenarios, competing-risks/PAVA LGD, and schedule-uplift EAD. |
| 4. IFRS 9 allowance | [4.01 Staging](notebooks/4_ifrs9_ecl/01_staging.ipynb), [4.02 ECL](notebooks/4_ifrs9_ecl/02_ecl.ipynb) | Calibrates the age-matched SICR rule (`M = 5.0`, 10 bps floor, 30+ DPD/forbearance backstops) and computes multi-scenario survival-weighted ECL plus adverse-only PMA. |
| 5. Independent validation | [5.01 Scope](notebooks/5_model_validation/01_scope_and_data.ipynb), [5.02 Scorecard](notebooks/5_model_validation/02_origination_scorecard.ipynb), [5.03 12-month PD](notebooks/5_model_validation/03_pd_12m.ipynb), [5.04 Lifetime PD](notebooks/5_model_validation/04_pd_lifetime.ipynb), [5.05 LGD](notebooks/5_model_validation/05_lgd.ipynb), [5.06 EAD](notebooks/5_model_validation/06_ead.ipynb), [5.07 SICR](notebooks/5_model_validation/07_staging_sicr.ipynb), [5.08 ECL](notebooks/5_model_validation/08_ecl_and_scenarios.ipynb), [5.09 Governance](notebooks/5_model_validation/09_findings_and_rating.ipynb) | Independently tests sample/window reconciliations, discrimination, calibration, out-of-time backtests, stability (PSI/CSI), stage/scenario sensitivity, loan-level ECL hand recalculation, and weakest-link chain governance. |
| 6. Monitoring | [6.01 Monitoring](notebooks/6_monitoring/01_monitoring.ipynb) | Tracks quarterly score/PD population stability (PSI), characteristic drift (CSI), mature 12m calibration, and rolling-origin lifetime backtests. |

## Methodology & modelling highlights

- **Default & cure:** 90+ DPD outside a borrower assistance plan (`F`, `R`, `T`) or a credit-loss exit (`02`, `03`, `09`, `15`); three consecutive clean months end an episode.
- **Scorecard & 12-month PD:** 60-month origination scorecard (2016–2018 dev excluding 30–89 DPD indeterminates, 2019 out-of-time test, cohort-prior recalibrated) paired with a behavioural 12-month PD from month-on-book 6 onward (2022 intercept recalibrated).
- **Lifetime PD & scenarios:** 8-state Markov term structures to 480 months (comparing a pre-2023 validated chain with a 36-month production chain) scaled by a WLS macro satellite capped to the fitted historical range.
- **LGD & EAD:** Competing-risks loss probabilities and PAVA-monotone discounted LGL by LTV band for Stages 1–2, workout-age LGD for Stage 3, and schedule-uplift EAD (`Method B`).
- **SICR & ECL:** Age-matched origination reference (`s(a) × PD60_orig`) with a 10 bps floor and 30+ DPD/forbearance backstops, feeding survival-propagated ECL plus an adverse-only extrapolation PMA.

## Reproducibility & local setup

Open [Notebook 1.01 — Data foundation](notebooks/1_data/01_data_foundation.ipynb) to start from raw source files. The notebooks support two run modes controlled in [config/settings.toml](config/settings.toml):

| Mode (`[run].mode`) | Meaning |
| --- | --- |
| `dev` | A fast run restricted to 2016 originations (`_dev` suffix on DuckDB files and output folders). |
| `full` | The full 2016Q1–2026Q2 reproducible sample (`577,065` loans) reported across the repository. |

Activate the virtual environment and install dependencies in PowerShell from the repository root:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Place the registered Freddie Mac historical archives in `data/raw/freddie/zip/` (or the extracted quarterly files in `data/raw/freddie/txt/`, where `orig_YYYYQn.txt` holds one origination row per `loan_id` and `perf_YYYYQn.txt` holds monthly performance rows keyed on `(loan_id, reporting_month)`):

```text
data/raw/freddie/zip/historical_data_2016.zip
data/raw/freddie/txt/orig_2016Q1.txt
data/raw/freddie/txt/perf_2016Q1.txt
```

Raw data and local DuckDB databases stay ignored by Git; Notebook 1.01 extracts any missing text files (84 files across 42 quarters), builds `data/db/data_foundation.duckdb`, and exports only aggregate CSVs and charts. You must accept Freddie Mac's data terms before downloading or publishing anything derived from the loan-level files.

## Core study rules & scope

- Training, test, observation, and outcome windows are configured once in [config/settings.toml](config/settings.toml) and verified in Notebook 1.01; changing a setting requires re-running from the first affected notebook onward.
- The 2016–2026 sample contains no 2008-style housing downturn, COVID payment relief is excluded from default counts, and sparse high-LTV loss events limit precision. Intended as an illustrative IFRS 9 portfolio demonstration on historical Freddie Mac data rather than a production bank allowance.

## Planned next work

- Challenger model development across PD, LGD, macroeconomic scenarios, and SICR staging.
- Out-of-time refresh and revalidation on held-out 2025+ performance data.

## Reference material

- [Portfolio story](STORY.md): complete narrative walkthrough of population, model performance, sensitivity disclosures, and limitations.
- [Data guide](docs/data-guide.md): Freddie Mac source layout, key fields (`loan_id`, `reporting_month`, delinquency and zero-balance codes), sampling logic, and database flow.
- [Methodology notes](docs/methodology.md): formal definitions for windows, censoring, PIT vs TTC PD, discrimination/calibration, LGD/EAD, staging, and multi-scenario ECL formulas.
- [Reference run audit](docs/reference-run-audit.md): phase timings, full-run configuration alignment, and aggregate metrics from the 23-notebook sequential execution.
