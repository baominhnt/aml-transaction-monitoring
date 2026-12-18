# AML Alert Review: Transaction Monitoring with BigQuery, Python and Hex

A transaction-monitoring system that screens bank payments and ranks them by how urgently an analyst should review them for money laundering.

> An alert is a warning for an analyst to check, **not** proof of money laundering. Bank data alone can't show who is behind a payment or why.

### Scope: transaction monitoring only

In an AML program, transaction monitoring is one control among several. It flags unusual payment behaviour and generates alerts. Investigators then review each alert against the customer's **KYC/CDD** record (identity, beneficial ownership, expected activity, source of funds), screen for **sanctions, PEP status and adverse media**, and decide whether to escalate or file a **suspicious activity report (SAR)**.

This dataset has transactions and account ownership but **no customer metadata**, so the KYC/CDD and screening steps can't be done here. The project covers the first stage only: detecting and prioritising alerts for review.

### Links

| | |
|---|---|
| **Live app** | [AML Alert Review](https://app.hex.tech/01a26613-84b5-7109-8a4c-ce624a9ea096/app/AML-Alert-Review-035FQEnGbKNz7ZrhxcX8dL/latest): dashboard plus a page to investigate any of the 4,456 alerts |
| **Full analysis with results** | [Hex project: code and outputs](https://app.hex.tech/01a26613-84b5-7109-8a4c-ce624a9ea096/hex/035Cz2jYWV5SzBJSaPiyGM) |

### Why the notebook here shows no SQL results

The project was built in **Hex**, a notebook tool where SQL and Python cells run side by side against BigQuery. When Hex exports a project as `.ipynb`, it turns every SQL cell into commented-out Python and **leaves out the query results**. So in `analysis/AML_EDA_1.ipynb` you can read every query, but you won't see the tables they returned. The Python cells keep their outputs.

**To see the code together with every result, open the [Hex project](https://app.hex.tech/01a26613-84b5-7109-8a4c-ce624a9ea096/hex/035Cz2jYWV5SzBJSaPiyGM)target="_blank".** The written findings under each section of the notebook quote the key numbers, so the GitHub copy can still be read on its own.

The first few cells of the export (`hex_timezone`, `hex_project_id` and similar) are added by Hex and aren't part of the analysis. Where a Python cell reads `dataframe_34`, that is the result of the SQL cell directly above it in Hex.

---

## Results

Tested once on three unseen days (September 8–10, 2022). The rules, model and alert cut-off were all fixed on earlier days, with no retraining.

| | |
|---|---|
| Payments screened | 1,317,522 |
| Passed the screening rule | 154,688 (1,297 of the 1,493 laundering payments) |
| High-priority alerts | 4,456 |
| Laundering caught | 889 of 1,493 (about 60%) |
| Alerts that are laundering | 19.95% |
| PR-AUC, gradient boosting | **0.488** (logistic regression: 0.407) |

**By scheme type:** the alerts catch 82% to 91% of payments in every listed laundering scheme (fan-in, fan-out, cycle, scatter-gather and others). They catch only 15.3% of laundering that belongs to no listed scheme, so the system should sit alongside other controls.

---

## How it works

```
5.1M payments (BigQuery)
   │
   ├─ 1. Clean     drop the broken Sep 11–18 tail, join accounts and owners,
   │               convert amounts to USD
   ├─ 2. Features  72-hour look-back per account: payment counts, distinct
   │               counterparties, money in and out, pass-through
   ├─ 3. Screen    Rule B: ACH payments between different owners
   ├─ 4. Score     gradient boosting ranks the screened payments
   └─ 5. Alert     payments above a cut-off fixed on validation days
                   become high priority
```

Very busy "hub" accounts (1,000+ payments in 72 hours) carry most of the laundering that rule B misses. They are flagged separately (rule H) for an account-level review, not as payment alerts.

| Period | Dates | Use |
|---|---|---|
| Warm-up | Sep 1 | Builds history for the 72-hour features |
| Train | Sep 2–5 | Fits rules and models |
| Validation | Sep 6–7 | Chooses the model and cut-off |
| Test | Sep 8–10 | Final check, used once |

### Key findings that shaped the design

| Finding | Led to |
|---|---|
| ACH holds 4,483 of the 5,177 laundering payments | Screening rule B |
| Payments between different owners are far riskier than within one owner | Screening rule B |
| Laundering peaks from 11:00 to 16:59 | `peak_hours` feature |
| Schemes last a median of 9 to 48 hours; 90.1% of forwarded laundering money moves on within 72 hours | 72-hour look-back window |
| Laundering senders pay more accounts and pass more money on | Counterparty and pass-through features |
| First-time payments of $5,000–25,000 are the riskiest band | Amount handled by gradient boosting |

---

## Repository contents

| Path | Contents |
|---|---|
| `analysis/AML_EDA_1.ipynb` | Hex export of the full analysis: EDA, features, screening, modelling, final test, app data |
| `analysis/query_results/` | CSV downloads of the main SQL results from Hex |
| `analysis/sql_35_2026-12-15T0024.csv` | Frozen training and validation data used by the modelling cells |
| `app/AML_Alert_App.ipynb` | Hex export of the AML Alert Review app |
| `app/dash_*.csv` | The six data files the app reads, created by section 5 of the analysis notebook |
| `sql/` | Table-building SQL run in the BigQuery console |
| `scripts/convert_to_parquet.py` | Converts the raw Kaggle files to Parquet for loading into BigQuery |

Every data file in this repository was produced by the project itself: either downloaded from a Hex query or written by a notebook cell. The code that created each one is in the notebooks or `sql/`.

---

## Tech stack

- **BigQuery (SQL):** data storage, cleaning, rolling-window features, screening rules
- **Python (pandas, scikit-learn 1.9.1, matplotlib):** logistic regression baseline, gradient boosting model, evaluation
- **Hex:** notebook environment and the published app

## Run it yourself

**The app** needs only this repository:

```bash
pip install pandas matplotlib jupyter
jupyter notebook app/AML_Alert_App.ipynb
```

Change `alert_rank` to look at a different alert.

**The full pipeline** needs a Google Cloud project with BigQuery:

1. Download the HI-Small files from [Kaggle](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml) into `Data/Raw/`.
2. Run `python scripts/convert_to_parquet.py`.
3. Load the Parquet files into a BigQuery dataset called `aml`, as `transactions`, `accounts` and `patterns`.
4. Run the SQL in `sql/` in the BigQuery console to build `aml.base` and `aml.features`.
5. Import `analysis/AML_EDA_1.ipynb` into Hex, connect it to BigQuery and run it top to bottom.

---

## Limitations

- **Simulated data:** the strong ACH and amount signals may come from the simulator and may be weaker in real bank data.
- **Not fully blind:** some early exploration used all dates, including the test days.
- **Short history:** "first payment between two accounts" only looks back to September 1.
- **Known gap:** laundering outside the listed schemes is mostly missed.
- **No customer metadata, so no KYC/CDD context:** the data has no identity, beneficial ownership, expected activity profile, sanctions, PEP or adverse-media information. Alerts are based on transaction behaviour alone, so each one needs a full case investigation (CDD review, screening, and enhanced due diligence where risk is high) before any SAR decision.

## Data and license

IBM's synthetic [Transactions for Anti-Money Laundering](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml) dataset, HI-Small version. No real customers or accounts are included. The raw data isn't stored in this repository; download it from Kaggle.

## Author

**Nguyen Tran Bao Minh**, Data Science, Seneca Polytechnic
Portfolio: [tbmnguyen.com](https://tbmnguyen.com)

Built with AI assistance (Claude) for code review, SQL drafting and documentation. All results come from my own BigQuery and Hex runs.
