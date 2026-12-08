# What this portfolio shows

This study follows a fixed sample of Freddie Mac single-family mortgages from origination through monthly payment performance to an illustrative IFRS 9 expected credit loss (ECL) allowance. It is a portfolio risk model demonstration on historical agency data, not a production model or an estimate of Freddie Mac's full-book loss.

## Population and data

The full-run foundation draws a stratified 3% sample (**577,065 loans**) from **19,235,586 raw loans** across all 42 quarterly origination and 42 quarterly performance files from 2016Q1 to 2026Q2 (84 files, 0 missing quarters). Their histories span **26,441,967 loan-month rows**, with **51,293 default months** across **10,425 default episodes** and **9,289 distinct defaulted loans** (**1,136 loans** re-defaulted at least once after curing). All 34 foundation checks pass. See [key numbers](data/outputs/data_foundation/key_numbers.csv), [foundation checks](data/outputs/data_foundation/checks.csv), [quarter totals](data/outputs/data_foundation/quarter_totals.csv), and [window summary](data/outputs/data_foundation/window_summary.csv).

In [vintage analysis](notebooks/2_portfolio_analysis/01_vintage.ipynb), the cumulative default rate by month on book (MOB) on the mature 2016–2017 vintages confirms the **60-month** scorecard outcome window (DEC-025) under the pre-specified maturity rule (smallest candidate window in {36, 48, 60} >= 48 months where the next 12 months add less than 20% to the cumulative default rate):

| Candidate window | Cumulative default rate at window | Cumulative default rate 12 months later | Next 12-month relative growth | Qualifies (< 20%) |
| --- | --- | --- | --- | --- |
| 36 months | 0.78% (0.00783) | 1.06% (0.01058) | +35.1% | No |
| 48 months | 1.06% (0.01058) | 1.31% (0.01312) | +24.0% | No |
| **60 months** | **1.31% (0.01312)** | **1.51% (0.01507)** | **+14.9%** | **Yes (chosen)** |

Across the full 120-month MOB curve, the pooled monthly default rate peaks at **0.072%** in December 2024 (95% CI 0.064%–0.082%, 329,721 loans at risk). These are sample results from an unusually benign credit period with no 2008-style housing downturn. COVID payment relief (April 2020–December 2021) also suppressed delinquency reporting: in 2020 and 2021, **30,384** and **33,200** 90+ DPD loan-months respectively were removed from default counts because the borrower was in a forbearance, repayment, or trial modification plan. See [forbearance by year](data/outputs/data_foundation/forbearance_by_year.csv) and [MOB default rates](data/outputs/vintage/default_rate_by_mob.csv).

Because the scorecard uses a 60-month outcome window, many non-defaulting loans paid off early—mainly via refinancing during 2020–2021 or property sales. In [EDA](notebooks/1_data/02_eda.ipynb), among loans observed for a 60-month window that neither defaulted nor became indeterminate (30–89 DPD without defaulting, 8.6%–12.1% of observed loans across 2016–2021), early payoffs make up a large share of the "good" population:

| First-payment year | Good loans | Closed before 60 months | Median months open (early closures) |
| --- | --- | --- | --- |
| 2016 | 36,185 | 57.4% | 43 |
| 2017 | 38,162 | 67.5% | 35 |
| 2018 | 34,683 | 76.9% | 25 |
| 2019 | 42,414 | 72.9% | 15 |
| 2020 | 92,790 | 39.9% | 14 |
| 2021 | 72,541 | 23.4% | 20 |

Early payoffs remain labelled **good** because the loan did not default and principal was repaid in full. However, 2018 and 2019 good loans stayed open for a median of only 25 and 15 months before refinancing, meaning they carried substantially less cumulative exposure to credit risk than loans held for the full 60 months.

## Origination scorecard

Pre-development [segmentation testing](data/outputs/segmentation/segmentation_decision.csv) evaluated five candidate splits (loan purpose, occupancy status, loan term, first-time homebuyer, and channel) across the 2016–2018 development window (113,584 fit+holdout loans, 1,839 bads). Because total development bads fall below the 2,000-bad minimum required for a standalone scorecard (`min_model_bads = 2000`), no segment qualifies for a separate model. Four attributes enter the single model as candidates: loan purpose and channel differ in pattern (`p = 0.000113` and `p = 0.000125`), term differs in level (`p = 2.33e-12`), and first-time homebuyer differs in both level (`p = 1.63e-06`) and pattern (`p = 0.000308`). Occupancy status receives no action. See [segment rates](data/outputs/segmentation/segment_rates.csv).

Following DEC-025, the origination scorecard models 60-month default on 2016–2018 vintages (70% fit / 30% in-time holdout), tests out of time on 2019 vintages, excludes 2020–2021 vintages (refinance boom and COVID relief, scored separately), and gives 2022+ vintages an early read on a 24-month outcome. Indeterminate loans (20,760 across the 2016–2019 windows) are excluded from fitting. Nine of 13 characteristics pass the information value screen (IV >= 0.02) and remain in the logistic model, led by `fico_band` (IV = 0.934, flagged for over-prediction review). Rank-ordering results across every sample ([scorecard Gini](data/outputs/scorecard/gini.csv)) are:

| Sample | Vintage / outcome | Loans | Bads | Scorecard Gini (95% CI) | Challenger Gini (95% CI) |
| --- | --- | --- | --- | --- | --- |
| Fit | 2016–2018 (70%), 60m | 79,578 | 1,295 | **0.617** (0.596–0.639) | 0.660 (0.640–0.679) |
| Holdout | 2016–2018 (30%), 60m | 34,006 | 544 | **0.596** (0.562–0.628) | 0.597 (0.567–0.632) |
| Out-of-time test | 2019, 60m | 46,871 | 706 | **0.524** (0.490–0.560) | 0.525 (0.492–0.556) |
| Excluded | 2020–2021, observed | 172,005 | 1,608 | **0.532** (0.510–0.556) | 0.535 (0.515–0.557) |
| Early read | 2022+, 24m | 86,803 | 1,236 | **0.600** (0.580–0.621) | 0.604 (0.578–0.626) |

On holdout, the scorecard and gradient-boosted challenger are statistically indistinguishable (0.596 vs 0.597, overlapping intervals), so the transparent scorecard is retained. From holdout to the 2019 out-of-time test, Gini drops by **12.2% relative** (from 0.5962 to 0.5236), which sits inside the **amber** band (`[0.10, 0.20]`) of the `gini_decline` traffic light in [settings](config/settings.toml). Independent validation ([scorecard findings](data/outputs/val_scorecard/findings.csv)) compares test against fit (0.6165 to 0.5236, a **15.1%** decline, also **amber**).

Calibration by equal-count score band on the 2016–2018 holdout ([calibration by band](data/outputs/scorecard/calibration_by_band.csv)) places **4 of 10** predicted bands inside their 95% observed-default intervals. Observed defaults fall from **6.67%** (5.88%–7.56% CI vs **5.87%** predicted in band 1, scores 509.9–586.1) to **0.059%** (0.016%–0.215% CI vs **0.095%** predicted in band 10, scores 676.8–720.9). The intercept adjustment aligns the full development cohort mean PD with its **1.433%** bad rate; the payoff competing-risk sensitivity shows a payoff-censored 60-month default estimate up to **2.16x** the unconditional cumulative incidence. On the full 2019 test cohort, validation flags **6 of 10** bands amber (Jeffreys `p = 0.00205`) and `dti_band` population stability amber (PSI = **0.1186**). Validation rates the origination scorecard **fit with conditions** (0 red, 3 amber tests; 0 high, 3 medium, 4 low findings).

## Behavioural and lifetime PD

The behavioural 12-month PD model trains on **1,814,042** quarterly snapshots from March 2017 to June 2021 (**7,309** defaults) and tests out of time on **3,079,743** snapshots from March 2023 to June 2025 (**18,690** defaults across 5,973 loans). Test Gini is **0.806** (95% CI 0.799–0.814), above the training Gini of **0.784** (95% CI 0.771–0.797). See [12-month PD Gini](data/outputs/pd_12m/gini.csv).

Strong rank ordering masks severe calibration failure even after the intercept is recalibrated on **1,065,973** snapshots from 2022: their **0.392%** observed default rate is matched by the adjusted mean PD, up from **0.287%** raw. Independent validation still rates the 12-month PD **not fit** with **5 red tests and 5 high findings** ([12-month PD validation findings](data/outputs/val_pd_12m/findings.csv)):
- Observed 12-month default rates in test (**0.51%–0.68%** per quarter) exceed recalibrated predictions (**0.39%–0.47%**), flagging **10 of 10** test quarters red on calibration-in-the-large ([quarterly calibration](data/outputs/pd_12m/observed_vs_predicted_by_quarter.csv)).
- Both decile-level Jeffreys (`p = 0.0`, **4 of 10** recalibrated deciles outside 95% CI; top decile observed **4.59%** vs predicted **2.92%** in [PD-band calibration](data/outputs/pd_12m/calibration_by_pd_band.csv)) and Hosmer-Lemeshow (`p = 0.0`) fail red.
- Population stability fails red for loan age (`mob_band` PSI = **0.9746**) and estimated current LTV (`eltv_band` PSI = **0.3733**), reflecting an older, higher-equity live portfolio relative to the 2017–2021 training window.

The lifetime Markov chain (validated chain trained through December 2022, backtested over January 2023–June 2026) under-predicts defaults across every starting state and horizon, triggering **12 of 12 red backtest lights** ([lifetime backtest](data/outputs/pd_lifetime/backtest.csv), [lifetime validation findings](data/outputs/val_pd_lifetime/findings.csv)):
- `1 current`: observed/predicted ratio **1.18x** at 12m, **1.21x** at 24m, **1.21x** at 36m.
- `2 30 dpd`: **2.73x** at 12m, **3.56x** at 24m, **3.59x** at 36m.
- `3 60 dpd`: **1.18x** at 12m, **1.34x** at 24m, **1.37x** at 36m.
- `5 forbearance`: **2.77x** at 12m, **3.14x** at 24m, **3.24x** at 36m.

Roll-rate analysis explains the under-prediction: after COVID relief ended, the monthly 30-DPD cure rate fell from **54.5%** (95% CI 53.8%–55.2%) pre-COVID to **45.6%** (45.3%–45.9%) post-COVID, while the 30-to-60 DPD roll rate rose from **11.0%** (10.6%–11.5%) to **12.8%** (12.6%–13.0%) ([roll and cure rates](data/outputs/roll_rates/roll_and_cure_rates.csv)). To capture post-COVID behaviour, staging and ECL use a production chain refit on the latest 36 months of transitions; that production chain predicts **10.57%** cumulative 360-month PD for current loans—**3.85x** the validated chain's **2.75%**. A new rolling-origin backtest of the production specification finds only **11 of 72** cells inside their 95% intervals (**56 red, 5 amber**); the latest origin passes **0 of 4** cells. In addition, **76.1%** of live-book lifetime PD lies beyond the 36-month tested horizon.

Macro satellite scenarios (60% base, 15% upside, 25% downside) also fail validation. Downside shocks (+3.0 pp unemployment, -10.0% HPI) lie outside the benign 2016–2026 historical fit range and are capped inside the model ([scenario multipliers](data/outputs/scenarios/scenario_multipliers.csv)). Removing the cap adds **+1.18 percentage points** to weighted lifetime PD—an overlay equal to **13.1%** of model lifetime PD ([overlay register](data/outputs/scenarios/overlay_register.csv)). The corrected annual inputs reduce the extrapolation gap, but capped lifetime PD is **9.07%** in base and **8.97%** in downside, reversing the expected scenario order. Lifetime PD and scenarios remain **not fit**.

## Loss severity, exposure, and allowance

**LGD.** Loss severity uses Aalen-Johansen competing-risk loss probabilities (`P(loss | default)`) and EAD-weighted loss given loss (`LGL`) by LTV band on **143 training** (to December 2022) and **335 test** (January 2023–March 2026) resolved loss events ([LGD by band](data/outputs/lgd/lgd_by_band.csv)):
- `<=80%` LTV (74 train / 246 test): `P(loss)` = **6.6%** (5.6%–7.8%), pooled `LGL` = **16.9%** (14.1%–19.9%), **LGD = 1.12%**.
- `81–100%` LTV (61 train / 82 test): `P(loss)` = **16.0%** (12.9%–19.8%), pooled `LGL` = **16.9%** (14.1%–20.3%), **LGD = 2.71%**.
- `>100%` LTV (8 train / 7 test): `P(loss)` = **37.3%** (19.7%–57.0%), `LGL` = **36.5%** (29.6%–45.3%), **LGD = 13.61%**.

Pooling the adjacent LGL bands removes the inversion in training severity while retaining the `>100%` estimate. Validation still rates LGD **not fit** ([LGD findings](data/outputs/val_lgd/findings.csv)): `<=80%` test LGL is **16.9%** predicted vs **21.4%** realised (`p = 4.76e-05`, red), and `81–100%` is **16.9%** vs **24.0%** (`p = 0.000365`, red). Total test dollar loss is under-predicted by **25.3%** ($11.26M predicted vs $14.11M realised, red); the `>100%` band rests on just 8 training and 7 test events. Stage 3 now uses workout-age LGD from **1.76%** at 0–6 months in default to **5.34%** at 25+ months ([in-default LGD](data/outputs/lgd/lgd_in_default.csv)).

**EAD.** Method B (`schedule x uplift`) is selected by the smaller mean absolute dollar-weighted bias across horizons ([EAD error by horizon](data/outputs/ead/ead_error_by_horizon.csv)): **0.13%** versus **1.32%** for Method A. At 12, 24, and 36 months, Method B's dollar-weighted biases are **+0.09%**, **+0.21%**, and **-0.18%**, while its mean loan-relative biases are **+15.42%**, **+22.65%**, and **+77.30%**. The latter are distorted by near-zero actual balances. Validation rates EAD **fit with conditions** (0 red, 1 amber test; 0 high, 1 medium finding for the unguarded zero-rate formula) ([EAD findings](data/outputs/val_ead/findings.csv)).

**Staging and SICR.** Origination reference PD uses the age-matched 60-month vintage curve `s(a) x PD60_orig`, compared against scenario-weighted forward 12-month PD plus a 10 bp absolute floor (`0.0010`) and 30+ DPD / forbearance backstops. The rule selects multiplier **M = 5.0**, the largest candidate meeting the 60% training capture target (**62.1%** train capture, **4.7%** Stage 2 share; [staging notebook](notebooks/4_ifrs9_ecl/01_staging.ipynb)). On test snapshots (March 2023–June 2025), Stage 2 share is **5.3%** and 12-month default capture is **60.4%**. Across 6,481 defaults followed over a 24-month lead window, **5,548** had a prior Stage 2 flag (median lead **8.0 months**) and **933 defaults** (**14.4%**) were missed (never Stage 2 beforehand). Independent validation confirms **83.5%** 12-month capture on 6,387 mature defaults (**1,052** missed, median lead 7.0 months) and low quarterly stage ping-pong (**2.0%**), but rates staging **not fit**: switching from model 12-month PD to scenario-weighted forward PD drops June 2026 Stage 2 counts by **16,307 loans** (**-43.6%**, from **37,443** to **21,136**) and **$3,679.41M** of balance (**-44.6%**, from **$8,251.44M** to **$4,572.03M**), breaching the stability red threshold. At the reporting date, **2,160** performing new loans without a behavioural snapshot (**$764.25M**) receive an origination-based PD and Stage 1 treatment.

**Allowance and scenarios.** At June 2026 (`T = 2026-06`), the live portfolio comprises **343,769 loans** and **$86,467.28M** ($86.47B) of unpaid principal balance. Modeled (capped) ECL totals **$34.12M** (3.95 bps of balance); the adverse extrapolation PMA is **$15.23M** (**44.6%** of modeled ECL, **30.9%** of reported allowance), giving a **$49.34M** reported allowance (5.71 bps):

| Stage | Loans (share) | Balance ($M) | Modeled ECL ($M) | Reported Allowance ($M) | PMA ($M) | Reported Coverage |
| --- | --- | --- | --- | --- | --- | --- |
| Stage 1 | 320,096 (93.1%) | $81,242.16M | $2.92M ($2,918,309) | $12.07M ($12,070,447) | $9.15M ($9,152,139) | 0.0149% (1.49 bps) |
| Stage 2 | 21,136 (6.1%) | $4,572.03M | $12.54M ($12,539,709) | $18.61M ($18,614,101) | $6.07M ($6,074,392) | 0.4071% (40.71 bps) |
| Stage 3 | 2,537 (0.7%) | $653.08M | $18.66M ($18,657,013) | $18.66M ($18,657,013) | $0.00M ($0) | 2.8568% (285.68 bps) |
| **Total** | **343,769** | **$86,467.28M** | **$34.12M ($34,115,030)** | **$49.34M ($49,341,561)** | **$15.23M ($15,226,531)** | **0.0571% (5.71 bps)** |

By scenario ([ECL by scenario](data/outputs/ecl/ecl_by_scenario.csv)), Base (60% weight) is **$30.48M** capped vs **$30.50M** uncapped (**+$0.02M** extrapolation); Upside (15%) is **$28.81M** under either treatment (**$0.00M**); Downside (25%) is **$46.02M** capped vs **$106.87M** uncapped (**+$60.85M**). The PMA sums only positive scenario differences after weighting, with the downside contributing **$15.21M**. New loans without a behavioural snapshot contribute **$0.19M** to the reported allowance ([new-loan ECL](data/outputs/ecl/new_loan_ecl.csv)). Validation ([ECL validation](data/outputs/val_ecl_and_scenarios/checks.csv)) rates ECL and scenarios **not fit** due to the **44.6%** PMA size and **4** loan-level movement sign breaches (3 wrong 1→2, 1 wrong 2→1) between May and June 2026.

## Failure diagnosis (7.01)

[Notebook 7.01](notebooks/7_remediation/01_failure_diagnosis.ipynb) tests the 17 high validation findings under pre-registered margins and a December 2024 outcome seal. The post-COVID assessment cohort (September–December 2023) has **3,480 defaults** against **2,598** predicted (**O/E 1.34**) despite strong rank ordering (**Gini 0.773**, 95% CI **0.760–0.785**). Label and coverage changes (**H0**, alternate trigger share change **−0.0010**, 95% CI **−0.0043 to +0.0027**), a common intercept shift (**H1**, 0 of 10 held-out deciles equivalent; deciles 1–7 over-predict at **O/E 0.40–0.69** while deciles 9–10 under-predict at **1.23** and **1.16**), and population mix (**H3**, `O/E mix` **−0.572**, 95% CI **−0.629 to −0.508**, which shifts `O/E` in the opposite direction to **1.91** forward / **2.05** reverse) are all **ruled out** as primary explanations for PD under-prediction. Drifted-band calibration after the shift is **harmful** (e.g., `eltv_band 71–80` **O/E 1.464**, 95% CI **1.301–1.580**; `<=50` **O/E 0.780**, 95% CI **0.718–0.832**), while a pre-relief regime refit (**H4**, effect **+0.171**, 95% CI **0.148–0.192**) is inconclusive and exploratory macro/segment scans only motivate challenger testing.

For lifetime PD, prior arrears raise the controlled current-to-30 DPD hazard **22.98×** (loan-cluster 95% CI **22.42–23.55**), confirming a missing memory effect (**H9**); the prepayment counterfactual is **ruled out** (ratio **1.0004**, 95% CI **0.9995–1.0015**), and transition non-stationarity remains **inconclusive** under the full evidence rule (**+80.6%** standardised current-to-30 increase, 95% CI **+62.9% to +101.0%**, failing the combined 36-month error gate). The change-only macro model and cap produce downside multipliers below base in years 2 and 3 (**−0.182** each), confirming the scenario-ordering mechanism. Forward-PD staging cuts live Stage 2 by **43.6%** (**16,307** of **37,443** model-PD Stage 2 loans drop to Stage 1); the capped scenario ECL requires a **$15.23M** adjustment (**44.6%** of model ECL). LGD dollar-bias uncertainty spans **−10.7% to +45.3%** (point bias **+13.6%**, MDE **38.6%**), so sparse resolved-loss data do not settle its cause. These findings define four challenger tracks, followed by sealed 2025+ revalidation before any use-rating change.

## Monitoring and use decision

Ongoing monitoring ([monitoring summary](data/outputs/monitoring/monitoring_summary.csv)) reports origination-score PSI peaking at **0.1037** in 2020Q3 (amber against the 0.10/0.25 guide) and June 2026 12-month PD PSI at **0.0534** (green overall, though `mob_band` CSI reaches 2.67 in June 2026). Calibration monitoring flags **23 of 34** historical quarter-end dates outside the 95% confidence interval for 12-month PD. All **12 of 12** validated-chain lifetime backtests and **61 of 72** production-specification backtests lie outside their 95% intervals.

Independent validation ([validation findings log](data/outputs/val_findings_and_rating/findings_log.csv), [5.09 notebook](notebooks/5_model_validation/09_findings_and_rating.ipynb)) aggregates **104 automated tests** (67 green, 9 amber, **28 red**) and **33 findings** (**17 high**, 10 medium, 6 low) into the following use ratings:

| Notebook / Component | Red tests | Amber tests | High findings | Medium findings | Low findings | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| 5.02 Origination scorecard | 0 | 3 | 0 | 3 | 4 | **fit with conditions** |
| 5.03 12-month PD | 5 | 0 | 5 | 0 | 0 | **not fit** |
| 5.04 Lifetime PD & scenarios | 17 | 2 | 6 | 2 | 1 | **not fit** |
| 5.05 LGD | 3 | 3 | 3 | 3 | 0 | **not fit** |
| 5.06 EAD | 0 | 1 | 0 | 1 | 0 | **fit with conditions** |
| 5.07 Staging / SICR | 1 | 0 | 1 | 0 | 0 | **not fit** |
| 5.08 ECL & scenarios | 2 | 0 | 2 | 0 | 0 | **not fit** |
| **Overall allowance (ECL chain)** | **28** | **9** | **17** | **10** | **6** | **not fit** |

Cross-cutting conditions from 5.01 Scope and data add 1 medium finding (`estimated_ltv` complete for 91.7% of loan-months, amber) and 1 low finding (3-month cure rule verified by code review rather than re-derived).

**Use decision:** The origination scorecard is **fit with conditions** for rank ordering under monitoring of DTI drift, test-band calibration, and payoff sensitivity. EAD is also **fit with conditions** on dollar-weighted error, with a zero-rate formula control outstanding. The IFRS 9 allowance chain is **not fit** for use: 12-month PD calibration and stability, lifetime PD backtests and scenario ordering, LGD severity calibration and thin `>100%` sample, forward-PD staging shrinkage, and the **44.6%** ECL cap overlay require remediation before reliance in financial reporting.

## What the 2026-12 audit changed

- **Scenario horizon:** Annual inputs now use year-on-year changes matching the fit, rather than cumulative growth from month 0; base year-3 HPI growth changes from **9.4%** to **3.04%**, and the weighted lifetime-PD extrapolation gap falls from **4.35** to **1.18 percentage points**.
- **Adverse-only PMA:** The previous full uncapped-minus-capped treatment produced **$15.78M** and **$44.63M** reported. The corrected, positive-only scenario differences produce a **$15.23M** PMA and **$49.34M** reported after the other model changes; the same-run symmetric sensitivity also equals **$15.23M** ([PMA sensitivity](data/outputs/ecl/pma_sensitivity.csv)).
- **PD recalibration:** The 2022 window's raw mean 12-month PD of **0.287%** becomes **0.392%** after an intercept shift, matching its observed **0.392%**; the origination full-development mean shifts from **1.774%** to **1.433%**, matching its observed **1.433%**.
- **Survival hazards:** Monthly PD scaling now propagates survival, replacing linear scaling that capped **470–547** Stage 2 lifetime PDs above 100%; the saved ECL check finds **0** monthly PDs above 1.
- **Stage 3 workout age:** A single default-date LGD gave **$16.46M** of Stage 3 ECL; age-conditioned LGD produces **$18.66M**, with bands from **1.76%** at 0–6 months to **5.34%** at 25+ months in default.
- **New-loan staging:** The previously untested new-loan population now has an origination-based PD and explicit Stage 1 reason for all **4,444** loan-month observations across May and June; **2,160** are live at the reporting date (**$764.25M**) with **$0.19M** reported allowance.
- **Production backtest:** The production chain previously had **0** out-of-time backtests; its rolling-origin specification now has **72** cells, only **11** inside 95% intervals (**56 red, 5 amber**).
- **EAD dollar metric:** Method A's **1.32%** average absolute dollar bias gives way to Method B's **0.13%**; EAD moves from **not fit** (6 red tests) to **fit with conditions** (0 red, 1 amber).
- **LGD monotone bands:** Training LGL previously fell from **19.2%** to **14.4%** between the first two LTV bands. Pooling sets both to **16.9%**; test dollar-loss under-prediction remains material at **25.3%** (previously **19.0%**).

## Reference-run consistency limitation

The foundation through monitoring and independent validation reflect one consistent full-data execution of 23 notebooks on **2026-12-07** (12:37–13:36, 0 error cells; all saved checks pass) driven by a single configuration file, [config/settings.toml](config/settings.toml) (`mode = "full"`), with the 60-month scorecard design decided in DEC-025. Notebook 7.01 was executed separately on **2026-12-08** against that saved run. Folders bearing the `_dev` suffix under `data/outputs/` and `data/db/` are development-only runs restricted to 2016 originations and must not be mixed with the unsuffixed full-run outputs linked above.

Residual methodological limitations remain in the data and design: the 2016–2026 window contains no severe housing-price downturn; the 2019 out-of-time scorecard test overlaps the 2020–2021 COVID relief period and 2022+ vintages have only a 24-month early read; LGD loss counts are small and exclude unresolved or undisclosed episodes; and the production Markov specification fails most rolling-origin backtests.
