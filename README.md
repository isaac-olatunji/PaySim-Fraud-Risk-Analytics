<p align="center">
  <img src="Assets/cover-banner.png" alt="PaySim Fraud Risk Analytics cover banner" width="100%">
</p>

# PaySim Fraud Risk Analytics

**A Python and Power BI portfolio project that shows where observed fraud concentrates, how it behaves, and which patterns deserve investigation first in a synthetic mobile money dataset.**

> **Important:** PaySim is synthetic. These results describe patterns in the dataset. They are not verified facts about real banks, confirmed financial losses, or production ready fraud rules.

---

## At a glance

| Metric | Result |
|---|---|
| Transactions analysed | 6,362,620 |
| Fraud-labelled transactions | 8,213 |
| Observed fraud rate | 0.13% |
| Fraud-labelled transaction value | about $12.06B (1.05% of total value) |
| Riskiest transaction type | TRANSFER (0.77% fraud rate vs 0.18% for CASH_OUT) |
| Strongest investigation lead | Exact $10M transactions: 8.95% fraud rate (287 of 3,207) |

**The story in one line:** fraud is rare by count (0.13%) but concentrates in high value TRANSFER and CASH_OUT transactions, where fraud rates in the top amount bands run many times above the average.

---

## Business questions

1. How common is observed fraud compared with all transactions and transaction value?
2. How does observed fraud vary by transaction type and amount band?
3. How do origin and destination balance patterns differ between fraud-labelled and legitimate transactions?
4. Which high value transaction patterns may warrant further investigation?

The report is **descriptive and diagnostic**. It is not a real time fraud detector.

---

## Dashboard walkthrough

### Page 1: Fraud Risk Overview
*How significant is the fraud problem?*

![Fraud Risk Overview](Screenshots/Executive-Overview/Fraud-Risk-Overview.png)

Executive view of transaction volume and value, observed fraud volume and value, and fraud activity across 743 simulation steps.

### Page 2: Risk Concentration
*Which transaction types and value ranges carry the greatest observed fraud exposure?*

![Risk Concentration](Screenshots/Risk-Concentration/Risk-Concentration-overview.png)

Compares observed fraud rates and fraud-labelled value by transaction type and amount band, with a transaction type by amount band risk matrix and an exact $10M investigation lead.

### Page 3: Fraud Behavior
*What do fraud-labelled transactions look like at the balance level?*

![Fraud Behavior](Screenshots/Fraud-Behaviour/Fraud-Behaviour-Overview.png)

Explores origin balance depletion, how much of the origin balance each transaction takes, balance discrepancies and behavior segments. Comparisons are limited to CASH_OUT and TRANSFER, the only types with fraud-labelled transactions.

### Page 4: Fraud Monitoring & Investigation
*Which transaction patterns warrant further investigation?*

![Fraud Monitoring and Investigation](Screenshots/Fraud-Monitoring-&-Investigation/Fraud-Monitoring-&-Investigation-Summary.png)

Summarizes four investigation thresholds (over $500K, over $1M, over $5M and exactly $10M) and compares separate scatter plots for fraud-labelled and legitimate transactions.

Every chart carries a tooltip with supporting counts, so small groups can be read next to their transaction volumes.

---

## Key findings

All findings describe the synthetic PaySim dataset used in this project.

**1. Fraud is rare by count but material by value.**
Fraud-labelled transactions are 0.13% of all transactions yet carry about $12.06B, or 1.05% of total transaction value.

**2. Fraud appears in only two transaction types.**
All 8,213 fraud-labelled transactions are CASH_OUT (4,116) or TRANSFER (4,097). TRANSFER has the higher observed fraud rate (0.7688% vs 0.1840%).

**3. Observed fraud rate climbs steeply with amount.**

| Amount band | Observed fraud rate |
|---|---:|
| $0 to 10K | 0.02% |
| $10K to 50K | 0.05% |
| $50K to 100K | 0.09% |
| $100K to 500K | 0.11% |
| $500K to 1M | 0.55% |
| $1M to 5M | 1.65% |
| $5M to 10M | 7.79% |
| $10M+ | 5.08% |

**4. Investigation thresholds sharpen the signal.**

| Indicator | Transactions | Fraud-labelled | Observed fraud rate | Fraud-labelled amount |
|---|---:|---:|---:|---:|
| Amount > $500K | 340,284 | 3,864 | about 1.14% | about $11.302B |
| Amount > $1M | 130,626 | 2,706 | about 2.07% | about $10.461B |
| Amount > $5M | 11,515 | 744 | about 6.46% | about $6.113B |
| Amount exactly $10M | 3,207 | 287 | about 8.95% | about $2.870B |

These groups overlap. A transaction over $5M is also over $1M and $500K, so the rows must not be summed.

**5. Origin balance depletion is far more common in fraud-labelled transactions.**
Counting only accounts that held funds before the transaction, 97.55% of fraud-labelled CASH_OUT and TRANSFER transactions emptied the origin account, against 42.72% of legitimate ones. It is a strong ingredient but not a rule on its own: among depleted transactions only 0.43% of CASH_OUT and 1.72% of TRANSFER are fraud-labelled.

**6. Balance discrepancies point in opposite directions on each side.**
Comparing CASH_OUT and TRANSFER only, fraud-labelled transactions average about $10.69K of absolute origin discrepancy against about $286.8K for legitimate ones. On the destination side the pattern reverses: about $745.14K for fraud-labelled against about $44.3K for legitimate. These are descriptive differences, not causal explanations.

**7. Destinations rarely repeat.**
8,169 unique destinations received the 8,213 fraud-labelled transactions, and only 44 received more than one. No repeated fraud originators were found.

**8. Fraud-labelled amounts stop at $10M.**
On Page 4, fraud-labelled amounts never exceed $10M while legitimate amounts reach beyond $50M. The two scatter plots use very different axis ranges, so positions should not be compared directly.

**9. The exact $10M lead is mostly a CASH_OUT story.**
All 142 CASH_OUT transactions at exactly $10M are fraud-labelled (100%), against 145 of 3,065 TRANSFER transactions (4.73%).

**10. Fraud concentrates where a transaction takes 75% to 100% of the origin balance.**
Among accounts that held funds, 44.76% of TRANSFER and 7.68% of CASH_OUT transactions in that band are fraud-labelled. Every other ratio band is under 1%.

**11. Combining signals isolates near certain segments.**
CASH_OUT transactions over $1M with a depleted origin are 98.28% fraud-labelled, and CASH_OUT at exactly $10M is 100%. The TRANSFER equivalents are much lower (1.93% and 4.73%), so TRANSFER risk is spread across many more legitimate transactions.

**12. The source system's own flag catches very little.**
`isFlaggedFraud` marks 16 of 8,213 fraud-labelled transactions (0.19%), with no false flags.

> Fraud-labelled transaction amount is not independently verified financial loss.

---

## Data quality

- 6,362,620 rows and 11 raw columns, with no missing values, negative amounts or invalid labels
- No exact duplicate rows, checked across the full file and not only within chunks
- Row counts, fraud counts, total amount and fraud amount reconcile between the raw and processed files
- Twelve numbered scripts, each writing a validation or findings report to `reports/`

See [analysis pipeline](docs/analysis-pipeline.md) for the full list and for the definitions used across the scripts and the dashboard.

---

## Tools and techniques

| Layer | Tools |
|---|---|
| Data preparation | Python (pandas, numpy), chunked processing of a 6.36M row file in 12 numbered scripts |
| Feature engineering | 17 engineered features across amount, balance and behavior groups |
| Modeling and measures | Power BI Desktop, DAX |
| Report design | Four page interactive report with slicers, matrices, scatter plots, tooltips and page navigation |

### Feature engineering highlights

- Transaction type flags for CASH_OUT and TRANSFER
- Amount threshold indicators for over $500K, over $1M and over $5M, plus an exact $10M indicator
- Eight amount bands from $0 to 10K up to $10M+
- Expected vs recorded balance discrepancies for origin and destination accounts
- Origin balance depletion flag
- Transaction amount relative to original origin balance
- Behavior segments built from defined transaction and balance conditions

The "over" thresholds use strict greater than logic. Exact $10M is a separate condition. Discrepancies and behavior segments are diagnostic features, not proof of fraud.

### Data quality controls

The preparation workflow validates row counts, fraud counts and transaction value totals against the source data.

### DAX highlights

Core rates and amounts, a 25 step rolling fraud rate, and a disconnected indicator table that drives the Page 4 investigation summary. See [DAX measures](docs/dax-measures.md).

---

## Dataset

- **Source:** [PaySim1 on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1)
- **Raw file:** `PS_20174392719_1491204439457_log.csv`
- **Rows:** 6,362,620
- **Raw columns:** 11
- **Processed columns:** 28 (including 17 engineered features)
- **Simulation steps:** 743

The `isFraud` field is a retrospective outcome label, not information available when a real transaction is first evaluated.

---

## Limitations and responsible interpretation

- PaySim is synthetic, not a sample of real bank transactions.
- `isFraud` is retrospective and would not be known at the time of a live decision.
- Fraud-labelled value is not confirmed loss.
- Threshold groups overlap and are not additive.
- Descriptive associations do not establish causation.
- The exact $10M pattern is a dataset specific lead, not a universal fraud rule.
- Depletion and discrepancy comparisons are restricted to CASH_OUT and TRANSFER, the only types that contain fraud-labelled transactions.
- Separate scatter plots use different axis ranges and should not be compared directly.
- This project does not build or validate a production fraud detection model.
- Any operational use would need real world data, temporal validation, leakage checks, precision and recall, false positive analysis, cost sensitive evaluation, governance and ongoing monitoring.

---

## Repository structure

```text
paysim-fraud-risk-analytics/
├── README.md
├── requirements.txt
├── .gitignore
├── assets/
│   └── cover-banner.png
├── data/
│   ├── raw/                    (not committed)
│   └── processed/              (not committed)
├── scripts/
│   ├── 01_validate_raw_data.py
│   ├── 02_business_validation.py
│   ├── 03_full_dataset_duplicate_check.py
│   ├── 04_balance_discrepancy_investigation.py
│   ├── 05_balance_discrepancy_analysis.py
│   ├── 06_fraud_concentration_analysis.py
│   ├── 07_fraud_amount_and_pattern_analysis.py
│   ├── 08_fraud_behavior_analysis.py
│   ├── 09_create_fraud_features.py
│   ├── 10_validate_engineered_data.py
│   ├── 11_create_analytical_summaries.py
│   └── 12_consolidate_findings.py
├── reports/                    (one .txt report per script)
├── powerbi/
│   └── paysim_fraud_risk_analytics.pbix
├── screenshots/
│   └── p1-01-full-page.png ... p4-05-fraud-scatter.png
└── docs/
    ├── project-documentation.md
    ├── analysis-pipeline.md
    ├── methodology-and-findings.md
    ├── data-dictionary.md
    ├── dax-measures.md
    └── screenshot-captions.md
```

Rename paths to match the files you actually publish.

---

## Reproduction

```bash
pip install -r requirements.txt
```

1. Download PaySim1 from [Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1) and place `PS_20174392719_1491204439457_log.csv` in `data/raw/`.
2. Run the scripts in order from the repository root:
   ```bash
   python scripts/01_validate_raw_data.py
   python scripts/02_business_validation.py
   python scripts/03_full_dataset_duplicate_check.py
   python scripts/04_balance_discrepancy_investigation.py
   python scripts/05_balance_discrepancy_analysis.py
   python scripts/06_fraud_concentration_analysis.py
   python scripts/07_fraud_amount_and_pattern_analysis.py
   python scripts/08_fraud_behavior_analysis.py
   python scripts/09_create_fraud_features.py
   python scripts/10_validate_engineered_data.py
   python scripts/11_create_analytical_summaries.py
   python scripts/12_consolidate_findings.py
   ```
3. Script 09 writes `data/processed/paysim_fraud_features.csv`, the file Power BI reads.
4. Open the Power BI file and update the data source path if needed.
5. Compare the validation reports in `reports/` with the figures above.

The raw and processed CSV files are not committed. Check the dataset terms before redistributing any data.

---

## Documentation

- [Project documentation](docs/project-documentation.md)
- [Analysis pipeline and validation](docs/analysis-pipeline.md)
- [Methodology and findings](docs/methodology-and-findings.md)
- [Data dictionary](docs/data-dictionary.md)
- [DAX measures](docs/dax-measures.md)
- [Screenshot titles and captions](docs/screenshot-captions.md)

---

## What I would do next

- Pin dependency versions.
- Align or log scale the Page 4 scatter plots so they can be compared fairly.
- Evaluate predictive approaches only with proper train and test design and temporal validation.
- Report precision, recall, false positive rates and operational cost before recommending any alert threshold.
- Improve accessibility with consistent contrast and clear labels.

---

## About

Built by **Isaac Olatunji**, Business Intelligence Analyst.

*The goal is not to have more data. The goal is to have better decisions.*

[GitHub](https://github.com/isaactheanalyst) | [LinkedIn](https://linkedin.com/in/olatunjiisaac)

Dataset: PaySim1 via Kaggle. Tools: Python and Microsoft Power BI.
