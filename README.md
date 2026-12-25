# Fraud Detection Analysis

**Status: in progress.** The data cleaning is done and the SQL analysis has just started. There are no findings, alert rule or model yet.

A personal project, started on 14 December 2026, exploring patterns of fraud in financial transactions.

## Questions
- What are the main sources of fraud?
- Which payment channels are most vulnerable?
- Could one simple automated alert rule catch it, and how well would it work?

## Data
The [financial transactions dataset](https://www.kaggle.com/datasets/aryan208/financial-transactions-dataset-for-fraud-detection) is by Aryan Kumar on Kaggle. The full file is about 800 MB, so it is not stored here. I use the first 200,000 rows, which my laptop can handle, and 8 of the 18 columns.

## Progress

| Stage | Status |
|---|---|
| Load the data and choose columns | Done |
| Clean and check the data | Done |
| Explore the data with SQL | Just started |
| Test one alert rule | Not started |

## Approach so far
- Kept only the columns needed for the questions above, to save memory
- Found 199,138 blank fraud types, and confirmed that every one was a non-fraud transaction before labelling them
- Checked for duplicate transactions and found none
- Checked data types, category names and value ranges
- Connected DuckDB so the pandas data can be queried with SQL

## What the data looks like
862 of the 200,000 transactions are marked as fraud, which is 0.43%. Any rule that never flagged fraud would still be right more than 99% of the time, so accuracy alone would be a misleading measure.

## Tech stack
Python, pandas, DuckDB, SQL, Jupyter

## What's in this repo
- `fraud_detection_project.ipynb`: the notebook, with outputs

## How to run
```bash
git clone https://github.com/deb0rahhhh/fraud-detection.git
cd fraud-detection
python -m venv .venv
source .venv/bin/activate
pip install pandas duckdb kagglehub ipykernel
```

On Windows, activate with `.venv\Scripts\activate` instead.

Open `fraud_detection_project.ipynb` and run the cells from the top. The first cell downloads the data from Kaggle into `data/` if it isn't there already.

## Next steps
- Use SQL to compare fraud across payment channels, transaction types and merchant categories
- Choose one alert rule, then measure how much fraud it catches and how many genuine transactions it flags
