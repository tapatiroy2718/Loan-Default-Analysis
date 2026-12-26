# Loan Default Analysis: who defaults, and how sure are we?

A statistical study of 255,347 loans, 11.6% of which defaulted. It tests every feature, measures how much each one matters, and turns the result into a simple risk-flag rule.

**Tools:** Python (pandas, SciPy, statsmodels, scikit-learn, Matplotlib)  **Data:** [Loan Default Prediction (Kaggle, nikhil1e9)](https://www.kaggle.com/datasets/nikhil1e9/loan-default)  **Brief:** [10_Loan_Default_Analysis](https://github.com/edusatyaki/DataAnalyticsProjrectIdeas/tree/main/10_Loan_Default_Analysis)

> **Note:** the data is almost certainly synthetic. Every numeric column is flat, with no missing values and no outliers. The method is real, but the numbers do not describe a real lender.

## Main results

1. **Age is the strongest single signal.** Default falls from 20.8% at 18 to 25 to 6.1% at 51 and over.
2. **Interest rate comes next:** 6.6% default below 8%, and 17.0% above 18%.
3. **The lowest income quarter defaults at 17.4%.** The other three are between 9.0% and 10.5%.
4. **Loan term has no effect** (p = 0.78), and debt-to-income and credit score matter much less than expected.
5. **Risk adds up.** Default climbs from 4.5% with no risk flags to 52.9% with all five.

![Risk flags](charts/06_risk_flags.png)

**The five flags:** age under 30, interest rate above 18%, income under 50,000, under 24 months in the job, no co-signer.

## How much does each feature matter?

With this many rows, almost everything is "significant". The effect size shows what matters.

| Feature | Defaulters | Others | Cohen's d |
|---|---|---|---|
| Age | 36.6 | 44.4 | −0.55 (medium) |
| Interest rate | 15.9% | 13.2% | +0.42 |
| Months employed | 50 | 61 | −0.31 |
| Income | 71,845 | 83,899 | −0.30 |
| Loan amount | 144,515 | 125,354 | +0.27 |
| Credit score | 559 | 576 | −0.11 (small) |
| Loan term | 36.05 | 36.02 | 0.00 |

All category features (employment, co-signer, education and so on) are weak, with Cramér's V under 0.05.

![Odds ratios](charts/05_odds_ratios.png)

## Is the simple rule good enough?

On 30% of loans kept aside for testing, the flag count reaches an AUC of 0.67 and a full logistic model reaches 0.75. The rule is a useful first screen, but the model is clearly better.

Loans with 3 or more flags are 15% of loans and 33% of defaults. Loans with 0 or 1 flag default at 6.8%, but they are so common that they still hold 31% of all defaults.

## Recommendations

See [CREDIT_POLICY.md](CREDIT_POLICY.md) for the one-page policy note.

## Files

| File | What it holds |
|---|---|
| [`loan_default_eda.ipynb`](loan_default_eda.ipynb) | Full analysis: checks, charts, 16 hypothesis tests, odds ratios, risk flags |
| [`CREDIT_POLICY.md`](CREDIT_POLICY.md) | One-page policy recommendation |
| `data/` | Original data |
| `charts/` | 6 charts |
| `outputs/` | Test results, odds ratios, flag table |

## Run it

```bash
pip install -r requirements.txt
jupyter lab loan_default_eda.ipynb
```

## Limitations

- Synthetic data. Repeat the analysis on real loans before using it.
- These are associations. A high interest rate may cause defaults, or risky borrowers may simply be charged more.
- Age is a protected characteristic in many lending laws, so the age flag needs legal review.
