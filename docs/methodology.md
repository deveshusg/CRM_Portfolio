# Methodology notes

## Windows and time

| Term | Definition | Significance |
| --- | --- | --- |
| Observation window | When a loan or snapshot is selected for scoring. | Prevents mixing information from different points in the economic cycle. |
| Performance window | The later period over which default is observed. | Defines the model target. |
| Out-of-time test | A later period held aside from development. | Tests whether a model holds across a changed population or economy. |
| Months on book (MOB) | Months since the first scheduled payment. | Separates new-account underwriting risk from behavioural risk. |
| Censoring | Outcome is not yet observable because follow-up ends. | Censored observations are not non-defaults. |

## Default, cure, and competing exits

A default episode starts at 90+ DPD outside borrower assistance or at a credit-loss exit, and ends after three consecutive clean months. Payoff and sale remove a loan from the risk set without constituting a default; they compete with default because a paid-off loan cannot default later.

## Probability of default

**12-month PD** is the probability of a new default in the next 12 months from a specific reporting date. **Lifetime PD** is the probability of default over each future month of the remaining life. A cumulative lifetime PD is the sum of marginal default probabilities only when the calculation respects the declining probability mass that remains non-defaulted and not exited.

**PIT PD** responds to current and forecast economic conditions. **TTC PD** represents an average through a credit cycle. This IFRS 9 framework uses forward-looking, scenario-weighted information and does not use TTC capital parameters.

## Discrimination and calibration

| Test | Question | Warning sign |
| --- | --- | --- |
| Discrimination (AUC/Gini/KS) | Does the model place higher-risk observations above lower-risk ones? | High-risk and low-risk bands have similar observed default rates. |
| Calibration | Do estimated probabilities match observed frequencies? | A 2% predicted group repeatedly defaults at 5%. |
| Stability (PSI/CSI) | Did the input or score distribution move? | A new cohort is materially unlike development data. |

A model can rank well and still understate the absolute level of risk. Neither discrimination nor calibration is enough alone.

## LGD and EAD

**LGD** is the proportion of exposure not recovered after default. Realised loss divided by default-date UPB measures severity; unresolved cases and disclosure lag create selection risk. **EAD** is the balance expected to be outstanding when default occurs. For amortising mortgages, it normally declines, but a forecast can still be biased at portfolio level.

## IFRS 9 staging

| Stage | Condition in principle | Loss horizon |
| --- | --- | --- |
| Stage 1 | No significant increase in credit risk since origination. | 12-month ECL |
| Stage 2 | Significant increase in credit risk (SICR). | Lifetime ECL |
| Stage 3 | Credit-impaired/defaulted. | Expected cash shortfall on impaired exposure |

The staging framework uses relative PD deterioration, an absolute PD floor, delinquency, and assistance flags as SICR signals. There is no universal numeric SICR threshold; institutions must justify the rule, backtest it, and monitor it.

## Expected credit loss

For a future period `t`, a simplified discounted expected loss is:

\[
ECL_t = PD_t \times LGD_t \times EAD_t \times DF_t
\]

Lifetime ECL sums those period losses. A multi-scenario ECL is the probability-weighted sum over scenarios:

\[
ECL = \sum_s w_s \sum_t PD_{s,t} \times LGD_{s,t} \times EAD_{s,t} \times DF_t
\]

The mathematics is compact; the practical work is ensuring every component uses the same loan, date, stage, horizon, and information set.

## Model validation

Independent validation asks whether the population, target, data, methodology, implementation, results, and use are defensible. A validation finding should state the evidence, the issue, severity, affected use, corrective action, owner, and retest condition. A rating is a decision under uncertainty, not a chart colour.
