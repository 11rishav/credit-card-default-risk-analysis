# Credit Card Default & Credit Risk Analysis (Banking)

**Tools:** Python (Pandas, NumPy, Matplotlib, Seaborn) · SQL (SQLite: CTEs, window functions)

## Business problem
A bank's credit card risk team needs two answers before its monthly portfolio review:
1. **Can the portfolio data be trusted?** Profile and validate every record, and log exceptions the way an assurance review would.
2. **Who is likely to default next month?** Find the drivers of default and group customers into explainable risk segments so the bank can tighten limits and prioritise collections.

## Dataset
[Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) (UCI Machine Learning Repository; also on [Kaggle](https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset)):
**30,000** credit card clients and **23** attributes (licensed CC BY 4.0; citation: Yeh, I. (2009). *Default of Credit Card Clients*. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H), covering credit limit, demographics, 6 months (Apr–Sep 2005) of repayment status, bill amounts and payments, plus a flag for default in the following month.

## Approach
| Step | What was done |
|---|---|
| 1. Profiling | Data types, nulls, distinct values, ranges, duplicate checks |
| 2. Data quality checks | 10 rule-based checks (undocumented codes, invalid limits/ages, bill above limit, negative amounts), with an exception report (`output/data_quality_exceptions.csv`) |
| 3. Cleaning | Each decision documented: undocumented EDUCATION / MARRIAGE codes → "Others"; repayment codes -2 / 0 → "no delay"; credit balances kept |
| 4. Feature building | Age band, limit band, utilisation (bill ÷ limit), months delayed, 6-month repayment ratio |
| 5. Default-risk analysis | Default rate by repayment status, limit, utilisation, age, education; monthly delinquency trend; correlation with default |
| 6. Risk segmentation | Transparent points-based scorecard → High / Medium / Low risk segments |
| 7. SQL | 5 queries using CTEs, `RANK`, `ROW_NUMBER` and running totals (`sql/risk_analysis.sql`) |
| 8. Export | Cleaned dataset with risk segments, ready for a Power BI dashboard (`output/credit_card_clean.csv`) |

## Key findings
| Metric | Result |
|---|---|
| Portfolio default rate | **22.1%** (6,636 of 30,000 clients) |
| Data quality | 5 of 10 checks raised exceptions; **345** undocumented EDUCATION codes and **54** undocumented MARRIAGE codes remapped to "Others"; **98.7%** of records pass all hard checks |
| Repayment status | On-time payers default at **13.8%** vs **69.1%** for clients 2 months late |
| Credit limit | **31.8%** default rate at limits ≤ NT$50K vs **11.2%** above NT$500K |
| Utilisation | **27.6%** default rate at 60–90% utilisation vs **18.3%** below 30% |
| Risk segmentation | High-risk segment = **15.9%** of clients but **43.8%** of all defaults (default rate **61.0%**) |

**Data quality exception report**

| Check | Records flagged | % | Status |
|---|---:|---:|---|
| Duplicate customer ID | 0 | 0.00 | PASS |
| Missing values in any field | 0 | 0.00 | PASS |
| EDUCATION code not documented (0, 5, 6) | 345 | 1.15 | EXCEPTION |
| MARRIAGE code not documented (0) | 54 | 0.18 | EXCEPTION |
| Repayment status not documented (-2 or 0) | 25,939 | 86.46 | EXCEPTION* |
| Credit limit ≤ 0 | 0 | 0.00 | PASS |
| Age outside 18–100 | 0 | 0.00 | PASS |
| Negative bill amount (credit balance) | 1,930 | 6.43 | EXCEPTION |
| Latest bill above credit limit | 2,115 | 7.05 | EXCEPTION |
| Negative payment amount | 0 | 0.00 | PASS |

\* Codes -2 (no spending) and 0 (revolving credit, minimum paid) are widely used in the data but missing from the official data dictionary. They are treated as "no delay" and documented, not deleted.

**Risk segments**

| Segment | Clients | Share of clients | Default rate | Share of defaults |
|---|---:|---:|---:|---:|
| Low | 17,033 | 56.8% | 12.1% | 31.1% |
| Medium | 8,203 | 27.3% | 20.3% | 25.2% |
| High | 4,764 | 15.9% | 61.0% | 43.8% |

## Visuals
![Data quality exceptions](images/01_data_quality_exceptions.png)
![Default rate drivers](images/02_default_rate_drivers.png)
![Monthly delinquency trend](images/03_monthly_delinquency_trend.png)
![Correlation with default](images/04_correlation_with_default.png)
![Risk segments](images/05_risk_segments.png)

## Recommendations for the risk team
- Use the **latest repayment status** as the first trigger for collections calls: clients 2+ months late default at ~70%, five times the on-time rate.
- Focus limit reviews and early reminders on the **High-risk** segment: 16% of clients who account for 44% of defaults.
- Watch **low-limit (≤ NT$50K)** cards closely: they default at nearly 3× the rate of limits above NT$500K.
- Add the 10 data quality checks to the monthly data load, so undocumented codes are caught before reporting.

## Repository structure
```
├── credit_card_risk_analysis.ipynb   # full analysis
├── sql/risk_analysis.sql             # SQL queries (CTEs, window functions)
├── data/                             # UCI_Credit_Card.csv (raw data) + data dictionary
├── images/                           # charts saved by the notebook
└── output/                           # cleaned data, exception report, risk segments, key findings
```

## How to run
1. Clone this repository (the raw data is already in `data/`).
2. `pip install pandas numpy matplotlib seaborn`
3. Run `credit_card_risk_analysis.ipynb` from top to bottom.

---
**Author:** Rishav Singh · [LinkedIn](https://www.linkedin.com/in/singhrishav/) · [GitHub](https://github.com/11rishav)
