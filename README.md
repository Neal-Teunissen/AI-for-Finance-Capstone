# Pricing the Unguaranteed Slice: ML underwriting for U.S. SBA 7(a) loans

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Neal-Teunissen/AI-for-Finance-Capstone/blob/main/ML_Underwriting_Capstone.ipynb)

Under the SBA 7(a) programme a private lender makes the loan and the U.S. Small Business Administration guarantees part of it; the lender keeps the risk on the **unguaranteed slice**. This project asks whether a gradient-boosting model, using only information available on the day of approval, identifies the loans that will be charged off within six years better than a logistic-regression scorecard, and how much of the lender's unguaranteed loss an approval rule based on it would have avoided. Using 515,415 disbursed loans approved in FY2010–2020, the models are trained on FY2010–2016, tuned on FY2017 and tested once, out of time, on FY2018–2020. A forensic test shows that the SBA's loan-term field leaks the outcome (validation AUC 0.969 with it versus 0.725 without), so it is excluded. Gradient boosting ranks risk significantly better than the scorecard (test AUC gain +0.023, 95% CI +0.020 to +0.027), but the money value of that gain is small and depends on the margin assumption, and 86% of the losses sit in defaults that no model flags.

## How to run

**Google Colab (one click).** Click the badge above, then *Runtime → Run all*. No uploads are needed: the notebook downloads the frozen data files from this repository.

**Quick or full.** The first code cell has a drop-down menu, `RUN_MODE`:

* **quick** (default, about 2 minutes on a 12-core laptop): reuses the search results of the full run (tuning grids, bootstrap draws, extra seeds and embargo tuning, read from `results.json`), fits only the chosen models and recomputes everything else. The results are identical to the full run.
* **full** (about 4–6 minutes on a 12-core laptop, longer on Colab's free tier): runs every search from scratch.

**Locally.**

```
pip install -r requirements.txt
jupyter notebook ML_Underwriting_Capstone.ipynb
```

then *Run all*. Python 3.10 or newer. The notebook only uses relative paths.

The notebook is saved with all outputs, so the results can also be read on GitHub without running it.

## Repository structure

```
ML_Underwriting_Capstone.ipynb              the notebook (16 sections, executed, with outputs)
README.md
requirements.txt                            package versions used for the saved run
sba7a_fy2010_2020_asof_2026-09-30.parquet   frozen SBA 7(a) snapshot (needed columns only)
fred_dprime.csv                             bank prime loan rate (FRED DPRIME)
fig1 ... fig5 *.png                         the five figures (300 dpi)
results.json                                every number quoted in the report
table*.csv, robust_by_vintage.csv, tuning_gbm.csv   result tables

When the notebook runs, it creates the folders data/, figures/ and outputs/
next to itself and writes its files there.```

## Data sources

* **U.S. Small Business Administration, 7(a) FOIA loan-level data** (public domain), snapshot as of 30 September 2026. https://data.sba.gov/dataset/7a-504-foia
* **Federal Reserve Bank of St. Louis, Bank Prime Loan Rate (DPRIME)**, FRED. https://fred.stlouisfed.org/series/DPRIME

Borrower names and addresses are not kept.

## Why the data are frozen

The SBA replaces its FOIA files every quarter, and the label (charged off within six years or not) depends on the snapshot date. A newer file would change the labels and therefore every result. The file `sba7a_fy2010_2020_asof_2026-09-30.parquet` in this repository holds the exact snapshot used (as of 30 September 2026, only the needed columns and FY2010–2020 vintages), so every run gives identical numbers. It also avoids the FRED website, which often hangs when called from Colab. The notebook tries this frozen copy first; only if it cannot be reached does it fall back to the original SBA and FRED sources and rebuild the same snapshot.

## Headline results (test vintages FY2018–2020)

| Model | Test AUC | Average precision | Brier score | Net value at 10% decline (US$ m) | AUC, embargoed design |
|---|---|---|---|---|---|
| Industry benchmark | 0.550 | 0.057 | 0.0473 | -72.1 | 0.531 |
| Logistic regression | 0.713 | 0.105 | 0.0463 | +6.8 | 0.678 |
| Random forest | 0.729 | 0.116 | 0.0460 | +10.1 | – |
| Gradient boosting | 0.736 | 0.118 | 0.0459 | +9.2 | 0.685 |

* Net value = unguaranteed losses avoided minus interest income forgone when the riskiest 10% of applicants are declined, with an assumed 3% annual net margin (a scenario assumption).
* Total unguaranteed losses on the test vintages: US$ 264.5 m.
* Embargoed design: a version a lender could have used in real time (train FY2010, validate FY2011).

All numbers are read from `outputs/results.json`.

## Author and course

Neal Teunissen · Master in Finance (MIF AG2) · AI for Finance · IE Business School · Prof. Josep Gisbert · 10 December 2026
