# CRM Portfolio v2: walkthrough, notebook by notebook and cell by cell

*Scope of this version:* the 13 build notebooks (data → portfolio analysis → models → IFRS 9 ECL → monitoring), as run on the full
data on 5 December 2026. The independent validation notebooks (`5_model_validation`) will be added in a later version.

## How to read this document

Open the notebook next to this document and read them side by side. For every notebook you get:

1. **An introduction**: the question the notebook answers, the credit-risk idea behind it, what goes in and what comes out.
2. **Cell by cell**: each notebook cell reproduced as it is (markdown cells as quotes, code cells as code, with a short excerpt
   of the output from the full-data run), followed by **Explained**: what the code does line by line where it is not obvious,
   why it is done this way, the concept or formula behind it, and what the output tells us.
3. **What to take away**: the three or four points worth remembering.

Cells that only print a heading or repeat the next code cell's comment have no separate explanation.

## What "full data" means here

Freddie Mac's Single-Family Loan-Level Dataset, all 42 origination quarters from 2016Q1 to 2026Q2 (19.2 million loans), with
monthly performance up to **T = June 2026**. The project works on a **3% random sample per origination quarter**: 577,065 loans and
26.4 million loan-months. Rates (PD, LGD, coverage) carry over to the whole book; dollar amounts are about 1/33 of the whole book.

## The project in one picture

```text
 raw Freddie files (84)                                    IFRS 9 allowance at T
        │                                                           ▲
 1.01 data foundation ──► 1.02 EDA                                  │
        │                                                     4.02 ECL = Σ PD × LGD × EAD × DF
        ├──► 2.01 vintage curves ─────────────────┐                 ▲          (3 scenarios, weighted)
        ├──► 2.02 roll rates                      │                 │
        │                                         ▼                 │
        ├──► 3.01 origination scorecard ──► 4.01 staging (SICR: PD now vs PD at origination)
        ├──► 3.02 12-month PD (behavioural) ──────┘                 │
        ├──► 3.03 lifetime PD (Markov chain) ───────────────────────┤
        ├──► 3.04 macro scenarios (PD multipliers) ─────────────────┤
        ├──► 3.05 LGD (P(loss) × loss given loss) ──────────────────┤
        └──► 3.06 EAD (amortisation schedule) ──────────────────────┘
                                                         6.01 monitoring (PSI, backtests)
```

Each notebook reads the databases of the notebooks before it (always read-only), and writes exactly one database of its own in
`data/db/` plus charts and CSVs in `data/outputs/<name>/`.

## House rules you will see in every notebook

| Rule | Why |
| --- | --- |
| One step per cell; a markdown cell before every code cell; code cells of 5–25 lines | Each cell can be read and checked on its own |
| No lambdas, helper functions or classes; no nested comprehensions | The notebook reads top to bottom like a report, with no hidden logic |
| All settings in one cell at the top | Every assumption is visible in one place |
| Charts at 300 dpi, labelled axes with units, titles computed from the data | A title cannot claim something the numbers do not show |
| Every rate with a 95% interval and a method note | Defaults are rare; a rate without its uncertainty misleads |
| Checks: expected vs actual, appended to `check_results`, `assert` | The notebook proves its own output |
| Build in `<name>.tmp.duckdb`, rename to `<name>.duckdb` only if every check passed | A later notebook can never read a broken database |
| DuckDB SQL for anything large; pandas only for small result tables | The machine has 16 GB of RAM; the data is far bigger |

## Glossary

| Term | Meaning |
| --- | --- |
| UPB | Unpaid principal balance |
| DPD | Days past due; Freddie reports it in 30-day buckets (`00` current, `01` 30–59, `02` 60–89, `03` 90–119, ...) |
| MOB | Months on book (loan age) |
| LTV / ELTV | Loan-to-value at origination / Freddie's estimated current LTV (marked to house prices) |
| DTI | Debt-to-income ratio at origination |
| Vintage | Origination quarter of a loan |
| Default (project definition) | 90+ DPD, REO acquired, or a zero-balance exit with a credit loss (codes 02, 03, 09, 15); forbearance months excluded |
| Episode | Consecutive default months of one loan, ending after 3 clean months in a row (cure) |
| PD / LGD / EAD | Probability of default / loss given default / exposure at default |
| ECL | Expected credit loss: IFRS 9's allowance, $\sum$ PD × LGD × EAD × discount factor |
| Stage 1 / 2 / 3 | IFRS 9: performing (12-month ECL) / significant increase in credit risk (lifetime ECL) / credit-impaired (lifetime ECL) |
| SICR | Significant increase in credit risk: the stage 1 → 2 trigger |
| WOE / IV | Weight of evidence / information value: scorecard binning statistics |
| Gini | 2 × AUC − 1: how well a score ranks bads above goods |
| PSI / CSI | Population / characteristic stability index: has the population shifted since development? |
| PMA | Post-model adjustment: an amount booked on top of the model ECL for something the model cannot capture |
| T | The reporting date: the last month in the data (June 2026) |

## Key full-data results (5 December 2026 run)

| Item | Value |
| --- | --- |
| Sample | 577,065 loans, 26.4 million loan-months, 10,425 default episodes |
| Live book at T | 343,769 loans, $86.5bn balance |
| Stages at T | 329,987 / 11,245 / 2,537 loans |
| Model ECL | $28.76m |
| Post-model adjustment | $15.63m (35% of the allowance) |
| Reported allowance | $44.39m (5.1 bp of balance) |

## Contents

- [1.01 Data foundation](#101-data-foundation) · `notebooks/1_data/01_data_foundation.ipynb`
- [1.02 Exploratory data analysis](#102-exploratory-data-analysis) · `notebooks/1_data/02_eda.ipynb`
- [2.01 Vintage analysis](#201-vintage-analysis) · `notebooks/2_portfolio_analysis/01_vintage.ipynb`
- [2.02 Roll rates](#202-roll-rates) · `notebooks/2_portfolio_analysis/02_roll_rates.ipynb`
- [3.01 Origination scorecard](#301-origination-scorecard) · `notebooks/3_model_development/01_origination_scorecard.ipynb`
- [3.02 12-month PD](#302-12-month-pd) · `notebooks/3_model_development/02_pd_12m.ipynb`
- [3.03 Lifetime PD](#303-lifetime-pd) · `notebooks/3_model_development/03_pd_lifetime.ipynb`
- [3.04 Macro scenarios](#304-macro-scenarios) · `notebooks/3_model_development/04_scenarios.ipynb`
- [3.05 LGD](#305-lgd) · `notebooks/3_model_development/05_lgd.ipynb`
- [3.06 EAD](#306-ead) · `notebooks/3_model_development/06_ead.ipynb`
- [4.01 Staging and SICR](#401-staging-and-sicr) · `notebooks/4_ifrs9_ecl/01_staging.ipynb`
- [4.02 ECL](#402-ecl) · `notebooks/4_ifrs9_ecl/02_ecl.ipynb`
- [6.01 Monitoring](#601-monitoring) · `notebooks/6_monitoring/01_monitoring.ipynb`


---

# 1.01 Data foundation

*Notebook:* `notebooks/1_data/01_data_foundation.ipynb` · 132 cells

**What this notebook is for.** Every number in the project traces back to this notebook. It turns 84 raw Freddie Mac text files
(19.2 million loans, hundreds of millions of monthly rows) into one small, checked database, `data_foundation.duckdb`, that every
later notebook reads. Think of it as the bank's "data mart" step: before anyone builds a model, someone has to prove that the loan
tape is complete, that the sample is representative, and that "default" means the same thing everywhere.

**What it produces** (tables in `data/db/data_foundation.duckdb`):

| Table | Grain | Used by |
| --- | --- | --- |
| `loans` | one row per sampled loan (31 origination fields + vintage helpers) | everything |
| `loan_months` | one row per loan per reporting month, with default / forbearance / clean flags | everything |
| `default_episodes` | one row per default episode (start, trigger, cure) | vintage, roll rates, LGD, PD |
| `raw_quarter_totals` | raw vs sampled loans and balance per vintage quarter | validation 5.01 |
| `windows` | observation / performance / test windows per model | every model notebook |
| `windows` is the only population definition saved | the model populations in sections 8–9 are temporary tables: they are cut here to *prove* the windows work, and each model notebook re-derives its own population from `loan_months` with the same rules | |
| `run_info` | T, sample %, seed, build time | every notebook reads T from here |

**The three ideas to understand before reading the cells.**

1. *Stratified sampling.* We keep 3% of loans **inside each vintage quarter**, not 3% of the whole file. A simple random 3% would
   give each quarter roughly 3% too, but only on average; stratifying makes it exact, so the vintage mix of the sample equals the
   vintage mix of the book. That matters because risk differs strongly by vintage (2020–21 refinance loans are very different from
   2016–19 purchase loans). The sample is also **reproducible**: same seed, same loans, every run.
2. *A default definition with three parts.* In underwriting language: a loan is in default when it is 90+ days past due (DPD), when
   the property has been taken (REO), or when the loan left the book with a credit loss (short sale, third-party sale, REO sale, note
   sale). This is the usual "90 DPD or unlikely to pay" idea (Basel CRE36.69 / IFRS 9 B5.5.37 rebuttable presumption). The twist is
   **forbearance**: in 2020–21 millions of borrowers were allowed to skip payments under COVID relief. They show as 90+ DPD in the tape
   but were not credit defaults in the economic sense, so a forbearance month is never a default month (unless the loan actually
   left with a loss).
3. *Default episodes and cures.* A loan can default, recover, and default again. We collapse consecutive default months into an
   **episode** that ends ("cures") after 3 clean months in a row. This is what makes the default rate a rate of *events*, not of
   months, and it is what LGD (which outcome did the episode end in?) and the PD models (did an episode start in the window?) need.

**Windows.** Each model needs an *observation window* (when we look at a loan), a *performance window* (how long we watch it) and an
*out-of-time test* window (a later period never used for fitting). They are all defined relative to **T**, the last reporting month,
which the notebook reads from the data (T = June 2026).

**Full-data headline numbers.** 19,235,586 raw loans → 577,065 sampled (exactly 3% per quarter) → 26.4 million loan-months →
10,425 default episodes on 9,289 loans, 1,136 of them re-defaults; 5,891 episodes cured. All 33 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 1.01 Data foundation
>
> **Question:** what data do we have, which time windows do we use, and does the cut match the plan?
>
> This notebook:
> 1. checks that all the raw Freddie Mac files are there,
> 2. draws a 3% random sample of loans and keeps each sampled loan's full monthly history,
> 3. marks every month as default, forbearance or clean, and groups default months into **default episodes**,
> 4. sets the observation and performance windows for each model and proves the cut matches the design rules,
> 5. saves everything to `data_foundation.duckdb`, which every later notebook reads.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

**Explained.** **The style block.** Every notebook starts with the same block so all charts look like one report. `plt.rcParams.update` sets
matplotlib defaults once instead of styling every chart by hand. Two things matter for the project rules: `savefig.dpi = 300` (every
saved PNG is print quality) and a **fixed colour order** (`COLORS`), so "series 1" is always the same blue in every notebook.
`SEQ_CMAP` (one hue, light→dark) is for magnitudes such as transition-matrix heatmaps; `DIV_CMAP` (blue–white–red) is for things
with a meaningful midpoint, such as predicted minus observed.

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import shutil
import time
import zipfile
from pathlib import Path

import duckdb
import numpy as np
import matplotlib.dates as mdates
import pandas as pd
from matplotlib.patches import Patch
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

**Explained.** **Libraries.** `duckdb` is the workhorse: an in-process SQL database that reads the pipe-delimited text files straight from disk
and handles tables far larger than RAM by spilling to disk. pandas is only used for small result tables. `proportion_confint` gives
confidence intervals for rates later on (the project rule: every rate gets a 95% CI). `notebook_start` lets the last cell report the
run time.

#### Cell 5 · markdown

> ## Settings
>
> Every path, date and rule this notebook uses is in the next cell, so nothing is hidden further down.
> A month is always written as its first day: `2019-12-01` means December 2019.

**Explained.** The settings cell pattern: **every** tunable number lives in one cell at the top. A reviewer (or you, in a year) can see every
assumption without reading 130 cells. Months are always stored as the first day of the month, which makes date arithmetic exact.

#### Cell 6 · code

```python
# Settings: every path, date and rule used in this notebook
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"
TXT_FOLDER = PROJECT / "data/raw/freddie/txt"
ZIP_FOLDER = PROJECT / "data/raw/freddie/zip"

DB_FILE = PROJECT / "data/db/data_foundation.duckdb"
TMP_DB_FILE = PROJECT / "data/db/data_foundation.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/data_foundation"

# Input quarters
FIRST_QUARTER, LAST_QUARTER = "2016Q1", "2026Q2"
RUN_EXTRACTION = True  # extracts only quarters whose text files are missing

# Sample: the only switch between a build run (3%) and a full run (up to 100%)
SAMPLE_PCT = 3
RANDOM_SEED = 0.2016  # DuckDB's setseed() takes a number between -1 and 1

# Default definition (design rule)
DEFAULT_DPD = 3                                # delinquency status 03 = 90-119 days past due
DEFAULT_ZB_CODES = "('02', '03', '09', '15')"  # zero-balance codes that are credit-loss events
FORBEARANCE_CODES = "('F', 'R', 'T')"          # borrower assistance plan: forbearance, repayment, trial
CURE_MONTHS = 3                                # clean months in a row that end a default

# Windows (design rule)
SCORECARD_TRAIN_START, SCORECARD_TRAIN_END = "2016-01-01", "2019-12-01"
SCORECARD_EXCLUDED_START, SCORECARD_EXCLUDED_END = "2020-01-01", "2021-12-01"
SCORECARD_TEST_START = "2022-01-01"
PD12_TRAIN_START, PD12_TRAIN_END = "2017-03-01", "2021-06-01"
PD12_TEST_START = "2023-03-01"
LIFETIME_TRAIN_END, LIFETIME_TEST_START = "2022-12-01", "2023-01-01"
LGD_TRAIN_END, LGD_TEST_START = "2022-12-01", "2023-01-01"
SCORECARD_MONTHS, PD12_MONTHS, LGD_LOSS_LAG_MONTHS = 24, 12, 3
SCORECARD_MAX_FIRST_MOB, PD12_MIN_MOB = 2, 6
MAX_FIRST_PAYMENT_GAP = 5   # months from the start of the origination quarter to the first payment; normal is 1-5
REPORTING_LAG_MONTHS = 6    # loans whose first payment is this recent may not be in the performance files yet

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** **Line by line.**
- `PROJECT = Path.cwd().parents[1]`: Jupyter runs a notebook with its own folder as the working directory
  (`<project>/notebooks/1_data`), so two levels up is the project root. The `assert` fails loudly if the notebook is run from somewhere
  else, instead of silently writing files to the wrong place.
- `DB_FILE` / `TMP_DB_FILE`: the database is built under a temporary name and renamed only at the end (see cell 23).
- `SAMPLE_PCT = 3`, `RANDOM_SEED = 0.2016`: the sample size and the seed. DuckDB's `setseed()` takes a number in [-1, 1].
- **Default definition.** `DEFAULT_DPD = 3` means Freddie's delinquency status `03` (90–119 days past due) or worse.
  `DEFAULT_ZB_CODES` are the zero-balance codes that mean the loan left with a credit loss: `02` third-party sale, `03` short sale or
  charge-off, `09` REO disposition, `15` note sale. (Code `01`, voluntary payoff, is deliberately **not** in the list.)
  `FORBEARANCE_CODES` are the Borrower Assistance Plan codes F/R/T. `CURE_MONTHS = 3` is the probation period.
- **Windows.** The scorecard trains on 2016–2019 vintages and tests on 2022+ vintages, leaving out 2020–21 (refinance boom +
  forbearance: an unusual population). The 12-month PD trains on quarter-end snapshots March 2017–June 2021 and tests from March 2023.
  Lifetime PD and LGD train up to December 2022 and test from January 2023. These were fixed in the project design before looking at results.
- `SCORECARD_MAX_FIRST_MOB = 2`: a loan enters the scorecard only if we see it from (almost) day one; otherwise early defaults could
  be missing. `PD12_MIN_MOB = 6`: behavioural PD needs at least 6 months of payment history.
- `MAX_FIRST_PAYMENT_GAP = 5` and `REPORTING_LAG_MONTHS = 6` were added after the first full run (DEC-015): a handful of loans were
  delivered to Freddie long after origination, so their "first 24 months" would start late; and the newest loans may not appear in
  the performance file yet.
- `check_results`: every check in the notebook appends one row; the final cell prints them all and the save step refuses to save if
  any failed.

#### Cell 7 · markdown

> ## 1. Are all the raw files there?
>
> Freddie Mac publishes two text files per origination quarter:
> - `orig_YYYYQn.txt`: one row per loan, with what was known when the loan was made (credit score, LTV, DTI, balance, rate, ...);
> - `perf_YYYYQn.txt`: one row per loan per month, with what happened afterwards (balance, days past due, payoff or loss).
>
> The project covers 42 quarters, 2016Q1 to 2026Q2, so we expect 84 files.

**Explained.** Why two files: the **origination** file is the application form (what the underwriter knew), the **performance** file is the
servicing tape (what happened afterwards). Keeping them separate is also what protects the scorecard from leakage: the scorecard may
only use origination fields.

#### Cell 8 · code

```python
# List the 42 quarters we expect, and find any quarter whose text files are missing
expected_quarters = [str(quarter) for quarter in pd.period_range(FIRST_QUARTER, LAST_QUARTER, freq="Q")]

missing_quarters = []
for quarter in expected_quarters:
    orig_exists = (TXT_FOLDER / f"orig_{quarter}.txt").exists()
    perf_exists = (TXT_FOLDER / f"perf_{quarter}.txt").exists()
    if not (orig_exists and perf_exists):
        missing_quarters.append(quarter)

print(f"Quarters expected: {len(expected_quarters)} ({expected_quarters[0]} to {expected_quarters[-1]})")
print(f"Quarters with a missing file: {len(missing_quarters)} {missing_quarters}")
```

<details><summary>Output on the full data</summary>

```text
Quarters expected: 42 (2016Q1 to 2026Q2)
Quarters with a missing file: 0 []
```
</details>

**Explained.** `pd.period_range("2016Q1", "2026Q2", freq="Q")` produces the 42 quarter labels. The loop checks both files for each quarter and
collects any quarter with a missing file. Output: nothing missing.

#### Cell 9 · markdown

> The files were extracted by hand. The next cell only extracts a quarter if it is missing:
> each annual zip holds quarterly zips, and each quarterly zip holds the two text files. A file that already exists is never overwritten.

#### Cell 10 · code

```python
# Extract only the missing quarters: annual zip -> quarterly zip -> the two text files
extracted = 0
if RUN_EXTRACTION:
    for quarter in missing_quarters:
        scratch_zip = TXT_FOLDER.parent / f"scratch_{quarter}.zip"  # temporary copy of the quarterly zip
        with zipfile.ZipFile(ZIP_FOLDER / f"historical_data_{quarter[:4]}.zip") as annual_zip:
            with annual_zip.open(f"historical_data_{quarter}.zip") as source, open(scratch_zip, "wb") as target:
                shutil.copyfileobj(source, target)
        with zipfile.ZipFile(scratch_zip) as quarter_zip:
            for kind in ["orig", "perf"]:
                target_file = TXT_FOLDER / f"{kind}_{quarter}.txt"
                if not target_file.exists():  # never overwrite a file that is already there
                    with quarter_zip.open(f"{kind}_{quarter}.txt") as source, open(target_file, "wb") as target:
                        shutil.copyfileobj(source, target)
        scratch_zip.unlink()  # remove the temporary copy
        extracted = extracted + 1
else:
    print("RUN_EXTRACTION is False in this run, so nothing is extracted.")

print(f"Quarters missing: {len(missing_quarters)}; extracted: {extracted}")
```

<details><summary>Output on the full data</summary>

```text
Quarters missing: 0; extracted: 0
```
</details>

**Explained.** Only runs for missing quarters (none on this run). The nesting is Freddie's: one zip per year, holding one zip per quarter, holding
the two text files. Files that already exist are never overwritten: raw data is read-only by rule.

#### Cell 11 · markdown

> ### File check
>
> Before reading anything we check the folder: 84 text files, 42 of each kind, every quarter present, and no empty file.
> Anything else in the folder (for example a half-written `.part` file) is listed, not silently ignored.

#### Cell 12 · code

```python
# Take stock of the text folder after any extraction
orig_txt = sorted(TXT_FOLDER.glob("orig_*Q*.txt"))
perf_txt = sorted(TXT_FOLDER.glob("perf_*Q*.txt"))
present = [f.name for f in orig_txt + perf_txt]
still_missing = [q for q in expected_quarters if f"orig_{q}.txt" not in present or f"perf_{q}.txt" not in present]
empty_files = [f.name for f in orig_txt + perf_txt if f.stat().st_size == 0]
other_files = [f.name for f in TXT_FOLDER.iterdir() if f.name not in present]

print(f"orig files: {len(orig_txt)}, perf files: {len(perf_txt)}")
print(f"Quarters still missing: {still_missing}")
print(f"Empty files: {empty_files}")
print(f"Other files in the folder (not read): {other_files}")
```

<details><summary>Output on the full data</summary>

```text
orig files: 42, perf files: 42
Quarters still missing: []
Empty files: []
Other files in the folder (not read): []
```
</details>

**Explained.** `glob("orig_*Q*.txt")` lists the files; the cell also lists *anything else* in the folder. A half-downloaded `.part` file or an
unexpected extra file is shown rather than silently ignored.

#### Cell 13 · markdown

> Check: 84 files (42 + 42), no missing quarter, no empty file.

#### Cell 14 · code

```python
# Check: 84 files (42 + 42), no missing quarter, no empty file
expected = "84 files = 42 orig + 42 perf, 0 missing quarters, 0 empty"
actual = (f"{len(present)} files = {len(orig_txt)} orig + {len(perf_txt)} perf, "
          f"{len(still_missing)} missing quarters, {len(empty_files)} empty")
passed = len(orig_txt) == 42 and len(perf_txt) == 42 and len(still_missing) == 0 and len(empty_files) == 0

print(f"Expected: {expected}\nActual:   {actual}")
check_results.append(["raw files complete", expected, actual, passed])
assert passed, "Raw files are incomplete"
```

<details><summary>Output on the full data</summary>

```text
Expected: 84 files = 42 orig + 42 perf, 0 missing quarters, 0 empty
Actual:   84 files = 42 orig + 42 perf, 0 missing quarters, 0 empty
```
</details>

**Explained.** **The check pattern** used throughout the project: state the expectation, compute the actual, print both, append a row to
`check_results`, and `assert`. If an assert fails the notebook stops, and (since the save guard) nothing is saved.

#### Cell 15 · markdown

> Check: the first line of every file has 31 fields (orig) or 35 fields (perf), as in the July 2026 layout.

#### Cell 16 · code

```python
# Check: the first line of every file has 31 fields (orig) or 35 fields (perf), as in the July 2026 layout
wrong_width = []
for text_file in orig_txt + perf_txt:
    with open(text_file, encoding="utf-8") as handle:
        first_line = handle.readline().rstrip("\r\n")
    expected_fields = 31 if text_file.name.startswith("orig") else 35
    if len(first_line.split("|")) != expected_fields:
        wrong_width.append(text_file.name)

expected, actual = 0, len(wrong_width)
print(f"Files with the wrong number of fields: expected {expected}, got {actual} {wrong_width}")
check_results.append(["field count on first line", expected, actual, actual == expected])
assert actual == expected, "A file does not match the July 2026 layout"
```

<details><summary>Output on the full data</summary>

```text
Files with the wrong number of fields: expected 0, got 0 []
```
</details>

**Explained.** A cheap layout check: Freddie changed the file layout several times over the years (fields were added). Counting the `|`-separated
fields on the first line of each file proves every file uses the July 2026 layout (31 origination fields, 35 performance fields)
before we read them with a fixed column list.

#### Cell 17 · markdown

> ## 2. Read the origination files and draw the 3% sample
>
> DuckDB reads the text files straight from disk with SQL, so the millions of raw rows never go through pandas.
> Column names follow Freddie's July 2026 file layout (`data/raw/documentation/freddie_file_layout_july_2026.xlsx`),
> and every column gets an explicit type so nothing is guessed.

**Explained.** Why DuckDB and not pandas: the performance files hold hundreds of millions of rows; pandas would need tens of GB of RAM. DuckDB
streams them from disk with SQL and keeps only what we ask for.

#### Cell 18 · code

```python
# The quarters this run reads: all of them
read_quarters = list(expected_quarters)
orig_files = [str(TXT_FOLDER / f"orig_{q}.txt") for q in read_quarters]
perf_files = [str(TXT_FOLDER / f"perf_{q}.txt") for q in read_quarters]

print(f"Reading {len(read_quarters)} quarters: {read_quarters[0]} to {read_quarters[-1]}")
```

<details><summary>Output on the full data</summary>

```text
Reading 42 quarters: 2016Q1 to 2026Q2
```
</details>

**Explained.** The full run reads all 42 quarters. (The development version read only 2016.)

#### Cell 19 · markdown

> Origination file: the 31 columns in layout order, with their types.

#### Cell 20 · code

```python
# Origination file: the 31 columns in layout order, with their types
orig_columns = {
    "credit_score": "INTEGER", "first_payment_date": "VARCHAR", "first_time_homebuyer": "VARCHAR",
    "maturity_date": "VARCHAR", "msa": "VARCHAR", "mi_pct": "INTEGER", "number_of_units": "INTEGER",
    "occupancy_status": "VARCHAR", "orig_cltv": "INTEGER", "orig_dti": "INTEGER", "orig_upb": "DOUBLE",
    "orig_ltv": "INTEGER", "orig_interest_rate": "DOUBLE", "channel": "VARCHAR",
    "prepayment_penalty": "VARCHAR", "amortization_type": "VARCHAR", "property_state": "VARCHAR",
    "property_type": "VARCHAR", "postal_code": "VARCHAR", "loan_id": "VARCHAR", "loan_purpose": "VARCHAR",
    "orig_loan_term": "INTEGER", "number_of_borrowers": "INTEGER", "seller_name": "VARCHAR",
    "super_conforming": "VARCHAR", "pre_harp_loan_id": "VARCHAR", "special_eligibility_program": "VARCHAR",
    "harp_indicator": "VARCHAR", "property_valuation_method": "VARCHAR", "interest_only": "VARCHAR",
    "vantage_score_4": "INTEGER",
}
print(len(orig_columns), "origination columns")
```

<details><summary>Output on the full data</summary>

```text
31 origination columns
```
</details>

**Explained.** Explicit types: `credit_score` as INTEGER, dates as VARCHAR (they are `YYYYMM` text, converted later), balances as DOUBLE. Typing every
column means DuckDB never guesses (a guessed type can silently turn a code like `09` into the number 9).

#### Cell 21 · markdown

> Performance file: the 35 columns in layout order, with their types.

#### Cell 22 · code

```python
# Performance file: the 35 columns in layout order, with their types
perf_columns = {
    "loan_id": "VARCHAR", "period": "VARCHAR", "current_upb": "DOUBLE", "delinquency_status": "VARCHAR",
    "loan_age": "INTEGER", "remaining_months": "INTEGER", "defect_settlement_date": "VARCHAR",
    "modification_flag": "VARCHAR", "zero_balance_code": "VARCHAR", "zero_balance_date": "VARCHAR",
    "current_interest_rate": "DOUBLE", "current_deferred_upb": "DOUBLE", "ddlpi": "VARCHAR",
    "mi_recoveries": "DOUBLE", "net_sales_proceeds": "VARCHAR", "non_mi_recoveries": "DOUBLE",
    "total_expenses": "DOUBLE", "legal_costs": "DOUBLE", "maintenance_costs": "DOUBLE",
    "taxes_insurance": "DOUBLE", "misc_expenses": "DOUBLE", "actual_loss": "DOUBLE",
    "cumulative_mod_costs": "DOUBLE", "step_rate_indicator": "VARCHAR", "payment_deferral": "VARCHAR",
    "estimated_ltv": "INTEGER", "zero_balance_removal_upb": "DOUBLE", "delinquent_accrued_interest": "DOUBLE",
    "delinquency_due_to_disaster": "VARCHAR", "borrower_assistance_plan": "VARCHAR",
    "current_period_mod_costs": "DOUBLE", "current_interest_bearing_upb": "DOUBLE",
    "mi_cancellation": "VARCHAR", "servicer_name": "VARCHAR", "bankruptcy_cramdown_costs": "DOUBLE",
}
print(len(perf_columns), "performance columns")
```

<details><summary>Output on the full data</summary>

```text
35 performance columns
```
</details>

**Explained.** The same for the 35 performance fields. The important ones for credit risk: `current_upb` (balance), `delinquency_status` (DPD
bucket), `loan_age` (months on book), `zero_balance_code` (why the loan left), `estimated_ltv` (Freddie's mark-to-market LTV, used by
the behavioural PD), `borrower_assistance_plan` (forbearance), and the loss fields (`net_sales_proceeds`, expenses, `actual_loss`)
used by LGD.

#### Cell 23 · markdown

> We build the database in a **temporary file** and only rename it to its final name in the very last cell,
> after every check has passed. That way a later notebook can never read a half-built database.

#### Cell 24 · code

```python
# Open a fresh temporary database
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()  # this machine has 16 GB of RAM

print("Working database:", TMP_DB_FILE)
```

<details><summary>Output on the full data</summary>

```text
Working database: E:\Repos\CRM Portfolio\data\db\data_foundation.tmp.duckdb
```
</details>

**Explained.** **Atomic save.** The database is built as `data_foundation.tmp.duckdb`. Only after all checks pass does the last cell rename it to
`data_foundation.duckdb` (`os.replace` is atomic on the same disk). So a crash, a failed check or a half-finished run can never leave a
broken database where the next notebook would read it. `memory_limit = '8GB'` keeps DuckDB within half of the machine's 16 GB; above
that it spills to disk.

#### Cell 25 · markdown

> Read every origination row (all loans, before sampling) into a temporary table.

#### Cell 26 · code

```python
# Read every origination row (all loans, before sampling) into a temporary table
con.sql(f'''
    CREATE TEMP TABLE raw_orig AS
    SELECT *
    FROM read_csv({orig_files}, delim = '|', header = false, quote = '', nullstr = '',
                  columns = {orig_columns})
''')
print(f"Origination rows read: {con.sql('SELECT count(*) FROM raw_orig').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Origination rows read: 19,235,586
```
</details>

**Explained.** `read_csv([...42 files...], delim='|', header=false, quote='', nullstr='', columns={...})`: one SQL statement reads every origination
file. `quote=''` because Freddie's files never quote fields; `nullstr=''` turns empty fields into NULL. Result: **19,235,586 loans**
originated 2016Q1–2026Q2. `TEMP TABLE` means it is not saved in the database file.

#### Cell 27 · markdown

> ### Vintage quarter
>
> A loan id looks like `F16Q10000002`. Characters 2 to 5 (`16Q1`) are the year and quarter the loan was originated: its **vintage**.
> Freddie does not publish an origination date, so the vintage quarter is what we use for every origination window.
> We also store the first day of that quarter (`orig_quarter_start`) so windows can be compared as dates.

**Explained.** Freddie does not publish the origination date, only the first payment date. The loan id encodes the **vintage quarter** (`F16Q1...`
→ 2016Q1). Using the vintage quarter for every window keeps the definitions simple and auditable.

#### Cell 28 · code

```python
# Count loans and original balance per vintage quarter, before sampling
con.sql('''
    CREATE TEMP TABLE raw_totals AS
    SELECT '20' || substring(loan_id, 2, 4) AS orig_quarter,
           count(*)                         AS raw_loans,
           sum(orig_upb)                    AS raw_orig_upb
    FROM raw_orig
    GROUP BY orig_quarter
''')
con.sql("SELECT * FROM raw_totals ORDER BY orig_quarter").df()
```

<details><summary>Output on the full data</summary>

```text
orig_quarter  raw_loans  raw_orig_upb
0        2016Q1     308511  6.847815e+10
1        2016Q2     431540  1.022208e+11
2        2016Q3     477475  1.157544e+11
3        2016Q4     472042  1.120049e+11
4        2017Q1     290601  6.541470e+10
5        2017Q2     337270  7.841786e+10
6        2017Q3     391807  9.170710e+10
7        2017Q4     360105  8.239201e+10
8        2018Q1     296816  6.955758e+10
9        2018Q2     364502  8.607187e+10
10       2018Q3     336669  7.881866e+10
11       2018Q4     287447  6.451026e+10
12       2019Q1     279861  6.662187e+10
13       2019Q2     413821  1.063056e+11
14       2019Q3     542237  1.430603e+11
15       2019Q4     545225  1.430569e+11
16       2020Q1     517072  1.404317e+11
17       2020Q2     926253  2.608250e+11
18       2020Q3    1187782  3.521952e+11
19       2020Q4    1282634  3.792310e+11
20       2021Q1    1219582  3.550138e+11
21       2021Q2     967259  2.745754e+11
22       2021Q3    1045328  3.036270e+11
23       2021Q4     864198  2.500160e+11
24       2022Q1     583706  1.695477e+11
25       2022Q2     437886  1.327138e+11
26       2022Q3     336780  1.028676e+11
27       2022Q4     222381  6.680232e+10
28       2023Q
... (truncated; full output in the notebook)
```
</details>

**Explained.** `'20' || substring(loan_id, 2, 4)` builds `2016Q1` from `F16Q1...` (`||` is SQL string concatenation). The raw totals per quarter are
kept so validation can later reconcile the sample back to the full population. Note the 2020–21 volumes: 2020Q4 has 1.28 million
loans against ~0.3–0.5 million in 2016–19 quarters: the refinance boom.

#### Cell 29 · markdown

> ### Drawing the sample
>
> Inside each vintage quarter, every loan gets a random number, and we keep the 3% of loans with the lowest numbers.
> Doing it per quarter (**stratified** sampling) means each vintage keeps exactly its share of the portfolio.
>
> To get the same loans on every run we fix the random seed and run this one step on a single thread,
> so the loans are always numbered in the same order. First we put the loan ids in a fixed order.

**Explained.** **Sampling concept.** Stratified sampling by vintage quarter: within each stratum we take exactly 3%. Reproducibility needs two
things: a fixed seed, and the random numbers being handed out in a fixed order (hence sorting the ids and using one thread: with
several threads, which loan gets which random number depends on thread timing).

#### Cell 30 · code

```python
# Put every loan id in a fixed order (sorted), so the random numbers always go to the same loans
con.sql('''
    CREATE TEMP TABLE sorted_ids AS
    SELECT loan_id, '20' || substring(loan_id, 2, 4) AS orig_quarter
    FROM raw_orig
    ORDER BY loan_id
''')
con.sql("SELECT * FROM sorted_ids LIMIT 3").df()
```

<details><summary>Output on the full data</summary>

```text
loan_id orig_quarter
0  F16Q10000002       2016Q1
1  F16Q10000003       2016Q1
2  F16Q10000004       2016Q1
```
</details>

**Explained.** Sorting 19 million ids once. `LIMIT 3` just shows the first three.

#### Cell 31 · markdown

> Give every loan a reproducible random number: fixed seed, one thread.

#### Cell 32 · code

```python
# Give every loan a reproducible random number: fixed seed, one thread
con.execute("SET threads = 1").fetchall()
con.execute(f"SELECT setseed({RANDOM_SEED})").fetchall()
con.sql("CREATE TEMP TABLE loan_draws AS SELECT loan_id, orig_quarter, random() AS draw FROM sorted_ids")
con.execute("RESET threads").fetchall()  # back to all cores for the heavy steps

con.sql("SELECT * FROM loan_draws LIMIT 3").df()
```

<details><summary>Output on the full data</summary>

```text
loan_id orig_quarter      draw
0  F16Q10000002       2016Q1  0.015627
1  F16Q10000003       2016Q1  0.689161
2  F16Q10000004       2016Q1  0.984529
```
</details>

**Explained.** `SET threads = 1` → `setseed(0.2016)` → `random()` for each id in sorted order → back to all threads. Each loan now has a uniform
random number `draw` in [0, 1).

#### Cell 33 · markdown

> `row_number()` numbers the loans 1, 2, 3, ... inside each quarter, in order of their random number.
> We keep a loan if its number is at most 3% of that quarter's loan count (rounded).

#### Cell 34 · code

```python
# Keep the lowest-numbered 3% of loans in each vintage quarter
con.sql(f'''
    CREATE TEMP TABLE sample_ids AS
    SELECT loan_id, orig_quarter
    FROM loan_draws
    QUALIFY row_number() OVER (PARTITION BY orig_quarter ORDER BY draw, loan_id)
            <= round(count(*) OVER (PARTITION BY orig_quarter) * {SAMPLE_PCT} / 100.0)
''')
print(f"Sampled loans: {con.sql('SELECT count(*) FROM sample_ids').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Sampled loans: 577,065
```
</details>

**Explained.** `QUALIFY` filters on a window function (like `HAVING` for `GROUP BY`). Inside each quarter, `row_number() OVER (PARTITION BY
orig_quarter ORDER BY draw, loan_id)` ranks loans by their random draw (loan id breaks ties), and we keep ranks up to
round(3% × quarter count). This is "sort by random number, take the top 3%": an exact-size simple random sample per quarter.
Result: **577,065 loans**.

#### Cell 35 · markdown

> **Reproducibility check:** we draw the random numbers a second time with the same seed. The two draws must pick exactly the same loans.

#### Cell 36 · code

```python
# Draw again with the same seed and one thread
con.execute("SET threads = 1").fetchall()
con.execute(f"SELECT setseed({RANDOM_SEED})").fetchall()
con.sql("CREATE TEMP TABLE loan_draws_again AS SELECT loan_id, orig_quarter, random() AS draw FROM sorted_ids")
con.execute("RESET threads").fetchall()

con.sql(f'''
    CREATE TEMP TABLE sample_ids_again AS
    SELECT loan_id
    FROM loan_draws_again
    QUALIFY row_number() OVER (PARTITION BY orig_quarter ORDER BY draw, loan_id)
            <= round(count(*) OVER (PARTITION BY orig_quarter) * {SAMPLE_PCT} / 100.0)
''')
```

<details><summary>Output on the full data</summary>

```text
┌────────┐
│ Count  │
│ int64  │
├────────┤
│ 577065 │
└────────┘
```
</details>

**Explained.** The whole draw repeated with the same seed: the proof that the sample is reproducible, not just a claim.

#### Cell 37 · markdown

> Check: the two draws pick the same loans (count ids that appear in only one of them).

#### Cell 38 · code

```python
# Check: the two draws pick the same loans (count ids that appear in only one of them)
different_ids = con.sql('''
    SELECT count(*) FROM (
        (SELECT loan_id FROM sample_ids EXCEPT SELECT loan_id FROM sample_ids_again)
        UNION ALL
        (SELECT loan_id FROM sample_ids_again EXCEPT SELECT loan_id FROM sample_ids)
    )
''').fetchall()[0][0]

print(f"Loan ids that differ between the two draws: expected 0, got {different_ids}")
check_results.append(["sample is reproducible", 0, different_ids, different_ids == 0])
assert different_ids == 0, "The sample is not reproducible"
```

<details><summary>Output on the full data</summary>

```text
Loan ids that differ between the two draws: expected 0, got 0
```
</details>

**Explained.** `A EXCEPT B` returns ids in A but not in B; doing it both ways and counting gives the size of the symmetric difference. 0 = identical.

#### Cell 39 · markdown

> ### The `loans` table
>
> Now we save the sampled loans with all 31 origination fields, plus the vintage quarter, the first day of that quarter,
> and the first payment month as a real date.

#### Cell 40 · code

```python
# Save the sampled loans: every origination field plus three date helpers
con.sql('''
    CREATE TABLE loans AS
    SELECT r.*,
           s.orig_quarter,
           make_date(CAST(substring(s.orig_quarter, 1, 4) AS INTEGER),
                     CAST(substring(s.orig_quarter, 6, 1) AS INTEGER) * 3 - 2, 1) AS orig_quarter_start,
           strptime(r.first_payment_date, '%Y%m')::DATE AS first_payment_month
    FROM raw_orig AS r
    JOIN sample_ids AS s ON r.loan_id = s.loan_id
    ORDER BY r.loan_id
''')
con.sql("SELECT loan_id, orig_quarter, orig_quarter_start, first_payment_month, credit_score, orig_ltv FROM loans LIMIT 5").df()
```

<details><summary>Output on the full data</summary>

```text
loan_id orig_quarter orig_quarter_start first_payment_month  \
0  F16Q10000002       2016Q1         2016-01-01          2016-05-01   
1  F16Q10000026       2016Q1         2016-01-01          2016-03-01   
2  F16Q10000045       2016Q1         2016-01-01          2016-04-01   
3  F16Q10000050       2016Q1         2016-01-01          2016-05-01   
4  F16Q10000062       2016Q1         2016-01-01          2016-03-01   

   credit_score  orig_ltv  
0           818        80  
1           656        38  
2           765        75  
3           690        79  
4           675        52
```
</details>

**Explained.** The `loans` table: every origination field for the sampled loans, plus three helpers: `orig_quarter`, `orig_quarter_start` (the
first day of the quarter: quarter q starts in month 3q − 2) and `first_payment_month` (the `YYYYMM` text parsed with
`strptime(..., '%Y%m')`). Note the first loan: originated 2016Q1 but first payment May 2016, the normal 1–5 month gap.

#### Cell 41 · markdown

> Raw and sampled totals per vintage quarter (validation reconciles raw to sample with this table).

#### Cell 42 · code

```python
# Raw and sampled totals per vintage quarter (validation reconciles raw to sample with this table)
con.sql('''
    CREATE TABLE raw_quarter_totals AS
    SELECT r.orig_quarter, r.raw_loans, r.raw_orig_upb,
           count(l.loan_id) AS sample_loans,
           sum(l.orig_upb)  AS sample_orig_upb
    FROM raw_totals AS r
    LEFT JOIN loans AS l ON l.orig_quarter = r.orig_quarter
    GROUP BY r.orig_quarter, r.raw_loans, r.raw_orig_upb
    ORDER BY r.orig_quarter
''')
quarter_totals = con.sql("SELECT * FROM raw_quarter_totals ORDER BY orig_quarter").df()
quarter_totals.to_csv(OUTPUT_FOLDER / "quarter_totals.csv", index=False)
quarter_totals
```

<details><summary>Output on the full data</summary>

```text
orig_quarter  raw_loans  raw_orig_upb  sample_loans  sample_orig_upb
0        2016Q1     308511  6.847815e+10          9255     2.050306e+09
1        2016Q2     431540  1.022208e+11         12946     3.045219e+09
2        2016Q3     477475  1.157544e+11         14324     3.461277e+09
3        2016Q4     472042  1.120049e+11         14161     3.358506e+09
4        2017Q1     290601  6.541470e+10          8718     1.970209e+09
5        2017Q2     337270  7.841786e+10         10118     2.363579e+09
6        2017Q3     391807  9.170710e+10         11754     2.735352e+09
7        2017Q4     360105  8.239201e+10         10803     2.471414e+09
8        2018Q1     296816  6.955758e+10          8904     2.084150e+09
9        2018Q2     364502  8.607187e+10         10935     2.571984e+09
10       2018Q3     336669  7.881866e+10         10100     2.365742e+09
11       2018Q4     287447  6.451026e+10          8623     1.913571e+09
12       2019Q1     279861  6.662187e+10          8396     2.000107e+09
13       2019Q2     413821  1.063056e+11         12415     3.189614e+09
14       2019Q3     542237  1.430603e+11         16267     4.312240e+09
15       2019Q4     545225  1.430569e+11         16
... (truncated; full output in the notebook)
```
</details>

**Explained.** `LEFT JOIN` keeps every raw quarter even if (hypothetically) no loan were sampled from it. This table is what validation 5.01 uses
to show the sample is representative: sample balance / raw balance ≈ 3% in every quarter.

#### Cell 43 · markdown

> Check: every quarter's sample is exactly round(3% x raw loans).

#### Cell 44 · code

```python
# Check: every quarter's sample is exactly round(3% x raw loans)
quarter_totals["target"] = (quarter_totals["raw_loans"] * SAMPLE_PCT / 100).round()
off_target = quarter_totals[quarter_totals["sample_loans"] != quarter_totals["target"]]

print(f"Quarters whose sample size is off target: expected 0, got {len(off_target)}")
check_results.append(["sample = round(3% x raw) per quarter", 0, len(off_target), len(off_target) == 0])
assert len(off_target) == 0, "A quarter's sample size is off target"
```

<details><summary>Output on the full data</summary>

```text
Quarters whose sample size is off target: expected 0, got 0
```
</details>

**Explained.** Exact-size check per quarter. (Rounding means 3% of 308,511 = 9,255.33 → 9,255.)

#### Cell 45 · markdown

> Check: the total sample equals 3% of all raw loans (the early design estimate of 300,000-450,000 was made before the data was in).

#### Cell 46 · code

```python
# Check: the total sample equals 3% of all raw loans (the early design estimate of 300,000-450,000 was made before the data was in)
total_sample = int(quarter_totals["sample_loans"].sum())
total_target = int(quarter_totals["target"].sum())
in_range = total_sample == total_target

print(f"Sampled loans: expected {total_target:,} (3% of {int(quarter_totals['raw_loans'].sum()):,} raw), got {total_sample:,}"
      f" (the early design estimate was 300,000-450,000)")
check_results.append(["total sample = 3% of raw loans", total_target, total_sample, in_range])
assert in_range, "Total sample is not 3% of the raw loans"
```

<details><summary>Output on the full data</summary>

```text
Sampled loans: expected 577,065 (3% of 19,235,586 raw), got 577,065 (PLAN.md's early estimate was 300,000-450,000)
```
</details>

**Explained.** The total check. The early design had guessed 300–450k sampled loans before the data was in; the real 3% is 577,065 because the 2020–21
refinance wave tripled origination volumes. The check was changed (DEC-015) to compare against what 3% actually is rather than a
stale estimate. This is a good example of a rule: checks test *definitions*, not guesses.

#### Cell 47 · markdown

> ## 3. Monthly histories of the sampled loans
>
> The performance files hold one row per loan per month. We keep **every** month of every sampled loan,
> from the first report to the last, because later notebooks need full histories (vintage curves, roll rates, LGD, EAD).
> This step reads the large performance files once, so it is the slowest cell in the notebook.

**Explained.** The heaviest step: reading every performance row and keeping only the sampled loans' months.

#### Cell 48 · code

```python
# A view over the performance files: SQL can query them without loading them first
con.sql(f'''
    CREATE TEMP VIEW raw_perf AS
    SELECT *
    FROM read_csv({perf_files}, delim = '|', header = false, quote = '', nullstr = '',
                  columns = {perf_columns})
''')
print("Performance files:", len(perf_files))
```

<details><summary>Output on the full data</summary>

```text
Performance files: 42
```
</details>

**Explained.** A **view** is a stored query, not a copy: SQL over `raw_perf` reads the 42 performance files on demand.

#### Cell 49 · markdown

> Keep every monthly row of the sampled loans, with the reporting month as a real date.

#### Cell 50 · code

```python
# Keep every monthly row of the sampled loans, with the reporting month as a real date
step_start = time.time()
con.sql('''
    CREATE TEMP TABLE sample_months AS
    SELECT p.*,
           strptime(p.period, '%Y%m')::DATE AS period_month
    FROM raw_perf AS p
    WHERE p.loan_id IN (SELECT loan_id FROM sample_ids)
''')
rows = con.sql("SELECT count(*) FROM sample_months").fetchall()[0][0]
print(f"Loan-month rows kept: {rows:,} ({(time.time() - step_start) / 60:.1f} minutes)")
```

<details><summary>Output on the full data</summary>

```text
Loan-month rows kept: 26,441,967 (15.6 minutes)
```
</details>

**Explained.** `WHERE p.loan_id IN (SELECT loan_id FROM sample_ids)` is a semi-join: DuckDB builds a hash set of the 577k sampled ids and streams
every performance row past it. **26,441,967** loan-months kept, about 16 minutes (most of the notebook's 42 minutes).

#### Cell 51 · markdown

> ### T: the last month in the data
>
> All windows are set relative to **T**, the last reporting month in the files. We read it from the data, never type it in.
> The design expected mid-2026; Freddie's July 2026 release notes mention March 2026.

**Explained.** Never type T: read it. If Freddie publishes a new quarter, every window moves automatically.

#### Cell 52 · code

```python
# T = the latest reporting month among the sampled loans' rows
T = pd.Timestamp(con.sql("SELECT max(period_month) FROM sample_months").fetchall()[0][0])
first_month = pd.Timestamp(con.sql("SELECT min(period_month) FROM sample_months").fetchall()[0][0])

print(f"First reporting month: {first_month:%Y-%m}")
print(f"T (last reporting month): {T:%Y-%m}")
```

<details><summary>Output on the full data</summary>

```text
First reporting month: 2016-01
T (last reporting month): 2026-06
```
</details>

**Explained.** T = **June 2026**; the first month in the data is January 2016.

#### Cell 53 · markdown

> ## 4. Default, forbearance and clean months
>
> Each month of each loan gets three yes/no flags. The rules come straight from the project design and Freddie's user guide:
>
> | Flag | Rule |
> | --- | --- |
> | **forbearance** | Borrower Assistance Plan is `F` (forbearance), `R` (repayment) or `T` (trial period), or Delinquency Due to Disaster is `Y` |
> | **default** | 90+ days past due (status `03` or more), or `RA` (REO acquisition: the lender took the property after foreclosure, so it is past 90+), or zero-balance code `02`, `03`, `09`, `15` (third-party sale, short sale or charge-off, REO sale, note sale). A forbearance month is **not** a default month, even at 90+ days, but a zero-balance loss event always counts. |
> | **clean** | status `00` (current), not in forbearance, and not a zero-balance loss event |
>
> Status `XX` (not available) is neither default nor clean. First we turn the status into a number (`dpd_bucket`) and set the forbearance flag.

**Explained.** **The default definition, in credit terms.** 90+ DPD is the standard backstop (IFRS 9 B5.5.37 rebuttable presumption; Basel's
"past due more than 90 days"). `RA` (REO acquired) means the lender has already foreclosed and taken the house. The zero-balance codes
02/03/09/15 are exits with a loss. Forbearance is carved out: a borrower on an agreed payment holiday is not "unable to pay" in the
same way, and in 2020–21 counting them would have created a fake default wave. But a forbearance loan that then leaves with a loss is
still a default (loss events always count).

#### Cell 54 · code

```python
# Step 1: months on book, days-past-due bucket as a number, and the forbearance flag
con.sql(f'''
    CREATE TEMP TABLE months_step1 AS
    SELECT *,
           loan_age AS mob,
           try_cast(delinquency_status AS INTEGER) AS dpd_bucket,  -- NULL for 'RA' and 'XX'
           CASE WHEN borrower_assistance_plan IN {FORBEARANCE_CODES} THEN true
                WHEN delinquency_due_to_disaster = 'Y' THEN true
                ELSE false END AS is_forbearance
    FROM sample_months
''')
con.sql("SELECT delinquency_status, count(*) AS months FROM months_step1 GROUP BY 1 ORDER BY 1 LIMIT 8").df()
```

<details><summary>Output on the full data</summary>

```text
delinquency_status    months
0                 00  26014236
1                 01    195747
2                 02     52207
3                 03     29054
4                 04     20836
5                 05     17516
6                 06     13562
7                 07     10882
```
</details>

**Explained.** `try_cast(delinquency_status AS INTEGER)` turns `'00'`..`'99'` into numbers and gives NULL for `'RA'` and `'XX'` instead of crashing.
`mob` (months on book) is Freddie's `loan_age`. The output shows how skewed the tape is: 26.0 million current months against ~29k at
status 03.

#### Cell 55 · markdown

> Step 2: the default and clean flags, saved as the loan_months table (sorted by loan and month).

#### Cell 56 · code

```python
# Step 2: the default and clean flags, saved as the loan_months table (sorted by loan and month)
con.sql(f'''
    CREATE TABLE loan_months AS
    SELECT *,
           CASE WHEN zero_balance_code IN {DEFAULT_ZB_CODES} THEN true          -- loss event always counts
                WHEN is_forbearance THEN false                                 -- forbearance is never default
                WHEN dpd_bucket >= {DEFAULT_DPD} OR delinquency_status = 'RA' THEN true
                ELSE false END AS is_default_month,
           CASE WHEN delinquency_status = '00' AND NOT is_forbearance
                     AND coalesce(zero_balance_code NOT IN {DEFAULT_ZB_CODES}, true) THEN true
                ELSE false END AS is_clean_month
    FROM months_step1
    ORDER BY loan_id, period_month
''')
con.sql("SELECT is_default_month, is_clean_month, is_forbearance, count(*) AS months FROM loan_months GROUP BY ALL ORDER BY ALL").df()
```

<details><summary>Output on the full data</summary>

```text
is_default_month  is_clean_month  is_forbearance    months
0             False           False           False    216968
1             False           False            True    181398
2             False            True           False  25992308
3              True           False           False     51282
4              True           False            True        11
```
</details>

**Explained.** The order of the `CASE` branches *is* the rule: (1) a loss-event zero-balance code is always a default; (2) otherwise a forbearance
month is never a default; (3) otherwise 90+ DPD or RA is a default. A month is **clean** only if current (`00`), not in forbearance,
and not a loss exit. The `coalesce(..., true)` handles a NULL zero-balance code (the usual case): `NULL NOT IN (...)` is NULL in SQL,
so without coalesce every normal month would fail the clean test. Output: 51,293 default months; 181k forbearance months; 217k months
that are neither (30–89 DPD, `XX`).

#### Cell 57 · markdown

> How many 90+ days-past-due months does the forbearance rule take out, and when? Most should fall in 2020-21 (COVID payment relief).

#### Cell 58 · code

```python
# 90+ DPD months by reporting year, and how many the forbearance rule removed
forbearance_by_year = con.sql(f'''
    SELECT year(period_month) AS report_year,
           count(*) FILTER (WHERE dpd_bucket >= {DEFAULT_DPD})                                 AS dpd90_months,
           count(*) FILTER (WHERE dpd_bucket >= {DEFAULT_DPD} AND NOT is_default_month)         AS removed_by_forbearance,
           count(*) FILTER (WHERE delinquency_status = 'RA')                                   AS ra_months,
           count(*) FILTER (WHERE delinquency_status = 'XX')                                   AS xx_months
    FROM loan_months
    GROUP BY report_year
    ORDER BY report_year
''').df()
forbearance_by_year.to_csv(OUTPUT_FOLDER / "forbearance_by_year.csv", index=False)
forbearance_by_year
```

<details><summary>Output on the full data</summary>

```text
report_year  dpd90_months  removed_by_forbearance  ra_months  xx_months
0          2016            45                       2          0          0
1          2017           653                     282         18          0
2          2018          2201                    1101         58          0
3          2019          2980                     847        124          0
4          2020         33425                   30384         92          0
5          2021         36805                   33200        100          0
6          2022         17187                   12921        148          0
7          2023         15642                    9257        338          0
8          2024         16604                    7338        446          0
9          2025         20022                    8086        536       7586
10         2026         10831                    3927        311      13625
```
</details>

**Explained.** `count(*) FILTER (WHERE ...)` counts only rows matching the condition (a compact alternative to `sum(CASE ...)`). Output: 30,384 and
33,200 of the 90+ DPD months in 2020 and 2021 were forbearance and are not counted as default.

#### Cell 59 · markdown

> Chart: 90+ DPD months removed by the forbearance rule, by year.

#### Cell 60 · code

```python
# Chart: 90+ DPD months removed by the forbearance rule, by year
removed_total = forbearance_by_year["removed_by_forbearance"].sum()
covid_removed = forbearance_by_year.loc[forbearance_by_year["report_year"].isin([2020, 2021]), "removed_by_forbearance"].sum()
covid_share = covid_removed / removed_total if removed_total > 0 else 0

fig, ax = plt.subplots()
ax.bar(forbearance_by_year["report_year"], forbearance_by_year["removed_by_forbearance"], color=COLORS[0])
ax.set_title(f"{covid_share:.0%} of the 90+ DPD months removed by forbearance fall in 2020-21")
ax.set_xlabel("Reporting year")
ax.set_ylabel("90+ DPD months not counted as default (count)")
fig.savefig(OUTPUT_FOLDER / "forbearance_effect.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** The chart's title is computed from the data (the share of removed months that fall in 2020–21), so the headline can never disagree
with the numbers: a project rule after an early notebook printed a takeaway that the data did not support.

#### Cell 61 · markdown

> **Takeaway:** without the forbearance rule, COVID payment relief would show up as a wave of defaults that never turned into losses.

#### Cell 62 · markdown

> ## 5. Default episodes and cures
>
> A loan can default, recover, and default again. We group default months into **episodes**:
>
> - an episode **starts** in the first default month;
> - it **ends (cures)** once the loan has **3 clean months in a row**; the cure month is the third clean month;
> - a default after a cure starts a new episode, counted as a **re-default**.
>
> Example: `D D C C C D` gives two episodes: the first starts in month 1 and cures in month 5; the second starts in month 6.
> `D C C D C C C` is a single episode, because the clean run was broken before it reached 3.
>
> First we mark each **cure month**: a clean month whose two previous rows are also clean and really are the two previous calendar months.
> `lag(x, 1)` reads the value of `x` from the row before (same loan, ordered by month).

**Explained.** **Episodes, with the underwriting intuition.** A collections team does not count "a defaulted borrower" again every month; it opens
a case when the loan hits 90 DPD and closes it when the loan is back on track. The 3-month probation (cure only after 3 clean months)
is the usual regulatory cure logic (EBA GL/2016/07 uses at least 3 months), so a borrower who pays once and slips again does not
count as cured.

#### Cell 63 · code

```python
# Mark cure months: this month and the 2 before are clean, and they are 3 calendar months in a row
assert CURE_MONTHS == 3, "this cell checks exactly 3 months; edit it if CURE_MONTHS changes"
con.sql('''
    CREATE TEMP TABLE cure_marks AS
    SELECT loan_id, period_month, is_default_month,
           coalesce(is_clean_month
                    AND lag(is_clean_month, 1) OVER by_month
                    AND lag(is_clean_month, 2) OVER by_month
                    AND lag(period_month, 2) OVER by_month = (period_month - INTERVAL 2 MONTH)::DATE,
                    false) AS is_cure_month
    FROM loan_months
    WINDOW by_month AS (PARTITION BY loan_id ORDER BY period_month)
''')
con.sql("SELECT count(*) FILTER (WHERE is_cure_month) AS cure_months FROM cure_marks").df()
```

<details><summary>Output on the full data</summary>

```text
cure_months
0     24644250
```
</details>

**Explained.** `lag(x, 1) OVER by_month` reads `x` from the previous row of the same loan; `lag(x, 2)` two rows back. A month is a **cure month**
when it and the two previous rows are clean *and* the row two back really is two calendar months earlier (protects against reporting
gaps making non-consecutive months look consecutive). `WINDOW by_month AS (...)` names the window once so it can be reused. 24.6
million months qualify: most loans are simply always current, so most months are "cure months" in this technical sense; only those
following a default matter.

#### Cell 64 · markdown

> Next we count, for every month, how many cure months the loan has had so far (`cures_so_far`).
> All months between two cures share the same count, so the first default month inside each group starts an episode.

#### Cell 65 · code

```python
# Running count of cure months per loan
con.sql('''
    CREATE TEMP TABLE cure_groups AS
    SELECT *,
           sum(CASE WHEN is_cure_month THEN 1 ELSE 0 END)
               OVER (PARTITION BY loan_id ORDER BY period_month) AS cures_so_far
    FROM cure_marks
''')
con.sql("SELECT * FROM cure_groups WHERE loan_id IN (SELECT loan_id FROM cure_marks WHERE is_default_month LIMIT 1) ORDER BY period_month LIMIT 12").df()
```

<details><summary>Output on the full data</summary>

```text
loan_id period_month  is_default_month  is_cure_month  cures_so_far
0   F20Q40380550   2020-12-01             False          False           0.0
1   F20Q40380550   2021-01-01             False          False           0.0
2   F20Q40380550   2021-02-01             False           True           1.0
3   F20Q40380550   2021-03-01             False           True           2.0
4   F20Q40380550   2021-04-01             False           True           3.0
5   F20Q40380550   2021-05-01             False           True           4.0
6   F20Q40380550   2021-06-01             False           True           5.0
7   F20Q40380550   2021-07-01             False           True           6.0
8   F20Q40380550   2021-08-01             False           True           7.0
9   F20Q40380550   2021-09-01             False           True           8.0
10  F20Q40380550   2021-10-01             False           True           9.0
11  F20Q40380550   2021-11-01             False           True          10.0
```
</details>

**Explained.** The running count of cure months per loan (`sum(...) OVER (PARTITION BY loan_id ORDER BY period_month)` is a cumulative sum). All
months between two cure months share the same count, which turns "episodes" into a simple `GROUP BY`. This is the classic
"gaps and islands" SQL technique.

#### Cell 66 · markdown

> Episode starts: the first default month in each group.

#### Cell 67 · code

```python
# Episode starts: the first default month in each group
con.sql('''
    CREATE TEMP TABLE episode_starts AS
    SELECT loan_id, cures_so_far, min(period_month) AS default_month
    FROM cure_groups
    WHERE is_default_month
    GROUP BY loan_id, cures_so_far
''')
print(f"Default episodes: {con.sql('SELECT count(*) FROM episode_starts').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Default episodes: 10,425
```
</details>

**Explained.** Within each (loan, cures_so_far) group, the first default month starts an episode. **10,425 episodes.**

#### Cell 68 · markdown

> Cure month of each episode: the first cure month after the default (NULL if never cured).

#### Cell 69 · code

```python
# Cure month of each episode: the first cure month after the default (NULL if never cured)
con.sql('''
    CREATE TEMP TABLE episode_cures AS
    SELECT e.loan_id, e.default_month, min(c.period_month) AS cure_month
    FROM episode_starts AS e
    LEFT JOIN cure_groups AS c
           ON c.loan_id = e.loan_id AND c.is_cure_month AND c.period_month > e.default_month
    GROUP BY e.loan_id, e.default_month
''')
con.sql("SELECT count(*) AS episodes, count(cure_month) AS cured FROM episode_cures").df()
```

<details><summary>Output on the full data</summary>

```text
episodes  cured
0     10425   5891
```
</details>

**Explained.** For each episode, the first cure month after its start; NULL = never cured (still in default, or left the book). 5,891 of 10,425
cured (57%). That high cure rate is important later: it is why LGD has to model *which way* an episode ends (cure, payoff, loss).

#### Cell 70 · markdown

> Finally we number the episodes per loan, flag re-defaults, and record what triggered each default
> (`dpd90`, `RA`, or the zero-balance code such as `zb09`).

#### Cell 71 · code

```python
# The default_episodes table
con.sql(f'''
    CREATE TABLE default_episodes AS
    SELECT c.loan_id,
           row_number() OVER (PARTITION BY c.loan_id ORDER BY c.default_month)     AS episode_no,
           c.default_month,
           CASE WHEN m.zero_balance_code IN {DEFAULT_ZB_CODES} THEN 'zb' || m.zero_balance_code
                WHEN m.delinquency_status = 'RA' THEN 'RA'
                ELSE 'dpd90' END                                                    AS default_trigger,
           c.cure_month,
           row_number() OVER (PARTITION BY c.loan_id ORDER BY c.default_month) > 1 AS is_redefault
    FROM episode_cures AS c
    JOIN loan_months AS m ON m.loan_id = c.loan_id AND m.period_month = c.default_month
    ORDER BY c.loan_id, c.default_month
''')
con.sql("SELECT default_trigger, count(*) AS episodes, count(cure_month) AS cured, sum(is_redefault::INT) AS redefaults FROM default_episodes GROUP BY 1 ORDER BY 2 DESC").df()
```

<details><summary>Output on the full data</summary>

```text
default_trigger  episodes  cured  redefaults
0           dpd90     10405   5891      1134.0
1            zb03         8      0         0.0
2              RA         6      0         1.0
3            zb02         4      0         0.0
4            zb15         2      0         1.0
```
</details>

**Explained.** The saved `default_episodes` table: `episode_no` per loan, the trigger (`dpd90`, `RA`, or `zb` + code), the cure month and the
re-default flag. Almost every episode starts with 90 DPD (10,405); direct-to-loss exits without a prior 90 DPD are rare.

#### Cell 72 · markdown

> Key numbers so far.

#### Cell 73 · code

```python
# Key numbers so far
key_numbers = con.sql('''
    SELECT (SELECT sum(raw_loans) FROM raw_quarter_totals)               AS raw_loans,
           (SELECT count(*) FROM loans)                                  AS sampled_loans,
           (SELECT count(*) FROM loan_months)                            AS loan_months,
           (SELECT count(*) FROM loan_months WHERE is_default_month)     AS default_months,
           (SELECT count(*) FROM default_episodes)                       AS default_episodes,
           (SELECT count(DISTINCT loan_id) FROM default_episodes)        AS defaulted_loans,
           (SELECT count(*) FROM default_episodes WHERE is_redefault)    AS redefaults
''').df()
key_numbers.to_csv(OUTPUT_FOLDER / "key_numbers.csv", index=False)
key_numbers.T.rename(columns={0: "count"})
```

<details><summary>Output on the full data</summary>

```text
count
raw_loans         19235586.0
sampled_loans       577065.0
loan_months       26441967.0
default_months       51293.0
default_episodes     10425.0
defaulted_loans       9289.0
redefaults            1136.0
```
</details>

**Explained.** One table of the key counts, saved to CSV for the README. 9,289 loans defaulted at least once (1.6% of the sample).

#### Cell 74 · markdown

> ### Gaps in reporting
>
> A loan should report every month until it leaves the data. A missing month in the middle is a **gap**.
> We count gaps here; a gap inside a model's performance window can hide a default, so the windows below require each window's end month to be reported.

**Explained.** A missing month could hide a default (a loan that skipped reporting while 90 DPD). The fix is in the window rules: each window's end
month must be reported.

#### Cell 75 · code

```python
# Find months where a loan skipped one or more reporting months
reporting_gaps = con.sql('''
    SELECT loan_id, previous_month, period_month AS next_month,
           date_diff('month', previous_month, period_month) - 1 AS missing_months
    FROM (SELECT loan_id, period_month,
                 lag(period_month) OVER (PARTITION BY loan_id ORDER BY period_month) AS previous_month
          FROM loan_months)
    WHERE date_diff('month', previous_month, period_month) > 1
''').df()
print(f"Gaps: {len(reporting_gaps)} in {reporting_gaps['loan_id'].nunique()} loans")
reporting_gaps.head(10)
```

<details><summary>Output on the full data</summary>

```text
Gaps: 4 in 4 loans

        loan_id previous_month next_month  missing_months
0  F16Q40448583     2022-06-01 2023-04-01               9
1  F21Q40334941     2024-03-01 2024-05-01               1
2  F19Q20138223     2022-04-01 2022-08-01               3
3  F16Q40439399     2021-05-01 2021-07-01               1
```
</details>

**Explained.** `lag(period_month)` gives the previous reported month; `date_diff('month', a, b) > 1` finds a jump. Only 4 gaps in 577k loans: the
tape is very clean.

#### Cell 76 · markdown

> ## 6. One summary row per loan
>
> For the window cuts we need, per loan: the first and last reporting month, the months on book (MOB) when the loan was first seen,
> and the month it left the data (any zero-balance code: payoff, loss event, sale).
> `arg_min(mob, period_month)` means "the MOB in the earliest month".

**Explained.** A one-row-per-loan summary used to cut windows.

#### Cell 77 · code

```python
# First/last report, MOB when first seen, and exit month per loan
con.sql('''
    CREATE TEMP TABLE loan_history AS
    SELECT loan_id,
           min(period_month)                                               AS first_report,
           max(period_month)                                               AS last_report,
           arg_min(mob, period_month)                                      AS first_mob,
           min(period_month) FILTER (WHERE zero_balance_code IS NOT NULL)  AS exit_month
    FROM loan_months
    GROUP BY loan_id
''')
con.sql("SELECT first_mob, count(*) AS loans FROM loan_history GROUP BY 1 ORDER BY 1 LIMIT 6").df()
```

<details><summary>Output on the full data</summary>

```text
first_mob   loans
0          0  541474
1          1   24305
2          2    7598
3          3    1674
4          4     492
5          5     217
```
</details>

**Explained.** `arg_min(mob, period_month)` = "the value of `mob` in the row with the smallest `period_month`", i.e. months on book when the loan was
first reported. `min(...) FILTER (WHERE zero_balance_code IS NOT NULL)` = first month with any zero-balance code (payoff, loss or
sale) = exit month. 541k loans are first seen at MOB 0; a few thousand only later (late delivery to Freddie).

#### Cell 78 · markdown

> ## 7. Observation and performance windows
>
> - **Observation window:** when we pick the loans or snapshots we score ("when we look").
> - **Performance window:** the period after each observation in which we watch for default ("what happened next").
> - **Out-of-time test:** a later period, never used for fitting, to see whether the model still works.
>
> | Model | Observation window | Performance window | Out-of-time test |
> | --- | --- | --- | --- |
> | Origination scorecard | vintages Jan 2016 - Dec 2019 (2020-21 reported separately) | first 24 months on book | vintages Jan 2022 - (T - 24 months) |
> | 12-month PD | quarter-end snapshots Mar 2017 - Jun 2021, MOB at least 6 | next 12 months | snapshots Mar 2023 - (T - 12 months) |
> | Lifetime PD | monthly transitions up to Dec 2022 | month to month | transitions Jan 2023 - T |
> | LGD | loss events with a disclosed loss, disposed up to Dec 2022 | default to disposition | disposed Jan 2023 - (T - 3 months); the last 3 months are excluded because Freddie leaves the loss blank |
> | ECL | live book at T - 1 and T | remaining life | not applicable |
>
> The next cell turns this table into the `windows` table, using T read from the data.

**Explained.** The windows table, in plain words. The **out-of-time** test windows are later than anything used in fitting: the strictest test,
because the economy has changed. The ECL "windows" are just the two reporting dates, T − 1 and T, used for the movement analysis.

#### Cell 79 · code

```python
# The windows table (start and end month per model and role); dates that depend on T are worked out first
first = first_month.strftime("%Y-%m-%d")
t_now = T.strftime("%Y-%m-%d")
t_minus_1 = (T - pd.DateOffset(months=1)).strftime("%Y-%m-%d")
t_minus_2 = (T - pd.DateOffset(months=2)).strftime("%Y-%m-%d")
t_minus_3 = (T - pd.DateOffset(months=LGD_LOSS_LAG_MONTHS)).strftime("%Y-%m-%d")
t_minus_12 = (T - pd.DateOffset(months=PD12_MONTHS)).strftime("%Y-%m-%d")
t_minus_24 = (T - pd.DateOffset(months=SCORECARD_MONTHS)).strftime("%Y-%m-%d")
windows_df = pd.DataFrame([
    ["scorecard", "train", SCORECARD_TRAIN_START, SCORECARD_TRAIN_END, "vintage quarter; first seen MOB <= 2; first 24 months"],
    ["scorecard", "excluded", SCORECARD_EXCLUDED_START, SCORECARD_EXCLUDED_END, "2020-21 vintages: refinance boom, forbearance"],
    ["scorecard", "test", SCORECARD_TEST_START, t_minus_24, "vintage quarter; first seen MOB <= 2; first 24 months"],
    ["pd_12m", "train", PD12_TRAIN_START, PD12_TRAIN_END, "quarter-end snapshot; MOB >= 6; next 12 months"],
    ["pd_12m", "test", PD12_TEST_START, t_minus_12, "quarter-end snapshot; MOB >= 6; next 12 months"],
    ["lifetime", "train", first, LIFETIME_TRAIN_END, "month-to-month transition, by destination month"],
    ["lifetime", "test", LIFETIME_TEST_START, t_now, "month-to-month transition, by destination month"],
    ["lgd", "train", first, LGD_TRAIN_END, "loss event with disclosed loss, by disposition month"],
    ["lgd", "test", LGD_TEST_START, t_minus_3, "loss event with disclosed loss, by disposition month"],
    ["lgd", "excluded", t_minus_2, t_now, "last 3 months: loss not yet disclosed"],
    ["ecl", "train", t_minus_1, t_minus_1, "live book at T - 1 (comparison point)"],
    ["ecl", "test", t_now, t_now, "live book at T"],
], columns=["model", "role", "start_month", "end_month", "rule"])
con.sql("CREATE TABLE windows AS SELECT model, role, start_month::DATE AS start_month, end_month::DATE AS end_month, rule FROM windows_df")
windows_df
```

<details><summary>Output on the full data</summary>

```text
model      role start_month   end_month  \
0   scorecard     train  2016-01-01  2019-12-01   
1   scorecard  excluded  2020-01-01  2021-12-01   
2   scorecard      test  2022-01-01  2024-06-01   
3      pd_12m     train  2017-03-01  2021-06-01   
4      pd_12m      test  2023-03-01  2025-06-01   
5    lifetime     train  2016-01-01  2022-12-01   
6    lifetime      test  2023-01-01  2026-06-01   
7         lgd     train  2016-01-01  2022-12-01   
8         lgd      test  2023-01-01  2026-03-01   
9         lgd  excluded  2026-04-01  2026-06-01   
10        ecl     train  2026-05-01  2026-05-01   
11        ecl      test  2026-06-01  2026-06-01   

                                                 rule  
0   vintage quarter; first seen MOB <= 2; first 24...  
1       2020-21 vintages: refinance boom, forbearance  
2   vintage quarter; first seen MOB <= 2; first 24...  
3      quarter-end snapshot; MOB >= 6; next 12 months  
4      quarter-end snapshot; MOB >= 6; next 12 months  
5     month-to-month transition, by destination month  
6     month-to-month transition, by destination month  
7   loss event with disclosed loss, by disposition...  
8   loss event with disclosed loss, by d
... (truncated; full output in the notebook)
```
</details>

**Explained.** The table is built in pandas with the T-relative dates computed first (`T - pd.DateOffset(months=24)` etc.), then written to DuckDB
with proper DATE types. For example the scorecard test window ends at T − 24 months = June 2024, because those loans need 24 months of
performance before T.

#### Cell 80 · markdown

> Chart: every window on one time axis, with T marked.

#### Cell 81 · code

```python
# Chart: every window on one time axis, with T marked
role_colors = {"train": COLORS[0], "test": COLORS[1], "excluded": "#c2c2c2"}
fig, ax = plt.subplots(figsize=(10, 5.5))
for row_number, row in windows_df.iterrows():
    start, end = pd.Timestamp(row["start_month"]), pd.Timestamp(row["end_month"]) + pd.DateOffset(months=1)
    ax.barh(row_number, end - start, left=start, height=0.6, color=role_colors[row["role"]])
ax.axvline(T, color=COLORS[7], linestyle="--")
ax.text(T, -0.8, f"T = {T:%Y-%m} ", color=COLORS[7], va="center", ha="right")
ax.set_yticks(range(len(windows_df)), windows_df["model"] + " / " + windows_df["role"])
ax.invert_yaxis()
ax.xaxis.set_major_locator(mdates.YearLocator())
ax.xaxis.set_major_formatter(mdates.DateFormatter("%Y"))
legend_patches = []
for role, color in role_colors.items():
    legend_patches.append(Patch(color=color, label=role))
ax.legend(handles=legend_patches, loc="lower left")
ax.set_axisbelow(True)  # grid lines behind the bars
ax.set_title(f"Every training window ends before its test window; all windows stop by T = {T:%Y-%m}")
ax.set_xlabel("Calendar month (observation window)")
ax.grid(axis="x", color="#e7e7e7")
fig.savefig(OUTPUT_FOLDER / "window_timeline.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** A Gantt-style chart: one horizontal bar per (model, role), `left=start` and width `end - start`. The dashed red line is T. Reading
it: blue (train) always ends before orange (test) starts, and everything stops at T. The chart is the visual version of checks 1–4.

#### Cell 82 · markdown

> **Takeaway:** training and test periods never overlap, and the test windows end early enough that their performance windows finish by T.

#### Cell 83 · markdown

> ## 8. Cut each model's population
>
> For each model we pick the observations in its windows, apply its rules, and count loans and defaults.
> A performance window counts as **fully observed** when its last month is on or before T and the loan either still reports in that month
> or had already left the data (paid off or a loss event) before it.
>
> ### 8a. Origination scorecard
>
> Loans whose vintage quarter falls in a scorecard window. The first 24 months on book run from the first payment month to 23 months later.

**Explained.** **"Fully observed"**, the most important rule in the section. A loan's 24-month (or 12-month) window only counts if we really saw
all of it: either the loan still reports in the window's last month, or it left the data before then (a payoff or a loss is a known
outcome). A loan that simply stopped being reported half way would otherwise be counted as "no default", biasing the default rate
down. In survival-analysis terms this removes right-censored windows instead of treating them as survivors.

#### Cell 84 · code

```python
# Scorecard candidates: one row per loan whose vintage quarter falls in a scorecard window
con.sql('''
    CREATE TEMP TABLE scorecard_candidates AS
    SELECT w.role, l.loan_id, l.orig_quarter_start AS observation_month,
           (l.first_payment_month + INTERVAL 23 MONTH)::DATE AS window_end,
           h.first_mob, h.last_report, h.exit_month
    FROM loans AS l
    JOIN loan_history AS h ON h.loan_id = l.loan_id
    JOIN windows AS w ON w.model = 'scorecard'
                     AND l.orig_quarter_start BETWEEN w.start_month AND w.end_month
''')
con.sql("SELECT role, count(*) AS loans FROM scorecard_candidates GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role   loans
0      test   89494
1  excluded  240303
2     train  184076
```
</details>

**Explained.** Candidates per scorecard window: the loan's vintage quarter start must fall between the window's start and end. `window_end` =
first payment month + 23 months, i.e. the 24th month of scheduled payments. 184k train, 89k test and 240k excluded (2020–21) loans.

#### Cell 85 · markdown

> Scorecard population: first seen at MOB <= 2, full 24 months observed; label = a default in those 24 months.

#### Cell 86 · code

```python
# Scorecard population: first seen at MOB <= 2, full 24 months observed; label = a default in those 24 months
con.sql(f'''
    CREATE TEMP TABLE scorecard_population AS
    SELECT c.*,
           EXISTS (SELECT 1 FROM default_episodes AS e
                   WHERE e.loan_id = c.loan_id AND e.default_month <= c.window_end) AS defaulted
    FROM scorecard_candidates AS c
    WHERE c.first_mob <= {SCORECARD_MAX_FIRST_MOB}
      AND c.window_end <= (c.observation_month + INTERVAL {SCORECARD_MONTHS - 1 + MAX_FIRST_PAYMENT_GAP} MONTH)::DATE  -- first payment within 5 months
      AND c.window_end <= DATE '{T:%Y-%m-%d}'
      AND (c.last_report >= c.window_end OR c.exit_month <= c.window_end)
''')
con.sql("SELECT role, count(*) AS loans, sum(defaulted::INT) AS defaults FROM scorecard_population GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role   loans  defaults
0     train  181215     950.0
1      test   86760    1236.0
2  excluded  239594     945.0
```
</details>

**Explained.** The scorecard label: did a default episode start by `window_end`? `EXISTS (SELECT 1 ...)` is a correlated subquery that is true if
at least one matching episode exists. The filters, in order:
- `first_mob <= 2`: we see the loan from (almost) the start, so no early default can be missing.
- `window_end <= observation_month + 28 months`: the first payment came within 5 months of the quarter start (DEC-015 removed ~400
  loans delivered to Freddie very late, whose "first 24 months" would be shifted).
- `window_end <= T`: the 24 months are over.
- fully observed (see cell 83).

Result: train 181,215 loans with **950 defaults** (0.52%), test 86,760 loans with **1,236 defaults** (1.42%). The test vintages
(2022–24) default almost three times as often over their first 24 months: higher rates, higher DTIs and stretched affordability.
That gap is what the scorecard's out-of-time calibration test will flag later. Also note 950 development bads, below Siddiqi's
practical minimum of about 2,000 (2017, pp. 85, 120); that is why the project does not build segment scorecards.

#### Cell 87 · markdown

> ### 8b. 12-month PD
>
> Quarter-end snapshots (March, June, September, December) of live loans: balance above zero, not yet left the data,
> and **not already in default** (a loan inside an open default episode is not scored).
> First we list the months each loan spends inside an open default episode.

**Explained.** The behavioural (12-month) PD scores a live, performing loan at a quarter end. A loan already in default is not scored: its PD is 1
by definition, and it belongs to stage 3.

#### Cell 88 · code

```python
# Months that fall inside an open default episode (from the default month up to the month before the cure)
con.sql('''
    CREATE TEMP TABLE months_in_default AS
    SELECT m.loan_id, m.period_month
    FROM loan_months AS m
    JOIN default_episodes AS e
      ON e.loan_id = m.loan_id
     AND m.period_month >= e.default_month
     AND (e.cure_month IS NULL OR m.period_month < e.cure_month)
''')
print(f"Loan-months inside an open default episode: {con.sql('SELECT count(*) FROM months_in_default').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Loan-months inside an open default episode: 108,061
```
</details>

**Explained.** Expands each episode into its months: from `default_month` up to (not including) `cure_month`, or forever if never cured. 108,061
loan-months are "in default".

#### Cell 89 · markdown

> 12-month PD candidates: quarter-end snapshots of live, non-defaulted loans inside a PD window.

#### Cell 90 · code

```python
# 12-month PD candidates: quarter-end snapshots of live, non-defaulted loans inside a PD window
con.sql(f'''
    CREATE TEMP TABLE pd12_candidates AS
    SELECT w.role, m.loan_id, m.period_month AS observation_month, m.mob,
           (m.period_month + INTERVAL {PD12_MONTHS} MONTH)::DATE AS window_end,
           h.last_report, h.exit_month
    FROM loan_months AS m
    JOIN loan_history AS h ON h.loan_id = m.loan_id
    JOIN windows AS w ON w.model = 'pd_12m' AND m.period_month BETWEEN w.start_month AND w.end_month
    LEFT JOIN months_in_default AS d ON d.loan_id = m.loan_id AND d.period_month = m.period_month
    WHERE month(m.period_month) IN (3, 6, 9, 12)
      AND m.current_upb > 0
      AND m.zero_balance_code IS NULL
      AND m.delinquency_status <> 'XX'
      AND d.loan_id IS NULL  -- not inside an open default episode
''')
con.sql("SELECT role, count(*) AS snapshots, count(DISTINCT loan_id) AS loans FROM pd12_candidates GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role  snapshots   loans
0   test    3224156  376441
1  train    2402836  353708
```
</details>

**Explained.** Quarter-end snapshots (`month(...) IN (3, 6, 9, 12)`) of loans that are live (`current_upb > 0`, no zero-balance code), reported
(`<> 'XX'`), and not inside an open episode. The `LEFT JOIN ... WHERE d.loan_id IS NULL` pattern is an **anti-join**: keep rows that
have no match. 2.4 million train and 3.2 million test snapshots.

#### Cell 91 · markdown

> 12-month PD population: MOB >= 6, next 12 months observed; label = a new default within those 12 months.

#### Cell 92 · code

```python
# 12-month PD population: MOB >= 6, next 12 months observed; label = a new default within those 12 months
con.sql(f'''
    CREATE TEMP TABLE pd12_population AS
    SELECT c.*,
           EXISTS (SELECT 1 FROM default_episodes AS e
                   WHERE e.loan_id = c.loan_id
                     AND e.default_month > c.observation_month
                     AND e.default_month <= c.window_end) AS defaulted
    FROM pd12_candidates AS c
    WHERE c.mob >= {PD12_MIN_MOB}
      AND c.window_end <= DATE '{T:%Y-%m-%d}'
      AND (c.last_report >= c.window_end OR c.exit_month <= c.window_end)
''')
con.sql("SELECT role, count(*) AS snapshots, count(DISTINCT loan_id) AS loans, sum(defaulted::INT) AS defaults FROM pd12_population GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role  snapshots   loans  defaults
0  train    1814042  274750    7309.0
1   test    3079743  360355   18690.0
```
</details>

**Explained.** Label = a **new** default episode starting in the next 12 months (`default_month > observation_month AND <= window_end`). MOB ≥ 6
and fully observed. Train: 1.81 million snapshots, 7,309 defaults (0.40%); test: 3.08 million, 18,690 defaults (0.61%). Note the
same loan appears in many snapshots (once per quarter): the observations are not independent, which matters for confidence intervals.

#### Cell 93 · markdown

> ### 8c. Lifetime PD
>
> A **transition** is a pair of consecutive months for one loan (this month's state, next month's state).
> Each transition belongs to the window of its destination (later) month. A transition is a default if a new episode starts in the destination month.

**Explained.** **The lifetime PD is a Markov chain** on monthly states, so its unit of observation is a one-month transition.

#### Cell 94 · code

```python
# Lifetime transitions: consecutive months of a loan that had not left the data in the earlier month
con.sql('''
    CREATE TEMP TABLE lifetime_population AS
    SELECT w.role, m.loan_id, m.period_month AS observation_month, m.period_month AS window_end,
           m.period_month IN (SELECT default_month FROM default_episodes AS e WHERE e.loan_id = m.loan_id) AS defaulted
    FROM (SELECT *, lag(period_month) OVER (PARTITION BY loan_id ORDER BY period_month) AS previous_month,
                    lag(zero_balance_code) OVER (PARTITION BY loan_id ORDER BY period_month) AS previous_zb
          FROM loan_months) AS m
    JOIN windows AS w ON w.model = 'lifetime' AND m.period_month BETWEEN w.start_month AND w.end_month
    WHERE m.previous_month = (m.period_month - INTERVAL 1 MONTH)::DATE
      AND m.previous_zb IS NULL
''')
con.sql("SELECT role, count(*) AS transitions, count(DISTINCT loan_id) AS loans, sum(defaulted::INT) AS defaults FROM lifetime_population GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role  transitions   loans  defaults
0  train     12119967  467183    3391.0
1   test     13744941  411791    7033.0
```
</details>

**Explained.** `lag(period_month)` and `lag(zero_balance_code)` look at the previous month. A transition is kept if the two months are consecutive
and the loan had not already left the data. `defaulted` is true if a new episode starts in the destination month. 12.1 million train
and 13.7 million test transitions; the monthly default rate is tiny (0.028% train, 0.051% test).

#### Cell 95 · markdown

> ### 8d. LGD
>
> LGD can only be measured on loans that ended with a loss event (zero-balance code 02, 03, 09 or 15) and a disclosed loss amount.
> The disposition month is Freddie's zero-balance effective date. Under the July 2026 sign rule, expenses and losses are positive and recoveries negative.

**Explained.** **LGD can only be observed when the loss is disclosed**: Freddie publishes the loss amount for loans that leave through a loss event.
Sign convention (July 2026 layout): expenses and losses positive, recoveries negative.

#### Cell 96 · code

```python
# LGD population: loss events with a disclosed loss, placed in a window by their disposition month
con.sql(f'''
    CREATE TEMP TABLE lgd_population AS
    SELECT w.role, m.loan_id,
           strptime(m.zero_balance_date, '%Y%m')::DATE AS observation_month,
           strptime(m.zero_balance_date, '%Y%m')::DATE AS window_end,
           m.actual_loss, true AS defaulted
    FROM loan_months AS m
    JOIN windows AS w ON w.model = 'lgd'
                     AND strptime(m.zero_balance_date, '%Y%m')::DATE BETWEEN w.start_month AND w.end_month
    WHERE m.zero_balance_code IN {DEFAULT_ZB_CODES}
      AND m.actual_loss IS NOT NULL
''')
con.sql("SELECT role, count(*) AS loss_events, count(DISTINCT loan_id) AS loans, round(sum(actual_loss)) AS total_loss_usd FROM lgd_population GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role  loss_events  loans  total_loss_usd
0  train          143    143       2921691.0
1   test          335    335      10021403.0
```
</details>

**Explained.** Loss events in each LGD window by disposition (zero-balance) month. Only **143 train and 335 test** loss events in the 3% sample:
mortgage losses are rare in a rising house-price market. LGD will therefore be estimated with care (pooling, bootstrap intervals).

#### Cell 97 · markdown

> ### 8e. ECL live book
>
> The live book is every loan still reporting with a balance and no zero-balance code at T - 1 and at T.
> Here "defaulted" means the loan is inside an open default episode in that month.

**Explained.** The ECL book: everything live at T − 1 (May 2026) and at T (June 2026).

#### Cell 98 · code

```python
# ECL population: live loans at T - 1 (train row) and T (test row)
con.sql('''
    CREATE TEMP TABLE ecl_population AS
    SELECT w.role, m.loan_id, m.period_month AS observation_month, m.period_month AS window_end,
           d.loan_id IS NOT NULL AS defaulted  -- inside an open default episode this month
    FROM loan_months AS m
    JOIN windows AS w ON w.model = 'ecl' AND m.period_month = w.start_month
    LEFT JOIN months_in_default AS d ON d.loan_id = m.loan_id AND d.period_month = m.period_month
    WHERE m.current_upb > 0 AND m.zero_balance_code IS NULL
''')
con.sql("SELECT role, count(*) AS live_loans, sum(defaulted::INT) AS in_default FROM ecl_population GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role  live_loans  in_default
0  train      343468      2510.0
1   test      343769      2537.0
```
</details>

**Explained.** 343,769 live loans at T, of which 2,537 are inside an open default episode: these will be **stage 3**.

#### Cell 99 · markdown

> ## 9. Loans and defaults per window
>
> The next cell stacks the five populations into one summary table. The **default rate** is defaults divided by observations
> (loans for the scorecard, snapshots for the 12-month PD, transitions for lifetime PD, loss events for LGD, live loans for ECL).
>
> Each rate gets a **95% Wilson interval**: the range in which the true rate plausibly lies given how many observations we have.
> Defaults are rare, so small windows have wide intervals. Repeated snapshots of the same loan are not independent, so for the
> 12-month PD and lifetime PD the interval is a lower bound on the real uncertainty.

**Explained.** The **Wilson interval** for a proportion $\hat p = d/n$:

$$\frac{\hat p + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat p(1-\hat p)}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}, \qquad z = 1.96$$

It behaves well for rare events, unlike the textbook $\hat p \pm 1.96\sqrt{\hat p(1-\hat p)/n}$, which can go below 0 and is too
narrow when $d$ is small. The note about repeated snapshots is honest: Wilson assumes independent observations; quarter-end snapshots
of the same loan are correlated, so the true uncertainty is larger.

#### Cell 100 · code

```python
# One summary row per model and role
window_summary = con.sql('''
    SELECT w.model, w.role, w.start_month, w.end_month,
           count(p.loan_id)                          AS observations,
           count(DISTINCT p.loan_id)                 AS loans,
           coalesce(sum(p.defaulted::INT), 0)        AS defaults,
           count(DISTINCT p.loan_id) FILTER (WHERE p.defaulted) AS defaulted_loans,
           min(p.observation_month)                  AS first_observation,
           max(p.observation_month)                  AS last_observation,
           max(p.window_end)                         AS last_window_end
    FROM windows AS w
    LEFT JOIN (SELECT 'scorecard' AS model, role, loan_id, observation_month, window_end, defaulted FROM scorecard_population
               UNION ALL SELECT 'pd_12m', role, loan_id, observation_month, window_end, defaulted FROM pd12_population
               UNION ALL SELECT 'lifetime', role, loan_id, observation_month, window_end, defaulted FROM lifetime_population
               UNION ALL SELECT 'lgd', role, loan_id, observation_month, window_end, defaulted FROM lgd_population
               UNION ALL SELECT 'ecl', role, loan_id, observation_month, window_end, defaulted FROM ecl_population) AS p
           ON p.model = w.model AND p.role = w.role
    GROUP BY ALL
    ORDER BY w.model, w.role
''').df()
window_summary
```

<details><summary>Output on the full data</summary>

```text
model      role start_month  end_month  observations   loans  \
0         ecl      test  2026-06-01 2026-06-01        343769  343769   
1         ecl     train  2026-05-01 2026-05-01        343468  343468   
2         lgd  excluded  2026-04-01 2026-06-01             0       0   
3         lgd      test  2023-01-01 2026-03-01           335     335   
4         lgd     train  2016-01-01 2022-12-01           143     143   
5    lifetime      test  2023-01-01 2026-06-01      13744941  411791   
6    lifetime     train  2016-01-01 2022-12-01      12119967  467183   
7      pd_12m      test  2023-03-01 2025-06-01       3079743  360355   
8      pd_12m     train  2017-03-01 2021-06-01       1814042  274750   
9   scorecard  excluded  2020-01-01 2021-12-01        239594  239594   
10  scorecard      test  2022-01-01 2024-06-01         86760   86760   
11  scorecard     train  2016-01-01 2019-12-01        181215  181215   

    defaults  defaulted_loans first_observation last_observation  \
0     2537.0             2537        2026-06-01       2026-06-01   
1     2510.0             2510        2026-05-01       2026-05-01   
2        0.0                0               NaT              NaT   
... (truncated; full output in the notebook)
```
</details>

**Explained.** `UNION ALL` stacks the five populations into one long table with a `model` column, then a `LEFT JOIN` onto `windows` makes sure
empty windows still appear. `GROUP BY ALL` groups by every non-aggregated column.

#### Cell 101 · markdown

> Default rate and 95% Wilson interval per window (empty windows get no rate).

#### Cell 102 · code

```python
# Default rate and 95% Wilson interval per window (empty windows get no rate)
has_data = window_summary["observations"] > 0
window_summary["default_rate"] = float("nan")
window_summary["ci_low"] = float("nan")
window_summary["ci_high"] = float("nan")
low, high = proportion_confint(window_summary.loc[has_data, "defaults"], window_summary.loc[has_data, "observations"], method="wilson")
window_summary.loc[has_data, "default_rate"] = window_summary.loc[has_data, "defaults"] / window_summary.loc[has_data, "observations"]
window_summary.loc[has_data, "ci_low"] = low
window_summary.loc[has_data, "ci_high"] = high
window_summary.to_csv(OUTPUT_FOLDER / "window_summary.csv", index=False)

window_summary[["model", "role", "observations", "loans", "defaults", "default_rate", "ci_low", "ci_high"]]
```

<details><summary>Output on the full data</summary>

```text
model      role  observations   loans  defaults  default_rate  \
0         ecl      test        343769  343769    2537.0      0.007380   
1         ecl     train        343468  343468    2510.0      0.007308   
2         lgd  excluded             0       0       0.0           NaN   
3         lgd      test           335     335     335.0      1.000000   
4         lgd     train           143     143     143.0      1.000000   
5    lifetime      test      13744941  411791    7033.0      0.000512   
6    lifetime     train      12119967  467183    3391.0      0.000280   
7      pd_12m      test       3079743  360355   18690.0      0.006069   
8      pd_12m     train       1814042  274750    7309.0      0.004029   
9   scorecard  excluded        239594  239594     945.0      0.003944   
10  scorecard      test         86760   86760    1236.0      0.014246   
11  scorecard     train        181215  181215     950.0      0.005242   

      ci_low   ci_high  
0   0.007099  0.007672  
1   0.007028  0.007598  
2        NaN       NaN  
3   0.988663  1.000000  
4   0.973839  1.000000  
5   0.000500  0.000524  
6   0.000271  0.000289  
7   0.005983  0.006156  
8   0.003938  0.004122  
9   0.00
... (truncated; full output in the notebook)
```
</details>

**Explained.** `proportion_confint(defaults, observations, method="wilson")` works on whole columns at once. Rates on the full data: scorecard
train 0.52% (24 months), test 1.42%; 12-month PD train 0.40%, test 0.61%; lifetime monthly 0.028% / 0.051%; ECL stage-3 share 0.74%.

#### Cell 103 · markdown

> Chart: distinct loans and defaulted loans per window.

#### Cell 104 · code

```python
# Chart: distinct loans and defaulted loans per window
chart_rows = window_summary[window_summary["role"] != "excluded"].reset_index(drop=True)
labels = chart_rows["model"] + " / " + chart_rows["role"]

fig, ax = plt.subplots(figsize=(9, 5))
ax.barh(labels, chart_rows["loans"], color=COLORS[0], label="loans")
ax.barh(labels, chart_rows["defaulted_loans"], color=COLORS[7], label="loans with a default")
ax.invert_yaxis()
ax.set_xscale("log")
ax.set_xlabel("Count (log scale)")
ax.set_title("Defaults are a small fraction of loans in every window except LGD", pad=24)
ax.legend(loc="lower right", bbox_to_anchor=(1, 1), ncol=2)  # above the plot, clear of the bars
ax.grid(axis="x", color="#e7e7e7")
fig.savefig(OUTPUT_FOLDER / "window_counts.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Log scale because the counts range from hundreds (LGD) to hundreds of thousands. Loans (blue) and loans with a default (red) side by
side show that the binding constraint is the number of defaults, not loans.

#### Cell 105 · markdown

> **Takeaway:** each training window has enough loans to fit a model, but the number of defaults (not loans) is what limits precision.

#### Cell 106 · code

```python
# Chart: default rate per window with its 95% Wilson interval (LGD and ECL left out: different meaning)
rate_rows = chart_rows[chart_rows["model"].isin(["scorecard", "pd_12m", "lifetime"]) & (chart_rows["observations"] > 0)]
rate_labels = rate_rows["model"] + " / " + rate_rows["role"]
rates = rate_rows["default_rate"].astype(float) * 100
errors = [rates - rate_rows["ci_low"].astype(float) * 100, rate_rows["ci_high"].astype(float) * 100 - rates]

fig, ax = plt.subplots(figsize=(9, 4))
ax.errorbar(rates, rate_labels, xerr=np.clip(errors, 0, None), fmt="o", color=COLORS[0], capsize=4)
ax.invert_yaxis()
ax.set_xlim(left=0)  # rates start at zero
ax.set_xlabel("Default rate (%) with 95% Wilson interval")
ax.set_title("Default rates are low, so every rate needs its interval")
ax.grid(axis="x", color="#e7e7e7")
fig.savefig(OUTPUT_FOLDER / "window_default_rates.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Default rates with Wilson error bars. `np.clip(errors, 0, None)` guards against tiny negative values from floating-point rounding.

#### Cell 107 · markdown

> **Takeaway:** the scorecard rate covers 24 months, the 12-month PD rate covers 12 months and the lifetime rate covers 1 month, so they are not directly comparable.

**Explained.** A reminder that horizons differ: a 24-month rate, a 12-month rate and a 1-month rate cannot be compared directly.

#### Cell 108 · markdown

> ## 10. Exclusion waterfall
>
> How many loans survive each step, from the raw files to each modelling population? Counts are distinct loans.

#### Cell 109 · code

```python
# Distinct loans left after each step, per model
waterfall = con.sql(f'''
    SELECT 'all' AS model, '1 raw loans' AS step, (SELECT sum(raw_loans) FROM raw_quarter_totals) AS loans
    UNION ALL SELECT 'all', '2 sampled', (SELECT count(*) FROM loans)
    UNION ALL SELECT 'scorecard', '3 vintage in a window', count(DISTINCT loan_id) FROM scorecard_candidates WHERE role <> 'excluded'
    UNION ALL SELECT 'scorecard', '4 first seen MOB <= 2', count(DISTINCT loan_id) FROM scorecard_candidates WHERE role <> 'excluded' AND first_mob <= {SCORECARD_MAX_FIRST_MOB}
    UNION ALL SELECT 'scorecard', '5 first payment within 5 months', count(DISTINCT loan_id) FROM scorecard_candidates WHERE role <> 'excluded' AND first_mob <= {SCORECARD_MAX_FIRST_MOB}
                     AND window_end <= (observation_month + INTERVAL {SCORECARD_MONTHS - 1 + MAX_FIRST_PAYMENT_GAP} MONTH)::DATE
    UNION ALL SELECT 'scorecard', '6 24 months observed', count(DISTINCT loan_id) FROM scorecard_population WHERE role <> 'excluded'
    UNION ALL SELECT 'pd_12m', '3 live snapshot in a window', count(DISTINCT loan_id) FROM pd12_candidates
    UNION ALL SELECT 'pd_12m', '4 MOB >= 6', count(DISTINCT loan_id) FROM pd12_candidates WHERE mob >= {PD12_MIN_MOB}
    UNION ALL SELECT 'pd_12m', '5 12 months observed', count(DISTINCT loan_id) FROM pd12_population
    UNION ALL SELECT 'lifetime', '3 transitions in a window', count(DISTINCT loan_id) FROM lifetime_population
    UNION ALL SELECT 'lgd', '3 loss event with disclosed loss', count(DISTINCT loan_id) FROM lgd_population WHERE role <> 'excluded'
    UNION ALL SELECT 'ecl', '3 live at T', count(DISTINCT loan_id) FROM ecl_population WHERE role = 'test'
''').df()
waterfall.to_csv(OUTPUT_FOLDER / "exclusion_waterfall.csv", index=False)
waterfall
```

<details><summary>Output on the full data</summary>

```text
model                              step       loans
0         all                       1 raw loans  19235586.0
1         all                         2 sampled    577065.0
2   scorecard             3 vintage in a window    273570.0
3   scorecard             4 first seen MOB <= 2    270858.0
4   scorecard   5 first payment within 5 months    270432.0
5   scorecard              6 24 months observed    267975.0
6      pd_12m       3 live snapshot in a window    534833.0
7      pd_12m                        4 MOB >= 6    499705.0
8      pd_12m              5 12 months observed    499705.0
9    lifetime         3 transitions in a window    573926.0
10        lgd  3 loss event with disclosed loss       478.0
11        ecl                       3 live at T    343769.0
```
</details>

**Explained.** The **exclusion waterfall**: an auditor's first question is "who did you drop, and why?". Each step is a count of distinct loans.
19.2m raw → 577k sampled → scorecard 273.6k in a window → 270.9k first seen at MOB ≤ 2 → 270.4k first payment within 5 months →
268.0k fully observed. The model rules cost only 2% of the window's loans.

#### Cell 110 · markdown

> Chart: the waterfall as horizontal bars (log scale, because sampling takes out 97% of loans).

#### Cell 111 · code

```python
# Chart: the waterfall as horizontal bars (log scale, because sampling takes out 97% of loans)
labels = waterfall["model"] + ": " + waterfall["step"].str[2:]
model_colors = {"all": "#666666", "scorecard": COLORS[0], "pd_12m": COLORS[1], "lifetime": COLORS[2], "lgd": COLORS[3], "ecl": COLORS[6]}
bar_colors = waterfall["model"].map(model_colors)

fig, ax = plt.subplots(figsize=(9, 6))
ax.barh(labels, waterfall["loans"], color=bar_colors)
ax.invert_yaxis()
ax.set_xscale("log")
ax.set_xlabel("Distinct loans (log scale)")
ax.set_title("Sampling removes the most loans; each model's own rules remove far fewer")
ax.grid(axis="x", color="#e7e7e7")
fig.savefig(OUTPUT_FOLDER / "exclusion_waterfall.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** `.str[2:]` drops the "1 ", "2 " step prefixes in the labels.

#### Cell 112 · markdown

> **Takeaway:** after sampling, the model rules (MOB, fully observed windows) cost each population only a modest share of loans.

#### Cell 113 · markdown

> ## 11. Prove the cut matches the plan
>
> Each check prints what was expected and what came out, and stops the notebook if it fails.
>
> **Check 1: every window holds data, and every observation falls inside its window.**

**Explained.** Section 11 turns the plan into executable checks. If the data or the code ever drift from the design rules, the notebook stops.

#### Cell 114 · code

```python
# Check 1: each train/test window is non-empty and its observations lie inside the window dates
window_checks = window_summary[window_summary["role"] != "excluded"]
for row in window_checks.itertuples():
    inside = row.observations > 0 and row.first_observation >= row.start_month and row.last_observation <= row.end_month
    expected = f"data inside {row.start_month:%Y-%m} to {row.end_month:%Y-%m}"
    actual = "empty" if row.observations == 0 else f"{row.first_observation:%Y-%m} to {row.last_observation:%Y-%m}"
    print(f"{row.model:9} {row.role:5}  expected {expected}, got {actual}  {'PASS' if inside else 'FAIL'}")
    check_results.append([f"{row.model} {row.role} inside window", expected, actual, inside])

failed = [row[0] for row in check_results if row[0].endswith("inside window") and not row[3]]
assert len(failed) == 0, f"Failed: {failed}"
```

<details><summary>Output on the full data</summary>

```text
ecl       test   expected data inside 2026-06 to 2026-06, got 2026-06 to 2026-06  PASS
ecl       train  expected data inside 2026-05 to 2026-05, got 2026-05 to 2026-05  PASS
lgd       test   expected data inside 2023-01 to 2026-03, got 2023-01 to 2026-03  PASS
lgd       train  expected data inside 2016-01 to 2022-12, got 2017-08 to 2022-12  PASS
lifetime  test   expected data inside 2023-01 to 2026-06, got 2023-01 to 2026-06  PASS
lifetime  train  expected data inside 2016-01 to 2022-12, got 2016-02 to 2022-12  PASS
pd_12m    test   expected data inside 2023-03 to 2025-06, got 2023-03 to 2025-06  PASS
pd_12m    train  expected data inside 2017-03 to 2021-06, got 2017-03 to 2021-06  PASS
scorecard test   expected data inside 2022-01 to 2024-06, got 2022-01 to 2024-04  PASS
scorecard train  expected data inside 2016-01 to 2019-12, got 2016-01 to 2019-10  PASS
```
</details>

**Explained.** `itertuples()` loops over rows as named tuples (`row.model`, `row.start_month`). Each window must be non-empty and its observations
inside its dates. Scorecard train runs to 2019-10 (the last vintage *quarter start* in the window).

#### Cell 115 · markdown

> **Check 2: windows cover their full span.** The first observation should sit within 3 months of the window start and the last within 3 months of the window end
> (3 months because scorecard vintages are quarters). LGD is left out: loss events are scattered, not monthly.

#### Cell 116 · code

```python
# Check 2: first and last observation sit near the window's start and end
span_rows = window_checks[(window_checks["model"] != "lgd") & (window_checks["observations"] > 0)]
span_failures = []
for row in span_rows.itertuples():
    start_gap = (row.first_observation.year - row.start_month.year) * 12 + row.first_observation.month - row.start_month.month
    end_gap = (row.end_month.year - row.last_observation.year) * 12 + row.end_month.month - row.last_observation.month
    passed = start_gap <= 3 and end_gap <= 3
    print(f"{row.model:9} {row.role:5}  months from start: {start_gap}, months before end: {end_gap}  {'PASS' if passed else 'FAIL'}")
    check_results.append([f"{row.model} {row.role} covers window", "within 3 months of both ends", f"{start_gap} / {end_gap}", passed])
    if not passed:
        span_failures.append(f"{row.model} {row.role}")
assert len(span_failures) == 0, f"Windows not covered: {span_failures}"
```

<details><summary>Output on the full data</summary>

```text
ecl       test   months from start: 0, months before end: 0  PASS
ecl       train  months from start: 0, months before end: 0  PASS
lifetime  test   months from start: 0, months before end: 0  PASS
lifetime  train  months from start: 1, months before end: 0  PASS
pd_12m    test   months from start: 0, months before end: 0  PASS
pd_12m    train  months from start: 0, months before end: 0  PASS
scorecard test   months from start: 0, months before end: 2  PASS
scorecard train  months from start: 0, months before end: 2  PASS
```
</details>

**Explained.** Month differences computed as `(year difference) × 12 + month difference`. A window that is technically valid but only half filled
(e.g. data missing for a year) would fail here.

#### Cell 117 · markdown

> **Check 3: embargo.** For each model, the last month any training label looks at must come before the first test observation,
> so no test outcome leaks into training. The origination scorecard is different: it is tested **out of time by vintage**, and the
> 2020-21 vintages are left out between training and test. Its check is that the last training vintage and the first test vintage are at
> least 24 months apart; the last training label (a few weeks into 2022 for late-2019 loans) is printed for information, since a
> one- or two-month calendar overlap between different loans' outcomes carries no information from the test loans into training.

**Explained.** **Embargo**, the anti-leakage rule: the last month any training label looks at must come before the first test observation. For
the 12-month PD: the last training snapshot is June 2021, its label looks to June 2022; testing starts March 2023. For the scorecard
the right concept is vintage separation (DEC-016): late-2019 training loans have labels reaching into early 2022, which overlaps the
first 2022 test vintages in calendar time, but these are different loans, so no test outcome is used in training. Requiring 24 months
between the last training vintage and the first test vintage is the meaningful test (27 months here).

#### Cell 118 · code

```python
# Check 3: last training label month < first test observation month (scorecard: vintages at least 24 months apart)
embargo_failures = []
for model in ["scorecard", "pd_12m", "lifetime", "lgd"]:
    train = window_summary[(window_summary["model"] == model) & (window_summary["role"] == "train")].iloc[0]
    test = window_summary[(window_summary["model"] == model) & (window_summary["role"] == "test")].iloc[0]
    if test["observations"] == 0:
        passed, actual = False, f"last train label {train['last_window_end']:%Y-%m}; test window empty"
    elif model == "scorecard":
        # application scorecard: out-of-time by vintage; at least 24 months of excluded vintages between train and test
        vintage_gap = (test["first_observation"].year - train["last_observation"].year) * 12 + test["first_observation"].month - train["last_observation"].month
        passed = vintage_gap >= SCORECARD_MONTHS
        actual = (f"last train vintage {train['last_observation']:%Y-%m} vs first test vintage {test['first_observation']:%Y-%m} "
                  f"({vintage_gap} months apart; last train label {train['last_window_end']:%Y-%m})")
    else:
        passed = train["last_window_end"] < test["first_observation"]
        actual = f"last train label {train['last_window_end']:%Y-%m} vs first test observation {test['first_observation']:%Y-%m}"
    print(f"{model:9}  {actual}  {'PASS' if passed else 'FAIL'}")
    check_results.append([f"{model} embargo", "last train label < first test observation", actual, passed])
    if not passed:
        embargo_failures.append(model)
assert len(embargo_failures) == 0, f"Embargo failed: {embargo_failures}"
```

<details><summary>Output on the full data</summary>

```text
scorecard  last train vintage 2019-10 vs first test vintage 2022-01 (27 months apart; last train label 2022-02)  PASS
pd_12m     last train label 2022-06 vs first test observation 2023-03  PASS
lifetime   last train label 2022-12 vs first test observation 2023-01  PASS
lgd        last train label 2022-12 vs first test observation 2023-01  PASS
```
</details>

**Explained.** The loop applies the right rule per model and prints the evidence. All four pass.

#### Cell 119 · markdown

> **Check 4: every performance window is fully observed before T.**

#### Cell 120 · code

```python
# Check 4: no population's performance window ends after T
late = window_summary[(window_summary["observations"] > 0) & (window_summary["last_window_end"] > T)]
print(f"Windows whose performance ends after T ({T:%Y-%m}): expected 0, got {len(late)}")
print(window_summary[["model", "role", "last_window_end"]].to_string(index=False))
check_results.append(["performance windows end by T", 0, len(late), len(late) == 0])
assert len(late) == 0, "A performance window runs past T"
```

<details><summary>Output on the full data</summary>

```text
Windows whose performance ends after T (2026-06): expected 0, got 0
    model     role last_window_end
      ecl     test      2026-06-01
      ecl    train      2026-05-01
      lgd excluded             NaT
      lgd     test      2026-03-01
      lgd    train      2022-12-01
 lifetime     test      2026-06-01
 lifetime    train      2022-12-01
   pd_12m     test      2026-06-01
   pd_12m    train      2022-06-01
scorecard excluded      2024-02-01
scorecard     test      2026-06-01
scorecard    train      2022-02-01
```
</details>

**Explained.** No performance window ends after T. If someone later moved a window by hand, this catches it.

#### Cell 121 · markdown

> **Check 5: the MOB rules hold** in the kept populations: scorecard loans first seen at MOB 2 or less, 12-month PD snapshots at MOB 6 or more.

#### Cell 122 · code

```python
# Check 5: MOB rules (count rows that break them; expected 0)
bad_scorecard = con.sql(f"SELECT count(*) FROM scorecard_population WHERE first_mob > {SCORECARD_MAX_FIRST_MOB}").fetchall()[0][0]
bad_pd12 = con.sql(f"SELECT count(*) FROM pd12_population WHERE mob < {PD12_MIN_MOB}").fetchall()[0][0]

print(f"Scorecard loans first seen above MOB {SCORECARD_MAX_FIRST_MOB}: expected 0, got {bad_scorecard}")
print(f"12-month PD snapshots below MOB {PD12_MIN_MOB}: expected 0, got {bad_pd12}")
check_results.append(["scorecard first seen MOB <= 2", 0, bad_scorecard, bad_scorecard == 0])
check_results.append(["12-month PD MOB >= 6", 0, bad_pd12, bad_pd12 == 0])
assert bad_scorecard == 0 and bad_pd12 == 0, "A MOB rule is broken"
```

<details><summary>Output on the full data</summary>

```text
Scorecard loans first seen above MOB 2: expected 0, got 0
12-month PD snapshots below MOB 6: expected 0, got 0
```
</details>

**Explained.** Counts rows that break the MOB rules: 0 and 0.

#### Cell 123 · markdown

> **Check 6: the saved tables are sound.** One row per loan and month in `loan_months`, and every sampled loan has a history.

#### Cell 124 · code

```python
# Check 6: no duplicate (loan, month) rows, and every sampled loan has history unless its first payment is too recent to be reported
duplicates = con.sql("SELECT count(*) FROM (SELECT loan_id, period_month FROM loan_months GROUP BY ALL HAVING count(*) > 1)").fetchall()[0][0]
no_history_all, no_history = con.sql(f'''
    SELECT count(*), count(*) FILTER (WHERE first_payment_month < DATE '{T - pd.DateOffset(months=REPORTING_LAG_MONTHS):%Y-%m-%d}')
    FROM loans WHERE loan_id NOT IN (SELECT loan_id FROM loan_months)''').fetchall()[0]

print(f"Duplicate loan-months: expected 0, got {duplicates}")
print(f"Sampled loans with no monthly history: {no_history_all}, of which first payment more than {REPORTING_LAG_MONTHS} months before T: expected 0, got {no_history}")
check_results.append(["no duplicate loan-months", 0, duplicates, duplicates == 0])
check_results.append(["every sampled loan has history", 0, no_history, no_history == 0])
assert duplicates == 0 and no_history == 0, "loan_months is not sound"
```

<details><summary>Output on the full data</summary>

```text
Duplicate loan-months: expected 0, got 0
Sampled loans with no monthly history: 10, of which first payment more than 6 months before T: expected 0, got 0
```
</details>

**Explained.** Two integrity checks on the main table. `GROUP BY ALL HAVING count(*) > 1` finds duplicate (loan, month) pairs. Loans with no
history: 10 sampled loans have no performance rows at all, but all have a first payment within 6 months of T (new loans not yet in
the performance file: Freddie's reporting lag). The check therefore allows those and fails only for older loans (DEC-015).

#### Cell 125 · markdown

> ## 12. Save
>
> We store the run details, list every saved table with its row count, and save the check results.
> Only then is the temporary database renamed to its final name.

#### Cell 126 · code

```python
# Run details for later notebooks (T, sample % and seed are read from here, never retyped)
con.sql(f'''
    CREATE TABLE run_info AS
    SELECT DATE '{T:%Y-%m-%d}' AS t_month, {SAMPLE_PCT} AS sample_pct, {RANDOM_SEED} AS random_seed,
           current_timestamp AS built_at
''')
con.sql("SELECT * FROM run_info").df()
```

<details><summary>Output on the full data</summary>

```text
t_month  sample_pct  random_seed                         built_at
0 2026-06-01           3       0.2016 2026-12-05 06:22:07.235458+05:30
```
</details>

**Explained.** `run_info` records T, sample %, seed and build time. Every later notebook reads T from here instead of retyping it.

#### Cell 127 · markdown

> Check 7: the saved tables and their row counts.

#### Cell 128 · code

```python
# Check 7: the saved tables and their row counts
saved_tables = con.sql('''
    SELECT table_name, estimated_size AS approx_rows
    FROM duckdb_tables()
    WHERE NOT temporary
    ORDER BY table_name
''').df()
expected_tables = ["default_episodes", "loan_months", "loans", "raw_quarter_totals", "run_info", "windows"]
actual_tables = sorted(saved_tables["table_name"].tolist())

print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
saved_tables
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['default_episodes', 'loan_months', 'loans', 'raw_quarter_totals', 'run_info', 'windows']
Actual tables:   ['default_episodes', 'loan_months', 'loans', 'raw_quarter_totals', 'run_info', 'windows']

           table_name  approx_rows
0    default_episodes        10425
1         loan_months     26441967
2               loans       577065
3  raw_quarter_totals           42
4            run_info            1
5             windows           12
```
</details>

**Explained.** `duckdb_tables()` is DuckDB's catalogue. The check proves exactly the six intended tables were saved (no stray temp table, nothing
missing). `loan_months` has 26.4 million rows.

#### Cell 129 · markdown

> All check results in one table.

#### Cell 130 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 33 of 33

                                   check  \
0                     raw files complete   
1              field count on first line   
2                 sample is reproducible   
3   sample = round(3% x raw) per quarter   
4         total sample = 3% of raw loans   
5                 ecl test inside window   
6                ecl train inside window   
7                 lgd test inside window   
8                lgd train inside window   
9            lifetime test inside window   
10          lifetime train inside window   
11             pd_12m test inside window   
12            pd_12m train inside window   
13          scorecard test inside window   
14         scorecard train inside window   
15                ecl test covers window   
16               ecl train covers window   
17           lifetime test covers window   
18          lifetime train covers window   
19             pd_12m test covers window   
20            pd_12m train covers window   
21          scorecard test covers window   
22         scorecard train covers window   
23                     scorecard embargo   
24                        pd_12m embargo   
25                      lifetim
... (truncated; full output in the notebook)
```
</details>

**Explained.** All 33 checks in one table, also written to `checks.csv`. **33 of 33 passed.**

#### Cell 131 · markdown

> Close the database and give it its final name.

#### Cell 132 · code

```python
# Close the database and give it its final name.
# In a normal run, a failed check above stops the notebook before this cell, so this only runs when all checks passed.
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\data_foundation.duckdb
Run time: 42.3 minutes
```
</details>

**Explained.** **The save guard (A5, DEC-022).** Runs use `--allow-errors`, so a failed `assert` does not stop execution of later cells. This
cell therefore re-checks that every check passed before `os.replace` renames the temporary database to `data_foundation.duckdb`;
otherwise it raises and the previous good database stays in place. Run time 42 minutes.

## What to take away

- The sample is exact (3% per vintage quarter), reproducible, and reconciles to the raw files.
- "Default" = 90+ DPD, REO or a loss exit, with forbearance carved out; defaults are grouped into episodes with a 3-month cure.
  57% of episodes cure: hold that thought for LGD.
- Every model has a train and an out-of-time test window, cut relative to T and proven by checks: no overlap, fully observed
  windows, MOB rules.
- The real constraint is **defaults, not loans**: 950 scorecard training bads, 143 LGD training loss events. Several later design
  choices (no segmentation, pooled LGD bands, bootstrap intervals) follow from that.


---

# 1.02 Exploratory data analysis

*Notebook:* `notebooks/1_data/02_eda.ipynb` · 71 cells

**What this notebook is for.** Before modelling, an analyst has to *know the book*: who the borrowers are, how the mix shifts from
vintage to vintage, which fields are missing or odd, and whether the obvious risk drivers point the right way. In bank terms this is
the portfolio profiling an underwriting policy team would do before agreeing a scorecard development: FICO / LTV / DTI
distributions, refinance vs purchase mix, missing data, and "do low scores really default more?".

It also does one practical job: **cleaning**. Freddie writes "not available" as codes (credit score 9999, LTV 999, DTI 999,
occupancy 9 ...). Left in, a 9999 credit score would look like the best borrower in the book. This notebook turns those codes into
proper missing values (NULL) and adds the standard bands. From here on **every notebook reads only `eda.duckdb`**, never the raw data
foundation.

**Concepts used.**
- *Quantiles per vintage* (25th / 50th / 75th percentiles) to see shifts in the borrower mix.
- *Default rate by band with a 95% Wilson interval* on a fixed horizon (default within the first 24 months on book).
- *Monotonicity*: risk should rise steadily as FICO falls or LTV / DTI rise; a reversal is a data or definition problem to explain.
- *Spearman rank correlation*: does field A move with field B, without assuming a straight line?

**Full-data headline results.** Borrower quality is stable across vintages (median FICO 750–770); the refinance share swings with
rates (no-cash-out refinances are 52% of 2020 originations, 11% of 2022). Missing values are rare except DTI (4,304 loans, mostly
DTI > 65% or HARP, which Freddie masks) and two fields that only exist for recent deliveries. The 24-month default rate falls from
6.4% for FICO < 620 to 0.16% for FICO 780+, a 39-fold range: credit score is by far the strongest single driver. All 21 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 1.02 Exploratory data analysis
>
> **Question:** what do the borrowers and loans look like, and what is missing or odd?
>
> This notebook:
> 1. shows how the borrower and loan mix changes across vintages,
> 2. finds missing values (including Freddie's "not available" codes) and odd values,
> 3. shows the 24-month default rate by credit score, LTV and DTI band, each with a 95% interval,
> 4. shows how the numeric fields move together,
> 5. saves a cleaned copy of the data to `eda.duckdb`. From here on, every notebook reads **only** `eda`.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths, missing-value codes and band edges used in this notebook
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

SOURCE_DB = PROJECT / "data/db/data_foundation.duckdb"
DB_FILE = PROJECT / "data/db/eda.duckdb"
TMP_DB_FILE = PROJECT / "data/db/eda.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/eda"

# Freddie's "not available" codes (user guide, July 2026 layout), turned into missing values (NULL)
NUMERIC_CODES = {"credit_score": 9999, "orig_ltv": 999, "orig_cltv": 999, "orig_dti": 999,
                 "mi_pct": 999, "number_of_units": 99, "number_of_borrowers": 99, "vantage_score_4": 9999}
TEXT_CODES = {"first_time_homebuyer": "9", "occupancy_status": "9", "channel": "9",
              "loan_purpose": "9", "property_type": "99", "property_valuation_method": "7"}

# Default horizon for the band charts: default within the first 24 months on book
HORIZON_MONTHS = 24

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** `NUMERIC_CODES` / `TEXT_CODES` list Freddie's "not available" code per field, straight from the July 2026 user guide. Keeping them in
a dictionary means one loop can count them (cell 21) and one check can prove that cleaning touched only them (cell 61).
`HORIZON_MONTHS = 24` is the fixed horizon for the band charts: the same as the origination scorecard's performance window, so this
notebook previews what the scorecard will find.

#### Cell 7 · markdown

> ## 1. Open the data
>
> We build `eda` in a temporary file and attach the data foundation database **read-only**, so this notebook can never change it.

#### Cell 8 · code

```python
# Open a fresh temporary database and attach the data foundation read-only as "source"
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{SOURCE_DB}' AS source (READ_ONLY)").fetchall()

con.sql("SELECT table_name, estimated_size AS approx_rows FROM duckdb_tables() WHERE database_name = 'source'").df()
```

<details><summary>Output on the full data</summary>

```text
table_name  approx_rows
0    default_episodes        10425
1               loans       577065
2         loan_months     26441967
3  raw_quarter_totals           42
4            run_info            1
5             windows           12
```
</details>

**Explained.** `ATTACH '...data_foundation.duckdb' AS source (READ_ONLY)` makes the previous notebook's tables readable as `source.loans` etc.,
while making it physically impossible to change them. Every notebook from here on uses this pattern.

#### Cell 9 · markdown

> T and the sample settings come from the data foundation, never retyped.

#### Cell 10 · code

```python
# T and the sample settings come from the data foundation, never retyped
run_info = con.sql("SELECT * FROM source.run_info").df()
T = pd.Timestamp(run_info.loc[0, "t_month"])
print(f"T = {T:%Y-%m}, sample = {run_info.loc[0, 'sample_pct']}%")
run_info
```

<details><summary>Output on the full data</summary>

```text
T = 2026-06, sample = 3%

     t_month  sample_pct  random_seed                         built_at
0 2026-06-01           3       0.2016 2026-12-05 06:22:07.235458+05:30
```
</details>

**Explained.** T comes from `run_info`, written by 1.01. If T changes, it changes everywhere at once.

#### Cell 11 · markdown

> ## 2. Who are the borrowers, and how does the mix change by vintage?
>
> We start with the raw values, before any cleaning, so we can see the "not available" codes too.
> For each numeric field we take the median and the middle 50% (25th to 75th percentile) per vintage year.

#### Cell 12 · code

```python
# Median and middle 50% of the key numeric fields per vintage year (codes such as 9999 left out here)
numeric_by_vintage = con.sql('''
    SELECT substring(orig_quarter, 1, 4) AS vintage,
           count(*) AS loans,
           quantile_cont(credit_score, [0.25, 0.5, 0.75]) FILTER (WHERE credit_score <> 9999) AS credit_score,
           quantile_cont(orig_ltv, [0.25, 0.5, 0.75]) FILTER (WHERE orig_ltv <> 999)           AS orig_ltv,
           quantile_cont(orig_dti, [0.25, 0.5, 0.75]) FILTER (WHERE orig_dti <> 999)           AS orig_dti,
           quantile_cont(orig_upb / 1000, [0.25, 0.5, 0.75])                                   AS orig_upb_k,
           quantile_cont(orig_interest_rate, [0.25, 0.5, 0.75])                                AS orig_interest_rate
    FROM source.loans
    GROUP BY vintage
    ORDER BY vintage
''').df()
numeric_by_vintage
```

<details><summary>Output on the full data</summary>

```text
vintage   loans           credit_score            orig_ltv  \
0     2016   50686  [717.0, 758.0, 787.0]  [64.0, 77.0, 83.0]   
1     2017   41393  [711.0, 752.0, 784.0]  [67.0, 80.0, 88.0]   
2     2018   38562  [713.0, 753.0, 784.0]  [69.0, 80.0, 90.0]   
3     2019   53435  [720.0, 758.0, 786.0]  [68.0, 80.0, 90.0]   
4     2020  117412  [732.0, 768.0, 792.0]  [60.0, 74.0, 80.0]   
5     2021  122891  [720.0, 760.0, 788.0]  [59.0, 72.0, 80.0]   
6     2022   47422  [711.0, 751.0, 782.0]  [63.0, 78.0, 90.0]   
7     2023   27952  [720.0, 757.0, 786.0]  [67.0, 80.0, 91.0]   
8     2024   31460  [724.0, 763.0, 789.0]  [65.0, 80.0, 90.0]   
9     2025   32686  [730.0, 766.0, 791.0]  [63.0, 80.0, 90.0]   
10    2026   13166  [731.0, 769.0, 792.0]  [62.0, 79.0, 90.0]   

              orig_dti             orig_upb_k     orig_interest_rate  
0   [27.0, 35.0, 42.0]  [143.0, 216.0, 310.0]       [3.5, 3.75, 4.0]  
1   [29.0, 36.0, 43.0]  [138.0, 208.0, 304.0]     [3.99, 4.125, 4.5]  
2   [29.0, 37.0, 43.0]  [139.0, 206.0, 304.0]       [4.5, 4.75, 5.0]  
3   [29.0, 36.0, 43.0]  [158.0, 236.0, 340.0]       [3.75, 4.0, 4.5]  
4   [26.0, 34.0, 41.0]  [182.0, 265.0, 373.0]     [2.75, 3.0, 3.375
... (truncated; full output in the notebook)
```
</details>

**Explained.** `quantile_cont(x, [0.25, 0.5, 0.75])` returns the three quartiles as a list in one call. `FILTER (WHERE credit_score <> 9999)` keeps
the codes out of the statistics (cleaning has not happened yet). Read the output by row: median FICO 758 (2016), 768 (2020, refinance
borrowers are prime), 751 (2022); median LTV dips to 72–74% in 2020–21 because refinancers had built equity. Loan counts by vintage
show the boom: 117k and 123k sampled loans in 2020–21 against 39k–53k in other years.

#### Cell 13 · markdown

> Each cell above holds three numbers: the 25th percentile, the median and the 75th percentile.
> The chart draws the median as a dot and the middle 50% as a bar, one panel per field.

#### Cell 14 · code

```python
# Chart: median (dot) and middle 50% (bar) per vintage, one panel per field
fields = ["credit_score", "orig_ltv", "orig_dti", "orig_upb_k", "orig_interest_rate"]
units = ["score", "%", "%", "USD thousand", "%"]
fig, axes = plt.subplots(1, 5, figsize=(16, 4))
for ax, field, unit in zip(axes, fields, units):
    lows = [values[0] for values in numeric_by_vintage[field]]
    medians = [values[1] for values in numeric_by_vintage[field]]
    highs = [values[2] for values in numeric_by_vintage[field]]
    ax.vlines(numeric_by_vintage["vintage"], lows, highs, color=COLORS[0], linewidth=6, alpha=0.35)
    ax.plot(numeric_by_vintage["vintage"], medians, "o", color=COLORS[0])
    ax.set_title(field, fontsize=10)
    ax.set_ylabel(unit)
    ax.tick_params(axis="x", rotation=90)
fig.suptitle("Borrower quality is stable across vintages; rates and loan sizes move with the market", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "numeric_by_vintage.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** One panel per field, `vlines` drawing the inter-quartile bar and `plot(..., "o")` the median. The x-axis is the vintage year. The
lesson for later: a change in the default rate between vintages can be a change in *who borrowed* (mix) or in *what happened to
them* (economy). The vintage notebook (2.01) separates the two.

#### Cell 15 · markdown

> **Takeaway:** a shift in these medians between vintages is a change in who borrowed; the vintage notebook later separates that from changes in the economy.

#### Cell 16 · code

```python
# Share of loans by purpose, occupancy and channel, per vintage year
category_mix = con.sql('''
    SELECT substring(orig_quarter, 1, 4) AS vintage, 'loan_purpose' AS field, loan_purpose AS value, count(*) AS loans
    FROM source.loans GROUP BY ALL
    UNION ALL
    SELECT substring(orig_quarter, 1, 4), 'occupancy_status', occupancy_status, count(*) FROM source.loans GROUP BY ALL
    UNION ALL
    SELECT substring(orig_quarter, 1, 4), 'channel', channel, count(*) FROM source.loans GROUP BY ALL
''').df()
category_mix["share"] = category_mix["loans"] / category_mix.groupby(["vintage", "field"])["loans"].transform("sum")
category_mix.pivot_table(index=["field", "value"], columns="vintage", values="share").round(3)
```

<details><summary>Output on the full data</summary>

```text
vintage                  2016   2017   2018   2019   2020   2021   2022  \
field            value                                                    
channel          B      0.095  0.095  0.099  0.125  0.131  0.137  0.152   
                 C      0.297  0.318  0.338  0.359  0.290  0.283  0.301   
                 R      0.608  0.587  0.564  0.516  0.578  0.580  0.547   
loan_purpose     C      0.227  0.227  0.205  0.210  0.191  0.275  0.270   
                 N      0.335  0.197  0.123  0.251  0.520  0.388  0.109   
                 P      0.438  0.576  0.673  0.539  0.289  0.336  0.620   
occupancy_status I      0.080  0.093  0.082  0.064  0.044  0.050  0.080   
                 P      0.887  0.869  0.878  0.897  0.921  0.915  0.893   
                 S      0.034  0.039  0.040  0.039  0.035  0.035  0.027   

vintage                  2023   2024   2025   2026  
field            value                              
channel          B      0.164  0.159  0.159  0.148  
                 C      0.368  0.351  0.328  0.280  
                 R      0.468  0.490  0.513  0.571  
loan_purpose     C      0.118  0.124  0.135  0.140  
                 N      0.039  0.088  0.140  0.254  
   
... (truncated; full output in the notebook)
```
</details>

**Explained.** Three `GROUP BY` queries stacked with `UNION ALL`, then `share = loans / total loans in the same vintage and field`.
`groupby(...).transform("sum")` returns the group total on every row (so the division lines up). The pivot shows the market cycle:
no-cash-out refinances (`N`) 52% in 2020, 11% in 2022 when rates rose; purchases (`P`) the reverse.

#### Cell 17 · markdown

> Codes: purpose `P` purchase, `C` cash-out refinance, `N` no-cash-out refinance, `R` refinance not specified;
> occupancy `P` primary home, `I` investment, `S` second home; channel `R` retail, `B` broker, `C` correspondent, `T` third party not specified; `9` not available.

#### Cell 18 · code

```python
# Chart: the mix of each field per vintage as 100% stacked bars
fig, axes = plt.subplots(1, 3, figsize=(15, 4))
for ax, field in zip(axes, ["loan_purpose", "occupancy_status", "channel"]):
    table = category_mix[category_mix["field"] == field].pivot_table(index="vintage", columns="value", values="share", fill_value=0)
    bottom = pd.Series(0.0, index=table.index)
    for number, value in enumerate(table.columns):
        ax.bar(table.index, table[value] * 100, bottom=bottom * 100, color=COLORS[number % len(COLORS)], label=value)
        bottom = bottom + table[value]
    ax.set_title(field, fontsize=10)
    ax.set_ylabel("Share of loans (%)")
    ax.tick_params(axis="x", rotation=90)
    ax.legend(fontsize=8)
fig.suptitle("Refinance share swings with interest rates; occupancy and channel barely move", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "category_mix_by_vintage.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** 100% stacked bars: each segment's `bottom` is the running total of the segments below it. The two refinance spikes (2016, 2020–21)
line up with low mortgage rates.

#### Cell 19 · markdown

> **Takeaway:** the purpose mix is the field most likely to differ between vintages, so it is a candidate driver of vintage differences later.

#### Cell 20 · markdown

> ## 3. What is missing?
>
> Freddie writes "not available" as a code (for example credit score `9999`, LTV `999`, occupancy `9`) instead of leaving the field blank.
> Treating `9999` as a real credit score would wreck any model, so we count these codes as missing.
> First: how many loans carry each code?

**Explained.** Why codes and not blanks matter: a model fed a credit score of 9999 would learn that "9999" is a superb score. These codes must be
removed *before* any statistic is computed on the field.

#### Cell 21 · code

```python
# Count each "not available" code in the raw loans
code_counts = []
for field, missing_code in NUMERIC_CODES.items():
    count = con.sql(f"SELECT count(*) FROM source.loans WHERE {field} = {missing_code}").fetchall()[0][0]
    code_counts.append([field, str(missing_code), count])
for field, missing_code in TEXT_CODES.items():
    count = con.sql(f"SELECT count(*) FROM source.loans WHERE {field} = '{missing_code}'").fetchall()[0][0]
    code_counts.append([field, missing_code, count])

code_counts = pd.DataFrame(code_counts, columns=["field", "not_available_code", "loans"])
code_counts
```

<details><summary>Output on the full data</summary>

```text
field not_available_code   loans
0                credit_score               9999     111
1                    orig_ltv                999       3
2                   orig_cltv                999       6
3                    orig_dti                999    4304
4                      mi_pct                999       0
5             number_of_units                 99       0
6         number_of_borrowers                 99       0
7             vantage_score_4               9999  577059
8        first_time_homebuyer                  9       1
9            occupancy_status                  9       0
10                    channel                  9       0
11               loan_purpose                  9       0
12              property_type                 99       0
13  property_valuation_method                  7  176289
```
</details>

**Explained.** A plain loop over the code dictionaries, one `count(*)` per field. 111 loans with no credit score, 4,304 with no DTI; VantageScore
4.0 is missing for virtually every loan (the field is new), property valuation method for 176k (only populated for recent
deliveries).

#### Cell 22 · markdown

> ### Cleaning
>
> `nullif(x, 9999)` returns NULL when `x` is 9999 and `x` otherwise: that is all the cleaning does.
> `* REPLACE (...)` keeps every column and swaps in the cleaned versions of the listed ones.

#### Cell 23 · code

```python
# Step 1: the numeric "not available" codes become NULL
con.sql('''
    CREATE TEMP TABLE loans_step1 AS
    SELECT * REPLACE (
        nullif(credit_score, 9999)       AS credit_score,
        nullif(orig_ltv, 999)            AS orig_ltv,
        nullif(orig_cltv, 999)           AS orig_cltv,
        nullif(orig_dti, 999)            AS orig_dti,
        nullif(mi_pct, 999)              AS mi_pct,
        nullif(number_of_units, 99)      AS number_of_units,
        nullif(number_of_borrowers, 99)  AS number_of_borrowers,
        nullif(vantage_score_4, 9999)    AS vantage_score_4
    )
    FROM source.loans
''')
con.sql("SELECT count(*) - count(credit_score) AS credit_score_nulls, count(*) - count(orig_dti) AS dti_nulls FROM loans_step1").df()
```

<details><summary>Output on the full data</summary>

```text
credit_score_nulls  dti_nulls
0                 111       4304
```
</details>

**Explained.** `SELECT * REPLACE (expr AS col, ...)` keeps every column but swaps in a new expression for the listed ones: DuckDB's compact way to
"clean a few columns, keep the rest". `nullif(x, 9999)` is `CASE WHEN x = 9999 THEN NULL ELSE x END`.

#### Cell 24 · markdown

> Step 2: the text "not available" codes become NULL.

#### Cell 25 · code

```python
# Step 2: the text "not available" codes become NULL
con.sql('''
    CREATE TEMP TABLE loans_step2 AS
    SELECT * REPLACE (
        nullif(first_time_homebuyer, '9')       AS first_time_homebuyer,
        nullif(occupancy_status, '9')           AS occupancy_status,
        nullif(channel, '9')                    AS channel,
        nullif(loan_purpose, '9')               AS loan_purpose,
        nullif(property_type, '99')             AS property_type,
        nullif(property_valuation_method, '7')  AS property_valuation_method
    )
    FROM loans_step1
''')
con.sql("SELECT count(*) - count(occupancy_status) AS occupancy_nulls, count(*) - count(channel) AS channel_nulls FROM loans_step2").df()
```

<details><summary>Output on the full data</summary>

```text
occupancy_nulls  channel_nulls
0                0              0
```
</details>

**Explained.** The same for the text codes. The output (0 occupancy and channel NULLs) confirms these codes are not present in this sample.

#### Cell 26 · markdown

> ### Missing-value map
>
> Share of loans with no value, per field and vintage year, after cleaning. Darker means more missing.

#### Cell 27 · code

```python
# Share missing per field and vintage year
missing_fields = list(NUMERIC_CODES) + list(TEXT_CODES)
missing_sql = ", ".join([f"avg(({field} IS NULL)::INT) AS {field}" for field in missing_fields])
missing_map = con.sql(f'''
    SELECT substring(orig_quarter, 1, 4) AS vintage, {missing_sql}
    FROM loans_step2
    GROUP BY vintage
    ORDER BY vintage
''').df().set_index("vintage").T
missing_map.round(4)
```

<details><summary>Output on the full data</summary>

```text
vintage                      2016    2017    2018    2019    2020    2021  \
credit_score               0.0001  0.0001  0.0002  0.0004  0.0001  0.0001   
orig_ltv                   0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
orig_cltv                  0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
orig_dti                   0.0472  0.0341  0.0113  0.0007  0.0000  0.0001   
mi_pct                     0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
number_of_units            0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
number_of_borrowers        0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
vantage_score_4            1.0000  1.0000  1.0000  1.0000  1.0000  1.0000   
first_time_homebuyer       0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
occupancy_status           0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
channel                    0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
loan_purpose               0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
property_type              0.0000  0.0000  0.0000  0.0000  0.0000  0.0000   
property_valuation_method  1.0000  0.9900  0.9694  0.8841  0.0000  0.0000   

vintage                      2022    2023   
... (truncated; full output in the notebook)
```
</details>

**Explained.** The column list is built from the dictionaries: `avg((field IS NULL)::INT)` is the share of NULLs (a boolean cast to 0/1, averaged).
`.set_index("vintage").T` transposes so fields are rows and vintages are columns (the shape of the heatmap). DTI is missing 4.7% in
2016 and ~0% from 2020: Freddie's masking rules changed.

#### Cell 28 · markdown

> Chart: missing-value map.

#### Cell 29 · code

```python
# Chart: missing-value map
fig, ax = plt.subplots(figsize=(max(5, len(missing_map.columns) * 0.6 + 3), 5))
image = ax.imshow(missing_map.values.astype(float) * 100, cmap=SEQ_CMAP, aspect="auto", vmin=0)
ax.set_xticks(range(len(missing_map.columns)), missing_map.columns, rotation=90)
ax.set_yticks(range(len(missing_map.index)), missing_map.index)
fig.colorbar(image, ax=ax, label="Loans with no value (%)")
worst_field = missing_map.mean(axis=1).idxmax()
ax.set_title(f"Missing values are rare; {worst_field} has the most")
ax.grid(False)
fig.savefig(OUTPUT_FOLDER / "missing_value_map.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** `imshow` draws the matrix as a heatmap with the single-hue colour map (magnitude). The title names the worst field by computing it
(`mean(axis=1).idxmax()`), which here is the new VantageScore field.

#### Cell 30 · markdown

> **Takeaway:** the core risk fields (credit score, LTV, DTI) are almost always present, so models can use them without heavy imputation.
> Two fields are fully missing for older loans by design: VantageScore 4.0 and property valuation method were only added to recent
> deliveries, so they cannot be model inputs across all vintages. Missing DTI is mostly DTI above 65% or a HARP refinance (Freddie hides both).

**Explained.** The decision that follows: VantageScore 4.0 and property valuation method cannot be model inputs (missing for most of history).
Missing DTI is informative (it hides DTI > 65% and HARP refinances), so the scorecard later gives "missing" its own WOE bin rather
than imputing it.

#### Cell 31 · markdown

> ### Odd values
>
> Values that are allowed but worth a second look. Nothing is dropped here; later notebooks decide what to do with them.
> - LTV above 80% with no mortgage insurance (normally required above 80%),
> - DTI above 50% (allowed, but stretched),
> - interest rates far from the rest of their vintage (more than 2 percentage points from the vintage median).

**Explained.** Odd but legal values are *counted, not dropped*. Dropping data at the EDA stage is how biased samples happen; each later notebook
decides with a stated reason.

#### Cell 32 · code

```python
# Count odd values
odd_values = con.sql('''
    WITH vintage_rates AS (
        SELECT orig_quarter, median(orig_interest_rate) AS median_rate FROM loans_step2 GROUP BY orig_quarter
    )
    SELECT count(*) FILTER (WHERE l.orig_ltv > 80 AND l.mi_pct = 0)                 AS ltv_over_80_no_mi,
           count(*) FILTER (WHERE l.orig_dti > 50)                                   AS dti_over_50,
           count(*) FILTER (WHERE abs(l.orig_interest_rate - v.median_rate) > 2)    AS rate_far_from_vintage,
           count(*)                                                                  AS all_loans
    FROM loans_step2 AS l
    JOIN vintage_rates AS v ON v.orig_quarter = l.orig_quarter
''').df()
odd_values
```

<details><summary>Output on the full data</summary>

```text
ltv_over_80_no_mi  dti_over_50  rate_far_from_vintage  all_loans
0               1244           42                    742     577065
```
</details>

**Explained.** A `WITH` clause (common table expression) computes each vintage's median rate first, then the outer query counts three kinds of
odd value with `FILTER`. 1,244 loans have LTV above 80% with no mortgage insurance (normally MI is required above 80% for Freddie;
likely programmes such as HomeOne/relief refinances or data quirks); 42 have DTI above 50%; 742 have a rate more than 2 points from
the vintage median.

#### Cell 33 · markdown

> ## 4. Default rate by credit score, LTV and DTI band
>
> To compare loans fairly we use one fixed horizon: **default within the first 24 months on book**
> (from the first payment month to 23 months later), using the default episodes from the data foundation.
> Only loans whose 24 months are **fully observed** count: the window ends by T, and the loan either still reports then or left the data earlier.
>
> First, the bands. Each loan with a value falls into exactly one band.

**Explained.** **The fixed-horizon default rate.** Comparing a loan observed for 8 years with one observed for 1 year is unfair. Fixing the horizon
(the first 24 months on book) and keeping only loans whose 24 months are fully observed makes the rates comparable across bands.

#### Cell 34 · code

```python
# Step 3: credit score and LTV bands (numbered so they sort in order)
con.sql('''
    CREATE TEMP TABLE loans_step3 AS
    SELECT *,
           CASE WHEN credit_score IS NULL THEN NULL
                WHEN credit_score < 620 THEN '1: <620'       WHEN credit_score < 660 THEN '2: 620-659'
                WHEN credit_score < 700 THEN '3: 660-699'    WHEN credit_score < 740 THEN '4: 700-739'
                WHEN credit_score < 780 THEN '5: 740-779'    ELSE '6: 780+' END AS fico_band,
           CASE WHEN orig_ltv IS NULL THEN NULL
                WHEN orig_ltv <= 60 THEN '1: <=60'           WHEN orig_ltv <= 70 THEN '2: 61-70'
                WHEN orig_ltv <= 80 THEN '3: 71-80'          WHEN orig_ltv <= 90 THEN '4: 81-90'
                WHEN orig_ltv <= 95 THEN '5: 91-95'          ELSE '6: >95' END AS ltv_band
    FROM loans_step2
''')
con.sql("SELECT fico_band, count(*) AS loans FROM loans_step3 GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
fico_band   loans
0     1: <620    1020
1  2: 620-659   20944
2  3: 660-699   63476
3  4: 700-739  118790
4  5: 740-779  179603
5     6: 780+  193121
6         NaN     111
```
</details>

**Explained.** Bands are labelled `'1: <620'`, `'2: 620-659'`... The number prefix makes them sort in risk order as text. The FICO cut-offs (620,
660, 700, 740, 780) follow common mortgage pricing tiers (the GSE loan-level price adjustment grids use 20–40 point steps around these
values). LTV cut-offs 60/70/80/90/95 follow the mortgage-insurance thresholds (80% is the MI trigger; 95%+ is high LTV).

#### Cell 35 · markdown

> Step 4: DTI bands.

#### Cell 36 · code

```python
# Step 4: DTI bands
con.sql('''
    CREATE TEMP TABLE loans_step4 AS
    SELECT *,
           CASE WHEN orig_dti IS NULL THEN NULL
                WHEN orig_dti < 20 THEN '1: <20'             WHEN orig_dti < 30 THEN '2: 20-29'
                WHEN orig_dti < 36 THEN '3: 30-35'           WHEN orig_dti < 43 THEN '4: 36-42'
                WHEN orig_dti <= 50 THEN '5: 43-50'          ELSE '6: >50' END AS dti_band
    FROM loans_step3
''')
con.sql("SELECT dti_band, count(*) AS loans FROM loans_step4 GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
dti_band   loans
0    1: <20   41145
1  2: 20-29  123809
2  3: 30-35  106725
3  4: 36-42  146268
4  5: 43-50  154772
5    6: >50      42
6       NaN    4304
```
</details>

**Explained.** DTI cut-offs: 36% and 43% are the classic front-end/back-end affordability limits (43% was the Qualified Mortgage limit); 50% is
Freddie's usual maximum. Only 42 loans are above 50%.

#### Cell 37 · markdown

> Each loan's last reporting month and exit month (any zero-balance code).

#### Cell 38 · code

```python
# Each loan's last reporting month and exit month (any zero-balance code)
con.sql('''
    CREATE TEMP TABLE loan_history AS
    SELECT loan_id,
           max(period_month)                                              AS last_report,
           min(period_month) FILTER (WHERE zero_balance_code IS NOT NULL) AS exit_month
    FROM source.loan_months
    GROUP BY loan_id
''')
con.sql("SELECT count(*) AS loans, count(exit_month) AS loans_that_left FROM loan_history").df()
```

<details><summary>Output on the full data</summary>

```text
loans  loans_that_left
0  577055           233286
```
</details>

**Explained.** Same per-loan summary as in 1.01 (last report, exit month), needed for the "fully observed" rule.

#### Cell 39 · markdown

> Step 5: the 24-month window end, whether it is fully observed, and whether the loan defaulted in it.

#### Cell 40 · code

```python
# Step 5: the 24-month window end, whether it is fully observed, and whether the loan defaulted in it
con.sql(f'''
    CREATE TEMP TABLE loans_step5 AS
    SELECT l.*,
           (l.first_payment_month + INTERVAL {HORIZON_MONTHS - 1} MONTH)::DATE AS window_24m_end,
           (l.first_payment_month + INTERVAL {HORIZON_MONTHS - 1} MONTH)::DATE <= DATE '{T:%Y-%m-%d}'
             AND (h.last_report >= (l.first_payment_month + INTERVAL {HORIZON_MONTHS - 1} MONTH)::DATE
                  OR h.exit_month <= (l.first_payment_month + INTERVAL {HORIZON_MONTHS - 1} MONTH)::DATE)
             AS observed_24m,
           EXISTS (SELECT 1 FROM source.default_episodes AS e
                   WHERE e.loan_id = l.loan_id
                     AND e.default_month <= (l.first_payment_month + INTERVAL {HORIZON_MONTHS - 1} MONTH)::DATE)
             AS default_24m
    FROM loans_step4 AS l
    LEFT JOIN loan_history AS h ON h.loan_id = l.loan_id
''')
con.sql("SELECT observed_24m, count(*) AS loans, sum(default_24m::INT) AS defaults FROM loans_step5 GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
observed_24m   loans  defaults
0          True  511367    3149.0
1         False   65698     263.0
```
</details>

**Explained.** Adds three columns to every loan: `window_24m_end` (first payment + 23 months), `observed_24m` (window ended by T and the loan was
either still reporting or had already left), and `default_24m` (a default episode began in the window). 511,367 loans fully observed,
3,149 defaults (0.62%). The 65,698 not observed are mostly loans originated after mid-2024.

#### Cell 41 · markdown

> Default rate per band (fully observed loans only), with a 95% Wilson interval.

#### Cell 42 · code

```python
# Default rate per band (fully observed loans only), with a 95% Wilson interval
band_rates = con.sql('''
    SELECT 'fico_band' AS band_type, fico_band AS band, count(*) AS loans, sum(default_24m::INT) AS defaults
    FROM loans_step5 WHERE observed_24m AND fico_band IS NOT NULL GROUP BY ALL
    UNION ALL
    SELECT 'ltv_band', ltv_band, count(*), sum(default_24m::INT) FROM loans_step5 WHERE observed_24m AND ltv_band IS NOT NULL GROUP BY ALL
    UNION ALL
    SELECT 'dti_band', dti_band, count(*), sum(default_24m::INT) FROM loans_step5 WHERE observed_24m AND dti_band IS NOT NULL GROUP BY ALL
    ORDER BY band_type, band
''').df()
band_rates["default_rate"] = band_rates["defaults"] / band_rates["loans"]
band_rates["ci_low"], band_rates["ci_high"] = proportion_confint(band_rates["defaults"], band_rates["loans"], method="wilson")
band_rates.to_csv(OUTPUT_FOLDER / "default_rate_by_band.csv", index=False)
band_rates
```

<details><summary>Output on the full data</summary>

```text
band_type        band   loans  defaults  default_rate    ci_low   ci_high
0    dti_band      1: <20   38140     103.0      0.002701  0.002227  0.003274
1    dti_band    2: 20-29  112992     367.0      0.003248  0.002933  0.003597
2    dti_band    3: 30-35   95545     469.0      0.004909  0.004485  0.005372
3    dti_band    4: 36-42  129400     935.0      0.007226  0.006779  0.007702
4    dti_band    5: 43-50  130963    1215.0      0.009277  0.008772  0.009811
5    dti_band      6: >50      23       1.0      0.043478  0.007717  0.209912
6   fico_band     1: <620     735      47.0      0.063946  0.048426  0.083999
7   fico_band  2: 620-659   18657     508.0      0.027228  0.024989  0.029663
8   fico_band  3: 660-699   57550     895.0      0.015552  0.014573  0.016595
9   fico_band  4: 700-739  107217     881.0      0.008217  0.007694  0.008775
10  fico_band  5: 740-779  158456     541.0      0.003414  0.003139  0.003714
11  fico_band     6: 780+  168669     277.0      0.001642  0.001460  0.001847
12   ltv_band     1: <=60  124244     543.0      0.004370  0.004019  0.004753
13   ltv_band    2: 61-70   74385     382.0      0.005135  0.004647  0.005675
14   ltv_band    3: 71-80  176794 
... (truncated; full output in the notebook)
```
</details>

**Explained.** Three `GROUP BY`s (one per band type) stacked, then rate = defaults / loans and a Wilson interval. Reading the output: DTI 0.27% →
0.93% from < 20% to 43–50%; FICO 6.4% (< 620) → 2.7% → 1.6% → 0.8% → ... → 0.16% (780+). The DTI > 50% band has 23 loans and 1
default: its interval (0.8% to 21%) says "we know almost nothing".

#### Cell 43 · markdown

> Chart: 24-month default rate by band, with 95% Wilson intervals.

#### Cell 44 · code

```python
# Chart: 24-month default rate by band, with 95% Wilson intervals
titles = {"fico_band": "Credit score", "ltv_band": "Original LTV (%)", "dti_band": "Original DTI (%)"}
fig, axes = plt.subplots(1, 3, figsize=(15, 4), sharey=True)
for ax, band_type in zip(axes, ["fico_band", "ltv_band", "dti_band"]):
    rows = band_rates[band_rates["band_type"] == band_type]
    rates = rows["default_rate"] * 100
    errors = [rates - rows["ci_low"] * 100, rows["ci_high"] * 100 - rates]
    ax.errorbar(rows["band"].str[3:], rates, yerr=np.clip(errors, 0, None), fmt="o", color=COLORS[0], capsize=4)
    ax.set_title(titles[band_type], fontsize=10)
    ax.set_xlabel("Band")
    ax.tick_params(axis="x", rotation=45)
axes[0].set_ylabel("Default within 24 months (%)")
fig.suptitle("Default risk falls steeply with credit score and rises with LTV; DTI matters less", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "default_rate_by_band.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Three panels sharing the y-axis (`sharey=True`) so the slopes are directly comparable. `.str[3:]` drops the "1: " prefix from labels.

#### Cell 45 · markdown

> **Takeaway:** credit score separates risk most clearly; where an interval is wide, that band has few defaults and its rate should not be over-read.

**Explained.** Reading intervals: if two bands' intervals overlap heavily, the data cannot tell them apart.

#### Cell 46 · markdown

> **Does risk move in the expected direction?** Lower credit scores and higher LTV/DTI should default more.
> We compare the riskiest band with the safest band for each field. If one does not, we keep the result and explain it rather than hide it.

**Explained.** **Monotonicity check, in underwriting terms:** if 780+ borrowers defaulted more than sub-620 borrowers, either the data is wrong or
the default definition is. The rule is to keep and explain a surprise, never to hide it.

#### Cell 47 · code

```python
# Lowest vs highest populated band per field. Expected: low credit score is riskier; high LTV and high DTI are riskier
direction = []
for band_type, riskier_end in [("fico_band", "lowest"), ("ltv_band", "highest"), ("dti_band", "highest")]:
    rows = band_rates[band_rates["band_type"] == band_type].sort_values("band")
    lowest, highest = rows.iloc[0], rows.iloc[-1]
    if riskier_end == "lowest":
        as_expected = lowest["default_rate"] > highest["default_rate"]
    else:
        as_expected = highest["default_rate"] > lowest["default_rate"]
    direction.append([band_type, lowest["band"], lowest["default_rate"], highest["band"], highest["default_rate"], riskier_end, as_expected])

direction = pd.DataFrame(direction, columns=["field", "lowest_band", "lowest_rate", "highest_band", "highest_rate", "riskier_end", "as_expected"])
direction
```

<details><summary>Output on the full data</summary>

```text
field lowest_band  lowest_rate highest_band  highest_rate riskier_end  \
0  fico_band     1: <620     0.063946      6: 780+      0.001642      lowest   
1   ltv_band     1: <=60     0.004370       6: >95      0.017039     highest   
2   dti_band      1: <20     0.002701       6: >50      0.043478     highest   

   as_expected  
0         True  
1         True  
2         True
```
</details>

**Explained.** For each field, the first and last band (after sorting by the numbered label) are compared in the expected direction. All three as
expected: FICO 6.39% vs 0.16%, LTV 0.44% vs 1.70%, DTI 0.27% vs 4.35%.

#### Cell 48 · markdown

> ## 5. How do the numeric fields move together?
>
> **Spearman correlation** compares the *ranks* of two fields, so it works even when the relation is curved or the field has outliers.
> +1 means they rise together, -1 means one rises as the other falls, 0 means no link.

**Explained.** **Spearman** is Pearson correlation computed on ranks: robust to outliers and to curved but monotone relationships (e.g. risk that
rises faster at high LTV).

#### Cell 49 · code

```python
# Spearman correlation of the numeric origination fields (model-sized data, so pandas is fine)
numeric_fields = ["credit_score", "orig_ltv", "orig_cltv", "orig_dti", "orig_upb", "orig_interest_rate",
                  "mi_pct", "number_of_borrowers", "orig_loan_term"]
numeric_loans = con.sql(f"SELECT {', '.join(numeric_fields)} FROM loans_step5").df()
correlation = numeric_loans.corr(method="spearman")
correlation.round(2)
```

<details><summary>Output on the full data</summary>

```text
credit_score  orig_ltv  orig_cltv  orig_dti  orig_upb  \
credit_score                 1.00     -0.10      -0.10     -0.16      0.09   
orig_ltv                    -0.10      1.00       0.99      0.11      0.15   
orig_cltv                   -0.10      0.99       1.00      0.11      0.16   
orig_dti                    -0.16      0.11       0.11      1.00      0.10   
orig_upb                     0.09      0.15       0.16      0.10      1.00   
orig_interest_rate          -0.13      0.23       0.23      0.20     -0.00   
mi_pct                      -0.07      0.78       0.77      0.09      0.10   
number_of_borrowers         -0.06     -0.04      -0.04     -0.07      0.16   
orig_loan_term              -0.05      0.32       0.32      0.13      0.19   

                     orig_interest_rate  mi_pct  number_of_borrowers  \
credit_score                      -0.13   -0.07                -0.06   
orig_ltv                           0.23    0.78                -0.04   
orig_cltv                          0.23    0.77                -0.04   
orig_dti                           0.20    0.09                -0.07   
orig_upb                          -0.00    0.10                 0.16   
orig_int
... (truncated; full output in the notebook)
```
</details>

**Explained.** pandas is fine here: 577k rows × 9 numeric columns is small. `.corr(method="spearman")` gives the full matrix.

#### Cell 50 · markdown

> Chart: correlation heatmap.

#### Cell 51 · code

```python
# Chart: correlation heatmap
fig, ax = plt.subplots(figsize=(7, 6))
image = ax.imshow(correlation.values, cmap=DIV_CMAP, vmin=-1, vmax=1)
ax.set_xticks(range(len(numeric_fields)), numeric_fields, rotation=90)
ax.set_yticks(range(len(numeric_fields)), numeric_fields)
for row in range(len(numeric_fields)):
    for column in range(len(numeric_fields)):
        ax.text(column, row, f"{correlation.values[row, column]:.2f}", ha="center", va="center", fontsize=7)
fig.colorbar(image, ax=ax, label="Spearman correlation")
ax.set_title("LTV, CLTV and MI move together; credit score is nearly independent of the rest")
ax.grid(False)
fig.savefig(OUTPUT_FOLDER / "correlation_heatmap.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** The diverging colour map is right for correlations (−1 to +1 with 0 in the middle). `ax.text` writes the value in each square.
Findings: LTV and CLTV 0.99 (almost the same field: CLTV adds second liens), LTV and MI 0.78 (MI is required at high LTV), credit score
only weakly related to anything else (|ρ| ≤ 0.16). A low correlation between credit score and LTV/DTI is good news for a scorecard:
they bring separate information.

#### Cell 52 · markdown

> **Takeaway:** LTV and CLTV carry almost the same information, so a model should not use both without care.

**Explained.** The modelling consequence: use LTV *or* CLTV, not both (collinearity would make their coefficients unstable).

#### Cell 53 · markdown

> ## 6. Save the cleaned data for the later notebooks
>
> Every later notebook (vintage, roll rates, scorecard, 12-month PD, LGD, EAD) reads only `eda`, so we carry over everything they need:
> the cleaned loans with their bands and 24-month label, the full monthly history, the default episodes, the windows and the run details.

#### Cell 54 · code

```python
# Save the cleaned loans and copy the other tables unchanged from the data foundation
con.sql("CREATE TABLE loans AS SELECT * FROM loans_step5 ORDER BY loan_id")
con.sql("CREATE TABLE loan_months AS SELECT * FROM source.loan_months ORDER BY loan_id, period_month")
con.sql("CREATE TABLE default_episodes AS SELECT * FROM source.default_episodes")
con.sql("CREATE TABLE windows AS SELECT * FROM source.windows")
con.sql("CREATE TABLE run_info AS SELECT * FROM source.run_info")
con.sql("CREATE TABLE raw_quarter_totals AS SELECT * FROM source.raw_quarter_totals")
con.sql("CREATE TABLE default_rate_by_band AS SELECT * FROM band_rates")
con.sql("SELECT table_name, estimated_size AS approx_rows FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
table_name  approx_rows
0      default_episodes        10425
1  default_rate_by_band           18
2           loan_months     26441967
3                 loans       577065
4    raw_quarter_totals           42
5              run_info            1
6               windows           12
```
</details>

**Explained.** Everything later notebooks need is copied into `eda`: the cleaned loans (with bands and the 24-month label), the full monthly history
(unchanged), episodes, windows, run info, raw totals and the band rates. Copying means later notebooks need one input, not two.

#### Cell 55 · markdown

> New columns in `loans`: `fico_band`, `ltv_band`, `dti_band`, `window_24m_end`, `observed_24m`, `default_24m`.
> Fields with a "not available" code now hold NULL instead of the code.

#### Cell 56 · markdown

> ## 7. Checks
>
> **Check 1: nothing lost or added.** Row counts must match the data foundation exactly.

#### Cell 57 · code

```python
# Check 1: row counts carried over unchanged
for table in ["loans", "loan_months", "default_episodes"]:
    expected = con.sql(f"SELECT count(*) FROM source.{table}").fetchall()[0][0]
    actual = con.sql(f"SELECT count(*) FROM {table}").fetchall()[0][0]
    print(f"{table:17} expected {expected:,}, got {actual:,}")
    check_results.append([f"{table} rows carried over", expected, actual, expected == actual])
    assert expected == actual, f"{table} row count changed"
```

<details><summary>Output on the full data</summary>

```text
loans             expected 577,065, got 577,065
loan_months       expected 26,441,967, got 26,441,967
default_episodes  expected 10,425, got 10,425
```
</details>

**Explained.** Nothing lost or added: 577,065 loans, 26,441,967 loan-months, 10,425 episodes, same as 1.01.

#### Cell 58 · markdown

> Check 2: default months carried over unchanged.

#### Cell 59 · code

```python
# Check 2: default months carried over unchanged
expected = con.sql("SELECT count(*) FROM source.loan_months WHERE is_default_month").fetchall()[0][0]
actual = con.sql("SELECT count(*) FROM loan_months WHERE is_default_month").fetchall()[0][0]

print(f"Default months: expected {expected:,}, got {actual:,}")
check_results.append(["default months carried over", expected, actual, expected == actual])
assert expected == actual, "Default months changed"
```

<details><summary>Output on the full data</summary>

```text
Default months: expected 51,293, got 51,293
```
</details>

**Explained.** Cleaning must not change any default month: 51,293 before and after.

#### Cell 60 · markdown

> **Check 3: cleaning only touched the codes.** For each field, the NULLs added must equal the number of "not available" codes counted in section 3.

#### Cell 61 · code

```python
# Check 3: new NULLs per field = loans that carried the code
cleaning_failures = []
for row in code_counts.itertuples():
    nulls_before = con.sql(f"SELECT count(*) - count({row.field}) FROM source.loans").fetchall()[0][0]
    nulls_after = con.sql(f"SELECT count(*) - count({row.field}) FROM loans").fetchall()[0][0]
    added = nulls_after - nulls_before
    check_results.append([f"{row.field} cleaning", row.loans, added, added == row.loans])
    if added != row.loans:
        cleaning_failures.append(row.field)
    print(f"{row.field:26} codes {row.loans:>7,}  new NULLs {added:>7,}")
assert len(cleaning_failures) == 0, f"Cleaning changed more than the codes: {cleaning_failures}"
```

<details><summary>Output on the full data</summary>

```text
credit_score               codes     111  new NULLs     111
orig_ltv                   codes       3  new NULLs       3
orig_cltv                  codes       6  new NULLs       6
orig_dti                   codes   4,304  new NULLs   4,304
mi_pct                     codes       0  new NULLs       0
number_of_units            codes       0  new NULLs       0
number_of_borrowers        codes       0  new NULLs       0
vantage_score_4            codes 577,059  new NULLs 577,059
first_time_homebuyer       codes       1  new NULLs       1
occupancy_status           codes       0  new NULLs       0
channel                    codes       0  new NULLs       0
loan_purpose               codes       0  new NULLs       0

property_type              codes       0  new NULLs       0
property_valuation_method  codes 176,289  new NULLs 176,289
```
</details>

**Explained.** The strongest cleaning test: for every field, `count(*) - count(field)` (the number of NULLs) after minus before must equal the
number of codes counted in cell 21. If cleaning had accidentally blanked a real value, this would catch it.

#### Cell 62 · markdown

> Check 4: every loan with a value is in exactly one band (count loans with a value but no band; expected 0).

#### Cell 63 · code

```python
# Check 4: every loan with a value is in exactly one band (count loans with a value but no band; expected 0)
unbanded = con.sql('''
    SELECT count(*) FILTER (WHERE credit_score IS NOT NULL AND fico_band IS NULL)
         + count(*) FILTER (WHERE orig_ltv IS NOT NULL AND ltv_band IS NULL)
         + count(*) FILTER (WHERE orig_dti IS NOT NULL AND dti_band IS NULL)
    FROM loans
''').fetchall()[0][0]

print(f"Loans with a value but no band: expected 0, got {unbanded}")
check_results.append(["band coverage", 0, unbanded, unbanded == 0])
assert unbanded == 0, "Some loans have a value but no band"
```

<details><summary>Output on the full data</summary>

```text
Loans with a value but no band: expected 0, got 0
```
</details>

**Explained.** Every loan with a value is in a band: protects against a gap in the `CASE` ranges (e.g. a value that matches no `WHEN`).

#### Cell 64 · markdown

> Check 5: the band default rates only use loans whose 24-month window ends by T.

#### Cell 65 · code

```python
# Check 5: the band default rates only use loans whose 24-month window ends by T
too_late = con.sql(f"SELECT count(*) FROM loans WHERE observed_24m AND window_24m_end > DATE '{T:%Y-%m-%d}'").fetchall()[0][0]

print(f"Observed loans whose 24-month window ends after T: expected 0, got {too_late}")
check_results.append(["24-month window ends by T", 0, too_late, too_late == 0])
assert too_late == 0, "A loan counted as observed has a window past T"
```

<details><summary>Output on the full data</summary>

```text
Observed loans whose 24-month window ends after T: expected 0, got 0
```
</details>

**Explained.** No loan counted as observed has a window ending after T.

#### Cell 66 · markdown

> Check 6: the saved tables.

#### Cell 67 · code

```python
# Check 6: the saved tables
expected_tables = ["default_episodes", "default_rate_by_band", "loan_months", "loans", "raw_quarter_totals", "run_info", "windows"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())

print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['default_episodes', 'default_rate_by_band', 'loan_months', 'loans', 'raw_quarter_totals', 'run_info', 'windows']
Actual tables:   ['default_episodes', 'default_rate_by_band', 'loan_months', 'loans', 'raw_quarter_totals', 'run_info', 'windows']
```
</details>

**Explained.** Exactly the 7 intended tables.

#### Cell 68 · markdown

> All check results in one table.

#### Cell 69 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 21 of 21

                                 check  \
0              loans rows carried over   
1        loan_months rows carried over   
2   default_episodes rows carried over   
3          default months carried over   
4                credit_score cleaning   
5                    orig_ltv cleaning   
6                   orig_cltv cleaning   
7                    orig_dti cleaning   
8                      mi_pct cleaning   
9             number_of_units cleaning   
10        number_of_borrowers cleaning   
11            vantage_score_4 cleaning   
12       first_time_homebuyer cleaning   
13           occupancy_status cleaning   
14                    channel cleaning   
15               loan_purpose cleaning   
16              property_type cleaning   
17  property_valuation_method cleaning   
18                       band coverage   
19           24-month window ends by T   
20                        saved tables   

                                             expected  \
0                                              577065   
1                                            26441967   
2                                               10425   
3                     
... (truncated; full output in the notebook)
```
</details>

**Explained.** 21 of 21 checks passed.

#### Cell 70 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 71 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\eda.duckdb
Run time: 1.5 minutes
```
</details>

**Explained.** Same save guard as in 1.01: the temporary database is renamed only if every check passed. Run time 1.5 minutes.

## What to take away

- The book is prime and stable in quality; what moves between vintages is the purpose mix (refinance booms) and rates.
- Freddie's "not available" codes are now NULL; missing DTI carries information and will get its own scorecard bin.
- On a fixed 24-month horizon, FICO is the dominant driver (39× range), LTV and DTI matter less but in the right direction.
- LTV and CLTV are near duplicates; credit score is close to independent of the others, which is what a scorecard wants.


---

# 2.01 Vintage analysis

*Notebook:* `notebooks/2_portfolio_analysis/01_vintage.ipynb` · 56 cells

**What this notebook is for.** Vintage analysis is the oldest tool in retail credit: line every origination cohort up by age and
compare their cumulative default curves. A credit committee uses it to answer "is the 2023 book worse than the 2019 book at the same
age?", and if so, "is that because we lent to riskier people, or because the economy turned?".

**Three views.**
1. *Cumulative default curves by vintage year*: share of the original loans that have had their first default by age $a$ (months
   since first payment). Same age, different vintages: the cleanest like-for-like comparison.
2. *Monthly default rate over calendar time*: of loans performing last month, how many started a default this month. This shows
   the economy (COVID, the 2023–24 rate shock) rather than the age effect.
3. *Mix versus actual*: what each vintage's 24-month default rate *would* have been if its borrowers had behaved like the average
   borrower with the same FICO and LTV. Actual above expected means the environment, not the borrower mix, drove the losses.

**Why it matters for later notebooks.** The vintage curves are reused in 4.01 staging: the shape of the curve between ages $a$ and
$a + 12$ tells us how a loan's 12-month default probability changes with seasoning, which is what makes the "age-matched" SICR test
possible.

**Full-data headline results.** Cumulative 24-month default rates: 0.45% (2016), 0.52% (2017), 0.62% (2018), 0.47% (2021), but
**1.35% (2022) and 1.57% (2023)**. Mix-adjusted, the 2022–24 quarters defaulted **2.1–2.6×** what their FICO × LTV mix predicts,
while the 2020–21 quarters defaulted about half of it (forbearance protected them). That is the clearest finding in the project: the
post-2022 vintages are worse because of the environment (payment shock, affordability), not because underwriting loosened.

## Cell by cell

#### Cell 1 · markdown

> # 2.01 Vintage analysis
>
> **Question:** which vintages perform worst, and is it the borrowers or the economy?
>
> A **vintage** is the group of loans originated in the same period. Comparing vintages at the same age is the oldest tool in
> portfolio monitoring: if loans made in 2018 have defaulted more by month 24 than loans made in 2016 had by *their* month 24,
> something changed, either in who we lent to (the **mix**) or in the world they lived through (the **economy**).
>
> This notebook:
> 1. draws **cumulative default curves**: the share of each vintage that has defaulted by each month on book,
> 2. tracks the **monthly default rate** of the whole book over calendar time, next to the number of loans at risk,
> 3. splits each vintage's 24-month default rate into what its **borrower mix** predicts and what actually happened.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths and the few choices this notebook makes
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

SOURCE_DB = PROJECT / "data/db/eda.duckdb"
DB_FILE = PROJECT / "data/db/vintage.duckdb"
TMP_DB_FILE = PROJECT / "data/db/vintage.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/vintage"

MAX_MONTHS = 120          # longest curve drawn: 10 years on book
FIRST_PAYMENT_LAG = 4     # months from the start of a vintage quarter to its last loans' first payment (cautious)
MIX_HORIZON = 24          # the mix comparison uses default within the first 24 months (built in eda)

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** `MAX_MONTHS = 120` limits the curves to 10 years. `FIRST_PAYMENT_LAG = 4` is the cautious gap between the start of a vintage's last
quarter (1 October) and the last loans' first payments: a vintage year is only drawn up to the age that *all* of its loans have
reached. `MIX_HORIZON = 24` matches the 24-month label built in `eda`.

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database and attach eda read-only as "source"
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{SOURCE_DB}' AS source (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM source.run_info").fetchall()[0][0])
print(f"T (last reporting month) = {T:%Y-%m}")
```

<details><summary>Output on the full data</summary>

```text
T (last reporting month) = 2026-06
```
</details>

**Explained.** Same open pattern: fresh temporary database, `eda` attached read-only, T read from `run_info`.

#### Cell 9 · markdown

> How many loans per vintage year.

#### Cell 10 · code

```python
# How many loans per vintage year
con.sql('''
    SELECT substring(orig_quarter, 1, 4) AS vintage_year, count(*) AS loans
    FROM source.loans
    GROUP BY vintage_year
    ORDER BY vintage_year
''').df()
```

<details><summary>Output on the full data</summary>

```text
vintage_year   loans
0          2016   50686
1          2017   41393
2          2018   38562
3          2019   53435
4          2020  117412
5          2021  122891
6          2022   47422
7          2023   27952
8          2024   31460
9          2025   32686
10         2026   13166
```
</details>

**Explained.** Sample sizes per vintage year. 2020 and 2021 are the biggest by far (refinance boom); 2026 has only the first half year.

#### Cell 11 · markdown

> ## 2. Cumulative default curves
>
> For each vintage we ask, month by month: **what share of the loans originally made has had its first default by now?**
>
> - Age is counted in months since the **first payment month**: month 1 is the first payment, month 24 is two years of payments.
> - Only the **first** default of each loan counts, so a loan that defaults twice is counted once.
> - The denominator is every loan the vintage started with. Loans that pay off early stay in it: they can no longer default,
>   so the curve flattens as a vintage pays down. That is what a lender sees on the original book.
>
> First: each loan's first default and how many months after the first payment it happened.

**Explained.** **Definitions that matter.** Age is counted from the *first payment month* (month 1 = first payment). Only the **first** default per
loan counts, so the curve measures "loans that have ever defaulted". The denominator is the original number of loans, and loans that
prepay stay in it. That is the lender's view of the original book: prepaid loans can no longer default, so curves flatten as vintages
pay down. (A hazard-rate view, which removes prepaid loans from the denominator, comes in 3.03.)

#### Cell 12 · code

```python
# First default of each loan, and its age in months since the first payment month
con.sql('''
    CREATE TEMP TABLE first_defaults AS
    SELECT l.loan_id,
           CAST(substring(l.orig_quarter, 1, 4) AS INTEGER)                 AS vintage_year,
           date_diff('month', l.first_payment_month, e.default_month) + 1   AS default_age
    FROM source.loans AS l
    JOIN source.default_episodes AS e ON e.loan_id = l.loan_id AND e.episode_no = 1
''')
con.sql("SELECT count(*) AS defaulted_loans, min(default_age) AS youngest, max(default_age) AS oldest FROM first_defaults").df()
```

<details><summary>Output on the full data</summary>

```text
defaulted_loans  youngest  oldest
0             9289         2     122
```
</details>

**Explained.** `episode_no = 1` picks the first episode per loan; `date_diff('month', first_payment_month, default_month) + 1` turns it into an age
where the first payment month is age 1. 9,289 defaulted loans; the youngest default at age 2 (an early payment default), the oldest
at 122 months.

#### Cell 13 · markdown

> A vintage year can only be drawn as far as its youngest loans have been watched.
> Loans from October-December reach their first payment by about February, so a vintage year is observed for
> (months from 1 October of that year to T) minus 4 months. The curve stops there.

#### Cell 14 · code

```python
# Loans per vintage year
con.sql('''
    CREATE TEMP TABLE vintage_sizes AS
    SELECT CAST(substring(orig_quarter, 1, 4) AS INTEGER) AS vintage_year,
           count(*) AS loans
    FROM source.loans
    GROUP BY vintage_year
''')
con.sql("SELECT * FROM vintage_sizes ORDER BY vintage_year").df()
```

<details><summary>Output on the full data</summary>

```text
vintage_year   loans
0           2016   50686
1           2017   41393
2           2018   38562
3           2019   53435
4           2020  117412
5           2021  122891
6           2022   47422
7           2023   27952
8           2024   31460
9           2025   32686
10          2026   13166
```
</details>

**Explained.** Loans per vintage year: the denominator of the curve.

#### Cell 15 · markdown

> How many months of age every loan in the vintage year has been observed for.

#### Cell 16 · code

```python
# How many months of age every loan in the vintage year has been observed for
con.sql(f'''
    CREATE TEMP TABLE vintage_reach AS
    SELECT *,
           least(date_diff('month', make_date(vintage_year, 10, 1), DATE '{T:%Y-%m-%d}') - {FIRST_PAYMENT_LAG},
                 {MAX_MONTHS}) AS months_observed
    FROM vintage_sizes
''')
con.sql("SELECT * FROM vintage_reach ORDER BY vintage_year").df()
```

<details><summary>Output on the full data</summary>

```text
vintage_year   loans  months_observed
0           2016   50686              112
1           2017   41393              100
2           2018   38562               88
3           2019   53435               76
4           2020  117412               64
5           2021  122891               52
6           2022   47422               40
7           2023   27952               28
8           2024   31460               16
9           2025   32686                4
10          2026   13166               -8
```
</details>

**Explained.** How far each vintage can be drawn: months from 1 October of the vintage year to T, minus the 4-month lag, capped at 120. 2016 can be
drawn to age 112, 2023 to 28, 2024 to 16. 2025 (4) and 2026 (−8) are too young to say anything; they appear with no or almost no
curve.

#### Cell 17 · markdown

> Now the curve itself: one row per vintage year and age, counting first defaults up to that age.
> `range(1, 121)` makes the ages 1 to 120.

**Explained.** `range(1, 121)` is DuckDB's table function producing the integers 1–120; `AS a(age)` names the column.

#### Cell 18 · code

```python
# Cumulative default curve: share of the vintage's loans that first defaulted at or before each age
con.sql(f'''
    CREATE TABLE vintage_curves AS
    SELECT v.vintage_year, a.age, v.loans,
           count(f.loan_id)           AS defaulted_loans,
           count(f.loan_id) / v.loans AS cumulative_default_rate
    FROM vintage_reach AS v
    CROSS JOIN range(1, {MAX_MONTHS} + 1) AS a(age)
    LEFT JOIN first_defaults AS f ON f.vintage_year = v.vintage_year AND f.default_age <= a.age
    WHERE a.age <= v.months_observed
    GROUP BY v.vintage_year, a.age, v.loans
    ORDER BY v.vintage_year, a.age
''')
vintage_curves = con.sql("SELECT * FROM vintage_curves").df()
vintage_curves.to_csv(OUTPUT_FOLDER / "vintage_curves.csv", index=False)
vintage_curves[vintage_curves["age"].isin([12, 24, 36, 60])]
```

<details><summary>Output on the full data</summary>

```text
vintage_year  age   loans  defaulted_loans  cumulative_default_rate
11           2016   12   50686               63                 0.001243
23           2016   24   50686              226                 0.004459
35           2016   36   50686              375                 0.007398
59           2016   60   50686              622                 0.012272
123          2017   12   41393               80                 0.001933
135          2017   24   41393              217                 0.005242
147          2017   36   41393              346                 0.008359
171          2017   60   41393              586                 0.014157
223          2018   12   38562               91                 0.002360
235          2018   24   38562              239                 0.006198
247          2018   36   38562              377                 0.009776
271          2018   60   38562              647                 0.016778
311          2019   12   53435              107                 0.002002
323          2019   24   53435              280                 0.005240
335          2019   36   53435              464                 0.008683
359          2019   60   53435       
... (truncated; full output in the notebook)
```
</details>

**Explained.** **The curve in one SQL statement.** `CROSS JOIN` builds every (vintage, age) pair; the `LEFT JOIN` attaches every first default with
`default_age <= age`; `count(f.loan_id)` therefore counts loans defaulted *by* that age. Dividing by the vintage's loan count gives
the cumulative default rate:

$$CD_v(a) = \frac{\#\{i \in v : \text{first default age}_i \le a\}}{n_v}$$

`WHERE a.age <= v.months_observed` stops each curve where the data stops. At age 24: 2016 0.45%, 2017 0.52%, 2018 0.62%, 2022 1.35%,
2023 1.57%.

#### Cell 19 · markdown

> Vintage years are ordered, so they share one colour from light (oldest) to dark (newest) instead of unrelated colours.

**Explained.** Ordered categories (years) get one colour family from light to dark rather than eight unrelated colours: the eye reads "newer =
darker" without a legend lookup.

#### Cell 20 · code

```python
# Chart: cumulative default curve per vintage year
vintage_years = sorted(vintage_curves["vintage_year"].unique())
colour_map = plt.get_cmap(SEQ_CMAP)
fig, ax = plt.subplots()
for number, year in enumerate(vintage_years):
    rows = vintage_curves[vintage_curves["vintage_year"] == year]
    shade = 0.45 + 0.55 * number / max(len(vintage_years) - 1, 1)  # light = older, dark = newer
    ax.plot(rows["age"], rows["cumulative_default_rate"] * 100, color=colour_map(shade))
    ax.text(rows["age"].iloc[-1] + 1, rows["cumulative_default_rate"].iloc[-1] * 100, str(year), fontsize=8, va="center")

at_24 = vintage_curves[vintage_curves["age"] == 24].sort_values("cumulative_default_rate")
ax.set_title(f"By month 24, the {at_24['vintage_year'].iloc[-1]} vintage has defaulted most "
             f"({at_24['cumulative_default_rate'].iloc[-1]:.2%} of loans)")
ax.set_xlabel("Months since first payment")
ax.set_ylabel("Loans that have defaulted (% of original loans)")
fig.savefig(OUTPUT_FOLDER / "cumulative_default_curves.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** `plt.get_cmap(SEQ_CMAP)` returns a function from [0, 1] to colours; `shade` maps the oldest vintage to 0.45 and the newest to 1.0.
Each curve is labelled at its end with `ax.text`. The title picks the vintage with the highest rate at age 24 from the data: 2023.

#### Cell 21 · markdown

> **Takeaway:** curves that rise faster at the same age mark weaker vintages; a curve that bends upward at a later age
> is usually the economy arriving (for example COVID in 2020), not the borrowers.

**Explained.** How to read curve shapes: a steeper slope at the same age is a weaker vintage; a kink at a particular calendar date across several
vintages (at different ages) is the economy.

#### Cell 22 · markdown

> ## 3. Monthly default rate over calendar time
>
> The vintage curves line loans up by **age**. The second view lines them up by **calendar month**:
> of the loans that were performing last month, what share started a default this month?
>
> - **At risk** in month M: the loan reported in month M - 1, had not left the data, and was not inside an open default episode.
> - **New default** in month M: a default episode that starts in month M for a loan that was at risk.
>
> The number at risk matters: a rate from 2,000 loans is far less certain than one from 200,000, so it is drawn under the rate.
> First, the months each loan spends inside an open default episode (from the default month to the month before its cure).

**Explained.** The calendar view. **At risk** in month M: reported in M − 1, not exited, not in an open default. **New default**: an episode starts
in M. This is a discrete-time hazard rate, the same quantity a collections MI pack calls "monthly roll to 90+".

#### Cell 23 · code

```python
# Months inside an open default episode
con.sql('''
    CREATE TEMP TABLE months_in_default AS
    SELECT m.loan_id, m.period_month
    FROM source.loan_months AS m
    JOIN source.default_episodes AS e
      ON e.loan_id = m.loan_id
     AND m.period_month >= e.default_month
     AND (e.cure_month IS NULL OR m.period_month < e.cure_month)
''')
print(f"Loan-months inside a default episode: {con.sql('SELECT count(*) FROM months_in_default').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Loan-months inside a default episode: 108,061
```
</details>

**Explained.** Same expansion of episodes into months as in 1.01.

#### Cell 24 · markdown

> Loans at risk: performing last month, so they can start a default this month (one row per loan and month at risk).

#### Cell 25 · code

```python
# Loans at risk: performing last month, so they can start a default this month (one row per loan and month at risk)
con.sql('''
    CREATE TEMP TABLE at_risk AS
    SELECT m.loan_id, (m.period_month + INTERVAL 1 MONTH)::DATE AS risk_month
    FROM source.loan_months AS m
    LEFT JOIN months_in_default AS d ON d.loan_id = m.loan_id AND d.period_month = m.period_month
    WHERE d.loan_id IS NULL                -- not in default last month
      AND m.zero_balance_code IS NULL      -- had not left the data
''')
print(f"Loan-months at risk: {con.sql('SELECT count(*) FROM at_risk').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Loan-months at risk: 26,102,617
```
</details>

**Explained.** For every loan-month that is performing and not exited, the loan is at risk in the **next** month (`period_month + 1 month`). The
`LEFT JOIN ... WHERE d.loan_id IS NULL` anti-join removes months in default. 26.1 million loan-months at risk.

#### Cell 26 · markdown

> Monthly default rate: new defaults among the loans at risk, per calendar month up to T.

#### Cell 27 · code

```python
# Monthly default rate: new defaults among the loans at risk, per calendar month up to T
con.sql(f'''
    CREATE TABLE monthly_default_rate AS
    SELECT r.risk_month AS month,
           count(*)          AS loans_at_risk,
           count(e.loan_id)  AS new_defaults,
           count(e.loan_id) / count(*) AS default_rate
    FROM at_risk AS r
    LEFT JOIN source.default_episodes AS e ON e.loan_id = r.loan_id AND e.default_month = r.risk_month
    WHERE r.risk_month <= DATE '{T:%Y-%m-%d}'
    GROUP BY r.risk_month
    ORDER BY r.risk_month
''')
monthly = con.sql("SELECT * FROM monthly_default_rate").df()
monthly.tail(6)
```

<details><summary>Output on the full data</summary>

```text
month  loans_at_risk  new_defaults  default_rate
119 2026-01-01         338316           228      0.000674
120 2026-02-01         339358           215      0.000634
121 2026-03-01         339622           196      0.000577
122 2026-04-01         339583           198      0.000583
123 2026-05-01         340360           177      0.000520
124 2026-06-01         340958           196      0.000575
```
</details>

**Explained.** Joins each at-risk row to an episode starting in that month. `count(e.loan_id)` counts only matched rows (NULLs are not counted).
June 2026: 196 new defaults out of 340,958 loans at risk = 0.0575% a month, roughly 0.7% annualised.

#### Cell 28 · markdown

> Each monthly rate gets a **95% Wilson interval** (the range the true rate plausibly lies in, given the number at risk).
> The same loans appear month after month, so neighbouring months are not independent; the interval is for one month on its own.

#### Cell 29 · code

```python
# 95% Wilson interval per month
monthly["ci_low"], monthly["ci_high"] = proportion_confint(monthly["new_defaults"], monthly["loans_at_risk"], method="wilson")
monthly.to_csv(OUTPUT_FOLDER / "monthly_default_rate.csv", index=False)

peak = monthly.loc[monthly["default_rate"].idxmax()]
print(f"Highest monthly rate: {peak['default_rate']:.3%} in {peak['month']:%Y-%m} "
      f"(95% CI {peak['ci_low']:.3%} to {peak['ci_high']:.3%}, {int(peak['loans_at_risk']):,} loans at risk)")
```

<details><summary>Output on the full data</summary>

```text
Highest monthly rate: 0.072% in 2024-12 (95% CI 0.064% to 0.082%, 329,721 loans at risk)
```
</details>

**Explained.** Wilson intervals per month (independence across months is not assumed: each month's interval stands alone). The peak month is
**December 2024 at 0.072%** a month, not COVID: COVID months show low rates because forbearance kept relief borrowers out of default.

#### Cell 30 · markdown

> Chart: monthly default rate (top) and loans at risk (bottom), same time axis.

#### Cell 31 · code

```python
# Chart: monthly default rate (top) and loans at risk (bottom), same time axis
fig, (top, bottom) = plt.subplots(2, 1, figsize=(10, 6), sharex=True, gridspec_kw={"height_ratios": [2, 1]})
top.fill_between(monthly["month"], monthly["ci_low"] * 100, monthly["ci_high"] * 100, color=COLORS[0], alpha=0.2, linewidth=0)
top.plot(monthly["month"], monthly["default_rate"] * 100, color=COLORS[0])
top.axvspan(pd.Timestamp("2020-04-01"), pd.Timestamp("2021-12-01"), color="#e7e7e7", zorder=0)
top.text(pd.Timestamp("2020-05-01"), top.get_ylim()[1] * 0.92, "COVID forbearance", fontsize=8, color="#666666")
top.set_ylabel("New defaults (% of loans at risk)")
top.set_title(f"The monthly default rate peaked in {peak['month']:%b %Y}; shaded band = 95% interval")
bottom.bar(monthly["month"], monthly["loans_at_risk"] / 1000, width=25, color="#c2c2c2")
bottom.set_ylabel("Loans at risk (thousands)")
bottom.set_xlabel("Calendar month")
fig.savefig(OUTPUT_FOLDER / "monthly_default_rate.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Two stacked panels with a shared x-axis and 2:1 heights. `fill_between` draws the interval band, `axvspan` shades the forbearance
period. The lower panel shows how many loans are at risk: the 2020–21 boom more than doubled it.

#### Cell 32 · markdown

> **Takeaway:** the rate only counts 90+ days past due outside forbearance, so missed payments during relief do not show up as defaults
> while the relief lasts; they surface when plans end and payments restart (late 2021). The band widens as the book pays down and fewer loans are at risk.

**Explained.** Important for interpretation: forbearance hides defaults while the relief lasts. The rate rises when plans end (late 2021, early
2022), and keeps rising through 2023–24 as the 2022–23 vintages season.

#### Cell 33 · markdown

> ## 4. Borrowers or economy? Mix versus actual
>
> The idea, as an underwriter would put it: **if this vintage's borrowers had behaved like the average borrower with the same
> credit score and LTV, how many would have defaulted?** That number is the vintage's **expected** default rate from its mix.
>
> 1. Pool every loan whose first 24 months are fully observed, and work out the 24-month default rate in each
>    (credit score band x LTV band) cell. Loans with a missing score or LTV get their own "missing" band.
> 2. Give every loan its cell's rate. A vintage's expected rate is the average over its loans.
> 3. Compare with what actually happened.
>
> If actual is above expected, the borrowers alone do not explain it: the economy (or something else not in the cells) made it worse.
> If they match, the vintage's result is explained by who it lent to.
>
> $$\text{expected}_v = \frac{1}{n_v}\sum_{i \in v} \hat p_{\,\text{cell}(i)}, \qquad
> \hat p_{\,c} = \frac{\text{defaults in cell } c}{\text{loans in cell } c}\ \text{(all vintages pooled)}$$

**Explained.** **Mix-adjusted (indirect standardisation).** This is the same idea epidemiologists use to compare death rates across regions with
different age mixes. Pool all vintages, estimate a default rate per FICO × LTV cell, and apply those rates to each vintage's own mix:

$$\text{expected}_v = \frac{1}{n_v}\sum_{i \in v} \hat p_{\,\text{cell}(i)}, \qquad \text{ratio}_v = \frac{\text{actual}_v}{\text{expected}_v}$$

A ratio above 1 means the vintage did worse than its borrowers explain. Limits: only FICO and LTV are in the cells, so DTI, loan
purpose or payment shock are part of "the environment" here.

#### Cell 34 · code

```python
# Loans with a fully observed 24-month window, with missing bands given their own label
con.sql('''
    CREATE TEMP TABLE observed_loans AS
    SELECT loan_id, orig_quarter,
           coalesce(fico_band, '0: missing') AS fico_band,
           coalesce(ltv_band, '0: missing')  AS ltv_band,
           default_24m
    FROM source.loans
    WHERE observed_24m
''')
con.sql("SELECT count(*) AS loans, sum(default_24m::INT) AS defaults FROM observed_loans").df()
```

<details><summary>Output on the full data</summary>

```text
loans  defaults
0  511367    3149.0
```
</details>

**Explained.** Only loans with a fully observed 24-month window. Missing bands get an explicit `'0: missing'` label so those loans are not silently
dropped by the join.

#### Cell 35 · markdown

> Step 1: pooled 24-month default rate per credit score x LTV cell.

#### Cell 36 · code

```python
# Step 1: pooled 24-month default rate per credit score x LTV cell
con.sql('''
    CREATE TABLE cell_rates AS
    SELECT fico_band, ltv_band, count(*) AS loans, sum(default_24m::INT) AS defaults,
           avg(default_24m::INT) AS cell_default_rate
    FROM observed_loans
    GROUP BY fico_band, ltv_band
    ORDER BY fico_band, ltv_band
''')
cell_rates = con.sql("SELECT * FROM cell_rates").df()
cell_rates.pivot_table(index="fico_band", columns="ltv_band", values="cell_default_rate").round(4)
```

<details><summary>Output on the full data</summary>

```text
ltv_band    0: missing  1: <=60  2: 61-70  3: 71-80  4: 81-90  5: 91-95  \
fico_band                                                                 
0: missing         NaN   0.0000    0.0000    0.0000    0.0000    0.0000   
1: <620            NaN   0.0502    0.0469    0.0643    0.1000    0.1500   
2: 620-659         NaN   0.0243    0.0238    0.0274    0.0396    0.0331   
3: 660-699         NaN   0.0116    0.0114    0.0136    0.0211    0.0236   
4: 700-739         NaN   0.0047    0.0057    0.0073    0.0090    0.0128   
5: 740-779         0.0   0.0021    0.0023    0.0029    0.0038    0.0056   
6: 780+            0.0   0.0011    0.0013    0.0015    0.0021    0.0030   

ltv_band    6: >95  
fico_band           
0: missing     NaN  
1: <620     0.1277  
2: 620-659  0.0534  
3: 660-699  0.0348  
4: 700-739  0.0193  
5: 740-779  0.0099  
6: 780+     0.0081
```
</details>

**Explained.** `avg(default_24m::INT)` is the cell default rate. The pivot is a classic risk grid: rates rise down the rows (lower FICO) and across
the columns (higher LTV). FICO < 620 with LTV > 95%: 12.8%; FICO 780+ with LTV ≤ 60%: 0.11%, a 100-fold range.

#### Cell 37 · markdown

> Steps 2 and 3: expected defaults from the mix vs actual defaults, per vintage quarter.

#### Cell 38 · code

```python
# Steps 2 and 3: expected defaults from the mix vs actual defaults, per vintage quarter
con.sql('''
    CREATE TABLE mix_vs_actual AS
    SELECT o.orig_quarter,
           count(*)                   AS loans,
           sum(o.default_24m::INT)    AS actual_defaults,
           sum(c.cell_default_rate)   AS expected_defaults
    FROM observed_loans AS o
    JOIN cell_rates AS c ON c.fico_band = o.fico_band AND c.ltv_band = o.ltv_band
    GROUP BY o.orig_quarter
    ORDER BY o.orig_quarter
''')
mix = con.sql("SELECT * FROM mix_vs_actual").df()
mix["actual_rate"] = mix["actual_defaults"] / mix["loans"]
mix["expected_rate"] = mix["expected_defaults"] / mix["loans"]
mix["actual_vs_expected"] = mix["actual_rate"] / mix["expected_rate"]  # above 1: worse than the mix explains
mix["ci_low"], mix["ci_high"] = proportion_confint(mix["actual_defaults"], mix["loans"], method="wilson")
mix.to_csv(OUTPUT_FOLDER / "mix_vs_actual.csv", index=False)
mix
```

<details><summary>Output on the full data</summary>

```text
orig_quarter  loans  actual_defaults  expected_defaults  actual_rate  \
0        2016Q1   9255             46.0          63.928306     0.004970   
1        2016Q2  12946             60.0          88.002704     0.004635   
2        2016Q3  14324             57.0          90.302900     0.003979   
3        2016Q4  14161             63.0          88.411555     0.004449   
4        2017Q1   8718             43.0          62.117142     0.004932   
5        2017Q2  10118             58.0          76.318056     0.005732   
6        2017Q3  11754             62.0          84.855671     0.005275   
7        2017Q4  10803             54.0          79.081875     0.004999   
8        2018Q1   8904             64.0          62.695594     0.007188   
9        2018Q2  10935             66.0          81.282412     0.006036   
10       2018Q3  10100             58.0          75.529412     0.005743   
11       2018Q4   8623             51.0          63.406665     0.005914   
12       2019Q1   8396             47.0          59.694125     0.005598   
13       2019Q2  12415             56.0          85.593209     0.004511   
14       2019Q3  16267             79.0         100.544371     0.004856   
15 
... (truncated; full output in the notebook)
```
</details>

**Explained.** Sum of cell rates over a vintage's loans = expected defaults; compared with actual defaults, plus a Wilson interval on the actual
rate. Worst quarters: 2023Q4 (2.57×), 2022Q4 (2.40×), 2023Q3 (2.34×); best: 2021Q1 (0.52×), 2020Q2 (0.56×), 2020Q4 (0.57×).

#### Cell 39 · markdown

> Chart: expected (from the mix) vs actual 24-month default rate per vintage quarter.

#### Cell 40 · code

```python
# Chart: expected (from the mix) vs actual 24-month default rate per vintage quarter
positions = range(len(mix))
actual = mix["actual_rate"] * 100
errors = [actual - mix["ci_low"] * 100, mix["ci_high"] * 100 - actual]
fig, ax = plt.subplots(figsize=(max(6, len(mix) * 0.45), 5))
ax.bar([p - 0.2 for p in positions], mix["expected_rate"] * 100, width=0.4, color="#c2c2c2", label="expected from borrower mix")
ax.bar([p + 0.2 for p in positions], actual, width=0.4, color=COLORS[0], label="actual (95% Wilson interval)")
ax.errorbar([p + 0.2 for p in positions], actual, yerr=np.clip(errors, 0, None), fmt="none", ecolor="#191919", capsize=3, linewidth=1)
ax.set_xticks(list(positions), mix["orig_quarter"], rotation=90)
worst = mix.loc[mix["actual_vs_expected"].idxmax()]
ax.set_title(f"{worst['orig_quarter']} defaulted {worst['actual_vs_expected']:.1f}x what its borrower mix predicts")
ax.set_xlabel("Vintage quarter")
ax.set_ylabel("Default within 24 months (% of loans)")
ax.legend(loc="upper left")
fig.savefig(OUTPUT_FOLDER / "mix_vs_actual.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Grouped bars: grey = expected from mix, blue = actual with its Wilson interval (`errorbar` with `fmt="none"` draws only the whiskers).
Bars are offset by ±0.2 so the two sit side by side. The title is computed from the worst quarter.

#### Cell 41 · markdown

> **Takeaway:** where the blue bar's interval sits clearly above the grey bar, the economy (not the borrowers) drove the extra defaults;
> where it sits below, conditions were kinder than the mix suggests, as with vintages whose first two years fell in the forbearance period.

**Explained.** The economic story: 2020–21 loans benefited from forbearance and a booming house market (equity cushions); 2022–24 loans were
written at the top of the house-price cycle with a sharp rise in rates and living costs. Same borrower quality on paper, very
different outcomes. This is exactly why IFRS 9 needs forward-looking information: past cohorts do not predict a changed environment.

#### Cell 42 · markdown

> ## 5. Checks
>
> **Check 1: a cumulative curve never falls.** A loan that has defaulted stays counted, so each month's rate must be at least the month before.

#### Cell 43 · code

```python
# Check 1: count curve points lower than the point before (expected 0)
falling = con.sql('''
    SELECT count(*) FROM (
        SELECT cumulative_default_rate,
               lag(cumulative_default_rate) OVER (PARTITION BY vintage_year ORDER BY age) AS previous_rate
        FROM vintage_curves)
    WHERE cumulative_default_rate < previous_rate
''').fetchall()[0][0]

print(f"Curve points below the previous month: expected 0, got {falling}")
check_results.append(["curves never fall", 0, falling, falling == 0])
assert falling == 0, "A cumulative curve falls"
```

<details><summary>Output on the full data</summary>

```text
Curve points below the previous month: expected 0, got 0
```
</details>

**Explained.** A cumulative curve cannot fall; `lag()` compares every point with the previous one. 0 falls.

#### Cell 44 · markdown

> **Check 2: the curve agrees with eda.** At age 24, a vintage's defaulted loans must equal the loans eda flagged as defaulting within 24 months.

#### Cell 45 · code

```python
# Check 2: defaulted loans at age 24 = loans with default_24m in eda, per vintage year
agreement = con.sql('''
    SELECT c.vintage_year, c.defaulted_loans AS curve_at_24, count(*) FILTER (WHERE l.default_24m) AS eda_default_24m
    FROM vintage_curves AS c
    JOIN source.loans AS l ON CAST(substring(l.orig_quarter, 1, 4) AS INTEGER) = c.vintage_year
    WHERE c.age = 24
    GROUP BY c.vintage_year, c.defaulted_loans
''').df()
mismatches = int((agreement["curve_at_24"] != agreement["eda_default_24m"]).sum())

print(agreement.to_string(index=False))
print(f"Vintage years where they differ: expected 0, got {mismatches}")
check_results.append(["curve at 24 = eda default_24m", 0, mismatches, mismatches == 0])
assert mismatches == 0, "Curve and eda disagree at age 24"
```

<details><summary>Output on the full data</summary>

```text
vintage_year  curve_at_24  eda_default_24m
         2017          217              217
         2016          226              226
         2019          280              280
         2021          583              583
         2018          239              239
         2023          440              440
         2020          366              366
         2022          638              638
Vintage years where they differ: expected 0, got 0
```
</details>

**Explained.** Cross-notebook consistency: the curve at age 24 must equal `eda`'s `default_24m` count per vintage. Two independent pieces of code
agree exactly (e.g. 2022: 638 = 638).

#### Cell 46 · markdown

> **Check 3: the mix method adds up.** Expected defaults summed over all vintages must equal actual defaults summed over all vintages,
> because the cell rates were built from exactly those loans.

#### Cell 47 · code

```python
# Check 3: total expected defaults = total actual defaults
total_expected = round(float(mix["expected_defaults"].sum()), 6)
total_actual = int(mix["actual_defaults"].sum())

print(f"Total expected defaults: {total_expected:,.6f}; total actual defaults: {total_actual:,}")
passed = abs(total_expected - total_actual) < 1e-6
check_results.append(["expected total = actual total", total_actual, total_expected, passed])
assert passed, "Mix totals do not add up"
```

<details><summary>Output on the full data</summary>

```text
Total expected defaults: 3,149.000000; total actual defaults: 3,149
```
</details>

**Explained.** An arithmetic identity of indirect standardisation: because the cell rates were estimated on exactly these loans, total expected =
total actual (3,149). If it did not add up, a loan would have been dropped or double counted in the join.

#### Cell 48 · markdown

> Check 4: every new default in the monthly rate is a real episode start, and no month has zero loans at risk.

#### Cell 49 · code

```python
# Check 4: every new default in the monthly rate is a real episode start, and no month has zero loans at risk
monthly_defaults = int(monthly["new_defaults"].sum())
all_episodes = con.sql(f"SELECT count(*) FROM source.default_episodes WHERE default_month <= DATE '{T:%Y-%m-%d}'").fetchall()[0][0]
empty_months = int((monthly["loans_at_risk"] == 0).sum())

print(f"New defaults in the monthly rate: {monthly_defaults:,} (cannot exceed the {all_episodes:,} episodes)")
print(f"Months with nobody at risk: expected 0, got {empty_months}")
passed = monthly_defaults <= all_episodes and empty_months == 0
check_results.append(["monthly rate numerator and denominator", f"<= {all_episodes} and 0 empty", f"{monthly_defaults} and {empty_months}", passed])
assert passed, "Monthly default rate is inconsistent"
```

<details><summary>Output on the full data</summary>

```text
New defaults in the monthly rate: 10,424 (cannot exceed the 10,425 episodes)
Months with nobody at risk: expected 0, got 0
```
</details>

**Explained.** 10,424 new defaults in the monthly rate vs 10,425 episodes: the difference of one is explained in the next markdown cell (an episode
with no performing month before it).

#### Cell 50 · markdown

> The gap between the two numbers in check 4 is episodes whose loan did not report as performing in the month before
> (for example a loan first seen already 90+ days past due). Those cannot enter a rate that needs a month at risk.

#### Cell 51 · markdown

> ## 6. Save

#### Cell 52 · code

```python
# Copy the run details and list the saved tables
con.sql("CREATE TABLE run_info AS SELECT * FROM source.run_info")
con.sql("CREATE TABLE monthly_default_rate_ci AS SELECT * FROM monthly")
expected_tables = ["cell_rates", "mix_vs_actual", "monthly_default_rate", "monthly_default_rate_ci", "run_info", "vintage_curves"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())

print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['cell_rates', 'mix_vs_actual', 'monthly_default_rate', 'monthly_default_rate_ci', 'run_info', 'vintage_curves']
Actual tables:   ['cell_rates', 'mix_vs_actual', 'monthly_default_rate', 'monthly_default_rate_ci', 'run_info', 'vintage_curves']
```
</details>

**Explained.** Saves the curves, the monthly rate with intervals, the cell rates and mix comparison. `vintage_curves` is read later by 4.01 staging.

#### Cell 53 · markdown

> All check results in one table.

#### Cell 54 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 5 of 5

                                    check  \
0                       curves never fall   
1           curve at 24 = eda default_24m   
2           expected total = actual total   
3  monthly rate numerator and denominator   
4                            saved tables   

                                            expected  \
0                                                  0   
1                                                  0   
2                                               3149   
3                               <= 10425 and 0 empty   
4  [cell_rates, mix_vs_actual, monthly_default_ra...   

                                              actual  passed  
0                                                  0    True  
1                                                  0    True  
2                                             3149.0    True  
3                                        10424 and 0    True  
4  [cell_rates, mix_vs_actual, monthly_default_ra...    True
```
</details>

**Explained.** 5 of 5 checks passed.

#### Cell 55 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 56 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\vintage.duckdb
Run time: 0.1 minutes
```
</details>

## What to take away

- Same age, different vintages: 2022–23 loans defaulted 2.5–3× as often in their first 24 months as 2016–19 loans.
- Mix explains little of it: 2022–24 quarters ran at 2.1–2.6× their FICO × LTV expectation; 2020–21 at about 0.5×.
- The monthly default rate peaked in December 2024, not during COVID: forbearance moved the losses in time.
- The curves' shape (how the 12-month default rate changes with age) is reused for the age-matched SICR test in 4.01.


---

# 2.02 Roll rates

*Notebook:* `notebooks/2_portfolio_analysis/02_roll_rates.ipynb` · 49 cells

**What this notebook is for.** Roll rates are the collections team's daily language: of the accounts 30 days past due this month,
how many roll to 60 next month, how many cure, how many pay off? Put every such move into a table and you have a **transition
matrix**: row = state this month, column = state next month, each row summing to 100%.

This notebook builds those matrices for three periods (before COVID, COVID relief April 2020–December 2021, after COVID), pulls out
the headline roll and cure rates, follows every forbearance entry 12 months forward to see what relief actually hid, and saves
monthly transition counts that the lifetime PD (3.03) turns into a Markov chain.

**The state space** (one state per loan-month, in priority order): 1 current, 2 30 DPD, 3 60 DPD, 4 90+ DPD, 5 forbearance, and three
absorbing exits: 6 prepaid, 7 loss event, 8 other exit. Absorbing means "nothing moves out": once a loan has prepaid it is gone.

**Why the matrix matters.** A one-month matrix $P$ contains the whole future of the book under the Markov assumption ("next month
depends only on this month's state"): the $h$-month matrix is $P^h$, and the probability of reaching default within $h$ months can be
read off it. That is exactly how 3.03 builds the lifetime PD.

**Full-data headline results.** Before COVID, 98.75% of current loans stay current next month and 0.36% roll to 30 DPD. A 30-DPD
loan cures next month 55% of the time; a 60-DPD loan rolls to 90+ 28% of the time; a 90+ loan stays 90+ 74% of the time. After COVID
the 30 → 60 roll rose from 11.0% to 12.8% and the 30-day cure fell from 54.5% to 45.6%: delinquencies are stickier. Of 29,372
forbearance entries followed for 12 months, 51% were current again, 16% had paid off, and 6.5% were 90+ DPD or had a loss.

## Cell by cell

#### Cell 1 · markdown

> # 2.02 Roll rates
>
> **Question:** once a payment is missed, how often does it get worse, and how often does it cure?
>
> Collections teams think in **roll rates**: of the loans 30 days past due this month, how many are 60 days past due next month
> (rolled forward), how many are current again (cured), and how many stay where they are? The full picture is a
> **transition matrix**: one row per state this month, one column per state next month, each row adding up to 100%.
>
> This notebook:
> 1. gives every loan-month one **state** (current, 30, 60, 90+ days past due, forbearance, or an exit),
> 2. counts month-to-month moves between states and turns them into transition matrices before, during and after COVID,
> 3. pulls out the roll-forward and cure rates with 95% intervals,
> 4. follows loans that entered **forbearance**: where were they 12 months later?
> 5. saves monthly transition counts for the lifetime PD notebook.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths and the period boundaries
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

SOURCE_DB = PROJECT / "data/db/eda.duckdb"
DB_FILE = PROJECT / "data/db/roll_rates.duckdb"
TMP_DB_FILE = PROJECT / "data/db/roll_rates.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/roll_rates"

# Periods, by the month a move lands in: COVID payment relief ran from April 2020 to the end of 2021
COVID_START, COVID_END = "2020-04-01", "2021-12-01"
FORBEARANCE_FOLLOW_UP = 12  # months after entering forbearance at which we look at the loan again

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** `COVID_START` / `COVID_END` split moves into three periods by the month the move lands in. `FORBEARANCE_FOLLOW_UP = 12` is how far
after entry we look.

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database and attach eda read-only as "source"
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{SOURCE_DB}' AS source (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM source.run_info").fetchall()[0][0])
print(f"T (last reporting month) = {T:%Y-%m}")
```

<details><summary>Output on the full data</summary>

```text
T (last reporting month) = 2026-06
```
</details>

#### Cell 9 · markdown

> ## 2. One state per loan-month
>
> The rules are applied in this order, so each month gets exactly one state:
>
> | State | Rule |
> | --- | --- |
> | 6 prepaid | zero-balance code `01` (paid off or refinanced) |
> | 7 loss event | zero-balance code `02`, `03`, `09`, `15` (third-party sale, short sale or charge-off, REO sale, note sale) |
> | 8 other exit | any other zero-balance code (`16` reperforming-loan sale, `96` repurchase) |
> | 5 forbearance | borrower assistance plan `F`/`R`/`T` or disaster delinquency `Y` |
> | 1 current | status `00` |
> | 2 30 dpd | status `01` (30-59 days past due) |
> | 3 60 dpd | status `02` (60-89 days past due) |
> | 4 90+ dpd | status `03` or more, or `RA` (REO acquisition) |
>
> Status `XX` (not available) gets no state, so moves into or out of it are not counted.
> States 6 to 8 are **exits**: the loan leaves the data, so nothing moves out of them.
> The number in front of each state keeps them in order in tables and charts.

**Explained.** **Order of the rules = priority.** A month with zero-balance code 01 is "prepaid" even if its status says something else; a
forbearance month is "forbearance" even if it is 60 days past due. Status `XX` gets no state at all, so moves into or out of an
unknown month are not invented. The number prefix keeps states in the right order in every table.

#### Cell 10 · code

```python
# Give every loan-month its state
con.sql('''
    CREATE TEMP TABLE loan_states AS
    SELECT loan_id, period_month,
           CASE WHEN zero_balance_code = '01' THEN '6 prepaid'
                WHEN zero_balance_code IN ('02', '03', '09', '15') THEN '7 loss event'
                WHEN zero_balance_code IS NOT NULL THEN '8 other exit'
                WHEN delinquency_status = 'XX' THEN NULL
                WHEN is_forbearance THEN '5 forbearance'
                WHEN delinquency_status = '00' THEN '1 current'
                WHEN delinquency_status = '01' THEN '2 30 dpd'
                WHEN delinquency_status = '02' THEN '3 60 dpd'
                ELSE '4 90+ dpd' END AS state
    FROM source.loan_months
''')
con.sql("SELECT state, count(*) AS loan_months FROM loan_states GROUP BY state ORDER BY state").df()
```

<details><summary>Output on the full data</summary>

```text
state  loan_months
0      1 current     25760109
1       2 30 dpd       164791
2       3 60 dpd        30657
3      4 90+ dpd        50653
4  5 forbearance       181285
5      6 prepaid       230974
6   7 loss event          528
7   8 other exit         1784
8            NaN        21186
```
</details>

**Explained.** A single `CASE` assigns one state per loan-month. 25.8 million current months; 165k at 30 DPD; 31k at 60; 51k at 90+; 181k in
forbearance; 231k prepaid exits; 528 loss events; 21k `XX` months with no state.

#### Cell 11 · markdown

> ## 3. Month-to-month moves
>
> A **move** (transition) is a loan's state in one month and its state in the next calendar month.
> `lag(state)` reads the loan's state from the row before. We keep a move only if the two rows really are consecutive months,
> both have a state, and the loan had not already left the data.

**Explained.** `lag(state)` = the loan's state in the previous row. A move is only real if the previous row is the previous calendar month, both
months have a state, and the loan had not already left.

#### Cell 12 · code

```python
# Pair each month with the loan's previous row
con.sql('''
    CREATE TEMP TABLE paired_months AS
    SELECT loan_id,
           lag(period_month) OVER by_month AS from_month,
           lag(state) OVER by_month        AS from_state,
           period_month                    AS to_month,
           state                           AS to_state
    FROM loan_states
    WINDOW by_month AS (PARTITION BY loan_id ORDER BY period_month)
''')
print(f"Rows paired: {con.sql('SELECT count(*) FROM paired_months').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Rows paired: 26,441,967
```
</details>

**Explained.** `WINDOW by_month AS (PARTITION BY loan_id ORDER BY period_month)` defines the per-loan time order once; both `lag` calls use it.

#### Cell 13 · markdown

> Keep real one-month moves out of a non-exit state, and label the period of the month the move lands in.

#### Cell 14 · code

```python
# Keep real one-month moves out of a non-exit state, and label the period of the month the move lands in
con.sql(f'''
    CREATE TEMP TABLE transitions AS
    SELECT loan_id, from_month, to_month, from_state, to_state,
           CASE WHEN to_month < DATE '{COVID_START}' THEN '1 before COVID'
                WHEN to_month <= DATE '{COVID_END}' THEN '2 COVID relief'
                ELSE '3 after COVID' END AS period
    FROM paired_months
    WHERE from_month = (to_month - INTERVAL 1 MONTH)::DATE   -- consecutive calendar months
      AND from_state IS NOT NULL AND to_state IS NOT NULL    -- no XX on either side
      AND from_state < '6'                                   -- the loan had not left the data
''')
con.sql("SELECT period, count(*) AS moves, min(to_month) AS first_month, max(to_month) AS last_month FROM transitions GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
period     moves first_month last_month
0  1 before COVID   4116749  2016-02-01 2020-03-01
1  2 COVID relief   4468042  2020-04-01 2021-12-01
2   3 after COVID  17261091  2022-01-01 2026-06-01
```
</details>

**Explained.** The three filters in the `WHERE` are the definition of a valid move. `from_state < '6'` works because states are labelled `'1 ...'`
to `'8 ...'` and text compares character by character: anything starting with 1–5 is a live state. 4.1 million moves before COVID,
4.5 million during, 17.3 million after.

#### Cell 15 · markdown

> ### Transition matrices
>
> Count the moves per period and starting state, then divide by the row total, so each row reads
> "of the loans in this state, the share that was in each state one month later".

**Explained.** **Transition matrix.** Count moves from state $i$ to state $j$, divide by all moves out of $i$:

$$\hat p_{ij} = \frac{n_{ij}}{\sum_k n_{ik}}$$

This is the maximum-likelihood estimate of a Markov chain's transition probabilities.

#### Cell 16 · code

```python
# Count moves per period, from-state and to-state, and turn counts into row shares
con.sql('''
    CREATE TABLE transition_matrix AS
    SELECT period, from_state, to_state,
           count(*) AS moves,
           count(*) / sum(count(*)) OVER (PARTITION BY period, from_state) AS share
    FROM transitions
    GROUP BY period, from_state, to_state
    ORDER BY period, from_state, to_state
''')
matrix = con.sql("SELECT * FROM transition_matrix").df()
matrix[matrix["period"] == "1 before COVID"].pivot_table(index="from_state", columns="to_state", values="share", fill_value=0).round(4)
```

<details><summary>Output on the full data</summary>

```text
to_state       1 current  2 30 dpd  3 60 dpd  4 90+ dpd  5 forbearance  \
from_state                                                               
1 current         0.9875    0.0036    0.0000     0.0000         0.0002   
2 30 dpd          0.5452    0.3105    0.1105     0.0009         0.0175   
3 60 dpd          0.2139    0.1324    0.2867     0.2817         0.0684   
4 90+ dpd         0.0670    0.0174    0.0268     0.7382         0.1181   
5 forbearance     0.1644    0.0196    0.0212     0.0703         0.7156   

to_state       6 prepaid  7 loss event  8 other exit  
from_state                                            
1 current         0.0086        0.0000        0.0001  
2 30 dpd          0.0149        0.0000        0.0005  
3 60 dpd          0.0161        0.0003        0.0006  
4 90+ dpd         0.0193        0.0127        0.0005  
5 forbearance     0.0080        0.0002        0.0006
```
</details>

**Explained.** `count(*) / sum(count(*)) OVER (PARTITION BY period, from_state)` divides each cell's count by its row total in one pass: a window
function on top of a `GROUP BY` result. Reading the pre-COVID matrix:
- current → current 98.75%, → 30 DPD 0.36%, → prepaid 0.86% (monthly payoff speed: about 10% a year);
- 30 DPD → current 54.5%, → 60 DPD 11.1%;
- 60 DPD → 90+ 28.2%, → current 21.4%;
- 90+ → stays 73.8%, → loss event 1.27% a month;
- forbearance → stays 71.6%, → current 16.4%.

#### Cell 17 · markdown

> Chart: one heatmap per period (rows = state this month, columns = state next month).

#### Cell 18 · code

```python
# Chart: one heatmap per period (rows = state this month, columns = state next month)
periods = sorted(matrix["period"].unique())
all_states = sorted(set(matrix["from_state"]) | set(matrix["to_state"]))
fig, axes = plt.subplots(1, len(periods), figsize=(6 * len(periods), 5.5), sharey=True)
for ax, period in zip(axes, periods):
    table = matrix[matrix["period"] == period].pivot_table(index="from_state", columns="to_state", values="share", fill_value=0)
    table = table.reindex(columns=all_states, fill_value=0)
    ax.imshow(table.values * 100, cmap=SEQ_CMAP, vmin=0, vmax=100, aspect="auto")
    for row in range(table.shape[0]):
        for column in range(table.shape[1]):
            value = table.values[row, column] * 100
            ax.text(column, row, f"{value:.1f}", ha="center", va="center", fontsize=7, color="white" if value > 60 else "#191919")
    ax.set_xticks(range(len(all_states)), [s[2:] for s in all_states], rotation=60, ha="right")
    ax.set_yticks(range(len(table.index)), [s[2:] for s in table.index])
    ax.set_title(period[2:], fontsize=10)
    ax.set_xlabel("State next month")
    ax.grid(False)
axes[0].set_ylabel("State this month")
fig.suptitle("Most loans stay current; once 90+ days past due, most stay there (% of row, one month later)", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "transition_heatmaps.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** One heatmap per period. `reindex(columns=all_states, fill_value=0)` makes all three panels show the same columns even if a state has
no moves in some period. Text colour flips to white on dark cells for readability. `s[2:]` drops the number prefix in labels.

#### Cell 19 · markdown

> **Takeaway:** compare the forbearance row and column across the three panels: during COVID relief, loans that would have rolled
> to 30 and 60 days past due moved into forbearance instead.

**Explained.** During COVID the 30 DPD and 60 DPD columns thin out and the forbearance column fills: relief caught loans before they rolled.

#### Cell 20 · markdown

> ## 4. Roll-forward and cure rates
>
> From the matrices we pull out the rates a collections team watches, each with a **95% Wilson interval**:
>
> - **Roll forward:** 30 -> 60 days past due, and 60 -> 90+ days past due.
> - **Cure:** 30, 60 or 90+ days past due -> current.
>
> A loan curing from 90+ straight to current in one month has paid three or more instalments at once, so that rate is small.
> (The default **cure** in 1.01 is stricter: three clean months in a row.)

**Explained.** Note the two meanings of "cure". Here a cure is one month's move back to current (a 90+ loan curing in one month has paid three or
more instalments at once, so it is rare). The *default* cure in 1.01 is stricter: 3 clean months in a row.

#### Cell 21 · code

```python
# The five headline rates per period, from the transition counts
headline_moves = [("2 30 dpd", "3 60 dpd", "roll 30 -> 60"), ("3 60 dpd", "4 90+ dpd", "roll 60 -> 90+"),
                  ("2 30 dpd", "1 current", "cure 30 -> current"), ("3 60 dpd", "1 current", "cure 60 -> current"),
                  ("4 90+ dpd", "1 current", "cure 90+ -> current")]
rows = []
for from_state, to_state, label in headline_moves:
    for period in periods:
        from_rows = matrix[(matrix["period"] == period) & (matrix["from_state"] == from_state)]
        moved = int(from_rows.loc[from_rows["to_state"] == to_state, "moves"].sum())
        rows.append([label, period, moved, int(from_rows["moves"].sum())])

roll_rates = pd.DataFrame(rows, columns=["move", "period", "moved", "loans_in_from_state"])
roll_rates["rate"] = roll_rates["moved"] / roll_rates["loans_in_from_state"]
roll_rates["ci_low"], roll_rates["ci_high"] = proportion_confint(roll_rates["moved"], roll_rates["loans_in_from_state"], method="wilson")
roll_rates.to_csv(OUTPUT_FOLDER / "roll_and_cure_rates.csv", index=False)
roll_rates
```

<details><summary>Output on the full data</summary>

```text
move          period  moved  loans_in_from_state      rate  \
0         roll 30 -> 60  1 before COVID   2317                20977  0.110454   
1         roll 30 -> 60  2 COVID relief   1788                18568  0.096295   
2         roll 30 -> 60   3 after COVID  15600               121907  0.127966   
3        roll 60 -> 90+  1 before COVID    964                 3422  0.281707   
4        roll 60 -> 90+  2 COVID relief    715                 2584  0.276703   
5        roll 60 -> 90+   3 after COVID   7342                23930  0.306812   
6    cure 30 -> current  1 before COVID  11436                20977  0.545169   
7    cure 30 -> current  2 COVID relief  10725                18568  0.577607   
8    cure 30 -> current   3 after COVID  55593               121907  0.456028   
9    cure 60 -> current  1 before COVID    732                 3422  0.213910   
10   cure 60 -> current  2 COVID relief    657                 2584  0.254257   
11   cure 60 -> current   3 after COVID   4441                23930  0.185583   
12  cure 90+ -> current  1 before COVID    285                 4252  0.067027   
13  cure 90+ -> current  2 COVID relief    603                 5950  0.101345   
14  
... (truncated; full output in the notebook)
```
</details>

**Explained.** A loop over the five headline moves and three periods picks the counts out of the matrix and adds Wilson intervals. After COVID:
roll 30 → 60 12.8% (11.0% before), roll 60 → 90+ 30.7% (28.2% before), cure 30 → current 45.6% (54.5% before). Large samples, so the
intervals are narrow and these shifts are real.

#### Cell 22 · markdown

> Chart: roll and cure rates by period, with 95% Wilson intervals.

#### Cell 23 · code

```python
# Chart: roll and cure rates by period, with 95% Wilson intervals
labels = [label for _, _, label in headline_moves]
fig, ax = plt.subplots(figsize=(10, 5))
for number, period in enumerate(periods):
    rows = roll_rates[roll_rates["period"] == period].set_index("move").loc[labels]
    positions = [p + (number - 1) * 0.27 for p in range(len(labels))]
    rates = rows["rate"] * 100
    errors = [rates - rows["ci_low"] * 100, rows["ci_high"] * 100 - rates]
    ax.bar(positions, rates, width=0.27, color=COLORS[number], label=period[2:])
    ax.errorbar(positions, rates, yerr=np.clip(errors, 0, None), fmt="none", ecolor="#191919", capsize=2, linewidth=1)
ax.set_xticks(range(len(labels)), labels)
ax.set_ylabel("Loans making the move next month (% of loans in the from-state)")
ax.set_xlabel("Move")
ax.set_title("A 30-day delinquency usually cures; by 60 days, rolling forward becomes likely")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "roll_and_cure_rates.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Grouped bars, three periods side by side, offsets of ±0.27; error bars from the Wilson intervals.

#### Cell 24 · markdown

> **Takeaway:** the deeper the delinquency, the lower the chance of a cure, which is why 90+ days past due is a sound default trigger.
> Where an interval is wide, the period has few loans in that state.

**Explained.** The collections intuition that justifies the 90-DPD default trigger: the deeper the delinquency, the less likely a cure. Basel and
IFRS 9 both settle on 90 days for the same reason.

#### Cell 25 · markdown

> ## 5. Forbearance flows
>
> Forbearance pauses payments without counting the loan as delinquent. The question for a credit officer is what it hid:
> **12 months after a loan entered forbearance, where was it?**
>
> - An **entry** is any month a loan moved into forbearance from another state. A loan that entered twice (for example in 2020 and
>   again after a disaster) counts twice: each entry is a separate decision to grant relief, and each has its own outcome.
> - The **outcome** is the loan's state 12 months later; if the loan left the data before then, its exit state.
> - Entries less than 12 months before T are still being watched and are left out.

**Explained.** **Forbearance outcome analysis.** A credit officer's question: when we granted relief, did we avoid losses or just postpone them?
Each entry (a move into forbearance from another state) is followed 12 months forward. Repeat entries are kept (B7, DEC-019): each
grant of relief is a separate decision with its own outcome.

#### Cell 26 · code

```python
# Every month a loan moved into forbearance from another state (repeat entries kept)
con.sql('''
    CREATE TEMP TABLE forbearance_entries AS
    SELECT DISTINCT loan_id, to_month AS entry_month
    FROM transitions
    WHERE to_state = '5 forbearance' AND from_state <> '5 forbearance'
''')
con.sql("SELECT year(entry_month) AS entry_year, count(*) AS entries, count(DISTINCT loan_id) AS loans FROM forbearance_entries GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
entry_year  entries  loans
0         2016       13     13
1         2017      428    415
2         2018      379    336
3         2019      561    476
4         2020    12766  11914
5         2021     2907   2647
6         2022     3132   2710
7         2023     3453   2851
8         2024     3858   3336
9         2025     3622   3136
10        2026     1883   1764
```
</details>

**Explained.** `SELECT DISTINCT loan_id, to_month AS entry_month` lists every entry. 12,766 entries in 2020 (COVID), a few hundred a year before,
3,000–3,900 a year after (disaster and hardship relief continues).

#### Cell 27 · markdown

> Outcome 12 months after entry: the exit state if the loan left first, otherwise its state then.

#### Cell 28 · code

```python
# Outcome 12 months after entry: the exit state if the loan left first, otherwise its state then
con.sql(f'''
    CREATE TEMP TABLE forbearance_outcomes AS
    WITH exits AS (
        SELECT loan_id, min(period_month) AS exit_month, min(state) AS exit_state
        FROM loan_states WHERE state >= '6' GROUP BY loan_id
    )
    SELECT f.loan_id, f.entry_month, year(f.entry_month) AS entry_year,
           CASE WHEN x.exit_month <= (f.entry_month + INTERVAL {FORBEARANCE_FOLLOW_UP} MONTH)::DATE THEN x.exit_state
                WHEN s.state IS NOT NULL THEN s.state
                ELSE '9 not reported' END AS outcome
    FROM forbearance_entries AS f
    LEFT JOIN exits AS x ON x.loan_id = f.loan_id
    LEFT JOIN loan_states AS s
           ON s.loan_id = f.loan_id AND s.period_month = (f.entry_month + INTERVAL {FORBEARANCE_FOLLOW_UP} MONTH)::DATE
    WHERE (f.entry_month + INTERVAL {FORBEARANCE_FOLLOW_UP} MONTH)::DATE <= DATE '{T:%Y-%m-%d}'
''')
con.sql("SELECT outcome, count(*) AS entries FROM forbearance_outcomes GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
outcome  entries
0       1 current    14864
1        2 30 dpd     1273
2        3 60 dpd      450
3       4 90+ dpd     1717
4   5 forbearance     5892
5       6 prepaid     4786
6    7 loss event      178
7    8 other exit      211
8  9 not reported        1
```
</details>

**Explained.** For each entry, the outcome is the exit state if the loan left within 12 months, otherwise its state exactly 12 months later. The
`WITH exits AS (...)` CTE finds each loan's first exit; `min(state)` picks the exit state (a loan has only one). Entries younger than
12 months at T are left out (not yet observable).

#### Cell 29 · markdown

> Share of each outcome per entry year.

#### Cell 30 · code

```python
# Share of each outcome per entry year
forbearance_flows = con.sql('''
    SELECT entry_year, outcome, count(*) AS entries,
           count(*) / sum(count(*)) OVER (PARTITION BY entry_year) AS share
    FROM forbearance_outcomes
    GROUP BY entry_year, outcome
    ORDER BY entry_year, outcome
''').df()
forbearance_flows.to_csv(OUTPUT_FOLDER / "forbearance_flows.csv", index=False)
forbearance_flows.pivot_table(index="entry_year", columns="outcome", values="share", fill_value=0).round(3)
```

<details><summary>Output on the full data</summary>

```text
outcome     1 current  2 30 dpd  3 60 dpd  4 90+ dpd  5 forbearance  \
entry_year                                                            
2016            0.615     0.231     0.000      0.077          0.077   
2017            0.715     0.054     0.007      0.030          0.098   
2018            0.530     0.121     0.061      0.103          0.061   
2019            0.401     0.053     0.030      0.112          0.258   
2020            0.465     0.007     0.002      0.011          0.268   
2021            0.516     0.026     0.006      0.045          0.222   
2022            0.572     0.052     0.018      0.069          0.188   
2023            0.538     0.090     0.036      0.105          0.127   
2024            0.541     0.091     0.032      0.127          0.101   
2025            0.507     0.097     0.037      0.140          0.102   

outcome     6 prepaid  7 loss event  8 other exit  9 not reported  
entry_year                                                         
2016            0.000         0.000         0.000             0.0  
2017            0.089         0.002         0.005             0.0  
2018            0.103         0.016         0.005             0.0  
2019   
... (truncated; full output in the notebook)
```
</details>

**Explained.** Share of outcomes per entry year. For the 2020 cohort: 47% current, 27% still in forbearance, only 1.1% 90+ DPD. Later cohorts are
worse: 2025 entries show 14% at 90+ after 12 months. Relief granted outside a broad programme like COVID selects borrowers in real
hardship.

#### Cell 31 · markdown

> Chart: where loans were 12 months after entering forbearance, per entry year (100% stacked bars).

#### Cell 32 · code

```python
# Chart: where loans were 12 months after entering forbearance, per entry year (100% stacked bars)
table = forbearance_flows.pivot_table(index="entry_year", columns="outcome", values="share", fill_value=0)
outcome_colors = {"1 current": COLORS[2], "2 30 dpd": COLORS[3], "3 60 dpd": COLORS[1], "4 90+ dpd": COLORS[7],
                  "5 forbearance": COLORS[6], "6 prepaid": COLORS[0], "7 loss event": "#191919",
                  "8 other exit": "#c2c2c2", "9 not reported": "#e7e7e7"}
loans_per_year = forbearance_flows.groupby("entry_year")["entries"].sum()
year_labels = [f"{year} (n={loans_per_year[year]:,})" for year in table.index]  # small years deserve less weight
fig, ax = plt.subplots(figsize=(10, max(3, len(table) * 0.6 + 1.5)))
left = pd.Series(0.0, index=table.index)
for outcome in table.columns:
    ax.barh(year_labels, table[outcome] * 100, left=left * 100, color=outcome_colors[outcome], label=outcome[2:])
    left = left + table[outcome]
ax.invert_yaxis()
ax.set_xlabel("Forbearance entries (% of that year's entries)")
ax.set_ylabel("Year of entry into forbearance")
current_share = forbearance_flows.loc[forbearance_flows["outcome"] == "1 current", "entries"].sum() / forbearance_flows["entries"].sum()
ax.set_title(f"{current_share:.0%} of forbearance entries were current 12 months later")
ax.legend(loc="upper left", bbox_to_anchor=(1.01, 1), fontsize=8)  # right of the plot, clear of the title
ax.grid(axis="x", color="#e7e7e7")
fig.savefig(OUTPUT_FOLDER / "forbearance_flows.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** 100% stacked horizontal bars, one per entry year, with the sample size in the label (2016 has 13 entries: its shares mean little).
The title share is computed: 51% of entries were current 12 months later.

#### Cell 33 · markdown

> **Takeaway:** if most forbearance loans came back current or paid off, treating forbearance months as "not default"
> was the right call; the share in 90+ days past due or a loss event is what forbearance only postponed.

**Explained.** The conclusion for the default definition: most forbearance did *not* end in default, so not counting forbearance months as default
months (1.01) was right. The 6.5% that ended 90+ or in a loss was postponed, and the default definition still catches them when they
roll after relief ends.

#### Cell 34 · markdown

> ## 6. Monthly transition counts for the lifetime PD
>
> The lifetime PD notebook builds its own matrices from these counts, so we save them per calendar month (the month the move lands in).

**Explained.** The lifetime PD needs counts per calendar month (to choose its own training window and to refit on recent months), not only the
period matrices.

#### Cell 35 · code

```python
# Move counts per calendar month, from-state and to-state
con.sql('''
    CREATE TABLE transition_counts_monthly AS
    SELECT to_month AS month, from_state, to_state, count(*) AS moves
    FROM transitions
    GROUP BY to_month, from_state, to_state
    ORDER BY to_month, from_state, to_state
''')
con.sql("SELECT count(DISTINCT month) AS months, sum(moves) AS moves FROM transition_counts_monthly").df()
```

<details><summary>Output on the full data</summary>

```text
months       moves
0     125  25845882.0
```
</details>

**Explained.** 125 months, 25.8 million moves.

#### Cell 36 · markdown

> ## 7. Checks

#### Cell 37 · code

```python
# Check 1: every row of every matrix adds up to 100%
row_totals = matrix.groupby(["period", "from_state"])["share"].sum()
bad_rows = int((abs(row_totals - 1) > 1e-9).sum())

print(f"Matrix rows not adding to 100%: expected 0, got {bad_rows}")
check_results.append(["matrix rows sum to 1", 0, bad_rows, bad_rows == 0])
assert bad_rows == 0, "A matrix row does not add up"
```

<details><summary>Output on the full data</summary>

```text
Matrix rows not adding to 100%: expected 0, got 0
```
</details>

**Explained.** Every matrix row sums to 1 (within floating-point error).

#### Cell 38 · markdown

> Check 2: nothing moves out of an exit state, and nothing moves out of a missing (XX) state.

#### Cell 39 · code

```python
# Check 2: nothing moves out of an exit state, and nothing moves out of a missing (XX) state
from_exit = int(matrix.loc[matrix["from_state"] >= "6", "moves"].sum())
missing_states = int(matrix["from_state"].isna().sum() + matrix["to_state"].isna().sum())

print(f"Moves out of an exit state: expected 0, got {from_exit}")
print(f"Moves with a missing state: expected 0, got {missing_states}")
check_results.append(["no moves out of exits or XX", 0, from_exit + missing_states, from_exit + missing_states == 0])
assert from_exit == 0 and missing_states == 0, "A move starts in an exit or missing state"
```

<details><summary>Output on the full data</summary>

```text
Moves out of an exit state: expected 0, got 0
Moves with a missing state: expected 0, got 0
```
</details>

**Explained.** No move starts in an exit (absorbing states really absorb) and no move involves an unknown state.

#### Cell 40 · markdown

> Check 3: the saved monthly counts add up to the same number of moves as the matrices.

#### Cell 41 · code

```python
# Check 3: the saved monthly counts add up to the same number of moves as the matrices
monthly_total = con.sql("SELECT sum(moves) FROM transition_counts_monthly").fetchall()[0][0]
matrix_total = int(matrix["moves"].sum())

print(f"Moves in the monthly counts: {monthly_total:,}; moves in the matrices: {matrix_total:,}")
check_results.append(["monthly counts = matrix counts", matrix_total, monthly_total, monthly_total == matrix_total])
assert monthly_total == matrix_total, "Monthly counts and matrices disagree"
```

<details><summary>Output on the full data</summary>

```text
Moves in the monthly counts: 25,845,882; moves in the matrices: 25,845,882
```
</details>

**Explained.** The saved monthly counts reconcile exactly to the matrices: 25,845,882 moves.

#### Cell 42 · markdown

> Check 4: every forbearance entry old enough to follow up has exactly one outcome.

#### Cell 43 · code

```python
# Check 4: every forbearance entry old enough to follow up has exactly one outcome
followed = con.sql("SELECT count(*), count(DISTINCT (loan_id, entry_month)) FROM forbearance_outcomes").fetchall()[0]
old_enough = con.sql(f'''
    SELECT count(*) FROM forbearance_entries
    WHERE (entry_month + INTERVAL {FORBEARANCE_FOLLOW_UP} MONTH)::DATE <= DATE '{T:%Y-%m-%d}'
''').fetchall()[0][0]

print(f"Entries old enough: {old_enough:,}; outcomes: {followed[0]:,} for {followed[1]:,} distinct entries")
passed = followed[0] == old_enough and followed[1] == old_enough
check_results.append(["one outcome per forbearance entry", old_enough, followed[0], passed])
assert passed, "Forbearance outcomes are missing or duplicated"
```

<details><summary>Output on the full data</summary>

```text
Entries old enough: 29,372; outcomes: 29,372 for 29,372 distinct entries
```
</details>

**Explained.** Each followed-up entry has exactly one outcome; `count(DISTINCT (loan_id, entry_month))` counts distinct pairs (a row value).

#### Cell 44 · markdown

> ## 8. Save

#### Cell 45 · code

```python
# Save the small result tables and the run details, then list the saved tables
con.sql("CREATE TABLE roll_and_cure_rates AS SELECT * FROM roll_rates")
con.sql("CREATE TABLE forbearance_flows AS SELECT * FROM forbearance_flows")
con.sql("CREATE TABLE run_info AS SELECT * FROM source.run_info")
expected_tables = ["forbearance_flows", "roll_and_cure_rates", "run_info", "transition_counts_monthly", "transition_matrix"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())

print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['forbearance_flows', 'roll_and_cure_rates', 'run_info', 'transition_counts_monthly', 'transition_matrix']
Actual tables:   ['forbearance_flows', 'roll_and_cure_rates', 'run_info', 'transition_counts_monthly', 'transition_matrix']
```
</details>

**Explained.** Saves the matrices, monthly counts, headline rates and forbearance flows.

#### Cell 46 · markdown

> All check results in one table.

#### Cell 47 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 5 of 5

                               check  \
0               matrix rows sum to 1   
1        no moves out of exits or XX   
2     monthly counts = matrix counts   
3  one outcome per forbearance entry   
4                       saved tables   

                                            expected  \
0                                                  0   
1                                                  0   
2                                           25845882   
3                                              29372   
4  [forbearance_flows, roll_and_cure_rates, run_i...   

                                              actual  passed  
0                                                  0    True  
1                                                  0    True  
2                                           25845882    True  
3                                              29372    True  
4  [forbearance_flows, roll_and_cure_rates, run_i...    True
```
</details>

#### Cell 48 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 49 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\roll_rates.duckdb
Run time: 0.2 minutes
```
</details>

## What to take away

- One-month transition matrices are the building block of the lifetime PD: everything about future default is in $P^h$.
- Delinquency became stickier after COVID: fewer 30-day cures (46% vs 55%), more 30 → 60 rolls (12.8% vs 11.0%).
- 90+ DPD stays 90+ three times out of four: a sound default trigger.
- Forbearance mostly worked (51% current, 16% prepaid a year later); about 6.5% of entries only postponed a default or loss.


---

# 3.01 Origination scorecard

*Notebook:* `notebooks/3_model_development/01_origination_scorecard.ipynb` · 84 cells

**What this notebook is for.** An **application scorecard** is the underwriter's tool: at the moment a mortgage is approved, using
only what is on the application (credit score, LTV, DTI, borrowers, MI, loan size ...), how likely is it to default in its first two
years? The output is a **points table**: each characteristic band earns points, the points add up to a score, and a higher score means
a safer loan. It is the classic Siddiqi-style WOE + logistic regression scorecard used by most retail lenders.

In this project the scorecard has a second job: **IFRS 9 staging (4.01)** needs each loan's PD *at origination* to compare with its
PD today. The scorecard supplies that origination PD for every loan.

**The method, step by step.**
1. *Population*: 2016–2019 vintages for development, 2022–24 vintages as the out-of-time test, 2020–21 left out. Label ("bad") =
   a default episode starts within the first 24 months of payments. 30% of the development loans are held out at random.
2. *Binning*: each characteristic in a handful of bands an underwriter would recognise; missing gets its own band.
3. *WOE and IV*: per band, the log of the good share over the bad share; IV summarises each characteristic's strength.
   Characteristics with IV < 0.02 are dropped.
4. *Logistic regression on the WOE values*, with sign checks, backward elimination at p ≥ 0.10 (credit score, LTV and DTI always
   kept) and a variance inflation factor (VIF) check.
5. *Scaling to points*: 600 points at 50:1 good:bad odds, 20 points to double the odds.
6. *Testing*: Gini (ranking power) with bootstrap intervals on fit, holdout and out-of-time test; calibration by score band; a
   gradient-boosting **challenger** to see what a flexible model would add; a cut-off trade-off table.

**Full-data headline results.** Fit sample: 126,986 loans, 651 bads (0.51%). Credit score has IV 0.75 ("very strong: check
over-prediction"), then number of borrowers 0.20, DTI 0.15, LTV 0.14. The final model keeps **4 characteristics** (FICO, borrowers,
DTI, LTV); MI band, loan size and first-time-buyer flag drop out by backward elimination. All VIFs ≈ 1.0. The scorecard ranks well
out of time, but the 2022–24 test vintages default about 2.8× more than the 2016–19 development vintages, so **its PD level is too
low out of time**: a calibration problem, not a ranking problem. All 5 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 3.01 Origination scorecard
>
> **Question:** can we rank risk when the loan is made, and which model do we keep?
>
> At origination an underwriter sees the application: credit score, LTV, DTI, loan size, purpose, occupancy, channel.
> A **scorecard** turns those into points, adds them up, and the total ranks applicants from riskiest to safest.
> It must be explainable line by line, which is why banks still build it as a points table on top of a logistic regression.
>
> This notebook:
> 1. builds the population: loans from the 2016-2019 vintages, first seen at most 2 months after origination, with 24 months observed,
> 2. groups each characteristic into bands and measures how well it separates good from bad loans (**WOE** and **IV**),
> 3. fits a logistic regression on the WOE values and turns it into points,
> 4. compares it with a machine-learning challenger (gradient boosting) on Gini, with 95% intervals,
> 5. checks calibration by score band and shows the cut-off trade-off.
>
> **Bad** = a default (90+ days past due outside forbearance, or a loss event) within the first 24 months after the first payment.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
import statsmodels.api as sm
from sklearn.ensemble import HistGradientBoostingClassifier
from sklearn.metrics import roc_auc_score
from statsmodels.stats.outliers_influence import variance_inflation_factor
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

**Explained.** New libraries: `statsmodels` for the logistic regression (it reports standard errors, p-values and confidence intervals, which
scikit-learn does not), `HistGradientBoostingClassifier` for the challenger, `roc_auc_score` for Gini (Gini = 2·AUC − 1), and
`variance_inflation_factor` for multicollinearity.

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths, sample split, scaling and test choices
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

SOURCE_DB = PROJECT / "data/db/eda.duckdb"
DB_FILE = PROJECT / "data/db/scorecard.duckdb"
TMP_DB_FILE = PROJECT / "data/db/scorecard.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/scorecard"

HOLDOUT_PCT = 30          # share of the training window kept aside as an in-time holdout
RANDOM_SEED = 0.2016      # DuckDB setseed() for the holdout draw
MAX_FIRST_MOB = 2         # loans must be first seen by month on book 2 (design rule)
MAX_FIRST_PAYMENT_GAP = 5 # first payment at most 5 months after the start of the origination quarter (as in 1.01)

MIN_IV = 0.02             # characteristics below this IV are dropped (Siddiqi: < 0.02 not predictive)
P_REMOVE = 0.10           # backward elimination: drop the least significant characteristic while its p-value is 0.10 or more (Siddiqi 2017, p. 206)
BUSINESS_KEEP = ["woe_fico_band", "woe_ltv_band", "woe_dti_band"]  # the three underwriting pillars stay unless their sign is wrong
VIF_FLAG = 5              # a VIF above 5 means a characteristic largely repeats the others
MIN_BAND_LOANS = 50       # a band with fewer fit loans gets WOE 0 (average): too small to measure
BASE_SCORE, BASE_ODDS, PDO = 600, 50, 20  # 600 points = 50:1 good:bad odds; +20 points doubles the odds
BOOTSTRAP_RESAMPLES = 500 # for the Gini intervals
SCORE_BANDS = 10          # equal-sized score bands for the calibration check

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** The modelling choices, all visible:
- `HOLDOUT_PCT = 30`: 30% of the development window kept aside.
- `MIN_IV = 0.02`: Siddiqi's "not predictive" threshold.
- `P_REMOVE = 0.10`: backward elimination threshold (Siddiqi 2017, p. 206 uses 0.1 rather than 0.05 to avoid dropping useful but
  noisy characteristics); `BUSINESS_KEEP`: FICO, LTV and DTI cannot be dropped on p-value alone.
- `VIF_FLAG = 5`: a common rule of thumb for collinearity.
- `MIN_BAND_LOANS = 50`: a band with fewer than 50 fit loans gets WOE 0 (scored as average).
- `BASE_SCORE, BASE_ODDS, PDO = 600, 50, 20`: the scaling convention.
- `BOOTSTRAP_RESAMPLES = 500`: for Gini intervals.

#### Cell 7 · markdown

> ## 1. The population

#### Cell 8 · code

```python
# Open a fresh temporary database and attach eda read-only as "source"
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{SOURCE_DB}' AS source (READ_ONLY)").fetchall()

con.sql("SELECT model, role, start_month, end_month, rule FROM source.windows WHERE model = 'scorecard'").df()
```

<details><summary>Output on the full data</summary>

```text
model      role start_month  end_month  \
0  scorecard     train  2016-01-01 2019-12-01   
1  scorecard  excluded  2020-01-01 2021-12-01   
2  scorecard      test  2022-01-01 2024-06-01   

                                                rule  
0  vintage quarter; first seen MOB <= 2; first 24...  
1      2020-21 vintages: refinance boom, forbearance  
2  vintage quarter; first seen MOB <= 2; first 24...
```
</details>

**Explained.** The window definitions come from `eda.windows`: train 2016–2019 vintages, test 2022 to mid-2024, 2020–21 excluded.

#### Cell 9 · markdown

> MOB when each loan was first seen.

#### Cell 10 · code

```python
# MOB when each loan was first seen
con.sql('''
    CREATE TEMP TABLE first_seen AS
    SELECT loan_id, arg_min(mob, period_month) AS first_mob
    FROM source.loan_months
    GROUP BY loan_id
''')
con.sql("SELECT first_mob, count(*) AS loans FROM first_seen GROUP BY 1 ORDER BY 1 LIMIT 5").df()
```

<details><summary>Output on the full data</summary>

```text
first_mob   loans
0          0  541474
1          1   24305
2          2    7598
3          3    1674
4          4     492
```
</details>

**Explained.** Months on book when each loan first appears (as in 1.01).

#### Cell 11 · markdown

> Each loan gets the scorecard window its vintage quarter falls in (`train`, `excluded` = 2020-21, or `test`).
> We keep loans first seen by month 2 whose 24 months are fully observed (`observed_24m`, built in eda).

#### Cell 12 · code

```python
# The scorecard population: window role, MOB rule, fully observed 24 months
con.sql(f'''
    CREATE TEMP TABLE population AS
    SELECT w.role, l.*
    FROM source.loans AS l
    JOIN first_seen AS f ON f.loan_id = l.loan_id
    JOIN source.windows AS w ON w.model = 'scorecard'
                            AND l.orig_quarter_start BETWEEN w.start_month AND w.end_month
    WHERE f.first_mob <= {MAX_FIRST_MOB}
      AND date_diff('month', l.orig_quarter_start, l.first_payment_month) <= {MAX_FIRST_PAYMENT_GAP}  -- atypical late deliveries out
      AND l.observed_24m
''')
con.sql("SELECT role, count(*) AS loans, sum(default_24m::INT) AS bads, avg(default_24m::INT) AS bad_rate FROM population GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role   loans    bads  bad_rate
0  excluded  239594   945.0  0.003944
1      test   86760  1236.0  0.014246
2     train  181215   950.0  0.005242
```
</details>

**Explained.** **Population rules** (identical to 1.01's check so the two always agree): vintage in a scorecard window, first seen by MOB 2, first
payment within 5 months of the quarter start, and the 24 months fully observed. Bad rates: train 0.52%, excluded 0.39%, test 1.42%.
The test bad rate is 2.7× the training rate: the vintage effect seen in 2.01.

#### Cell 13 · markdown

> ### In-time holdout
>
> We keep 30% of the training window aside. The model never sees it while it is fitted, so it gives a fair first test
> before the out-of-time test on later vintages. The draw uses a fixed seed on sorted ids, so it is the same on every run.

**Explained.** **Why two test samples.** The *holdout* (same years, unseen loans) tests whether the model overfitted; the *out-of-time test*
(later years) tests whether it still works when the world changes. A scorecard can pass the first and fail the second.

#### Cell 14 · code

```python
# Draw the holdout: fixed seed, one thread, loans in a fixed order
con.execute("SET threads = 1").fetchall()
con.execute(f"SELECT setseed({RANDOM_SEED})").fetchall()
con.sql('''
    CREATE TEMP TABLE holdout_draw AS
    SELECT loan_id, random() AS draw
    FROM (SELECT loan_id FROM population WHERE role = 'train' ORDER BY loan_id)
''')
con.execute("RESET threads").fetchall()
con.sql("SELECT count(*) AS training_window_loans FROM holdout_draw").df()
```

<details><summary>Output on the full data</summary>

```text
training_window_loans
0                 181215
```
</details>

**Explained.** Same reproducible random draw as in 1.01 (fixed seed, one thread, sorted ids).

#### Cell 15 · markdown

> Sample label per loan: fit (70% of train), holdout (30% of train), test, excluded.

#### Cell 16 · code

```python
# Sample label per loan: fit (70% of train), holdout (30% of train), test, excluded
con.sql(f'''
    CREATE TEMP TABLE population_split AS
    SELECT p.*,
           CASE WHEN p.role <> 'train' THEN p.role
                WHEN d.draw < {HOLDOUT_PCT} / 100.0 THEN 'holdout'
                ELSE 'fit' END AS sample
    FROM population AS p
    LEFT JOIN holdout_draw AS d ON d.loan_id = p.loan_id
''')
con.sql("SELECT sample, count(*) AS loans, sum(default_24m::INT) AS bads, avg(default_24m::INT) AS bad_rate FROM population_split GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
sample   loans    bads  bad_rate
0  excluded  239594   945.0  0.003944
1       fit  126986   651.0  0.005127
2   holdout   54229   299.0  0.005514
3      test   86760  1236.0  0.014246
```
</details>

**Explained.** Loans with `draw < 0.30` go to the holdout. Fit: 126,986 loans, 651 bads; holdout 54,229, 299 bads.

#### Cell 17 · markdown

> Staging (4.01) needs an origination score for **every** loan, including recent vintages whose 24 months are not over yet.
> Scoring only needs application data, so all other loans join as `score only`: they are scored but never used to fit or test.

**Explained.** A design point that matters for IFRS 9: staging needs an origination PD for loans of every vintage, including those too young to
have a 24-month label. Scoring needs only application data, so they are scored ("score only") but never used to fit or test.

#### Cell 18 · code

```python
# Every loan: its sample label, or 'score only' if it is outside the modelling population
con.sql('''
    CREATE TEMP TABLE scoring_base AS
    SELECT l.*, coalesce(p.sample, 'score only') AS sample
    FROM source.loans AS l
    LEFT JOIN population_split AS p ON p.loan_id = l.loan_id
''')
con.sql("SELECT sample, count(*) AS loans FROM scoring_base GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
sample   loans
0    excluded  239594
1         fit  126986
2     holdout   54229
3  score only   69496
4        test   86760
```
</details>

**Explained.** `coalesce(p.sample, 'score only')`: loans not in the modelling population get the label `score only`. 69,496 such loans.

#### Cell 19 · markdown

> ## 2. Characteristics and their bands
>
> Each characteristic is grouped into a handful of bands an underwriter would recognise. Missing values get their own band,
> because "no DTI disclosed" can carry information of its own.
>
> Left out on purpose:
> - **interest rate:** it is set *after* the lender judges the risk and moves with market rates, so it would not be stable from one vintage to the next;
> - **CLTV:** it moves almost one-for-one with LTV (Spearman 0.98 in eda), so it adds nothing;
> - **state, MSA, ZIP, seller, servicer:** too many values for a points table, and geography is better handled through house prices in the PD models.

**Explained.** **Why these exclusions.** Interest rate is *priced from* risk and moves with the market: it is an output of underwriting, not an
input, and it is not stable across vintages. CLTV duplicates LTV. Geography and seller/servicer have too many values for a points
table and would be unstable; geography enters the PD models through house prices instead.

#### Cell 20 · code

```python
# Numeric characteristics into bands (fico, LTV and DTI bands come from eda)
con.sql('''
    CREATE TEMP TABLE banded_step1 AS
    SELECT loan_id, sample, default_24m,
           coalesce(fico_band, '0: missing') AS fico_band,
           coalesce(ltv_band, '0: missing')  AS ltv_band,
           coalesce(dti_band, '0: missing')  AS dti_band,
           CASE WHEN mi_pct IS NULL THEN '0: missing' WHEN mi_pct = 0 THEN '1: none'
                WHEN mi_pct <= 25 THEN '2: 1-25' ELSE '3: >25' END AS mi_band,
           CASE WHEN orig_upb < 100000 THEN '1: <100k' WHEN orig_upb < 200000 THEN '2: 100-200k'
                WHEN orig_upb < 300000 THEN '3: 200-300k' WHEN orig_upb < 450000 THEN '4: 300-450k'
                ELSE '5: 450k+' END AS upb_band
    FROM scoring_base
''')
con.sql("SELECT mi_band, count(*) AS loans FROM banded_step1 GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
mi_band   loans
0  1: none  419637
1  2: 1-25   88859
2   3: >25   68569
```
</details>

**Explained.** Bands for MI coverage and loan size; FICO, LTV and DTI bands come from `eda`. `coalesce(..., '0: missing')` keeps missing values as a
band of their own.

#### Cell 21 · markdown

> Categorical characteristics (codes as published; missing gets its own band).

#### Cell 22 · code

```python
# Categorical characteristics (codes as published; missing gets its own band)
con.sql('''
    CREATE TEMP TABLE banded AS
    SELECT b.*,
           CASE WHEN p.number_of_borrowers IS NULL THEN '0: missing'
                WHEN p.number_of_borrowers = 1 THEN '1: one' ELSE '2: two+' END AS borrowers_band,
           CASE WHEN p.number_of_units IS NULL THEN '0: missing'
                WHEN p.number_of_units = 1 THEN '1: one unit' ELSE '2: 2-4 units' END AS units_band,
           coalesce(p.loan_purpose, 'missing')         AS loan_purpose,
           coalesce(p.occupancy_status, 'missing')     AS occupancy_status,
           coalesce(p.channel, 'missing')              AS channel,
           coalesce(p.property_type, 'missing')        AS property_type,
           coalesce(p.first_time_homebuyer, 'missing') AS first_time_homebuyer
    FROM banded_step1 AS b
    JOIN scoring_base AS p ON p.loan_id = b.loan_id
    ORDER BY b.loan_id
''')
banded = con.sql("SELECT * FROM banded").df()
CHARACTERISTICS = ["fico_band", "ltv_band", "dti_band", "mi_band", "upb_band", "borrowers_band", "units_band",
                   "loan_purpose", "occupancy_status", "channel", "property_type", "first_time_homebuyer"]
print(f"{len(banded):,} loans, {len(CHARACTERISTICS)} characteristics")
```

<details><summary>Output on the full data</summary>

```text
577,065 loans, 12 characteristics
```
</details>

**Explained.** Categorical characteristics with their published codes (purpose P/C/N, occupancy P/I/S, channel R/B/C ...). 12 candidate
characteristics in total.

#### Cell 23 · markdown

> ## 3. Weight of evidence and information value
>
> For each band of a characteristic, **weight of evidence (WOE)** compares where the good and the bad loans fall:
>
> $$\text{WOE}_b = \ln\frac{\text{goods}_b / \text{goods}_{\text{total}}}{\text{bads}_b / \text{bads}_{\text{total}}}$$
>
> Positive WOE: the band holds relatively more good loans (safer). Negative WOE: relatively more bad loans (riskier).
> A band with no bads would give an infinite WOE, so 0.5 is added to every band's good and bad count (a standard small-count correction).
> A band with fewer than 50 loans in the fit sample (for example "credit score missing") is too small to measure at all, so it gets WOE 0:
> it is scored as an average loan instead of being driven by the correction.
>
> **Information value (IV)** adds up how far the two distributions differ across bands, one number per characteristic:
>
> $$\text{IV} = \sum_b \left(\frac{\text{goods}_b}{\text{goods}_{\text{total}}} - \frac{\text{bads}_b}{\text{bads}_{\text{total}}}\right)\text{WOE}_b$$
>
> Rule of thumb (Siddiqi 2017, p. 185): below 0.02 not predictive (dropped), 0.02-0.1 weak, 0.1-0.3 medium, 0.3+ strong; above 0.5
> **check for over-prediction**: the characteristic may dominate the model. For mortgages the credit score often passes 0.5 because it
> is the best single summary of repayment history; it is known at application, so it is not a leak. It is kept, and its share of the
> final points is checked in the points table.
> WOE and IV are worked out on the **fit** sample only.

**Explained.** **Weight of evidence, in plain words.** For a band, take its share of all good loans and its share of all bad loans. If a band holds
10% of goods but only 2% of bads, it is safe: WOE = ln(10/2) = +1.6. If it holds 2% of goods and 10% of bads, WOE = −1.6. Two
properties make WOE useful: it puts every characteristic on the same log-odds scale, and a logistic regression on WOE values needs
coefficients near −1 if the characteristics are independent (each band's WOE is already its log-odds contribution).

**IV** is a symmetric divergence between the good and bad distributions across bands (a discrete Kullback–Leibler / Jeffreys
divergence). The +0.5 correction (adding half a loan to every good and bad count) avoids ln(0) for bands with no bads.

#### Cell 24 · code

```python
# WOE and IV per band, on the fit sample
fit_rows = banded[banded["sample"] == "fit"]
woe_parts = []
for characteristic in CHARACTERISTICS:
    counts = fit_rows.groupby(characteristic)["default_24m"].agg(["count", "sum"]).reset_index()
    counts.columns = ["band", "loans", "bads"]
    counts["goods"] = counts["loans"] - counts["bads"]
    good_share = (counts["goods"] + 0.5) / (counts["goods"] + 0.5).sum()
    bad_share = (counts["bads"] + 0.5) / (counts["bads"] + 0.5).sum()
    counts["woe"] = np.log(good_share / bad_share)
    counts.loc[counts["loans"] < MIN_BAND_LOANS, "woe"] = 0.0  # too few loans to measure: treat as average
    counts["iv_part"] = (good_share - bad_share) * counts["woe"]
    counts.insert(0, "characteristic", characteristic)
    woe_parts.append(counts)

woe_table = pd.concat(woe_parts, ignore_index=True)
woe_table[woe_table["characteristic"] == "fico_band"]
```

<details><summary>Output on the full data</summary>

```text
characteristic        band  loans  bads  goods       woe   iv_part
0      fico_band  0: missing     24     0     24  0.000000 -0.000000
1      fico_band     1: <620    353    26    327 -2.748505  0.104159
2      fico_band  2: 620-659   5251   102   5149 -1.346056  0.155939
3      fico_band  3: 660-699  15771   189  15582 -0.853334  0.141820
4      fico_band  4: 700-739  28079   172  27907 -0.176595  0.007534
5      fico_band  5: 740-779  39040    95  38945  0.747944  0.121429
6      fico_band     6: 780+  38468    67  38401  1.080876  0.217067
```
</details>

**Explained.** For each characteristic: `groupby(band).agg(["count", "sum"])` gives loans and bads per band; goods = loans − bads; shares with the
+0.5 correction; `np.log(good_share / bad_share)` = WOE; bands with < 50 loans set to WOE 0; IV part per band. FICO: from −2.75 (< 620)
to +1.08 (780+), perfectly monotone.

#### Cell 25 · markdown

> Information value per characteristic, strongest first.

#### Cell 26 · code

```python
# Information value per characteristic, strongest first
iv_table = woe_table.groupby("characteristic")["iv_part"].sum().sort_values(ascending=False).reset_index()
iv_table.columns = ["characteristic", "iv"]
iv_table["strength"] = pd.cut(iv_table["iv"], [-1, 0.02, 0.1, 0.3, 0.5, 100], right=False,
                              labels=["not predictive", "weak", "medium", "strong", "very strong: check over-prediction"])
iv_table["kept"] = iv_table["iv"] >= MIN_IV
iv_table.to_csv(OUTPUT_FOLDER / "information_value.csv", index=False)
iv_table
```

<details><summary>Output on the full data</summary>

```text
characteristic        iv                            strength   kept
0              fico_band  0.747948  very strong: check over-prediction   True
1         borrowers_band  0.200377                              medium   True
2               dti_band  0.152317                              medium   True
3               ltv_band  0.138645                              medium   True
4                mi_band  0.055758                                weak   True
5               upb_band  0.037361                                weak   True
6   first_time_homebuyer  0.030418                                weak   True
7           loan_purpose  0.014367                      not predictive  False
8       occupancy_status  0.010587                      not predictive  False
9          property_type  0.002831                      not predictive  False
10               channel  0.002105                      not predictive  False
11            units_band  0.000061                      not predictive  False
```
</details>

**Explained.** `pd.cut` assigns the strength labels. FICO IV 0.75 is above 0.5: Siddiqi (2017, p. 185) says to check for over-prediction (one
characteristic dominating the score). For mortgages this is expected (credit score summarises repayment history and is known at
application, so it is not a leak); the points table later shows how much of the score range it takes. Dropped: loan purpose,
occupancy, property type, channel, units (IV < 0.02).

#### Cell 27 · markdown

> Chart: information value per characteristic, with the 0.02 / 0.1 / 0.3 guide lines.

#### Cell 28 · code

```python
# Chart: information value per characteristic, with the 0.02 / 0.1 / 0.3 guide lines
fig, ax = plt.subplots(figsize=(9, 5))
bar_colors = [COLORS[0] if kept else "#c2c2c2" for kept in iv_table["kept"]]
ax.barh(iv_table["characteristic"], iv_table["iv"], color=bar_colors)
for line in [0.02, 0.1, 0.3]:
    ax.axvline(line, color="#666666", linestyle=":", linewidth=1)
ax.invert_yaxis()
ax.set_xlabel("Information value (grey = below 0.02, dropped)")
ax.set_title(f"{iv_table['characteristic'].iloc[0]} carries the most information; {int((~iv_table['kept']).sum())} characteristics are dropped")
ax.grid(axis="x", color="#e7e7e7")
fig.savefig(OUTPUT_FOLDER / "information_value.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Grey bars are dropped characteristics; dotted lines at 0.02 / 0.1 / 0.3 mark Siddiqi's strength bands.

#### Cell 29 · markdown

> **Takeaway:** credit score, LTV and DTI should carry most of the information; a weak characteristic may still earn a place if it adds
> something the strong ones do not, which the regression decides next.

**Explained.** IV measures each characteristic alone. The regression decides what each adds *given the others*.

#### Cell 30 · code

```python
# Chart: WOE by band for the kept characteristics (one small panel each)
kept = iv_table.loc[iv_table["kept"], "characteristic"].tolist()
columns = 4
rows = (len(kept) + columns - 1) // columns
fig, axes = plt.subplots(rows, columns, figsize=(16, 3.2 * rows), squeeze=False)
for number, characteristic in enumerate(kept):
    ax = axes[number // columns][number % columns]
    bands = woe_table[woe_table["characteristic"] == characteristic].sort_values("band")
    ax.bar(bands["band"].astype(str), bands["woe"], color=[COLORS[0] if w >= 0 else COLORS[7] for w in bands["woe"]])
    ax.axhline(0, color="#666666", linewidth=0.8)
    ax.set_title(characteristic, fontsize=10)
    ax.set_ylabel("WOE")
    ax.tick_params(axis="x", rotation=60, labelsize=7)
for number in range(len(kept), rows * columns):
    axes[number // columns][number % columns].axis("off")
fig.suptitle("WOE by band: blue bands are safer than average, red bands riskier", x=0.01, ha="left", fontweight="bold")
fig.tight_layout()
fig.savefig(OUTPUT_FOLDER / "woe_by_band.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** One small panel per kept characteristic, red for negative WOE (riskier), blue for positive. `squeeze=False` keeps `axes` 2-D even
with one row; spare panels are switched off.

#### Cell 31 · markdown

> **Takeaway:** WOE should fall steadily as credit score falls and as LTV and DTI rise; a band that breaks the pattern usually has few loans.

**Explained.** A reviewer reads these panels for **monotonicity**: WOE should fall steadily with risk. A reversal usually means a thin band or a
data issue, and would be fixed by merging bands (coarse classing).

#### Cell 32 · markdown

> ## 4. Fit the logistic regression
>
> Every band is replaced by its WOE, and a logistic regression predicts the chance of a bad loan from those WOE values:
>
> $$\ln\frac{p}{1-p} = \beta_0 + \sum_j \beta_j\,\text{WOE}_j$$
>
> Because a higher WOE means safer, every $\beta_j$ should be **negative**. A characteristic with a positive coefficient is
> fighting the others (usually because it overlaps with them) and is removed, then the model is refitted.
>
> Then **backward elimination** (Siddiqi 2017, p. 206): while the least significant characteristic has a p-value of 0.10 or more, it is
> removed and the model refitted. Credit score, LTV and DTI are exempt: they are the pillars of mortgage underwriting, and a weak but
> logical characteristic may stay for a business reason (Siddiqi 2017, p. 185). Finally the **variance inflation factor**
> $\text{VIF}_j = 1 / (1 - R_j^2)$, with $R_j^2$ from regressing WOE$_j$ on the other WOE columns, shows how much each characteristic
> repeats the others; above 5 is flagged.

**Explained.** **Why WOE + logistic regression, and why the signs.** With WOE inputs, a coefficient of −1 means "use the band's WOE as it is"; a
coefficient between 0 and −1 means the characteristic partly overlaps others. A positive coefficient means the variable is pointing
the wrong way once the others are in: it would give points to riskier bands, which no credit committee would sign. **Backward
elimination**: fit with everything, remove the least significant, refit, repeat. **VIF**: regress each WOE column on the others;
$\text{VIF} = 1/(1-R^2)$; VIF 5 means 80% of its variation is explained by the others.

#### Cell 33 · code

```python
# Replace each band with its WOE (all samples use the WOE from the fit sample)
woe_columns = []
for characteristic in kept:
    lookup = woe_table[woe_table["characteristic"] == characteristic].set_index("band")["woe"]
    banded[f"woe_{characteristic}"] = banded[characteristic].map(lookup).fillna(0)  # a band unseen in fit gets 0 (average)
    woe_columns.append(f"woe_{characteristic}")

banded[["loan_id", "sample"] + woe_columns].head()
```

<details><summary>Output on the full data</summary>

```text
loan_id   sample  woe_fico_band  woe_borrowers_band  woe_dti_band  \
0  F16Q10000002  holdout       1.080876           -0.341323      0.831668   
1  F16Q10000026      fit      -1.346056            0.596984     -0.269679   
2  F16Q10000045      fit       0.747944           -0.341323     -0.118670   
3  F16Q10000050      fit      -0.853334            0.596984      0.607336   
4  F16Q10000062      fit      -0.853334           -0.341323     -0.118670   

   woe_ltv_band  woe_mi_band  woe_upb_band  woe_first_time_homebuyer  
0      0.132778     0.174846     -0.417867                  0.100068  
1      0.477940     0.174846     -0.062814                  0.100068  
2      0.132778     0.174846     -0.062814                  0.100068  
3      0.132778     0.174846     -0.062814                  0.100068  
4      0.477940     0.174846     -0.062814                  0.100068
```
</details>

**Explained.** `banded[characteristic].map(lookup)` replaces each band label with its WOE from the fit sample; every sample (holdout, test, score
only) uses the *fit* WOE values, never its own, or the tests would not be fair. A band never seen in fit gets 0.

#### Cell 34 · markdown

> First fit on the fit sample.

#### Cell 35 · code

```python
# First fit on the fit sample
fit_rows = banded[banded["sample"] == "fit"]
first_model = sm.Logit(fit_rows["default_24m"].astype(int), sm.add_constant(fit_rows[woe_columns])).fit(disp=0)
first_fit = pd.DataFrame({"coefficient": first_model.params, "p_value": first_model.pvalues}).round(4)
first_fit
```

<details><summary>Output on the full data</summary>

```text
coefficient  p_value
const                         -5.2674   0.0000
woe_fico_band                 -0.9816   0.0000
woe_borrowers_band            -0.9944   0.0000
woe_dti_band                  -0.3825   0.0002
woe_ltv_band                  -0.7121   0.0000
woe_mi_band                   -0.3070   0.1936
woe_upb_band                  -0.2403   0.2375
woe_first_time_homebuyer      -0.0318   0.9001
```
</details>

**Explained.** `sm.Logit(y, sm.add_constant(X)).fit(disp=0)`: maximum-likelihood logistic regression with an intercept, `disp=0` silences the
optimiser. First fit: FICO −0.98 and borrowers −0.99 (close to −1: they add almost independent information), LTV −0.71, DTI −0.38;
MI band p = 0.19, loan size p = 0.24, first-time buyer p = 0.90.

#### Cell 36 · markdown

> Drop characteristics with a wrong-sign (positive) coefficient, then backward elimination on p-values.

#### Cell 37 · code

```python
# Drop characteristics with a wrong-sign (positive) coefficient, then backward elimination on p-values
model_columns = [c for c in woe_columns if first_model.params[c] < 0]
print("Dropped for a positive coefficient:", [c for c in woe_columns if c not in model_columns])
while True:
    model = sm.Logit(fit_rows["default_24m"].astype(int), sm.add_constant(fit_rows[model_columns])).fit(disp=0)
    removable = model.pvalues.drop("const").drop(BUSINESS_KEEP, errors="ignore")
    if len(removable) == 0 or removable.max() < P_REMOVE:
        break
    print(f"Dropped {removable.idxmax()} (p = {removable.max():.3f})")
    model_columns.remove(removable.idxmax())
print(f"Final model: {len(model_columns)} characteristics")
coefficients = pd.DataFrame({"coefficient": model.params, "std_error": model.bse, "p_value": model.pvalues})
coefficients["ci_low"], coefficients["ci_high"] = model.conf_int()[0], model.conf_int()[1]
coefficients.round(4)
```

<details><summary>Output on the full data</summary>

```text
Dropped for a positive coefficient: []
Dropped woe_first_time_homebuyer (p = 0.900)

Dropped woe_upb_band (p = 0.234)
Dropped woe_mi_band (p = 0.210)

Final model: 4 characteristics

                    coefficient  std_error  p_value  ci_low  ci_high
const                   -5.2655     0.0443   0.0000 -5.3522  -5.1787
woe_fico_band           -0.9848     0.0450   0.0000 -1.0730  -0.8967
woe_borrowers_band      -1.0078     0.0960   0.0000 -1.1960  -0.8196
woe_dti_band            -0.3568     0.1011   0.0004 -0.5550  -0.1587
woe_ltv_band            -0.8351     0.0908   0.0000 -1.0132  -0.6571
```
</details>

**Explained.** The loop: drop wrong-sign columns first (none), then `while True`: refit, take the largest p-value among removable columns (not the
constant, not the business-keep three), stop if below 0.10, else drop and repeat. Dropped in order: first-time buyer (p 0.90), loan
size (0.23), MI band (0.21). **Final model: FICO −0.985, borrowers −1.008, LTV −0.835, DTI −0.357**, all with p < 0.001 and 95%
intervals well away from zero.

#### Cell 38 · markdown

> The 95% interval on each coefficient comes from the model's standard errors (Wald interval).
> An interval that crosses zero means that characteristic's contribution is not clearly different from nothing.

**Explained.** Wald interval: coefficient ± 1.96 × standard error.

#### Cell 39 · code

```python
# Variance inflation factor of each kept WOE column (how much it repeats the others)
design = sm.add_constant(fit_rows[model_columns])
vif_values = [variance_inflation_factor(design.to_numpy(), position + 1) for position in range(len(model_columns))]
vif_table = pd.DataFrame({"characteristic": model_columns, "vif": vif_values}).sort_values("vif", ascending=False)
vif_table["flag"] = np.where(vif_table["vif"] > VIF_FLAG, f"above {VIF_FLAG}: overlaps the others", "")
vif_table.round(2)
```

<details><summary>Output on the full data</summary>

```text
characteristic   vif flag
2        woe_dti_band  1.04     
0       woe_fico_band  1.03     
1  woe_borrowers_band  1.02     
3        woe_ltv_band  1.01
```
</details>

**Explained.** `variance_inflation_factor(design, i)` regresses column $i$ on the rest. All four VIFs are 1.01–1.04: the four characteristics are
almost uncorrelated, so each coefficient is stable. (Credit score, LTV, DTI and number of borrowers measure different things:
repayment history, equity, affordability, and household resilience.)

#### Cell 40 · markdown

> ## 5. From model to points
>
> Points are a rescaled log-odds. With base score 600 at good:bad odds of 50:1, and **20 points to double the odds** (PDO):
>
> $$\text{factor} = \frac{\text{PDO}}{\ln 2}, \qquad \text{offset} = 600 - \text{factor}\cdot\ln 50, \qquad
> \text{score} = \text{offset} + \text{factor}\cdot\ln\frac{1-p}{p}$$
>
> The points for one band of one characteristic are $-\text{factor}\cdot\beta_j\cdot\text{WOE}_b$; the intercept is spread across characteristics
> so each band's points can be read on their own.

**Explained.** **Scaling, derived.** We want score $S$ linear in the log-odds of being good, $S = \text{offset} + \text{factor}\cdot\ln(\text{odds})$,
with two anchor conditions: $S = 600$ at odds 50, and $S$ rises by 20 when odds double. The second gives
$20 = \text{factor}\cdot\ln 2 \Rightarrow \text{factor} = 20/\ln 2 = 28.85$; the first gives
$\text{offset} = 600 - 28.85\cdot\ln 50 = 487.1$. Since $\ln(\text{odds}) = -(\beta_0 + \sum_j\beta_j\text{WOE}_j)$, each band's
points are $-\text{factor}\cdot\beta_j\cdot\text{WOE}_b$ plus an equal share of the intercept and offset.

#### Cell 41 · code

```python
# Scaling constants
factor = PDO / np.log(2)
offset = BASE_SCORE - factor * np.log(BASE_ODDS)
intercept_share = -factor * model.params["const"] / len(model_columns)  # intercept spread evenly over characteristics

print(f"factor = {factor:.4f}, offset = {offset:.4f}, intercept points per characteristic = {intercept_share:.4f}")
```

<details><summary>Output on the full data</summary>

```text
factor = 28.8539, offset = 487.1229, intercept points per characteristic = 37.9824
```
</details>

**Explained.** factor 28.85, offset 487.12, intercept points 37.98 per characteristic.

#### Cell 42 · markdown

> The points table: one row per characteristic and band.

#### Cell 43 · code

```python
# The points table: one row per characteristic and band
points_parts = []
for column in model_columns:
    characteristic = column.replace("woe_", "")
    bands = woe_table[woe_table["characteristic"] == characteristic][["characteristic", "band", "loans", "woe"]].copy()
    bands["points"] = (offset / len(model_columns) + intercept_share - factor * model.params[column] * bands["woe"]).round(0)
    points_parts.append(bands)

points_table = pd.concat(points_parts, ignore_index=True)
points_table.to_csv(OUTPUT_FOLDER / "points_table.csv", index=False)
points_table
```

<details><summary>Output on the full data</summary>

```text
characteristic        band  loans       woe  points
0        fico_band  0: missing     24  0.000000   160.0
1        fico_band     1: <620    353 -2.748505    82.0
2        fico_band  2: 620-659   5251 -1.346056   122.0
3        fico_band  3: 660-699  15771 -0.853334   136.0
4        fico_band  4: 700-739  28079 -0.176595   155.0
5        fico_band  5: 740-779  39040  0.747944   181.0
6        fico_band     6: 780+  38468  1.080876   190.0
7   borrowers_band      1: one  66800 -0.341323   150.0
8   borrowers_band     2: two+  60186  0.596984   177.0
9         dti_band  0: missing   3017 -0.966071   150.0
10        dti_band      1: <20   8227  0.831668   168.0
11        dti_band    2: 20-29  26490  0.607336   166.0
12        dti_band    3: 30-35  23734  0.101415   161.0
13        dti_band    4: 36-42  33217 -0.118670   159.0
14        dti_band    5: 43-50  32301 -0.269679   157.0
15        ltv_band  0: missing      3  0.000000   160.0
16        ltv_band     1: <=60  24203  0.477940   171.0
17        ltv_band    2: 61-70  15099  0.157986   164.0
18        ltv_band    3: 71-80  49048  0.132778   163.0
19        ltv_band    4: 81-90  15207 -0.099120   157.0
20        ltv_band    5: 91-
... (truncated; full output in the notebook)
```
</details>

**Explained.** The points table. FICO runs from 82 points (< 620) to 190 (780+): a range of 108 points; borrowers 150 vs 177 (27 points); DTI 150
(missing) to 168; LTV similar. Credit score takes most of the score range, as the IV suggested, but the others still move a loan by
20–30 points (roughly one doubling of the odds).

#### Cell 44 · markdown

> Score and PD for every loan in every sample.

#### Cell 45 · code

```python
# Score and PD for every loan in every sample
linear_predictor = model.params["const"] + (banded[model_columns] * model.params[model_columns]).sum(axis=1)
banded["pd"] = 1 / (1 + np.exp(-linear_predictor))
banded["score"] = offset - factor * linear_predictor  # ln((1-p)/p) = -linear predictor

banded.groupby("sample")[["score", "pd"]].describe().round(3).T
```

<details><summary>Output on the full data</summary>

```text
sample         excluded         fit    holdout  score only       test
score count  239594.000  126986.000  54229.000   69496.000  86760.000
      mean      660.605     654.302    654.521     657.135    652.304
      std        27.026      28.402     28.390      27.313     27.511
      min       551.449     514.867    514.867     514.867    551.449
      25%       642.634     633.734    634.142     641.079    632.849
      50%       661.689     655.638    655.638     660.264    653.372
      75%       681.531     677.611    677.611     678.088    672.211
      max       707.206     707.206    707.206     707.206    707.206
pd    count  239594.000  126986.000  54229.000   69496.000  86760.000
      mean        0.004       0.005      0.005       0.005      0.005
      std         0.005       0.008      0.008       0.006      0.006
      min         0.000       0.000      0.000       0.000      0.000
      25%         0.001       0.001      0.001       0.001      0.002
      50%         0.002       0.003      0.003       0.002      0.003
      75%         0.005       0.006      0.006       0.005      0.006
      max         0.097       0.277      0.277       0.277      0.097
```
</details>

**Explained.** Every loan scored: linear predictor = $\beta_0 + \sum\beta_j\text{WOE}_j$; PD = logistic of it; score = offset − factor × linear
predictor. Scores run from 515 to 707; the median is about 655 in all samples. Note the *score distribution* of the test vintages is
almost identical to fit (median 653 vs 656): the 2022–24 borrowers look the same on paper, yet default 2.8× as much.

#### Cell 46 · markdown

> Chart: score distribution of good and bad loans (holdout).

#### Cell 47 · code

```python
# Chart: score distribution of good and bad loans (holdout)
holdout = banded[banded["sample"] == "holdout"]
bins = np.linspace(banded["score"].min(), banded["score"].max(), 40)
fig, ax = plt.subplots()
ax.hist(holdout.loc[~holdout["default_24m"], "score"], bins=bins, density=True, alpha=0.6, color=COLORS[0], label="good")
ax.hist(holdout.loc[holdout["default_24m"], "score"], bins=bins, density=True, alpha=0.6, color=COLORS[7], label="bad")
ax.set_xlabel("Score (points)")
ax.set_ylabel("Share of loans (density)")
ax.set_title("Bad loans sit lower on the score scale than good loans (holdout)")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "score_distribution.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Overlaid histograms (`density=True` so the two classes are comparable despite 180 goods per bad). The bad loans sit to the left.

#### Cell 48 · markdown

> **Takeaway:** the more the two humps are pulled apart, the better the ranking; the overlap is the risk a scorecard cannot see at origination.

**Explained.** The overlap between the two humps is the risk no origination scorecard can see: things that happen after the loan is made (job
loss, rate resets, house prices).

#### Cell 49 · markdown

> ## 6. The challenger: gradient boosting
>
> A **challenger** model tests whether a more flexible method finds risk the scorecard misses.
> Gradient boosting builds many small decision trees, each correcting the last. It uses the raw values (not bands),
> can find interactions (for example high LTV *and* low score), and handles missing values itself. Its weakness: no points table.

**Explained.** **Champion–challenger.** Model risk management (SR 11-7, PRA SS1/23) expects a challenger to test whether the chosen model leaves
value on the table. Gradient boosting is the natural challenger for a scorecard: flexible, captures interactions, but no points table.

#### Cell 50 · code

```python
# Raw characteristics for the challenger (numbers as numbers, codes as categories)
challenger_data = con.sql('''
    SELECT loan_id, credit_score, orig_ltv, orig_dti, mi_pct, orig_upb, number_of_borrowers, number_of_units,
           loan_purpose, occupancy_status, channel, property_type, first_time_homebuyer
    FROM scoring_base ORDER BY loan_id
''').df()
for column in ["loan_purpose", "occupancy_status", "channel", "property_type", "first_time_homebuyer"]:
    challenger_data[column] = challenger_data[column].astype("category")
challenger_data = challenger_data.merge(banded[["loan_id", "sample", "default_24m"]], on="loan_id")
challenger_features = [c for c in challenger_data.columns if c not in ["loan_id", "sample", "default_24m"]]
print(len(challenger_features), "challenger features")
```

<details><summary>Output on the full data</summary>

```text
12 challenger features
```
</details>

**Explained.** Raw values for the challenger (numbers as numbers, codes as pandas `category`, which `HistGradientBoostingClassifier` handles
natively), merged with the sample labels.

#### Cell 51 · markdown

> Fit the challenger on the same fit sample (small learning rate and shallow trees to limit overfitting).

#### Cell 52 · code

```python
# Fit the challenger on the same fit sample (small learning rate and shallow trees to limit overfitting)
challenger = HistGradientBoostingClassifier(learning_rate=0.05, max_iter=300, max_depth=3, min_samples_leaf=200,
                                            categorical_features="from_dtype", random_state=2016)
challenger_fit = challenger_data[challenger_data["sample"] == "fit"]
challenger.fit(challenger_fit[challenger_features], challenger_fit["default_24m"].astype(int))
challenger_data["challenger_pd"] = challenger.predict_proba(challenger_data[challenger_features])[:, 1]
banded = banded.merge(challenger_data[["loan_id", "challenger_pd"]], on="loan_id")
banded[["pd", "challenger_pd"]].describe().round(4)
```

<details><summary>Output on the full data</summary>

```text
pd  challenger_pd
count  577065.0000    577065.0000
mean        0.0045         0.0048
std         0.0062         0.0063
min         0.0005         0.0002
25%         0.0013         0.0013
50%         0.0025         0.0028
75%         0.0050         0.0055
max         0.2766         0.2855
```
</details>

**Explained.** Settings chosen to limit overfitting: learning rate 0.05 (each tree corrects only a little), 300 trees, depth 3 (interactions of up
to three variables), at least 200 loans per leaf (no leaf can memorise a handful of bads). `categorical_features="from_dtype"` treats
pandas `category` columns as categories. `predict_proba(...)[:, 1]` is the probability of class 1 (bad). Its average PD is close to
the scorecard's (0.48% vs 0.45%).

#### Cell 53 · markdown

> ## 7. Gini with 95% intervals
>
> **Gini** measures ranking: 0 is random, 1 is perfect. It equals $2 \times \text{AUC} - 1$, where AUC is the chance that a randomly
> picked bad loan scores riskier than a randomly picked good loan.
>
> The interval comes from a **percentile bootstrap**: resample the loans with replacement 500 times, recompute Gini each time,
> and take the middle 95% of the results. With few bads the interval is wide, and that width is the honest answer.

**Explained.** **Gini and AUC.** AUC = probability that a randomly chosen bad has a higher predicted PD than a randomly chosen good; Gini =
$2\,\text{AUC} - 1$ (equivalently, the area between the Lorenz/CAP curve and the diagonal, relative to a perfect model). Typical
mortgage application scorecards achieve Gini 0.5–0.7. The **percentile bootstrap** needs no formula for Gini's standard error:
resample loans with replacement, recompute, take the 2.5th and 97.5th percentiles.

#### Cell 54 · code

```python
# Gini and bootstrap interval per sample and model
rng = np.random.default_rng(2016)
gini_rows = []
for sample in ["fit", "holdout", "test", "excluded"]:
    rows = banded[banded["sample"] == sample]
    if rows["default_24m"].nunique() < 2:  # Gini needs both goods and bads
        print(f"{sample}: no goods or no bads ({len(rows)} loans), skipped")
        continue
    for model_name, column in [("scorecard", "pd"), ("challenger", "challenger_pd")]:
        y, p = rows["default_24m"].to_numpy(), rows[column].to_numpy()
        boot = []
        for _ in range(BOOTSTRAP_RESAMPLES):
            pick = rng.integers(0, len(y), len(y))
            if y[pick].min() != y[pick].max():
                boot.append(2 * roc_auc_score(y[pick], p[pick]) - 1)
        gini_rows.append([sample, model_name, len(y), int(y.sum()), 2 * roc_auc_score(y, p) - 1, np.percentile(boot, 2.5), np.percentile(boot, 97.5)])

gini = pd.DataFrame(gini_rows, columns=["sample", "model", "loans", "bads", "gini", "ci_low", "ci_high"])
gini.to_csv(OUTPUT_FOLDER / "gini.csv", index=False)
gini.round(3)
```

<details><summary>Output on the full data</summary>

```text
sample       model   loans  bads   gini  ci_low  ci_high
0       fit   scorecard  126986   651  0.564   0.531    0.598
1       fit  challenger  126986   651  0.640   0.610    0.669
2   holdout   scorecard   54229   299  0.558   0.500    0.603
3   holdout  challenger   54229   299  0.571   0.525    0.618
4      test   scorecard   86760  1236  0.590   0.568    0.610
5      test  challenger   86760  1236  0.580   0.556    0.604
6  excluded   scorecard  239594   945  0.490   0.454    0.521
7  excluded  challenger  239594   945  0.500   0.471    0.531
```
</details>

**Explained.** `rng.integers(0, n, n)` draws $n$ row positions with replacement; resamples that happen to contain no bads are skipped. Results:

| Sample | Scorecard Gini (95% CI) | Challenger |
| --- | --- | --- |
| fit | 0.56 (0.53–0.60) | 0.64 |
| holdout | 0.56 (0.50–0.60) | 0.57 |
| out-of-time test | **0.59 (0.57–0.61)** | 0.58 |
| excluded 2020–21 | 0.49 (0.45–0.52) | 0.50 |

Two lessons. The challenger's fit Gini (0.64) drops to 0.57 on the holdout: it overfits a little, while the scorecard does not.
And the scorecard's out-of-time Gini (0.59) is as good as in-time: **the ranking holds up on 2022–24 vintages**. The weaker 2020–21
result fits the story of 2.01: in a forbearance-protected period, defaults were driven less by borrower quality.

#### Cell 55 · markdown

> Chart: Gini with 95% bootstrap interval, scorecard vs challenger, per sample.

#### Cell 56 · code

```python
# Chart: Gini with 95% bootstrap interval, scorecard vs challenger, per sample
fig, ax = plt.subplots(figsize=(8, 4))
samples = list(gini["sample"].unique())
for number, model_name in enumerate(["scorecard", "challenger"]):
    rows = gini[gini["model"] == model_name].set_index("sample").loc[samples]
    positions = [p + (number - 0.5) * 0.3 for p in range(len(samples))]
    errors = [rows["gini"] - rows["ci_low"], rows["ci_high"] - rows["gini"]]
    ax.errorbar(positions, rows["gini"], yerr=np.clip(errors, 0, None), fmt="o", color=COLORS[number], capsize=4, label=model_name)
ax.set_xticks(range(len(samples)), samples)
ax.set_ylim(0, 1)
ax.set_xlabel("Sample")
ax.set_ylabel("Gini (95% bootstrap interval)")
holdout_gini = gini[gini["sample"] == "holdout"].set_index("model")["gini"]
ax.set_title(f"Holdout Gini: scorecard {holdout_gini['scorecard']:.2f}, challenger {holdout_gini['challenger']:.2f}")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "gini_comparison.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Two series of points with error bars, offset left and right so they do not overlap; the title prints the holdout comparison.

#### Cell 57 · markdown

> ### Which model do we keep?
>
> The rule, fixed before looking at the result: **keep the scorecard unless the challenger's holdout Gini is higher by more than the
> scorecard's own interval half-width.** A points table that a credit committee can read line by line is worth a small loss in ranking;
> it is not worth a large one.

**Explained.** **Decision rule written before the result.** Keep the interpretable scorecard unless the challenger beats it on the holdout by more
than the scorecard's own sampling noise (the half-width of its interval). This avoids choosing a black box for a difference that
could be luck.

#### Cell 58 · code

```python
# Champion decision on the holdout sample
scorecard_holdout = gini[(gini["sample"] == "holdout") & (gini["model"] == "scorecard")].iloc[0]
challenger_holdout = gini[(gini["sample"] == "holdout") & (gini["model"] == "challenger")].iloc[0]
half_width = (scorecard_holdout["ci_high"] - scorecard_holdout["ci_low"]) / 2
gap = challenger_holdout["gini"] - scorecard_holdout["gini"]
champion = "challenger" if gap > half_width else "scorecard"

print(f"Holdout Gini: scorecard {scorecard_holdout['gini']:.3f}, challenger {challenger_holdout['gini']:.3f} (gap {gap:+.3f})")
print(f"Scorecard interval half-width: {half_width:.3f}")
print(f"Champion: {champion}")
```

<details><summary>Output on the full data</summary>

```text
Holdout Gini: scorecard 0.558, challenger 0.571 (gap +0.013)
Scorecard interval half-width: 0.052
Champion: scorecard
```
</details>

**Explained.** Gap +0.013, half-width 0.052: the scorecard stays champion.

#### Cell 59 · markdown

> ## 8. Calibration by score band
>
> Ranking is half the job; the predicted PD should also match what happened. We cut the holdout into 10 equal-sized score bands
> and compare each band's average predicted PD with its observed bad rate and 95% Wilson interval.
> A well-calibrated band has its predicted PD inside the interval.

**Explained.** **Calibration** asks whether the PD *level* is right, not just the ordering. Equal-sized bands (deciles) by score; within each,
average predicted PD vs observed bad rate with a Wilson interval.

#### Cell 60 · code

```python
# Predicted vs observed bad rate per score band (holdout)
holdout = banded[banded["sample"] == "holdout"].copy()
holdout["score_band"] = pd.qcut(holdout["score"], SCORE_BANDS, labels=False, duplicates="drop") + 1
calibration = holdout.groupby("score_band").agg(loans=("loan_id", "count"), bads=("default_24m", "sum"),
                                                predicted_pd=("pd", "mean"), min_score=("score", "min"), max_score=("score", "max")).reset_index()
calibration["observed_rate"] = calibration["bads"] / calibration["loans"]
calibration["ci_low"], calibration["ci_high"] = proportion_confint(calibration["bads"], calibration["loans"], method="wilson")
calibration["inside_interval"] = (calibration["predicted_pd"] >= calibration["ci_low"]) & (calibration["predicted_pd"] <= calibration["ci_high"])
calibration.to_csv(OUTPUT_FOLDER / "calibration_by_band.csv", index=False)
calibration.round(4)
```

<details><summary>Output on the full data</summary>

```text
score_band  loans  bads  predicted_pd  min_score  max_score  observed_rate  \
0           1   5450   113        0.0206   514.8670   615.1740         0.0207   
1           2   5405    62        0.0091   615.2347   627.6163         0.0115   
2           3   5492    44        0.0061   627.9739   641.6173         0.0080   
3           4   5439    23        0.0040   641.6195   650.8031         0.0042   
4           5   5515    23        0.0032   650.9665   655.6381         0.0042   
5           6   5424     8        0.0025   656.2304   661.8184         0.0015   
6           7   5257     8        0.0020   661.9578   670.4604         0.0015   
7           8   5688     9        0.0014   670.9181   681.5306         0.0016   
8           9   5349     7        0.0010   681.9094   690.2267         0.0013   
9          10   5210     2        0.0007   690.9910   707.2062         0.0004   

   ci_low  ci_high  inside_interval  
0  0.0173   0.0249             True  
1  0.0090   0.0147             True  
2  0.0060   0.0107             True  
3  0.0028   0.0063             True  
4  0.0028   0.0063             True  
5  0.0007   0.0029             True  
6  0.0008   0.0030             True  
7  0.00
... (truncated; full output in the notebook)
```
</details>

**Explained.** `pd.qcut(score, 10, labels=False)` assigns deciles (0–9, +1 to make them 1–10). Named aggregations
(`loans=("loan_id", "count")`) build the summary in one step. On the holdout the predicted PD tracks the observed rate closely:
band 1 2.06% predicted vs 2.07% observed; band 10 0.07% vs 0.04%.

#### Cell 61 · markdown

> Chart: predicted PD vs observed bad rate per score band.

#### Cell 62 · code

```python
# Chart: predicted PD vs observed bad rate per score band
fig, ax = plt.subplots()
observed = calibration["observed_rate"] * 100
errors = [observed - calibration["ci_low"] * 100, calibration["ci_high"] * 100 - observed]
ax.errorbar(calibration["score_band"], observed, yerr=np.clip(errors, 0, None), fmt="o", color=COLORS[0], capsize=4, label="observed (95% Wilson)")
ax.plot(calibration["score_band"], calibration["predicted_pd"] * 100, "s--", color=COLORS[1], label="predicted PD")
ax.set_xlabel("Score band (1 = lowest scores, riskiest)")
ax.set_ylabel("Bad within 24 months (%)")
ax.set_title(f"Predicted PD falls inside the observed interval in {int(calibration['inside_interval'].sum())} of {len(calibration)} bands")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "calibration_by_band.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Observed rates with Wilson whiskers, predicted PD as a dashed line. The title counts how many bands have the predicted PD inside the
interval.

#### Cell 63 · markdown

> **Takeaway:** a model fitted on 2016-2019 vintages is calibrated to their 24-month bad rate; later vintages with a different
> economy will drift, which is why the 12-month PD (not this scorecard) drives the IFRS 9 numbers.

**Explained.** The honest limit: calibrated on the development years, the scorecard predicts about 0.5% for the test vintages, which actually
defaulted at 1.42%. For IFRS 9 the *level* comes from the 12-month PD (3.02) and the scenarios (3.04); the scorecard's role in
staging is the origination reference, where what matters most is that its error is the same at origination and today.

#### Cell 64 · markdown

> ## 9. Cut-off trade-off
>
> If the bank declined every application below a cut-off score, how many would it approve, and what would the bad rate of the approved book be?
> Raising the cut-off lowers the bad rate but turns away more good customers.

**Explained.** A cut-off table is how a scorecard is used in practice: pick the score below which applications are declined or referred.

#### Cell 65 · code

```python
# Approval rate and bad rate of the approved loans for each cut-off (holdout)
cutoffs = np.arange(np.floor(holdout["score"].quantile(0.01)), np.ceil(holdout["score"].quantile(0.6)), 2)
cutoff_rows = []
for cutoff in cutoffs:
    approved = holdout[holdout["score"] >= cutoff]
    cutoff_rows.append([cutoff, len(approved) / len(holdout), approved["default_24m"].mean(), int(approved["default_24m"].sum())])

cutoff_table = pd.DataFrame(cutoff_rows, columns=["cutoff", "approval_rate", "approved_bad_rate", "approved_bads"])
cutoff_table.to_csv(OUTPUT_FOLDER / "cutoff_tradeoff.csv", index=False)
cutoff_table.iloc[::5].round(4)
```

<details><summary>Output on the full data</summary>

```text
cutoff  approval_rate  approved_bad_rate  approved_bads
0    591.0         0.9902             0.0052            279
5    601.0         0.9600             0.0045            234
10   611.0         0.9198             0.0041            205
15   621.0         0.8680             0.0034            161
20   631.0         0.7766             0.0027            113
25   641.0         0.7091             0.0022             83
30   651.0         0.5982             0.0018             57
35   661.0         0.4194             0.0012             27
```
</details>

**Explained.** For cut-offs from the 1st to the 60th score percentile in steps of 2 points: approval rate and bad rate of what would be approved.
Declining below 621 would turn away 13% of the holdout book and cut its bad rate from 0.55% to 0.34%; below 651, 40% declined and
the bad rate falls to 0.18%.

#### Cell 66 · markdown

> Chart: approval rate vs bad rate of the approved book, one point per cut-off.

#### Cell 67 · code

```python
# Chart: approval rate vs bad rate of the approved book, one point per cut-off
fig, ax = plt.subplots()
ax.plot(cutoff_table["approval_rate"] * 100, cutoff_table["approved_bad_rate"] * 100, color=COLORS[0])
for share in [0.95, 0.80, 0.60]:
    row = cutoff_table.iloc[(cutoff_table["approval_rate"] - share).abs().argmin()]
    ax.plot(row["approval_rate"] * 100, row["approved_bad_rate"] * 100, "o", color=COLORS[1])
    ax.annotate(f"cut-off {row['cutoff']:.0f}", (row["approval_rate"] * 100, row["approved_bad_rate"] * 100), textcoords="offset points", xytext=(6, 6), fontsize=8)
ax.invert_xaxis()
ax.set_xlabel("Applications approved (%)")
ax.set_ylabel("Bad rate of approved loans (%)")
ax.set_title("Each step up in the cut-off buys a lower bad rate with fewer approvals")
fig.savefig(OUTPUT_FOLDER / "cutoff_tradeoff.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** The trade-off curve with three marked cut-offs (95%, 80%, 60% approval). The x-axis is inverted so moving right means approving more.

#### Cell 68 · markdown

> **Takeaway:** Freddie Mac loans were all approved by someone, so this curve shows how the scorecard would have re-ranked an
> already-approved book; the declined applications are not in the data (reject inference is out of scope).

**Explained.** **Reject inference** is the missing piece: Freddie's data only contains approved loans, so the curve re-ranks an approved book. A real
lender would also have to estimate how declined applicants would have performed.

#### Cell 69 · markdown

> ## 10. Checks

#### Cell 70 · code

```python
# Check 1: the fit and holdout samples only hold training-window vintages; test vintages come after the training labels end
fit_last_quarter = banded.loc[banded["sample"].isin(["fit", "holdout"]), "loan_id"].str[1:5].max()
test_first_quarter = banded.loc[banded["sample"] == "test", "loan_id"].str[1:5].min() if (banded["sample"] == "test").any() else "none"

print(f"Last fit/holdout vintage: 20{fit_last_quarter}; first test vintage: {'20' + test_first_quarter if test_first_quarter != 'none' else 'none'}")
passed = test_first_quarter != "none" and fit_last_quarter < test_first_quarter
check_results.append(["test vintages after fit vintages", "test exists and is later", f"{fit_last_quarter} / {test_first_quarter}", passed])
assert passed, "No out-of-time test sample"
```

<details><summary>Output on the full data</summary>

```text
Last fit/holdout vintage: 2019Q4; first test vintage: 2022Q1
```
</details>

**Explained.** The loan id's characters 1–4 (`16Q1`) are compared as text: the last fit vintage 2019Q4 is before the first test vintage 2022Q1.

#### Cell 71 · markdown

> Check 2: every scorecard coefficient is negative (higher WOE = safer = lower PD).

#### Cell 72 · code

```python
# Check 2: every scorecard coefficient is negative (higher WOE = safer = lower PD)
wrong_sign = int((model.params[model_columns] >= 0).sum())

print(f"Coefficients with the wrong sign: expected 0, got {wrong_sign}")
check_results.append(["all coefficients negative", 0, wrong_sign, wrong_sign == 0])
assert wrong_sign == 0, "A coefficient has the wrong sign"
```

<details><summary>Output on the full data</summary>

```text
Coefficients with the wrong sign: expected 0, got 0
```
</details>

**Explained.** All four coefficients are negative.

#### Cell 73 · markdown

> Check 3: on the fit sample, the average predicted PD equals the observed bad rate (a property of logistic regression with an intercept).

#### Cell 74 · code

```python
# Check 3: on the fit sample, the average predicted PD equals the observed bad rate (a property of logistic regression with an intercept)
fit_rows = banded[banded["sample"] == "fit"]
gap = abs(fit_rows["pd"].mean() - fit_rows["default_24m"].mean())

print(f"Fit sample: mean predicted PD {fit_rows['pd'].mean():.6f}, observed bad rate {fit_rows['default_24m'].mean():.6f}")
check_results.append(["mean PD = bad rate on fit", "gap < 1e-6", f"{gap:.2e}", gap < 1e-6])
assert gap < 1e-6, "Mean PD does not match the bad rate on the fit sample"
```

<details><summary>Output on the full data</summary>

```text
Fit sample: mean predicted PD 0.005127, observed bad rate 0.005127
```
</details>

**Explained.** A property of maximum-likelihood logistic regression with an intercept: the score equation for the intercept forces
$\sum_i (y_i - \hat p_i) = 0$, so the mean predicted PD equals the observed bad rate *on the fit sample*. A mismatch would mean the
model was not fitted or the PDs were computed differently from the fit.

#### Cell 75 · markdown

> Check 4: the points table reproduces the score (sum of band points = score, within rounding).

#### Cell 76 · code

```python
# Check 4: the points table reproduces the score (sum of band points = score, within rounding)
check_loans = banded[banded["sample"] == "holdout"].head(200).copy()
check_loans["points_total"] = 0.0
for column in model_columns:
    characteristic = column.replace("woe_", "")
    lookup = points_table[points_table["characteristic"] == characteristic].set_index("band")["points"]
    check_loans["points_total"] = check_loans["points_total"] + check_loans[characteristic].map(lookup)
largest_gap = float((check_loans["points_total"] - check_loans["score"]).abs().max())

print(f"Largest gap between points total and score on 200 holdout loans: {largest_gap:.2f} (rounding allows {0.5 * len(model_columns):.1f})")
passed = largest_gap <= 0.5 * len(model_columns)
check_results.append(["points table reproduces score", f"<= {0.5 * len(model_columns)}", round(largest_gap, 2), passed])
assert passed, "Points table does not reproduce the score"
```

<details><summary>Output on the full data</summary>

```text
Largest gap between points total and score on 200 holdout loans: 1.54 (rounding allows 2.0)
```
</details>

**Explained.** The points table must reproduce the score: for 200 holdout loans, the sum of their band points differs from the exact score by at
most 1.54 points, within the rounding allowance (0.5 per characteristic).

#### Cell 77 · markdown

> ## 11. Save
>
> Later notebooks (staging, monitoring) read the scored population, the WOE and points tables, and the champion choice.

#### Cell 78 · code

```python
# Save the result tables
scored = banded[["loan_id", "sample", "default_24m", "score", "pd", "challenger_pd"] + kept]
con.sql("CREATE TABLE scored_loans AS SELECT * FROM scored ORDER BY loan_id")
con.sql("CREATE TABLE woe_table AS SELECT * FROM woe_table")
con.sql("CREATE TABLE points_table AS SELECT * FROM points_table")
coefficient_rows = coefficients.reset_index().rename(columns={"index": "term"})
con.sql("CREATE TABLE coefficients AS SELECT * FROM coefficient_rows")
con.sql("CREATE TABLE gini AS SELECT * FROM gini")
con.sql("CREATE TABLE calibration_by_band AS SELECT * FROM calibration")
con.sql(f"CREATE TABLE model_choice AS SELECT '{champion}' AS champion, {factor} AS factor, {offset} AS offset")
con.sql("CREATE TABLE run_info AS SELECT * FROM source.run_info")
con.sql("CREATE TABLE vif AS SELECT * FROM vif_table")
```

<details><summary>Output on the full data</summary>

```text
┌───────┐
│ Count │
│ int64 │
├───────┤
│     4 │
└───────┘
```
</details>

**Explained.** `scored_loans` (every loan's score, PD and bands) is what 4.01 staging and 6.01 monitoring read. `coefficients` and `vif` record the
model; `model_choice` the champion and scaling.

#### Cell 79 · markdown

> Check 5: the saved tables.

#### Cell 80 · code

```python
# Check 5: the saved tables
expected_tables = ["calibration_by_band", "coefficients", "gini", "model_choice", "points_table", "run_info", "scored_loans", "vif", "woe_table"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())

print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['calibration_by_band', 'coefficients', 'gini', 'model_choice', 'points_table', 'run_info', 'scored_loans', 'vif', 'woe_table']
Actual tables:   ['calibration_by_band', 'coefficients', 'gini', 'model_choice', 'points_table', 'run_info', 'scored_loans', 'vif', 'woe_table']
```
</details>

**Explained.** 9 tables saved, as expected.

#### Cell 81 · markdown

> All check results in one table.

#### Cell 82 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 5 of 5

                              check  \
0  test vintages after fit vintages   
1         all coefficients negative   
2         mean PD = bad rate on fit   
3     points table reproduces score   
4                      saved tables   

                                            expected  \
0                           test exists and is later   
1                                                  0   
2                                         gap < 1e-6   
3                                             <= 2.0   
4  [calibration_by_band, coefficients, gini, mode...   

                                              actual  passed  
0                                        19Q4 / 22Q1    True  
1                                                  0    True  
2                                           0.00e+00    True  
3                                               1.54    True  
4  [calibration_by_band, coefficients, gini, mode...    True
```
</details>

**Explained.** 5 of 5 checks passed.

#### Cell 83 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 84 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\scorecard.duckdb
Run time: 1.9 minutes
```
</details>

## What to take away

- Final scorecard: credit score, number of borrowers, LTV and DTI; coefficients near −1 for FICO and borrowers, VIFs ≈ 1.
- Credit score dominates (IV 0.75, 108-point range) but the others each move a loan by about one doubling of the odds.
- Ranking holds out of time (Gini 0.59 on 2022–24 vintages vs 0.56 in time); the gradient-boosting challenger adds nothing robust.
- The PD *level* does not hold out of time (1.42% observed vs ~0.5% predicted): vintages worsened for reasons not on the
  application, which is why IFRS 9 uses a behavioural PD plus forward-looking scenarios on top.


---

# 3.02 12-month PD

*Notebook:* `notebooks/3_model_development/02_pd_12m.ipynb` · 61 cells

**What this notebook is for.** The origination scorecard only knows the application. Once a loan is on the book, the strongest
information is **how the borrower has been paying**: are they 30 days late now, were they 60 days late six months ago, have they been
in forbearance, was the loan modified, how much equity do they have today? A **behavioural PD** uses that information to predict
default in the next 12 months for every performing loan. In a bank this is the model that feeds the monthly impairment run, the
watch list and, here, IFRS 9: stage 1 ECL uses a 12-month PD, and staging (4.01) compares today's PD with the PD at origination.

**Design.**
- *Observation unit*: a **snapshot** = one performing loan at one quarter end (March, June, September, December), at least 6 months
  on book and not inside an open default episode.
- *Label*: a new default episode starts in the next 12 months (fully observed windows only).
- *Windows*: train on snapshots March 2017–June 2021 (labels end June 2022), test out of time on March 2023–June 2025.
- *Model*: logistic regression on banded characteristics (one coefficient per band, like a points table), with
  **cluster-robust standard errors** because each loan appears in up to 18 snapshots.
- *Scoring*: the same model scores the live book at T − 1 and T for staging and ECL.

**Full-data headline results.** Train: 1.81 million snapshots, 7,309 defaults (0.40%). Test: 3.08 million, 18,690 defaults (0.61%).
Gini 0.78 in time and **0.81 out of time**: excellent ranking. But out of time, **observed defaults are 1.89× the predicted number**:
the model, trained on a period that included COVID forbearance (when defaults were suppressed), under-predicts the level in
2023–25. Payment history dominates: a 60-DPD episode in the last 12 months multiplies the odds by 33. All 5 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 3.02 12-month PD
>
> **Question:** which live loans will default in the next year?
>
> The origination scorecard only knows the application. Once a loan is on the book we also see **how it has behaved**:
> missed payments, forbearance, modifications, how much has been paid down, and what the house is worth now.
> Portfolio monitoring teams call this a **behavioural** PD. Under IFRS 9 it gives the 12-month PD for Stage 1 loans,
> and the starting point for the lifetime PD.
>
> This notebook:
> 1. takes quarter-end **snapshots** of performing loans (MOB 6 or more) and labels each one: did a new default start in the next 12 months?
> 2. describes each snapshot with origination and behaviour characteristics, grouped into bands,
> 3. fits a logistic regression on 2017-2021 snapshots and tests it out of time on 2023-2025 snapshots,
> 4. checks ranking (Gini with intervals) and calibration (observed vs predicted by quarter and by PD band),
> 5. scores the live book at T - 1 and T for staging and ECL.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
import statsmodels.formula.api as smf
from sklearn.metrics import roc_auc_score
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths and model choices
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

SOURCE_DB = PROJECT / "data/db/eda.duckdb"
DB_FILE = PROJECT / "data/db/pd_12m.duckdb"
TMP_DB_FILE = PROJECT / "data/db/pd_12m.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/pd_12m"

HORIZON = 12             # months ahead the PD covers
MIN_MOB = 6              # behavioural PD starts at 6 months on book (design rule)
LOOKBACK = 12            # months of payment history summarised at each snapshot
BOOTSTRAP_RESAMPLES = 200
BOOTSTRAP_MAX_ROWS = 200_000  # each resample draws at most this many snapshots (keeps the full run fast)
PD_BANDS = 10            # equal-sized PD bands for the calibration check
MIN_BAND_SNAPSHOTS = 1000  # smaller bands are merged into the most common band (too few to estimate)
BAND_COLUMNS = ["fico_band", "eltv_band", "dti_band", "dpd_now", "worst_dpd_12m", "forbearance_12m",
                "ever_modified", "mob_band", "occupancy_status"]

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** - `HORIZON = 12`: the PD covers the next 12 months.
- `MIN_MOB = 6`: at least 6 months of history before a behavioural score makes sense (design rule).
- `LOOKBACK = 12`: payment history summarised over the last 12 reported months.
- `BOOTSTRAP_RESAMPLES = 200`, `BOOTSTRAP_MAX_ROWS = 200_000`: a lighter bootstrap than the scorecard's, because there are millions
  of snapshots (see cell 34 for why it is still fair).
- `MIN_BAND_SNAPSHOTS = 1000`: bands thinner than this are merged.
- `BAND_COLUMNS`: the nine characteristics of the model.

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database and attach eda read-only as "source"
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{SOURCE_DB}' AS source (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM source.run_info").fetchall()[0][0])
print(f"T (last reporting month) = {T:%Y-%m}")
con.sql("SELECT model, role, start_month, end_month FROM source.windows WHERE model IN ('pd_12m', 'ecl')").df()
```

<details><summary>Output on the full data</summary>

```text
T (last reporting month) = 2026-06

    model   role start_month  end_month
0  pd_12m  train  2017-03-01 2021-06-01
1  pd_12m   test  2023-03-01 2025-06-01
2     ecl  train  2026-05-01 2026-05-01
3     ecl   test  2026-06-01 2026-06-01
```
</details>

**Explained.** Windows from `eda.windows`: train March 2017–June 2021, test March 2023–June 2025, and the two ECL dates.

#### Cell 9 · markdown

> ## 2. Payment history at every month
>
> For every loan-month we summarise what the loan did over the last 12 reported months (this month included):
> the worst delinquency, how many months were in forbearance, and whether it has ever been modified.
> `ROWS BETWEEN 11 PRECEDING AND CURRENT ROW` means "this row and the 11 rows before it" for the same loan.
> (1.01 found only a handful of reporting gaps, so 12 rows is 12 calendar months for almost every loan.)
>
> 90+ days past due months *outside* forbearance are defaults, and defaulted loans are not scored, so the worst delinquency that remains
> is mostly 30 or 60 days, plus 90+ days hidden inside forbearance.

**Explained.** **Look-back features with window functions.** `ROWS BETWEEN 11 PRECEDING AND CURRENT ROW` is a sliding 12-row frame per loan. Since
1.01 found only 4 reporting gaps, 12 rows is 12 calendar months for practically every loan.

#### Cell 10 · code

```python
# Look-back features for every loan-month
con.sql(f'''
    CREATE TEMP TABLE month_history AS
    SELECT loan_id, period_month, mob, current_upb, estimated_ltv, current_interest_rate,
           zero_balance_code, delinquency_status, dpd_bucket, is_forbearance,
           max(coalesce(dpd_bucket, 0)) OVER last_months           AS worst_dpd_12m,
           sum(is_forbearance::INT) OVER last_months               AS forbearance_months_12m,
           max(modification_flag IS NOT NULL) OVER all_months      AS ever_modified
    FROM source.loan_months
    WINDOW last_months AS (PARTITION BY loan_id ORDER BY period_month ROWS BETWEEN {LOOKBACK - 1} PRECEDING AND CURRENT ROW),
           all_months AS (PARTITION BY loan_id ORDER BY period_month ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
''')
con.sql("SELECT worst_dpd_12m, count(*) AS loan_months FROM month_history GROUP BY 1 ORDER BY 1 LIMIT 6").df()
```

<details><summary>Output on the full data</summary>

```text
worst_dpd_12m  loan_months
0              0     25288618
1              1       706609
2              2       125789
3              3        65899
4              4        39999
5              5        38757
```
</details>

**Explained.** Three features per loan-month:
- `worst_dpd_12m` = the worst delinquency bucket in the last 12 months (`max(coalesce(dpd_bucket, 0))`, NULL statuses such as `RA`
  counted as 0 here because defaulted months are excluded anyway);
- `forbearance_months_12m` = months in forbearance in the last 12;
- `ever_modified` = any modification so far (`all_months` frame from the first row to now; `max(boolean)` is true if any is true).

Note the output: there are months with `worst_dpd_12m` of 3, 4, 5 even though 90+ outside forbearance is a default. These are 90+
months inside forbearance (not defaults by definition) or months in the 12-month look-back after a cured episode.

#### Cell 11 · markdown

> Months inside an open default episode (these loans are already defaulted, so they are not scored).

#### Cell 12 · code

```python
# Months inside an open default episode (these loans are already defaulted, so they are not scored)
con.sql('''
    CREATE TEMP TABLE months_in_default AS
    SELECT m.loan_id, m.period_month
    FROM source.loan_months AS m
    JOIN source.default_episodes AS e
      ON e.loan_id = m.loan_id
     AND m.period_month >= e.default_month
     AND (e.cure_month IS NULL OR m.period_month < e.cure_month)
''')
print(f"Loan-months inside a default episode: {con.sql('SELECT count(*) FROM months_in_default').fetchall()[0][0]:,}")
```

<details><summary>Output on the full data</summary>

```text
Loan-months inside a default episode: 108,061
```
</details>

**Explained.** Months in an open default episode are excluded from scoring: a defaulted loan has PD = 1 and sits in stage 3.

#### Cell 13 · markdown

> ## 3. Snapshots and labels
>
> A **snapshot** is one loan on one quarter-end date. We keep it if, on that date, the loan:
> - is in a 12-month PD window (train: March 2017 - June 2021; test: March 2023 - T - 12 months),
> - has a balance, has not left the data, and its status is known (not `XX`),
> - is **not** inside an open default episode,
> - is at least 6 months on book.
>
> The same rules give the **live book** at T - 1 and T (the ECL windows), at every MOB and on any month-end; those have no label yet.

**Explained.** The same rules define the **live book** at T − 1 and T, at every month on book (no MOB ≥ 6 restriction, because the live book must
include young loans too; they are scored by the same model even though it was fitted on MOB ≥ 6).

#### Cell 14 · code

```python
# Snapshot candidates: model windows (quarter-ends) and ECL dates, performing loans only
con.sql('''
    CREATE TEMP TABLE snapshots AS
    SELECT CASE WHEN w.model = 'ecl' THEN 'live_' || w.role ELSE w.role END AS role,
           h.*
    FROM month_history AS h
    JOIN source.windows AS w
      ON (w.model = 'pd_12m' AND h.period_month BETWEEN w.start_month AND w.end_month AND month(h.period_month) IN (3, 6, 9, 12))
      OR (w.model = 'ecl' AND h.period_month = w.start_month)
    LEFT JOIN months_in_default AS d ON d.loan_id = h.loan_id AND d.period_month = h.period_month
    WHERE h.current_upb > 0
      AND h.zero_balance_code IS NULL
      AND h.delinquency_status <> 'XX'
      AND d.loan_id IS NULL
''')
con.sql("SELECT role, count(*) AS snapshots, count(DISTINCT loan_id) AS loans FROM snapshots GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role  snapshots   loans
0   live_test     339072  339072
1  live_train     338674  338674
2        test    3224156  376441
3       train    2402836  353708
```
</details>

**Explained.** The `JOIN ... ON (pd_12m window and quarter end) OR (ecl date)` picks training/test quarter ends and the two ECL dates in one pass,
labelling the latter `live_train` (T − 1) and `live_test` (T). 2.4 million training and 3.2 million test candidate snapshots;
339,072 live performing loans at T.

#### Cell 15 · markdown

> The **label** for a train or test snapshot: did a new default episode start in the 12 months *after* the snapshot date?
> The label only counts if those 12 months are fully observed: the window ends by T and the loan still reports then or left the data before.

#### Cell 16 · code

```python
# Each loan's last report and exit month (any zero-balance code)
con.sql('''
    CREATE TEMP TABLE loan_ends AS
    SELECT loan_id, max(period_month) AS last_report,
           min(period_month) FILTER (WHERE zero_balance_code IS NOT NULL) AS exit_month
    FROM source.loan_months
    GROUP BY loan_id
''')
con.sql("SELECT count(*) AS loans, count(exit_month) AS loans_that_left FROM loan_ends").df()
```

<details><summary>Output on the full data</summary>

```text
loans  loans_that_left
0  577055           233286
```
</details>

**Explained.** Per-loan last report and exit month, for the "fully observed" rule.

#### Cell 17 · markdown

> Label train and test snapshots: a new default within the next 12 months, with the window fully observed.

#### Cell 18 · code

```python
# Label train and test snapshots: a new default within the next 12 months, with the window fully observed
con.sql(f'''
    CREATE TEMP TABLE labelled AS
    SELECT s.*,
           (s.period_month + INTERVAL {HORIZON} MONTH)::DATE AS window_end,
           EXISTS (SELECT 1 FROM source.default_episodes AS e
                   WHERE e.loan_id = s.loan_id AND e.default_month > s.period_month
                     AND e.default_month <= (s.period_month + INTERVAL {HORIZON} MONTH)::DATE) AS defaulted
    FROM snapshots AS s
    JOIN loan_ends AS x ON x.loan_id = s.loan_id
    WHERE s.role IN ('train', 'test')
      AND s.mob >= {MIN_MOB}
      AND (s.period_month + INTERVAL {HORIZON} MONTH)::DATE <= DATE '{T:%Y-%m-%d}'
      AND (x.last_report >= (s.period_month + INTERVAL {HORIZON} MONTH)::DATE
           OR x.exit_month <= (s.period_month + INTERVAL {HORIZON} MONTH)::DATE)
''')
con.sql("SELECT role, count(*) AS snapshots, sum(defaulted::INT) AS defaults, avg(defaulted::INT) AS default_rate FROM labelled GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role  snapshots  defaults  default_rate
0   test    3079743   18690.0      0.006069
1  train    1814042    7309.0      0.004029
```
</details>

**Explained.** Label = a new episode in (snapshot, snapshot + 12 months]. MOB ≥ 6 and fully observed windows only. 0.40% train, 0.61% test: the test
period is 50% riskier.

#### Cell 19 · markdown

> ## 4. Characteristics in bands
>
> Each characteristic is grouped into a few bands, with "missing" as its own band. Bands keep the model readable
> (one coefficient per band, like a points table) and stop a few extreme values from steering it.
>
> | Characteristic | Why it matters |
> | --- | --- |
> | credit score band (origination) | the borrower's credit history when the loan was made |
> | estimated current LTV (Freddie's AVM) | equity today: low equity means less to lose by walking away. Published from April 2017 only |
> | DTI band (origination) | payment burden |
> | delinquency now | 0, 30 or 60 days past due today |
> | worst delinquency in the last 12 months | recent trouble that has since cured |
> | forbearance in the last 12 months | payment relief that may hide stress |
> | ever modified | the terms were changed because the borrower struggled |
> | months on book | risk rises in the early years and fades as equity builds |
> | occupancy | investors walk away more readily than owner-occupiers |

**Explained.** Why each characteristic is there, in underwriting terms. Two are worth stressing. **Estimated current LTV (ELTV)** is Freddie's
automated valuation of the property today: it captures house-price movements since origination, so it is the channel through which
the housing market enters the PD. **Months on book** captures the seasoning curve of 2.01. ELTV is only published from April 2017,
which is one reason the training window starts in March 2017.

#### Cell 20 · code

```python
# Combine snapshots (labelled and live) with origination fields, ready for banding
con.sql('''
    CREATE TEMP TABLE model_rows AS
    SELECT s.role, s.loan_id, s.period_month, s.mob, s.estimated_ltv, s.dpd_bucket, s.worst_dpd_12m,
           s.forbearance_months_12m, s.ever_modified, s.window_end, s.defaulted,
           l.fico_band, l.dti_band, l.occupancy_status
    FROM (SELECT role, loan_id, period_month, mob, estimated_ltv, dpd_bucket, worst_dpd_12m, forbearance_months_12m,
                 ever_modified, window_end, defaulted FROM labelled
          UNION ALL
          SELECT role, loan_id, period_month, mob, estimated_ltv, dpd_bucket, worst_dpd_12m, forbearance_months_12m,
                 ever_modified, NULL, NULL FROM snapshots WHERE role LIKE 'live_%') AS s
    JOIN source.loans AS l ON l.loan_id = s.loan_id
''')
con.sql("SELECT role, count(*) AS rows FROM model_rows GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
role     rows
0   live_test   339072
1  live_train   338674
2        test  3079743
3       train  1814042
```
</details>

**Explained.** Training/test snapshots (with labels) and live snapshots (without) are stacked with `UNION ALL`, then joined to origination fields
(FICO band, DTI band, occupancy).

#### Cell 21 · markdown

> Bands for the model (missing values get their own band).

#### Cell 22 · code

```python
# Bands for the model (missing values get their own band)
con.sql('''
    CREATE TEMP TABLE banded_snapshots AS
    SELECT role, loan_id, period_month, mob, window_end, defaulted,
           coalesce(fico_band, '0: missing') AS fico_band,
           coalesce(dti_band, '0: missing')  AS dti_band,
           CASE WHEN estimated_ltv IS NULL OR estimated_ltv >= 999 THEN '0: missing'
                WHEN estimated_ltv <= 50 THEN '1: <=50' WHEN estimated_ltv <= 70 THEN '2: 51-70'
                WHEN estimated_ltv <= 80 THEN '3: 71-80' WHEN estimated_ltv <= 90 THEN '4: 81-90'
                ELSE '5: >90' END AS eltv_band,
           CASE WHEN dpd_bucket = 0 THEN '0: current' WHEN dpd_bucket = 1 THEN '1: 30 dpd' ELSE '2: 60+ dpd' END AS dpd_now,
           CASE WHEN worst_dpd_12m = 0 THEN '0: none' WHEN worst_dpd_12m = 1 THEN '1: 30 dpd' ELSE '2: 60+ dpd' END AS worst_dpd_12m,
           CASE WHEN forbearance_months_12m = 0 THEN '0: none' ELSE '1: some' END AS forbearance_12m,
           CASE WHEN ever_modified THEN '1: yes' ELSE '0: no' END AS ever_modified,
           CASE WHEN mob < 24 THEN '1: <24' WHEN mob < 60 THEN '2: 24-59' ELSE '3: 60+' END AS mob_band,
           coalesce(occupancy_status, 'missing') AS occupancy_status
    FROM model_rows
    ORDER BY role, loan_id, period_month
''')
snapshots = con.sql("SELECT * FROM banded_snapshots").df()
snapshots[snapshots["role"] == "train"]["dpd_now"].value_counts()
```

<details><summary>Output on the full data</summary>

```text
dpd_now
0: current    1778455
2: 60+ dpd      22650
1: 30 dpd       12937
Name: count, dtype: int64
```
</details>

**Explained.** Bands. ELTV ≥ 999 is Freddie's "not available" code. Delinquency now: 0 / 30 / 60+ (60+ here means 60–89 or 90+ inside forbearance).
Months on book: < 24, 24–59, 60+.

#### Cell 23 · markdown

> A band with very few training snapshots (for example "credit score missing": a handful of loans, no defaults) cannot be estimated:
> the regression would push its coefficient towards minus infinity and fail to converge. Such bands are merged into the most common band
> of their characteristic, which is also used as the **reference band** the other bands are compared with.

**Explained.** **Why merge tiny bands.** With a few hundred snapshots and no defaults, maximum likelihood pushes that band's coefficient to −∞
(perfect separation) and the fit fails or gives absurd numbers. Merging into the most common band (which becomes the reference) is
the standard fix.

#### Cell 24 · code

```python
# Merge bands with too few training snapshots into the most common band, which becomes the reference band
reference_bands = {}
for characteristic in BAND_COLUMNS:
    counts = snapshots.loc[snapshots["role"] == "train", characteristic].value_counts()
    most_common = counts.index[0]
    small_bands = counts[counts < MIN_BAND_SNAPSHOTS].index.tolist()
    snapshots.loc[snapshots[characteristic].isin(small_bands), characteristic] = most_common
    reference_bands[characteristic] = most_common
    print(f"{characteristic:17} reference: {most_common:12} merged: {small_bands}")
```

<details><summary>Output on the full data</summary>

```text
fico_band         reference: 6: 780+      merged: ['0: missing']

eltv_band         reference: 2: 51-70     merged: []

dti_band          reference: 4: 36-42     merged: ['6: >50']

dpd_now           reference: 0: current   merged: []

worst_dpd_12m     reference: 0: none      merged: []

forbearance_12m   reference: 0: none      merged: []

ever_modified     reference: 0: no        merged: []

mob_band          reference: 1: <24       merged: []

occupancy_status  reference: P            merged: []
```
</details>

**Explained.** FICO "missing" and DTI "> 50" are merged into the reference bands (780+ and 36–42).

#### Cell 25 · markdown

> Default rate by band on the training snapshots, to see each characteristic before modelling.

#### Cell 26 · code

```python
# Default rate by band on the training snapshots, to see each characteristic before modelling
train = snapshots[snapshots["role"] == "train"].copy()
train["defaulted"] = train["defaulted"].astype(int)
band_parts = []
for characteristic in ["eltv_band", "dpd_now", "worst_dpd_12m", "forbearance_12m", "ever_modified", "mob_band"]:
    rates = train.groupby(characteristic)["defaulted"].agg(["count", "sum", "mean"]).reset_index()
    rates.columns = ["band", "snapshots", "defaults", "default_rate"]
    rates.insert(0, "characteristic", characteristic)
    band_parts.append(rates)
band_rates = pd.concat(band_parts, ignore_index=True)
band_rates.round(4)
```

<details><summary>Output on the full data</summary>

```text
characteristic        band  snapshots  defaults  default_rate
0         eltv_band  0: missing     184681       808        0.0044
1         eltv_band     1: <=50     412078      1176        0.0029
2         eltv_band    2: 51-70     661503      2599        0.0039
3         eltv_band    3: 71-80     331161      1406        0.0042
4         eltv_band    4: 81-90     177483      1013        0.0057
5         eltv_band      5: >90      47136       307        0.0065
6           dpd_now  0: current    1778455      3335        0.0019
7           dpd_now   1: 30 dpd      12937      1282        0.0991
8           dpd_now  2: 60+ dpd      22650      2692        0.1189
9     worst_dpd_12m     0: none    1719862      2317        0.0013
10    worst_dpd_12m   1: 30 dpd      52331      1587        0.0303
11    worst_dpd_12m  2: 60+ dpd      41849      3405        0.0814
12  forbearance_12m     0: none    1764729      4637        0.0026
13  forbearance_12m     1: some      49313      2672        0.0542
14    ever_modified       0: no    1811850      7158        0.0040
15    ever_modified      1: yes       2192       151        0.0689
16         mob_band      1: <24    1082997      3955        0.0037
... (truncated; full output in the notebook)
```
</details>

**Explained.** One-way default rates on the training snapshots. The behavioural signal is huge: current loans 0.19%, 30 DPD now 9.9%, 60+ DPD now
11.9%; no delinquency in the last 12 months 0.13%, a 60+ DPD month in the last 12 months 8.1%. ELTV adds a gentler gradient (0.29% at
≤ 50% to 0.65% above 90%).

#### Cell 27 · markdown

> **What to look for:** a loan 30 or 60 days past due today should default far more often than a current one, and recent
> delinquency should matter even after it cured. That is the behavioural signal the scorecard cannot see.

#### Cell 28 · markdown

> ## 5. Fit the logistic regression
>
> $$\ln\frac{p}{1-p} = \beta_0 + \sum_j \beta_{j,\text{band}}$$
>
> Each band gets its own coefficient, measured against the most common band of that characteristic (the **reference band**, coefficient 0).
> `C(dpd_now, Treatment(reference='0: current'))` in the formula tells statsmodels to treat the field as bands, not as a number,
> and which band to compare the others with.
>
> **One loan appears in many snapshots** (up to 18 quarter-ends in the training window), so its snapshots are not independent.
> We use **cluster-robust standard errors** grouped by loan: the coefficients stay the same, but their intervals widen to reflect
> that we have fewer independent loans than snapshots.

**Explained.** **Reference-band (treatment) coding.** Each non-reference band gets a coefficient = its log-odds difference from the reference band,
holding the other characteristics fixed. `exp(coefficient)` is the odds ratio.

**Cluster-robust standard errors.** Snapshots of the same loan are correlated (a borrower who is risky in March is risky in June).
Ordinary standard errors would treat 1.8 million snapshots as 1.8 million independent pieces of information. The sandwich
estimator with clusters = loans keeps the coefficients but computes their variance from loan-level sums of scores, so intervals
reflect the 275k independent loans instead.

#### Cell 29 · code

```python
# Fit on the training snapshots, with standard errors clustered by loan
terms = []
for characteristic in BAND_COLUMNS:
    terms.append(f"C({characteristic}, Treatment(reference='{reference_bands[characteristic]}'))")
formula = "defaulted ~ " + " + ".join(terms)
print(formula)
loan_groups = pd.factorize(train["loan_id"])[0]
model = smf.logit(formula, data=train).fit(disp=0, cov_type="cluster", cov_kwds={"groups": loan_groups})

coefficients = pd.DataFrame({"coefficient": model.params, "std_error": model.bse, "p_value": model.pvalues})
coefficients["ci_low"], coefficients["ci_high"] = model.conf_int()[0], model.conf_int()[1]
coefficients.round(3)
```

<details><summary>Output on the full data</summary>

```text
defaulted ~ C(fico_band, Treatment(reference='6: 780+')) + C(eltv_band, Treatment(reference='2: 51-70')) + C(dti_band, Treatment(reference='4: 36-42')) + C(dpd_now, Treatment(reference='0: current')) + C(worst_dpd_12m, Treatment(reference='0: none')) + C(forbearance_12m, Treatment(reference='0: none')) + C(ever_modified, Treatment(reference='0: no')) + C(mob_band, Treatment(reference='1: <24')) + C(occupancy_status, Treatment(reference='P'))

                                                    coefficient  std_error  \
Intercept                                                -7.111      0.087   
C(fico_band, Treatment(reference='6: 780+'))[T....        1.157      0.237   
C(fico_band, Treatment(reference='6: 780+'))[T....        1.209      0.099   
C(fico_band, Treatment(reference='6: 780+'))[T....        1.040      0.087   
C(fico_band, Treatment(reference='6: 780+'))[T....        0.783      0.085   
C(fico_band, Treatment(reference='6: 780+'))[T....        0.286      0.088   
C(eltv_band, Treatment(reference='2: 51-70'))[T...        0.226      0.071   
C(eltv_band, Treatment(reference='2: 51-70'))[T...       -0.106      0.062   
C(eltv_band, Treatment(reference='2: 51-70'))[T... 
... (truncated; full output in the notebook)
```
</details>

**Explained.** The formula is built as text from the band list and the reference bands, then `smf.logit(formula, data).fit(cov_type="cluster",
cov_kwds={"groups": ...})`. `pd.factorize` turns loan ids into integer group codes. Selected odds ratios (all vs reference):

| Band | Odds ratio |
| --- | --- |
| worst DPD last 12 months 60+ | **32.9** |
| worst DPD last 12 months 30 | 10.2 |
| 60+ DPD now | 8.1 |
| 30 DPD now | 5.9 |
| FICO 620–659 (vs 780+) | 3.4 |
| ever modified | 2.0 |
| ELTV > 90% (vs 51–70%) | 1.8 |
| forbearance in last 12 months | **0.25** |

Three things to notice. Payment history dominates, as expected. FICO < 620 (3.2) is slightly below 620–659 (3.4): the < 620 band is
small and the two intervals overlap. And **forbearance has an odds ratio below 1**: in the training period (2017–2021) a loan in
forbearance was, by definition, not counted as defaulting while in relief, and most COVID forbearance loans recovered (2.02). This
is a training-period artefact, not a law of nature, and it is one reason the model under-predicts after 2022 when forbearance was a
sign of real hardship again.

#### Cell 30 · markdown

> Read each row as: compared with the reference band, how much does this band raise (positive) or lower (negative) the log-odds of default?
> `exp(coefficient)` is the **odds ratio**: 3.0 means three times the odds of the reference band.

**Explained.** An odds ratio of 3 does not mean three times the PD; for small PDs the two are close, for large PDs the PD multiplier is smaller.

#### Cell 31 · code

```python
# Chart: odds ratio per band with its 95% interval (log scale; 1 = same as the reference band)
bands_only = coefficients.drop(index="Intercept").copy()
bands_only["odds_ratio"] = np.exp(bands_only["coefficient"])
name_parts = bands_only.index.str.extract(r"C\((\w+).*\[T\.(.*)\]$")  # "C(dpd_now, ...)[T.1: 30 dpd]" -> dpd_now, 1: 30 dpd
labels = (name_parts[0] + " = " + name_parts[1]).tolist()
fig, ax = plt.subplots(figsize=(9, max(4, len(bands_only) * 0.28)))
errors = [bands_only["odds_ratio"] - np.exp(bands_only["ci_low"]), np.exp(bands_only["ci_high"]) - bands_only["odds_ratio"]]
ax.errorbar(bands_only["odds_ratio"], labels, xerr=np.clip(errors, 0, None), fmt="o", color=COLORS[0], capsize=3)
ax.axvline(1, color="#666666", linewidth=1)
ax.set_xscale("log")
ax.invert_yaxis()
ax.set_xlabel("Odds ratio vs the reference band (log scale, 95% cluster-robust interval)")
strongest = bands_only["odds_ratio"].idxmax()
strongest_label = labels[bands_only.index.get_loc(strongest)]
ax.set_title(f"Strongest risk signal: {strongest_label} ({bands_only.loc[strongest, 'odds_ratio']:.1f}x the odds of its reference band)")
ax.grid(axis="x", color="#e7e7e7")
fig.savefig(OUTPUT_FOLDER / "odds_ratios.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** A forest plot on a log axis (multiplicative effects are symmetric on a log scale). The regex
`C\((\w+).*\[T\.(.*)\]$` extracts the characteristic and band name from statsmodels' term labels.

#### Cell 32 · markdown

> **Takeaway:** current and recent delinquency should dominate; where an interval crosses 1, that band is not clearly different from its reference.

#### Cell 33 · code

```python
# Predicted 12-month PD for every snapshot (train, test and the live book)
snapshots["pd_12m"] = model.predict(snapshots)
snapshots.groupby("role")["pd_12m"].describe().round(4)
```

<details><summary>Output on the full data</summary>

```text
count    mean     std     min     25%     50%     75%     max
role                                                                         
live_test    339072.0  0.0039  0.0220  0.0001  0.0009  0.0012  0.0019  0.6541
live_train   338674.0  0.0038  0.0211  0.0001  0.0008  0.0012  0.0019  0.6473
test        3079743.0  0.0032  0.0177  0.0001  0.0007  0.0010  0.0017  0.7113
train       1814042.0  0.0040  0.0188  0.0001  0.0008  0.0012  0.0019  0.6914
```
</details>

**Explained.** `model.predict(snapshots)` applies the formula (including the band dummies) to every row. Live book at T: mean PD 0.39%, median
0.12%, maximum 65% (a loan 60 days late with a bad history).

#### Cell 34 · markdown

> ## 6. Ranking: Gini with 95% intervals
>
> Gini $= 2 \times \text{AUC} - 1$. The interval is a percentile bootstrap: 200 resamples, each drawing at most 200,000 snapshots
> with replacement. Drawing fewer rows than the sample has makes the interval a little **wider** than a full bootstrap (conservative),
> and resampling snapshots rather than loans makes it a little **narrower**; both effects are small next to the out-of-time gap we are looking for.

**Explained.** Why the cheap bootstrap is acceptable: drawing 200,000 rather than 3 million rows per resample *widens* the interval (smaller
samples), while resampling snapshots instead of loans *narrows* it (ignores correlation). Both are second order relative to the
question asked (does ranking hold out of time?).

#### Cell 35 · code

```python
# Gini and bootstrap interval on train and test
rng = np.random.default_rng(2016)
gini_rows = []
for role in ["train", "test"]:
    rows = snapshots[snapshots["role"] == role]
    y, p = rows["defaulted"].astype(int).to_numpy(), rows["pd_12m"].to_numpy()
    draw_size = min(len(y), BOOTSTRAP_MAX_ROWS)
    boot = []
    for _ in range(BOOTSTRAP_RESAMPLES):
        pick = rng.integers(0, len(y), draw_size)
        boot.append(2 * roc_auc_score(y[pick], p[pick]) - 1)
    gini_rows.append([role, len(y), int(y.sum()), 2 * roc_auc_score(y, p) - 1, np.percentile(boot, 2.5), np.percentile(boot, 97.5)])

gini = pd.DataFrame(gini_rows, columns=["role", "snapshots", "defaults", "gini", "ci_low", "ci_high"])
gini.to_csv(OUTPUT_FOLDER / "gini.csv", index=False)
gini.round(3)
```

<details><summary>Output on the full data</summary>

```text
role  snapshots  defaults   gini  ci_low  ci_high
0  train    1814042      7309  0.784   0.756    0.808
1   test    3079743     18690  0.806   0.784    0.828
```
</details>

**Explained.** Gini train 0.78 (0.76–0.81), test **0.81** (0.78–0.83). Behavioural models rank much better than application models (0.56–0.59 in
3.01) because current delinquency is such a strong signal.

#### Cell 36 · markdown

> ## 7. Calibration over time: observed vs predicted by quarter
>
> For each snapshot quarter: the average predicted PD against the share that actually defaulted, with a 95% Wilson interval.
> In the training quarters they match on average by construction; the test quarters show whether the model still holds out of time.

**Explained.** **Calibration over time** is the IFRS 9 question: does the PD *level* track reality, quarter by quarter?

#### Cell 37 · code

```python
# Observed vs predicted default rate per snapshot quarter
labelled_rows = snapshots[snapshots["role"].isin(["train", "test"])].copy()
labelled_rows["defaulted"] = labelled_rows["defaulted"].astype(int)
by_quarter = labelled_rows.groupby(["role", "period_month"]).agg(snapshots=("loan_id", "count"), defaults=("defaulted", "sum"),
                                                                 predicted=("pd_12m", "mean")).reset_index()
by_quarter["observed"] = by_quarter["defaults"] / by_quarter["snapshots"]
by_quarter["ci_low"], by_quarter["ci_high"] = proportion_confint(by_quarter["defaults"], by_quarter["snapshots"], method="wilson")
by_quarter.to_csv(OUTPUT_FOLDER / "observed_vs_predicted_by_quarter.csv", index=False)
by_quarter.tail(8).round(4)
```

<details><summary>Output on the full data</summary>

```text
C:\Users\Devesh\AppData\Local\Temp\ipykernel_9672\1254312370.py:9: UserWarning: obj.round has no effect with datetime, timedelta, or period dtypes. Use obj.dt.round(...) instead.
  by_quarter.tail(8).round(4)

     role period_month  snapshots  defaults  predicted  observed  ci_low  \
20  train   2019-09-01     113268       428     0.0033    0.0038  0.0034   
21  train   2019-12-01     117527       440     0.0034    0.0037  0.0034   
22  train   2020-03-01     125235       475     0.0032    0.0038  0.0035   
23  train   2020-06-01     129104       516     0.0070    0.0040  0.0037   
24  train   2020-09-01     128172       575     0.0067    0.0045  0.0041   
25  train   2020-12-01     134813       665     0.0059    0.0049  0.0046   
26  train   2021-03-01     151570       754     0.0049    0.0050  0.0046   
27  train   2021-06-01     176254       837     0.0039    0.0047  0.0044   

    ci_high  
20   0.0042  
21   0.0041  
22   0.0041  
23   0.0044  
24   0.0049  
25   0.0053  
26   0.0053  
27   0.0051
```
</details>

**Explained.** Per snapshot quarter, predicted (mean PD) vs observed (default share) with Wilson intervals. Note the COVID quarters in training:
June 2020 predicted 0.70% vs observed 0.40%. The model sees 30/60 DPD loans that, under forbearance, did not go on to default.

#### Cell 38 · markdown

> Chart: observed (with interval) and predicted 12-month default rate per snapshot quarter.

#### Cell 39 · code

```python
# Chart: observed (with interval) and predicted 12-month default rate per snapshot quarter
fig, ax = plt.subplots(figsize=(10, 5))
for number, role in enumerate(["train", "test"]):
    rows = by_quarter[by_quarter["role"] == role]
    ax.fill_between(rows["period_month"], rows["ci_low"] * 100, rows["ci_high"] * 100, color=COLORS[number], alpha=0.2, linewidth=0)
    ax.plot(rows["period_month"], rows["observed"] * 100, "o-", color=COLORS[number], label=f"{role}: observed (95% Wilson)")
    ax.plot(rows["period_month"], rows["predicted"] * 100, "--", color=COLORS[number], label=f"{role}: predicted")
ax.set_xlabel("Snapshot quarter")
ax.set_ylabel("Default in the next 12 months (%)")
test_rows = by_quarter[by_quarter["role"] == "test"]
ratio = test_rows["defaults"].sum() / test_rows["predicted"].mul(test_rows["snapshots"]).sum() if len(test_rows) else float("nan")
ax.set_title(f"Out of time, observed defaults are {ratio:.2f}x the predicted number")
ax.legend(fontsize=8)
fig.savefig(OUTPUT_FOLDER / "observed_vs_predicted_by_quarter.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Observed bands, observed points and dashed predicted lines for train and test. The title computes the out-of-time ratio:
**observed / predicted = 1.89**.

#### Cell 40 · markdown

> **Takeaway:** the training snapshots run through COVID forbearance, when defaults were held down, so the model may under-predict
> calmer later years; a persistent gap out of time is what the scenarios notebook and an overlay must address.

**Explained.** The consequence for IFRS 9: a PD that under-predicts by ~1.9× out of time cannot be used as it is. 3.04 adds the macro-economic
adjustment, and validation (5.03) rates this calibration gap; it is the main reason the model ECL needs a forward-looking layer.

#### Cell 41 · markdown

> ### Calibration by PD band (test)
>
> Cut the test snapshots into 10 equal-sized bands of predicted PD and compare predicted with observed in each.

**Explained.** Calibration by PD band answers a different question: is the under-prediction uniform or concentrated?

#### Cell 42 · code

```python
# Predicted vs observed per PD band on the test snapshots
test = labelled_rows[labelled_rows["role"] == "test"].copy()
test["pd_band"] = pd.qcut(test["pd_12m"].rank(method="first"), PD_BANDS, labels=False) + 1
calibration = test.groupby("pd_band").agg(snapshots=("loan_id", "count"), defaults=("defaulted", "sum"), predicted=("pd_12m", "mean")).reset_index()
calibration["observed"] = calibration["defaults"] / calibration["snapshots"]
calibration["ci_low"], calibration["ci_high"] = proportion_confint(calibration["defaults"], calibration["snapshots"], method="wilson")
calibration["inside_interval"] = (calibration["predicted"] >= calibration["ci_low"]) & (calibration["predicted"] <= calibration["ci_high"])
calibration.to_csv(OUTPUT_FOLDER / "calibration_by_pd_band.csv", index=False)
calibration.round(4)
```

<details><summary>Output on the full data</summary>

```text
pd_band  snapshots  defaults  predicted  observed  ci_low  ci_high  \
0        1     307975       135     0.0005    0.0004  0.0004   0.0005   
1        2     307974       166     0.0006    0.0005  0.0005   0.0006   
2        3     307974       209     0.0007    0.0007  0.0006   0.0008   
3        4     307974       243     0.0008    0.0008  0.0007   0.0009   
4        5     307975       320     0.0010    0.0010  0.0009   0.0012   
5        6     307974       499     0.0011    0.0016  0.0015   0.0018   
6        7     307974       586     0.0014    0.0019  0.0018   0.0021   
7        8     307974       944     0.0017    0.0031  0.0029   0.0033   
8        9     307974      1462     0.0022    0.0047  0.0045   0.0050   
9       10     307975     14126     0.0219    0.0459  0.0451   0.0466   

   inside_interval  
0             True  
1            False  
2             True  
3             True  
4             True  
5            False  
6            False  
7            False  
8            False  
9            False
```
</details>

**Explained.** `pd.qcut(pd_12m.rank(method="first"), 10)` makes exactly equal-sized bands even when many PDs tie. The low bands (1–5) are well
calibrated (0.05% predicted vs 0.04% observed in band 1); the gap opens in the riskier bands: band 9 0.22% predicted vs 0.47%
observed, band 10 2.2% vs 4.6%. The under-prediction sits in the loans that already show some stress.

#### Cell 43 · markdown

> Chart: calibration plot (predicted vs observed, both in %), with the 45-degree line.

#### Cell 44 · code

```python
# Chart: calibration plot (predicted vs observed, both in %), with the 45-degree line
fig, ax = plt.subplots(figsize=(6, 6))
observed = calibration["observed"] * 100
errors = [observed - calibration["ci_low"] * 100, calibration["ci_high"] * 100 - observed]
ax.errorbar(calibration["predicted"] * 100, observed, yerr=np.clip(errors, 0, None), fmt="o", color=COLORS[0], capsize=3)
highest = max(calibration["predicted"].max(), calibration["ci_high"].max()) * 100 * 1.05
ax.plot([0, highest], [0, highest], ":", color="#666666")
ax.set_xlim(0, highest)
ax.set_ylim(0, highest)
ax.set_xlabel("Predicted 12-month PD (%)")
ax.set_ylabel("Observed default rate (%, 95% Wilson)")
ax.set_title(f"Test: predicted PD inside the observed interval in {int(calibration['inside_interval'].sum())} of {len(calibration)} bands")
fig.savefig(OUTPUT_FOLDER / "calibration_plot.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** A classic calibration plot: predicted on x, observed on y, 45° line = perfect. Points above the line are under-predicted.

#### Cell 45 · markdown

> **Takeaway:** points above the dotted line are bands where the model under-predicts; rank order holds if the points still rise from left to right.

**Explained.** Ranking still holds (points rise from left to right); only the level is off. That pattern (good Gini, poor calibration) is exactly
what a recalibration or a scenario overlay fixes.

#### Cell 46 · markdown

> ## 8. Checks

#### Cell 47 · code

```python
# Check 1: snapshot rules (quarter-end and MOB >= 6 for train/test; nobody inside an open default episode)
not_quarter_end = int((~labelled_rows["period_month"].dt.month.isin([3, 6, 9, 12])).sum())
too_young = int((labelled_rows["mob"] < MIN_MOB).sum())
in_default = con.sql('''
    SELECT count(*) FROM banded_snapshots AS s
    JOIN months_in_default AS d ON d.loan_id = s.loan_id AND d.period_month = s.period_month
''').fetchall()[0][0]

print(f"Not quarter-end: {not_quarter_end}; MOB below {MIN_MOB}: {too_young}; inside a default episode: {in_default} (expected 0, 0, 0)")
passed = not_quarter_end == 0 and too_young == 0 and in_default == 0
check_results.append(["snapshot rules", "0 / 0 / 0", f"{not_quarter_end} / {too_young} / {in_default}", passed])
assert passed, "A snapshot breaks the rules"
```

<details><summary>Output on the full data</summary>

```text
Not quarter-end: 0; MOB below 6: 0; inside a default episode: 0 (expected 0, 0, 0)
```
</details>

**Explained.** Snapshot rules re-checked on the saved data: quarter ends only, MOB ≥ 6, nobody in an open default.

#### Cell 48 · markdown

> Check 2: embargo. The last training label month comes before the first test snapshot.

#### Cell 49 · code

```python
# Check 2: embargo. The last training label month comes before the first test snapshot
last_train_label = labelled_rows.loc[labelled_rows["role"] == "train", "window_end"].max()
first_test = labelled_rows.loc[labelled_rows["role"] == "test", "period_month"].min()

print(f"Last training label month: {last_train_label:%Y-%m}; first test snapshot: {first_test:%Y-%m}")
passed = last_train_label < first_test
check_results.append(["embargo", "last train label < first test snapshot", f"{last_train_label:%Y-%m} / {first_test:%Y-%m}", passed])
assert passed, "Training labels overlap the test window"
```

<details><summary>Output on the full data</summary>

```text
Last training label month: 2022-06; first test snapshot: 2023-03
```
</details>

**Explained.** Embargo: the last training label month (June 2022) is before the first test snapshot (March 2023).

#### Cell 50 · markdown

> Check 3: on the training snapshots, mean predicted PD = observed default rate (logistic regression with an intercept).

#### Cell 51 · code

```python
# Check 3: on the training snapshots, mean predicted PD = observed default rate (logistic regression with an intercept)
gap = abs(train["defaulted"].mean() - snapshots.loc[snapshots["role"] == "train", "pd_12m"].mean())

print(f"Train: observed {train['defaulted'].mean():.6f}, mean predicted {snapshots.loc[snapshots['role'] == 'train', 'pd_12m'].mean():.6f}")
check_results.append(["mean PD = default rate on train", "gap < 1e-6", f"{gap:.2e}", gap < 1e-6])
assert gap < 1e-6, "Mean PD does not match the training default rate"
```

<details><summary>Output on the full data</summary>

```text
Train: observed 0.004029, mean predicted 0.004029
```
</details>

**Explained.** Mean predicted PD equals the training default rate (logistic regression with an intercept), to 1e-18.

#### Cell 52 · markdown

> Check 4: every live-book loan has a PD between 0 and 1.

#### Cell 53 · code

```python
# Check 4: every live-book loan has a PD between 0 and 1
live = snapshots[snapshots["role"].str.startswith("live_")]
bad_pd = int(((live["pd_12m"] <= 0) | (live["pd_12m"] >= 1) | live["pd_12m"].isna()).sum())

print(f"Live-book rows: {len(live):,}; PDs missing or outside (0, 1): expected 0, got {bad_pd}")
check_results.append(["live book PDs valid", 0, bad_pd, bad_pd == 0])
assert bad_pd == 0, "A live-book PD is invalid"
```

<details><summary>Output on the full data</summary>

```text
Live-book rows: 677,746; PDs missing or outside (0, 1): expected 0, got 0
```
</details>

**Explained.** All 677,746 live-book rows (T − 1 and T) have a PD strictly between 0 and 1.

#### Cell 54 · markdown

> ## 9. Save
>
> Staging and ECL read the live-book PDs; validation and monitoring read the scored snapshots and the model results.

#### Cell 55 · code

```python
# Save the result tables
scored = snapshots[["role", "loan_id", "period_month", "mob", "defaulted", "pd_12m", "fico_band", "eltv_band", "dti_band",
                    "dpd_now", "worst_dpd_12m", "forbearance_12m", "ever_modified", "mob_band", "occupancy_status"]]
con.sql("CREATE TABLE scored_snapshots AS SELECT * FROM scored ORDER BY role, loan_id, period_month")
coefficient_rows = coefficients.reset_index().rename(columns={"index": "term"})
con.sql("CREATE TABLE coefficients AS SELECT * FROM coefficient_rows")
con.sql("CREATE TABLE gini AS SELECT * FROM gini")
con.sql("CREATE TABLE observed_vs_predicted AS SELECT * FROM by_quarter")
con.sql("CREATE TABLE calibration_by_pd_band AS SELECT * FROM calibration")
con.sql("CREATE TABLE run_info AS SELECT * FROM source.run_info")
```

<details><summary>Output on the full data</summary>

```text
┌───────┐
│ Count │
│ int64 │
├───────┤
│     1 │
└───────┘
```
</details>

**Explained.** `scored_snapshots` (all roles, with PD and bands) is read by staging, ECL, validation and monitoring.

#### Cell 56 · markdown

> Check 5: the saved tables.

#### Cell 57 · code

```python
# Check 5: the saved tables
expected_tables = ["calibration_by_pd_band", "coefficients", "gini", "observed_vs_predicted", "run_info", "scored_snapshots"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())

print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['calibration_by_pd_band', 'coefficients', 'gini', 'observed_vs_predicted', 'run_info', 'scored_snapshots']
Actual tables:   ['calibration_by_pd_band', 'coefficients', 'gini', 'observed_vs_predicted', 'run_info', 'scored_snapshots']
```
</details>

**Explained.** 6 tables saved, as expected.

#### Cell 58 · markdown

> All check results in one table.

#### Cell 59 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 5 of 5

                             check  \
0                   snapshot rules   
1                          embargo   
2  mean PD = default rate on train   
3              live book PDs valid   
4                     saved tables   

                                            expected  \
0                                          0 / 0 / 0   
1             last train label < first test snapshot   
2                                         gap < 1e-6   
3                                                  0   
4  [calibration_by_pd_band, coefficients, gini, o...   

                                              actual  passed  
0                                          0 / 0 / 0    True  
1                                  2022-06 / 2023-03    True  
2                                           8.67e-19    True  
3                                                  0    True  
4  [calibration_by_pd_band, coefficients, gini, o...    True
```
</details>

**Explained.** 5 of 5 checks passed.

#### Cell 60 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 61 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\pd_12m.duckdb
Run time: 2.5 minutes
```
</details>

## What to take away

- Behavioural information dominates: recent 60+ DPD multiplies the odds of default by about 33, current 30 DPD by about 6.
- Ranking is excellent and holds out of time (Gini 0.81 on 2023–25).
- The level does not: out of time, defaults are 1.9× the prediction, concentrated in the riskier bands. The training window's
  COVID forbearance (which suppressed defaults) is the main cause; forbearance even carries an odds ratio below 1.
- The forward-looking scenarios (3.04) and validation (5.03) pick up from here.


---

# 3.03 Lifetime PD

*Notebook:* `notebooks/3_model_development/03_pd_lifetime.ipynb` · 61 cells

**What this notebook is for.** Stage 2 and stage 3 loans need a **lifetime** ECL: the probability of default in every future month
until the loan matures, not just the next 12. For a 30-year mortgage that means a PD curve over hundreds of months. This notebook
builds that curve with a **Markov chain** on the delinquency states of 2.02: take the one-month transition matrix, multiply it by
itself month after month, and read off how much probability has reached a default state.

**The chain in one line.** If $\pi_0$ is a row vector with 1 in the loan's state today and $P$ the monthly transition matrix, the
state distribution after $h$ months is $\pi_h = \pi_0 P^h$. Making default (90+ DPD, loss event) and exit (prepaid, other exit)
**absorbing** means probability that reaches them stays there, so the mass in the default states after $h$ months is the probability
of a **first** default by month $h$: the cumulative PD.

**Two chains (B4, DEC-020).**
- The **validated chain** is trained on moves up to December 2022 and backtested on 2023–2026 at 12, 24 and 36 months.
  This tests the *method*.
- The **production chain** is the same method refitted on the latest 36 months of moves (July 2023–June 2026). That is what a bank
  would use at the reporting date, because the backtest shows the transition rates have moved. ECL and staging use the production
  chain; validation 5.04 tests the validated one.

**Full-data headline results.** The validated chain **under-predicts** every backtest: current loans by about 1.2×, 30-DPD loans by
2.7–3.6×, forbearance loans by 2.8–3.2× (the training years were COVID years, when 30-day delinquencies cured and forbearance loans
recovered). The production chain is much more pessimistic: a current loan's 12-month PD is 0.59% (validated 0.28%), and its 30-year
PD **10.6%** against 2.75%, 3.85× higher. Most of the long-horizon increase comes from **slower prepayment** (monthly prepayment from
current fell from 1.33% to 0.52% as rates rose): loans stay on the book longer, so they have more months in which to default. 76% of
the live book's balance-weighted lifetime PD sits beyond the 36 months any backtest can reach. All 5 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 3.03 Lifetime PD
>
> **Question:** how does default risk build over the remaining life of a loan?
>
> IFRS 9 Stage 2 loans need a **lifetime** PD: the chance of default at any point until the loan matures, not just in the next year.
> A 30-year mortgage can't be watched for 30 years before we model it, so we build the lifetime curve from the month-to-month moves
> measured in 2.02 (roll rates), chained forward one month at a time: a **Markov chain**.
>
> This notebook:
> 1. estimates one monthly transition matrix from the training months (up to December 2022),
> 2. chains it forward to get the **term structure**: cumulative PD by month for loans starting current, 30 or 60 days past due, or in forbearance,
> 3. backtests the 12-, 24- and 36-month predictions on loans observed from 2023 onwards,
> 4. refits the validated chain on the latest 36 months for use (the **production** chain), and compares the two,
> 5. measures how much of the live book's balance sits **beyond the longest horizon we could test**,
> 6. gives every live loan at T its lifetime PD for staging and ECL, from the production chain.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths and chain choices
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

EDA_DB = PROJECT / "data/db/eda.duckdb"
ROLL_RATES_DB = PROJECT / "data/db/roll_rates.duckdb"
DB_FILE = PROJECT / "data/db/pd_lifetime.duckdb"
TMP_DB_FILE = PROJECT / "data/db/pd_lifetime.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/pd_lifetime"

MAX_MONTHS = 480                      # longest horizon chained (40 years covers every 30-year mortgage)
BACKTEST_HORIZONS = [12, 24, 36]      # months (design rule)
PRODUCTION_MONTHS = 36                # the production chain is refit on the latest 36 months of moves
STATES = ["1 current", "2 30 dpd", "3 60 dpd", "5 forbearance", "4 90+ dpd", "7 loss event", "6 prepaid", "8 other exit"]
START_STATES = ["1 current", "2 30 dpd", "3 60 dpd", "5 forbearance"]  # states a performing loan can be in
DEFAULT_STATES = ["4 90+ dpd", "7 loss event"]                       # reaching either one is a default

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** - `MAX_MONTHS = 480`: chain 40 years (covers every 30-year mortgage including modifications that extend the term).
- `BACKTEST_HORIZONS = [12, 24, 36]`: the horizons that can be observed in the test window.
- `PRODUCTION_MONTHS = 36`: the refit window for the production chain.
- `STATES` / `START_STATES` / `DEFAULT_STATES`: the state space of 2.02, with the four performing states that a scored loan can be in,
  and the two default states.

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database; attach eda and roll_rates read-only
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{EDA_DB}' AS eda (READ_ONLY)").fetchall()
con.execute(f"ATTACH '{ROLL_RATES_DB}' AS roll_rates (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM eda.run_info").fetchall()[0][0])
print(f"T (last reporting month) = {T:%Y-%m}")
con.sql("SELECT * FROM eda.windows WHERE model = 'lifetime'").df()
```

<details><summary>Output on the full data</summary>

```text
T (last reporting month) = 2026-06

      model   role start_month  end_month  \
0  lifetime  train  2016-01-01 2022-12-01   
1  lifetime   test  2023-01-01 2026-06-01   

                                              rule  
0  month-to-month transition, by destination month  
1  month-to-month transition, by destination month
```
</details>

**Explained.** Two inputs attached read-only: `eda` (loan months, episodes, windows) and `roll_rates` (monthly transition counts).

#### Cell 9 · markdown

> ## 2. The monthly transition matrix
>
> From 2.02 we have, per calendar month, how many loans moved from each state to each other state.
> A month on the 90+ days past due row, or a loss event, is a **default**: a 90+ month outside forbearance is exactly
> the default month of 1.01 (forbearance months were given their own state first).
>
> To find the chance of a *first* default, the default states are made **absorbing**: once a loan reaches them it stays there.
> Prepaid and other exits are absorbing too: a loan that has left can no longer default. So only the four performing states move on.
>
> We add up the moves from all training months (destination month up to December 2022) and divide each row by its total.

**Explained.** **Why 90+ DPD is a default state here.** In 2.02 forbearance was given its own state *before* the delinquency states, so a month in
state "4 90+ dpd" is always outside forbearance: exactly 1.01's default definition. Making defaults absorbing turns "probability
of being in a default state" into "probability of having defaulted at least once".

#### Cell 10 · code

```python
# Add up moves out of the performing states over the training months
lifetime_train_end = con.sql("SELECT end_month FROM eda.windows WHERE model = 'lifetime' AND role = 'train'").fetchall()[0][0]
train_counts = con.sql(f'''
    SELECT from_state, to_state, sum(moves) AS moves
    FROM roll_rates.transition_counts_monthly
    WHERE month <= DATE '{lifetime_train_end}'
      AND from_state IN ('1 current', '2 30 dpd', '3 60 dpd', '5 forbearance')
    GROUP BY from_state, to_state
''').df()
train_counts.pivot_table(index="from_state", columns="to_state", values="moves", fill_value=0)
```

<details><summary>Output on the full data</summary>

```text
to_state        1 current  2 30 dpd  3 60 dpd  4 90+ dpd  5 forbearance  \
from_state                                                                
1 current      11692676.0   41011.0     175.0       92.0        15990.0   
2 30 dpd          32136.0   16112.0    5852.0       32.0         1734.0   
3 60 dpd           1977.0    1096.0    2007.0     2373.0          708.0   
5 forbearance     14222.0     442.0     320.0     1999.0       112872.0   

to_state       6 prepaid  7 loss event  8 other exit  
from_state                                            
1 current       157801.0           0.0         863.0  
2 30 dpd          1122.0           1.0          28.0  
3 60 dpd           158.0           2.0           9.0  
5 forbearance     1635.0          20.0          53.0
```
</details>

**Explained.** Sum of moves over the training months (destination month ≤ December 2022), only out of the four performing states. 11.7 million
current → current moves; 41k current → 30 DPD; 158k current → prepaid.

#### Cell 11 · markdown

> Turn counts into probabilities; absorbing states keep probability 1 of staying.

#### Cell 12 · code

```python
# Turn counts into probabilities; absorbing states keep probability 1 of staying
matrix = pd.DataFrame(0.0, index=STATES, columns=STATES)
for row in train_counts.itertuples():
    matrix.loc[row.from_state, row.to_state] = row.moves
for state in START_STATES:
    matrix.loc[state] = matrix.loc[state] / matrix.loc[state].sum()
for state in DEFAULT_STATES + ["6 prepaid", "8 other exit"]:
    matrix.loc[state, state] = 1.0  # absorbing

matrix.round(4)
```

<details><summary>Output on the full data</summary>

```text
1 current  2 30 dpd  3 60 dpd  5 forbearance  4 90+ dpd  \
1 current         0.9819    0.0034    0.0000         0.0013     0.0000   
2 30 dpd          0.5636    0.2826    0.1026         0.0304     0.0006   
3 60 dpd          0.2373    0.1316    0.2409         0.0850     0.2849   
5 forbearance     0.1081    0.0034    0.0024         0.8579     0.0152   
4 90+ dpd         0.0000    0.0000    0.0000         0.0000     1.0000   
7 loss event      0.0000    0.0000    0.0000         0.0000     0.0000   
6 prepaid         0.0000    0.0000    0.0000         0.0000     0.0000   
8 other exit      0.0000    0.0000    0.0000         0.0000     0.0000   

               7 loss event  6 prepaid  8 other exit  
1 current            0.0000     0.0133        0.0001  
2 30 dpd             0.0000     0.0197        0.0005  
3 60 dpd             0.0002     0.0190        0.0011  
5 forbearance        0.0002     0.0124        0.0004  
4 90+ dpd            0.0000     0.0000        0.0000  
7 loss event         1.0000     0.0000        0.0000  
6 prepaid            0.0000     1.0000        0.0000  
8 other exit         0.0000     0.0000        1.0000
```
</details>

**Explained.** Build an 8 × 8 matrix, fill the counts, divide each performing row by its total, and set the four absorbing states to stay put with
probability 1. Training matrix highlights: current stays current 98.19%, prepays 1.33% a month; 30 DPD cures 56.4%, rolls to 60 DPD
10.3%; 60 DPD rolls to 90+ 28.5%; forbearance stays 85.8%, defaults 1.5% a month.

#### Cell 13 · markdown

> Chart: the training matrix (performing rows only).

#### Cell 14 · code

```python
# Chart: the training matrix (performing rows only)
fig, ax = plt.subplots(figsize=(9, 4))
shown = matrix.loc[START_STATES] * 100
ax.imshow(shown.values, cmap=SEQ_CMAP, vmin=0, vmax=100, aspect="auto")
for row in range(shown.shape[0]):
    for column in range(shown.shape[1]):
        value = shown.values[row, column]
        ax.text(column, row, f"{value:.2f}", ha="center", va="center", fontsize=8, color="white" if value > 60 else "#191919")
ax.set_xticks(range(len(STATES)), [s[2:] for s in STATES], rotation=30, ha="right")
ax.set_yticks(range(len(START_STATES)), [s[2:] for s in START_STATES])
ax.set_xlabel("State next month")
ax.set_ylabel("State this month")
ax.set_title("Training matrix: monthly move probabilities (%), up to December 2022")
ax.grid(False)
fig.savefig(OUTPUT_FOLDER / "training_matrix.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Heatmap of the performing rows, two decimals.

#### Cell 15 · markdown

> ## 3. Chain it forward: the term structure
>
> Start a loan in one state: a row vector with 1 in that state. Multiplying by the matrix gives the chance of being in each state
> one month later; multiplying again gives two months later, and so on:
>
> $$\pi_{h} = \pi_{h-1}\,P, \qquad \text{cumulative PD}(h) = \sum_{s \in \text{default}} \pi_h(s)$$
>
> Because the default states are absorbing, the probability sitting in them at month $h$ is the chance of having defaulted **by** month $h$.
> The **marginal PD** of month $h$ is the increase from month $h-1$ to month $h$.

**Explained.** The Chapman–Kolmogorov step, $\pi_h = \pi_{h-1}P$. The **marginal PD** of month $h$, $\text{CPD}(h) - \text{CPD}(h-1)$, is the
unconditional probability that the first default happens in month $h$: exactly the weight ECL needs for month $h$ (4.02).

#### Cell 16 · code

```python
# Chain each starting state forward month by month
P = matrix.to_numpy()
default_columns = [STATES.index(s) for s in DEFAULT_STATES]
term_rows = []
for start_state in START_STATES:
    position = np.zeros(len(STATES))
    position[STATES.index(start_state)] = 1.0
    for month in range(1, MAX_MONTHS + 1):
        position = position @ P  # one more month
        term_rows.append([start_state, month, position[default_columns].sum()])

term_structure = pd.DataFrame(term_rows, columns=["start_state", "month", "cumulative_pd"])
term_structure["marginal_pd"] = term_structure.groupby("start_state")["cumulative_pd"].diff().fillna(term_structure["cumulative_pd"])
term_structure[term_structure["month"].isin([12, 24, 36, 60, 120, 360])].pivot_table(index="month", columns="start_state", values="cumulative_pd").round(4)
```

<details><summary>Output on the full data</summary>

```text
start_state  1 current  2 30 dpd  3 60 dpd  5 forbearance
month                                                    
12              0.0028    0.0634    0.3977         0.0982
24              0.0064    0.0679    0.4022         0.1168
36              0.0097    0.0711    0.4044         0.1220
60              0.0148    0.0758    0.4075         0.1269
120             0.0221    0.0826    0.4117         0.1333
360             0.0275    0.0876    0.4148         0.1381
```
</details>

**Explained.** `position @ P` is a vector–matrix product (one more month). For each start state, 480 products; the cumulative PD is the sum of the
two default columns. Validated chain: current 0.28% at 12 months, 0.97% at 36, 2.75% at 30 years; 60 DPD 39.8% at 12 months (most of
its lifetime PD comes in the first months).

#### Cell 17 · markdown

> Chart: cumulative PD by month for each starting state (log scale shows the current loans alongside the rest).

#### Cell 18 · code

```python
# Chart: cumulative PD by month for each starting state (log scale shows the current loans alongside the rest)
fig, ax = plt.subplots()
for number, start_state in enumerate(START_STATES):
    rows = term_structure[(term_structure["start_state"] == start_state) & (term_structure["month"] <= 360)]
    ax.plot(rows["month"], rows["cumulative_pd"] * 100, color=COLORS[number], label=start_state[2:])
    ax.text(362, rows["cumulative_pd"].iloc[-1] * 100, start_state[2:], fontsize=8, va="center")
for horizon in BACKTEST_HORIZONS:
    ax.axvline(horizon, color="#c2c2c2", linestyle=":", linewidth=1)
ax.set_yscale("log")
ax.set_xlabel("Months from today")
ax.set_ylabel("Cumulative PD (%, log scale)")
current_life = term_structure.query("start_state == '1 current' and month == 360")["cumulative_pd"].iloc[0]
ax.set_title(f"A current loan has a {current_life:.1%} chance of defaulting over 30 years; most of it comes early")
ax.legend(loc="lower right")
fig.savefig(OUTPUT_FOLDER / "term_structures.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Log y-axis so current loans (0.3–3%) and 60-DPD loans (40%) fit on one chart. Dotted lines at 12, 24, 36 months: the testable range.

#### Cell 19 · markdown

> **Takeaway:** the curves flatten because loans keep prepaying: every month some probability moves into "prepaid" and can no longer default.
> The dotted lines mark the 12, 24 and 36 months we can backtest; everything to the right of them rests on the chain alone.
>
> **Limits of this chain, stated plainly:**
> - it is **time-homogeneous**: the same matrix every month, so it ignores that risk changes with loan age and with the economy (the scenarios notebook adds the economy);
> - it is **memoryless**: a loan's next move depends only on its state now, not on how it got there;
> - it treats all current loans alike; the 12-month PD ranks them, and staging combines the two.

**Explained.** **The chain's three simplifications**, worth knowing for any interview or validation discussion:
1. *Time-homogeneous*: the same $P$ every month, so no seasoning and no economic cycle inside the chain (3.04 adds the economy
   through multipliers).
2. *Markov (memoryless)*: a loan that has just cured from 60 DPD is treated like a loan that has always been current.
3. *Homogeneous within a state*: all current loans share one curve; the loan-level ranking comes from the 12-month PD.

#### Cell 20 · markdown

> ## 4. Backtest at 12, 24 and 36 months
>
> Take every loan in a performing state at the start of each test quarter (January 2023 onwards) and see whether it defaulted within
> 12, 24 and 36 months. Only start months whose full horizon ends by T are used. Compare with the chain's prediction for that starting state.
>
> First, each loan's state at each test quarter start (the same rules as 2.02).

**Explained.** The backtest design: start from every loan's state at each test quarter start (January, April, July, October from 2023), follow it
12/24/36 months, and compare the observed default rate with the chain's prediction for that start state.

#### Cell 21 · code

```python
# State of every loan at the start of each test quarter
lifetime_test_start = con.sql("SELECT start_month FROM eda.windows WHERE model = 'lifetime' AND role = 'test'").fetchall()[0][0]
con.sql(f'''
    CREATE TEMP TABLE test_starts AS
    SELECT loan_id, period_month AS start_month,
           CASE WHEN is_forbearance THEN '5 forbearance'
                WHEN delinquency_status = '00' THEN '1 current'
                WHEN delinquency_status = '01' THEN '2 30 dpd'
                WHEN delinquency_status = '02' THEN '3 60 dpd' END AS start_state
    FROM eda.loan_months
    WHERE period_month >= DATE '{lifetime_test_start}'
      AND month(period_month) IN (1, 4, 7, 10)
      AND zero_balance_code IS NULL
      AND NOT is_default_month
''')
con.sql("SELECT start_state, count(*) AS loan_starts FROM test_starts GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
start_state  loan_starts
0      1 current      4505450
1       2 30 dpd        33518
2       3 60 dpd         7140
3  5 forbearance        16399
4            NaN         7656
```
</details>

**Explained.** State at each quarter start, with the same rules as 2.02 (forbearance first). Loans in default are excluded (`NOT is_default_month`).
4.5 million current starts, 33.5k at 30 DPD, 7.1k at 60 DPD, 16.4k in forbearance.

#### Cell 22 · markdown

> A loan starting 90+ days past due outside forbearance is already in default, so it gets no state above (`NULL`) and is left out.
> Status `XX` also gets no state. Next, the outcome at each horizon: did a default episode start after the start month and by the horizon?

**Explained.** Loans starting in default have no state and are left out; so are `XX` months.

#### Cell 23 · code

```python
# Observed outcome per loan, start month and horizon (only where the full horizon ends by T)
con.sql(f'''
    CREATE TEMP TABLE backtest_outcomes AS
    SELECT s.start_state, h.horizon, s.loan_id, s.start_month,
           EXISTS (SELECT 1 FROM eda.default_episodes AS e
                   WHERE e.loan_id = s.loan_id AND e.default_month > s.start_month
                     AND e.default_month <= s.start_month + to_months(h.horizon)) AS defaulted
    FROM test_starts AS s
    CROSS JOIN (SELECT unnest({BACKTEST_HORIZONS}) AS horizon) AS h
    WHERE s.start_state IS NOT NULL
      AND s.start_month + to_months(h.horizon) <= DATE '{T:%Y-%m-%d}'
''')
con.sql("SELECT horizon, count(*) AS loan_starts, sum(defaulted::INT) AS defaults FROM backtest_outcomes GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
horizon  loan_starts  defaults
0       12      3213844   19693.0
1       24      1891846   21425.0
2       36       617860    9473.0
```
</details>

**Explained.** `CROSS JOIN (SELECT unnest([12, 24, 36]) AS horizon)` repeats each start for each horizon; `to_months(h)` converts the integer to an
interval. Only starts whose horizon ends by T are kept, so the 36-month backtest only uses 2023 starts.

#### Cell 24 · markdown

> Observed rate with 95% Wilson interval vs the chain's prediction, per starting state and horizon.

#### Cell 25 · code

```python
# Observed rate with 95% Wilson interval vs the chain's prediction, per starting state and horizon
backtest = con.sql('''
    SELECT start_state, horizon, count(*) AS loan_starts, sum(defaulted::INT) AS defaults,
           min(start_month) AS first_start, max(start_month) AS last_start
    FROM backtest_outcomes GROUP BY ALL ORDER BY ALL
''').df()
backtest["observed"] = backtest["defaults"] / backtest["loan_starts"]
backtest["ci_low"], backtest["ci_high"] = proportion_confint(backtest["defaults"], backtest["loan_starts"], method="wilson")
predicted = term_structure.rename(columns={"month": "horizon", "cumulative_pd": "predicted"})[["start_state", "horizon", "predicted"]]
backtest = backtest.merge(predicted, on=["start_state", "horizon"])
backtest["observed_vs_predicted"] = backtest["observed"] / backtest["predicted"]
backtest["inside_interval"] = (backtest["predicted"] >= backtest["ci_low"]) & (backtest["predicted"] <= backtest["ci_high"])
backtest.to_csv(OUTPUT_FOLDER / "backtest.csv", index=False)
backtest.round(4)
```

<details><summary>Output on the full data</summary>

```text
C:\Users\Devesh\AppData\Local\Temp\ipykernel_23272\3494939051.py:14: UserWarning: obj.round has no effect with datetime, timedelta, or period dtypes. Use obj.dt.round(...) instead.
  backtest.round(4)

      start_state  horizon  loan_starts  defaults first_start last_start  \
0       1 current       12      3175130   10474.0  2023-01-01 2025-04-01   
1       1 current       24      1870413   14643.0  2023-01-01 2024-04-01   
2       1 current       36       610951    7146.0  2023-01-01 2023-04-01   
3        2 30 dpd       12        22127    3829.0  2023-01-01 2025-04-01   
4        2 30 dpd       24        11746    2839.0  2023-01-01 2024-04-01   
5        2 30 dpd       36         3462     883.0  2023-01-01 2023-04-01   
6        3 60 dpd       12         4427    2083.0  2023-01-01 2025-04-01   
7        3 60 dpd       24         2224    1203.0  2023-01-01 2024-04-01   
8        3 60 dpd       36          525     290.0  2023-01-01 2023-04-01   
9   5 forbearance       12        12160    3307.0  2023-01-01 2025-04-01   
10  5 forbearance       24         7463    2740.0  2023-01-01 2024-04-01   
11  5 forbearance       36         2922    1154.0  2023-01-01 2023-04-01   

    obser
... (truncated; full output in the notebook)
```
</details>

**Explained.** Observed rate with Wilson interval, predicted cumulative PD from the chain, ratio and "inside interval". Results (observed vs
predicted):

| Start state | 12 m | 24 m | 36 m |
| --- | --- | --- | --- |
| current | 0.33% vs 0.28% (1.18×) | 0.78% vs 0.64% | 1.17% vs 0.97% (1.21×) |
| 30 DPD | 17.3% vs 6.3% (2.73×) | 24.2% vs 6.8% | 25.5% vs 7.1% (3.59×) |
| 60 DPD | 47.1% vs 39.8% (1.18×) | 54.1% vs 40.2% | 55.2% vs 40.4% (1.37×) |
| forbearance | 27.2% vs 9.8% (2.77×) | 36.7% vs 11.7% | 39.5% vs 12.2% (3.24×) |

None of the 12 predictions is inside its interval (the samples are huge, so even small biases are significant). The direction is
always under-prediction.

#### Cell 26 · markdown

> Chart: observed (with interval) vs predicted cumulative PD at each horizon, one panel per starting state.

#### Cell 27 · code

```python
# Chart: observed (with interval) vs predicted cumulative PD at each horizon, one panel per starting state
fig, axes = plt.subplots(1, len(START_STATES), figsize=(16, 4))
for ax, start_state in zip(axes, START_STATES):
    rows = backtest[backtest["start_state"] == start_state]
    observed = rows["observed"] * 100
    errors = [observed - rows["ci_low"] * 100, rows["ci_high"] * 100 - observed]
    ax.errorbar(rows["horizon"], observed, yerr=np.clip(errors, 0, None), fmt="o", color=COLORS[0], capsize=4, label="observed (95% Wilson)")
    ax.plot(rows["horizon"], rows["predicted"] * 100, "s--", color=COLORS[1], label="chain")
    ax.set_title(start_state[2:], fontsize=10)
    ax.set_xticks(BACKTEST_HORIZONS)
    ax.set_xlabel("Horizon (months)")
axes[0].set_ylabel("Cumulative PD (%)")
axes[0].legend(fontsize=8)
inside = int(backtest["inside_interval"].sum())
fig.suptitle(f"Chain prediction inside the observed 95% interval in {inside} of {len(backtest)} backtests", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "backtests.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** One panel per start state, observed with whiskers and the chain as dashed squares.

#### Cell 28 · markdown

> **Takeaway:** the matrix is trained mostly on 2016-2022, including the forbearance years when 30-day delinquencies rarely rolled to default;
> if later years roll faster, the chain under-predicts, and the gap tells the scenarios notebook how large an adjustment it needs.

**Explained.** The economic reason: 2016–2022 contains the COVID years, when delinquent borrowers cured at unusually high rates (relief,
stimulus, rising house prices allowing refinancing or sale). After 2022, a 30-day delinquency is far more likely to roll on.

#### Cell 29 · markdown

> ## 4b. The production chain: refit on the latest 36 months
>
> The chain above was trained on months up to December 2022 so that 2023 onwards could test it: that is how we **validate the method**.
> For **use** in staging and ECL at T, a bank refits the validated method on the most recent data, because the backtest shows the
> transition rates have moved since (cures from 30 days past due fell after the COVID relief ended, see 2.02). The production matrix
> uses the moves of the latest 36 months (destination months T - 35 to T); its structure is the one validated above.
> Both chains are saved; ECL uses the production one, and validation (5.04) tests the validated one.

**Explained.** **Validate the method, then refit for use.** This is standard practice (and how PRA SS1/23 and SR 11-7 frame it): the backtest
validates the *structure*; the parameters used at the reporting date should reflect the latest experience. The cost is that the
production parameters themselves are not yet backtested; validation records that as a limitation.

#### Cell 30 · code

```python
# Add up moves out of the performing states over the latest 36 months
production_start = T - pd.DateOffset(months=PRODUCTION_MONTHS - 1)
production_counts = con.sql(f'''
    SELECT from_state, to_state, sum(moves) AS moves
    FROM roll_rates.transition_counts_monthly
    WHERE month BETWEEN DATE '{production_start:%Y-%m-%d}' AND DATE '{T:%Y-%m-%d}'
      AND from_state IN ('1 current', '2 30 dpd', '3 60 dpd', '5 forbearance')
    GROUP BY from_state, to_state
''').df()
print(f"Production months: {production_start:%Y-%m} to {T:%Y-%m}; moves counted: {int(production_counts['moves'].sum()):,}")
production_counts.pivot_table(index="from_state", columns="to_state", values="moves", fill_value=0)
```

<details><summary>Output on the full data</summary>

```text
Production months: 2023-07 to 2026-06; moves counted: 11,838,266

to_state        1 current  2 30 dpd  3 60 dpd  4 90+ dpd  5 forbearance  \
from_state                                                                
1 current      11567120.0   52906.0     372.0      107.0         3317.0   
2 30 dpd          40023.0   38148.0   12760.0      133.0         1832.0   
3 60 dpd           3488.0    2867.0    6062.0     6149.0         1131.0   
5 forbearance      5645.0     798.0     485.0     4025.0        28659.0   

to_state       6 prepaid  7 loss event  8 other exit  
from_state                                            
1 current        60093.0           0.0         521.0  
2 30 dpd           896.0           0.0          49.0  
3 60 dpd           232.0           0.0          23.0  
5 forbearance      372.0          30.0          23.0
```
</details>

**Explained.** Moves with destination months July 2023–June 2026 (11.8 million).

#### Cell 31 · markdown

> Production matrix: counts to probabilities, absorbing states fixed (same steps as the validated matrix).

#### Cell 32 · code

```python
# Production matrix: counts to probabilities, absorbing states fixed (same steps as the validated matrix)
production_matrix = pd.DataFrame(0.0, index=STATES, columns=STATES)
for row in production_counts.itertuples():
    production_matrix.loc[row.from_state, row.to_state] = row.moves
for state in START_STATES:
    production_matrix.loc[state] = production_matrix.loc[state] / production_matrix.loc[state].sum()
for state in DEFAULT_STATES + ["6 prepaid", "8 other exit"]:
    production_matrix.loc[state, state] = 1.0
(production_matrix - matrix).loc[START_STATES].round(4)
```

<details><summary>Output on the full data</summary>

```text
1 current  2 30 dpd  3 60 dpd  5 forbearance  4 90+ dpd  \
1 current         0.0081    0.0011    0.0000        -0.0011     0.0000   
2 30 dpd         -0.1371    0.1239    0.0333        -0.0109     0.0009   
3 60 dpd         -0.0625    0.0121    0.0629        -0.0283     0.0233   
5 forbearance     0.0329    0.0166    0.0097        -0.1421     0.0853   

               7 loss event  6 prepaid  8 other exit  
1 current            0.0000    -0.0081       -0.0000  
2 30 dpd            -0.0000    -0.0101        0.0000  
3 60 dpd            -0.0002    -0.0073        0.0001  
5 forbearance        0.0006    -0.0031        0.0002
```
</details>

**Explained.** Same construction. The difference table (production minus validated) tells the story in one glance:
- 30 DPD → current **−13.7 pp** (cures much rarer), 30 DPD → 30 DPD +12.4 pp (stuck);
- forbearance → forbearance −14.2 pp, forbearance → 90+ **+8.5 pp** (forbearance now ends in default more often);
- current → prepaid −0.81 pp a month (1.33% → 0.52%): prepayment collapsed with higher mortgage rates.

#### Cell 33 · markdown

> The table above is the production matrix **minus** the validated one: positive cells are moves that became more likely recently.

#### Cell 34 · code

```python
# Chain the production matrix forward month by month
P_production = production_matrix.to_numpy()
production_rows = []
for start_state in START_STATES:
    position = np.zeros(len(STATES))
    position[STATES.index(start_state)] = 1.0
    for month in range(1, MAX_MONTHS + 1):
        position = position @ P_production
        production_rows.append([start_state, month, position[default_columns].sum()])
production_term_structure = pd.DataFrame(production_rows, columns=["start_state", "month", "cumulative_pd"])
production_term_structure["marginal_pd"] = production_term_structure.groupby("start_state")["cumulative_pd"].diff().fillna(production_term_structure["cumulative_pd"])
```

**Explained.** The production term structure, chained exactly as before.

#### Cell 35 · markdown

> Validated vs production cumulative PD at 12, 36, 120 and 360 months.

#### Cell 36 · code

```python
# Validated vs production cumulative PD at 12, 36, 120 and 360 months
compare = term_structure.merge(production_term_structure, on=["start_state", "month"], suffixes=("_validated", "_production"))
compare = compare[compare["month"].isin([12, 36, 120, 360])]
compare["ratio"] = compare["cumulative_pd_production"] / compare["cumulative_pd_validated"]
compare.pivot_table(index="month", columns="start_state", values="ratio").round(2)
```

<details><summary>Output on the full data</summary>

```text
start_state  1 current  2 30 dpd  3 60 dpd  5 forbearance
month                                                    
12                2.12      2.09      1.26           3.88
36                2.19      2.06      1.26           3.26
120               2.73      2.18      1.29           3.16
360               3.85      2.50      1.33           3.24
```
</details>

**Explained.** Ratios production / validated: current loans 2.1× at 12 months rising to **3.85× at 30 years**; forbearance 3.2–3.9×. The rising
ratio for current loans with horizon is the prepayment effect: with less prepayment, more of the cohort survives to face later
default risk. A critical reader should note that the production chain assumes today's very low prepayment speed persists for
30 years. That is a material assumption (it doubles long-horizon PD) and it feeds straight into stage 2 ECL.

#### Cell 37 · markdown

> Chart: cumulative PD by month, validated (dashed) and production (solid) chains.

#### Cell 38 · code

```python
# Chart: cumulative PD by month, validated (dashed) and production (solid) chains
fig, ax = plt.subplots()
for number, start_state in enumerate(START_STATES):
    old = term_structure[(term_structure["start_state"] == start_state) & (term_structure["month"] <= 360)]
    new = production_term_structure[(production_term_structure["start_state"] == start_state) & (production_term_structure["month"] <= 360)]
    ax.plot(old["month"], old["cumulative_pd"] * 100, color=COLORS[number], linestyle="--", linewidth=1)
    ax.plot(new["month"], new["cumulative_pd"] * 100, color=COLORS[number], label=start_state[2:])
ax.set_yscale("log")
ax.set_xlabel("Months from today")
ax.set_ylabel("Cumulative PD (%, log scale)")
current_ratio = compare.query("start_state == '1 current' and month == 360")["ratio"].iloc[0]
ax.set_title(f"Refit on the latest 36 months: a current loan's 30-year PD is {current_ratio:.2f}x the validated chain's")
ax.legend(loc="lower right", title="solid = production, dashed = validated")
fig.savefig(OUTPUT_FOLDER / "term_structures_validated_vs_production.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Dashed = validated, solid = production, one colour per start state, log scale.

#### Cell 39 · markdown

> From here on the production chain is the one used (live book, checks, save); the validated chain is kept for the record.

#### Cell 40 · code

```python
# From here on the production chain is the one used (live book, checks, save); the validated chain is kept for the record
validated_matrix, validated_term_structure = matrix, term_structure
matrix, term_structure = production_matrix, production_term_structure
print("Live lifetime PDs below use the production chain.")
```

<details><summary>Output on the full data</summary>

```text
Live lifetime PDs below use the production chain.
```
</details>

**Explained.** Python tuple assignment keeps the validated objects under new names and points `matrix` / `term_structure` at the production
versions, so every cell below uses production without being rewritten.

#### Cell 41 · markdown

> ## 5. How much exposure lies beyond the tested horizon?
>
> The backtests only reach 36 months. For a live loan with 25 years left, most of its lifetime PD comes from months we never tested.
> We measure that two ways for the live book at T:
> - the share of **balance** on loans with more than 36 months left,
> - the share of a current loan's **lifetime PD** that falls after month 36.

**Explained.** **Model risk in one number.** Mortgages are long. The backtest can only ever reach 36 months; the rest of the lifetime PD is
extrapolation by the chain.

#### Cell 42 · code

```python
# The live book at T: state, balance and remaining term of every performing loan
live_book = con.sql(f'''
    SELECT loan_id, current_upb, remaining_months,
           CASE WHEN is_forbearance THEN '5 forbearance'
                WHEN delinquency_status = '00' THEN '1 current'
                WHEN delinquency_status = '01' THEN '2 30 dpd'
                WHEN delinquency_status = '02' THEN '3 60 dpd' END AS state
    FROM eda.loan_months AS m
    WHERE period_month = DATE '{T:%Y-%m-%d}'
      AND current_upb > 0 AND zero_balance_code IS NULL
      AND NOT EXISTS (SELECT 1 FROM eda.default_episodes AS e  -- inside an open default episode = already defaulted
                      WHERE e.loan_id = m.loan_id AND e.default_month <= m.period_month
                        AND (e.cure_month IS NULL OR e.cure_month > m.period_month))
''').df()
live_book = live_book[live_book["state"].notna()].reset_index(drop=True)
live_book.groupby("state").agg(loans=("loan_id", "count"), balance=("current_upb", "sum"), median_months_left=("remaining_months", "median"))
```

<details><summary>Output on the full data</summary>

```text
loans       balance  median_months_left
state                                                  
1 current      334976  8.403012e+10               297.0
2 30 dpd         3086  7.583301e+08               304.0
3 60 dpd          575  1.375666e+08               307.0
5 forbearance     435  1.239285e+08               305.0
```
</details>

**Explained.** Live book at T in the four performing states (the `NOT EXISTS` subquery removes loans inside an open episode). 335k current loans,
$84.0bn; median remaining term 297 months.

#### Cell 43 · markdown

> Lifetime PD of each live loan: the chain's cumulative PD at its remaining term.

#### Cell 44 · code

```python
# Lifetime PD of each live loan: the chain's cumulative PD at its remaining term
lookup = term_structure.set_index(["start_state", "month"])["cumulative_pd"]
remaining = live_book["remaining_months"].clip(lower=1, upper=MAX_MONTHS)
live_book["lifetime_pd"] = [lookup[(state, months)] for state, months in zip(live_book["state"], remaining)]
live_book["pd_36m"] = [lookup[(state, min(months, 36))] for state, months in zip(live_book["state"], remaining)]
live_book["untested_share"] = 1 - live_book["pd_36m"] / live_book["lifetime_pd"]

balance_beyond = live_book.loc[live_book["remaining_months"] > 36, "current_upb"].sum() / live_book["current_upb"].sum()
pd_beyond = (live_book["lifetime_pd"] - live_book["pd_36m"]).mul(live_book["current_upb"]).sum() / live_book["lifetime_pd"].mul(live_book["current_upb"]).sum()
print(f"Balance on loans with more than 36 months left: {balance_beyond:.1%}")
print(f"Balance-weighted share of lifetime PD after month 36: {pd_beyond:.1%}")
```

<details><summary>Output on the full data</summary>

```text
Balance on loans with more than 36 months left: 100.0%
Balance-weighted share of lifetime PD after month 36: 76.1%
```
</details>

**Explained.** Each loan's lifetime PD is the production chain's cumulative PD at its remaining term (clipped to 1–480);
`lookup[(state, months)]` reads from a pandas Series indexed by (state, month). 100% of the live balance has more than 36 months
left, and **76%** of the balance-weighted lifetime PD falls after month 36.

#### Cell 45 · markdown

> Chart: cumulative share of live balance by remaining term, with the 36-month tested limit.

#### Cell 46 · code

```python
# Chart: cumulative share of live balance by remaining term, with the 36-month tested limit
by_term = live_book.sort_values("remaining_months")
cumulative_share = by_term["current_upb"].cumsum() / by_term["current_upb"].sum() * 100
fig, ax = plt.subplots()
ax.plot(by_term["remaining_months"], cumulative_share, color=COLORS[0])
ax.axvline(36, color=COLORS[7], linestyle="--")
ax.text(38, 5, "longest backtested horizon (36 months)", color=COLORS[7], fontsize=8)
ax.set_xlabel("Remaining term (months)")
ax.set_ylabel("Live balance with this much term left or less (%)")
ax.set_title(f"{balance_beyond:.0%} of the live balance has more than 36 months left: its lifetime PD is untested")
fig.savefig(OUTPUT_FOLDER / "exposure_beyond_tested_horizon.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Cumulative share of balance by remaining term; the 36-month line sits at the far left.

#### Cell 47 · markdown

> **Takeaway:** almost all of a mortgage book's lifetime PD rests on months no backtest has reached; that is normal for mortgages
> and is exactly what validation (5.04) must flag and what model risk overlays exist for.

**Explained.** This is normal for mortgages and is exactly the kind of limitation a validation report must state, with an overlay or conservative
margin to cover it.

#### Cell 48 · markdown

> ## 6. Checks

#### Cell 49 · code

```python
# Check 1: every matrix row adds up to 1, and absorbing rows stay put
row_gaps = (matrix.sum(axis=1) - 1).abs()
absorbing_ok = all(matrix.loc[state, state] == 1.0 for state in DEFAULT_STATES + ["6 prepaid", "8 other exit"])

print(f"Largest row-sum gap: {row_gaps.max():.2e}; absorbing rows stay put: {absorbing_ok}")
passed = row_gaps.max() < 1e-12 and absorbing_ok
check_results.append(["matrix rows sum to 1, absorbing rows fixed", "gap < 1e-12, True", f"{row_gaps.max():.1e}, {absorbing_ok}", passed])
assert passed, "The transition matrix is not valid"
```

<details><summary>Output on the full data</summary>

```text
Largest row-sum gap: 1.11e-16; absorbing rows stay put: True
```
</details>

**Explained.** Row sums equal 1 within 1e-16; absorbing rows have 1 on the diagonal.

#### Cell 50 · markdown

> Check 2: cumulative PD never falls and stays between 0 and 1.

#### Cell 51 · code

```python
# Check 2: cumulative PD never falls and stays between 0 and 1
falling = int((term_structure.groupby("start_state")["cumulative_pd"].diff() < -1e-15).sum())
out_of_range = int(((term_structure["cumulative_pd"] < 0) | (term_structure["cumulative_pd"] > 1)).sum())

print(f"Months where cumulative PD falls: {falling}; outside [0, 1]: {out_of_range} (expected 0, 0)")
check_results.append(["cumulative PD valid", "0 / 0", f"{falling} / {out_of_range}", falling == 0 and out_of_range == 0])
assert falling == 0 and out_of_range == 0, "A term structure is invalid"
```

<details><summary>Output on the full data</summary>

```text
Months where cumulative PD falls: 0; outside [0, 1]: 0 (expected 0, 0)
```
</details>

**Explained.** A cumulative PD can never fall and must stay in [0, 1].

#### Cell 52 · markdown

> Check 3: the chain's first month reproduces the training matrix (month-1 PD = one-step move into a default state).

#### Cell 53 · code

```python
# Check 3: the chain's first month reproduces the training matrix (month-1 PD = one-step move into a default state)
first_month = term_structure[term_structure["month"] == 1].set_index("start_state")["cumulative_pd"]
direct = matrix.loc[START_STATES, DEFAULT_STATES].sum(axis=1)
largest_gap = float((first_month - direct).abs().max())

print(f"Largest gap between month-1 PD and the matrix: {largest_gap:.2e}")
check_results.append(["month-1 PD = matrix", "gap < 1e-12", f"{largest_gap:.1e}", largest_gap < 1e-12])
assert largest_gap < 1e-12, "The chain does not start from the matrix"
```

<details><summary>Output on the full data</summary>

```text
Largest gap between month-1 PD and the matrix: 0.00e+00
```
</details>

**Explained.** Month 1 of the chain must equal the matrix's one-step probability of moving into a default state.

#### Cell 54 · markdown

> Check 4: backtests cover all three horizons, and the training months end before the test months start.

#### Cell 55 · code

```python
# Check 4: backtests cover all three horizons, and the training months end before the test months start
horizons_present = sorted(backtest["horizon"].unique().tolist())
print(f"Horizons backtested: {horizons_present} (expected {BACKTEST_HORIZONS})")
print(f"Training months end {lifetime_train_end:%Y-%m}; first test start {backtest['first_start'].min():%Y-%m}")
passed = horizons_present == BACKTEST_HORIZONS and pd.Timestamp(lifetime_train_end) < backtest["first_start"].min()
check_results.append(["backtest horizons and embargo", f"{BACKTEST_HORIZONS}, train < test", f"{horizons_present}", passed])
assert passed, "Backtest is incomplete or overlaps training"
```

<details><summary>Output on the full data</summary>

```text
Horizons backtested: [12, 24, 36] (expected [12, 24, 36])
Training months end 2022-12; first test start 2023-01
```
</details>

**Explained.** All three backtest horizons present, and training months end (December 2022) before the first test start (January 2023).

#### Cell 56 · markdown

> ## 7. Save

#### Cell 57 · code

```python
# Save the result tables
matrix_rows = matrix.reset_index().rename(columns={"index": "from_state"})
validated_matrix_rows = validated_matrix.reset_index().rename(columns={"index": "from_state"})
con.sql("CREATE TABLE transition_matrix AS SELECT * FROM matrix_rows")
con.sql("CREATE TABLE transition_matrix_validated AS SELECT * FROM validated_matrix_rows")
con.sql("CREATE TABLE term_structure AS SELECT * FROM term_structure")
con.sql("CREATE TABLE term_structure_validated AS SELECT * FROM validated_term_structure")
con.sql("CREATE TABLE backtest AS SELECT * FROM backtest")
con.sql("CREATE TABLE live_lifetime_pd AS SELECT * FROM live_book ORDER BY loan_id")
con.sql("CREATE TABLE run_info AS SELECT * FROM eda.run_info")

expected_tables = ["backtest", "live_lifetime_pd", "run_info", "term_structure", "term_structure_validated",
                   "transition_matrix", "transition_matrix_validated"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())
print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['backtest', 'live_lifetime_pd', 'run_info', 'term_structure', 'term_structure_validated', 'transition_matrix', 'transition_matrix_validated']
Actual tables:   ['backtest', 'live_lifetime_pd', 'run_info', 'term_structure', 'term_structure_validated', 'transition_matrix', 'transition_matrix_validated']
```
</details>

**Explained.** Both matrices and both term structures are saved, plus the backtest and the live lifetime PDs. 4.01 and 4.02 read
`term_structure` (production).

#### Cell 58 · markdown

> All check results in one table.

#### Cell 59 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 5 of 5

                                        check  \
0  matrix rows sum to 1, absorbing rows fixed   
1                         cumulative PD valid   
2                         month-1 PD = matrix   
3               backtest horizons and embargo   
4                                saved tables   

                                            expected  \
0                                  gap < 1e-12, True   
1                                              0 / 0   
2                                        gap < 1e-12   
3                         [12, 24, 36], train < test   
4  [backtest, live_lifetime_pd, run_info, term_st...   

                                              actual  passed  
0                                      1.1e-16, True    True  
1                                              0 / 0    True  
2                                            0.0e+00    True  
3                                       [12, 24, 36]    True  
4  [backtest, live_lifetime_pd, run_info, term_st...    True
```
</details>

**Explained.** 5 of 5 checks passed.

#### Cell 60 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 61 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved:
 E:\Repos\CRM Portfolio\data\db\pd_lifetime.duckdb
Run time: 0.7 minutes
```
</details>

## What to take away

- The Markov chain turns one monthly matrix into a PD for every future month; absorbing states make it a first-default PD.
- The validated chain (to 2022) under-predicts every 2023+ backtest: 1.2× for current loans, about 3× for 30-DPD and forbearance.
- The production chain (latest 36 months) is used for ECL: 12-month PD of a current loan 0.59%, 30-year PD 10.6% (3.85× the
  validated chain), mostly because prepayment slowed sharply. That assumption drives a large part of stage 2 ECL.
- 76% of the lifetime PD lies beyond anything that can be backtested: a structural model risk of mortgage IFRS 9.


---

# 3.04 Macro scenarios

*Notebook:* `notebooks/3_model_development/04_scenarios.ipynb` · 64 cells

**What this notebook is for.** IFRS 9 (paragraph 5.5.17) requires ECL to be an *unbiased, probability-weighted* amount that uses
*reasonable and supportable information about past events, current conditions and forecasts of future economic conditions*.
The PD models of 3.02 and 3.03 describe borrowers; they do not know whether unemployment will rise next year. This notebook adds the
economy:

1. measure how much the 12-month PD model's miss in each quarter moved with unemployment and house prices (the **macro
   sensitivity**);
2. write down three **scenarios** (base, upside, downside) with weights;
3. turn each scenario into **PD multipliers** for years 1–3, apply them to the live book's 12-month and lifetime PDs, and weight.

In a bank this is the "forward-looking information" (FLI) or "macro overlay" step, usually owned jointly by the economics team (who
write the scenarios) and credit risk (who own the sensitivity).

**The key idea: model the gap, not the default rate.** The 12-month PD already explains the borrowers. What is left each quarter is

$$\text{gap}_q = \text{logit}(\text{observed}_q) - \text{logit}(\text{predicted}_q)$$

and that gap is regressed on the realised change in unemployment and house prices over the same 12 months. Quarters whose window
overlaps COVID relief are excluded: forbearance broke the link between unemployment and default.

**Full-data headline results.** 19 of 28 quarters used. Sensitivity: **+0.86 log-odds per percentage point of unemployment** (odds
× 2.37 per point) and −0.059 per % of house-price growth (odds × 0.56 per +10%); both signs right, both significant. The fitted
quarters span only a narrow economy (unemployment change −0.33 to +0.24 pp, HPI growth 3.1% to 6.1%), so every scenario is partly
extrapolation. With inputs **capped** to that range the downside multiplier is only 1.03; uncapped it is 7.1 in year 1 and 15.5 in
year 2. Probability-weighted lifetime PD of the live book: **8.94%** (model), **+4.35 percentage points** from extrapolation, which
4.02 reports as the post-model adjustment. Applied to the 2020 relief quarters, the macro-adjusted model would have expected 31,238
defaults; 5,112 happened. All 3 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 3.04 Scenarios
>
> **Question:** how do unemployment and house prices move PD, and when is an overlay needed?
>
> IFRS 9 asks for expected losses that are **forward-looking** and **probability-weighted** over several economic scenarios.
> The PD models so far learned from the past. This notebook links them to the economy:
>
> 1. lines up each quarter's observed 12-month default rate with what unemployment and house prices did over those 12 months,
> 2. measures how far the default rate moved away from the model when the economy moved (the **macro sensitivity**),
> 3. writes three scenarios (base, upside, downside) that start from today's data and **revert** to long-run levels,
> 4. turns each scenario into PD multipliers and applies them to the live book's 12-month and lifetime PDs,
> 5. shows the 2020 case, where unemployment jumped and defaults did not, and states when a **post-model overlay** is needed.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
import statsmodels.api as sm

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings
>
> The scenario numbers are **judgement**, written down here so they can be challenged. Downside and upside are
> 12-month shocks; after that every path returns in a straight line to its long-run level over the next 24 months.

#### Cell 6 · code

```python
# Settings: paths, publication lags, scenario design and weights
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"
MACRO_FOLDER = PROJECT / "data/raw/macro"

PD_12M_DB = PROJECT / "data/db/pd_12m.duckdb"
PD_LIFETIME_DB = PROJECT / "data/db/pd_lifetime.duckdb"
DB_FILE = PROJECT / "data/db/scenarios.duckdb"
TMP_DB_FILE = PROJECT / "data/db/scenarios.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/scenarios"

UNEMPLOYMENT_LAG, HPI_LAG = 1, 3          # months before a month's figure is published (design rule)
RELIEF_START, RELIEF_END = "2020-04-01", "2021-12-01"  # COVID forbearance: left out of the fit, shown separately
SHOCK_MONTHS, REVERSION_MONTHS, PATH_MONTHS = 12, 24, 36

# Scenario shocks over the first 12 months: change in unemployment (percentage points), house price growth (%)
SCENARIOS = {"base": (0.0, 3.0), "upside": (-0.5, 6.0), "downside": (3.0, -10.0)}
WEIGHTS = {"base": 0.60, "upside": 0.15, "downside": 0.25}  # judgement; must add up to 1
LONG_RUN_HPI_GROWTH = 3.0                 # % a year that house prices revert to (below the 2016-2026 boom on purpose)

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** **The scenario design is judgement, and that is stated openly.**
- Publication lags: unemployment is published about 1 month after the month, the house-price index about 3 months after the quarter.
  At T we only use what was public at T.
- Relief window April 2020–December 2021 (COVID forbearance) is excluded from the fit.
- 12 months of shock, 24 months of straight-line reversion, 36 months of path.
- Shocks: base (0 pp unemployment, +3% HPI), upside (−0.5 pp, +6%), downside (+3 pp, −10%).
- Weights 60 / 15 / 25: deliberately skewed to the downside. A symmetric 50/25/25 would understate the non-linearity (losses rise
  faster in a downturn than they fall in a boom), which is the reason IFRS 9 asks for several scenarios rather than one central one.
- Long-run HPI growth 3%, below the 2016–2026 boom on purpose.

#### Cell 7 · markdown

> ## 1. The macro data
>
> Three FRED series: the US unemployment rate (`UNRATE`, monthly), the FHFA all-transactions house price index (`USSTHPI`, quarterly)
> and the 30-year mortgage rate (`MORTGAGE30US`, weekly; shown for context only). We put them on one monthly table.
> House prices are quarterly, so each month takes the index of its quarter.

**Explained.** FRED series, saved locally in `data/raw/macro`. The mortgage rate is context only (it drives prepayment, which the lifetime chain
already reflects).

#### Cell 8 · code

```python
# Read the three series
unemployment = pd.read_csv(MACRO_FOLDER / "UNRATE.csv", parse_dates=["observation_date"])
house_prices = pd.read_csv(MACRO_FOLDER / "USSTHPI.csv", parse_dates=["observation_date"])
mortgage_rate = pd.read_csv(MACRO_FOLDER / "MORTGAGE30US.csv", parse_dates=["observation_date"])
for name, table in [("UNRATE", unemployment), ("USSTHPI", house_prices), ("MORTGAGE30US", mortgage_rate)]:
    print(f"{name:13} {table['observation_date'].min():%Y-%m} to {table['observation_date'].max():%Y-%m}, {len(table):,} rows")
```

<details><summary>Output on the full data</summary>

```text
UNRATE        1948-01 to 2026-11, 947 rows
USSTHPI       1975-01 to 2026-07, 207 rows
MORTGAGE30US  1971-04 to 2026-12, 2,906 rows
```
</details>

**Explained.** `parse_dates=["observation_date"]` reads FRED's date column as dates. UNRATE from 1948, the HPI from 1975, the weekly mortgage rate
from 1971.

#### Cell 9 · markdown

> One row per month from 2015 on: unemployment, house price index of the quarter, average mortgage rate.

#### Cell 10 · code

```python
# One row per month from 2015 on: unemployment, house price index of the quarter, average mortgage rate
months = pd.DataFrame({"month": pd.date_range("2015-01-01", unemployment["observation_date"].max(), freq="MS")})
months["quarter_start"] = months["month"].dt.to_period("Q").dt.start_time
macro = months.merge(unemployment.rename(columns={"observation_date": "month", "UNRATE": "unemployment"}), on="month", how="left")
macro = macro.merge(house_prices.rename(columns={"observation_date": "quarter_start", "USSTHPI": "hpi"}), on="quarter_start", how="left")
mortgage_rate["month"] = mortgage_rate["observation_date"].dt.to_period("M").dt.start_time
monthly_rate = mortgage_rate.groupby("month")["MORTGAGE30US"].mean().rename("mortgage_rate").reset_index()
macro = macro.merge(monthly_rate, on="month", how="left").drop(columns="quarter_start")
macro.tail(4)
```

<details><summary>Output on the full data</summary>

```text
month  unemployment     hpi  mortgage_rate
139 2026-08-01           4.1  723.22         6.6675
140 2026-09-01           4.2  723.22         6.8625
141 2026-10-01           4.1     NaN         7.3280
142 2026-11-01           4.0     NaN         7.1950
```
</details>

**Explained.** One row per month: `to_period("Q").dt.start_time` maps each month to the start of its quarter so the quarterly HPI can be joined; the
weekly mortgage rate is averaged per month. The last months show HPI missing: the quarter is not published yet (the lag).

#### Cell 11 · markdown

> Chart: the three series since 2015, with the COVID relief period shaded.

#### Cell 12 · code

```python
# Chart: the three series since 2015, with the COVID relief period shaded
fig, axes = plt.subplots(1, 3, figsize=(16, 4))
for ax, column, unit in zip(axes, ["unemployment", "hpi", "mortgage_rate"], ["%", "index (1980 Q1 = 100)", "%"]):
    ax.plot(macro["month"], macro[column], color=COLORS[0])
    ax.axvspan(pd.Timestamp(RELIEF_START), pd.Timestamp(RELIEF_END), color="#e7e7e7", zorder=0)
    ax.set_title(column, fontsize=10)
    ax.set_ylabel(unit)
    ax.set_xlabel("Month")
fig.suptitle("Unemployment spiked in 2020 while house prices kept rising; shaded = COVID relief", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "macro_history.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Three panels, relief period shaded with `axvspan`.

#### Cell 13 · markdown

> **Takeaway:** 2016-2026 had one unemployment shock (2020) and no house-price fall, so the data can tell us little about a downside
> like 2008. That is the core limit of every forward-looking number in this project.

**Explained.** This is the single most important limitation of the whole forward-looking layer: the data contain one unemployment shock, during which
a policy suppressed defaults, and no fall in house prices at all. A 2008-style downside cannot be estimated from these data, only
extrapolated.

#### Cell 14 · markdown

> ## 2. What did the economy do over each snapshot's 12 months?
>
> From 3.02 we have, per snapshot quarter, the observed 12-month default rate and the model's average prediction.
> For each quarter we add what happened over the **same 12 months**:
>
> - **change in unemployment:** the average rate over the next 12 months minus the rate in the snapshot month (percentage points),
> - **house price growth:** the index 12 months later over the index now, minus 1 (%).
>
> These are realised values, because we are explaining outcomes after the fact; the scenarios then supply them for the future.

**Explained.** **Realised, not forecast.** To *estimate* a sensitivity we use what actually happened after each snapshot. The scenarios then supply
the future values.

#### Cell 15 · code

```python
# Observed and predicted 12-month default rate per snapshot quarter (from 3.02)
con = duckdb.connect()
con.execute(f"ATTACH '{PD_12M_DB}' AS pd_12m (READ_ONLY)").fetchall()
con.execute(f"ATTACH '{PD_LIFETIME_DB}' AS pd_lifetime (READ_ONLY)").fetchall()
quarters = con.sql("SELECT role, period_month AS month, snapshots, defaults, observed, predicted FROM pd_12m.observed_vs_predicted ORDER BY month").df()
T = pd.Timestamp(con.sql("SELECT t_month FROM pd_12m.run_info").fetchall()[0][0])
print(f"{len(quarters)} snapshot quarters; T = {T:%Y-%m}")
```

<details><summary>Output on the full data</summary>

```text
28 snapshot quarters; T = 2026-06
```
</details>

**Explained.** Reads 3.02's per-quarter observed and predicted rates. A plain in-memory DuckDB connection is enough here (the inputs are small).

#### Cell 16 · markdown

> Realised macro change over each quarter's next 12 months.

#### Cell 17 · code

```python
# Realised macro change over each quarter's next 12 months
unemployment_now, unemployment_ahead, hpi_growth = [], [], []
macro_by_month = macro.set_index("month")
for month in quarters["month"]:
    next_12 = macro_by_month.loc[month + pd.DateOffset(months=1): month + pd.DateOffset(months=12)]
    unemployment_now.append(macro_by_month.loc[month, "unemployment"])
    unemployment_ahead.append(next_12["unemployment"].mean())
    hpi_growth.append((macro_by_month.loc[month + pd.DateOffset(months=12), "hpi"] / macro_by_month.loc[month, "hpi"] - 1) * 100)

quarters["unemployment_change"] = np.array(unemployment_ahead) - np.array(unemployment_now)
quarters["hpi_growth"] = hpi_growth
quarters[["month", "observed", "predicted", "unemployment_change", "hpi_growth"]].round(4).tail(6)
```

<details><summary>Output on the full data</summary>

```text
C:\Users\Devesh\AppData\Local\Temp\ipykernel_16420\1095763527.py:12: UserWarning: obj.round has no effect with datetime, timedelta, or period dtypes. Use obj.dt.round(...) instead.
  quarters[["month", "observed", "predicted", "unemployment_change", "hpi_growth"]].round(4).tail(6)

        month  observed  predicted  unemployment_change  hpi_growth
22 2024-03-01    0.0059     0.0031               0.2000      4.6427
23 2024-06-01    0.0062     0.0032               0.0583      3.7548
24 2024-09-01    0.0064     0.0033               0.1000      3.3765
25 2024-12-01    0.0065     0.0035               0.1636      3.5149
26 2025-03-01    0.0066     0.0033               0.1182      3.4587
27 2025-06-01    0.0068     0.0034               0.2364      3.1134
```
</details>

**Explained.** For each quarter, `macro_by_month.loc[month + 1 : month + 12]` (label slicing on a date index, inclusive both ends) is the next 12
months. Unemployment change = their average minus the level now; HPI growth = index 12 months later / now − 1. The last test
quarters: unemployment +0.06 to +0.24 pp, HPI +3.1% to +4.6%, while observed default rates run at roughly twice predicted.

#### Cell 18 · markdown

> ### The gap we try to explain
>
> The model's prediction already reflects the borrowers. What is left is the gap on the log-odds scale:
>
> $$\text{gap}_q = \text{logit}(\text{observed}_q) - \text{logit}(\text{predicted}_q), \qquad \text{logit}(p) = \ln\frac{p}{1-p}$$
>
> A gap of +0.3 means the odds of default were $e^{0.3} = 1.35$ times what the model expected that quarter.
> Quarters whose 12 months overlap COVID relief are **left out** of the fit: forbearance held defaults down regardless of unemployment.
> Quarters with no defaults are left out too, because their log-odds is minus infinity.

**Explained.** **Why the log-odds scale.** The PD model is a logistic regression, so its natural unit is log-odds. A gap of $g$ means the odds were
$e^{g}$ times the model's: a multiplicative correction that can be applied to any loan's PD without pushing it above 1.

#### Cell 19 · code

```python
# Gap per quarter, and which quarters are used for the fit
quarters["gap"] = np.log(quarters["observed"] / (1 - quarters["observed"])) - np.log(quarters["predicted"] / (1 - quarters["predicted"]))
window_end = quarters["month"] + pd.DateOffset(months=12)
quarters["overlaps_relief"] = (window_end >= pd.Timestamp(RELIEF_START)) & (quarters["month"] <= pd.Timestamp(RELIEF_END))
quarters["used_in_fit"] = ~quarters["overlaps_relief"] & (quarters["defaults"] > 0)
print(f"Quarters used in the fit: {int(quarters['used_in_fit'].sum())} of {len(quarters)} "
      f"({int(quarters['overlaps_relief'].sum())} overlap relief, {int((quarters['defaults'] == 0).sum())} have no defaults)")
```

<details><summary>Output on the full data</summary>

```text
Quarters used in the fit: 19 of 28 (9 overlap relief, 0 have no defaults)
```
</details>

**Explained.** `overlaps_relief` is true if the quarter's 12-month window [month, month + 12] touches April 2020–December 2021. 9 of 28 quarters
overlap; none has zero defaults; 19 are used.

#### Cell 20 · markdown

> ## 3. The macro sensitivity
>
> $$\text{gap}_q = a + b_u\,\Delta U_q + b_h\,\text{HPI growth}_q + \varepsilon_q$$
>
> Fitted by **weighted least squares**, each quarter weighted by its number of defaults: for a rare event the variance of the log-odds
> is about $1/\text{defaults}$, so quarters with more defaults are measured more precisely and count more.
>
> Expected signs: $b_u > 0$ (rising unemployment raises defaults) and $b_h < 0$ (rising house prices lower them).
> A coefficient is **usable** only if its sign is right; otherwise it is set to 0 and an overlay is flagged.

**Explained.** **Weighted least squares.** For a binomial proportion with $d$ defaults, the variance of the estimated log-odds is approximately
$1/d + 1/(n-d) \approx 1/d$ when defaults are rare. WLS with weights $w_q = d_q$ is therefore the inverse-variance estimator: precise
quarters count more.

#### Cell 21 · code

```python
# Weighted least squares on the quarters used in the fit
fit_quarters = quarters[quarters["used_in_fit"]]
X = sm.add_constant(fit_quarters[["unemployment_change", "hpi_growth"]])
sensitivity = sm.WLS(fit_quarters["gap"], X, weights=fit_quarters["defaults"]).fit()
sensitivity_table = pd.DataFrame({"coefficient": sensitivity.params, "std_error": sensitivity.bse, "p_value": sensitivity.pvalues})
sensitivity_table["ci_low"], sensitivity_table["ci_high"] = sensitivity.conf_int()[0], sensitivity.conf_int()[1]
sensitivity_table.round(4)
```

<details><summary>Output on the full data</summary>

```text
coefficient  std_error  p_value  ci_low  ci_high
const                     0.7344     0.0838   0.0000  0.5568   0.9121
unemployment_change       0.8638     0.1446   0.0000  0.5573   1.1703
hpi_growth               -0.0589     0.0184   0.0056 -0.0980  -0.0199
```
</details>

**Explained.** `sm.WLS(y, X, weights=...)`. Results:

| Term | Coefficient | 95% CI |
| --- | --- | --- |
| constant | 0.734 | 0.557 to 0.912 |
| unemployment change (per pp) | **0.864** | 0.557 to 1.170 |
| HPI growth (per %) | **−0.059** | −0.098 to −0.020 |

Method note: 19 quarters, overlapping 12-month windows (consecutive quarters share 9 months of outcome), so the residuals are
autocorrelated and the true intervals are wider than shown. With so few points this is indicative, not a precise estimate.

#### Cell 22 · markdown

> Keep a coefficient only if its sign is right.

#### Cell 23 · code

```python
# Keep a coefficient only if its sign is right
b_unemployment = sensitivity.params["unemployment_change"] if sensitivity.params["unemployment_change"] > 0 else 0.0
b_hpi = sensitivity.params["hpi_growth"] if sensitivity.params["hpi_growth"] < 0 else 0.0
unusable = [name for name, value in [("unemployment_change", b_unemployment), ("hpi_growth", b_hpi)] if value == 0.0]

print(f"Unemployment: {b_unemployment:+.4f} log-odds per percentage point -> odds x{np.exp(b_unemployment):.3f} per point")
print(f"House prices: {b_hpi:+.4f} log-odds per % growth -> odds x{np.exp(b_hpi * 10):.3f} per +10% growth")
print(f"Wrong sign, set to 0 (overlay needed): {unusable}")
```

<details><summary>Output on the full data</summary>

```text
Unemployment: +0.8638 log-odds per percentage point -> odds x2.372 per point
House prices: -0.0589 log-odds per % growth -> odds x0.555 per +10% growth
Wrong sign, set to 0 (overlay needed): []
```
</details>

**Explained.** A sign rule, written before seeing the result: unemployment must raise default and house-price growth must lower it, otherwise the
coefficient is set to 0 and an overlay flagged. Both pass here. Odds × 2.37 per point of unemployment; × 0.56 per +10% house prices.

#### Cell 24 · markdown

> The intercept $a$ is not used for the scenarios: it is the average model miss in the fitted quarters, which belongs to calibration
> (3.02, validation), not to the economy.
>
> **If the house-price coefficient comes out with the wrong sign, why, and why it is not "fixed" here.** The 12-month PD model already
> contains each loan's *estimated current LTV* band, which Freddie updates with house prices, and its months-on-book band (seasoning).
> So most of the house-price effect is already inside the prediction, and the gap we regress is what is left after it. What remains in
> the house-price growth series then mainly moves with unemployment (both turned in the same quarters), and with only a few dozen
> quarters the two cannot be separated cleanly. Adding seasoning or vintage controls would not help: seasoning is already in the model,
> and vintage dummies would use up the few quarters we have. The coefficient is therefore set to 0, house prices reach ECL through the
> scenario LTV in the LGD (4.02), and the gap is recorded in the overlay register.

**Explained.** **Why the intercept is dropped.** $a = 0.73$ says that in the fitted quarters (mostly 2023–25) the model's odds were on average
$e^{0.73} = 2.1$ times too low, whatever the economy did. That is the calibration gap of 3.02, not an economic effect; folding it into
the scenarios would mix two different problems. It is left to validation and to the overlay discussion.

The second paragraph explains, for the record, why a wrong-sign HPI coefficient (seen on the 3% development sample) is set to zero
rather than "fixed" with more controls (DEC-021).

#### Cell 25 · code

```python
# Range of the economy seen in the fitted quarters (scenarios outside it are extrapolation)
fitted_range = fit_quarters[["unemployment_change", "hpi_growth"]].agg(["min", "max"])
fitted_range
```

<details><summary>Output on the full data</summary>

```text
unemployment_change  hpi_growth
min            -0.325000    3.113364
max             0.241667    6.128228
```
</details>

**Explained.** The fitted range: unemployment change −0.33 to +0.24 pp, HPI growth 3.1% to 6.1%. Any scenario outside this box is extrapolation.

#### Cell 26 · markdown

> ## 4. The 2020 forbearance case
>
> What would the sensitivity have predicted for the quarters around COVID, if forbearance had not existed?
> Unemployment rose by up to 10 percentage points; the sensitivity applied to that change implies a large jump in defaults.
> The observed rate barely moved, because payments were paused, not missed. A model that only knows unemployment would have
> overstated losses badly: this is the textbook case for a **post-model overlay** (a documented adjustment outside the model).

**Explained.** **A natural experiment.** If the sensitivity had been applied in 2020 without judgement, what would it have said?

#### Cell 27 · code

```python
# Macro-adjusted prediction for every quarter: shift the model's log-odds by the sensitivity
shift = b_unemployment * quarters["unemployment_change"] + b_hpi * quarters["hpi_growth"]
model_log_odds = np.log(quarters["predicted"] / (1 - quarters["predicted"]))
quarters["macro_adjusted"] = 1 / (1 + np.exp(-(model_log_odds + shift)))
relief_rows = quarters[quarters["overlaps_relief"]]
print(f"Relief quarters: observed defaults {int(relief_rows['defaults'].sum())}, "
      f"macro-adjusted model expects {relief_rows['macro_adjusted'].mul(relief_rows['snapshots']).sum():.0f}")
```

<details><summary>Output on the full data</summary>

```text
Relief quarters: observed defaults 5112, macro-adjusted model expects 31238
```
</details>

**Explained.** `shift = b_u ΔU + b_h HPI` added to each quarter's model log-odds, then back through the logistic function
$p = 1/(1+e^{-x})$. In the relief quarters the macro-adjusted model expects **31,238** defaults; **5,112** happened (6.1×).

#### Cell 28 · markdown

> Chart: observed, model and macro-adjusted 12-month default rate per snapshot quarter.

#### Cell 29 · code

```python
# Chart: observed, model and macro-adjusted 12-month default rate per snapshot quarter
fig, ax = plt.subplots(figsize=(10, 5))
ax.axvspan(relief_rows["month"].min(), relief_rows["month"].max(), color="#e7e7e7", zorder=0)
ax.plot(quarters["month"], quarters["observed"] * 100, "o-", color=COLORS[0], label="observed")
ax.plot(quarters["month"], quarters["predicted"] * 100, "--", color="#666666", label="12-month PD model")
ax.plot(quarters["month"], quarters["macro_adjusted"] * 100, ":", color=COLORS[7], label="model + macro sensitivity")
ax.set_xlabel("Snapshot quarter (shaded: 12 months overlap COVID relief, left out of the fit)")
ax.set_ylabel("Default in the next 12 months (%)")
ratio = relief_rows["macro_adjusted"].mul(relief_rows["snapshots"]).sum() / max(relief_rows["defaults"].sum(), 1)
ax.set_title(f"In the relief quarters the macro-adjusted model expects {ratio:.1f}x the defaults that happened")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "forbearance_case_2020.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Observed, model and macro-adjusted rates per quarter; relief quarters shaded.

#### Cell 30 · markdown

> **Takeaway:** when a policy breaks the link between the economy and defaults, the model must not be applied mechanically;
> the overlay is the judgement that replaces it, sized and written down.

**Explained.** This is why "post-model adjustment" (PMA) is not a fudge: it is the documented place where judgement replaces a model that is known
to be wrong for a specific reason.

#### Cell 31 · markdown

> ## 5. Three scenarios with reversion
>
> Each path starts from the latest figure **published** at T (unemployment is published 1 month late, house prices 3 months late),
> moves by the scenario shock over 12 months, then returns in a straight line over 24 months to the long-run level:
> the 2016-2026 median unemployment rate, and house prices growing at the long-run rate.

**Explained.** Each path starts from what was **published** at T, which matters: using June 2026 unemployment at T = June 2026 would be look-ahead.

#### Cell 32 · code

```python
# Starting points known at T, and the long-run unemployment level
start_unemployment = macro_by_month.loc[T - pd.DateOffset(months=UNEMPLOYMENT_LAG), "unemployment"]
start_hpi = macro_by_month.loc[T - pd.DateOffset(months=HPI_LAG), "hpi"]
long_run_unemployment = macro.loc[macro["month"].between("2016-01-01", T), "unemployment"].median()
print(f"Unemployment at T (published): {start_unemployment:.1f}%; long-run (2016-2026 median): {long_run_unemployment:.1f}%")
print(f"House price index at T (published): {start_hpi:.1f}")
```

<details><summary>Output on the full data</summary>

```text
Unemployment at T (published): 4.3%; long-run (2016-2026 median): 4.1%
House price index at T (published): 711.9
```
</details>

**Explained.** Unemployment at T = May 2026's figure (4.3%); HPI = the index for the quarter starting March 2026 (711.9). Long-run unemployment = the
2016–2026 median, 4.1%.

#### Cell 33 · markdown

> Monthly path per scenario: shock over 12 months, then straight-line reversion over 24 months.

#### Cell 34 · code

```python
# Monthly path per scenario: shock over 12 months, then straight-line reversion over 24 months
path_rows = []
for scenario, (unemployment_shock, hpi_shock) in SCENARIOS.items():
    shocked_unemployment = start_unemployment + unemployment_shock
    hpi_value = start_hpi
    for month in range(0, PATH_MONTHS + 1):
        if month <= SHOCK_MONTHS:
            unemployment_value = start_unemployment + unemployment_shock * month / SHOCK_MONTHS
            yearly_growth = hpi_shock
        else:
            progress = (month - SHOCK_MONTHS) / REVERSION_MONTHS
            unemployment_value = shocked_unemployment + (long_run_unemployment - shocked_unemployment) * progress
            yearly_growth = hpi_shock + (LONG_RUN_HPI_GROWTH - hpi_shock) * progress
        if month > 0:
            hpi_value = hpi_value * (1 + yearly_growth / 100 / 12)  # one month of growth at this month's yearly rate
        path_rows.append([scenario, month, unemployment_value, yearly_growth, hpi_value])

paths = pd.DataFrame(path_rows, columns=["scenario", "month", "unemployment", "hpi_yearly_growth", "hpi"])
paths[paths["month"].isin([0, 12, 36])].round(2)
```

<details><summary>Output on the full data</summary>

```text
scenario  month  unemployment  hpi_yearly_growth     hpi
0        base      0           4.3                3.0  711.92
12       base     12           4.3                3.0  733.57
36       base     36           4.1                3.0  778.88
37     upside      0           4.3                6.0  711.92
49     upside     12           3.8                6.0  755.83
73     upside     36           4.1                3.0  825.84
74   downside      0           4.3              -10.0  711.92
86   downside     12           7.3              -10.0  643.90
110  downside     36           4.1                3.0  603.51
```
</details>

**Explained.** The path loop: months 0–12 move linearly to the shocked level; months 13–36 revert linearly to the long-run level. House prices are
built by compounding a *yearly growth rate* that itself reverts: each month multiplies the index by $(1 + g_m / 12)$. Downside: 7.3%
unemployment and HPI 643.9 (−9.6%) at month 12; HPI keeps falling during reversion until growth turns positive, ending at 603.5.

#### Cell 35 · markdown

> Chart: scenario paths for unemployment and house prices.

#### Cell 36 · code

```python
# Chart: scenario paths for unemployment and house prices
scenario_colors = {"base": "#666666", "upside": COLORS[2], "downside": COLORS[7]}
fig, axes = plt.subplots(1, 2, figsize=(13, 4))
for scenario, color in scenario_colors.items():
    rows = paths[paths["scenario"] == scenario]
    axes[0].plot(rows["month"], rows["unemployment"], color=color, label=f"{scenario} ({WEIGHTS[scenario]:.0%})")
    axes[1].plot(rows["month"], rows["hpi"], color=color, label=scenario)
for ax in axes:
    ax.axvline(SHOCK_MONTHS, color="#c2c2c2", linestyle=":")
    ax.set_xlabel("Months after T")
axes[0].set_ylabel("Unemployment rate (%)")
axes[1].set_ylabel("House price index")
axes[0].legend()
fig.suptitle("Scenarios shock for 12 months, then revert to long-run levels by month 36", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "scenario_paths.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Two panels, coloured by scenario, with the weight in the legend.

#### Cell 37 · markdown

> ## 6. From scenario to PD multipliers
>
> For each scenario and each year ahead (years 1, 2, 3), we measure how far the economy is from where it stood at T:
> - $\Delta U_k$ = average unemployment in year $k$ minus unemployment at T (percentage points),
> - $\text{HPI}_k$ = house price growth from T to the end of year $k$ (%),
>
> and turn that into an **odds multiplier** with the sensitivity: $k = \exp(b_u\,\Delta U_k + b_h\,\text{HPI}_k)$.
> For year 1 this is exactly the 12-month change the sensitivity was fitted on. For years 2 and 3 we measure from T, not from the
> start of the year: in the downside, unemployment falls during year 2 but stays well above its level at T, and default risk follows
> the level of stress, not its direction. (Measured year on year, the downside would look *better* than base in years 2-3.)
>
> After year 3 the multiplier is 1: every path is back at its long-run level, and the lifetime term structure from 3.03, fitted over
> a full cycle, already describes long-run risk. Three years is our *reasonable and supportable* forecast period.
>
> Inputs outside the fitted range are **capped** at the range for the model multiplier. The extra effect of the uncapped input
> is reported separately as the **overlay**: the part of the number that rests on extrapolation and judgement, not data.

**Explained.** **From path to multiplier.** For year $k$:

$$m_k = \exp\big(b_u\,\Delta U_k + b_h\,\text{HPI}_k\big)$$

where both inputs are measured **from T**, not year on year. The reasoning: default risk responds to the *level* of stress
(unemployment 2 points above today), not to whether it is improving. Measured year on year, the downside's year 2 (unemployment
falling from its peak) would wrongly look better than base.

**Reasonable and supportable period = 3 years.** After that the multiplier is 1 and the lifetime chain's long-run rates take over.
This mirrors common bank practice (3–5 years, then reversion to long-run averages).

**Capping.** The sensitivity was estimated on a narrow economy; inputs are clipped to the fitted range for the *model* multiplier,
and the extra effect of the full input is kept separately as the overlay.

#### Cell 38 · code

```python
# Yearly macro inputs per scenario, measured from T: unemployment change and house price growth for years 1, 2, 3
yearly_rows = []
for scenario in SCENARIOS:
    rows = paths[paths["scenario"] == scenario].set_index("month")
    for year in [1, 2, 3]:
        start, end = (year - 1) * 12, year * 12
        unemployment_change = rows.loc[start + 1:end, "unemployment"].mean() - rows.loc[0, "unemployment"]
        hpi_growth = (rows.loc[end, "hpi"] / rows.loc[0, "hpi"] - 1) * 100
        yearly_rows.append([scenario, year, unemployment_change, hpi_growth])

yearly = pd.DataFrame(yearly_rows, columns=["scenario", "year", "unemployment_change", "hpi_growth"])
yearly.round(3)
```

<details><summary>Output on the full data</summary>

```text
scenario  year  unemployment_change  hpi_growth
0      base     1               -0.000       3.042
1      base     2               -0.054       6.176
2      base     3               -0.154       9.405
3    upside     1               -0.271       6.168
4    upside     2               -0.419      11.808
5    upside     3               -0.269      16.001
6  downside     1                1.625      -9.554
7  downside     2                2.133     -15.245
8  downside     3                0.533     -15.228
```
</details>

**Explained.** `rows.loc[start + 1 : end, "unemployment"].mean()` is the year's average; `rows.loc[end, "hpi"] / rows.loc[0, "hpi"] - 1` growth from
T. Downside: +1.6 pp and −9.6% in year 1, +2.1 pp and −15.2% in year 2.

#### Cell 39 · markdown

> Multipliers: model (inputs capped at the fitted range) and uncapped; the difference is the overlay.

#### Cell 40 · code

```python
# Multipliers: model (inputs capped at the fitted range) and uncapped; the difference is the overlay
low_u, high_u = fitted_range.loc["min", "unemployment_change"], fitted_range.loc["max", "unemployment_change"]
low_h, high_h = fitted_range.loc["min", "hpi_growth"], fitted_range.loc["max", "hpi_growth"]
yearly["capped_unemployment"] = yearly["unemployment_change"].clip(low_u, high_u)
yearly["capped_hpi"] = yearly["hpi_growth"].clip(low_h, high_h)
yearly["model_multiplier"] = np.exp(b_unemployment * yearly["capped_unemployment"] + b_hpi * yearly["capped_hpi"])
yearly["uncapped_multiplier"] = np.exp(b_unemployment * yearly["unemployment_change"] + b_hpi * yearly["hpi_growth"])
yearly["outside_fitted_range"] = (yearly["capped_unemployment"] != yearly["unemployment_change"]) | (yearly["capped_hpi"] != yearly["hpi_growth"])
yearly.to_csv(OUTPUT_FOLDER / "scenario_multipliers.csv", index=False)
yearly[["scenario", "year", "model_multiplier", "uncapped_multiplier", "outside_fitted_range"]].round(3)
```

<details><summary>Output on the full data</summary>

```text
scenario  year  model_multiplier  uncapped_multiplier  outside_fitted_range
0      base     1             0.832                0.836                  True
1      base     2             0.665                0.663                  True
2      base     3             0.610                0.503                  True
3    upside     1             0.552                0.550                  True
4    upside     2             0.526                0.347                  True
5    upside     3             0.553                0.309                  True
6  downside     1             1.026                7.147                  True
7  downside     2             1.026               15.503                  True
8  downside     3             1.026                3.888                  True
```
</details>

**Explained.** `clip(low, high)` caps each input. Every row is outside the fitted range (even base's 3-year HPI growth of 9.4% exceeds 6.1%).

| Scenario | Year 1 model / uncapped | Year 2 | Year 3 |
| --- | --- | --- | --- |
| base | 0.83 / 0.84 | 0.67 / 0.66 | 0.61 / 0.50 |
| upside | 0.55 / 0.55 | 0.53 / 0.35 | 0.55 / 0.31 |
| downside | **1.03 / 7.15** | 1.03 / 15.5 | 1.03 / 3.89 |

Read this critically. The capped downside is barely above 1 because the fitted range contains only a +0.24 pp unemployment rise; the
uncapped 7.1–15.5× multipliers rest entirely on extrapolating a log-linear relationship far beyond the data. The truth is somewhere
between, and that is exactly why the difference is reported as a judgemental overlay, not hidden in the model. Note too that base is
*below* 1: the base path has house prices growing, which the sensitivity reads as lowering risk relative to the model.

#### Cell 41 · markdown

> ## 7. Scenario PDs for the live book at T
>
> - **12-month PD** (from 3.02): multiplied, on the odds scale, by the year-1 multiplier.
> - **Lifetime PD** (from 3.03): each month's marginal PD is multiplied by the multiplier of its year,
>   then summed over the loan's remaining term (years 4+ use 1, see above).
>   For PDs this small, multiplying the odds and multiplying the PD are nearly the same.
>
> The probability-weighted PD is the weighted average over the three scenarios.

**Explained.** How multipliers reach the PDs:
- 12-month PD: odds × year-1 multiplier: $p' = \frac{m\,o}{1 + m\,o}$ with $o = p/(1-p)$.
- Lifetime PD: each month's marginal PD × that month's multiplier, summed to the remaining term:
  $\text{LPD}_s = \min\big(1, \sum_{h=1}^{H} m_{s,h}\,\text{mPD}(h)\big)$.

Scaling the marginal PD directly (rather than its odds) is an approximation that is fine for monthly marginal PDs of a few basis
points; `least(..., 1)` stops it exceeding 1 for very risky loans.

#### Cell 42 · code

```python
# Multiplier for every month ahead (1-480), per scenario: years 1-3 from the table, 1 after that
month_multipliers = []
for scenario in SCENARIOS:
    for month in range(1, 481):
        year = (month - 1) // 12 + 1
        if year <= 3:
            row = yearly[(yearly["scenario"] == scenario) & (yearly["year"] == year)].iloc[0]
            month_multipliers.append([scenario, month, row["model_multiplier"], row["uncapped_multiplier"]])
        else:
            month_multipliers.append([scenario, month, 1.0, 1.0])
month_multipliers = pd.DataFrame(month_multipliers, columns=["scenario", "month", "model_multiplier", "uncapped_multiplier"])
month_multipliers.groupby("scenario")[["model_multiplier", "uncapped_multiplier"]].first().round(3)
```

<details><summary>Output on the full data</summary>

```text
model_multiplier  uncapped_multiplier
scenario                                       
base                 0.832                0.836
downside             1.026                7.147
upside               0.552                0.550
```
</details>

**Explained.** A 3 × 480 table: years 1–3 from the multiplier table, 1.0 thereafter.

#### Cell 43 · markdown

> Lifetime PD per live loan and scenario: sum of scaled marginal PDs up to the remaining term.

#### Cell 44 · code

```python
# Lifetime PD per live loan and scenario: sum of scaled marginal PDs up to the remaining term
lifetime_by_scenario = con.sql('''
    SELECT l.loan_id, m.scenario,
           least(sum(t.marginal_pd * m.model_multiplier), 1)    AS lifetime_pd,
           least(sum(t.marginal_pd * m.uncapped_multiplier), 1) AS lifetime_pd_uncapped
    FROM pd_lifetime.live_lifetime_pd AS l
    JOIN pd_lifetime.term_structure AS t ON t.start_state = l.state AND t.month <= greatest(l.remaining_months, 1)
    JOIN month_multipliers AS m ON m.month = t.month
    GROUP BY l.loan_id, m.scenario
''').df()
lifetime_by_scenario.groupby("scenario")[["lifetime_pd", "lifetime_pd_uncapped"]].mean().round(5)
```

<details><summary>Output on the full data</summary>

```text
lifetime_pd  lifetime_pd_uncapped
scenario                                   
base          0.08808               0.08730
downside      0.09559               0.27354
upside        0.08420               0.08099
```
</details>

**Explained.** One SQL join does the per-loan lifetime sum: each live loan × the term-structure months up to its remaining term × that month's
multiplier. Mean lifetime PD: base 8.81%, downside 9.56% (uncapped 27.4%), upside 8.42%.

#### Cell 45 · markdown

> 12-month PD per live loan and scenario (year-1 multiplier on the odds).

#### Cell 46 · code

```python
# 12-month PD per live loan and scenario (year-1 multiplier on the odds)
live_12m = con.sql("SELECT loan_id, pd_12m FROM pd_12m.scored_snapshots WHERE role = 'live_test'").df()
year_1 = yearly[yearly["year"] == 1].set_index("scenario")
twelve_month_rows = []
for scenario in SCENARIOS:
    odds = live_12m["pd_12m"] / (1 - live_12m["pd_12m"]) * year_1.loc[scenario, "model_multiplier"]
    twelve_month_rows.append(pd.DataFrame({"loan_id": live_12m["loan_id"], "scenario": scenario, "pd_12m": odds / (1 + odds)}))
twelve_month = pd.concat(twelve_month_rows, ignore_index=True)

scenario_pd = twelve_month.merge(lifetime_by_scenario, on=["loan_id", "scenario"], how="outer")
scenario_pd.groupby("scenario")[["pd_12m", "lifetime_pd"]].mean().round(5)
```

<details><summary>Output on the full data</summary>

```text
pd_12m  lifetime_pd
scenario                      
base      0.00330      0.08808
downside  0.00396      0.09559
upside    0.00228      0.08420
```
</details>

**Explained.** The 12-month PD per scenario on the odds scale. Mean: base 0.33%, downside 0.40%, upside 0.23%.

#### Cell 47 · markdown

> Probability-weighted PD per loan.

#### Cell 48 · code

```python
# Probability-weighted PD per loan
scenario_pd["weight"] = scenario_pd["scenario"].map(WEIGHTS)
weighted_parts = scenario_pd[["pd_12m", "lifetime_pd", "lifetime_pd_uncapped"]].mul(scenario_pd["weight"], axis=0)
weighted_parts["loan_id"] = scenario_pd["loan_id"]
weighted_pd = weighted_parts.groupby("loan_id").sum().reset_index()
overlay = weighted_pd["lifetime_pd_uncapped"].mean() - weighted_pd["lifetime_pd"].mean()

print(f"Probability-weighted lifetime PD (model): {weighted_pd['lifetime_pd'].mean():.4%}; overlay from extrapolation: {overlay:+.4%} points")
weighted_pd.describe().round(5)
```

<details><summary>Output on the full data</summary>

```text
Probability-weighted lifetime PD (model): 8.9374%; overlay from extrapolation: +4.3542% points

             pd_12m   lifetime_pd  lifetime_pd_uncapped
count  339072.00000  339072.00000          339072.00000
mean        0.00331       0.08937               0.13292
std         0.01937       0.02652               0.03693
min         0.00008       0.00005               0.00015
25%         0.00072       0.08890               0.13081
50%         0.00097       0.09415               0.13606
75%         0.00160       0.09636               0.13827
max         0.60847       0.47083               0.57947
```
</details>

**Explained.** Weighted per loan: $\bar p = \sum_s w_s\,p_s$. Model lifetime PD **8.94%**, uncapped 13.29%: the overlay is +4.35 percentage points.
Median 9.4%: the lifetime PD is driven more by the remaining term and the production chain than by individual risk.

#### Cell 49 · markdown

> Chart: average 12-month and lifetime PD of the live book under each scenario, and probability-weighted.

#### Cell 50 · code

```python
# Chart: average 12-month and lifetime PD of the live book under each scenario, and probability-weighted
summary = scenario_pd.groupby("scenario")[["pd_12m", "lifetime_pd"]].mean().reindex(list(SCENARIOS))
summary.loc["weighted"] = weighted_pd[["pd_12m", "lifetime_pd"]].mean()
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
bar_colors = [scenario_colors["base"], scenario_colors["upside"], scenario_colors["downside"], COLORS[0]]
for ax, column, label in zip(axes, ["pd_12m", "lifetime_pd"], ["12-month PD (%)", "Lifetime PD (%)"]):
    ax.bar(summary.index, summary[column] * 100, color=bar_colors)
    ax.set_ylabel(f"Live-book average {label}")
    ax.set_xlabel("Scenario")
downside_uplift = summary.loc["downside", "lifetime_pd"] / summary.loc["base", "lifetime_pd"] - 1
fig.suptitle(f"The downside raises the average lifetime PD by {downside_uplift:.0%} over base", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "scenario_pd.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Bars per scenario plus the weighted value. The downside raises the average (capped) lifetime PD by only about 9% over base: the cap
at work.

#### Cell 51 · markdown

> **When is an overlay needed?** Written down before the numbers:
> 1. a sensitivity coefficient has the wrong sign or cannot be estimated (set to 0 above),
> 2. a scenario pushes unemployment or house prices outside the range the sensitivity was fitted on (the uncapped part above),
> 3. a policy breaks the link between the economy and defaults, as forbearance did in 2020.
> Each overlay is sized, explained and reviewed in validation (5.04 and 5.08).

**Explained.** **Overlay triggers written down before the numbers.** This is good governance: it stops overlays being invented after the fact to
reach a desired number.

#### Cell 52 · code

```python
# Overlay register: which triggers fire in this run
overlay_register = pd.DataFrame([
    ["coefficient unusable (wrong sign)", len(unusable) > 0, ", ".join(unusable) if unusable else "none"],
    ["scenario outside fitted range", bool(yearly["outside_fitted_range"].any()),
     f"weighted lifetime PD {overlay:+.4%} points from extrapolation"],
    ["policy breaks the macro link", True, "COVID forbearance 2020-21: left out of the fit; see section 4"],
], columns=["trigger", "fires", "detail"])
overlay_register.to_csv(OUTPUT_FOLDER / "overlay_register.csv", index=False)
overlay_register
```

<details><summary>Output on the full data</summary>

```text
trigger  fires  \
0  coefficient unusable (wrong sign)  False   
1      scenario outside fitted range   True   
2       policy breaks the macro link   True   

                                              detail  
0                                               none  
1  weighted lifetime PD +4.3542% points from extr...  
2  COVID forbearance 2020-21: left out of the fit...
```
</details>

**Explained.** Two triggers fire: scenarios outside the fitted range (+4.35 pp of lifetime PD) and the policy break of 2020–21.

#### Cell 53 · markdown

> ## 8. Checks

#### Cell 54 · code

```python
# Check 1: weights add up to 1 and every scenario has a full path and three yearly multipliers
weight_total = sum(WEIGHTS.values())
paths_complete = paths.groupby("scenario")["month"].count().eq(PATH_MONTHS + 1).all()
years_complete = yearly.groupby("scenario")["year"].count().eq(3).all()

print(f"Weights add up to {weight_total}; paths complete: {paths_complete}; yearly multipliers complete: {years_complete}")
passed = abs(weight_total - 1) < 1e-12 and paths_complete and years_complete
check_results.append(["scenario set complete", "weights = 1, paths and years complete", f"{weight_total}, {paths_complete}, {years_complete}", passed])
assert passed, "The scenario set is incomplete"
```

<details><summary>Output on the full data</summary>

```text
Weights add up to 1.0; paths complete: True; yearly multipliers complete: True
```
</details>

**Explained.** Weights sum to 1; every scenario has 37 path months and 3 yearly multipliers.

#### Cell 55 · markdown

> Check 2: paths end at the long-run unemployment level, and the downside is the worst scenario.

#### Cell 56 · code

```python
# Check 2: paths end at the long-run unemployment level, and the downside is the worst scenario
end_levels = paths[paths["month"] == PATH_MONTHS].set_index("scenario")["unemployment"]
reverted = bool((end_levels - long_run_unemployment).abs().max() < 1e-9)
worst = summary.drop(index="weighted")["lifetime_pd"].idxmax()

print(f"All paths end at {long_run_unemployment:.2f}%: {reverted}; scenario with the highest lifetime PD: {worst}")
passed = reverted and (worst == "downside" or len(unusable) == 2)
check_results.append(["reversion and ordering", "reverted, downside worst", f"{reverted}, {worst}", passed])
assert passed, "Scenarios do not revert, or the downside is not the worst"
```

<details><summary>Output on the full data</summary>

```text
All paths end at 4.10%: True; scenario with the highest lifetime PD: downside
```
</details>

**Explained.** Every path ends at the long-run 4.1%; the downside gives the highest lifetime PD.

#### Cell 57 · markdown

> Check 3: every live loan has a PD in (0, 1) under every scenario.

#### Cell 58 · code

```python
# Check 3: every live loan has a PD in (0, 1) under every scenario
expected_rows = len(live_12m) * len(SCENARIOS)
invalid = int(((scenario_pd["pd_12m"] <= 0) | (scenario_pd["pd_12m"] >= 1) | scenario_pd["pd_12m"].isna()).sum())

print(f"Rows: expected {expected_rows:,}, got {len(scenario_pd):,}; invalid 12-month PDs: {invalid}")
passed = len(scenario_pd) == expected_rows and invalid == 0
check_results.append(["live scenario PDs", expected_rows, len(scenario_pd), passed])
assert passed, "Live scenario PDs are missing or invalid"
```

<details><summary>Output on the full data</summary>

```text
Rows: expected 1,017,216, got 1,017,216; invalid 12-month PDs: 0
```
</details>

**Explained.** 339,072 loans × 3 scenarios = 1,017,216 rows, all with valid 12-month PDs.

#### Cell 59 · markdown

> ## 9. Save

#### Cell 60 · code

```python
# Save the result tables to a fresh database
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
out = duckdb.connect(str(TMP_DB_FILE))
sensitivity_rows = sensitivity_table.reset_index().rename(columns={"index": "term"})
weights_table = pd.DataFrame({"scenario": list(WEIGHTS), "weight": list(WEIGHTS.values())})
for name, table in [("macro_monthly", macro), ("quarterly_fit_data", quarters), ("sensitivity", sensitivity_rows),
                    ("scenario_paths", paths), ("scenario_multipliers", yearly), ("scenario_month_multipliers", month_multipliers),
                    ("scenario_weights", weights_table),
                    ("live_scenario_pd", scenario_pd), ("live_weighted_pd", weighted_pd), ("overlay_register", overlay_register)]:
    out.register("frame", table)
    out.execute(f"CREATE TABLE {name} AS SELECT * FROM frame").fetchall()
    out.unregister("frame")
out.execute(f"CREATE TABLE run_info AS SELECT DATE '{T:%Y-%m-%d}' AS t_month").fetchall()
sorted(out.sql("SELECT table_name FROM duckdb_tables()").df()["table_name"])
```

<details><summary>Output on the full data</summary>

```text
['live_scenario_pd',
 'live_weighted_pd',
 'macro_monthly',
 'overlay_register',
 'quarterly_fit_data',
 'run_info',
 'scenario_month_multipliers',
 'scenario_multipliers',
 'scenario_paths',
 'scenario_weights',
 'sensitivity']
```
</details>

**Explained.** Results go to a fresh database through `register` / `CREATE TABLE AS` / `unregister` for each DataFrame.

#### Cell 61 · markdown

> All check results in one table.

#### Cell 62 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 3 of 3

                    check                               expected  \
0   scenario set complete  weights = 1, paths and years complete   
1  reversion and ordering               reverted, downside worst   
2       live scenario PDs                                1017216   

            actual  passed  
0  1.0, True, True    True  
1   True, downside    True  
2          1017216    True
```
</details>

**Explained.** 3 of 3 checks passed.

#### Cell 63 · markdown

> Close the databases and give the new one its final name (a failed check above stops the notebook before this cell).

#### Cell 64 · code

```python
# Close the databases and give the new one its final name (a failed check above stops the notebook before this cell)
out.close()
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\scenarios.duckdb
Run time: 0.3 minutes
```
</details>

## What to take away

- The macro layer models the *residual* of the PD model (the log-odds gap), so it adds the economy without double counting the
  borrowers.
- Unemployment is a strong driver (odds × 2.4 per point); house prices weaker (× 0.56 per +10%). Both estimated on 19 quarters of a
  calm economy.
- Every scenario lies outside the fitted range. Capped, the downside barely moves PD (1.03×); uncapped, it multiplies year-1 odds by
  7. The difference, +4.35 pp of weighted lifetime PD, becomes the post-model adjustment in 4.02.
- The 2020 relief quarters show what a mechanical model gets wrong: 31k expected defaults, 5k actual.


---

# 3.05 LGD

*Notebook:* `notebooks/3_model_development/05_lgd.ipynb` · 67 cells

**What this notebook is for.** LGD answers: *if this loan defaults, what share of the balance will we lose?* For prime US mortgages the
honest answer is "usually nothing". Most defaulted borrowers cure or sell the house and pay off. Only a minority go through
foreclosure or a short sale, and even then the house covers most of the balance. A collections or recoveries team thinks of it in two
steps, and so does this model:

$$\text{LGD}_{\text{band}} = P(\text{loss event} \mid \text{default})_{\text{band}} \times \text{LGL}_{\text{band}}$$

- **P(loss event | default)**: the chance a default ends in liquidation (foreclosure sale, short sale, REO, note sale) rather than a
  cure or payoff.
- **LGL (loss given liquidation)**: when it does, the discounted loss as a share of the balance at default.

Both depend on **equity**, measured by the loan-to-value at default. Three bands are used: ≤ 80%, 81–100%, and > 100% (negative
equity).

**Three traps the model avoids** (from an earlier review): a flat P(loss) for every band, dropping episodes that are still open
(right-censoring bias), and averaging LGL per loan instead of weighting it by balance.

**Full-data headline results.**
- 10,425 default episodes: 5,891 cured, 1,320 paid off, 528 loss events, 149 other exits, 2,537 still open.
- 478 loss events have a disclosed loss: mean EAD $184k, mean loss $27k, median 19 months from default to disposition.
- Competing-risks P(loss | default): **6.6% / 16.0% / 37.3%** across the LTV bands. EAD-weighted LGL: 19.3% / 14.4% / 36.5%.
- **LGD: 1.3% / 2.3% / 13.6%.**
- On 335 later dispositions (2023–2026) the model predicted **0.84×** the realised loss, so it under-predicts by 16%.
- All 6 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 3.05 LGD
>
> **Question:** how much is lost when a loan defaults?
>
> A default is not a loss yet. A defaulted mortgage can **cure** (the borrower catches up), be **paid off** (often by selling the house),
> or go through a **loss event**: a short sale, a foreclosure sale, a sale of the property after the lender takes it (REO), or a note sale.
> Only the last group produces a loss, and even then the house usually covers most of the balance.
>
> $$\text{LGD} = P(\text{loss event} \mid \text{default}) \times \text{LGL}, \qquad
> \text{LGL} = \frac{\text{loss}}{\text{EAD at default}}$$
>
> where **LGL** (loss given liquidation) is the share of the balance lost when the loan does go to a loss event.
>
> This notebook:
> 1. follows every default episode to its outcome (cured, paid off, loss event, still open) to get the **cure share**,
> 2. measures LGL on loss events with a disclosed loss, undiscounted and **discounted** back to the default date,
> 3. shows loss by **LTV at default** and how long recoveries take,
> 4. builds a simple LGD by LTV band, tests it on later dispositions, and saves it for ECL.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd
from statsmodels.stats.proportion import proportion_confint

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths and LGD choices
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

SOURCE_DB = PROJECT / "data/db/eda.duckdb"
DB_FILE = PROJECT / "data/db/lgd.duckdb"
TMP_DB_FILE = PROJECT / "data/db/lgd.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/lgd"

LOSS_CODES = "('02', '03', '09', '15')"  # third-party sale, short sale or charge-off, REO disposition, note sale
LTV_EDGES = [80, 100]                    # LTV-at-default bands: up to 80%, 81-100%, above 100% (negative equity)
BOOTSTRAP_DRAWS, BOOTSTRAP_SEED = 1000, 42  # resamples for the interval of the EAD-weighted LGL

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** - `LOSS_CODES`: Freddie zero-balance codes that mean a liquidation with a loss: 02 third-party sale, 03 short sale or charge-off,
  09 REO disposition, 15 note sale.
- `LTV_EDGES = [80, 100]`: the band edges. 80% is the conventional "no mortgage insurance needed" line; 100% is negative equity.
- 1,000 bootstrap draws for the LGL interval (the sample is small, so the bootstrap is cheap).

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database and attach eda read-only as "source"
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{SOURCE_DB}' AS source (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM source.run_info").fetchall()[0][0])
lgd_train_end = pd.Timestamp(con.sql("SELECT end_month FROM source.windows WHERE model = 'lgd' AND role = 'train'").fetchall()[0][0])
lgd_test_end = pd.Timestamp(con.sql("SELECT end_month FROM source.windows WHERE model = 'lgd' AND role = 'test'").fetchall()[0][0])
print(f"T = {T:%Y-%m}; LGD training dispositions up to {lgd_train_end:%Y-%m}; test up to {lgd_test_end:%Y-%m}")
con.sql("SELECT * FROM source.windows WHERE model = 'lgd'").df()
```

<details><summary>Output on the full data</summary>

```text
T = 2026-06; LGD training dispositions up to 2022-12; test up to 2026-03

  model      role start_month  end_month  \
0   lgd     train  2016-01-01 2022-12-01   
1   lgd      test  2023-01-01 2026-03-01   
2   lgd  excluded  2026-04-01 2026-06-01   

                                                rule  
0  loss event with disclosed loss, by disposition...  
1  loss event with disclosed loss, by disposition...  
2              last 3 months: loss not yet disclosed
```
</details>

**Explained.** LGD windows from 1.01 are by **disposition month**: train up to December 2022, test January 2023–March 2026. The last 3 months are
excluded because Freddie publishes the loss with a lag.

#### Cell 9 · markdown

> ## 2. What happens after a default?
>
> Each default episode (from 1.01) ends in one of five ways:
>
> | Outcome | Rule | Loss? |
> | --- | --- | --- |
> | cured | three clean months in a row (the episode's cure month) | no |
> | paid off | the loan left with zero-balance code `01` before curing | no |
> | loss event | the loan left with code `02`, `03`, `09` or `15` | yes |
> | other exit | any other code (`16` reperforming-loan sale, `96` repurchase) | not measured |
> | still open | none of these by T | not yet known |
>
> First: how and when each loan left the data.

**Explained.** The five possible ends of a default episode. "Other exit" (code 16, reperforming-loan sale; 96, repurchase) means the loan left
Freddie's book without a measured loss. Its outcome is unknown, so it is treated as censored, not as "no loss".

#### Cell 10 · code

```python
# Exit month and exit code of every loan that left the data
con.sql('''
    CREATE TEMP TABLE loan_exits AS
    SELECT loan_id, period_month AS exit_month, zero_balance_code AS exit_code,
           strptime(zero_balance_date, '%Y%m')::DATE AS disposition_month,
           actual_loss, zero_balance_removal_upb
    FROM source.loan_months
    WHERE zero_balance_code IS NOT NULL
''')
con.sql("SELECT exit_code, count(*) AS loans, count(actual_loss) AS with_loss_disclosed FROM loan_exits GROUP BY 1 ORDER BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
exit_code   loans  with_loss_disclosed
0        01  230974                    0
1        02     191                  172
2        03      35                   32
3        09     197                  171
4        15     105                  103
5        16     315                    0
6        96    1469                    0
```
</details>

**Explained.** `strptime(zero_balance_date, '%Y%m')` parses Freddie's YYYYMM text into a date. 230,974 prepaid loans; 528 loss-code exits, 478 of
which disclose the loss; 1,469 repurchases.

#### Cell 11 · markdown

> Outcome of each default episode.

#### Cell 12 · code

```python
# Outcome of each default episode
con.sql(f'''
    CREATE TEMP TABLE episode_outcomes AS
    SELECT e.loan_id, e.episode_no, e.default_month, e.cure_month, x.exit_month, x.exit_code,
           CASE WHEN e.cure_month IS NOT NULL THEN 'cured'
                WHEN x.exit_code = '01' THEN 'paid off'
                WHEN x.exit_code IN {LOSS_CODES} THEN 'loss event'
                WHEN x.exit_code IS NOT NULL THEN 'other exit'
                ELSE 'still open' END AS outcome
    FROM source.default_episodes AS e
    LEFT JOIN loan_exits AS x ON x.loan_id = e.loan_id AND x.exit_month >= e.default_month
''')
con.sql("SELECT outcome, count(*) AS episodes FROM episode_outcomes GROUP BY 1 ORDER BY 2 DESC").df()
```

<details><summary>Output on the full data</summary>

```text
outcome  episodes
0       cured      5891
1  still open      2537
2    paid off      1320
3  loss event       528
4  other exit       149
```
</details>

**Explained.** The episode is joined to the loan's exit (if any) on or after the default month, and a `CASE` in priority order assigns the outcome:
a cure wins over anything else, then payoff, loss, other exit, and otherwise still open. Cures dominate: 5,891 of 10,425 episodes.

#### Cell 13 · markdown

> ### Cure share
>
> Of the episodes that have **resolved** (any outcome except still open), what share ended without a loss?
> Episodes still open are left out, because their outcome is not known yet; recent years have more of them.

**Explained.** **Why the open episodes matter.** Recent defaults have not had time to resolve, and they resolve in a biased way: cures happen in
months, foreclosures take years. Counting only resolved episodes over-represents cures and under-states P(loss).

#### Cell 14 · code

```python
# Outcome shares by year of default
outcome_by_year = con.sql('''
    SELECT year(default_month) AS default_year, outcome, count(*) AS episodes
    FROM episode_outcomes
    GROUP BY ALL
    ORDER BY ALL
''').df()
outcome_table = outcome_by_year.pivot_table(index="default_year", columns="outcome", values="episodes", fill_value=0)
outcome_table
```

<details><summary>Output on the full data</summary>

```text
outcome        cured  loss event  other exit  paid off  still open
default_year                                                      
2016             6.0         4.0         0.0       8.0         0.0
2017            79.0        18.0         3.0      31.0         0.0
2018           170.0        42.0         7.0      51.0         3.0
2019           290.0        67.0         8.0     107.0         4.0
2020           411.0        45.0         7.0     134.0         2.0
2021           628.0        42.0         5.0     124.0        11.0
2022           797.0        70.0        31.0     150.0        36.0
2023          1099.0        95.0        31.0     203.0       120.0
2024          1291.0       100.0        35.0     248.0       325.0
2025          1031.0        44.0        21.0     224.0       957.0
2026            89.0         1.0         1.0      40.0      1079.0
```
</details>

**Explained.** `pivot_table(..., fill_value=0)` turns long counts into a year × outcome grid. 2025–2026 defaults are mostly still open.

#### Cell 15 · markdown

> Chart: outcome of default episodes by year of default (100% stacked).

#### Cell 16 · code

```python
# Chart: outcome of default episodes by year of default (100% stacked)
outcome_colors = {"cured": COLORS[2], "paid off": COLORS[0], "loss event": COLORS[7], "other exit": "#c2c2c2", "still open": "#e7e7e7"}
shares = outcome_table.div(outcome_table.sum(axis=1), axis=0) * 100
fig, ax = plt.subplots(figsize=(10, 5))
bottom = pd.Series(0.0, index=shares.index)
for outcome in [o for o in outcome_colors if o in shares.columns]:
    ax.bar(shares.index.astype(str), shares[outcome], bottom=bottom, color=outcome_colors[outcome], label=outcome)
    bottom = bottom + shares[outcome]
resolved = outcome_table.drop(columns=[c for c in ["still open"] if c in outcome_table.columns]).sum().sum()
no_loss = outcome_table[[c for c in ["cured", "paid off"] if c in outcome_table.columns]].sum().sum()
ax.set_title(f"{no_loss / resolved:.0%} of resolved defaults ended without a loss (cured or paid off)")
ax.set_xlabel("Year of default")
ax.set_ylabel("Default episodes (%)")
ax.legend(loc="upper left", bbox_to_anchor=(1.01, 1))
fig.savefig(OUTPUT_FOLDER / "default_outcomes.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** A 100% stacked bar by default year, built by drawing one outcome at a time on top of `bottom`. Of the resolved episodes, **about 86%
ended without a loss** (cured or paid off).

#### Cell 17 · markdown

> **Takeaway:** most mortgage defaults never become losses, so an LGD that ignores cures would overstate losses many times over.
> The latest years show more open episodes, not more losses: their outcomes are still pending.

**Explained.** This is why mortgage LGDs are so low compared with unsecured lending. It is also why using LGL as the LGD would overstate losses
about tenfold.

#### Cell 18 · markdown

> ## 3. Loss given liquidation
>
> For each loss event with a disclosed loss we need:
> - **EAD at default:** the balance in the default month of the loan's last episode before disposition; when the default month is the
>   disposition month itself, Freddie reports a zero balance, so we use the balance removed at disposition instead,
> - **loss:** Freddie's *Actual Loss*: the balance removed, plus delinquent interest and expenses, minus sale proceeds and MI and other recoveries
>   (positive = loss, negative = gain),
> - **months to disposition:** from the default month to the property's disposition date (Freddie's zero-balance effective date),
> - **LTV at default:** Freddie's estimated current LTV in the default month, or the original LTV where the estimate is not published (before April 2017).

**Explained.** How each piece of the loss is defined, with the Freddie fields behind it. Two details matter:
- When a loan defaults and is disposed of in the same month, Freddie reports a zero current balance, so the balance removed at
  disposition stands in for EAD.
- *Actual Loss* is Freddie's all-in figure: unpaid balance plus delinquent interest plus expenses (legal, maintenance, taxes),
  minus sale proceeds, mortgage insurance and other recoveries.

#### Cell 19 · code

```python
# Loss events with a disclosed loss, matched to the last default episode before disposition
con.sql(f'''
    CREATE TEMP TABLE loss_events AS
    SELECT x.loan_id, x.exit_code, x.disposition_month, x.actual_loss, x.zero_balance_removal_upb,
           max(e.default_month) AS default_month
    FROM loan_exits AS x
    JOIN source.default_episodes AS e ON e.loan_id = x.loan_id AND e.default_month <= x.exit_month
    WHERE x.exit_code IN {LOSS_CODES} AND x.actual_loss IS NOT NULL
    GROUP BY ALL
''')
con.sql("SELECT exit_code, count(*) AS loss_events, round(sum(actual_loss)) AS total_loss_usd FROM loss_events GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
exit_code  loss_events  total_loss_usd
0        02          172       1854894.0
1        09          171       7245257.0
2        03           32        951269.0
3        15          103       2891674.0
```
</details>

**Explained.** `max(e.default_month)` over episodes up to the exit picks the **last** default before disposition (a loan can default, cure and
default again). 478 loss events, $12.9m of losses in total.

#### Cell 20 · markdown

> Balance, rate and LTV in the default month.

#### Cell 21 · code

```python
# Balance, rate and LTV in the default month
con.sql('''
    CREATE TEMP TABLE lgl_rows AS
    SELECT x.*, CASE WHEN m.current_upb > 0 THEN m.current_upb ELSE x.zero_balance_removal_upb END AS ead,
           m.current_interest_rate AS contract_rate,
           coalesce(nullif(m.estimated_ltv, 999), l.orig_ltv) AS ltv_at_default,
           m.estimated_ltv IS NULL OR m.estimated_ltv = 999  AS ltv_is_original,
           date_diff('month', x.default_month, x.disposition_month) AS months_to_disposition
    FROM loss_events AS x
    JOIN source.loan_months AS m ON m.loan_id = x.loan_id AND m.period_month = x.default_month
    JOIN source.loans AS l ON l.loan_id = x.loan_id
''')
lgl = con.sql("SELECT * FROM lgl_rows").df()
lgl[["ead", "actual_loss", "contract_rate", "ltv_at_default", "months_to_disposition"]].describe().round(1)
```

<details><summary>Output on the full data</summary>

```text
ead  actual_loss  contract_rate  ltv_at_default  \
count     478.0        478.0          478.0           478.0   
mean   184448.3      27077.6            4.5            70.2   
std    125902.9      37448.7            1.0            20.5   
min      1200.8     -59202.2            2.5             1.0   
25%     91020.8       4446.3            3.8            56.0   
50%    150103.9      14678.3            4.4            71.0   
75%    240702.4      38624.5            5.0            85.8   
max    721951.3     364705.0            7.5           139.0   

       months_to_disposition  
count                  478.0  
mean                    21.5  
std                     14.5  
min                      0.0  
25%                     11.2  
50%                     19.0  
75%                     29.8  
max                     87.0
```
</details>

**Explained.** EAD, contract rate, LTV at default (Freddie's estimated current LTV, falling back to origination LTV where it is not published) and
months to disposition. Mean LTV at default 70%. Losses range from a $59k *gain* (the house sold for more than everything owed) to a
$365k loss.

#### Cell 22 · markdown

> ### Discounting
>
> A dollar recovered two years after default is worth less than a dollar at default. IFRS 9 asks for recoveries discounted at the
> **effective interest rate**; for a fixed-rate mortgage that is close to the contract rate. Treating all cash flows as arriving at disposition:
>
> $$\text{LGL}_{\text{undiscounted}} = \frac{\text{loss}}{\text{EAD}}, \qquad
> \text{LGL}_{\text{discounted}} = 1 - \frac{1 - \text{LGL}_{\text{undiscounted}}}{(1 + r/1200)^{t}}$$
>
> with $r$ the contract rate in % a year and $t$ the months from default to disposition. When something is recovered (LGL below 100%) discounting raises LGL.
> When costs exceed the balance (LGL above 100%: interest and expenses with almost no sale proceeds) all the cash is outgoing,
> so discounting lowers it slightly.

**Explained.** **Discounting derivation.** Write the recovery rate as $R = 1 - \text{LGL}_u$. If all recoveries arrive at disposition, $t$ months
after default, their value at default is $R / (1 + r/1200)^t$. So the discounted LGL is $1 - R/(1+r/1200)^t$.

IFRS 9 (B5.5.44) requires discounting at the effective interest rate. For a fixed-rate mortgage bought at par, that is close to the
contract rate. When LGL > 100% (costs exceed proceeds), $R$ is negative: discounting shrinks an outflow, so LGL falls slightly.

#### Cell 23 · code

```python
# Undiscounted and discounted LGL, and the LTV band at default
lgl["lgl_undiscounted"] = lgl["actual_loss"] / lgl["ead"]
discount_factor = (1 + lgl["contract_rate"] / 1200) ** lgl["months_to_disposition"].clip(lower=0)
lgl["lgl_discounted"] = 1 - (1 - lgl["lgl_undiscounted"]) / discount_factor
lgl["ltv_band"] = pd.cut(lgl["ltv_at_default"], [-1] + LTV_EDGES + [10_000], labels=["1: <=80", "2: 81-100", "3: >100"]).astype(str)
lgl["role"] = np.where(lgl["disposition_month"] <= lgd_train_end, "train",
                       np.where(lgl["disposition_month"] <= lgd_test_end, "test", "excluded"))
lgl[["loan_id", "role", "ead", "actual_loss", "months_to_disposition", "lgl_undiscounted", "lgl_discounted", "ltv_band"]].head()
```

<details><summary>Output on the full data</summary>

```text
loan_id   role        ead  actual_loss  months_to_disposition  \
0  F16Q20002331   test   29948.98     17533.72                      8   
1  F16Q20012379  train  107759.43      9174.70                     29   
2  F16Q20039054  train  120739.29     57251.32                     34   
3  F16Q20045795  train  157710.58        63.97                     22   
4  F16Q20057010  train  145000.00     46560.45                     32   

   lgl_undiscounted  lgl_discounted   ltv_band  
0          0.585453        0.595000  2: 81-100  
1          0.085141        0.169103    1: <=80  
2          0.474173        0.538638  2: 81-100  
3          0.000406        0.068848  2: 81-100  
4          0.321107        0.403710    1: <=80
```
</details>

**Explained.** `pd.cut` with edges [−1, 80, 100, 10000] makes the three bands. Example rows: a loss of $64 on $158k undiscounted becomes 6.9% once
22 months of lost interest are counted. Discounting matters most for small, slow recoveries.

#### Cell 24 · markdown

> The **role** follows the LGD windows from 1.01: dispositions up to December 2022 train the model, January 2023 to T - 3 months test it,
> and the last 3 months are excluded because Freddie leaves their loss blank.

**Explained.** Roles follow the disposition month, matching 1.01's windows.

#### Cell 25 · code

```python
# Chart: LGL by LTV at default (each dot is one loss event), with the band means
fig, ax = plt.subplots()
ax.scatter(lgl["ltv_at_default"], lgl["lgl_discounted"] * 100, s=14, alpha=0.6, color=COLORS[0], label="loss event (discounted LGL)")
band_means = lgl.groupby("ltv_band")["lgl_discounted"].mean()
band_mid = {"1: <=80": 65, "2: 81-100": 90, "3: >100": 115}
for band, value in band_means.items():
    ax.plot(band_mid[band], value * 100, "D", color=COLORS[1], markersize=9)
for edge in LTV_EDGES:
    ax.axvline(edge, color="#c2c2c2", linestyle=":")
ax.set_xlabel("LTV at default (%)")
ax.set_ylabel("Loss given liquidation, discounted (% of EAD)")
ax.set_title("The less equity at default, the larger the loss (diamonds = band means)")
fig.savefig(OUTPUT_FOLDER / "loss_by_ltv_at_default.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Scatter of LGL against LTV at default, with band means as diamonds. Losses are widely spread at any LTV: house condition, local
market and foreclosure costs vary.

#### Cell 26 · markdown

> **Takeaway:** equity is the borrower's cushion and the lender's collateral; loans that default under water lose most.

**Explained.** **Equity is the borrower's cushion and the lender's collateral.** At 60% LTV, a forced sale at a 25% discount still covers the
balance. At 110% it cannot.

#### Cell 27 · code

```python
# Chart: how long recoveries take (months from default to disposition)
fig, ax = plt.subplots()
ax.hist(lgl["months_to_disposition"], bins=range(0, int(lgl["months_to_disposition"].max()) + 4, 3), color=COLORS[0])
median_months = lgl["months_to_disposition"].median()
ax.axvline(median_months, color=COLORS[7], linestyle="--")
ax.set_xlabel("Months from default to disposition")
ax.set_ylabel("Loss events (count)")
ax.set_title(f"Half of loss events take more than {median_months:.0f} months to resolve")
fig.savefig(OUTPUT_FOLDER / "recovery_timing.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Histogram in 3-month bins. The median is 19 months from default to disposition, with a long tail (judicial-foreclosure states can
take years).

#### Cell 28 · markdown

> Chart: discounted vs undiscounted LGL per LTV band.

#### Cell 29 · code

```python
# Chart: discounted vs undiscounted LGL per LTV band
band_view = lgl.groupby("ltv_band")[["lgl_undiscounted", "lgl_discounted"]].mean() * 100
positions = np.arange(len(band_view))
fig, ax = plt.subplots(figsize=(8, 4.5))
ax.bar(positions - 0.2, band_view["lgl_undiscounted"], width=0.4, color="#c2c2c2", label="undiscounted")
ax.bar(positions + 0.2, band_view["lgl_discounted"], width=0.4, color=COLORS[0], label="discounted at the contract rate")
ax.set_xticks(positions, band_view.index)
ax.set_xlabel("LTV at default")
ax.set_ylabel("Mean loss given liquidation (% of EAD)")
uplift = (lgl["lgl_discounted"].mean() - lgl["lgl_undiscounted"].mean()) * 100
ax.set_title(f"Discounting adds {uplift:.1f} percentage points to the average LGL")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "discounted_vs_undiscounted.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Discounting adds several percentage points to the average LGL. That is significant when the base LGL is only around 20%.

#### Cell 30 · markdown

> ## 4. The LGD model and its test
>
> The model stays simple and readable, because the data is thin, but it avoids three traps found in review:
>
> - **P(loss event | default) per LTV band.** Equity decides whether a defaulted borrower can sell or refinance before foreclosure, so
>   the chance that a default ends in a loss rises with LTV; one flat value for all bands would under-reserve the high-LTV loans.
> - **Open episodes are not dropped.** A default that is still open at the end of training has not resolved *yet*; foreclosures take
>   longer than cures, so dropping open episodes keeps the quick cures and loses the slow losses (right-censoring bias). Instead,
>   each episode is followed month by month since default and the three outcomes are treated as **competing risks** (Aalen-Johansen).
>   With $n_t$ episodes still open at the start of month $t$, $d_t^{k}$ of them ending in outcome $k$ that month, and $S(t)$ the share
>   still open after month $t$:
>
> $$S(t) = \prod_{s \le t}\Big(1 - \frac{\sum_k d_s^{k}}{n_s}\Big), \qquad
> F_{k}(t) = \sum_{s \le t} S(s-1)\,\frac{d_s^{k}}{n_s}, \qquad
> P(\text{loss} \mid \text{default}) = \frac{F_{\text{loss}}(t_{\max})}{1 - S(t_{\max})}$$
>
>   $F_k$ is the cumulative share ending in outcome $k$ (cure, payoff, loss). The ratio assumes the episodes still open at the
>   longest follow-up resolve in the same proportions as those already resolved; the open share is printed so the reader can judge it.
>   Training uses defaults up to the end of the LGD training window, followed only up to that date, so nothing from the test period leaks in.
> - **LGL per LTV band is EAD-weighted:** total discounted loss divided by total EAD in the band. ECL multiplies LGD by each loan's
>   balance, so large balances must count more than small ones; the simple mean of loan-level LGLs would not reproduce dollar losses.
>   The 95% interval comes from 1,000 bootstrap resamples of the band's loss events.
>
> **LGD** for a band = P(loss event | default) of the band × LGL of the band.

**Explained.** **Competing risks (Aalen–Johansen), unpacked.** Think of a life table. Each month after default, some open episodes cure, some pay
off, some end in loss and some are censored (still open at the end of training, or an other exit).
- $S(t)$ is the Kaplan–Meier "still open" curve.
- The cumulative incidence of outcome $k$ adds, month by month, the probability of still being open just before that month times
  that month's hazard of outcome $k$.

Unlike "resolved only", censored episodes contribute to the risk set for as long as they were observed, so slow outcomes are not lost.

The final ratio $F_{\text{loss}} / (1 - S)$ redistributes the small remaining open share (2–6%) in the same proportions as the
resolved outcomes.

#### Cell 31 · code

```python
# Each training episode: LTV band at default, months to its outcome, and the outcome (censored at the end of training)
train_episodes = con.sql(f'''
    SELECT o.loan_id, o.episode_no,
           CASE WHEN coalesce(nullif(m.estimated_ltv, 999), l.orig_ltv) <= {LTV_EDGES[0]} THEN '1: <=80'
                WHEN coalesce(nullif(m.estimated_ltv, 999), l.orig_ltv) <= {LTV_EDGES[1]} THEN '2: 81-100'
                ELSE '3: >100' END AS ltv_band,
           CASE WHEN o.outcome IN ('cured', 'paid off', 'loss event')
                 AND coalesce(o.cure_month, o.exit_month) <= DATE '{lgd_train_end:%Y-%m-%d}' THEN o.outcome
                ELSE 'open' END AS event,   -- other exits (sold as reperforming, defect) are censored at their exit
           date_diff('month', o.default_month,
                     least(coalesce(o.cure_month, o.exit_month, DATE '{lgd_train_end:%Y-%m-%d}'), DATE '{lgd_train_end:%Y-%m-%d}')) AS months
    FROM episode_outcomes AS o
    JOIN source.loan_months AS m ON m.loan_id = o.loan_id AND m.period_month = o.default_month
    JOIN source.loans AS l ON l.loan_id = o.loan_id
    WHERE o.default_month <= DATE '{lgd_train_end:%Y-%m-%d}'
''').df()
pd.crosstab(train_episodes["ltv_band"], train_episodes["event"], margins=True)
```

<details><summary>Output on the full data</summary>

```text
event      cured  loss event  open  paid off   All
ltv_band                                          
1: <=80     1496          78   789       393  2756
2: 81-100    282          67   161        93   603
3: >100       12           8    10         2    32
All         1790         153   960       488  3391
```
</details>

**Explained.** For each training episode: LTV band at default, the event (only if it happened by the training end, otherwise `open` = censored) and
the months to it. 3,391 training episodes, 960 censored.

#### Cell 32 · markdown

> Aalen-Johansen step 1: per band and month since default, how many were open and how many ended in each outcome.

#### Cell 33 · code

```python
# Aalen-Johansen step 1: per band and month since default, how many were open and how many ended in each outcome
counts = pd.crosstab([train_episodes["ltv_band"], train_episodes["months"]], train_episodes["event"])
counts = counts.reindex(columns=["cured", "paid off", "loss event", "open"], fill_value=0)
counts["leaving"] = counts.sum(axis=1)                                   # resolved or censored this month
band_total = counts.groupby(level="ltv_band")["leaving"].transform("sum")
counts["at_risk"] = band_total - counts.groupby(level="ltv_band")["leaving"].cumsum() + counts["leaving"]
counts["resolved"] = counts["cured"] + counts["paid off"] + counts["loss event"]
counts["still_open_after"] = (1 - counts["resolved"] / counts["at_risk"]).groupby(level="ltv_band").cumprod()
counts["still_open_before"] = counts.groupby(level="ltv_band")["still_open_after"].shift(1, fill_value=1.0)
counts.head()
```

<details><summary>Output on the full data</summary>

```text
event            cured  paid off  loss event  open  leaving  at_risk  \
ltv_band months                                                        
1: <=80  0           0        19           3   101      123     2756   
         1           0        83           0    71      154     2633   
         2           0        48           0    59      107     2479   
         3         524        33           2    61      620     2372   
         4         164        36           1    51      252     1752   

event            resolved  still_open_after  still_open_before  
ltv_band months                                                 
1: <=80  0             22          0.992017           1.000000  
         1             83          0.960746           0.992017  
         2             48          0.942143           0.960746  
         3            559          0.720112           0.942143  
         4            201          0.637497           0.720112
```
</details>

**Explained.** Step 1, the life table per band and month:
- `pd.crosstab` counts events per (band, month);
- `at_risk` = band total − cumulative leavers + this month's leavers, i.e. still in the risk set at the start of the month;
- `still_open_after` = cumulative product of (1 − resolved / at risk), i.e. Kaplan–Meier;
- `still_open_before` = the same shifted down one month.

In month 3, 524 cures appear at once: that is the 3-clean-months cure rule from 1.01.

#### Cell 34 · markdown

> Aalen-Johansen step 2: cumulative share ending in each outcome, and P(loss | default) per band.

#### Cell 35 · code

```python
# Aalen-Johansen step 2: cumulative share ending in each outcome, and P(loss | default) per band
for outcome in ["cured", "paid off", "loss event"]:
    step = counts["still_open_before"] * counts[outcome] / counts["at_risk"]
    counts[f"cum_{outcome}"] = step.groupby(level="ltv_band").cumsum()
end_of_follow_up = counts.groupby(level="ltv_band").tail(1).reset_index()
p_loss_table = end_of_follow_up[["ltv_band", "months", "still_open_after", "cum_cured", "cum_paid off", "cum_loss event"]].copy()
p_loss_table["p_loss_event"] = p_loss_table["cum_loss event"] / (1 - p_loss_table["still_open_after"])
p_loss_table.round(4)
```

<details><summary>Output on the full data</summary>

```text
event   ltv_band  months  still_open_after  cum_cured  cum_paid off  \
0        1: <=80      64            0.0229     0.7181        0.1941   
1      2: 81-100      64            0.0641     0.5932        0.1927   
2        3: >100      43            0.0498     0.5058        0.0898   

event  cum_loss event  p_loss_event  
0              0.0648        0.0663  
1              0.1500        0.1602  
2              0.3547        0.3732
```
</details>

**Explained.** Step 2, cumulative incidence per outcome, then P(loss) at the end of follow-up:

| LTV band | Cured | Paid off | Loss | Still open | P(loss \| default) |
| --- | --- | --- | --- | --- | --- |
| ≤ 80 | 71.8% | 19.4% | 6.5% | 2.3% | **6.6%** |
| 81–100 | 59.3% | 19.3% | 15.0% | 6.4% | **16.0%** |
| > 100 | 50.6% | 9.0% | 35.5% | 5.0% | **37.3%** |

#### Cell 36 · markdown

> Compare with the naive share among resolved episodes only; 95% Wilson interval with the resolved count as sample size.

#### Cell 37 · code

```python
# Compare with the naive share among resolved episodes only; 95% Wilson interval with the resolved count as sample size
resolved_only = train_episodes[train_episodes["event"] != "open"]
naive = pd.crosstab(resolved_only["ltv_band"], resolved_only["event"]).reindex(columns=["cured", "paid off", "loss event"], fill_value=0)
naive["resolved"] = naive.sum(axis=1)
naive["naive_p_loss"] = naive["loss event"] / naive["resolved"]
p_loss_table = p_loss_table.merge(naive[["resolved", "naive_p_loss"]].reset_index(), on="ltv_band")
p_loss_table["p_loss_low"], p_loss_table["p_loss_high"] = proportion_confint(
    (p_loss_table["p_loss_event"] * p_loss_table["resolved"]).round(), p_loss_table["resolved"], method="wilson")
p_loss_table[["ltv_band", "resolved", "naive_p_loss", "p_loss_event", "p_loss_low", "p_loss_high", "still_open_after"]].round(4)
```

<details><summary>Output on the full data</summary>

```text
event   ltv_band  resolved  naive_p_loss  p_loss_event  p_loss_low  \
0        1: <=80      1967        0.0397        0.0663      0.0559   
1      2: 81-100       442        0.1516        0.1602      0.1293   
2        3: >100        22        0.3636        0.3732      0.1973   

event  p_loss_high  still_open_after  
0           0.0779            0.0229  
1           0.1978            0.0641  
2           0.5705            0.0498
```
</details>

**Explained.** The naive "resolved only" share is 4.0% in the lowest band against 6.6% from competing risks. The naive estimate is 40% too low, which
is the right-censoring bias in one number. Method note: the Wilson interval treats the estimate as a proportion of resolved episodes,
so it ignores censoring uncertainty. The > 100% band has only 22 resolved episodes, hence the wide 20–57% interval.

#### Cell 38 · markdown

> *Method note:* the interval treats the Aalen-Johansen estimate as a proportion of the resolved episodes in the band (Wilson). It
> ignores the extra uncertainty from censoring, so it is somewhat too narrow; with a few hundred resolved episodes per band that is a
> small effect next to the band differences.

**Explained.** An honest statement of what the interval does not capture.

#### Cell 39 · code

```python
# Chart: P(loss | default) per LTV band, competing-risks estimate vs the naive resolved-only share
positions = np.arange(len(p_loss_table))
fig, ax = plt.subplots(figsize=(8, 4.5))
ax.bar(positions - 0.2, p_loss_table["naive_p_loss"] * 100, width=0.4, color="#c2c2c2", label="resolved episodes only (naive)")
ax.bar(positions + 0.2, p_loss_table["p_loss_event"] * 100, width=0.4, color=COLORS[7], label="competing risks (used)")
ax.errorbar(positions + 0.2, p_loss_table["p_loss_event"] * 100,
            yerr=[(p_loss_table["p_loss_event"] - p_loss_table["p_loss_low"]) * 100, (p_loss_table["p_loss_high"] - p_loss_table["p_loss_event"]) * 100],
            fmt="none", ecolor="#191919", capsize=4)
ax.set_xticks(positions, p_loss_table["ltv_band"])
ax.set_xlabel("LTV at default")
ax.set_ylabel("P(loss event | default) (%)")
top, bottom_band = p_loss_table["p_loss_event"].max(), p_loss_table["p_loss_event"].min()
ax.set_title(f"A default ends in a loss {top / bottom_band:.1f}x as often in the riskiest LTV band as in the safest")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "p_loss_by_ltv.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Naive versus competing risks, side by side per band, with whiskers. A default ends in a loss 5.6× as often in the > 100% band as in
the ≤ 80% band.

#### Cell 40 · markdown

> LGL per LTV band on training loss events, EAD-weighted (total discounted loss / total EAD).

#### Cell 41 · code

```python
# LGL per LTV band on training loss events, EAD-weighted (total discounted loss / total EAD)
train_lgl = lgl[lgl["role"] == "train"].copy()
train_lgl["discounted_loss"] = train_lgl["lgl_discounted"] * train_lgl["ead"]
lgl_by_band = train_lgl.groupby("ltv_band").agg(loss_events=("loan_id", "count"), discounted_loss=("discounted_loss", "sum"),
                                                ead=("ead", "sum"), lgl_simple_mean=("lgl_discounted", "mean")).reset_index()
lgl_by_band["lgl"] = lgl_by_band["discounted_loss"] / lgl_by_band["ead"]
pooled_lgl = train_lgl["discounted_loss"].sum() / train_lgl["ead"].sum()
print(f"Pooled EAD-weighted LGL: {pooled_lgl:.3f} on {len(train_lgl)} training loss events")
lgl_by_band.round(4)
```

<details><summary>Output on the full data</summary>

```text
Pooled EAD-weighted LGL: 0.179 on 143 training loss events

    ltv_band  loss_events  discounted_loss          ead  lgl_simple_mean  \
0    1: <=80           74     2.274483e+06  11815784.33           0.2411   
1  2: 81-100           61     1.567513e+06  10892911.70           0.1912   
2    3: >100            8     4.243849e+05   1163540.96           0.3877   

      lgl  
0  0.1925  
1  0.1439  
2  0.3647
```
</details>

**Explained.** **EAD-weighting.** The model LGL is $\sum \text{loss}_i / \sum \text{EAD}_i$, not $\frac{1}{n}\sum \text{LGL}_i$. ECL is a dollar
figure, so a $50k loan with 80% LGL should not count as much as a $500k loan with 10%. The difference is visible here: the simple
mean in the ≤ 80% band is 24.1% against 19.3% weighted (small loans lose proportionally more, because fixed foreclosure costs are a
bigger share). There are 143 training loss events in total, pooled LGL 17.9%.

Note the non-monotonic result: the 81–100% band has a *lower* LGL (14.4%) than ≤ 80% (19.3%). With 61 and 74 events the intervals
overlap. The monotonic gradient sits in P(loss), where the data are richer.

#### Cell 42 · markdown

> Bootstrap 95% interval of the EAD-weighted LGL in each band (resample the band's loss events with replacement).

#### Cell 43 · code

```python
# Bootstrap 95% interval of the EAD-weighted LGL in each band (resample the band's loss events with replacement)
rng = np.random.default_rng(BOOTSTRAP_SEED)
interval_low, interval_high = [], []
for band in lgl_by_band["ltv_band"]:
    band_rows = train_lgl[train_lgl["ltv_band"] == band]
    picks = rng.integers(0, len(band_rows), size=(BOOTSTRAP_DRAWS, len(band_rows)))
    ratios = band_rows["discounted_loss"].to_numpy()[picks].sum(axis=1) / band_rows["ead"].to_numpy()[picks].sum(axis=1)
    interval_low.append(np.percentile(ratios, 2.5))
    interval_high.append(np.percentile(ratios, 97.5))
lgl_by_band["lgl_ci_low"], lgl_by_band["lgl_ci_high"] = interval_low, interval_high
lgl_by_band[["ltv_band", "loss_events", "lgl_simple_mean", "lgl", "lgl_ci_low", "lgl_ci_high"]].round(4)
```

<details><summary>Output on the full data</summary>

```text
ltv_band  loss_events  lgl_simple_mean     lgl  lgl_ci_low  lgl_ci_high
0    1: <=80           74           0.2411  0.1925      0.1525       0.2407
1  2: 81-100           61           0.1912  0.1439      0.1075       0.1865
2    3: >100            8           0.3877  0.3647      0.2894       0.4531
```
</details>

**Explained.** **Vectorised bootstrap.** `rng.integers(0, n, size=(1000, n))` draws all resamples at once as an index matrix. Indexing the loss and
EAD arrays with it and summing across rows gives 1,000 ratio estimates in one line. Intervals: 15–24%, 11–19%, 29–45%.

#### Cell 44 · markdown

> Band LGD = P(loss | default) x LGL; a band without training loss events borrows the pooled LGL (printed if it happens).

#### Cell 45 · code

```python
# Band LGD = P(loss | default) x LGL; a band without training loss events borrows the pooled LGL (printed if it happens)
lgd_by_band = p_loss_table[["ltv_band", "p_loss_event", "p_loss_low", "p_loss_high"]].merge(
    lgl_by_band[["ltv_band", "loss_events", "lgl", "lgl_ci_low", "lgl_ci_high", "lgl_simple_mean"]], on="ltv_band", how="left")
no_loss_events = lgd_by_band["lgl"].isna()
if no_loss_events.any():
    print("Bands with no training loss events (pooled LGL used):", lgd_by_band.loc[no_loss_events, "ltv_band"].tolist())
lgd_by_band["loss_events"] = lgd_by_band["loss_events"].fillna(0).astype(int)
lgd_by_band["lgl"] = lgd_by_band["lgl"].fillna(pooled_lgl)
lgd_by_band["lgd"] = lgd_by_band["p_loss_event"] * lgd_by_band["lgl"]
lgd_by_band.to_csv(OUTPUT_FOLDER / "lgd_by_band.csv", index=False)
lgd_by_band.round(4)
```

<details><summary>Output on the full data</summary>

```text
ltv_band  p_loss_event  p_loss_low  p_loss_high  loss_events     lgl  \
0    1: <=80        0.0663      0.0559       0.0779           74  0.1925   
1  2: 81-100        0.1602      0.1293       0.1978           61  0.1439   
2    3: >100        0.3732      0.1973       0.5705            8  0.3647   

   lgl_ci_low  lgl_ci_high  lgl_simple_mean     lgd  
0      0.1525       0.2407           0.2411  0.0128  
1      0.1075       0.1865           0.1912  0.0231  
2      0.2894       0.4531           0.3877  0.1361
```
</details>

**Explained.** The band LGD is the product of the two parts: **1.28% / 2.31% / 13.6%**. A fallback to the pooled LGL exists for a band with no loss
events, and it is printed if used (not needed here).

#### Cell 46 · markdown

> ### Test on later dispositions
>
> For each test loss event (disposed after the training window up to T - 3 months), the model predicts its band's training LGL.
> Realised LGL per band is EAD-weighted in the same way. **Bias** is predicted minus realised (positive = the model is conservative);
> the totals show what that means in dollars.

**Explained.** An out-of-time test of the LGL on later dispositions. Bias is predicted minus realised (positive = conservative). The dollar totals
are the number that matters for ECL.

#### Cell 47 · code

```python
# Predicted vs realised LGL on the test loss events (both EAD-weighted per band)
test_lgl = lgl[lgl["role"] == "test"].merge(lgd_by_band[["ltv_band", "lgl"]].rename(columns={"lgl": "predicted_lgl"}), on="ltv_band", how="left")
test_lgl["predicted_lgl"] = test_lgl["predicted_lgl"].fillna(pooled_lgl)
test_lgl["predicted_loss"] = test_lgl["predicted_lgl"] * test_lgl["ead"]
test_lgl["realised_loss"] = test_lgl["lgl_discounted"] * test_lgl["ead"]
test_summary = test_lgl.groupby("ltv_band").agg(loss_events=("loan_id", "count"), ead=("ead", "sum"),
                                                predicted_loss=("predicted_loss", "sum"), realised_loss=("realised_loss", "sum")).reset_index()
test_summary["predicted"] = test_summary["predicted_loss"] / test_summary["ead"]
test_summary["realised"] = test_summary["realised_loss"] / test_summary["ead"]
test_summary["bias"] = test_summary["predicted"] - test_summary["realised"]
predicted_dollars, realised_dollars = test_lgl["predicted_loss"].sum(), test_lgl["realised_loss"].sum()
print(f"Test loss events: {len(test_lgl)}; predicted loss ${predicted_dollars:,.0f} vs realised ${realised_dollars:,.0f} "
      f"(ratio {predicted_dollars / realised_dollars:.2f})")
test_summary.round(4)
```

<details><summary>Output on the full data</summary>

```text
Test loss events: 335; predicted loss $11,850,468 vs realised $14,105,651 (ratio 0.84)

    ltv_band  loss_events          ead  predicted_loss  realised_loss  \
0    1: <=80          246  44623770.79    8.589866e+06   9.552264e+06   
1  2: 81-100           82  17723111.01    2.550393e+06   4.253779e+06   
2    3: >100            7   1947188.68    7.102091e+05   2.996081e+05   

   predicted  realised    bias  
0     0.1925    0.2141 -0.0216  
1     0.1439    0.2400 -0.0961  
2     0.3647    0.1539  0.2109
```
</details>

**Explained.** Predicted $11.9m against realised $14.1m, a ratio of **0.84**. The miss is concentrated in the 81–100% band: 14.4% predicted against
24.0% realised. The > 100% band over-predicts, but on 7 events. The test also excludes the P(loss) component, so it tests LGL only.

#### Cell 48 · markdown

> Chart: predicted vs realised LGL per band on the test dispositions.

#### Cell 49 · code

```python
# Chart: predicted vs realised LGL per band on the test dispositions
positions = np.arange(len(test_summary))
fig, ax = plt.subplots(figsize=(8, 4.5))
ax.bar(positions - 0.2, test_summary["predicted"] * 100, width=0.4, color="#c2c2c2", label="predicted (training band LGL)")
ax.bar(positions + 0.2, test_summary["realised"] * 100, width=0.4, color=COLORS[0], label="realised (test)")
for position, count in zip(positions, test_summary["loss_events"]):
    ax.text(position + 0.2, 1, f"n={count}", ha="center", fontsize=8, color="white")
ax.set_xticks(positions, test_summary["ltv_band"])
ax.set_xlabel("LTV at default")
ax.set_ylabel("Loss given liquidation, EAD-weighted (% of EAD)")
ax.set_title(f"On later dispositions the model predicts {predicted_dollars / realised_dollars:.2f}x the realised loss")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "lgd_test.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Predicted against realised bars, with sample sizes printed inside the bars.

#### Cell 50 · markdown

> Takeaway, written from the numbers rather than in advance.

#### Cell 51 · code

```python
# Takeaway, written from the numbers rather than in advance
ratio = predicted_dollars / realised_dollars
if ratio >= 1:
    print(f"Takeaway: the model predicted {ratio:.2f}x the realised loss on later dispositions, so it is conservative on this test. "
          "Rising house prices gave later defaults more equity; the same LGL would be too low if prices fell, "
          "which is why ECL also uses scenario house prices (3.04).")
else:
    print(f"Takeaway: the model predicted only {ratio:.2f}x the realised loss on later dispositions, so it UNDER-predicts on this test "
          f"by {1 - ratio:.0%}. Later losses were larger than the training years suggest; "
          "validation 5.05 weighs whether this needs an adjustment.")
```

<details><summary>Output on the full data</summary>

```text
Takeaway: the model predicted only 0.84x the realised loss on later dispositions, so it UNDER-predicts on this test by 16%. Later losses were larger than the training years suggest; validation 5.05 weighs whether this needs an adjustment.
```
</details>

**Explained.** **A takeaway computed from the numbers.** The text branches on the result rather than being written in advance, so a re-run with
different data cannot leave a stale conclusion. Here it says "under-predicts by 16%" and hands the question to validation 5.05.

#### Cell 52 · markdown

> ## 5. Checks

#### Cell 53 · code

```python
# Check 1: every episode gets exactly one outcome
episodes = con.sql("SELECT count(*) FROM source.default_episodes").fetchall()[0][0]
outcomes = con.sql("SELECT count(*), count(DISTINCT (loan_id, episode_no)) FROM episode_outcomes").fetchall()[0]

print(f"Episodes: {episodes:,}; outcome rows: {outcomes[0]:,}; distinct episodes with an outcome: {outcomes[1]:,}")
passed = outcomes[0] == episodes and outcomes[1] == episodes
check_results.append(["one outcome per episode", episodes, outcomes[0], passed])
assert passed, "Episodes are missing or duplicated in the outcomes"
```

<details><summary>Output on the full data</summary>

```text
Episodes: 10,425; outcome rows: 10,425; distinct episodes with an outcome: 10,425
```
</details>

**Explained.** Each of the 10,425 episodes has exactly one outcome.

#### Cell 54 · markdown

> Check 2: every loss event has a positive EAD, a disposition on or after default, and discounting moves LGL away from 100%.

#### Cell 55 · code

```python
# Check 2: every loss event has a positive EAD, a disposition on or after default, and discounting moves LGL away from 100%
bad_ead = int((lgl["ead"] <= 0).sum())
negative_time = int((lgl["months_to_disposition"] < 0).sum())
discount_lower = int(((lgl["lgl_discounted"] - lgl["lgl_undiscounted"]) * (1 - lgl["lgl_undiscounted"]) < -1e-12).sum())
print(f"Loss events with LGL above 100% (costs exceed the balance): {int((lgl['lgl_undiscounted'] > 1).sum())}")

print(f"EAD not positive: {bad_ead}; disposition before default: {negative_time}; discounting in the wrong direction: {discount_lower}")
passed = bad_ead == 0 and negative_time == 0 and discount_lower == 0
check_results.append(["loss event fields valid", "0 / 0 / 0", f"{bad_ead} / {negative_time} / {discount_lower}", passed])
assert passed, "A loss event has invalid fields"
```

<details><summary>Output on the full data</summary>

```text
Loss events with LGL above 100% (costs exceed the balance): 12
EAD not positive: 0; disposition before default: 0; discounting in the wrong direction: 0
```
</details>

**Explained.** Every EAD is positive, no disposition precedes its default, and discounting moves LGL away from 100% in every case. 12 events have an
LGL above 100% (expenses and interest exceeded the sale).

#### Cell 56 · markdown

> Check 3: Freddie's loss adds up from its parts (removal UPB + net sale proceeds + interest + expenses + recoveries).

#### Cell 57 · code

```python
# Check 3: Freddie's loss adds up from its parts (removal UPB + net sale proceeds + interest + expenses + recoveries)
parts = con.sql(f'''
    SELECT count(*) FILTER (WHERE abs(actual_loss - (zero_balance_removal_upb + try_cast(net_sales_proceeds AS DOUBLE)
                + coalesce(delinquent_accrued_interest, 0) + coalesce(total_expenses, 0)
                + coalesce(mi_recoveries, 0) + coalesce(non_mi_recoveries, 0))) > 1) AS mismatches,
           count(*) AS loss_rows
    FROM source.loan_months
    WHERE zero_balance_code IN {LOSS_CODES} AND actual_loss IS NOT NULL AND try_cast(net_sales_proceeds AS DOUBLE) IS NOT NULL
''').fetchall()[0]

print(f"Loss rows whose parts differ from Actual Loss by more than $1: {parts[0]} of {parts[1]}")
check_results.append(["actual loss = sum of parts", 0, parts[0], parts[0] == 0])
assert parts[0] == 0, "Actual Loss does not reconcile to its parts"
```

<details><summary>Output on the full data</summary>

```text
Loss rows whose parts differ from Actual Loss by more than $1: 0 of 478
```
</details>

**Explained.** **A reconciliation against the source.** Freddie's Actual Loss must equal the sum of its components within $1. All 478 match. This
confirms the sign convention: recoveries are negative, expenses positive.

#### Cell 58 · markdown

> If check 3 fails, the sign rule in our reading of the file layout is wrong somewhere (Freddie: recoveries negative, expenses positive),
> and every LGL above would be off; it must pass before LGD is used.

**Explained.** Why check 3 is a hard gate.

#### Cell 59 · code

```python
# Check 4: the excluded last 3 months hold no disclosed losses, and train dispositions end before test dispositions start
excluded_with_loss = int((lgl["role"] == "excluded").sum())
last_train = lgl.loc[lgl["role"] == "train", "disposition_month"].max()
first_test = lgl.loc[lgl["role"] == "test", "disposition_month"].min()

print(f"Disclosed losses in the last 3 months: {excluded_with_loss} (expected 0)")
print(f"Last training disposition {last_train:%Y-%m}; first test disposition {first_test:%Y-%m}")
passed = excluded_with_loss == 0 and last_train < first_test
check_results.append(["LGD windows respected", "0, train < test", f"{excluded_with_loss}, {last_train:%Y-%m} < {first_test:%Y-%m}", passed])
assert passed, "LGD windows are not respected"
```

<details><summary>Output on the full data</summary>

```text
Disclosed losses in the last 3 months: 0 (expected 0)
Last training disposition 2022-12; first test disposition 2023-01
```
</details>

**Explained.** No disclosed losses in the excluded months, and train dispositions end before test dispositions begin.

#### Cell 60 · markdown

> Check 5: all three LTV bands have a P(loss | default) in [0, 1] and an LGD in [0, 1.5] (ECL needs every band).

#### Cell 61 · code

```python
# Check 5: all three LTV bands have a P(loss | default) in [0, 1] and an LGD in [0, 1.5] (ECL needs every band)
band_count = len(lgd_by_band)
valid_bands = int((lgd_by_band["p_loss_event"].between(0, 1) & lgd_by_band["lgd"].between(0, 1.5)).sum())
print(f"LTV bands with a valid LGD: {valid_bands} of {band_count} (expected 3 of 3)")
passed = band_count == 3 and valid_bands == 3
check_results.append(["every LTV band has a valid LGD", "3 of 3", f"{valid_bands} of {band_count}", passed])
assert passed, "An LTV band has no valid LGD"
```

<details><summary>Output on the full data</summary>

```text
LTV bands with a valid LGD: 3 of 3 (expected 3 of 3)
```
</details>

**Explained.** ECL needs an LGD for every band. All 3 are valid.

#### Cell 62 · markdown

> ## 6. Save

#### Cell 63 · code

```python
# Save the result tables
con.sql("CREATE TABLE episode_outcomes AS SELECT * FROM episode_outcomes")
con.sql("CREATE TABLE loss_events AS SELECT * FROM lgl ORDER BY loan_id")
con.sql("CREATE TABLE lgd_by_band AS SELECT * FROM lgd_by_band")
con.sql("CREATE TABLE lgd_test AS SELECT * FROM test_summary")
con.sql("CREATE TABLE run_info AS SELECT * FROM source.run_info")

expected_tables = ["episode_outcomes", "lgd_by_band", "lgd_test", "loss_events", "run_info"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())
print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['episode_outcomes', 'lgd_by_band', 'lgd_test', 'loss_events', 'run_info']
Actual tables:   ['episode_outcomes', 'lgd_by_band', 'lgd_test', 'loss_events', 'run_info']
```
</details>

**Explained.** The saved tables. `lgd_by_band` is the table that ECL reads.

#### Cell 64 · markdown

> All check results in one table.

#### Cell 65 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 6 of 6

                            check  \
0         one outcome per episode   
1         loss event fields valid   
2      actual loss = sum of parts   
3           LGD windows respected   
4  every LTV band has a valid LGD   
5                    saved tables   

                                            expected  \
0                                              10425   
1                                          0 / 0 / 0   
2                                                  0   
3                                    0, train < test   
4                                             3 of 3   
5  [episode_outcomes, lgd_by_band, lgd_test, loss...   

                                              actual  passed  
0                                              10425    True  
1                                          0 / 0 / 0    True  
2                                                  0    True  
3                               0, 2022-12 < 2023-01    True  
4                                             3 of 3    True  
5  [episode_outcomes, lgd_by_band, lgd_test, loss...    True
```
</details>

**Explained.** 6 of 6 checks passed.

#### Cell 66 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 67 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\lgd.duckdb
Run time: 0.2 minutes
```
</details>

## What to take away

- Mortgage LGD has two parts: most defaults never reach liquidation, so P(loss | default) matters as much as the loss on liquidation.
- Equity drives both: P(loss) goes from 6.6% to 37.3% from the lowest to the highest LTV band. Resulting LGDs: 1.3% / 2.3% / 13.6%.
- Ignoring open episodes would understate P(loss) by about 40% in the main band (right-censoring). Competing risks fixes it.
- Out of time, LGL under-predicts realised losses by 16%, mostly in the 81–100% band. That finding is passed to validation.


---

# 3.06 EAD

*Notebook:* `notebooks/3_model_development/06_ead.ipynb` · 38 cells

**What this notebook is for.** EAD (exposure at default) is the balance outstanding when a loan defaults. For a credit card it is the
hard part of the model: undrawn limits get drawn down before default, which is why credit conversion factors exist. For a fully
drawn amortising mortgage the question is simpler: **how far will the balance have paid down by the month the loan defaults?** ECL
needs an EAD for every future month in which the loan might default (4.02). This notebook compares two ways of projecting it and
picks one by a rule written down in advance.

- **Method A, the contractual schedule:** the annuity balance after $h$ more payments.
- **Method B, schedule × uplift:** the schedule scaled by a factor learned from training defaults, because borrowers who are about to
  default stop paying, so principal stops falling.

**Full-data headline results.**
- 10,374 episodes have a positive EAD (mean $244k).
- Looking back from the default month, the median balance at default is 94.6% of the balance 36 months earlier: mortgages pay down
  slowly.
- The uplift factors are small: 1.003 at 1 month, 1.022 at 36 months.
- On later (2023+) defaults both methods **over-predict** EAD, and the bias grows with the horizon: method A by 14% at 12 months,
  20% at 24 and 73% at 36.
- Method A has the smaller average absolute bias (19.1% vs 20.8%) and is chosen. All 3 checks pass.

**A caveat to keep in mind.** The test only follows loans that *did* default and looks backwards from default. The large positive
bias at long horizons is partly a selection effect. A loan observed 36 months before default with a short remaining term, or one
whose balance was later modified, can differ sharply from its schedule. The validation (5.06) examines this further.

## Cell by cell

#### Cell 1 · markdown

> # 3.06 EAD
>
> **Question:** how much is outstanding at default?
>
> For a credit card, EAD is hard: the borrower can draw the unused limit before defaulting. A fixed-rate mortgage has no limit to draw,
> and its balance follows a known schedule, so the starting guess is simple: **the contractual balance on the day of default**.
> Two things push the real balance above that schedule: missed payments (the principal that should have been paid is still owed)
> and modifications or payment deferrals that add arrears to the balance.
>
> This notebook:
> 1. looks at balance paths in the 36 months before each default,
> 2. predicts EAD from a loan's balance h months earlier in two ways: the **contractual schedule**, and the schedule times an **uplift factor**
>    learned from training defaults,
> 3. measures each method's error by horizon on later defaults and keeps the better one for ECL.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: paths and horizons
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

SOURCE_DB = PROJECT / "data/db/eda.duckdb"
DB_FILE = PROJECT / "data/db/ead.duckdb"
TMP_DB_FILE = PROJECT / "data/db/ead.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/ead"

MAX_HORIZON = 36         # months before default we look back
SHOWN_HORIZONS = [1, 3, 6, 12, 24, 36]

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** `MAX_HORIZON = 36`: the look-back used for the test; `SHOWN_HORIZONS` are the horizons printed in tables.

#### Cell 7 · markdown

> ## 1. Open the data
>
> Training and test follow the lifetime PD windows from 1.01: defaults up to December 2022 train, defaults from January 2023 test.

**Explained.** The EAD test uses the lifetime-PD windows: defaults up to December 2022 train the uplift factors; later defaults test them.

#### Cell 8 · code

```python
# Open a fresh temporary database and attach eda read-only as "source"
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
con.execute(f"ATTACH '{SOURCE_DB}' AS source (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM source.run_info").fetchall()[0][0])
train_end = pd.Timestamp(con.sql("SELECT end_month FROM source.windows WHERE model = 'lifetime' AND role = 'train'").fetchall()[0][0])
print(f"T = {T:%Y-%m}; defaults up to {train_end:%Y-%m} train the factor, later defaults test it")
```

<details><summary>Output on the full data</summary>

```text
T = 2026-06; defaults up to 2022-12 train the factor, later defaults test it
```
</details>

#### Cell 9 · markdown

> ## 2. Balance at default and h months earlier
>
> For every default episode: the balance in the default month (**EAD**), and the loan's balance, interest rate and remaining term
> 1 to 36 months earlier. One row per episode and look-back horizon.

#### Cell 10 · code

```python
# EAD = balance in the default month
con.sql('''
    CREATE TEMP TABLE defaults_with_ead AS
    SELECT e.loan_id, e.episode_no, e.default_month, m.current_upb AS ead
    FROM source.default_episodes AS e
    JOIN source.loan_months AS m ON m.loan_id = e.loan_id AND m.period_month = e.default_month
    WHERE m.current_upb > 0
''')
con.sql("SELECT count(*) AS episodes, round(avg(ead)) AS mean_ead_usd FROM defaults_with_ead").df()
```

<details><summary>Output on the full data</summary>

```text
episodes  mean_ead_usd
0     10374      244488.0
```
</details>

**Explained.** EAD = the balance in the default month. A few episodes with a zero balance in that month (defaulted and disposed of together) are
left out here. 10,374 episodes, mean EAD $244k (larger than the book average, because larger loans are more recent and the recent
vintages defaulted more).

#### Cell 11 · markdown

> The loan's balance, rate and remaining term h months before default, for h = 1 to 36.

#### Cell 12 · code

```python
# The loan's balance, rate and remaining term h months before default, for h = 1 to 36
pairs = con.sql(f'''
    SELECT d.loan_id, d.episode_no, d.default_month, d.ead, h.horizon,
           m.current_upb AS balance_before, m.current_interest_rate AS rate, m.remaining_months
    FROM defaults_with_ead AS d
    CROSS JOIN range(1, {MAX_HORIZON} + 1) AS h(horizon)
    JOIN source.loan_months AS m
      ON m.loan_id = d.loan_id AND m.period_month = d.default_month - to_months(h.horizon)
    WHERE m.current_upb > 0 AND m.remaining_months > 0
''').df()
pairs["role"] = np.where(pairs["default_month"] <= train_end, "train", "test")
pairs.groupby("role")["horizon"].describe()[["count", "min", "max"]]
```

<details><summary>Output on the full data</summary>

```text
count  min   max
role                      
test   209129.0  1.0  36.0
train   79077.0  1.0  36.0
```
</details>

**Explained.** `CROSS JOIN range(1, 37) AS h(horizon)` pairs each default with every look-back horizon. The join then fetches the loan's own row
$h$ months before default: balance, rate and remaining term. The result is 79k training pairs and 209k test pairs.

#### Cell 13 · markdown

> Loans that defaulted within 36 months of their first payment have fewer look-back rows, so the longer horizons hold fewer episodes.

**Explained.** A loan that defaulted at age 10 has only 9 earlier rows, so long horizons hold fewer, older loans.

#### Cell 14 · markdown

> ## 3. Balance paths before default
>
> The ratio **EAD / balance h months earlier** shows how the balance moved on the way to default.
> Below 1: the loan was still paying down. Above 1: arrears or a modification added to the balance.

#### Cell 15 · code

```python
# Median and middle 50% of EAD / balance h months earlier, per horizon
pairs["ratio"] = pairs["ead"] / pairs["balance_before"]
paths = pairs.groupby("horizon")["ratio"].describe(percentiles=[0.25, 0.5, 0.75])[["count", "25%", "50%", "75%"]].reset_index()
paths.columns = ["horizon", "episodes", "p25", "median", "p75"]
paths[paths["horizon"].isin(SHOWN_HORIZONS)].round(4)
```

<details><summary>Output on the full data</summary>

```text
horizon  episodes     p25  median     p75
0         1   10373.0  1.0000  1.0000  1.0000
2         3   10366.0  0.9982  1.0000  1.0000
5         6   10000.0  0.9934  0.9953  0.9974
11       12    9297.0  0.9823  0.9863  0.9921
23       24    7126.0  0.9594  0.9671  0.9806
35       36    4945.0  0.9364  0.9464  0.9679
```
</details>

**Explained.** `describe(percentiles=[...])` gives the quartiles of EAD / balance $h$ months earlier. The median is 1.000 at 1–3 months (payments
had already stopped), 0.986 at 12 months and 0.946 at 36 months.

#### Cell 16 · markdown

> Chart: EAD relative to the balance h months before default.

#### Cell 17 · code

```python
# Chart: EAD relative to the balance h months before default
fig, ax = plt.subplots()
ax.fill_between(paths["horizon"], paths["p25"], paths["p75"], color=COLORS[0], alpha=0.2, linewidth=0, label="middle 50% of episodes")
ax.plot(paths["horizon"], paths["median"], color=COLORS[0], label="median")
ax.axhline(1, color="#666666", linewidth=1)
ax.invert_xaxis()
ax.set_xlabel("Months before default")
ax.set_ylabel("EAD / balance that many months earlier")
median_36 = paths.loc[paths["horizon"] == MAX_HORIZON, "median"].iloc[0]
ax.set_title(f"At default the balance is {median_36:.1%} of what it was 3 years earlier (median)")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "balance_paths_before_default.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** The median line and the inter-quartile band, with the x-axis inverted so that time runs towards default.

#### Cell 18 · markdown

> **Takeaway:** a mortgage pays down slowly in its early years and payments stop a few months before default,
> so the balance at default is close to the balance one to three years earlier.

**Explained.** The mechanics: in a 30-year annuity, early payments are mostly interest, so the principal falls by only about 2% a year in the first
years. Then the borrower stops paying 3+ months before the default month, so the last months show no paydown.

#### Cell 19 · markdown

> ## 4. Two ways to predict EAD
>
> **Method A, contractual schedule.** The balance an annuity mortgage should have after $h$ more payments, from today's balance $B_0$,
> monthly rate $i = r/1200$ and $n$ remaining payments:
>
> $$P = B_0 \frac{i}{1 - (1+i)^{-n}}, \qquad B_h = B_0(1+i)^h - P\,\frac{(1+i)^h - 1}{i}$$
>
> **Method B, schedule times uplift.** Missed payments keep principal on the books, so the real EAD sits above the schedule.
> We learn one factor per horizon from the training defaults, $k_h = \text{mean}(\text{EAD} / B_h)$, and predict $\text{EAD} = k_h B_h$.

**Explained.** **The annuity formulas, derived.** With balance $B_0$, monthly rate $i$ and $n$ remaining payments, the level payment $P$ solves
$B_0 = P\sum_{k=1}^{n}(1+i)^{-k} = P\,\frac{1-(1+i)^{-n}}{i}$. After $h$ payments, the balance is the original balance grown at
interest minus the payments grown at interest:
$B_h = B_0(1+i)^h - P\,\frac{(1+i)^h-1}{i}$. At $h = n$ this is exactly 0, which check 1 confirms.

#### Cell 20 · code

```python
# Method A: contractual balance after h more payments (a 0% rate pays down in equal instalments: B0 x (1 - h / n))
monthly_rate = pairs["rate"] / 1200
rate_positive = monthly_rate > 0
safe_rate = monthly_rate.where(rate_positive, 0.01)  # stand-in to avoid dividing by zero; those rows take the 0% formula below
growth = (1 + safe_rate) ** pairs["horizon"]
payment = pairs["balance_before"] * safe_rate / (1 - (1 + safe_rate) ** (-pairs["remaining_months"]))
annuity_balance = pairs["balance_before"] * growth - payment * (growth - 1) / safe_rate
zero_rate_balance = pairs["balance_before"] * (1 - pairs["horizon"] / pairs["remaining_months"])
pairs["scheduled_balance"] = annuity_balance.where(rate_positive, zero_rate_balance).clip(lower=0)
print(f"Pairs at a 0% rate (straight-line schedule): {int((~rate_positive).sum())}")
pairs[["horizon", "balance_before", "rate", "remaining_months", "scheduled_balance", "ead"]].head()
```

<details><summary>Output on the full data</summary>

```text
Pairs at a 0% rate (straight-line schedule): 0

   horizon  balance_before   rate  remaining_months  scheduled_balance  \
0        1       167935.50  4.125               299      167613.002384   
1        1        36364.06  3.375                76       35934.232129   
2        2       168253.73  4.125               300      167609.851659   
3        2        36773.81  3.375                77       35915.800090   
4        3       168570.87  4.125               301      167606.723848   

         ead  
0  167935.50  
1   36364.06  
2  167935.50  
3   36364.06  
4  167935.50
```
</details>

**Explained.** A vectorised schedule for all 288k pairs:
- `where(rate_positive, ...)` guards against a 0% rate, which would divide by zero; such loans would take a straight-line schedule
  (none exist here);
- `clip(lower=0)` stops a negative balance.

Example: $167,936 at 4.125% with 299 months left schedules to $167,613 after one payment, while the actual EAD stayed at $167,936.

#### Cell 21 · markdown

> Method B: uplift factor per horizon, learned on training defaults only.

#### Cell 22 · code

```python
# Method B: uplift factor per horizon, learned on training defaults only
train_pairs = pairs[(pairs["role"] == "train") & (pairs["scheduled_balance"] > 0)]
uplift = (train_pairs["ead"] / train_pairs["scheduled_balance"]).groupby(train_pairs["horizon"]).mean().rename("uplift_factor").reset_index()
pairs = pairs.merge(uplift, on="horizon", how="left")
pairs["uplift_prediction"] = pairs["scheduled_balance"] * pairs["uplift_factor"]
uplift[uplift["horizon"].isin(SHOWN_HORIZONS)].round(4)
```

<details><summary>Output on the full data</summary>

```text
horizon  uplift_factor
0         1         1.0025
2         3         1.0054
5         6         1.0056
11       12         1.0106
23       24         1.0188
35       36         1.0224
```
</details>

**Explained.** $k_h = \text{mean}(\text{EAD}/B_h)$ over training defaults at horizon $h$: 1.0025 at 1 month, 1.0106 at 12, 1.0224 at 36. This
measures how much higher the real balance at default sits than the schedule: about the missed principal.

#### Cell 23 · markdown

> ## 5. Error by horizon on later defaults
>
> For each test default and horizon: **relative error** = (predicted - actual) / actual.
> We report the **bias** (mean relative error: positive = over-predicts, the conservative side for ECL)
> and the **mean absolute error** (how far off a single prediction typically is).

**Explained.** **Bias vs scatter.** Bias = mean relative error (the systematic part). MAE = mean absolute relative error (typical size of a miss). For
a portfolio ECL the bias matters most: random errors on 300k loans cancel, systematic ones do not.

#### Cell 24 · code

```python
# Bias and mean absolute error per horizon and method, test defaults only
test_pairs = pairs[pairs["role"] == "test"].copy()
error_rows = []
for method, column in [("A: schedule", "scheduled_balance"), ("B: schedule x uplift", "uplift_prediction")]:
    relative_error = (test_pairs[column] - test_pairs["ead"]) / test_pairs["ead"]
    horizon = test_pairs["horizon"]
    by_horizon = pd.DataFrame({"episodes": relative_error.groupby(horizon).count(),
                               "bias": relative_error.groupby(horizon).mean(),
                               "mean_abs_error": relative_error.abs().groupby(horizon).mean()})
    by_horizon.insert(0, "method", method)
    error_rows.append(by_horizon.reset_index())
errors = pd.concat(error_rows, ignore_index=True)
errors.to_csv(OUTPUT_FOLDER / "ead_error_by_horizon.csv", index=False)
errors[errors["horizon"].isin(SHOWN_HORIZONS)].round(4)
```

<details><summary>Output on the full data</summary>

```text
horizon                method  episodes    bias  mean_abs_error
0         1           A: schedule      7022 -0.0022          0.0023
2         3           A: schedule      7022 -0.0050          0.0050
5         6           A: schedule      6931  0.0432          0.0571
11       12           A: schedule      6598  0.1420          0.1634
23       24           A: schedule      5370  0.2038          0.2395
35       36           A: schedule      3896  0.7340          0.7857
36        1  B: schedule x uplift      7022  0.0003          0.0016
38        3  B: schedule x uplift      7022  0.0004          0.0029
41        6  B: schedule x uplift      6931  0.0491          0.0544
47       12  B: schedule x uplift      6598  0.1542          0.1635
59       24  B: schedule x uplift      5370  0.2265          0.2448
71       36  B: schedule x uplift      3896  0.7730          0.8039
```
</details>

**Explained.** A loop over the two methods, with `groupby(horizon)` aggregates.

| Horizon | A: bias | B: bias | A: MAE |
| --- | --- | --- | --- |
| 1 | −0.2% | 0.0% | 0.2% |
| 6 | +4.3% | +4.9% | 5.7% |
| 12 | **+14.2%** | +15.4% | 16.3% |
| 24 | +20.4% | +22.7% | 24.0% |
| 36 | **+73.4%** | +77.3% | 78.6% |

A positive bias here means the *prediction from h months before* was larger than the EAD actually observed.

Why would the schedule over-predict when borrowers stop paying? The schedule cannot fall faster than contractual amortisation.
Actual balances fall faster when borrowers make **curtailments** (extra principal payments), when loans are **modified** with
principal forbearance or write-down, or when a loan defaults soon after a partial payoff. All three happen in the test period, and the
mean is pulled up by a few large relative errors. The uplift makes it slightly worse, because it pushes predictions further up.

#### Cell 25 · markdown

> Chart: bias and mean absolute error by horizon, both methods.

#### Cell 26 · code

```python
# Chart: bias and mean absolute error by horizon, both methods
fig, axes = plt.subplots(1, 2, figsize=(13, 4.5))
for number, method in enumerate(errors["method"].unique()):
    rows = errors[errors["method"] == method]
    axes[0].plot(rows["horizon"], rows["bias"] * 100, color=COLORS[number], label=method)
    axes[1].plot(rows["horizon"], rows["mean_abs_error"] * 100, color=COLORS[number], label=method)
axes[0].axhline(0, color="#666666", linewidth=1)
axes[0].set_ylabel("Bias: mean (predicted - actual) / actual (%)")
axes[1].set_ylabel("Mean absolute error (% of actual EAD)")
for ax in axes:
    ax.set_xlabel("Months between prediction and default")
axes[0].legend()
mean_bias = errors.groupby("method")["bias"].mean()
fig.suptitle(f"Average bias on later defaults: schedule {mean_bias.iloc[0]:+.1%}, schedule x uplift {mean_bias.iloc[1]:+.1%}",
             x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "ead_error_by_horizon.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Bias and MAE by horizon, one line per method.

#### Cell 27 · markdown

> **Which method do we keep?** The rule, fixed before the numbers: keep the method with the smaller absolute bias averaged over all 36 horizons,
> because a biased EAD shifts every loan's ECL in the same direction, while scatter partly averages out over a portfolio.

**Explained.** **A rule fixed before the numbers.** Choose the smaller average absolute bias. Pre-committing prevents the choice from being tuned to
a desired ECL.

#### Cell 28 · code

```python
# Choose the method with the smaller average absolute bias
errors["absolute_bias"] = errors["bias"].abs()
average_bias = errors.groupby("method")["absolute_bias"].mean()
chosen_method = average_bias.idxmin()
print(average_bias.round(4).to_string())
print(f"Chosen for ECL: {chosen_method}")
```

<details><summary>Output on the full data</summary>

```text
method
A: schedule             0.1905
B: schedule x uplift    0.2079
Chosen for ECL: A: schedule
```
</details>

**Explained.** Average absolute bias: A 19.1%, B 20.8%, so **method A (the schedule)** is chosen. For ECL this means the EAD in future month $h$ is
simply the contractual balance. That is conservative on these results, since the bias is positive.

#### Cell 29 · markdown

> ## 6. Checks

#### Cell 30 · code

```python
# Check 1: the schedule is right at horizon 0 and pays off exactly at the last payment
check_balance, check_rate, check_term = 200_000.0, 4.0, 360
i = check_rate / 1200
check_payment = check_balance * i / (1 - (1 + i) ** (-check_term))
end_balance = check_balance * (1 + i) ** check_term - check_payment * ((1 + i) ** check_term - 1) / i

print(f"Monthly payment on $200,000 at 4% over 360 months: ${check_payment:,.2f} (textbook: $954.83)")
print(f"Balance after the last payment: ${end_balance:,.6f} (expected 0)")
passed = abs(check_payment - 954.83) < 0.01 and abs(end_balance) < 1e-4
check_results.append(["annuity formula", "954.83 and 0", f"{check_payment:.2f} and {end_balance:.6f}", passed])
assert passed, "The annuity formula is wrong"
```

<details><summary>Output on the full data</summary>

```text
Monthly payment on $200,000 at 4% over 360 months: $954.83 (textbook: $954.83)
Balance after the last payment: $0.000000 (expected 0)
```
</details>

**Explained.** **A unit test inside the notebook.** $200,000 at 4% over 30 years must give the textbook payment of $954.83 and a zero balance after
the last payment.

#### Cell 31 · markdown

> Check 2: the uplift factors come from training defaults only, and every test row got a factor.

#### Cell 32 · code

```python
# Check 2: the uplift factors come from training defaults only, and every test row got a factor
factor_horizons = sorted(uplift["horizon"].tolist())
missing_factor = int(test_pairs["uplift_factor"].isna().sum())
last_train_default = pairs.loc[pairs["role"] == "train", "default_month"].max()
first_test_default = pairs.loc[pairs["role"] == "test", "default_month"].min()

print(f"Factors for horizons {factor_horizons[0]}-{factor_horizons[-1]}; test rows without a factor: {missing_factor}")
print(f"Last training default {last_train_default:%Y-%m}; first test default {first_test_default:%Y-%m}")
passed = missing_factor == 0 and last_train_default < first_test_default and len(factor_horizons) == MAX_HORIZON
check_results.append(["uplift trained before test", "0 missing, train < test", f"{missing_factor}, {last_train_default:%Y-%m} < {first_test_default:%Y-%m}", passed])
assert passed, "Uplift factors are incomplete or overlap the test period"
```

<details><summary>Output on the full data</summary>

```text
Factors for horizons 1-36; test rows without a factor: 0
Last training default 2022-12; first test default 2023-01
```
</details>

**Explained.** Uplift factors exist for all 36 horizons, every test row has one, and training defaults end before test defaults begin.

#### Cell 33 · markdown

> ## 7. Save

#### Cell 34 · code

```python
# Save the result tables (ECL uses the uplift factors and the chosen method)
con.sql("CREATE TABLE uplift_factors AS SELECT * FROM uplift")
con.sql("CREATE TABLE ead_errors AS SELECT * FROM errors")
con.sql("CREATE TABLE balance_paths AS SELECT * FROM paths")
con.sql(f"CREATE TABLE method_choice AS SELECT '{chosen_method}' AS chosen_method")
con.sql("CREATE TABLE run_info AS SELECT * FROM source.run_info")

expected_tables = ["balance_paths", "ead_errors", "method_choice", "run_info", "uplift_factors"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())
print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['balance_paths', 'ead_errors', 'method_choice', 'run_info', 'uplift_factors']
Actual tables:   ['balance_paths', 'ead_errors', 'method_choice', 'run_info', 'uplift_factors']
```
</details>

**Explained.** `method_choice` is the single-row table that 4.02 reads to know which EAD to use.

#### Cell 35 · markdown

> All check results in one table.

#### Cell 36 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 3 of 3

                        check  \
0             annuity formula   
1  uplift trained before test   
2                saved tables   

                                            expected  \
0                                       954.83 and 0   
1                            0 missing, train < test   
2  [balance_paths, ead_errors, method_choice, run...   

                                              actual  passed  
0                                954.83 and 0.000000    True  
1                               0, 2022-12 < 2023-01    True  
2  [balance_paths, ead_errors, method_choice, run...    True
```
</details>

**Explained.** 3 of 3 checks passed.

#### Cell 37 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 38 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\ead.duckdb
Run time: 0.1 minutes
```
</details>

## What to take away

- For an amortising mortgage, EAD is mostly the contractual schedule. Balances fall slowly (about 5% in 3 years), and payments stop a
  few months before default.
- The uplift for missed principal is tiny (≤ 2.2%) and does not improve the test. The plain schedule is chosen by a pre-set rule.
- Out of time, the schedule over-states EAD by 14% at 12 months and much more at 36 months. That is conservative for ECL but large,
  and validation 5.06 checks whether it is a real bias or an artefact of how the test is built.


---

# 4.01 Staging and SICR

*Notebook:* `notebooks/4_ifrs9_ecl/01_staging.ipynb` · 60 cells

**What this notebook is for.** IFRS 9 sorts every loan into one of three stages, and the stage decides how much loss you provide for:

| Stage | Meaning | Allowance |
| --- | --- | --- |
| 1 | performing, no significant increase in credit risk (SICR) since origination | 12-month ECL |
| 2 | performing, but credit risk has increased significantly since origination | **lifetime** ECL |
| 3 | credit-impaired (here: in default) | lifetime ECL on a defaulted loan |

The jump from 12-month to lifetime ECL is the "cliff effect". For a 30-year mortgage, moving one loan to stage 2 can multiply its
allowance tenfold. The SICR rule is therefore one of the most scrutinised judgements in any bank's IFRS 9 policy. Auditors and the
PRA ask: what is your threshold, why, and how many defaults does it catch in advance?

**The rule used here** (a loan is in stage 2 if any condition holds):
1. **Relative PD test:** 12-month PD now > $M$ × the age-matched 12-month PD expected at origination, **and** at least 0.10
   percentage points higher (an absolute floor, so that 0.02% → 0.05% is not "significant").
2. **30 DPD backstop:** the IFRS 9 rebuttable presumption (B5.5.37).
3. **Forbearance:** a qualitative indicator.

**$M$ is chosen by a rule fixed in advance:** the largest $M$ that still has 60% of next-year defaults already in stage 2, on the
training snapshots.

**Full-data headline results.**
- Chosen $M$ = **4**. On test snapshots, 3.2% of the book is in stage 2, and that 3.2% contains **59%** of next-year defaults.
- The median lead time is 8 months in stage 2 before default; 15% of defaults are missed (stage 1 straight to stage 3).
- At T: stage 1 has 329,987 loans (96.0% of balance), stage 2 has 11,245 loans ($2.80bn, 3.2%), stage 3 has 2,537 loans ($0.65bn,
  0.8%).
- Stage 2 reasons: PD increase 7,149, 30 DPD 3,992, forbearance 104.
- Using the scenario-weighted (forward) PD instead of the model PD moves 2,400 loans *out* of stage 2. The reason is that the base
  scenario multiplier is below 1 (3.04).
- All 4 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 4.01 Staging
>
> **Question:** which loans need lifetime loss, and does the SICR rule catch defaults early?
>
> IFRS 9 puts every loan in one of three stages:
>
> | Stage | Meaning | Loss allowance |
> | --- | --- | --- |
> | 1 | performing, no significant increase in credit risk since origination | 12-month expected loss |
> | 2 | **significant increase in credit risk (SICR)** since origination, not in default | lifetime expected loss |
> | 3 | in default (credit-impaired) | lifetime expected loss |
>
> Moving a loan from stage 1 to 2 can multiply its allowance many times, so the SICR rule is one of the most scrutinised choices in IFRS 9.
> A good rule moves loans to stage 2 **before** they default, without filling stage 2 with loans that never do.
>
> This notebook:
> 1. writes down the SICR rule: a quantitative PD test plus two backstops,
> 2. chooses the PD multiplier on training snapshots by a rule fixed in advance, and shows the trade-off on test snapshots,
> 3. measures **lead time**: how many months before default a loan reached stage 2,
> 4. stages the live book at T - 1 and T and shows the stage mix and the migration between the two dates.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings
>
> **The SICR rule.** A performing loan is in stage 2 if any of these hold at the reporting date:
>
> 1. **Quantitative:** its 12-month PD now is more than `M` times its 12-month PD at origination, **and** at least `ABSOLUTE_FLOOR` higher
>    (so a loan moving from 0.02% to 0.05% does not count as a significant increase);
> 2. **30 days past due backstop:** IFRS 9 presumes credit risk has increased significantly once a payment is more than 30 days late (B5.5.37);
> 3. **Forbearance:** a loan in a payment relief plan is under stress by definition (qualitative indicator).
>
> IFRS 9 allows a 12-month PD to stand in for the lifetime PD in this comparison when the two move together (B5.5.13),
> which holds for amortising mortgages without bullet payments.

**Explained.** The three conditions in policy language, with the paragraph references a reviewer will ask for.

B5.5.13 lets a 12-month PD stand in for the lifetime PD in the comparison when the two move together. That holds for amortising
mortgages without bullet payments.

#### Cell 6 · code

```python
# Settings: paths and the SICR rule
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"

EDA_DB = PROJECT / "data/db/eda.duckdb"
SCORECARD_DB = PROJECT / "data/db/scorecard.duckdb"
PD_12M_DB = PROJECT / "data/db/pd_12m.duckdb"
SCENARIOS_DB = PROJECT / "data/db/scenarios.duckdb"
VINTAGE_DB = PROJECT / "data/db/vintage.duckdb"
DB_FILE = PROJECT / "data/db/staging.duckdb"
TMP_DB_FILE = PROJECT / "data/db/staging.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/staging"

MULTIPLIER_GRID = [1.5, 2, 2.5, 3, 4, 5, 7.5, 10, 15]  # candidate values of M
ABSOLUTE_FLOOR = 0.0010   # 12-month PD must also rise by at least 0.10 percentage points
TARGET_CAPTURE = 0.60     # choice rule: the largest M that still puts 60% of next-year defaults in stage 2 beforehand
LEAD_TIME_WINDOW = 24     # months before default in which we look for a stage 2 flag

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** - `MULTIPLIER_GRID`: candidate $M$ from 1.5 to 15.
- `ABSOLUTE_FLOOR = 0.0010`: 10 basis points.
- `TARGET_CAPTURE = 0.60`: the policy target for early warning.
- `LEAD_TIME_WINDOW = 24`: how far before default to look for a stage 2 flag.

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database; attach the inputs read-only
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
for alias, path in [("eda", EDA_DB), ("scorecard", SCORECARD_DB), ("pd_12m", PD_12M_DB), ("scenarios", SCENARIOS_DB), ("vintage", VINTAGE_DB)]:
    con.execute(f"ATTACH '{path}' AS {alias} (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM eda.run_info").fetchall()[0][0])
print(f"T = {T:%Y-%m}")
```

<details><summary>Output on the full data</summary>

```text
T = 2026-06
```
</details>

**Explained.** Five upstream databases are attached read-only: eda, scorecard, pd_12m, scenarios and vintage.

#### Cell 9 · markdown

> ### PD at origination
>
> The scorecard (3.01) gives each loan's chance of default within its first **24** months. The SICR test compares a loan's 12-month PD
> *now* with the 12-month PD that was expected *at origination for the same age*. Mortgage risk is not flat over life: few loans default
> in year 1, more in years 2 to 4 (the seasoning hump in 2.01). Comparing a 4-year-old loan with a first-year PD would put loans in
> stage 2 merely for getting older, which IFRS 9 warns against (B5.5.11: the comparison must allow for the passage of time).
>
> So the origination reference is age-matched, using the shape of the vintage curves from 2.01. With $CD(a)$ the cumulative default rate
> at $a$ months on book:
>
> $$s(a) = \frac{CD(a+12) - CD(a)}{\big(1 - CD(a)\big)\,CD(24)}, \qquad \text{PD}^{12m}_{\text{orig}}(a) = s(a) \times \text{PD}^{24m}_{\text{orig}}$$
>
> $s(a)$ is the 12-month default rate at age $a$ (of loans not yet defaulted) per unit of 24-month cumulative risk, averaged over the
> vintages observed long enough (weighted by loans). Ages past the longest curve use the last available value.

**Explained.** **The age-matching problem, from first principles.** The scorecard's origination PD covers the first 24 months. The SICR test needs a
12-month PD *at origination* for the age the loan is now. The naive conversion assumes a constant hazard:
$1-(1-\text{PD}_{24})^{1/2} \approx \text{PD}_{24}/2$ at any age.

But mortgage risk has a seasoning hump: low in year 1, peaking in years 2–4. A constant-hazard reference set too low for a 3-year-old
loan would push it into stage 2 just for ageing. B5.5.11 says explicitly that the comparison must allow for the passage of time.

The fix borrows the shape from the vintage curves:
- the conditional 12-month default rate at age $a$ is $\frac{CD(a+12)-CD(a)}{1-CD(a)}$;
- dividing by $CD(24)$ expresses it per unit of 24-month risk, so it can be scaled by each loan's own scorecard PD.

#### Cell 10 · code

```python
# Seasoning ratio s(a) per months on book, from the vintage curves (each vintage weighted by its loans)
seasoning = con.sql('''
    WITH pairs AS (
        SELECT v.vintage_year, v.age, v.loans, v.cumulative_default_rate AS cd_now,
               n.cumulative_default_rate AS cd_next, t.cumulative_default_rate AS cd_24
        FROM vintage.vintage_curves AS v
        JOIN vintage.vintage_curves AS n ON n.vintage_year = v.vintage_year AND n.age = v.age + 12
        JOIN vintage.vintage_curves AS t ON t.vintage_year = v.vintage_year AND t.age = 24
        WHERE t.cumulative_default_rate > 0)
    SELECT age, sum(loans * (cd_next - cd_now) / ((1 - cd_now) * cd_24)) / sum(loans) AS seasoning_ratio, count(*) AS vintages
    FROM pairs
    GROUP BY age
    ORDER BY age
''').df()
print(f"Seasoning ratio at 0, 12, 24, 36, 48 months on book: "
      f"{seasoning.set_index('age').reindex([0, 12, 24, 36, 48])['seasoning_ratio'].round(3).tolist()}")
seasoning.describe().round(3)
```

<details><summary>Output on the full data</summary>

```text
Seasoning ratio at 0, 12, 24, 36, 48 months on book: [nan, 0.646, 0.692, 0.688, 0.529]

           age  seasoning_ratio  vintages
count  100.000          100.000   100.000
mean    50.500            0.475     4.640
std     29.011            0.164     2.359
min      1.000            0.221     1.000
25%     25.750            0.335     3.000
50%     50.500            0.451     5.000
75%     75.250            0.655     7.000
max    100.000            0.715     8.000
```
</details>

**Explained.** A three-way self-join of `vintage_curves`:
- `v` gives the curve at age $a$;
- `n` gives it at $a + 12$;
- `t` gives it at 24.

Vintages are weighted by their loan counts. Results: $s(12) = 0.65$, $s(24) = 0.69$, $s(36) = 0.69$, $s(48) = 0.53$, so the ratio is
well above the constant-hazard 0.5 in years 2–4. Age 0 has no value, because the curves start at age 1. Ages outside the curve take
the nearest available value.

#### Cell 11 · markdown

> Chart: the age-matched origination reference vs the old constant-hazard conversion (ratio 1 - (1 - PD24)^0.5 / PD24, about 0.5).

#### Cell 12 · code

```python
# Chart: the age-matched origination reference vs the old constant-hazard conversion (ratio 1 - (1 - PD24)^0.5 / PD24, about 0.5)
fig, ax = plt.subplots()
ax.plot(seasoning["age"], seasoning["seasoning_ratio"], color=COLORS[0], label="age-matched s(a) (used)")
ax.axhline(0.5, color="#c2c2c2", linestyle="--", label="constant hazard (about 0.5 at any age)")
ax.set_xlabel("Months on book")
ax.set_ylabel("12-month PD at that age / 24-month PD at origination (ratio)")
peak_age = int(seasoning.loc[seasoning["seasoning_ratio"].idxmax(), "age"])
ax.set_title(f"Expected yearly risk is lowest in year 1 and peaks around month {peak_age}")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "seasoning_ratio.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** The age-matched ratio compared with the constant-hazard line at 0.5.

#### Cell 13 · markdown

> Origination 24-month PD for every loan (the age-matched 12-month reference is set per snapshot below).

#### Cell 14 · code

```python
# Origination 24-month PD for every loan (the age-matched 12-month reference is set per snapshot below)
origination = con.sql("SELECT loan_id, pd AS pd_24m_origination FROM scorecard.scored_loans").df()
origination["pd_24m_origination"].describe().round(5)
```

<details><summary>Output on the full data</summary>

```text
count    577065.00000
mean          0.00455
std           0.00625
min           0.00049
25%           0.00132
50%           0.00248
75%           0.00500
max           0.27657
Name: pd_24m_origination, dtype: float64
```
</details>

**Explained.** Every one of the 577,065 loans has a scorecard PD (mean 0.46%).

#### Cell 15 · markdown

> Snapshots from 3.02 with their status that month (days past due and forbearance).

#### Cell 16 · code

```python
# Snapshots from 3.02 with their status that month (days past due and forbearance)
snapshots = con.sql('''
    SELECT s.role, s.loan_id, s.period_month, s.mob, s.defaulted, s.pd_12m, m.dpd_bucket, m.is_forbearance, m.current_upb
    FROM pd_12m.scored_snapshots AS s
    JOIN eda.loan_months AS m ON m.loan_id = s.loan_id AND m.period_month = s.period_month
''').df()
snapshots = snapshots.merge(origination, on="loan_id", how="left")
# age-matched reference: s(a) at the snapshot's months on book (ages outside the curve take the nearest available age)
curve_age = snapshots["mob"].clip(lower=seasoning["age"].min(), upper=seasoning["age"].max())
snapshots["seasoning_ratio"] = curve_age.map(seasoning.set_index("age")["seasoning_ratio"])
snapshots["pd_12m_origination"] = snapshots["pd_24m_origination"] * snapshots["seasoning_ratio"]
print(f"Snapshots without an origination PD: {int(snapshots['pd_12m_origination'].isna().sum())}")
snapshots.groupby("role").size()
```

<details><summary>Output on the full data</summary>

```text
Snapshots without an origination PD: 0

role
live_test      339072
live_train     338674
test          3079743
train         1814042
dtype: int64
```
</details>

**Explained.** Joins 3.02's scored snapshots with the month's DPD and forbearance flags. It then sets
`pd_12m_origination = pd_24m_origination × s(mob)` through `.map()` on the seasoning curve.

#### Cell 17 · markdown

> The backstop and qualitative flags do not depend on `M`, so we set them once. The PD ratio is worked out once too.

#### Cell 18 · code

```python
# Backstop flags and the PD change since origination
snapshots["backstop_30dpd"] = snapshots["dpd_bucket"].fillna(0) >= 1
snapshots["forbearance_flag"] = snapshots["is_forbearance"]
snapshots["pd_ratio"] = snapshots["pd_12m"] / snapshots["pd_12m_origination"]
snapshots["pd_increase"] = snapshots["pd_12m"] - snapshots["pd_12m_origination"]
snapshots[["backstop_30dpd", "forbearance_flag"]].mean().round(4)
```

<details><summary>Output on the full data</summary>

```text
backstop_30dpd      0.0137
forbearance_flag    0.0067
dtype: float64
```
</details>

**Explained.** **Two measures of change.**
- *Relative:* `pd_ratio = PD_now / PD_orig`. This is scale-free, so a loan going from 0.1% to 0.4% counts the same as one going from
  1% to 4%.
- *Absolute:* `pd_increase = PD_now − PD_orig`.

The rule requires both. That is the standard industry design: relative alone over-flags very low-PD loans, absolute alone ignores how
far a loan has moved from its starting point.

Base rates: 1.4% of snapshots are 30+ DPD and 0.7% are in forbearance.

#### Cell 19 · markdown

> ## 2. Choosing the multiplier: the trade-off
>
> For each candidate `M`, on the labelled snapshots:
> - **stage 2 share:** the share of performing snapshots the rule puts in stage 2 (more stage 2 = a bigger allowance),
> - **capture:** of the snapshots that defaulted within the next 12 months, the share that were already in stage 2 (the rule's early warning).
>
> A lower `M` catches more defaults but puts more loans in stage 2. The choice rule, fixed before looking:
> **the largest `M` whose capture on the training snapshots is at least 60%.** Then we report how it does on the test snapshots.

**Explained.** **The trade-off in one picture.** Lowering $M$ is like lowering a smoke alarm's threshold: it catches more fires (defaults) but
rings more often (more stage 2, so a bigger allowance).

**Capture** = $P(\text{stage 2 at snapshot} \mid \text{default within 12 months})$, the rule's sensitivity.

#### Cell 20 · code

```python
# Stage 2 share and capture for every candidate multiplier, on train and test snapshots
labelled = snapshots[snapshots["role"].isin(["train", "test"])].copy()
labelled["defaulted"] = labelled["defaulted"].astype(bool)
trade_rows = []
for multiplier in MULTIPLIER_GRID + [np.inf]:  # infinity = backstops only, no PD test
    quantitative = (labelled["pd_ratio"] > multiplier) & (labelled["pd_increase"] >= ABSOLUTE_FLOOR)
    stage_2 = quantitative | labelled["backstop_30dpd"] | labelled["forbearance_flag"]
    for role in ["train", "test"]:
        in_role = labelled["role"] == role
        defaulted = in_role & labelled["defaulted"]
        trade_rows.append([multiplier, role, stage_2[in_role].mean(), stage_2[defaulted].mean(), int(defaulted.sum())])

tradeoff = pd.DataFrame(trade_rows, columns=["multiplier", "role", "stage_2_share", "capture", "defaults"])
tradeoff.pivot_table(index="multiplier", columns="role", values=["stage_2_share", "capture"]).round(3)
```

<details><summary>Output on the full data</summary>

```text
capture        stage_2_share       
role          test  train          test  train
multiplier                                    
1.5          0.667  0.669         0.052  0.051
2.0          0.650  0.655         0.047  0.048
2.5          0.633  0.642         0.042  0.045
3.0          0.619  0.632         0.037  0.043
4.0          0.594  0.615         0.032  0.039
5.0          0.574  0.599         0.027  0.035
7.5          0.541  0.579         0.021  0.030
10.0         0.526  0.569         0.018  0.027
15.0         0.508  0.560         0.014  0.024
inf          0.485  0.552         0.011  0.022
```
</details>

**Explained.** A loop over the grid, with `np.inf` meaning "backstops only". Two observations:
- **The backstops alone catch 55% (train) / 49% (test)** of next-year defaults, by putting only 2.2% / 1.1% of the book in stage 2.
  Delinquency is a powerful signal.
- The PD test adds the rest. At $M$ = 1.5, capture is 67% for a stage 2 of 5.1%.

#### Cell 21 · markdown

> Apply the choice rule on the training snapshots.

#### Cell 22 · code

```python
# Apply the choice rule on the training snapshots
train_rows = tradeoff[(tradeoff["role"] == "train") & np.isfinite(tradeoff["multiplier"])]
meets_target = train_rows[train_rows["capture"] >= TARGET_CAPTURE]
CHOSEN_M = float(meets_target["multiplier"].max()) if len(meets_target) else float(min(MULTIPLIER_GRID))
chosen_test = tradeoff[(tradeoff["role"] == "test") & (tradeoff["multiplier"] == CHOSEN_M)].iloc[0]

print(f"Chosen M = {CHOSEN_M} ({'meets' if len(meets_target) else 'no M meets'} the {TARGET_CAPTURE:.0%} training capture target)")
print(f"On test snapshots: stage 2 share {chosen_test['stage_2_share']:.1%}, capture {chosen_test['capture']:.1%}")
```

<details><summary>Output on the full data</summary>

```text
Chosen M = 4.0 (meets the 60% training capture target)
On test snapshots: stage 2 share 3.2%, capture 59.4%
```
</details>

**Explained.** The largest $M$ with training capture ≥ 60% is **4** (61.5% train). Out of time it gives 59.4% capture with 3.2% in stage 2.

#### Cell 23 · markdown

> Chart: capture vs stage 2 share for each multiplier (train and test), chosen M marked.

#### Cell 24 · code

```python
# Chart: capture vs stage 2 share for each multiplier (train and test), chosen M marked
fig, ax = plt.subplots()
for number, role in enumerate(["train", "test"]):
    rows = tradeoff[tradeoff["role"] == role]
    ax.plot(rows["stage_2_share"] * 100, rows["capture"] * 100, "o-", color=COLORS[number], label=role)
    for row in rows.itertuples():
        if role == "test":
            label = "backstops only" if not np.isfinite(row.multiplier) else f"M={row.multiplier:g}"
            ax.annotate(label, (row.stage_2_share * 100, row.capture * 100), textcoords="offset points", xytext=(5, -10), fontsize=7)
ax.plot(chosen_test["stage_2_share"] * 100, chosen_test["capture"] * 100, "*", color=COLORS[7], markersize=16, label=f"chosen M = {CHOSEN_M:g}")
ax.axhline(TARGET_CAPTURE * 100, color="#c2c2c2", linestyle=":")
ax.set_xlabel("Performing snapshots in stage 2 (%)")
ax.set_ylabel("Next-year defaults already in stage 2 (%)")
ax.set_title(f"With M = {CHOSEN_M:g}, {chosen_test['stage_2_share']:.1%} of the book in stage 2 catches {chosen_test['capture']:.0%} of next-year defaults")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "sicr_threshold_tradeoff.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** The trade-off curve (stage 2 share on x, capture on y) for train and test, with the chosen point starred.

#### Cell 25 · markdown

> **Takeaway:** the backstops alone catch the defaults that are already late; the PD test is what adds early warning.
> The curve flattens at low `M`: past that point, more stage 2 buys little extra capture.

**Explained.** The curve flattens to the left: past a point, each extra percentage point of stage 2 buys very little extra capture.

#### Cell 26 · markdown

> ## 3. Lead time before default
>
> For each default in the test period, we look at the loan's quarter-end test snapshots in the 24 months before it defaulted and find the
> **first** one in stage 2 under the chosen rule. Lead time = months from that snapshot to the default month.
> A default with no stage 2 snapshot beforehand went straight from stage 1 to stage 3: the rule **missed** it.

**Explained.** **Lead time** is the practical test of SICR: how long before the loss does the lifetime allowance arrive?

#### Cell 27 · code

```python
# Stage under the chosen rule for every snapshot
snapshots["stage_2_quantitative"] = (snapshots["pd_ratio"] > CHOSEN_M) & (snapshots["pd_increase"] >= ABSOLUTE_FLOOR)
snapshots["stage_2"] = snapshots["stage_2_quantitative"] | snapshots["backstop_30dpd"] | snapshots["forbearance_flag"]
snapshots["sicr_reason"] = np.select([snapshots["backstop_30dpd"], snapshots["forbearance_flag"], snapshots["stage_2_quantitative"]],
                                     ["30 days past due", "forbearance", "PD increase"], default="none")
snapshots.groupby("role")["stage_2"].mean().round(4)
```

<details><summary>Output on the full data</summary>

```text
role
live_test     0.0403
live_train    0.0395
test          0.0318
train         0.0391
Name: stage_2, dtype: float64
```
</details>

**Explained.** `np.select([...], [...])` gives the *first* matching reason in priority order (30 DPD, then forbearance, then PD).

#### Cell 28 · markdown

> Test-period defaults with at least one test snapshot in the 24 months before.

#### Cell 29 · code

```python
# Test-period defaults with at least one test snapshot in the 24 months before
test_snapshots = snapshots[snapshots["role"] == "test"]
con.register("test_snapshots", test_snapshots[["loan_id", "period_month", "stage_2"]])
lead_times = con.sql(f'''
    SELECT e.loan_id, e.default_month,
           min(s.period_month) FILTER (WHERE s.stage_2) AS first_stage_2,
           count(*) AS snapshots_before
    FROM eda.default_episodes AS e
    JOIN test_snapshots AS s
      ON s.loan_id = e.loan_id AND s.period_month < e.default_month
     AND s.period_month >= e.default_month - to_months({LEAD_TIME_WINDOW})
    GROUP BY e.loan_id, e.default_month
''').df()
lead_times["lead_months"] = (lead_times["default_month"].dt.year - lead_times["first_stage_2"].dt.year) * 12 + (lead_times["default_month"].dt.month - lead_times["first_stage_2"].dt.month)
print(f"Defaults followed: {len(lead_times)}; missed (never stage 2 beforehand): {int(lead_times['first_stage_2'].isna().sum())}")
```

<details><summary>Output on the full data</summary>

```text
Defaults followed: 6481; missed (never stage 2 beforehand): 953
```
</details>

**Explained.** For each test-period default, look at the loan's test snapshots in the 24 months before. `min(period_month) FILTER (WHERE stage_2)`
finds the first stage 2 flag. This covers 6,481 defaults, of which 953 (15%) were never flagged.

#### Cell 30 · markdown

> Chart: lead time distribution, with the missed defaults as their own bar.

#### Cell 31 · code

```python
# Chart: lead time distribution, with the missed defaults as their own bar
caught = lead_times["lead_months"].dropna()
missed_share = lead_times["first_stage_2"].isna().mean()
fig, ax = plt.subplots()
ax.hist(caught, bins=range(0, LEAD_TIME_WINDOW + 4, 3), color=COLORS[0], label="reached stage 2 beforehand")
ax.bar(-3, lead_times["first_stage_2"].isna().sum(), width=2.5, color=COLORS[7], label="missed (stage 1 straight to 3)")
ax.set_xticks([-3] + list(range(0, LEAD_TIME_WINDOW + 1, 6)), ["missed"] + [str(m) for m in range(0, LEAD_TIME_WINDOW + 1, 6)])
ax.set_xlabel("Months in stage 2 before default")
ax.set_ylabel("Defaults (count)")
ax.set_title(f"Median lead time {caught.median():.0f} months; {missed_share:.0%} of defaults were missed")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "lead_time_before_default.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** A histogram of lead times, with "missed" as its own red bar. The median is **8 months**.

#### Cell 32 · markdown

> **Takeaway:** snapshots are quarterly, so a lead time of 0-2 months means the loan was flagged at the last quarter-end before it defaulted.
> A long lead time is what makes lifetime provisioning arrive before the loss, which is the purpose of stage 2.

**Explained.** Snapshots are quarterly, so lead times come in steps of about 3 months. A loan flagged at the quarter-end just before default shows
0–2 months.

#### Cell 33 · markdown

> ## 4. The live book at T - 1 and T
>
> Every loan still in the data with a balance at the two reporting dates gets a stage:
> **stage 3** if it is inside an open default episode, otherwise stage 2 or 1 by the rule above.

**Explained.** For the live book, the stage is assigned at both reporting dates (T − 1 = May 2026 and T = June 2026), which 4.02 needs for the
movement analysis.

#### Cell 34 · code

```python
# Live loans at T - 1 and T, and whether each is inside an open default episode
live = con.sql(f'''
    SELECT m.loan_id, m.period_month AS reporting_month, m.current_upb,
           EXISTS (SELECT 1 FROM eda.default_episodes AS e
                   WHERE e.loan_id = m.loan_id AND e.default_month <= m.period_month
                     AND (e.cure_month IS NULL OR e.cure_month > m.period_month)) AS in_default
    FROM eda.loan_months AS m
    WHERE m.period_month IN (DATE '{T - pd.DateOffset(months=1):%Y-%m-%d}', DATE '{T:%Y-%m-%d}')
      AND m.current_upb > 0 AND m.zero_balance_code IS NULL
''').df()
live.groupby(["reporting_month", "in_default"]).size()
```

<details><summary>Output on the full data</summary>

```text
reporting_month  in_default
2026-05-01       False         340958
                 True            2510
2026-06-01       False         341232
                 True            2537
dtype: int64
```
</details>

**Explained.** Live loans with an `in_default` flag from the episode table: 2,537 stage 3 loans at T.

#### Cell 35 · markdown

> **Forward-looking PD for the live book.** IFRS 9 requires the SICR assessment to use reasonable and supportable forward-looking
> information (5.5.9, B5.5.17). For the live book we therefore test the **probability-weighted scenario 12-month PD**: each scenario's
> year-1 multiplier from 3.04 scales the loan's odds of default, and the scenario PDs are weighted by the scenario weights:
>
> $$\text{PD}^{fwd} = \sum_{s} w_s \,\frac{m_s\,o}{1 + m_s\,o}, \qquad o = \frac{\text{PD}^{12m}}{1 - \text{PD}^{12m}}$$
>
> The multiplier `M` was chosen on history with the model PD (scenarios as of T cannot be replayed on past snapshots); the
> model-PD staging is kept alongside as a sensitivity.

**Explained.** **Forward-looking SICR.** IFRS 9 5.5.9 requires the SICR assessment to consider forward-looking information. For the live book, the
PD tested is the scenario-weighted 12-month PD from 3.04's year-1 multipliers, applied on the odds scale.

Note the honest limitation: $M$ was calibrated on history with the model PD, because past scenarios cannot be replayed.

#### Cell 36 · code

```python
# Probability-weighted scenario 12-month PD for the live snapshots
year_1 = con.sql('''
    SELECT m.scenario, m.model_multiplier, w.weight
    FROM scenarios.scenario_multipliers AS m JOIN scenarios.scenario_weights AS w USING (scenario)
    WHERE m.year = 1
''').df()
live_snapshots = snapshots[snapshots["role"].isin(["live_train", "live_test"])].copy()
odds = live_snapshots["pd_12m"] / (1 - live_snapshots["pd_12m"])
live_snapshots["pd_12m_forward"] = 0.0
for row in year_1.itertuples():
    live_snapshots["pd_12m_forward"] = live_snapshots["pd_12m_forward"] + row.weight * (row.model_multiplier * odds) / (1 + row.model_multiplier * odds)
print(f"Weights add to {year_1['weight'].sum():.3f}; mean 12-month PD: model {live_snapshots['pd_12m'].mean():.4%}, "
      f"forward {live_snapshots['pd_12m_forward'].mean():.4%}")
```

<details><summary>Output on the full data</summary>

```text
Weights add to 1.000; mean 12-month PD: model 0.3817%, forward 0.3261%
```
</details>

**Explained.** The forward PD is *lower* on average (0.326% vs 0.382%), because the base (0.83) and upside (0.55) year-1 multipliers are below 1
and the capped downside is only 1.03.

#### Cell 37 · markdown

> SICR on the forward PD (used) next to the model-PD result (sensitivity).

#### Cell 38 · code

```python
# SICR on the forward PD (used) next to the model-PD result (sensitivity)
forward_quantitative = ((live_snapshots["pd_12m_forward"] / live_snapshots["pd_12m_origination"] > CHOSEN_M)
                        & (live_snapshots["pd_12m_forward"] - live_snapshots["pd_12m_origination"] >= ABSOLUTE_FLOOR))
live_snapshots["stage_2_model_pd"] = live_snapshots["stage_2"]
live_snapshots["stage_2"] = forward_quantitative | live_snapshots["backstop_30dpd"] | live_snapshots["forbearance_flag"]
live_snapshots["sicr_reason"] = np.select([live_snapshots["backstop_30dpd"], live_snapshots["forbearance_flag"], forward_quantitative],
                                          ["30 days past due", "forbearance", "PD increase"], default="none")
pd.crosstab(live_snapshots["stage_2_model_pd"], live_snapshots["stage_2"], rownames=["stage 2, model PD"], colnames=["stage 2, forward PD"])
```

<details><summary>Output on the full data</summary>

```text
stage 2, forward PD   False  True 
stage 2, model PD                 
False                650708      0
True                   4756  22282
```
</details>

**Explained.** A crosstab of model-PD stage 2 against forward-PD stage 2. 4,756 snapshots (over both dates) leave stage 2 and none enter. Applying
the forward-looking information therefore *reduces* stage 2.

That is a direct consequence of the capped multipliers, and it is the kind of counter-intuitive outcome a validator should challenge:
the uncapped downside would have raised it.

#### Cell 39 · markdown

> Stage per live loan: 3 if in default, else the forward-looking SICR rule on the snapshot of that month.

#### Cell 40 · code

```python
# Stage per live loan: 3 if in default, else the forward-looking SICR rule on the snapshot of that month
keep = ["loan_id", "period_month", "pd_12m", "pd_12m_forward", "pd_12m_origination", "stage_2", "stage_2_model_pd", "sicr_reason"]
staged = live.merge(live_snapshots[keep], left_on=["loan_id", "reporting_month"], right_on=["loan_id", "period_month"], how="left")
staged["stage"] = np.where(staged["in_default"], 3, np.where(staged["stage_2"] == True, 2, 1))  # noqa: E712 (missing = stage 1)
staged["stage_model_pd"] = np.where(staged["in_default"], 3, np.where(staged["stage_2_model_pd"] == True, 2, 1))  # noqa: E712
staged.loc[staged["in_default"], "sicr_reason"] = "in default"
unstaged = int((~staged["in_default"] & staged["pd_12m"].isna()).sum())
print(f"Performing live loans without a PD snapshot (XX status that month): {unstaged}")
staged.pivot_table(index="stage", columns="reporting_month", values="loan_id", aggfunc="count")
```

<details><summary>Output on the full data</summary>

```text
Performing live loans without a PD snapshot (XX status that month): 4444

reporting_month  2026-05-01  2026-06-01
stage                                  
1                    329921      329987
2                     11037       11245
3                      2510        2537
```
</details>

**Explained.** The stage per loan is:
- 3 if in default;
- 2 if `stage_2 == True`;
- otherwise 1.

The `== True` comparison is deliberate. A loan with no PD snapshot has `NaN`, which must not count as stage 2, so it falls to stage 1.

At T there are **2,160 performing loans with no 12-month PD** (mostly loans 0–2 months on book). They land in stage 1 by default.
That is reasonable (a new loan cannot have deteriorated since origination), but it is an implicit rule. An open item is to make it an
explicit rule with its own line in the staging policy.

#### Cell 41 · markdown

> Stage mix at T: loans and balance per stage.

#### Cell 42 · code

```python
# Stage mix at T: loans and balance per stage
at_T = staged[staged["reporting_month"] == T]
stage_mix = at_T.groupby("stage").agg(loans=("loan_id", "count"), balance=("current_upb", "sum")).reset_index()
stage_mix["loan_share"] = stage_mix["loans"] / stage_mix["loans"].sum()
stage_mix["balance_share"] = stage_mix["balance"] / stage_mix["balance"].sum()
reasons = at_T[at_T["stage"] == 2]["sicr_reason"].value_counts()
print("Stage 2 reasons at T:", reasons.to_dict())
stage_mix.round(4)
```

<details><summary>Output on the full data</summary>

```text
Stage 2 reasons at T: {'PD increase': 7149, '30 days past due': 3992, 'forbearance': 104}

   stage   loans       balance  loan_share  balance_share
0      1  329987  8.301637e+10      0.9599         0.9601
1      2   11245  2.797826e+09      0.0327         0.0324
2      3    2537  6.530839e+08      0.0074         0.0076
```
</details>

**Explained.** The stage mix at T by loans and balance. Stage 2 has 11,245 loans ($2.80bn, 3.2% of balance); stage 3 has 2,537 loans ($0.65bn,
0.8%). The reasons for stage 2: PD increase 64%, 30 DPD 35%, forbearance 1%.

#### Cell 43 · markdown

> Chart: stage mix at T by balance, and the reasons loans are in stage 2.

#### Cell 44 · code

```python
# Chart: stage mix at T by balance, and the reasons loans are in stage 2
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
stage_colors = {1: COLORS[2], 2: COLORS[3], 3: COLORS[7]}
axes[0].bar(stage_mix["stage"].astype(str), stage_mix["balance_share"] * 100, color=[stage_colors[s] for s in stage_mix["stage"]])
for row in stage_mix.itertuples():
    axes[0].text(str(row.stage), row.balance_share * 100 + 1, f"{row.balance_share:.1%}\n{row.loans:,} loans", ha="center", fontsize=8)
axes[0].set_xlabel("Stage")
axes[0].set_ylabel("Live balance at T (%)")
axes[1].barh(reasons.index, reasons.values, color=COLORS[3])
axes[1].set_xlabel("Stage 2 loans at T (count)")
fig.suptitle(f"At T, {1 - stage_mix.loc[stage_mix['stage'] == 1, 'balance_share'].sum():.1%} of the balance needs lifetime loss (stage 2 or 3)",
             x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "stage_mix.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Balance share by stage, and a bar of stage 2 reasons.

#### Cell 45 · markdown

> ### Migration from T - 1 to T
>
> Rows: stage at T - 1. Columns: stage at T, or **left** if the loan paid off or left the data in between.
> Most loans stay put; the off-diagonal cells are what move the allowance from one month to the next (4.02 explains the movement in dollars).

**Explained.** **The migration matrix** is the monthly IFRS 9 disclosure table, and the bridge for the allowance movement.

#### Cell 46 · code

```python
# Migration matrix T - 1 -> T (loan counts)
before = staged[staged["reporting_month"] == T - pd.DateOffset(months=1)][["loan_id", "stage"]].rename(columns={"stage": "stage_before"})
after = staged[staged["reporting_month"] == T][["loan_id", "stage"]].rename(columns={"stage": "stage_after"})
migration = before.merge(after, on="loan_id", how="outer")
migration["stage_before"] = migration["stage_before"].map({1: "1", 2: "2", 3: "3"}).fillna("new")
migration["stage_after"] = migration["stage_after"].map({1: "1", 2: "2", 3: "3"}).fillna("left")
migration_matrix = pd.crosstab(migration["stage_before"], migration["stage_after"])
migration_matrix
```

<details><summary>Output on the full data</summary>

```text
stage_after        1     2     3  left
stage_before                          
1             326311  1328     0  2282
2                930  9810   196   101
3                 24   107  2341    38
new             2722     0     0     0
```
</details>

**Explained.** An outer join of the two months' stages:
- "new" = not live at T − 1 (new originations entering the sample);
- "left" = no longer live at T (paid off, sold, or liquidated).

1,328 loans moved 1 → 2, 930 cured 2 → 1, and 196 defaulted from stage 2. **0 loans went straight from stage 1 to stage 3 this
month**, a good sign for the SICR rule.

#### Cell 47 · markdown

> ### Sensitivity: staging on the model PD
>
> The reported stages use the forward-looking (scenario-weighted) PD. How different would stage 2 be at T with the model PD alone?

#### Cell 48 · code

```python
# Stage 2 at T: forward PD (reported) vs model PD (sensitivity), loans and balance
stage_2_forward = at_T["stage"] == 2
stage_2_model = at_T["stage_model_pd"] == 2
print(f"Stage 2 at T with the forward PD: {int(stage_2_forward.sum()):,} loans, ${at_T.loc[stage_2_forward, 'current_upb'].sum():,.0f}")
print(f"Stage 2 at T with the model PD:   {int(stage_2_model.sum()):,} loans, ${at_T.loc[stage_2_model, 'current_upb'].sum():,.0f}")
```

<details><summary>Output on the full data</summary>

```text
Stage 2 at T with the forward PD: 11,245 loans, $2,797,826,034
Stage 2 at T with the model PD:   13,668 loans, $3,303,268,911
```
</details>

**Explained.** Model-PD staging would put 13,668 loans ($3.30bn) in stage 2, against 11,245 ($2.80bn) reported. That is a 2,423-loan, $0.5bn
sensitivity.

#### Cell 49 · markdown

> ## 5. Checks

#### Cell 50 · code

```python
# Check 1: every live loan has exactly one stage at each date, and every stage 3 loan is really inside a default episode
duplicates = int(staged.duplicated(["loan_id", "reporting_month"]).sum())
stage_3_not_default = int(((staged["stage"] == 3) & ~staged["in_default"]).sum())
default_not_stage_3 = int((staged["in_default"] & (staged["stage"] != 3)).sum())

print(f"Duplicate stages: {duplicates}; stage 3 not in default: {stage_3_not_default}; in default not stage 3: {default_not_stage_3}")
passed = duplicates == 0 and stage_3_not_default == 0 and default_not_stage_3 == 0
check_results.append(["one stage per loan, stage 3 = default", "0 / 0 / 0", f"{duplicates} / {stage_3_not_default} / {default_not_stage_3}", passed])
assert passed, "Staging is inconsistent"
```

<details><summary>Output on the full data</summary>

```text
Duplicate stages: 0; stage 3 not in default: 0; in default not stage 3: 0
```
</details>

**Explained.** Every live loan has one stage per date; stage 3 exactly equals "in an open default episode".

#### Cell 51 · markdown

> Check 2: the backstops always win (no 30+ dpd or forbearance snapshot is left in stage 1).

#### Cell 52 · code

```python
# Check 2: the backstops always win (no 30+ dpd or forbearance snapshot is left in stage 1)
backstop_in_stage_1 = int(((snapshots["backstop_30dpd"] | snapshots["forbearance_flag"]) & ~snapshots["stage_2"]).sum())

print(f"Snapshots 30+ dpd or in forbearance but not in stage 2: expected 0, got {backstop_in_stage_1}")
check_results.append(["backstops always apply", 0, backstop_in_stage_1, backstop_in_stage_1 == 0])
assert backstop_in_stage_1 == 0, "A backstop was not applied"
```

<details><summary>Output on the full data</summary>

```text
Snapshots 30+ dpd or in forbearance but not in stage 2: expected 0, got 0
```
</details>

**Explained.** The backstops always win: no 30+ DPD or forbearance snapshot is left in stage 1.

#### Cell 53 · markdown

> Check 3: capture falls (or stays) as M rises, on both samples (a higher bar can never catch more).

#### Cell 54 · code

```python
# Check 3: capture falls (or stays) as M rises, on both samples (a higher bar can never catch more)
rising = 0
for role in ["train", "test"]:
    captures = tradeoff[tradeoff["role"] == role].sort_values("multiplier")["capture"].to_numpy()
    rising = rising + int((np.diff(captures) > 1e-12).sum())

print(f"Places where capture rises with M: expected 0, got {rising}")
check_results.append(["capture monotone in M", 0, rising, rising == 0])
assert rising == 0, "Capture is not monotone in the multiplier"
```

<details><summary>Output on the full data</summary>

```text
Places where capture rises with M: expected 0, got 0
```
</details>

**Explained.** A logical property: capture cannot rise as $M$ rises (a stricter test cannot catch more).

#### Cell 55 · markdown

> ## 6. Save

#### Cell 56 · code

```python
# Save the result tables (ECL reads the staged live book and the rule)
staged_out = staged[["loan_id", "reporting_month", "current_upb", "stage", "sicr_reason", "pd_12m", "pd_12m_forward", "pd_12m_origination", "stage_model_pd"]]
con.sql("CREATE TABLE staged_live_book AS SELECT * FROM staged_out ORDER BY reporting_month, loan_id")
con.sql("CREATE TABLE threshold_tradeoff AS SELECT * FROM tradeoff")
con.sql("CREATE TABLE lead_times AS SELECT * FROM lead_times")
migration_out = migration_matrix.reset_index()
con.sql("CREATE TABLE migration_matrix AS SELECT * FROM migration_out")
con.sql(f"CREATE TABLE sicr_rule AS SELECT {CHOSEN_M} AS multiplier, {ABSOLUTE_FLOOR} AS absolute_floor, {TARGET_CAPTURE} AS target_capture")
con.sql("CREATE TABLE seasoning_curve AS SELECT * FROM seasoning")
con.sql("CREATE TABLE run_info AS SELECT * FROM eda.run_info")
con.unregister("test_snapshots")

expected_tables = ["lead_times", "migration_matrix", "run_info", "seasoning_curve", "sicr_rule", "staged_live_book", "threshold_tradeoff"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())
print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['lead_times', 'migration_matrix', 'run_info', 'seasoning_curve', 'sicr_rule', 'staged_live_book', 'threshold_tradeoff']
Actual tables:   ['lead_times', 'migration_matrix', 'run_info', 'seasoning_curve', 'sicr_rule', 'staged_live_book', 'threshold_tradeoff']
```
</details>

**Explained.** `staged_live_book` is the table 4.02 reads; `sicr_rule` records $M$, the floor and the target.

#### Cell 57 · markdown

> All check results in one table.

#### Cell 58 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 4 of 4

                                   check  \
0  one stage per loan, stage 3 = default   
1                 backstops always apply   
2                  capture monotone in M   
3                           saved tables   

                                            expected  \
0                                          0 / 0 / 0   
1                                                  0   
2                                                  0   
3  [lead_times, migration_matrix, run_info, seaso...   

                                              actual  passed  
0                                          0 / 0 / 0    True  
1                                                  0    True  
2                                                  0    True  
3  [lead_times, migration_matrix, run_info, seaso...    True
```
</details>

**Explained.** 4 of 4 checks passed.

#### Cell 59 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 60 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\staging.duckdb
Run time: 0.3 minutes
```
</details>

## What to take away

- SICR is a relative PD test (×4 versus an age-matched origination PD, plus a 10 bp floor) together with the 30 DPD and forbearance
  backstops.
- Age-matching matters: mortgage risk peaks in years 2–4, so a flat origination reference would push loans into stage 2 for ageing.
- With $M$ = 4, 3.2% of the book is in stage 2 and it holds 59% of next-year defaults, with a median 8 months of warning. 15% are
  missed.
- Using the forward PD reduces stage 2 by about 2,400 loans, because the capped scenario multipliers sit below 1. This is worth
  challenging in validation.


---

# 4.02 ECL

*Notebook:* `notebooks/4_ifrs9_ecl/02_ecl.ipynb` · 71 cells

**What this notebook is for.** Everything before this notebook was a component. This notebook assembles them into the number that
goes on the balance sheet: the **loss allowance**. For each live loan, each scenario and each future month:

$$\text{ECL}_{i,s} = \sum_{m=1}^{H_i} \text{PD}_{i,s}(m)\;\times\;\text{LGD}_{i,s}\;\times\;\text{EAD}_i(m)\;\times\;(1+r_i/1200)^{-m}$$

- $H_i$ is 12 months for stage 1 and the remaining term for stage 2.
- $\text{PD}_{i,s}(m)$ is the **marginal** (unconditional) PD of month $m$ from the production chain (3.03). It is scaled to the loan's
  own 12-month PD (3.02) and multiplied by the scenario multiplier (3.04).
- LGD comes from the scenario LTV band (3.05), EAD is the contractual schedule (3.06), and discounting uses the effective interest
  rate (≈ the contract rate).
- Stage 3 loans: ECL = balance × LGD (default has already happened).

The probability-weighted ECL is $\sum_s w_s\,\text{ECL}_{i,s}$. The **reported allowance** adds the post-model adjustment (PMA) for the
part of the downside that lies beyond the macro model's fitted range.

**Full-data headline results at T (June 2026).**

| Stage | Loans | Balance | Model ECL | Coverage | PMA | Reported |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 329,987 | $83.0bn | $2.20m | 0.003% | $6.48m | $8.68m |
| 2 | 11,245 | $2.80bn | $10.10m | 0.36% | $9.15m | $19.25m |
| 3 | 2,537 | $0.65bn | $16.46m | 2.52% | $0 | $16.46m |
| **Total** | 343,769 | $86.5bn | **$28.76m** | 0.033% | **$15.63m** | **$44.39m** (0.051%) |

The downside model ECL is 2.3× base ($50.5m against $21.8m). The month's movement is +$0.51m, and it reconciles to the cent. A
hand-computed loan matches the pipeline exactly. All 6 checks pass. Run time 57 minutes (the monthly grid has 43 million rows).

## Cell by cell

#### Cell 1 · markdown

> # 4.02 Expected credit loss
>
> **Question:** how big is the loss allowance at T, and why did it move since last month?
>
> This is where every earlier notebook comes together. For each live loan, each scenario and each month $m$ ahead:
>
> $$\text{ECL} = \sum_{m=1}^{H} \text{PD}_m \times \text{LGD} \times \text{EAD}_m \times \text{DF}_m$$
>
> | Piece | Source | Meaning |
> | --- | --- | --- |
> | $\text{PD}_m$ | 3.02, 3.03, 3.04 | chance the loan defaults **in** month $m$ (not before), under the scenario |
> | LGD | 3.05 | share of the balance lost if it defaults, cures included, at the scenario's house prices |
> | $\text{EAD}_m$ | 3.06 | balance outstanding if it defaults in month $m$ |
> | $\text{DF}_m$ | contract rate | $(1 + r/1200)^{-m}$: a loss in 3 years is worth less today |
> | $H$ | 4.01 | 12 months for stage 1, the remaining term for stage 2 |
>
> Stage 3 loans have already defaulted: their ECL is simply balance × LGD.
> The reported allowance is the **probability-weighted** average of the three scenario ECLs.

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
import numpy as np
import pandas as pd

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: input databases (one per earlier notebook) and outputs
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"
DB_FOLDER = PROJECT / "data/db"

INPUTS = {"eda": "eda", "staging": "staging", "pd_lifetime": "pd_lifetime",
          "scenarios": "scenarios", "lgd": "lgd", "ead": "ead"}
DB_FILE = DB_FOLDER / "ecl.duckdb"
TMP_DB_FILE = DB_FOLDER / "ecl.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/ecl"

MAX_MONTHS = 480          # longest remaining term we model (40 years)
LTV_EDGES = [80, 100]     # same LTV bands as 3.05

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** `INPUTS` maps aliases to the six upstream databases. `MAX_MONTHS = 480` and `LTV_EDGES` (the same bands as 3.05).

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database; attach every input read-only
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
for alias, name in INPUTS.items():
    con.execute(f"ATTACH '{DB_FOLDER / (name + '.duckdb')}' AS {alias} (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM eda.run_info").fetchall()[0][0])
T_BEFORE = T - pd.DateOffset(months=1)
print(f"Reporting dates: {T_BEFORE:%Y-%m} (previous) and {T:%Y-%m} (current)")
```

<details><summary>Output on the full data</summary>

```text
Reporting dates: 2026-05 (previous) and 2026-06 (current)
```
</details>

**Explained.** Both reporting dates, T − 1 (May 2026) and T (June 2026), are computed so the month's movement can be explained.

#### Cell 9 · markdown

> ## 2. Loan inputs at each reporting date
>
> From 4.01 we take each loan's stage, balance and 12-month PD; from the loan file its rate, remaining term, current LTV
> (Freddie's estimate, or the original LTV where none is published) and its **state** that month, which picks its row of the
> lifetime term structure from 3.03.

**Explained.** The **state** (current / 30 / 60 / forbearance) selects which row of the lifetime term structure a loan follows.

#### Cell 10 · code

```python
# One row per live loan and reporting date
con.sql('''
    CREATE TEMP TABLE ecl_inputs AS
    SELECT s.loan_id, s.reporting_month, s.stage, s.current_upb, s.pd_12m,
           m.current_interest_rate AS rate,
           greatest(least(m.remaining_months, 480), 1) AS months_left,
           coalesce(nullif(m.estimated_ltv, 999), l.orig_ltv) AS ltv,
           CASE WHEN m.is_forbearance THEN '5 forbearance'
                WHEN m.delinquency_status = '01' THEN '2 30 dpd'
                WHEN m.delinquency_status = '02' THEN '3 60 dpd'
                ELSE '1 current' END AS state
    FROM staging.staged_live_book AS s
    JOIN eda.loan_months AS m ON m.loan_id = s.loan_id AND m.period_month = s.reporting_month
    JOIN eda.loans AS l ON l.loan_id = s.loan_id
''')
con.sql("SELECT reporting_month, stage, count(*) AS loans, round(sum(current_upb)) AS balance_usd FROM ecl_inputs GROUP BY ALL ORDER BY ALL").df()
```

<details><summary>Output on the full data</summary>

```text
reporting_month  stage   loans   balance_usd
0      2026-05-01      1  329921  8.297448e+10
1      2026-05-01      2   11037  2.746325e+09
2      2026-05-01      3    2510  6.438558e+08
3      2026-06-01      1  329987  8.301637e+10
4      2026-06-01      2   11245  2.797826e+09
5      2026-06-01      3    2537  6.530839e+08
```
</details>

**Explained.** One row per live loan and date:
- `greatest(least(remaining, 480), 1)` keeps the horizon in [1, 480];
- LTV falls back to the origination LTV where Freddie publishes none.

The stage counts match 4.01.

#### Cell 11 · markdown

> ### PD: loan-level level, term-structure shape
>
> The 12-month model (3.02) ranks loans individually; the Markov chain (3.03) gives the **shape** of risk over time but only by state.
> We combine them: each loan's monthly PDs are the term structure of its state, scaled so that its first 12 months add up to its own 12-month PD.
>
> $$\text{PD}_m^{\text{loan}} = \text{PD}_m^{\text{state}} \times \frac{\text{PD}^{12m}_{\text{loan}}}{\sum_{j=1}^{12}\text{PD}_j^{\text{state}}}$$
>
> Loans without a 12-month PD (status not reported that month) keep the term structure of their state (scale 1).
> The term structure's monthly PDs are already *unconditional*: they allow for the chance the loan prepays or defaults earlier.

**Explained.** **Combining two PD models.** The 12-month PD ranks individual loans; the chain describes the shape over time, but only per state. The
scaling keeps the shape and sets the level: each loan's first 12 monthly PDs add up to its own 12-month PD.

The marginal PDs from the chain are *unconditional*: they already allow for the loan prepaying or defaulting earlier. That is why the
sum needs no separate survival term.

#### Cell 12 · code

```python
# Scale factor per loan: own 12-month PD / its state's 12-month PD
first_year = con.sql("SELECT start_state AS state, cumulative_pd AS state_pd_12m FROM pd_lifetime.term_structure WHERE month = 12").df()
inputs = con.sql("SELECT * FROM ecl_inputs").df().merge(first_year, on="state", how="left")
inputs["pd_scale"] = (inputs["pd_12m"] / inputs["state_pd_12m"]).fillna(1.0)
print(f"Loans using the state PD (no 12-month PD): {int(inputs['pd_12m'].isna().sum() - (inputs['stage'] == 3).sum())}")
inputs.groupby("state")["pd_scale"].describe()[["count", "25%", "50%", "75%"]].round(3)
```

<details><summary>Output on the full data</summary>

```text
Loans using the state PD (no 12-month PD): 4444

                  count    25%    50%    75%
state                                       
1 current      677255.0  0.143  0.197  0.323
2 30 dpd         6572.0  0.633  0.900  1.124
3 60 dpd         1389.0  0.548  0.745  1.000
5 forbearance    2021.0  0.248  1.000  1.000
```
</details>

**Explained.** `pd_scale` = own 12-month PD / the state's 12-month PD. For current loans the median scale is 0.20: the typical current loan is far
safer than the state average, which the rare risky loans dominate. 4,444 rows without a 12-month PD keep scale 1. They are performing
loans without a snapshot (about 2,160 per date, mostly new loans 0–2 months on book).

#### Cell 13 · markdown

> ### LGD under each scenario
>
> LGD depends on equity, and equity depends on house prices. Under each scenario we lower every loan's equity by the deepest fall in
> house prices over the next 3 years (defaults cluster near the bottom), then read the LGD of the new LTV band from 3.05.
> Rising prices are **not** credited: a scenario's LTV never falls below today's.
>
> $$\text{LTV}_s = \text{LTV}_{\text{now}} \times \frac{\text{HPI}_0}{\min_{m \le 36} \text{HPI}_{s,m}}$$

**Explained.** **LGD under stress.** Defaults cluster near the bottom of a house-price fall, so each scenario uses the deepest trough over 3 years.

The asymmetry (rising prices are *not* credited) is deliberate prudence: it stops an upside scenario from lowering LGD below today's
equity position.

#### Cell 14 · code

```python
# House price trough per scenario relative to T (never above 1)
paths = con.sql("SELECT scenario, month, hpi FROM scenarios.scenario_paths WHERE month <= 36").df()
start_hpi = paths[paths["month"] == 0].set_index("scenario")["hpi"]
trough = (paths.groupby("scenario")["hpi"].min() / start_hpi).clip(upper=1.0).rename("hpi_trough_ratio").reset_index()
weights = con.sql("SELECT * FROM scenarios.scenario_weights").df()
trough = trough.merge(weights, on="scenario")
trough
```

<details><summary>Output on the full data</summary>

```text
scenario  hpi_trough_ratio  weight
0      base          1.000000    0.60
1  downside          0.840777    0.25
2    upside          1.000000    0.15
```
</details>

**Explained.** `clip(upper=1.0)`: base and upside have no trough below today (ratio 1). The downside trough is 0.84, a 16% fall.

#### Cell 15 · markdown

> LGD per band from 3.05; a band without training losses borrows the highest band LGD (conservative).

#### Cell 16 · code

```python
# LGD per band from 3.05; a band without training losses borrows the highest band LGD (conservative)
lgd_table = con.sql("SELECT ltv_band, lgd FROM lgd.lgd_by_band").df()
all_bands = pd.DataFrame({"ltv_band": ["1: <=80", "2: 81-100", "3: >100"]})
lgd_table = all_bands.merge(lgd_table, on="ltv_band", how="left")
lgd_table["borrowed"] = lgd_table["lgd"].isna()
lgd_table["lgd"] = lgd_table["lgd"].fillna(lgd_table["lgd"].max())
lgd_table
```

<details><summary>Output on the full data</summary>

```text
ltv_band       lgd  borrowed
0    1: <=80  0.012771     False
1  2: 81-100  0.023059     False
2    3: >100  0.136136     False
```
</details>

**Explained.** The band LGDs from 3.05: 1.28% / 2.31% / 13.6%. There is a fallback to the highest band if one were missing.

#### Cell 17 · markdown

> LGD per loan, reporting date and scenario.

#### Cell 18 · code

```python
# LGD per loan, reporting date and scenario
loan_lgd = inputs[["loan_id", "reporting_month", "ltv"]].merge(trough[["scenario", "hpi_trough_ratio"]], how="cross")
loan_lgd["scenario_ltv"] = loan_lgd["ltv"] / loan_lgd["hpi_trough_ratio"]
loan_lgd["ltv_band"] = pd.cut(loan_lgd["scenario_ltv"], [-1] + LTV_EDGES + [10_000], labels=all_bands["ltv_band"]).astype(str)
loan_lgd = loan_lgd.merge(lgd_table[["ltv_band", "lgd"]], on="ltv_band", how="left")
loan_lgd.pivot_table(index="ltv_band", columns="scenario", values="loan_id", aggfunc="count", fill_value=0)
```

<details><summary>Output on the full data</summary>

```text
scenario     base  downside  upside
ltv_band                           
1: <=80    618543    525015  618543
2: 81-100   66747    111037   66747
3: >100      1947     51185    1947
```
</details>

**Explained.** `merge(how="cross")` gives every loan × 3 scenarios. In the downside, 51,185 loan-dates move into the > 100% LTV band (base: 1,947).
That is where most of the downside's extra LGD comes from.

#### Cell 19 · markdown

> ### EAD
>
> 3.06 chose between the contractual schedule alone and the schedule times an uplift per horizon. We apply its choice:
> the uplift factor of month $m$ (months beyond 36 use month 36), or 1 if the schedule alone won.

**Explained.** EAD follows 3.06's pre-registered choice.

#### Cell 20 · code

```python
# Uplift factor per month ahead, following 3.06's choice
chosen_ead = con.sql("SELECT chosen_method FROM ead.method_choice").fetchall()[0][0]
uplift = con.sql("SELECT horizon, uplift_factor FROM ead.uplift_factors").df()
if not chosen_ead.startswith("B"):
    uplift["uplift_factor"] = 1.0
print(f"EAD method from 3.06: {chosen_ead}")
uplift[uplift["horizon"].isin([1, 12, 36])].round(4)
```

<details><summary>Output on the full data</summary>

```text
EAD method from 3.06: A: schedule

    horizon  uplift_factor
0         1            1.0
11       12            1.0
35       36            1.0
```
</details>

**Explained.** The chosen method is A (schedule), so all uplift factors are set to 1. The code still reads the table, so a different choice in 3.06
would flow through automatically.

#### Cell 21 · markdown

> ## 3. ECL per loan and scenario
>
> One row per loan, scenario and month ahead. The scheduled balance after $m$ payments is the annuity formula from 3.06.
> The multiplier of each month comes from 3.04: years 1-3 from the scenario, 1 after that. The **uncapped** multiplier
> (inputs not limited to the fitted range) gives a second ECL; the difference is the overlay.

**Explained.** Uncapped multipliers run alongside the capped ones, so the PMA is computed in the same pass.

#### Cell 22 · code

```python
# Monthly scenario multipliers (years 1-3 from 3.04, 1 after) and the per-loan inputs, as tables for SQL
month_grid = pd.DataFrame({"month": range(1, MAX_MONTHS + 1)})
month_grid["year"] = (month_grid["month"] - 1) // 12 + 1
yearly = con.sql("SELECT scenario, year, model_multiplier, uncapped_multiplier FROM scenarios.scenario_multipliers").df()
multipliers = month_grid.merge(weights[["scenario"]], how="cross").merge(yearly, on=["scenario", "year"], how="left").fillna(1.0)
con.register("multipliers", multipliers)
con.register("loan_lgd", loan_lgd[["loan_id", "reporting_month", "scenario", "lgd"]])
con.register("loan_inputs", inputs)
con.register("uplift", uplift)
multipliers.groupby(["scenario", "year"])["model_multiplier"].first().unstack().iloc[:, :4].round(3)
```

<details><summary>Output on the full data</summary>

```text
year          1      2      3    4
scenario                          
base      0.832  0.665  0.610  1.0
downside  1.026  1.026  1.026  1.0
upside    0.552  0.526  0.553  1.0
```
</details>

**Explained.** `register` exposes pandas DataFrames to DuckDB SQL by name. The multipliers per year: base 0.83 / 0.67 / 0.61, downside 1.03
throughout (capped), upside 0.55; 1 from year 4.

#### Cell 23 · markdown

> Monthly PD, EAD, LGD and discount factor for every performing loan, scenario and month ahead.

#### Cell 24 · code

```python
# Monthly PD, EAD, LGD and discount factor for every performing loan, scenario and month ahead
con.sql('''
    CREATE TEMP TABLE monthly_terms AS
    WITH grid AS (
        SELECT i.loan_id, i.reporting_month, i.stage, i.current_upb AS b, i.rate / 1200 AS r, i.months_left AS n,
               t.month, t.marginal_pd * i.pd_scale AS pd_month
        FROM loan_inputs AS i
        JOIN pd_lifetime.term_structure AS t ON t.start_state = i.state
         AND t.month <= CASE WHEN i.stage = 1 THEN least(12, i.months_left) ELSE i.months_left END
        WHERE i.stage < 3
    )
    SELECT g.loan_id, g.reporting_month, g.stage, x.scenario, g.month,
           g.pd_month * x.model_multiplier AS pd_model, g.pd_month * x.uncapped_multiplier AS pd_uncapped,
           greatest(CASE WHEN g.r = 0 THEN g.b * (1 - g.month / g.n)   -- 0% rate: equal instalments
                         ELSE g.b * pow(1 + g.r, g.month) - g.b * g.r / (1 - pow(1 + g.r, -g.n)) * (pow(1 + g.r, g.month) - 1) / g.r END, 0)
               * u.uplift_factor AS ead,
           pow(1 + g.r, -g.month) AS discount, l.lgd
    FROM grid AS g
    JOIN multipliers AS x ON x.month = g.month
    JOIN uplift AS u ON u.horizon = least(g.month, 36)
    JOIN loan_lgd AS l ON l.loan_id = g.loan_id AND l.reporting_month = g.reporting_month AND l.scenario = x.scenario
''')
con.sql("SELECT stage, count(*) AS rows, count(DISTINCT loan_id) AS loans, max(month) AS longest_horizon FROM monthly_terms GROUP BY 1").df()
```

<details><summary>Output on the full data</summary>

```text
stage      rows   loans  longest_horizon
0      1  23755263  333597               12
1      2  19197813   12472              480
```
</details>

**Explained.** **The core SQL.** The CTE `grid` joins each performing loan to its state's term structure, up to 12 months for stage 1 or its full
remaining term for stage 2. The outer query adds:
- the scenario multiplier;
- EAD from the annuity formula written in SQL (with a 0% branch);
- the discount factor $(1+r)^{-m}$;
- the loan's scenario LGD.

The result is 23.8 million stage 1 rows and 19.2 million stage 2 rows (12,472 stage 2 loans, up to 480 months each). This is why the
notebook takes about an hour.

#### Cell 25 · markdown

> If a loan's PDs over its horizon add up to more than 1 (possible for the riskiest stage 2 loans after scaling),
> we scale them down to 1: a loan cannot default with more than certainty.

**Explained.** A guard for the riskiest loans: if the scaled marginal PDs add up to more than 1, the loan's loss is normalised by the total PD.

#### Cell 26 · code

```python
# ECL per loan and scenario: performing loans from the monthly terms, stage 3 as balance x LGD
con.sql('''
    CREATE TEMP TABLE loan_ecl AS
    SELECT loan_id, reporting_month, stage, scenario,
           sum(pd_model * lgd * ead * discount) / greatest(sum(pd_model), 1)          AS ecl,
           sum(pd_uncapped * lgd * ead * discount) / greatest(sum(pd_uncapped), 1)    AS ecl_uncapped,
           least(sum(pd_model), 1) AS pd_horizon
    FROM monthly_terms
    GROUP BY ALL
    UNION ALL
    SELECT i.loan_id, i.reporting_month, i.stage, l.scenario, i.current_upb * l.lgd, i.current_upb * l.lgd, 1.0
    FROM loan_inputs AS i
    JOIN loan_lgd AS l ON l.loan_id = i.loan_id AND l.reporting_month = i.reporting_month
    WHERE i.stage = 3
''')
loan_ecl = con.sql("SELECT * FROM loan_ecl").df().merge(weights, on="scenario")
loan_ecl.groupby(["reporting_month", "scenario"])["ecl"].sum().unstack().round(0)
```

<details><summary>Output on the full data</summary>

```text
scenario               base    downside      upside
reporting_month                                    
2026-05-01       21499186.0  49400240.0  20000386.0
2026-06-01       21821154.0  50502407.0  20257466.0
```
</details>

**Explained.** `sum(PD × LGD × EAD × DF) / greatest(sum(PD), 1)` is the loan-scenario ECL; the denominator applies the guard above. Stage 3 is added
with `UNION ALL` as balance × LGD.

ECL at T by scenario: base $21.8m, downside **$50.5m**, upside $20.3m.

#### Cell 27 · markdown

> Probability-weighted ECL per loan (and the uncapped version for the overlay).

#### Cell 28 · code

```python
# Probability-weighted ECL per loan (and the uncapped version for the overlay)
loan_ecl["weighted_ecl"] = loan_ecl["ecl"] * loan_ecl["weight"]
loan_ecl["weighted_uncapped"] = loan_ecl["ecl_uncapped"] * loan_ecl["weight"]
weighted = loan_ecl.groupby(["loan_id", "reporting_month", "stage"])[["weighted_ecl", "weighted_uncapped"]].sum().reset_index()
weighted = weighted.rename(columns={"weighted_ecl": "ecl", "weighted_uncapped": "ecl_uncapped"})
weighted = weighted.merge(inputs[["loan_id", "reporting_month", "current_upb"]], on=["loan_id", "reporting_month"])
weighted["coverage"] = weighted["ecl"] / weighted["current_upb"]
weighted.groupby("reporting_month")[["ecl", "ecl_uncapped", "current_upb"]].sum().round(0)
```

<details><summary>Output on the full data</summary>

```text
ecl  ecl_uncapped   current_upb
reporting_month                                        
2026-05-01       28249629.0    43527556.0  8.636466e+10
2026-06-01       28756914.0    44386739.0  8.646728e+10
```
</details>

**Explained.** Weighting per loan: the sum over scenarios of weight × ECL. The weighted total is $28.76m at T. The uncapped total is $44.39m.

#### Cell 29 · markdown

> ## 4. The allowance at T
>
> **Coverage** = ECL / balance: the share of the balance set aside. It should rise steeply from stage 1 to stage 3.

**Explained.** **Coverage** = allowance / balance, the ratio banks disclose by stage.

#### Cell 30 · code

```python
# ECL, balance and coverage by stage at T
at_T = weighted[weighted["reporting_month"] == T]
by_stage = at_T.groupby("stage").agg(loans=("loan_id", "count"), balance=("current_upb", "sum"), ecl=("ecl", "sum")).reset_index()
total_row = pd.DataFrame({"stage": ["total"], "loans": [by_stage["loans"].sum()], "balance": [by_stage["balance"].sum()], "ecl": [by_stage["ecl"].sum()]})
by_stage = pd.concat([by_stage.astype({"stage": str}), total_row], ignore_index=True)
by_stage["coverage_pct"] = by_stage["ecl"] / by_stage["balance"] * 100
by_stage.to_csv(OUTPUT_FOLDER / "ecl_by_stage.csv", index=False)
by_stage.round(3)
```

<details><summary>Output on the full data</summary>

```text
stage   loans       balance           ecl  coverage_pct
0      1  329987  8.301637e+10  2.199598e+06         0.003
1      2   11245  2.797826e+09  1.010112e+07         0.361
2      3    2537  6.530839e+08  1.645619e+07         2.520
3  total  343769  8.646728e+10  2.875691e+07         0.033
```
</details>

**Explained.** Coverage: 0.003% / 0.36% / 2.52%. These are very low, as expected for prime US conforming mortgages with strong equity: most defaults
cure, and losses on liquidation are about 20%.

Compare stage 3: 2.5% coverage on defaulted loans would look tiny for a UK lender. It reflects 3.05's finding that a default here
leads to a loss only 7–16% of the time at moderate LTV.

#### Cell 31 · markdown

> Chart: balance share and ECL share by stage at T, with coverage labels.

#### Cell 32 · code

```python
# Chart: balance share and ECL share by stage at T, with coverage labels
stages = by_stage[by_stage["stage"] != "total"]
stage_colors = [COLORS[2], COLORS[3], COLORS[7]]
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
axes[0].bar(stages["stage"].astype(str), stages["balance"] / stages["balance"].sum() * 100, color=stage_colors)
axes[0].set_ylabel("Share of live balance at T (%)")
axes[1].bar(stages["stage"].astype(str), stages["ecl"] / stages["ecl"].sum() * 100, color=stage_colors)
axes[1].set_ylabel("Share of ECL at T (%)")
for position, row in enumerate(stages.itertuples()):
    axes[1].text(position, row.ecl / stages["ecl"].sum() * 100 + 1, f"coverage {row.coverage_pct:.2f}%", ha="center", fontsize=8)
for ax in axes:
    ax.set_xlabel("Stage")
total_coverage = by_stage.loc[by_stage["stage"] == "total", "coverage_pct"].iloc[0]
fig.suptitle(f"Allowance at T: ${by_stage['ecl'].iloc[-1]:,.0f} ({total_coverage:.2f}% of balance)", x=0.01, ha="left", fontweight="bold")
fig.savefig(OUTPUT_FOLDER / "ecl_by_stage.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Balance share against ECL share by stage. Stage 3 holds 0.8% of balance but 57% of model ECL.

#### Cell 33 · markdown

> **Takeaway:** a few stage 2 and 3 loans carry a share of the allowance far above their share of the balance. That concentration
> is why the SICR rule (4.01) and the stage 3 LGD (3.05) are the two numbers an auditor tests first.

**Explained.** That concentration explains why auditors test the SICR rule and the stage 3 LGD first.

#### Cell 34 · code

```python
# ECL at T under each scenario, probability-weighted, and the overlay from extrapolation
scenario_T = loan_ecl[loan_ecl["reporting_month"] == T].groupby("scenario")[["ecl", "ecl_uncapped"]].sum()
scenario_T = scenario_T.reindex(weights["scenario"])
scenario_T.loc["weighted"] = at_T[["ecl", "ecl_uncapped"]].sum()
scenario_T["overlay"] = scenario_T["ecl_uncapped"] - scenario_T["ecl"]
scenario_T.to_csv(OUTPUT_FOLDER / "ecl_by_scenario.csv")
scenario_T.round(0)
```

<details><summary>Output on the full data</summary>

```text
ecl  ecl_uncapped     overlay
scenario                                      
base      21821154.0    21771208.0    -49946.0
upside    20257466.0    19961560.0   -295907.0
downside  50502407.0   113319123.0  62816715.0
weighted  28756914.0    44386739.0  15629825.0
```
</details>

**Explained.** Per scenario, model and uncapped ECL, and the overlay. The downside overlay alone is $62.8m (uncapped $113.3m against capped
$50.5m). Weighted at 25%, it contributes $15.7m. In base and upside, the uncapped ECL is slightly *lower* (negative overlay): their
house-price growth is extrapolated in the favourable direction.

#### Cell 35 · markdown

> Chart: ECL at T by scenario (model) with the overlay stacked on top.

#### Cell 36 · code

```python
# Chart: ECL at T by scenario (model) with the overlay stacked on top
fig, ax = plt.subplots(figsize=(8, 4.5))
labels = scenario_T.index.tolist()
ax.bar(labels, scenario_T["ecl"], color=[COLORS[0]] * (len(labels) - 1) + [COLORS[1]], label="model ECL")
ax.bar(labels, scenario_T["overlay"], bottom=scenario_T["ecl"], color="#c2c2c2", hatch="//", edgecolor="white", label="overlay (beyond fitted range)")
ax.set_xlabel("Scenario")
ax.set_ylabel("ECL at T (USD)")
downside_ratio = scenario_T.loc["downside", "ecl"] / scenario_T.loc["base", "ecl"]
ax.set_title(f"The downside ECL is {downside_ratio:.2f}x base; weighting adds {scenario_T.loc['weighted', 'ecl'] / scenario_T.loc['base', 'ecl'] - 1:+.1%} to base")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "ecl_by_scenario.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Stacked bars: model ECL with the hatched overlay on top.

#### Cell 37 · markdown

> The weighted ECL sits above base because losses are **non-linear** in the economy: a bad scenario adds more loss than a good one removes.
> This is why IFRS 9 asks for several weighted scenarios rather than one central forecast.

**Explained.** **Non-linearity, made concrete.** Base $21.8m, upside $20.3m (−$1.6m), downside $50.5m (+$28.7m). The good scenario saves far less
than the bad one costs, so the weighted $28.8m is 32% above base. A single central-scenario ECL would understate the allowance by that
much. That is the reason IFRS 9 (5.5.17(a)) requires an unbiased, probability-weighted amount.

#### Cell 38 · markdown

> ### The reported allowance: model ECL plus a post-model adjustment
>
> The model caps each scenario's economy at the range the macro sensitivity was fitted on (3.04). The downside scenario goes beyond
> that range, so the capped model understates it; the uncapped calculation shows by how much. Leaving that gap out of the books would
> mean reporting a number we know is too low; putting it into the model would mean trusting an extrapolation. The standard answer is a
> **post-model adjustment (PMA)**: book the difference on top of the model ECL, show it separately, and review it every period.
>
> $$\text{reported allowance} = \underbrace{\textstyle\sum_s w_s\,\text{ECL}_s^{\text{model}}}_{\text{model ECL}}
> + \underbrace{\textstyle\sum_s w_s\,\big(\text{ECL}_s^{\text{uncapped}} - \text{ECL}_s^{\text{model}}\big)}_{\text{PMA}}$$

**Explained.** **PMA governance in one paragraph.** A PMA is acceptable only if it is:
- tied to a known model limitation;
- sized by a stated method;
- shown separately;
- reviewed each period.

Here the limitation is the narrow fitted range of the macro sensitivity, and the method is the uncapped minus capped ECL.

#### Cell 39 · code

```python
# Reported allowance at T by stage: model ECL, PMA and the total, with coverage on balance
reported = at_T.groupby("stage").agg(loans=("loan_id", "count"), balance=("current_upb", "sum"),
                                     model_ecl=("ecl", "sum"), uncapped_ecl=("ecl_uncapped", "sum")).reset_index()
reported["pma"] = reported["uncapped_ecl"] - reported["model_ecl"]
reported["reported_allowance"] = reported["model_ecl"] + reported["pma"]
reported = pd.concat([reported, pd.DataFrame([{"stage": "total", "loans": reported["loans"].sum(), "balance": reported["balance"].sum(),
                      "model_ecl": reported["model_ecl"].sum(), "uncapped_ecl": reported["uncapped_ecl"].sum(),
                      "pma": reported["pma"].sum(), "reported_allowance": reported["reported_allowance"].sum()}])], ignore_index=True)
reported["coverage_pct"] = reported["reported_allowance"] / reported["balance"] * 100
reported["pma_share_pct"] = reported["pma"] / reported["reported_allowance"] * 100
reported.drop(columns="uncapped_ecl").round(3)
```

<details><summary>Output on the full data</summary>

```text
stage   loans       balance     model_ecl           pma  \
0      1  329987  8.301637e+10  2.199598e+06  6.483502e+06   
1      2   11245  2.797826e+09  1.010112e+07  9.146324e+06   
2      3    2537  6.530839e+08  1.645619e+07  0.000000e+00   
3  total  343769  8.646728e+10  2.875691e+07  1.562983e+07   

   reported_allowance  coverage_pct  pma_share_pct  
0        8.683099e+06         0.010         74.668  
1        1.924745e+07         0.688         47.520  
2        1.645619e+07         2.520          0.000  
3        4.438674e+07         0.051         35.213
```
</details>

**Explained.** The reported allowance by stage (DEC-023, B3):

| Stage | Model ECL | PMA | PMA share of reported |
| --- | --- | --- | --- |
| 1 | $2.20m | $6.48m | **75%** |
| 2 | $10.10m | $9.15m | 48% |
| 3 | $16.46m | $0 | 0% |
| Total | $28.76m | $15.63m | 35% |

**Why the stage 1 PMA is so large (75%).** Stage 1 ECL covers only the next 12 months, which is exactly year 1 of the scenarios, where
the gap between the capped and uncapped downside multiplier is largest (1.03 against 7.15). Uncapped, the downside multiplies stage 1
year-1 PDs about 7-fold. Weighted at 25%, that roughly triples stage 1 ECL.

Stage 2 is diluted by the many lifetime months beyond year 3, where both multipliers are 1. Stage 3 has no PD to multiply, and its
downside LGD effect sits in the model already.

So the stage 1 PMA is not an error. It is the most direct exposure to the extrapolated year-1 shock. It also shows how sensitive the
reported number is to one log-linear extrapolation, which validation (5.08) should challenge.

#### Cell 40 · markdown

> Chart: reported allowance at T per stage, split into model ECL and PMA.

#### Cell 41 · code

```python
# Chart: reported allowance at T per stage, split into model ECL and PMA
rows = reported[reported["stage"] != "total"]
fig, ax = plt.subplots(figsize=(8, 4.5))
ax.bar(rows["stage"].astype(str), rows["model_ecl"], color=COLORS[0], label="model ECL")
ax.bar(rows["stage"].astype(str), rows["pma"], bottom=rows["model_ecl"], color="#c2c2c2", hatch="//", edgecolor="white", label="post-model adjustment")
total_row = reported[reported["stage"] == "total"].iloc[0]
ax.set_xlabel("Stage")
ax.set_ylabel("Allowance at T (USD)")
ax.set_title(f"Reported allowance ${total_row['reported_allowance']:,.0f}, of which {total_row['pma_share_pct']:.0f}% is the PMA")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "reported_allowance.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Model ECL and PMA stacked per stage.

#### Cell 42 · markdown

> **Takeaway:** the PMA lands where lifetime losses meet the downside scenario, so look for it in stage 2 above. A large PMA is a
> signal to extend the macro sensitivity's data (a deeper downturn in the fit sample), not a number to carry for ever; validation 5.08
> reviews its size.

**Explained.** The PMA should shrink when the macro sensitivity is re-estimated on data that includes a real downturn (for example, extending the
sample back to 2008, or using a deeper historical portfolio). It is not meant to be carried indefinitely.

#### Cell 43 · markdown

> ### One loan worked by hand
>
> To make sure the SQL above computes what the formula says, we take one stage 2 loan at T (the one with the median ECL; a stage 1
> loan if there is no stage 2) and redo its **base** scenario ECL step by step in plain pandas, from its raw inputs.

**Explained.** **Reproducibility by hand.** This is the ECL equivalent of a unit test. A reviewer can follow one loan through every formula without
reading the SQL.

#### Cell 44 · code

```python
# Pick the loan and show its inputs
stage_to_show = 2 if (at_T["stage"] == 2).any() else 1
candidates = at_T[at_T["stage"] == stage_to_show].sort_values("ecl").reset_index(drop=True)
example_id = candidates.loc[len(candidates) // 2, "loan_id"]
example = inputs[(inputs["loan_id"] == example_id) & (inputs["reporting_month"] == T)].iloc[0]
example_lgd = loan_lgd.query("loan_id == @example_id and reporting_month == @T and scenario == 'base'")["lgd"].iloc[0]
horizon = min(12, example["months_left"]) if example["stage"] == 1 else example["months_left"]
print(f"Loan {example_id}: stage {example['stage']}, balance ${example['current_upb']:,.2f}, rate {example['rate']}%, "
      f"{example['months_left']} months left, state {example['state']}, PD scale {example['pd_scale']:.3f}, base LGD {example_lgd:.4f}")
```

<details><summary>Output on the full data</summary>

```text
Loan F21Q40719434: stage 2, balance $480,918.22, rate 2.875%, 307 months left, state 5 forbearance, PD scale 0.186, base LGD 0.0128
```
</details>

**Explained.** The median-ECL stage 2 loan: $480,918, 2.875%, 307 months left, **in forbearance** (so it follows the forbearance row of the chain),
PD scale 0.186, base LGD 1.28%.

#### Cell 45 · markdown

> Month by month: PD x LGD x EAD x discount factor.

#### Cell 46 · code

```python
# Month by month: PD x LGD x EAD x discount factor
hand = con.sql(f"SELECT month, marginal_pd FROM pd_lifetime.term_structure WHERE start_state = '{example['state']}' AND month <= {horizon} ORDER BY month").df()
base_multipliers = multipliers[multipliers["scenario"] == "base"].set_index("month")["model_multiplier"]
i, n, b = example["rate"] / 1200, example["months_left"], example["current_upb"]
payment = b * i / (1 - (1 + i) ** (-n))
hand["pd"] = hand["marginal_pd"] * example["pd_scale"] * hand["month"].map(base_multipliers)
hand["ead"] = (b * (1 + i) ** hand["month"] - payment * ((1 + i) ** hand["month"] - 1) / i).clip(lower=0)
hand["ead"] = hand["ead"] * hand["month"].clip(upper=36).map(uplift.set_index("horizon")["uplift_factor"])
hand["discount"] = (1 + i) ** (-hand["month"])
hand["expected_loss"] = hand["pd"] * example_lgd * hand["ead"] * hand["discount"]
hand.head(6).round(6)
```

<details><summary>Output on the full data</summary>

```text
month  marginal_pd        pd            ead  discount  expected_loss
0      1     0.101281  0.015679  479856.023944  0.997610      95.853045
1      2     0.076261  0.011806  478791.283044  0.995225      71.841788
2      3     0.056689  0.008776  477723.991202  0.992847      53.157342
3      4     0.041775  0.006467  476654.142307  0.990474      38.991167
4      5     0.030618  0.004740  475581.730232  0.988106      28.444873
5      6     0.022373  0.003463  474506.748836  0.985745      20.688925
```
</details>

**Explained.** Month by month in pandas: marginal PD × scale × multiplier, annuity EAD, discount and loss. Month 1 PD is 1.57% (forbearance loans
default early or recover), and the first 6 months carry most of the loss.

#### Cell 47 · markdown

> Hand total vs the pipeline's base ECL for the same loan.

#### Cell 48 · code

```python
# Hand total vs the pipeline's base ECL for the same loan
hand_total = hand["expected_loss"].sum() / max(hand["pd"].sum(), 1)
pipeline_total = loan_ecl.query("loan_id == @example_id and reporting_month == @T and scenario == 'base'")["ecl"].iloc[0]
print(f"Months: {len(hand)}; PD over the horizon {hand['pd'].sum():.4%}")
print(f"ECL by hand: ${hand_total:,.4f}; pipeline: ${pipeline_total:,.4f}; difference ${hand_total - pipeline_total:,.6f}")
```

<details><summary>Output on the full data</summary>

```text
Months: 307; PD over the horizon 6.9676%
ECL by hand: $393.5312; pipeline: $393.5312; difference $-0.000000
```
</details>

**Explained.** Over 307 months the cumulative PD is 6.97%. Hand ECL is **$393.53**, the pipeline gives **$393.53**, and the difference is zero.

Sanity check: $480,918 × 6.97% × 1.28% ≈ $429 before discounting and amortisation, so $394 is the right size.

#### Cell 49 · markdown

> ## 5. Movement from T - 1 to T
>
> Every loan falls in one group, and the groups add up exactly to the change in the allowance:
>
> | Group | Rule | Movement |
> | --- | --- | --- |
> | derecognised | live at T - 1, gone at T (paid off, sold, liquidated) | minus its ECL at T - 1 |
> | new | live at T only | plus its ECL at T |
> | stage transfer | live at both, stage changed | ECL at T minus ECL at T - 1 |
> | remeasurement | live at both, same stage | ECL at T minus ECL at T - 1 (ageing, payments, PD changes) |
>
> Both dates use the same macro forecast (made at T), so the movement shows credit changes only, not a change of forecast.

**Explained.** **The movement table (IFRS 7.35H)** is the allowance reconciliation every bank discloses: opening → derecognitions → new → transfers
→ remeasurement → closing.

The groups are defined so that each loan lands in exactly one, so they add up exactly. Both dates use the forecast made at T, so the
bridge isolates credit changes from forecast changes.

#### Cell 50 · code

```python
# Movement group per loan and its contribution
before = weighted[weighted["reporting_month"] == T_BEFORE][["loan_id", "stage", "ecl"]]
after = weighted[weighted["reporting_month"] == T][["loan_id", "stage", "ecl"]]
movement = before.merge(after, on="loan_id", how="outer", suffixes=("_before", "_after"))
movement["group"] = np.select(
    [movement["ecl_after"].isna(), movement["ecl_before"].isna(), movement["stage_before"] != movement["stage_after"]],
    ["derecognised", "new", "stage transfer"], default="remeasurement")
movement["change"] = movement["ecl_after"].fillna(0) - movement["ecl_before"].fillna(0)
movement_summary = movement.groupby("group").agg(loans=("loan_id", "count"), change=("change", "sum")).reindex(
    ["derecognised", "new", "stage transfer", "remeasurement"]).fillna(0)
movement_summary.round(0)
```

<details><summary>Output on the full data</summary>

```text
loans    change
group                           
derecognised      2421 -282480.0
new               2722  133036.0
stage transfer    2585  439329.0
remeasurement   338462  217399.0
```
</details>

**Explained.** `np.select` assigns the group in priority order; `change = after − before` with missing values set to 0.

| Group | Loans | Change |
| --- | --- | --- |
| derecognised | 2,421 | −$0.28m |
| new | 2,722 | +$0.13m |
| stage transfer | 2,585 | +$0.44m |
| remeasurement | 338,462 | +$0.22m |

#### Cell 51 · markdown

> Stage transfers by direction.

#### Cell 52 · code

```python
# Stage transfers by direction
transfers = movement[movement["group"] == "stage transfer"].copy()
transfers["direction"] = transfers["stage_before"].astype(int).astype(str) + " -> " + transfers["stage_after"].astype(int).astype(str)
transfers.groupby("direction").agg(loans=("loan_id", "count"), change=("change", "sum")).round(0)
```

<details><summary>Output on the full data</summary>

```text
loans    change
direction                 
1 -> 2      1328  823106.0
2 -> 1       930 -662408.0
2 -> 3       196  903330.0
3 -> 1        24  -74200.0
3 -> 2       107 -550499.0
```
</details>

**Explained.** Transfers by direction:
- 1 → 2: 1,328 loans, +$0.82m;
- 2 → 1: 930 loans, −$0.66m;
- 2 → 3: 196 loans, +$0.90m;
- 3 → 2: 107 loans, −$0.55m (cures);
- 3 → 1: 24 loans, −$0.07m.

A few hundred loans move as much allowance as 338,000 remeasured ones.

#### Cell 53 · markdown

> Chart: waterfall from the allowance at T - 1 to the allowance at T.

#### Cell 54 · code

```python
# Chart: waterfall from the allowance at T - 1 to the allowance at T
opening = before["ecl"].sum()
steps = movement_summary["change"]
fig, ax = plt.subplots(figsize=(10, 4.5))
ax.bar("T - 1", opening, color="#8c8c8c")
running = opening
for name, value in steps.items():
    ax.bar(name, value, bottom=running if value >= 0 else running + value, color=COLORS[7] if value >= 0 else COLORS[2])
    ax.text(name, max(running, running + value), f"{value:+,.0f}", ha="center", va="bottom", fontsize=8)
    running = running + value
ax.bar("T", after["ecl"].sum(), color=COLORS[0])
ax.set_ylabel("Allowance (USD)")
ax.set_xlabel("Movement group")
ax.set_title(f"Allowance moved {after['ecl'].sum() - opening:+,.0f} USD from {T_BEFORE:%b %Y} to {T:%b %Y}")
fig.savefig(OUTPUT_FOLDER / "ecl_movement.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** The waterfall is drawn by stacking each bar on the running total (positive steps red, negative green).

#### Cell 55 · markdown

> **Reading the bridge:** a closed 2016 cohort has no new loans, so derecognition (payoffs and liquidations) can only lower the allowance.
> Stage transfers are few loans with large effects in both directions (1 to 2 and back), which is why a reviewer asks to see them loan by loan.
> Remeasurement is the sum of many small changes on loans that stayed in their stage: a month of ageing and each loan's new 12-month PD.

**Explained.** **Correction to the markdown text.** This cell was written during development on the closed 2016 cohort, which had no new loans. On
the full data there are 2,722 new loans this month (+$0.13m), so derecognition is not the only effect. The rest of the reading holds:
transfers are few loans with large effects in both directions.

#### Cell 56 · markdown

> ## 6. Checks

#### Cell 57 · code

```python
# Check 1: the movement groups add up exactly to the change in the allowance
explained = movement_summary["change"].sum()
actual_change = after["ecl"].sum() - before["ecl"].sum()

print(f"Change in allowance: {actual_change:,.2f}; sum of groups: {explained:,.2f}")
passed = abs(explained - actual_change) < 0.01
check_results.append(["movement reconciles", round(actual_change, 2), round(explained, 2), passed])
assert passed, "Movement does not reconcile"
```

<details><summary>Output on the full data</summary>

```text
Change in allowance: 507,284.51; sum of groups: 507,284.51
```
</details>

**Explained.** The groups sum to the change in the allowance to the cent: +$507,284.51.

#### Cell 58 · markdown

> Check 2: every loan's ECL is between 0 and its balance, and the weighted total lies between the best and worst scenario.

#### Cell 59 · code

```python
# Check 2: every loan's ECL is between 0 and its balance, and the weighted total lies between the best and worst scenario
out_of_range = int(((weighted["ecl"] < 0) | (weighted["ecl"] > weighted["current_upb"])).sum())
scenario_totals = scenario_T.drop(index="weighted")["ecl"]
inside = scenario_totals.min() <= scenario_T.loc["weighted", "ecl"] <= scenario_totals.max()

print(f"Loans with ECL outside [0, balance]: {out_of_range}; weighted total inside the scenario range: {inside}")
passed = out_of_range == 0 and inside
check_results.append(["ECL bounds", "0, True", f"{out_of_range}, {inside}", passed])
assert passed, "ECL outside its bounds"
```

<details><summary>Output on the full data</summary>

```text
Loans with ECL outside [0, balance]: 0; weighted total inside the scenario range: True
```
</details>

**Explained.** Every loan's ECL is in [0, balance], and the weighted total lies between the best and worst scenario (as a weighted average must).

#### Cell 60 · markdown

> Check 3: coverage rises with stage (stage 1 < stage 2 < stage 3) at both dates.

#### Cell 61 · code

```python
# Check 3: coverage rises with stage (stage 1 < stage 2 < stage 3) at both dates
ordered = True
for month in [T_BEFORE, T]:
    rows = weighted[weighted["reporting_month"] == month].groupby("stage")[["ecl", "current_upb"]].sum()
    coverage = (rows["ecl"] / rows["current_upb"]).tolist()
    print(f"{month:%Y-%m}: coverage by stage {[round(c * 100, 3) for c in coverage]} %")
    ordered = ordered and all(np.diff(coverage) > 0)
check_results.append(["coverage rises with stage", True, ordered, ordered])
assert ordered, "Coverage does not rise with stage"
```

<details><summary>Output on the full data</summary>

```text
2026-05: coverage by stage [0.003, 0.357, 2.527] %
2026-06: coverage by stage [0.003, 0.361, 2.52] %
```
</details>

**Explained.** Coverage rises with stage at both dates.

#### Cell 62 · markdown

> Check 4: every staged loan has an ECL under every scenario, once.

#### Cell 63 · code

```python
# Check 4: every staged loan has an ECL under every scenario, once
expected_rows = len(inputs) * len(weights)
duplicates = int(loan_ecl.duplicated(["loan_id", "reporting_month", "scenario"]).sum())

print(f"Loan-scenario rows: expected {expected_rows:,}, got {len(loan_ecl):,}; duplicates: {duplicates}")
passed = len(loan_ecl) == expected_rows and duplicates == 0
check_results.append(["one ECL per loan and scenario", expected_rows, len(loan_ecl), passed])
assert passed, "Loans are missing or duplicated in the ECL"
```

<details><summary>Output on the full data</summary>

```text
Loan-scenario rows: expected 2,061,711, got 2,061,711; duplicates: 0
```
</details>

**Explained.** 343,769 + 343,468 loan-dates × 3 scenarios = 2,061,711 rows, no duplicates.

#### Cell 64 · markdown

> Check 5: the hand calculation of one loan matches the pipeline to the cent.

#### Cell 65 · code

```python
# Check 5: the hand calculation of one loan matches the pipeline to the cent
difference = abs(hand_total - pipeline_total)

print(f"Loan {example_id}: hand {hand_total:,.4f} vs pipeline {pipeline_total:,.4f} (difference {difference:.6f})")
check_results.append(["one loan by hand", round(pipeline_total, 2), round(hand_total, 2), difference < 0.01])
assert difference < 0.01, "The hand calculation does not match the pipeline"
```

<details><summary>Output on the full data</summary>

```text
Loan F21Q40719434: hand 393.5312 vs pipeline 393.5312 (difference 0.000000)
```
</details>

**Explained.** The hand calculation matches to the cent.

#### Cell 66 · markdown

> ## 7. Save

#### Cell 67 · code

```python
# Save the result tables
scenario_out = scenario_T.reset_index().rename(columns={"index": "scenario"})
movement_out = movement_summary.reset_index()
con.sql("CREATE TABLE loan_ecl AS SELECT * FROM weighted ORDER BY reporting_month, loan_id")
con.sql("CREATE TABLE loan_scenario_ecl AS SELECT * FROM loan_ecl ORDER BY reporting_month, loan_id, scenario")
con.sql("CREATE TABLE ecl_by_stage AS SELECT * FROM by_stage")
con.sql("CREATE TABLE ecl_by_scenario AS SELECT * FROM scenario_out")
con.sql("CREATE TABLE ecl_movement AS SELECT * FROM movement_out")
reported_out = reported.astype({"stage": str})
con.sql("CREATE TABLE reported_allowance AS SELECT * FROM reported_out")
con.sql("CREATE TABLE run_info AS SELECT * FROM eda.run_info")

expected_tables = ["ecl_by_scenario", "ecl_by_stage", "ecl_movement", "loan_ecl", "loan_scenario_ecl", "reported_allowance", "run_info"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())
print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['ecl_by_scenario', 'ecl_by_stage', 'ecl_movement', 'loan_ecl', 'loan_scenario_ecl', 'reported_allowance', 'run_info']
Actual tables:   ['ecl_by_scenario', 'ecl_by_stage', 'ecl_movement', 'loan_ecl', 'loan_scenario_ecl', 'reported_allowance', 'run_info']
```
</details>

**Explained.** Seven tables. `reported_allowance` (model + PMA by stage) is the headline; `loan_ecl` is what monitoring and validation read.

#### Cell 68 · markdown

> All check results in one table.

#### Cell 69 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 6 of 6

                           check  \
0            movement reconciles   
1                     ECL bounds   
2      coverage rises with stage   
3  one ECL per loan and scenario   
4               one loan by hand   
5                   saved tables   

                                            expected  \
0                                          507284.51   
1                                            0, True   
2                                               True   
3                                            2061711   
4                                             393.53   
5  [ecl_by_scenario, ecl_by_stage, ecl_movement, ...   

                                              actual  passed  
0                                          507284.51    True  
1                                            0, True    True  
2                                               True    True  
3                                            2061711    True  
4                                             393.53    True  
5  [ecl_by_scenario, ecl_by_stage, ecl_movement, ...    True
```
</details>

**Explained.** 6 of 6 checks passed.

#### Cell 70 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 71 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\ecl.duckdb
Run time: 56.6 minutes
```
</details>

## What to take away

- ECL = Σ marginal PD × LGD × EAD × discount over 12 months (stage 1) or lifetime (stage 2); stage 3 = balance × LGD. Weighted over
  three scenarios.
- At T: model ECL **$28.8m** (0.033% of balance), plus a **$15.6m PMA** for the downside beyond the macro model's range, giving a
  reported allowance of **$44.4m** (0.051%).
- Weighting matters: the weighted ECL is 32% above base because losses are non-linear in the economy.
- The stage 1 PMA (75% of stage 1) comes straight from the extrapolated year-1 downside multiplier (1.03 capped against 7.15
  uncapped). It is the single most judgement-heavy number in the allowance.
- The month's movement reconciles to the cent, and one loan reproduces by hand exactly.


---

# 6.01 Monitoring

*Notebook:* `notebooks/6_monitoring/01_monitoring.ipynb` · 47 cells

**What this notebook is for.** A model that passed development can still go wrong in use: the population changes, the economy
changes, or the relationship between inputs and default changes. **Monitoring** is the routine check, usually monthly or quarterly
in a model risk management pack, that answers three questions for each model:

1. **Has the population moved?** Measured with the **Population Stability Index (PSI)** on the score or PD bands, and the same
   measure per input (**CSI**, characteristic stability index).
2. **Is the model still calibrated?** Observed against predicted default rates over time.
3. **Do the backtests hold?** For the lifetime PD, observed cumulative defaults against the chain.

**PSI from first principles.** With $e_k$ the share of the development population in band $k$ and $a_k$ the share now:

$$\text{PSI} = \sum_k (a_k - e_k)\,\ln\frac{a_k}{e_k}$$

Each term is non-negative (the difference and the log always have the same sign), so PSI ≥ 0, and it is 0 only when nothing moved. It
is the symmetrised Kullback–Leibler divergence $D(a\|e) + D(e\|a)$. Conventional traffic lights:
- green below 0.10;
- amber from 0.10 to 0.25;
- red from 0.25.

These are industry rules of thumb, not statistical tests.

**Full-data headline results.**
- Scorecard: score PSI is green in every origination quarter except **2020Q2–2021Q1 (amber, up to 0.13)**, the refinance boom when
  very high-quality borrowers flooded in.
- But the CSI shows **DTI drifting into amber from 2019 and close to red in 2023–24 (up to 0.27)**: post-2022 borrowers carry higher
  payment burdens. The score stays stable because the four inputs move in offsetting directions.
- 12-month PD: PSI green at T (0.05). The largest input drift is months on book (CSI 2.7, ageing) and estimated LTV (0.43, house-price
  growth).
- Calibration: **26 of 28 snapshot dates are flagged**.
- Lifetime: **0 of 12 backtests** fall inside their intervals.
- All 4 checks pass.

## Cell by cell

#### Cell 1 · markdown

> # 6.01 Monitoring
>
> **Question:** are the models still stable on new data?
>
> A model is built on one population and then used on the next. Monitoring asks two things every period:
>
> 1. **Is the population still the one we built on?** The **population stability index (PSI)** compares how loans spread over score
>    (or PD) bands now with how they spread in the development sample. The same measure per input variable, the
>    **characteristic stability index (CSI)**, shows *which* inputs moved.
> 2. **Do the predictions still match outcomes?** Observed against predicted default rates over time, with a 95% interval.
>
> $$\text{PSI} = \sum_{k=1}^{K} (A_k - E_k)\,\ln\frac{A_k}{E_k}$$
>
> with $E_k$ the share of the development sample in band $k$ and $A_k$ the share of the monitored group. Each term is $\ge 0$,
> because $A_k - E_k$ and $\ln(A_k/E_k)$ always have the same sign. An empty band would make the log infinite, so shares are floored at 0.01%.
>
> **Traffic lights** (book Vol II ch. 3 §3.4, after Siddiqi 2006):
>
> | PSI | Light | Action |
> | --- | --- | --- |
> | below 0.10 | green | stable, no action |
> | 0.10 to 0.25 | amber | moderate drift: slice by segment, watch new vintages; recalibration may be needed within 3-6 months |
> | 0.25 and above | red | severe shift: the model needs review |

#### Cell 2 · code

```python
# Chart style for every notebook in this project: same block in every notebook
import matplotlib.pyplot as plt

COLORS = ["#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac", "#008a17", "#6a4ce2", "#ec4647"]  # fixed order, never reshuffled
plt.rcParams.update({
    "figure.figsize": (9, 5), "figure.dpi": 110,              # on-screen size in the notebook
    "savefig.dpi": 300, "savefig.bbox": "tight",               # saved PNGs for README/STORY
    "font.family": "sans-serif", "font.sans-serif": ["Segoe UI", "DejaVu Sans"], "font.size": 10,
    "axes.titlesize": 12, "axes.titleweight": "bold", "axes.titlelocation": "left",
    "axes.labelsize": 10, "axes.labelcolor": "#666666", "text.color": "#191919",
    "axes.edgecolor": "#c2c2c2", "axes.spines.top": False, "axes.spines.right": False,
    "axes.grid": True, "axes.grid.axis": "y", "grid.color": "#e7e7e7", "grid.linewidth": 0.8, "axes.axisbelow": True,
    "xtick.color": "#666666", "ytick.color": "#666666",
    "lines.linewidth": 2, "lines.markersize": 6, "legend.frameon": False,
    "axes.prop_cycle": plt.cycler(color=COLORS),
})
SEQ_CMAP = "Blues"   # magnitude (heatmaps, transition matrices): one hue, light to dark
DIV_CMAP = "RdBu_r"  # above/below a midpoint (e.g. predicted minus observed): blue-white-red
```

#### Cell 3 · markdown

> Libraries used in this notebook.

#### Cell 4 · code

```python
# Libraries used in this notebook
import os
import time
from pathlib import Path

import duckdb
from matplotlib.colors import ListedColormap
import numpy as np
import pandas as pd

notebook_start = time.time()  # used at the end to report the run time
```

#### Cell 5 · markdown

> ## Settings

#### Cell 6 · code

```python
# Settings: inputs, outputs, PSI bands
PROJECT = Path.cwd().parents[1]  # this notebook runs from <project>/notebooks/<folder>
assert (PROJECT / "notebooks").is_dir(), f"Run this notebook from its own folder (project not found at {PROJECT})"
DB_FOLDER = PROJECT / "data/db"

INPUTS = {"scorecard": "scorecard", "pd_12m": "pd_12m", "pd_lifetime": "pd_lifetime"}
DB_FILE = DB_FOLDER / "monitoring.duckdb"
TMP_DB_FILE = DB_FOLDER / "monitoring.tmp.duckdb"
OUTPUT_FOLDER = PROJECT / "data/outputs/monitoring"

GREEN_BELOW, RED_FROM = 0.10, 0.25   # PSI traffic lights (book Vol II ch. 3 §3.4)
SHARE_FLOOR = 0.0001                 # empty bands count as 0.01% so the log stays finite
# the scorecard characteristics are read from the fitted scorecard in section 2 (3.01 may drop some)
PD_VARIABLES = ["fico_band", "eltv_band", "dti_band", "dpd_now", "worst_dpd_12m", "forbearance_12m", "ever_modified", "mob_band", "occupancy_status"]

OUTPUT_FOLDER.mkdir(parents=True, exist_ok=True)
check_results = []  # every check below adds one row: check, expected, actual, passed
```

**Explained.** - `GREEN_BELOW, RED_FROM = 0.10, 0.25`: the traffic lights, citing the course book.
- `SHARE_FLOOR = 0.0001`: an empty band would make $\ln(a/e)$ infinite, so shares are floored at 0.01%.
- The scorecard inputs are read from the fitted model rather than hard-coded. 3.01 may drop characteristics, and on the full data it
  kept 4, which was the bug fixed in this session.

#### Cell 7 · markdown

> ## 1. Open the data

#### Cell 8 · code

```python
# Open a fresh temporary database; attach the model databases read-only
if TMP_DB_FILE.exists():
    TMP_DB_FILE.unlink()
con = duckdb.connect(str(TMP_DB_FILE))
con.execute("SET memory_limit = '8GB'").fetchall()
for alias, name in INPUTS.items():
    con.execute(f"ATTACH '{DB_FOLDER / (name + '.duckdb')}' AS {alias} (READ_ONLY)").fetchall()

T = pd.Timestamp(con.sql("SELECT t_month FROM pd_12m.run_info").fetchall()[0][0])
print(f"T = {T:%Y-%m}")
```

<details><summary>Output on the full data</summary>

```text
T = 2026-06
```
</details>

**Explained.** Only the three model databases that monitoring needs are attached.

#### Cell 9 · markdown

> ## 2. Origination scorecard
>
> The development population is the scorecard's **fit** sample. We monitor every scored loan by **origination quarter**
> (read from the loan number: `F16Q1...` = 2016 Q1). Score bands are the deciles of the fit sample's scores,
> so each band holds 10% of the development population by construction.

**Explained.** **Bands by construction.** The score deciles of the fit sample are used, so every band holds 10% of the development population. PSI
then measures purely how the new population spreads over these fixed bands.

#### Cell 10 · code

```python
# Scored loans with their origination quarter
scored = con.sql('''
    SELECT *, '20' || substr(loan_id, 2, 2) || 'Q' || substr(loan_id, 5, 1) AS vintage
    FROM scorecard.scored_loans
''').df()
fit = scored[scored["sample"] == "fit"]
score_edges = np.unique(np.quantile(fit["score"], np.linspace(0.1, 0.9, 9)))
scored["score_band"] = pd.cut(scored["score"], [-np.inf] + list(score_edges) + [np.inf]).astype(str)
fit = scored[scored["sample"] == "fit"]  # again, now with its score band
scored.groupby("vintage").agg(loans=("loan_id", "count"), mean_score=("score", "mean")).round(1)
```

<details><summary>Output on the full data</summary>

```text
loans  mean_score
vintage                   
2016Q1    9255       655.2
2016Q2   12946       655.7
2016Q3   14324       657.5
2016Q4   14161       657.2
2017Q1    8718       653.0
2017Q2   10118       652.5
2017Q3   11754       653.3
2017Q4   10803       652.7
2018Q1    8904       653.3
2018Q2   10935       652.1
2018Q3   10100       652.2
2018Q4    8623       651.9
2019Q1    8396       652.5
2019Q2   12415       653.8
2019Q3   16267       656.4
2019Q4   16357       656.5
2020Q1   15512       658.1
2020Q2   27788       662.8
2020Q3   35633       664.0
2020Q4   38479       663.6
2021Q1   36587       662.9
2021Q2   29018       658.3
2021Q3   31360       656.4
2021Q4   25926       655.1
2022Q1   17511       652.8
2022Q2   13137       651.0
2022Q3   10103       650.9
2022Q4    6671       651.4
2023Q1    5581       651.3
2023Q2    8283       653.0
2023Q3    7878       652.9
2023Q4    6210       652.8
2024Q1    6450       654.6
2024Q2    7670       654.0
2024Q3    8883       655.0
2024Q4    8457       655.9
2025Q1    6328       656.2
2025Q2    8044       657.0
2025Q3    8690       656.8
2025Q4    9624       658.4
2026Q1    8302       659.2
2026Q2    4864       657.3
```
</details>

**Explained.** The origination quarter is read from the loan id (`F16Q1...` gives 2016Q1) with `substr`. `np.unique(np.quantile(...))` builds the 9
inner decile edges, and `pd.cut` with ±∞ outer edges assigns the bands.

Mean scores per quarter run 651–664, highest in 2020Q2–2021Q1.

#### Cell 11 · markdown

> PSI of the score bands per origination quarter, against the fit sample.

#### Cell 12 · code

```python
# PSI of the score bands per origination quarter, against the fit sample
expected = fit["score_band"].value_counts(normalize=True).clip(lower=SHARE_FLOOR)
actual = pd.crosstab(scored["vintage"], scored["score_band"], normalize="index").reindex(columns=expected.index, fill_value=0).clip(lower=SHARE_FLOOR)
score_psi = ((actual - expected) * np.log(actual / expected)).sum(axis=1).rename("psi").reset_index()
score_psi["light"] = np.select([score_psi["psi"] < GREEN_BELOW, score_psi["psi"] < RED_FROM], ["green", "amber"], default="red")
score_psi.round(4)
```

<details><summary>Output on the full data</summary>

```text
vintage     psi  light
0   2016Q1  0.0032  green
1   2016Q2  0.0039  green
2   2016Q3  0.0163  green
3   2016Q4  0.0141  green
4   2017Q1  0.0048  green
5   2017Q2  0.0060  green
6   2017Q3  0.0020  green
7   2017Q4  0.0052  green
8   2018Q1  0.0021  green
9   2018Q2  0.0077  green
10  2018Q3  0.0094  green
11  2018Q4  0.0097  green
12  2019Q1  0.0077  green
13  2019Q2  0.0028  green
14  2019Q3  0.0077  green
15  2019Q4  0.0073  green
16  2020Q1  0.0208  green
17  2020Q2  0.1009  amber
18  2020Q3  0.1315  amber
19  2020Q4  0.1232  amber
20  2021Q1  0.1066  amber
21  2021Q2  0.0285  green
22  2021Q3  0.0130  green
23  2021Q4  0.0093  green
24  2022Q1  0.0124  green
25  2022Q2  0.0217  green
26  2022Q3  0.0268  green
27  2022Q4  0.0260  green
28  2023Q1  0.0306  green
29  2023Q2  0.0107  green
30  2023Q3  0.0098  green
31  2023Q4  0.0124  green
32  2024Q1  0.0118  green
33  2024Q2  0.0066  green
34  2024Q3  0.0108  green
35  2024Q4  0.0155  green
36  2025Q1  0.0151  green
37  2025Q2  0.0181  green
38  2025Q3  0.0178  green
39  2025Q4  0.0314  green
40  2026Q1  0.0474  green
41  2026Q2  0.0197  green
```
</details>

**Explained.** PSI in three vectorised lines:
- `value_counts(normalize=True)` gives the expected shares;
- `crosstab(..., normalize="index")` gives each quarter's shares;
- `((a − e) × ln(a/e)).sum(axis=1)` gives the PSI.

**Four amber quarters, 2020Q2–2021Q1.** The refinance boom brought in borrowers with very high FICO and low LTV. That is a favourable
shift, but still a shift: PSI does not know whether the movement is good or bad.

#### Cell 13 · markdown

> ### Which inputs moved?
>
> The same PSI per scorecard characteristic (CSI), per origination quarter. A score can stay stable while two inputs drift in
> opposite directions, so the CSI table is read even when the score PSI is green.

**Explained.** **Why CSI matters even when PSI is green.** The score is a sum of input points. If one input moves towards risk and another towards
safety, the total can stay flat while the model is applied to borrower profiles it has seen rarely.

#### Cell 14 · code

```python
# CSI per characteristic and origination quarter (the characteristics the fitted scorecard kept)
kept_terms = con.sql("SELECT term FROM scorecard.coefficients WHERE term <> 'const'").df()["term"]
SCORECARD_VARIABLES = [term.replace("woe_", "") for term in kept_terms]
print("Scorecard characteristics monitored:", SCORECARD_VARIABLES)
csi_rows = []
for variable in SCORECARD_VARIABLES:
    expected = fit[variable].astype(str).value_counts(normalize=True).clip(lower=SHARE_FLOOR)
    actual = pd.crosstab(scored["vintage"], scored[variable].astype(str), normalize="index")
    actual = actual.reindex(columns=expected.index, fill_value=0).clip(lower=SHARE_FLOOR)
    psi = ((actual - expected) * np.log(actual / expected)).sum(axis=1)
    for vintage, value in psi.items():
        csi_rows.append(["scorecard", variable, vintage, value])
scorecard_csi = pd.DataFrame(csi_rows, columns=["model", "variable", "period", "csi"])
scorecard_csi.pivot_table(index="variable", columns="period", values="csi").round(4)
```

<details><summary>Output on the full data</summary>

```text
Scorecard characteristics monitored: ['fico_band', 'borrowers_band', 'dti_band', 'ltv_band']

period          2016Q1  2016Q2  2016Q3  2016Q4  2017Q1  2017Q2  2017Q3  \
variable                                                                 
borrowers_band  0.0014  0.0011  0.0038  0.0016  0.0000  0.0008  0.0002   
dti_band        0.0621  0.0291  0.0218  0.0141  0.0383  0.0054  0.0006   
fico_band       0.0037  0.0034  0.0040  0.0033  0.0055  0.0057  0.0023   
ltv_band        0.0219  0.0147  0.0292  0.0368  0.0085  0.0044  0.0024   

period          2017Q4  2018Q1  2018Q2  ...  2024Q1  2024Q2  2024Q3  2024Q4  \
variable                                ...                                   
borrowers_band  0.0002  0.0001  0.0005  ...  0.0041  0.0007  0.0000  0.0022   
dti_band        0.0016  0.0069  0.0153  ...  0.2118  0.2264  0.2016  0.2160   
fico_band       0.0049  0.0024  0.0016  ...  0.0152  0.0124  0.0178  0.0315   
ltv_band        0.0029  0.0030  0.0200  ...  0.0417  0.0566  0.0437  0.0450   

period          2025Q1  2025Q2  2025Q3  2025Q4  2026Q1  2026Q2  
variable                                                        
borrowers_band  0.0006  0.0000  0.0007  0.0001  0.0003  
... (truncated; full output in the notebook)
```
</details>

**Explained.** A loop over the four kept characteristics: fico, borrowers, dti and ltv.

**DTI is the drift story of this book.** Its CSI rises from about 0.01 (2017–18) to amber from 2019Q2, and peaks at 0.24–0.27 in
2022Q4–2023Q4. Higher mortgage rates mean higher payments for the same loan, so more borrowers sit in the high-DTI bands.

The score PSI stays green because FICO (stable) and LTV offset it. A monitoring pack would raise this as a watch item: the
scorecard's DTI weight (−0.357, the smallest of the four) was estimated on a population with far fewer high-DTI loans.

#### Cell 15 · markdown

> ## 3. 12-month PD
>
> The development population is the **training snapshots** of 3.02. We monitor every snapshot date, from the training years through
> the test years to the live book at T, on the PD deciles of the training snapshots.

**Explained.** For the 12-month PD, the development population is 3.02's training snapshots, and monitoring runs at every snapshot date up to the
live book.

#### Cell 16 · code

```python
# Snapshots, their PD band (training deciles) and snapshot year
snapshots = con.sql(f"SELECT role, period_month, pd_12m, defaulted, {', '.join(PD_VARIABLES)} FROM pd_12m.scored_snapshots").df()
train = snapshots[snapshots["role"] == "train"]
pd_edges = np.unique(np.quantile(train["pd_12m"], np.linspace(0.1, 0.9, 9)))
snapshots["pd_band"] = pd.cut(snapshots["pd_12m"], [-np.inf] + list(pd_edges) + [np.inf]).astype(str)
snapshots["period"] = snapshots["period_month"].dt.strftime("%Y-%m")
train = snapshots[snapshots["role"] == "train"]  # again, now with its PD band
snapshots.groupby("role").agg(snapshots=("pd_12m", "size"), first=("period", "min"), last=("period", "max"), mean_pd=("pd_12m", "mean"))
```

<details><summary>Output on the full data</summary>

```text
snapshots    first     last   mean_pd
role                                             
live_test      339072  2026-06  2026-06  0.003874
live_train     338674  2026-05  2026-05  0.003760
test          3079743  2023-03  2025-06  0.003203
train         1814042  2017-03  2021-06  0.004029
```
</details>

**Explained.** The PD deciles come from training snapshots. Live mean PD at T is 0.39%, against 0.40% in training.

#### Cell 17 · markdown

> PSI of the PD bands per snapshot date, against the training snapshots.

#### Cell 18 · code

```python
# PSI of the PD bands per snapshot date, against the training snapshots
expected = train["pd_band"].value_counts(normalize=True).clip(lower=SHARE_FLOOR)
actual = pd.crosstab(snapshots["period"], snapshots["pd_band"], normalize="index").reindex(columns=expected.index, fill_value=0).clip(lower=SHARE_FLOOR)
pd_psi = ((actual - expected) * np.log(actual / expected)).sum(axis=1).rename("psi").reset_index()
pd_psi["role"] = pd_psi["period"].map(snapshots.groupby("period")["role"].first())
pd_psi["light"] = np.select([pd_psi["psi"] < GREEN_BELOW, pd_psi["psi"] < RED_FROM], ["green", "amber"], default="red")
pd_psi["light"].value_counts()
```

<details><summary>Output on the full data</summary>

```text
light
green    29
red       1
Name: count, dtype: int64
```
</details>

**Explained.** PD PSI per snapshot date: 29 green, **1 red: March 2017 (0.33)**. That is the first training quarter, when the book was young (all
early 2016–17 vintages, MOB < 24). It is a composition effect of the sample's start, not a model problem.

#### Cell 19 · markdown

> Chart: PD PSI per snapshot date, with the traffic-light zones.

#### Cell 20 · code

```python
# Chart: PD PSI per snapshot date, with the traffic-light zones
fig, ax = plt.subplots(figsize=(11, 4.5))
dates = pd.to_datetime(pd_psi["period"])
ax.axhspan(0, GREEN_BELOW, color=COLORS[2], alpha=0.12, linewidth=0)
ax.axhspan(GREEN_BELOW, RED_FROM, color=COLORS[3], alpha=0.12, linewidth=0)
ax.axhspan(RED_FROM, max(pd_psi["psi"].max() * 1.1, RED_FROM * 1.4), color=COLORS[7], alpha=0.12, linewidth=0)
for number, role in enumerate(pd_psi["role"].unique()):
    rows = pd_psi["role"] == role
    ax.plot(dates[rows], pd_psi.loc[rows, "psi"], "o-", markersize=4, color=COLORS[number], label=role)
ax.set_xlabel("Snapshot date")
ax.set_ylabel("PSI of the 12-month PD bands")
latest = pd_psi.iloc[-1]
ax.set_title(f"12-month PD stability: PSI {latest['psi']:.2f} at {latest['period']} ({latest['light']})")
ax.legend(loc="upper left")
fig.savefig(OUTPUT_FOLDER / "pd_12m_psi.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** A PSI time line over traffic-light bands drawn with `axhspan`.

#### Cell 21 · markdown

> **Takeaway:** a single cohort ages: its loans become seasoned, their balances fall and house prices lift their equity. So the
> PD distribution of the 2016 cohort drifts away from its early years even if nothing is wrong with the model. Drift is a question,
> not a verdict; the CSI and the calibration below answer it.

**Explained.** **Drift is a question, not a verdict.** The text speaks of "a single cohort" because it was written when development ran on 2016
only. On the full data, new vintages keep entering, but the point stands: ageing alone moves the PD distribution.

#### Cell 22 · code

```python
# CSI per PD input, for each snapshot year (last snapshot date of the year)
year_end = snapshots.groupby(snapshots["period_month"].dt.year)["period"].max().tolist()
csi_rows = []
for variable in PD_VARIABLES:
    expected = train[variable].astype(str).value_counts(normalize=True).clip(lower=SHARE_FLOOR)
    monitored = snapshots[snapshots["period"].isin(year_end)]
    actual = pd.crosstab(monitored["period"], monitored[variable].astype(str), normalize="index")
    actual = actual.reindex(columns=expected.index, fill_value=0).clip(lower=SHARE_FLOOR)
    psi = ((actual - expected) * np.log(actual / expected)).sum(axis=1)
    for period, value in psi.items():
        csi_rows.append(["pd_12m", variable, period, value])
pd_csi = pd.DataFrame(csi_rows, columns=["model", "variable", "period", "csi"])
pd_csi_table = pd_csi.pivot_table(index="variable", columns="period", values="csi")
pd_csi_table.round(3)
```

<details><summary>Output on the full data</summary>

```text
period            2017-12  2018-12  2019-12  2020-12  2021-06  2023-12  \
variable                                                                 
dpd_now             0.012    0.027    0.022    0.018    0.002    0.014   
dti_band            0.010    0.002    0.001    0.003    0.016    0.040   
eltv_band           0.084    0.044    0.033    0.055    0.335    0.294   
ever_modified       0.003    0.000    0.000    0.000    0.000    0.003   
fico_band           0.000    0.000    0.001    0.000    0.008    0.007   
forbearance_12m     0.037    0.049    0.064    0.049    0.013    0.024   
mob_band            3.524    0.021    0.159    0.071    0.097    0.916   
occupancy_status    0.000    0.000    0.000    0.000    0.003    0.007   
worst_dpd_12m       0.028    0.031    0.025    0.037    0.009    0.013   

period            2024-12  2025-06  2026-06  
variable                                     
dpd_now             0.014    0.016    0.017  
dti_band            0.043    0.046    0.052  
eltv_band           0.397    0.460    0.427  
ever_modified       0.004    0.005    0.009  
fico_band           0.008    0.008    0.010  
forbearance_12m     0.027    0.029    0.035  
mob_band         
... (truncated; full output in the notebook)
```
</details>

**Explained.** CSI per PD input at each year's last snapshot date. Two inputs drift strongly:
- **months on book** (CSI 3.5 in 2017, 2.7 at T): the 2017 book was mostly < 24 months, while the 2026 book is mostly 60+;
- **estimated LTV** (0.33–0.43 from 2021): house prices rose about 50% since 2019, moving most loans into the ≤ 50% and 51–70% bands.

Both are real, explainable changes in the population, not data errors. A monitoring committee would note them and check whether the
model's band effects still hold in the new mix, which is what calibration answers next.

#### Cell 23 · markdown

> Chart: CSI heatmap (inputs x snapshot year), cells coloured by traffic light.

#### Cell 24 · code

```python
# Chart: CSI heatmap (inputs x snapshot year), cells coloured by traffic light
light_codes = np.select([pd_csi_table < GREEN_BELOW, pd_csi_table < RED_FROM], [0, 1], default=2)
light_map = ListedColormap([COLORS[2], COLORS[3], COLORS[7]])
fig, ax = plt.subplots(figsize=(12, 4.5))
ax.imshow(light_codes, cmap=light_map, vmin=0, vmax=2, aspect="auto", alpha=0.55)
for row in range(pd_csi_table.shape[0]):
    for column in range(pd_csi_table.shape[1]):
        ax.text(column, row, f"{pd_csi_table.iat[row, column]:.2f}", ha="center", va="center", fontsize=7)
ax.set_xticks(range(pd_csi_table.shape[1]), [p[:4] for p in pd_csi_table.columns])
ax.set_yticks(range(pd_csi_table.shape[0]), pd_csi_table.index)
ax.set_xlabel("Snapshot year (last snapshot date)")
ax.set_ylabel("Model input")
ax.grid(False)
top_input = pd_csi_table.iloc[:, -1].idxmax()
ax.set_title(f"Inputs drift as the cohort ages; largest shift at the latest date: {top_input} (green < 0.10 <= amber < 0.25 <= red)")
fig.savefig(OUTPUT_FOLDER / "pd_12m_csi.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** A heatmap with traffic-light colours (`ListedColormap` of green, amber and red) and the CSI value in each cell.

#### Cell 25 · markdown

> ### Drift explained
>
> The input with the largest CSI at the latest date: its distribution in the training snapshots against the latest snapshot date.

**Explained.** A bar comparison of the largest-drift input.

#### Cell 26 · code

```python
# Chart: band shares of the largest-drift input, training vs latest snapshot date
latest_period = pd_csi_table.columns[-1]
train_share = train[top_input].astype(str).value_counts(normalize=True)
latest_share = snapshots.loc[snapshots["period"] == latest_period, top_input].astype(str).value_counts(normalize=True)
shares = pd.DataFrame({"training snapshots": train_share, f"{latest_period}": latest_share}).fillna(0).sort_index() * 100
positions = np.arange(len(shares))
fig, ax = plt.subplots(figsize=(9, 4.5))
ax.bar(positions - 0.2, shares.iloc[:, 0], width=0.4, color="#c2c2c2", label=shares.columns[0])
ax.bar(positions + 0.2, shares.iloc[:, 1], width=0.4, color=COLORS[0], label=shares.columns[1])
ax.set_xticks(positions, shares.index, rotation=30, ha="right")
ax.set_xlabel(top_input)
ax.set_ylabel("Share of snapshots (%)")
ax.set_title(f"{top_input}: CSI {pd_csi_table.loc[top_input, latest_period]:.2f} between training and {latest_period}")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "largest_drift.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** For months on book: training snapshots were spread across < 24, 24–59 and 60+, while at T most of the book is 60+.

#### Cell 27 · markdown

> ### Calibration over time
>
> For each snapshot date with a known outcome: observed 12-month default rate with its 95% Wilson interval (from 3.02) and the
> average predicted PD. A date is **flagged** when the prediction falls outside the interval. The z-score says by how much:
> $z = (D - N\bar{p}) / \sqrt{N\bar{p}(1-\bar{p})}$, with $D$ defaults among $N$ snapshots and $\bar{p}$ the average PD.

**Explained.** **A calibration test per date.** Under the null hypothesis that the PD is right, defaults $D \sim \text{Binomial}(N, \bar p)$, and
the normal approximation gives the z-score. The flag uses the Wilson interval on the observed rate.

Method note: this treats snapshots as independent and the PDs as equal. Both are approximations, and both make the test stricter (it
flags more) than a test allowing for PD heterogeneity and loan clustering would.

#### Cell 28 · code

```python
# Observed vs predicted per snapshot date, with a z-score and a flag
calibration = con.sql("SELECT * FROM pd_12m.observed_vs_predicted ORDER BY period_month").df()
expected_defaults = calibration["snapshots"] * calibration["predicted"]
calibration["z"] = (calibration["defaults"] - expected_defaults) / np.sqrt(expected_defaults * (1 - calibration["predicted"]))
calibration["flagged"] = (calibration["predicted"] < calibration["ci_low"]) | (calibration["predicted"] > calibration["ci_high"])
print(f"Dates flagged: {int(calibration['flagged'].sum())} of {len(calibration)}")
calibration[["role", "period_month", "snapshots", "defaults", "observed", "predicted", "z", "flagged"]].round(4)
```

<details><summary>Output on the full data</summary>

```text
Dates flagged: 26 of 28

C:\Users\Devesh\AppData\Local\Temp\ipykernel_22160\824815872.py:7: UserWarning: obj.round has no effect with datetime, timedelta, or period dtypes. Use obj.dt.round(...) instead.
  calibration[["role", "period_month", "snapshots", "defaults", "observed", "predicted", "z", "flagged"]].round(4)

     role period_month  snapshots  defaults  observed  predicted        z  \
0   train   2017-03-01      30189        94    0.0031     0.0025   2.2341   
1   train   2017-06-01      43669       145    0.0033     0.0023   4.3534   
2   train   2017-09-01      52617       178    0.0034     0.0026   3.5225   
3   train   2017-12-01      60645       195    0.0032     0.0031   0.3335   
4   train   2018-03-01      70725       238    0.0034     0.0028   2.8514   
5   train   2018-06-01      80543       273    0.0034     0.0028   3.2507   
6   train   2018-09-01      87030       325    0.0037     0.0029   4.4588   
7   train   2018-12-01      96205       350    0.0036     0.0030   3.8996   
8   train   2019-03-01     105398       399    0.0038     0.0030   4.8444   
9   train   2019-06-01     111078       422    0.0038     0.0031   3.9367   
10  train   2019-09-01     113268
... (truncated; full output in the notebook)
```
</details>

**Explained.** **26 of 28 dates flagged.** Only December 2017 (z = 0.3) and March 2021 (z = 0.2) pass. Early training dates under-predict
(z = 2–4), COVID dates over-predict, and every test date under-predicts. This is the same 1.9× out-of-time gap as 3.02, now visible
date by date.

#### Cell 29 · markdown

> Chart: observed (with 95% interval) vs predicted 12-month default rate over time.

#### Cell 30 · code

```python
# Chart: observed (with 95% interval) vs predicted 12-month default rate over time
fig, ax = plt.subplots(figsize=(11, 4.5))
dates = pd.to_datetime(calibration["period_month"])
errors = np.clip([calibration["observed"] - calibration["ci_low"], calibration["ci_high"] - calibration["observed"]], 0, None) * 100
ax.errorbar(dates, calibration["observed"] * 100, yerr=errors, fmt="o", color=COLORS[0], markersize=4, capsize=2, label="observed (95% Wilson)")
ax.plot(dates, calibration["predicted"] * 100, color=COLORS[1], label="predicted (average PD)")
flagged = calibration["flagged"]
ax.plot(dates[flagged], calibration.loc[flagged, "observed"] * 100, "o", markersize=10, markerfacecolor="none", color=COLORS[7], label="flagged")
ax.set_xlabel("Snapshot date")
ax.set_ylabel("12-month default rate (%)")
ax.set_title(f"{int(flagged.sum())} of {len(calibration)} snapshot dates have the prediction outside the 95% interval")
ax.legend()
fig.savefig(OUTPUT_FOLDER / "pd_12m_calibration_over_time.png")
plt.show()
```

<details><summary>Output on the full data</summary>

```text
[chart: see the notebook]
```
</details>

**Explained.** Observed with whiskers, predicted line, and flagged dates circled in red.

#### Cell 31 · markdown

> **Reading the flags:** during 2020-2021 COVID forbearance changed what a missed payment meant (forbearance months never count as
> default here), so flags on those dates are a known event, recorded as such rather than a reason to refit.
> Flags after the relief period, especially several in a row on the same side, are the ones that call for action.

**Explained.** How to read the flags in practice:
- dates in 2020–21 are a known, documented event;
- the run of consecutive under-predictions on every test date since 2023 is the signal that calls for action (recalibration, or an
  overlay until then).

In a real monitoring pack this would be a red status with an escalation.

#### Cell 32 · markdown

> ## 4. Lifetime PD
>
> The lifetime model's backtest from 3.03, kept here so one notebook holds every model's monitoring status:
> observed cumulative default rate at 12, 24 and 36 months against the chain's prediction, per starting state.

**Explained.** The lifetime backtest results are carried over so the summary covers every model.

#### Cell 33 · code

```python
# Lifetime backtest status per starting state and horizon
lifetime = con.sql('''
    SELECT start_state, horizon, loan_starts, defaults, observed, ci_low, ci_high, predicted, inside_interval
    FROM pd_lifetime.backtest
    ORDER BY start_state, horizon
''').df()
print(f"Lifetime backtests inside the 95% interval: {int(lifetime['inside_interval'].sum())} of {len(lifetime)}")
lifetime.round(4)
```

<details><summary>Output on the full data</summary>

```text
Lifetime backtests inside the 95% interval: 0 of 12

      start_state  horizon  loan_starts  defaults  observed  ci_low  ci_high  \
0       1 current       12      3175130   10474.0    0.0033  0.0032   0.0034   
1       1 current       24      1870413   14643.0    0.0078  0.0077   0.0080   
2       1 current       36       610951    7146.0    0.0117  0.0114   0.0120   
3        2 30 dpd       12        22127    3829.0    0.1730  0.1681   0.1781   
4        2 30 dpd       24        11746    2839.0    0.2417  0.2340   0.2495   
5        2 30 dpd       36         3462     883.0    0.2551  0.2408   0.2698   
6        3 60 dpd       12         4427    2083.0    0.4705  0.4559   0.4852   
7        3 60 dpd       24         2224    1203.0    0.5409  0.5202   0.5615   
8        3 60 dpd       36          525     290.0    0.5524  0.5096   0.5944   
9   5 forbearance       12        12160    3307.0    0.2720  0.2641   0.2799   
10  5 forbearance       24         7463    2740.0    0.3671  0.3563   0.3781   
11  5 forbearance       36         2922    1154.0    0.3949  0.3774   0.4128   

    predicted  inside_interval  
0      0.0028            False  
1      0.0064            False  
2      
... (truncated; full output in the notebook)
```
</details>

**Explained.** 0 of 12 inside the interval; all under-predicted (see 3.03). Note this is the *validated* chain. The production chain used in ECL is
refitted on the latest 36 months, so its backtest will come only as time passes.

#### Cell 34 · markdown

> ## 5. Monitoring summary
>
> One line per model, the way a monthly monitoring pack shows it.

#### Cell 35 · code

```python
# One status line per model
latest_pd = pd_psi.iloc[-1]
worst_vintage = score_psi.loc[score_psi["psi"].idxmax()]
summary = pd.DataFrame([
    ["origination scorecard", f"score PSI, worst quarter {worst_vintage['vintage']}", round(worst_vintage["psi"], 4), worst_vintage["light"]],
    ["12-month PD", f"PD PSI at {latest_pd['period']}", round(latest_pd["psi"], 4), latest_pd["light"]],
    ["12-month PD", "calibration: dates flagged", int(calibration["flagged"].sum()), "see chart"],
    ["lifetime PD", "backtests outside 95% interval", int((~lifetime["inside_interval"]).sum()), "see table"],
], columns=["model", "measure", "value", "status"])
summary.to_csv(OUTPUT_FOLDER / "monitoring_summary.csv", index=False)
summary
```

<details><summary>Output on the full data</summary>

```text
model                          measure    value     status
0  origination scorecard  score PSI, worst quarter 2020Q3   0.1315      amber
1            12-month PD                PD PSI at 2026-06   0.0534      green
2            12-month PD       calibration: dates flagged  26.0000  see chart
3            lifetime PD   backtests outside 95% interval  12.0000  see table
```
</details>

**Explained.** The one-page summary:
- scorecard amber (worst quarter 2020Q3);
- PD PSI green at T;
- 26 calibration flags;
- 12 lifetime backtests outside their intervals.

The PSI lines look healthy while the performance lines do not. That is the classic lesson of monitoring: **stability is not
accuracy**. A model can face exactly the population it was built on and still miss, because the economy changed the link between
inputs and default.

#### Cell 36 · markdown

> ## 6. Checks

#### Cell 37 · code

```python
# Check 1: PSI is never negative, and the development sample compared with itself gives exactly 0
expected = fit["score_band"].value_counts(normalize=True).clip(lower=SHARE_FLOOR)
self_psi = float(((expected - expected) * np.log(expected / expected)).sum())
negative = int((score_psi["psi"] < 0).sum() + (pd_psi["psi"] < 0).sum() + (scorecard_csi["csi"] < 0).sum() + (pd_csi["csi"] < 0).sum())

print(f"Negative PSI/CSI values: {negative}; PSI of the fit sample against itself: {self_psi}")
check_results.append(["PSI >= 0 and self-PSI = 0", "0, 0.0", f"{negative}, {self_psi}", negative == 0 and self_psi == 0])
assert negative == 0 and self_psi == 0, "PSI is computed wrongly"
```

<details><summary>Output on the full data</summary>

```text
Negative PSI/CSI values: 0; PSI of the fit sample against itself: 0.0
```
</details>

**Explained.** PSI can never be negative, and the development sample against itself gives exactly 0.

#### Cell 38 · markdown

> Check 2: score deciles give the fit sample about 10% per band; every scored loan and snapshot got a band.

#### Cell 39 · code

```python
# Check 2: score deciles give the fit sample about 10% per band; every scored loan and snapshot got a band
fit_shares = fit["score_band"].value_counts(normalize=True)
missing_bands = int(scored["score_band"].isna().sum() + snapshots["pd_band"].isna().sum())

print(f"Fit-sample band shares: {fit_shares.min():.3f} to {fit_shares.max():.3f}; rows without a band: {missing_bands}")
passed = fit_shares.min() > 0.08 and fit_shares.max() < 0.12 and missing_bands == 0
check_results.append(["bands built correctly", "8-12% each, 0 missing", f"{fit_shares.min():.3f}-{fit_shares.max():.3f}, {missing_bands}", passed])
assert passed, "Score bands are not deciles, or rows are missing a band"
```

<details><summary>Output on the full data</summary>

```text
Fit-sample band shares: 0.096 to 0.104; rows without a band: 0
```
</details>

**Explained.** The fit-sample deciles hold 9.6–10.4% each, and every row has a band.

#### Cell 40 · markdown

> Check 3: every snapshot date of 3.02 is monitored.

#### Cell 41 · code

```python
# Check 3: every snapshot date of 3.02 is monitored
monitored_dates = len(pd_psi)
source_dates = con.sql("SELECT count(DISTINCT period_month) FROM pd_12m.scored_snapshots").fetchall()[0][0]

print(f"Snapshot dates: expected {source_dates}, monitored {monitored_dates}")
check_results.append(["all snapshot dates monitored", source_dates, monitored_dates, monitored_dates == source_dates])
assert monitored_dates == source_dates, "Some snapshot dates are not monitored"
```

<details><summary>Output on the full data</summary>

```text
Snapshot dates: expected 30, monitored 30
```
</details>

**Explained.** All 30 snapshot dates (28 labelled + 2 live) are monitored.

#### Cell 42 · markdown

> ## 7. Save

#### Cell 43 · code

```python
# Save the result tables
csi = pd.concat([scorecard_csi, pd_csi], ignore_index=True)
con.sql("CREATE TABLE score_psi AS SELECT * FROM score_psi")
con.sql("CREATE TABLE pd_psi AS SELECT * FROM pd_psi")
con.sql("CREATE TABLE csi AS SELECT * FROM csi")
con.sql("CREATE TABLE calibration_over_time AS SELECT * FROM calibration")
con.sql("CREATE TABLE monitoring_summary AS SELECT * FROM summary")
con.sql("CREATE TABLE run_info AS SELECT * FROM pd_12m.run_info")

expected_tables = ["calibration_over_time", "csi", "monitoring_summary", "pd_psi", "run_info", "score_psi"]
actual_tables = sorted(con.sql("SELECT table_name FROM duckdb_tables() WHERE database_name = current_database() AND NOT temporary").df()["table_name"].tolist())
print(f"Expected tables: {expected_tables}\nActual tables:   {actual_tables}")
check_results.append(["saved tables", expected_tables, actual_tables, actual_tables == expected_tables])
assert actual_tables == expected_tables, "Saved tables differ"
```

<details><summary>Output on the full data</summary>

```text
Expected tables: ['calibration_over_time', 'csi', 'monitoring_summary', 'pd_psi', 'run_info', 'score_psi']
Actual tables:   ['calibration_over_time', 'csi', 'monitoring_summary', 'pd_psi', 'run_info', 'score_psi']
```
</details>

**Explained.** The saved tables feed the validation notebooks and a future monitoring pack.

#### Cell 44 · markdown

> All check results in one table.

#### Cell 45 · code

```python
# All check results in one table
checks = pd.DataFrame(check_results, columns=["check", "expected", "actual", "passed"])
checks.to_csv(OUTPUT_FOLDER / "checks.csv", index=False)
print(f"Checks passed: {checks['passed'].sum()} of {len(checks)}")
checks
```

<details><summary>Output on the full data</summary>

```text
Checks passed: 4 of 4

                          check  \
0     PSI >= 0 and self-PSI = 0   
1         bands built correctly   
2  all snapshot dates monitored   
3                  saved tables   

                                            expected  \
0                                             0, 0.0   
1                              8-12% each, 0 missing   
2                                                 30   
3  [calibration_over_time, csi, monitoring_summar...   

                                              actual  passed  
0                                             0, 0.0    True  
1                                     0.096-0.104, 0    True  
2                                                 30    True  
3  [calibration_over_time, csi, monitoring_summar...    True
```
</details>

**Explained.** 4 of 4 checks passed.

#### Cell 46 · markdown

> Close the database and give it its final name (a failed check above stops the notebook before this cell).

#### Cell 47 · code

```python
# Close the database and give it its final name (a failed check above stops the notebook before this cell)
con.close()
if all(row[-1] for row in check_results):  # save only if every check passed (a failed assert does not stop a run with --allow-errors)
    os.replace(TMP_DB_FILE, DB_FILE)
else:
    raise RuntimeError("A check failed: the new database is NOT saved; the previous version is kept")
print("Saved:", DB_FILE)
print(f"Run time: {(time.time() - notebook_start) / 60:.1f} minutes")
```

<details><summary>Output on the full data</summary>

```text
Saved: E:\Repos\CRM Portfolio\data\db\monitoring.duckdb
Run time: 0.6 minutes
```
</details>

## What to take away

- PSI measures population shift; it is ≥ 0 by construction and uses rule-of-thumb lights (0.10, 0.25).
- Scores are stable (amber only in the 2020–21 refinance boom), but DTI drifts towards red after 2022: a watch item that a green score
  PSI would hide.
- PD input drift (age, house-price-driven LTV) is real and explainable.
- The real warning is calibration: 26 of 28 dates are flagged, with persistent under-prediction since 2023, and every lifetime
  backtest misses. **Stable populations, unstable performance**: the case for the overlay and for recalibration.
