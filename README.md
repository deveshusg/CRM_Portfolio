# Consumer credit risk portfolio

Thirteen small studies follow a mortgage from underwriting to the monthly loss allowance. Start with the portfolio questions below. Each case has a runnable notebook, one main chart, aggregate tables and a short interpretation guide.

The included results use **simulated mortgage and card data**. The mortgage demonstration has 15 consecutive origination years from 2005 through 2019. The real-data import is provided separately and the project can rerun the cases when you supply the source files.

## Run the portfolio

Use Python 3.11 or newer from the project folder.

```powershell
python -m pip install -r requirements.txt
python run_portfolio.py demo
```

Open `outputs/demo/index.html` after the run. The command creates the data, runs all 13 cases and writes the HTML report. To open a notebook in VS Code, select the same Python environment. Start with notebook 00 if data still need to be prepared.

```powershell
python run_portfolio.py run --mode demo --case vintage --case roll_rates
python -m unittest discover -s tests
```

## Cases

| Case | Notebook | Main evidence |
|---|---|---|
| Which mortgage vintages deteriorated fastest? | [01 Vintage](notebooks/01_vintage.ipynb) | Cumulative default by age with counts in each risk set |
| What happens after a missed payment? | [02 Roll rates](notebooks/02_roll_rates.ipynb) | Transition matrix and three-month holdout |
| How well can we rank risk at origination? | [03 Origination](notebooks/03_origination.ipynb) | WOE bins, plain logistic benchmark and observed risk by band |
| Which active loans are most likely to default this year? | [04 12-month PIT](notebooks/04_pit_12m.ipynb) | Later-period calibration, AUC, KS and Brier score |
| What does one-year default risk look like across the cycle? | [05 12-month TTC](notebooks/05_ttc_12m.ipynb) | Same-account PIT/TTC comparison and reference-period sensitivity |
| When is a mortgage most likely to default? | [06 Lifetime PIT](notebooks/06_pit_lifetime.ipynb) | Default and payoff curves plus 12-, 24- and 60-month backtests |
| How does default risk build over a full cycle? | [07 Lifetime TTC](notebooks/07_ttc_lifetime.ipynb) | Lifetime curve by grade and the month-12 tie-out |
| How much is lost after mortgage default? | [08 LGD](notebooks/08_lgd.ipynb) | Exposure-weighted validation and unresolved-loss sensitivity |
| How much balance is outstanding at default? | [09 EAD](notebooks/09_ead.ipynb) | Balance errors and portfolio bias at four forecast horizons |
| When should a loan move to lifetime loss? | [10 Staging](notebooks/10_staging.ipynb) | Stage reasons, migration and scoring coverage |
| Why did the mortgage allowance change this month? | [11 ECL](notebooks/11_ecl.ipynb) | Reconciled bridge and three worked loan examples |
| Is the model still reliable on newer vintages? | [12 Monitoring](notebooks/12_monitoring.ipynb) | Drift and mature-cohort outcome monitoring |
| Which cardholders are likely to miss the next payment? | [13 Cards](notebooks/13_cards.ipynb) | Held-out lift and calibration for the next-month target |

## Run with source data

### Download and storage

Run `python download_public_data.py` to download the complete UCI source archive
and Freddie Mac's public user guide, release notes and file layout. It validates
the files and records URLs, UTC timestamps, sizes and SHA-256 checksums in
`data/raw/download_manifest.json`. Existing valid files are preserved.

Raw files stay under the already git-ignored `data/` directory:

- `data/raw/uci/`: complete original UCI archive (30,000 accounts).
- `data/raw/freddie/full/`: reserved for full-volume mortgage archives from Clarity.
- `data/raw/freddie/`: sample archives expected by the existing sample importer.
- `data/raw/macro/vintages/`: reserved for dated macro releases; latest-revised
  values must not be presented as historical as-of observations.
- `data/raw/documentation/`: official source definitions and release notes.

Freddie Mac downloads require registration/sign-in at
[Clarity SFLLD](https://claritydownload.fmapps.freddiemac.com/CRT/#/sflld).
Full-volume archives are distinct from annual samples. The current importer is
sample-specific and additionally selects 1,500 loans per year by default.
The July 2026 release changed file definitions; verify the downloaded release
against its supplied layout before importing. Downloading the public assets
does not switch the notebooks out of demo mode.

1. Sign into Freddie Mac Clarity and put the Standard annual `sample_YYYY.zip` archives in `data/raw/freddie/`. Start with one year for the vintage and roll-rate cases. Expand to 2005–2019 for modelling. The importer samples 1,500 eligible loans per year by default and retains their monthly histories. A custom folder can be passed as `--source-dir`. [Dataset and documentation](https://www.freddiemac.com/research/datasets/sf-loanlevel-dataset)
2. For the macro cases, put `macro_asof.csv` in `data/raw/` with columns `as_of,available_on,unemployment,hpi_growth`. Use one row per reporting month, ISO dates and percentages expressed as numbers such as 5.2. Enter the unemployment rate and year-over-year house-price growth known by that reporting month from the available releases. Use the latest release date of the inputs as `available_on`. Provide months before the first loan origin, and retain coverage into the final two reporting months you want to compare. Use dated releases, as revisions to a series can alter past values. [ALFRED](https://alfred.stlouisfed.org/) · [Unemployment](https://fred.stlouisfed.org/series/UNRATE) · [House Price Index](https://fred.stlouisfed.org/series/USSTHPI)
3. Save UCI's supplied ZIP or workbook in `data/raw/uci/`. The card case can run independently of the mortgage cases. [UCI source](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)

```powershell
python run_portfolio.py prepare --mode real --per-year 1500
python run_portfolio.py run --mode real --case vintage --case roll_rates
python run_portfolio.py run --mode real
```

To run only the card case from the UCI ZIP, use these commands from the project folder.

```powershell
$card = Get-ChildItem data/raw/uci -File | Select-Object -First 1
python run_portfolio.py import-cards --uci $card.FullName
python run_portfolio.py run --mode real --case cards
```

To use real data in notebooks, set `CRM_DATA_MODE=real` in the environment that starts Jupyter or VS Code. Cases report missing inputs or insufficient outcome coverage separately. The demo and real modes write to separate folders. Keep raw and loan-level processed files local. Freddie Mac permits certain aggregate research uses under its terms. [Freddie Mac terms](https://capitalmarkets.freddiemac.com/crt/docs/pdfs/fre_terms_conditions_sflld.pdf)

## Definitions and checks

- **Time and default.** The loan identifier gives the vintage quarter. The month before the first scheduled payment serves as an origination-date proxy. Months on book follow the original first-payment alignment. Default is first observed 90+ DPD, REO acquisition or an explicitly coded terminal credit event. Voluntary payoff competes with default. Incomplete reporting spells are censored. The stitched panel validates unique loan and loan-month keys.
- **PIT and TTC.** The behavior model takes a time-based holdout with a maturity embargo and can contain the same loan in different periods. The origination test uses later loans. The lifetime model propagates the live delinquency states, with cumulative event probabilities bounded by the probability mass available. PIT backtesting uses a flat forecast of the macro information available at the reporting date. TTC uses an equally weighted selection of historical paths on a fixed book. Long horizons use scenario assumptions where observed backtesting runs out. The outputs represent the equal-size vintage sample.
- **LGD and EAD.** UPB proxies exposure. Disclosed actual loss divided by default-date UPB proxies severity. The loss-disclosure date uses a three-month lag approximation. Disposition-only outcomes can be selective. The study preserves raw severity for validation and bounds modeled severity for allowance calculations. EAD forecasts scheduled principal and a fitted adjustment. Beyond 12 months the adjustment uses its 12-month horizon feature.
- **IFRS 9 staging and loss.** The stage comparison holds attained age fixed and uses an original-condition lifetime-risk proxy. Its severity thresholds, scenario weights, 30–59 DPD mapping and Stage 3 recovery lag are illustrative. The sample scope excludes previously defaulted loans once cured from the performing ECL book and displays scoring coverage. Stage 1 includes losses from defaults in the first 12 months or shorter expected life. The resulting shortfalls can occur later. Stage 2 uses lifetime default risk. Stage 3 estimates cash shortfalls on already-impaired exposures. The mortgage note rate approximates the original effective interest rate. [IFRS 9](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-9-financial-instruments/)
- **Allowance bridge.** The order is exits, entrants, portfolio changes, stage migration and the macro refresh. Interaction effects follow that order. For migrations into or out of Stage 3, the bridge uses the closest available old-stage counterfactual carried from the opening estimates. The ledger reconciles to one cent. The Stage 1 and lifetime totals are checked on the same performing loans.
