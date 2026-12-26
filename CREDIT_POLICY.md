# Credit policy note: risk flags

**Purpose:** a simple first screen for new loan applications, based on 255,347 past loans (11.6% default).

**Give one flag for each:** interest rate above 18%, income under 50,000, under 24 months in the job, no co-signer, age under 30 (only if the law allows it).

| Flags | Share of loans | Default rate (95% CI) | Suggested action |
|---|---|---|---|
| 0 to 1 | 53% | 4.5% to 7.7% | Standard approval checks |
| 2 | 32% | 13.2% (13.0 to 13.5) | Normal review |
| 3 | 13% | 22.9% (22.5 to 23.4) | Manual underwriting, or ask for a co-signer |
| 4 | 2.5% | 34.5% (33.3 to 35.7) | Senior approval, smaller loan |
| 5 | 0.2% | 52.9% (48.2 to 57.6) | Decline or restructure |

## Recommendations

1. **Send loans with 3 or more flags to manual review.** They are 15% of loans and 33% of defaults.
2. **Offer smaller first loans** to people new to their job, with increases after good repayment.
3. **Review pricing above 18%.** Those loans default at 17.0%. Test whether a lower rate reduces defaults before changing the policy, because this data cannot show cause.
4. **Do not rely on credit score, debt-to-income or loan term alone.** In this data they separate borrowers poorly.
5. **Move to a statistical model next.** It ranks borrowers better than the flags (AUC 0.75 against 0.67).

**Before use:** repeat on real, recent loans (this data looks synthetic), and get legal review of any rule that uses age.
