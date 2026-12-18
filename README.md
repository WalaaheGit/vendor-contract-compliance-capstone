# Vendor Contract Compliance: Detecting Billing Discrepancies with ML, NLP, and Rule-Based Auditing

**UC Berkeley Professional Certificate in Machine Learning and AI: Capstone Project**

**Author:** Walaa Elcott | **Final report:** [reports/Capstone_Report.docx](reports/Capstone_Report.docx)

> **Disclaimer: all data in this project is synthetic.** Vendor names such as Microsoft/Azure, Oracle, Deloitte, and AWS are used only as realistic labels. All invoices, contracts, billing discrepancies, "overbilling exposure" amounts, and compliance results were randomly generated for this academic project. They do not describe, and must not be read as claims about, any real company's billing practices or contracts.

## Executive summary

Organizations pay thousands of vendor invoices against negotiated contracts. Overbilling, duplicate invoices, and charges above agreed monthly caps are often caught late, if at all. This project builds an end-to-end audit workflow on synthetic data covering 20 vendors, 20 contracts, 8,683 invoices (2024–2026), and 360 contract clauses. It combines:

- **Exploratory analysis** of billing deviations, seasonality, and financial exposure
- **Classification and regression** models benchmarked against a transparent contract-rate rule
- **Time-series forecasting** of monthly spend with a historically calibrated anomaly alert
- **NLP clause classification** (TF-IDF) and regex term extraction from contract text
- An **integrated compliance audit** that extracts contract terms from text, reconciles them to the contract master, and flags invoices for review

**Key finding:** When the contract rate and units are known, an explicit rule (`units × rate`, ±5% tolerance) detects rate discrepancies exactly. ML adds value for *routing* contract text (clause classification) and *forecasting* spend, not for replacing deterministic contract checks.

## Research question

Can machine learning and NLP help identify vendor invoices that deviate from contractual terms? Which parts of the problem are better solved by explicit business rules?

## Data

All data are **synthetic** and stored in [`data/`](data/):

| File | Rows | Description |
|---|---|---|
| `vendors.csv` | 20 | Vendor name, category, risk level, region |
| `contracts.csv` | 20 | Contract rate, payment terms (Net 30/45/60), monthly billing cap, per-service-order billing, dates |
| `invoices.csv` | 8,683 | Units, invoice/expected amounts, payment dates, compliance label, injected spikes, duplicate references |
| `contract_clauses.csv` | 360 | Clause text labelled into 6 types (Billing Rate, Billing Limit, Payment Terms, Penalty, Renewal, SLA) |

Compliance labels: 68.6% Compliant, 21.7% Overbilled, 9.7% Underbilled (±5% of `units × rate`). About 12 invoices are issued per contract per month against an aggregate monthly cap. 8% of invoices are paid after their Net terms.

## Project structure

```text
├── README.md
├── requirements.txt
├── data/          # four synthetic input CSVs
├── notebooks/     # six analysis notebooks, run in order
├── outputs/       # audit reports exported by notebook 06
└── reports/       # final capstone report (Word)
```

## Notebooks

Install dependencies with `pip install -r requirements.txt`. Then open each notebook from the `notebooks/` folder and run **Kernel → Restart & Run All**. Each notebook locates `data/` automatically.

| Notebook | Focus | Main result (2026 holdout unless stated) |
|---|---|---|
| [01 – Exploratory Data Analysis](notebooks/01_exploratory_data_analysis.ipynb) | Data quality, joins, class balance, exposure, seasonality, leakage, monthly caps | $4.25M gross overbilling and $1.48M gross underbilling exposure; Q4 volume ≈ 1.22× other months; 43 duplicate invoices; 64 of 720 contract-months over cap |
| [02 – Classification](notebooks/02_classification_models.ipynb) | Logistic Regression, Decision Tree, Random Forest vs. majority and contract-rule baselines | Contract rule: macro F1 = 1.00. Best ML (Random Forest): accuracy 0.75, macro F1 0.45. Pre-invoice risk models = majority baseline |
| [03 – Regression](notebooks/03_regression_analysis.ipynb) | Predicting invoice amount with Linear, Ridge, Random Forest | Contract baseline MAE $730; best ML (Linear + `units × rate` feature) MAE $833, R² 0.966 |
| [04 – Time Series](notebooks/04_time_series_analysis.ipynb) | Decomposition, ACF, naive / seasonal-naive / Holt-Winters forecasts, spend alerts | Holt-Winters WAPE 3.97% vs. seasonal-naive 4.27%; 2 months (Jul, Oct 2026) exceed the training-calibrated alert threshold |
| [05 – NLP Clause Classification](notebooks/05_nlp_contract_classification.ipynb) | TF-IDF with Naive Bayes, Logistic Regression, Linear SVM; contract-grouped split | Macro F1 = 1.00 on held-out contracts (template-based text, so optimistic) |
| [06 – Integrated Compliance Audit](notebooks/06_integrated_contract_compliance.ipynb) | Clause classification → term extraction → reconciliation → invoice audit → vendor report | Extracted terms match the contract master for 20/20 contracts. The rate audit flags 1,882 overbilled and 844 underbilled invoices. Other controls flag 43 duplicates, 692 late payments, and 64 over-cap contract-months; 3,718 invoices (43%) need review in total. Reports go to `outputs/` |

## Methodology highlights

- **Leakage control:** `ExpectedAmount`, `BillingDifference`, `PercentageDifference`, and the labels are excluded from model inputs. A separate "pre-invoice" experiment uses only information available before an invoice arrives.
- **Honest evaluation:** chronological split (train 2024–2025, test 2026) for tabular and time-series models. Contract-grouped split for NLP. Every model is compared against a majority/naive baseline *and* a transparent business rule.
- **Imbalance-aware metrics:** macro F1, balanced accuracy, and per-class recall alongside accuracy. MAE/RMSE/R² and WAPE for regression and forecasting.
- **Separation of concerns:** ML classifies text and forecasts spend. Explicit, auditable rules decide compliance.

## Findings and recommendations

1. **Use rules for rate compliance.** The contract-rate check is exact, transparent, and outperforms every ML model on this task.
2. **Use ML where rules are hard to write.** Clause classification routes contract text to the correct extraction logic. Forecasting supports budgeting and highlights unusual months for review.
3. **Audit dimensions separately.** Rate deviations, duplicate invoices, late payments, and monthly-cap breaches are distinct controls and should not be merged into one label.
4. **Prioritize by exposure.** Azure Services, Deloitte, and Databricks carry the largest simulated overbilling exposure.
5. **Watch year-end caps.** Most monthly-cap breaches fall in Q4, when service volume rises about 22%. Caps or approvals should be planned around the seasonal surge.

## Limitations

- Data are synthetic. Labels, seasonality, spikes, and duplicates were injected by the generator, so results show methodology, not real-world performance.
- Contract clauses come from repeated templates generated from the same contract table. NLP scores and extraction agreement are therefore optimistic and are internal consistency checks.
- The ±5% tolerance, monthly caps (about 1.3× typical monthly contracted volume), and the 8% late-payment rate are simulated settings. They would need recalibration on real contracts and payment data.
- `DuplicateOfInvoiceID` is a ground-truth flag that would not exist in production.

## Next steps

- Validate on real (anonymized) contracts and invoices with independently labelled discrepancies.
- Build a production duplicate detector (vendor + period + amount + line-item similarity).
- Extract terms from longer, more varied contract documents. Optionally add retrieval-augmented generation (RAG) for contract Q&A.
- Add vendor-history features (lagged error rates) for prospective risk scoring.

## Requirements

Python 3.10+ with the packages in [`requirements.txt`](requirements.txt). All notebooks were verified with a clean Restart & Run All (no errors or warnings) using Python 3.14, pandas 3.0, scikit-learn 1.9, and statsmodels 0.15.
