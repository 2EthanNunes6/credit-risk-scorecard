# Credit Risk Scorecard

A model that estimates which borrowers are likely to fall **90+ days behind on a payment within two years**. This is the kind of scorecard banks use to approve loans, set credit limits, and monitor risk.

Built on the Kaggle *Give Me Some Credit* dataset (150,000 borrowers, about 6.7% default rate).

**Status:** Parts 1 to 3 of 4 complete. Part 4 due **January 23, 2027**.

---

## Approach

Every data-cleaning decision in this project is traced to evidence in the data and written down: what the output shows, why it happens, and what decision it forces. Nothing is imputed or capped just because that is the usual default. The goal is documentation that a model reviewer could audit.

## Findings

### Notebook 01: exploratory analysis

- **Missing income and zero income are different groups of borrowers.** They behave differently against the default rate, so they are kept as separate signals instead of being filled with an average.
- **The extreme DebtRatio values come from the rows with missing income.** When income is missing, the ratio stops being a ratio. The fix targets the cause instead of just clipping the outliers.
- **The past-due columns contain 96/98 placeholder codes, not real counts.** They appear together in the same rows and default at 55%, so they get their own bin instead of being dropped or imputed.
- **Utilization above 10 is a data error, but 1 to 10 is real risk.** Borrowers over their limit default at about 39%, while values above 10 default at the average rate, so those are set to missing instead of capped.
- **Risk is U-shaped across the number of real-estate loans.** Both borrowers with none and borrowers with many default more than those in the middle, which a straight-line assumption would miss.

### Notebook 02: binning, WoE and IV

- **WoE and IV were calculated by hand for age first** and matched optbinning exactly before using the library on the other variables.
- **The default settings hid two strong signals.** The 60-89 days late column collapsed into one bin because under 5% of borrowers had ever been that late. Lowering the minimum bin size for the past-due columns brought back a bin defaulting at 35.7% vs. 5.1%. Utilization was never split at the credit limit, so a cut at 1.0 was forced (39.1% vs. 19.6% default).
- **Four variables have IV above 0.5**, which can signal leakage. A partial check found the 90-day late group defaults at 41%, not near 100%, so there is no sign of major overlap with the target.
- **The bins hold up on the test set:** every large bin's default rate is within 1 percentage point of train.

### Notebook 03: regression, scaling and cutoffs

- **optbinning scores Missing and Special values as average by default.** This was switched to each bin's measured WoE, except one small bin whose rate didn't hold up on the test set.
- **Final scorecard: 7 variables.** MonthlyIncome was dropped because DebtRatio already carries its information (p = 0.135). Open credit lines and dependents were dropped because removing them cost no ranking power.
- **Scaled to points:** 600 points = 50:1 good:bad odds, 20 points to double the odds.
- **Test Gini 0.716 and KS 0.559** (train 0.717 and 0.556), so the model isn't overfitting.
- **A cutoff of 540 declines 10% of applicants and 55% of defaulters**, halving the default rate among approved applicants from 6.7% to 3.4%.

## Roadmap

| Part | Notebook | Status |
|---|---|---|
| 1 | Exploratory analysis and data-treatment decisions: `notebooks/01_eda.ipynb` | Complete |
| 2 | Train/test split, reusable preprocessing, binning, Weight of Evidence and Information Value: `notebooks/02_binning_woe.ipynb` | Complete |
| 3 | Logistic regression scorecard, points scaling, validation (Gini/KS) and a cutoff strategy table: `notebooks/03_scorecard.ipynb` | Complete |
| 4 | Monitoring: Population Stability Index (is the model still valid on new applicants?) | Due Jan 23, 2027 |

## Known limitations

- The dataset has no application dates, so a true out-of-time validation is not possible. The project uses a stratified random split, which likely overstates performance compared with a time-based holdout.
- For the same reason, the monitoring in Part 4 runs on a simulated population shift, not real future applicants.
- The past-due columns are described as counts from the two years *before* the snapshot, while the target covers the two years *after*. Without dates, I can't confirm these windows don't overlap. Notebook 02 includes a partial check: borrowers with a past 90-day late payment default at 41%, not close to 100%. At a bank, this would be confirmed with the data owner.
- There are no loan amounts or profit figures, so the cutoff is shown as a trade-off rather than optimised for profit.
- The data comes from a 2011 Kaggle competition and is most likely US borrowers, so the scorecard demonstrates the method rather than being ready to use today.

## How to run

1. Download `cs-training.csv` from the [Kaggle Give Me Some Credit competition](https://www.kaggle.com/c/GiveMeSomeCredit/data) and place it in the `data/` folder. The data is not included in this repo.
2. Install the requirements: `pip install -r requirements.txt`
3. Run the notebooks in order: `01_eda.ipynb`, then `02_binning_woe.ipynb` (this saves the binning to `data/binning_process.joblib`), then `03_scorecard.ipynb`.
