# sme-insolvency-hazard-model

Predicting which French SMEs will open insolvency proceedings from the accounts they had made public, and testing whether macroeconomic data (interest rates, energy prices, sector failure and creation waves) improves those predictions. Written in R.

This is our group project for the Scoring course of the M2 Economics of Global Risks at Toulouse School of Economics (2026-2027), by Maximilian Rosig, Paul Cros, Santiago Torres and Antonio Soria. The analysis is one Quarto document, `sme_failure_scoring.qmd`. Its rendered output, with all tables and figures, is at https://paul-elie-cros.github.io/sme-insolvency-hazard-model/ (the file is `docs/index.html`).

The project covers **Topic B** (macro data and a discrete-time hazard model) and **Topic C** (rating scale and calibration).

## Data

| source | what it gives | size |
|---|---|---|
| BODACC (2008 to 2026, about 4,700 daily files) | the target: every opening of a safeguard, reorganisation or liquidation procedure | 889,768 firms with an opening |
| INPI ratio file | the features: one row per filing of annual accounts, 14 financial ratios | 6.8 million filings |
| Sirene | creation date, legal form, sector (NAF) | one row per legal unit |
| ECB, INSEE | 10-year French OAT rate, producer price index of electricity sold to firms | monthly series |

Population: commercial companies (legal form codes starting with 5: SARL, SAS, SA...) with turnover below 50 million euros, excluding finance and insurance (NAF section K) and public administration (section O).

The raw data belong to the course and are several gigabytes, so they are not in this repository. To run the document, put the course folder `failures_data/` (with `starter/starter_data.R`, `bodacc_taz_all/`, `inpi_api/` and `sirene/`) next to the `.qmd` file. Intermediate files are cached in `data_processed/`, which is created on the first run.

## Design choices

- **Timing.** Accounts are treated as public 7 months after the closing date (6 months to approve them, 1 month to file them). Using 6 or 9 months barely changes the share of failures kept.
- **Horizon.** Failing firms often stop filing, so a 12-month horizon keeps only 10% of the failures that have accounts. We use **36 months**, which keeps 65%.
- **Validation through time.** Every model is fitted on the older years and tested on the recent ones, which include the rise in failures after Covid support ended. Cross-validation folds are built **by firm**, so the rows of one firm never sit on both sides.
- **Negative denominators.** Debt to equity, interest cover and repayment capacity flip their ranking when equity, EBE or CAF is negative (12.8% of training rows have negative equity and 23.4% a negative EBE, and these firms fail far more often). We replace them with their inverses (`equity_to_debt`, `ebe_to_interest`, `caf_to_debt`) and add a negative-equity flag.
- **No AIC/BIC selection.** With almost 3 million training rows every ratio is significant, so variables are chosen on univariate AUC and redundancy, and the Lasso does the data-driven selection.

## What the document does

1. **Data.** Reads and cleans the BODACC, INPI and Sirene files; a failure is the first opening judgment of a firm.
2. **Exploratory analysis.** Coverage of the BODACC, filing delays, choice of the horizon, missing Sirene size categories.
3. **Firm-year data set.** One row per filing (Shumway, 2001), `Y = 1` if the firm fails within 36 months after its accounts become public: 4.26 million rows.
4. **Baseline.** Logistic regression on 5 ratios, a negative-equity flag, account type, confidentiality, age bands and sector.
5. **Lasso.** `cv.glmnet` on all ratios plus size, losses, turnover growth and change in equity share; `lambda.1se` keeps 40 variables.
6. **Gradient boosting.** XGBoost (depth 4, eta 0.1), number of trees chosen by firm-level cross-validation.
7. **Topic B, hazard model.** Every live firm is scored once a year on 1 January with its latest public accounts; `Y = 1` if it fails within the year, so each failure sits on one row only. Then four macro series are added: growth of failures in the sector, wave of firm creations in the sector, 10-year OAT rate, and electricity price growth interacted with an energy-intensive flag.
8. **Topic C, rating scale and calibration.** Five rating classes whose probability doubles from one class to the next, calibration by class and by year, and a level correction using last year's observed failure rate.

## Results

36-month horizon (training: accounts closed 2016 to 2020, 2.97 million rows; testing: 2021 to 2023, 1.29 million rows):

| model | training AUC | cross-validated AUC | test AUC |
|---|---|---|---|
| Baseline logistic regression | 0.745 | 0.745 | 0.740 |
| Lasso (`lambda.1se`, 40 variables) | 0.768 | 0.768 | 0.766 |
| Gradient boosting (500 trees) | 0.841 | 0.826 | **0.824** |

One-year hazard models (training: 2019 to 2021; testing: 2022 to 2025):

| model | test AUC | mean predicted vs observed failure rate in the test years |
|---|---|---|
| Hazard model | **0.747** | 0.72% to 0.78% against 0.95% to 1.39% |
| Hazard model with macro data | 0.690 | swings between 0.68% and 5.26% |

Each step is significant under DeLong's test (p < 2.2e-16). AUCs can only be compared within the same horizon.

What we found:

- **The accounts carry the ranking.** Five ratios already reach 0.740; boosting adds thresholds and interactions and reaches 0.824 with little overfitting. Its most used variables are the equity share, liquidity and size.
- **No model gets the level right.** The failure rate jumped from 1.4% to 2.7% (36-month) after Covid support ended, while every model trained on the earlier years stays between 1.4% and 1.9%.
- **The macro data does not help here.** Its effects are learned from only three training years in which the series barely moved, so the model extrapolates badly (OAT at 3%, electricity prices moving by +71% and -23%), and ranks firms worse than the plain hazard model.
- **The rating scale ranks well but needs recalibration.** The five classes keep their order every year. In the test years classes 1 to 4 (97% of firms) are underestimated by 50% to 90%. Rescaling each year by last year's observed-to-predicted ratio brings the portfolio level within 5% to 10% of the observed rate in 2024 and 2025, with one year of delay.

## Repository

```
├── sme_failure_scoring.qmd   the full analysis (Quarto, R)
├── docs/index.html           rendered report, served by GitHub Pages
├── images/                   figures referenced by the .qmd
└── LICENSE
```

## Running it

R 4.4 or later and Quarto. Install the packages:

```r
install.packages(c("arrow", "dplyr", "tidyr", "stringr", "lubridate", "purrr",
                   "ggplot2", "xml2", "archive", "xgboost", "ROCR", "DescTools",
                   "glmnet", "Matrix", "pROC", "scales"))
```

Then, with `failures_data/` in place:

```bash
quarto render sme_failure_scoring.qmd
```

The first run reads all BODACC files and fits the cross-validated Lasso and boosting models, which takes a long time; the results are cached in `data_processed/` for later runs. The macro series are downloaded from the ECB and INSEE APIs on the first run.

## Limits

- About two thirds of the failing commercial companies have no accounts in the file, so the model only covers firms that publish their accounts.
- Short history: accounts from 2016, and only three training years for the macro hazard model.
- Rows of the same firm are not independent, so p-values and confidence intervals are too optimistic; models are judged on out-of-time AUC instead.
- The level correction fixes the average, not the slope: after correction the riskiest class is overestimated.

## Next steps

Feed the hazard model with the Lasso or boosting information, add the macro data again once more years are available, and correct the slope of the predicted probabilities as well as their level.

## Authors

Maximilian Rosig, Paul Cros, Santiago Torres, Antonio Soria. Toulouse School of Economics.

MIT licence.
