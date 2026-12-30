# Credit Scoring Model

Predicts the probability that a borrower will default (90+ days late on repayment), using financial history.

> **Note:** The dataset is include Names, incomes and repayment behaviour are made up. 

## Files

| File | Description |
|---|---|
| `credit_scoring.ipynb` | Notebook with code, explanations and charts |
| `nigeria_credit_scoring_synthetic_200.csv` | 200 borrower records in Kano State, Nigeria |

## How to run

**Google Colab**

1. Go to https://colab.research.google.com
2. Choose **File > Upload notebook** and select `credit_scoring.ipynb`.
3. Click **Runtime > Run all**.
4. Upload the CSV file when asked.

**Local computer**

```bash
pip install pandas numpy scikit-learn
python credit_scoring.py
```

## Dataset

| Column | Meaning |
|---|---|
| `customer_id`, `full_name` | Identifiers (not used in training) |
| `age`, `gender` | Borrower profile (gender is used only for the fairness check) |
| `employment_type` | Type of work |
| `monthly_income_ngn` | Monthly income in naira |
| `existing_debt_ngn` | Current debt in naira |
| `savings_balance_ngn` | Savings in naira |
| `loan_amount_ngn`, `loan_term_months` | Loan requested and repayment period |
| `debt_to_income_ratio` | Monthly repayment burden relative to income |
| `late_payments_12m` | Late payments in the last 12 months |
| `credit_history_years` | Length of credit history |
| `previous_default` | 1 if the borrower has defaulted before |
| `default_90d` | **Target:** 1 = default, 0 = non-default |

There are 53 defaults (26.5%) and 147 non-defaults (73.5%).

## Method

1. Create ratio features (loan, debt and savings relative to income).
2. Split the data: 75% training, 25% testing (stratified).
3. Compare three models with 5-fold cross-validation.
4. Choose a decision threshold, assuming a missed defaulter costs 5 times more than a wrongly rejected good borrower.
5. Evaluate on the test set and check fairness by gender.

## Results

**Cross-validation (training data)**

| Model | ROC-AUC | PR-AUC | Brier (lower is better) |
|---|---|---|---|
| Logistic Regression | 0.741 | 0.602 | 0.164 |
| Random Forest | 0.649 | 0.515 | 0.183 |
| Gradient Boosting | 0.610 | 0.430 | 0.210 |

**Logistic Regression on the test set (50 records, threshold 0.17)**

| Precision | Recall | F1-Score | ROC-AUC | PR-AUC | Brier |
|---|---|---|---|---|---|
| 0.379 | 0.846 | 0.524 | 0.817 | 0.740 | 0.126 |

The model caught 11 of 13 defaulters but wrongly rejected 18 of 37 good borrowers.

## Limitations

- The dataset is small, so scores can change a lot with a different split.
- Good male borrowers were wrongly rejected more often than good female borrowers (58% vs 39%). Gender was assigned at random and the groups are small, so this is likely noise.
- Exact figures may differ slightly between library versions.

## Author

Aliyu Sani Sambo ([github.com/asrwebside](https://github.com/asrwebside))
