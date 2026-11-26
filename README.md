# Hillstrom Email A/B Test

Did a men's or women's merchandise e-mail increase purchases compared with no e-mail?

## Data
64,000 customers, randomly assigned to three groups, with outcomes tracked for two weeks.
Source: [Kevin Hillstrom, MineThatData E-Mail Analytics and Data Mining Challenge (2008)](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html).
The page states no licence or usage terms that I found, so the data is not included here.
Download it from that page and save it as `data/hillstrom.csv`.

## Method
- Primary outcome: conversion; primary comparisons: each e-mail vs no e-mail (no plan was committed before analysis)
- Balance: sample ratio test and standardized mean differences
- Two-proportion z-tests, Newcombe intervals, Bonferroni correction (alpha = 0.025)
- Bootstrap intervals for spend

## Results
| vs no e-mail | Conversion difference (97.5% CI) | Extra buyers per 1,000 |
|---|---|---|
| Men's | +0.68 pp (0.48 to 0.89) | 6.8 |
| Women's | +0.31 pp (0.13 to 0.50) | 3.1 |

Both e-mails increased conversion. In a secondary comparison, men's outperformed women's.

## Limitations
- A 2008 experiment, not a forecast of current campaign performance
- Only a two-week window; no e-mail costs, margins, unsubscribes or long-term effects
- Secondary results are exploratory
- 6,562 rows duplicate another row; kept because there is no customer ID
- Balance can be checked only on observed variables

## Run it
    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt

Then open `notebooks/ab_test.ipynb` and run all cells.