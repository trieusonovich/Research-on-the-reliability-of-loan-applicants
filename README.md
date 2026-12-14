# Research on the Reliability of Loan Applicants

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-logistic%20regression-4B8BBE)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A retail bank asked: **do a borrower's number of children, marital status, income and education affect whether they repay a loan on time?** The answer is an input for the bank's credit scoring model. This project cleans 21,525 loan applications, compares late-payment rates with confidence intervals and chi-square tests, and then uses a logistic regression to check which factors still matter when all of them are considered together.

**Key findings**

- **Education is the strongest of the four factors.** Borrowers with higher education are late in **5.3%** of cases, against **9.0%** with secondary and **11.0%** with primary education. Holding everything else fixed, higher education cuts the odds of late payment by about 44%.
- **Marital status matters.** Single (9.8%) and cohabiting (9.3%) borrowers are riskier than married (7.5%), divorced (7.1%) and widowed (6.6%) ones, and the gap remains after controlling for age.
- **Children and income matter little.** Borrowers without children are late a bit less often (7.5% vs 9.2-9.5%), but the difference disappears once age, gender and marital status are held fixed. Income is not significant in the regression.
- **Factors outside the brief are just as important:** age (11.0% under 30 vs 4.9% at 60+), gender (men 10.3%, women 7.0%) and loan purpose (car and education loans riskier than real estate).
- All these factors together separate good and bad borrowers only modestly (**hold-out ROC AUC 0.645**). They are useful scoring inputs, but not enough on their own.

![Late-payment rate by the four factors](images/rates_four_factors.png)

---

## Table of Contents

- [Dataset](#dataset)
- [Data Cleaning](#data-cleaning)
- [Method](#method)
- [Results](#results)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Limitations and Next Steps](#limitations-and-next-steps)
- [Author](#author)

---

## Dataset

`data/scoring_data.csv` - **21,525 loan applicants** of a Russian retail bank, 12 columns. The dataset was provided by the course instructor. Category labels in the raw file are in Russian; the notebook translates them to English.

| Column | Description |
|---|---|
| `children` | Number of children |
| `days_employed` | Total length of employment, in days (unreliable - see below) |
| `dob_years` | Age in years |
| `education`, `education_id` | Education level and its numeric code |
| `family_status`, `family_status_id` | Marital status and its numeric code |
| `gender` | `F` / `M` |
| `income_type` | Employee, business partner, retiree, civil servant, ... |
| `debt` | **Target**: 1 = the borrower has been late with a loan repayment (8.1% of borrowers) |
| `total_income` | Monthly income, roubles |
| `purpose` | Loan purpose, 38 different free-text wordings |

## Data Cleaning

| Problem found | How it was handled |
|---|---|
| `education` written in different letter cases (`среднее`, `СРЕДНЕЕ`, `Среднее`) | Lower-cased and translated; **71 duplicates** then removed (before filling any missing values) |
| `total_income` and `days_employed` missing in the same 2,174 rows (10%) | Income filled with the **median of the same income type**, plus a flag `income_missing`. Late-payment rate is the same with and without the flag (8.1%), so the gap is not biased |
| `children` = 20 (76 rows) and -1 (47 rows) | Treated as typos for 2 and 1 |
| `dob_years` = 0 (101 rows) | Filled with the median age of the same income type |
| `days_employed` negative for most rows and up to **1,100 years** for retirees | Absolute value taken; values above 60 years set to missing. Not used in the analysis |
| `gender` = `XNA` (1 row) | Removed |
| 38 wordings of `purpose` | Grouped into 4 categories: real estate, car, education, wedding |

Result: **21,453 borrowers**, no missing values in the columns used. A cleaned English version is saved to `results/clean_data_en.csv`.

## Method

1. **Group comparison.** For each factor: number of borrowers, number who were late, late-payment rate with a **95% Wilson confidence interval**, and a **chi-square test** of independence. Income is compared both with the bands from the brief (A-E) and with quintiles, because the A and E bands hold only 25 and 22 borrowers.
2. **Logistic regression** (statsmodels) with all factors together: children, marital status, log income, education, age, gender, loan purpose and income type. Results are odds ratios with 95% CIs. Groups with fewer than 50 borrowers are merged into a larger group.
3. **Predictive check.** The same model is fitted on a random 80% of borrowers and scored on the other 20% with ROC AUC.

## Results

### The four factors in the brief

| Factor | Groups (late-payment rate) | Chi-square p | Significant in regression? |
|---|---|---|---|
| Children | 0: 7.5% - 1: 9.2% - 2: 9.5% - 3+: 8.2% | 0.0003 | No |
| Marital status | widowed 6.6% - divorced 7.1% - married 7.5% - civil partnership 9.3% - single 9.8% | < 0.0001 | Yes (single, civil partnership) |
| Income quintile | Q1 8.0% - Q2 8.4% - Q3 8.7% - Q4 8.4% - Q5 7.0% | 0.031 | No |
| Education | higher 5.3% - secondary 9.0% - incomplete higher 9.2% - primary 11.0% | < 0.0001 | Yes (higher) |

### Other factors

![Late-payment rate by other factors](images/rates_other_factors.png)

### Logistic regression (odds ratios)

![Odds ratios](images/logit_odds_ratios.png)

Significant at 5% (reference group in brackets): higher education **0.56** (secondary), each extra 10 years of age **0.81**, men **1.41** (women), car loans **1.34** and education loans **1.30** (real estate), civil partnership **1.44** and single **1.23** (married), civil servant **0.70** and business partner **0.82** (employee). Full table: `results/logit_odds_ratios.csv`.

### What changed from the first version of this analysis

- A filter on `days_employed` had silently dropped **3,443 of the 3,856 retirees**, one of the most reliable groups.
- All missing incomes were filled with one overall median, which made the two groups look as if they had **exactly the same median income**.
- The conclusion said divorced borrowers are less reliable and that risk rises with the number of children; neither holds in the data.
- "0% late" for 5 children and academic degree came from **9 and 6 borrowers**; these groups are now flagged as too small.
- Added confidence intervals, significance tests and a multivariate model, so each conclusion now has a measure of certainty.

## Project Structure

```
├── data/
│   └── scoring_data.csv                 # raw data (Russian labels)
├── images/                              # charts used in this README
├── results/
│   ├── clean_data_en.csv                # cleaned data, English labels
│   ├── chi_square_tests.csv
│   └── logit_odds_ratios.csv
├── loan_applicants_reliability.ipynb    # full analysis
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone https://github.com/trieusonovich/Research-on-the-reliability-of-loan-applicants.git
cd Research-on-the-reliability-of-loan-applicants
pip install -r requirements.txt
jupyter notebook loan_applicants_reliability.ipynb
```

The notebook uses relative paths and runs from top to bottom in under a minute.

## Limitations and Next Steps

- **Target definition.** `debt` says whether a borrower has *ever* been late, not whether they defaulted, and there is no date or loan amount, so the size of the loss cannot be studied.
- **Missing information.** Credit history, existing debt and loan size, the strongest predictors in real scoring, are not in the data. This is the main reason the AUC is only 0.645.
- **Employment length** is unusable in its current form; with the original definition of the field it could become a useful feature.
- **Next step:** build a proper scoring model (logistic regression with Weight of Evidence binning, or gradient boosting) with cross-validation, and compare it with this baseline.

## Tech Stack

Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, Matplotlib, Jupyter

## Author

**Nguyen Dinh Trieu** - [trieu31072004@gmail.com](mailto:trieu31072004@gmail.com)
