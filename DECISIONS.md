# Decisions

Every major decision in this project, the evidence behind it, what I rejected, and what would make me change it. The notebooks show the full outputs. This file is the short version a reviewer can check against them.

---

## Data treatment (notebook 01)

### 1. Evaluate with Gini and KS, stratify the split, and do not resample
**Decision.** Use AUC/Gini and KS instead of accuracy, stratify the train/test split, and keep the original class balance.

**Evidence.** Only 6.7% of borrowers default (about 14 to 1). A model that always predicts "no default" would be 93.3% accurate and useless. There are about 10,000 defaults, which is plenty for logistic regression.

**Alternatives rejected.** SMOTE or undersampling, because they change the default rate the model learns and break the calibrated probabilities a scorecard needs. Class weights were kept as a fallback but were not needed. They also shift probabilities, so the intercept would have to be corrected.

**What would change my mind.** Far fewer defaults (a few hundred), where the model could not learn stable coefficients.

### 2. Drop the one row with age = 0
**Decision.** Drop it, and encode the rule as "age below 18" in `drop_invalid_rows` so new data is treated the same way.

**Evidence.** It is the only row below 18. An age of 0 is impossible, and the rest of the row is normal, so it is one bad field.

**Alternatives rejected.** Setting age to missing, which would create a bin with 1 borrower and no stable default rate.

**What would change my mind.** Many invalid ages. Then they would be a group worth keeping as their own bin.

### 3. Keep the 96/98 past-due codes as a special bin
**Decision.** Keep the 269 rows and give the 96/98 codes their own bin in each of the three past-due columns.

**Evidence.** The codes appear in the same 269 rows in all three columns, and those borrowers default at 54.6%, about 8 times the 6.7% average. The biggest genuine count is 17, so 96 and 98 are codes, not counts.

**Alternatives rejected.** Dropping the rows, which throws away the strongest risk signal in the data. Treating them as counts, which lets a value about 6 times the real maximum dominate. Imputing a median or zero, which turns the riskiest borrowers into average ones.

**What would change my mind.** A data dictionary saying what the codes mean, which might allow a better treatment.

### 4. Utilization above 10 is set to missing, not capped
**Decision.** Values above 10 become missing (their own bin). Values from 1 to 10 are kept as real.

**Evidence.** Borrowers between 1 and 10 default at about 39%, so being over the limit is real risk. Borrowers above 10 default at about 7.1%, close to the average, so those values behave like errors, not extreme risk.

**Alternatives rejected.** Capping at 1 or at 10, which would put error rows in the riskiest bin and make them look like the most dangerous borrowers.

**What would change my mind.** Evidence that very high values are a real product type (for example a different credit line definition).

### 5. DebtRatio is set to missing when income is missing or $0
**Decision.** Only treat DebtRatio as a ratio when income is present and above $0.

**Evidence.** 29,646 rows have DebtRatio above 5, and 97.1% of them have missing or $0 income. In those rows the stored value is raw debt, not debt divided by income.

**Alternatives rejected.** Clipping the outliers, which hides the cause and keeps a meaningless number in the model.

**What would change my mind.** A source system that stores the ratio correctly for every row.

### 6. Missing income and $0 income stay separate
**Decision.** Missing income gets its own bin, and $0 income gets a separate special bin.

**Evidence.** Missing income defaults at 5.6% against 6.9% for the rest, so being missing carries information. The 1,634 borrowers with $0 income default at 4.0%, lower than both groups.

**Alternatives rejected.** Median imputation, which erases the signal and mixes two groups that behave differently.

**What would change my mind.** The two groups defaulting at the same rate on new data.

---

## Binning (notebook 02)

### 7. 70/30 stratified split with the binning fit on train only
**Decision.** Split before any binning (random_state=42), and fit the binning only on the training set.

**Evidence.** The binning uses the target to choose cut points, so fitting it on all the data would leak test information into the model. Every large bin's default rate on test is within 1 point of train.

**Alternatives rejected.** Binning before splitting.

**What would change my mind.** Dated data, where an out-of-time split would be better than a random one.

### 8. Smaller minimum bin sizes for the past-due columns
**Decision.** min_prebin_size 0.01 and min_bin_size 0.02 for the three past-due columns.

**Evidence.** With the default settings, 60-89 days past due collapsed into one bin (IV 0.037). With the smaller minimums it splits into two bins (IV 0.577). Its "1+" bin is 4.9% of borrowers with 1,847 defaults.

**Alternatives rejected.** Keeping Siddiqi's 5% minimum strictly. At 4.9% with 1,847 defaults, the bin is small in share but has more than enough events for a stable default rate.

**What would change my mind.** The "1+" bin's default rate moving a lot between train and test.

### 9. A forced cut at 1.0 for utilization
**Decision.** Force a split at 1.0 (the credit limit) using user_splits and user_splits_fixed.

**Evidence.** Borrowers below the limit default at 19.6% against 39.1% above it in that range, and IV rose from 1.116 to 1.157. Lowering the minimum bin size alone did not create this cut.

**Alternatives rejected.** Letting the optimizer choose freely, which never split at the limit even though it is the most meaningful line for a lender.

**What would change my mind.** The two sides of 1.0 defaulting at similar rates.

### 10. Trend constraints that match each variable's real shape
**Decision.** Age is monotonic (6 bins, 98% of the maximum IV). Income is descending, DebtRatio ascending and dependents ascending. Open credit lines get a valley shape with max_n_bins=5. Real estate lines get no monotonic constraint.

**Evidence.** Default falls steadily with age, from 11.6% (18-30) to 2.3% (over 70). Real estate lines are U-shaped (lowest at 1 property, 15.2% at 5 or more). max_n_bins=5 removed a noise dip at 8 open lines.

**Alternatives rejected.** Forcing every variable to be monotonic, which would hide the real estate U-shape. Leaving every variable unconstrained, which lets noise create bins that are hard to explain.

**What would change my mind.** A shape that does not hold up on the test set.

---

## Scorecard (notebook 03)

### 11. Missing and Special bins use their own WoE, except utilization Missing
**Decision.** Switch optbinning's transform from its default (WoE of 0 for Missing and Special) to each bin's own WoE, but keep utilization Missing at 0.

**Evidence.** The default would score the 96/98 borrowers (54.6% default) as average. Utilization Missing has only 16 training defaults and defaults at 9.2% on train but 1.5% on test, so its rate is not reliable.

**Alternatives rejected.** Keeping the default (throws away real signal), or using the measured WoE for every bin (trusts a rate built on 16 defaults).

**What would change my mind.** More data in the utilization Missing bin with a stable rate.

### 12. Drop MonthlyIncome
**Decision.** Remove it from the model.

**Evidence.** It is the only variable that is not significant (p = 0.135), because DebtRatio already carries the income information. Correlations top out at 0.33 and VIF at 1.31, so this is not a multicollinearity problem, just a variable with no extra value.

**Alternatives rejected.** Keeping it for completeness, which adds a variable that does not change any score in a reliable way.

**What would change my mind.** Income becoming significant once DebtRatio is fixed at the source.

### 13. Drop open credit lines and dependents
**Decision.** Remove both, using a rule set before looking at the results: drop a variable if removing it lowers training Gini by less than 0.002.

**Evidence.** Dropping open lines lowers Gini by 0.0002. Dropping dependents slightly raises it. Dropping both lowers it by 0.0001. Dependents is also a family-status proxy, which a lender may not want in a credit decision.

**Alternatives rejected.** Keeping all variables. Every extra variable is one more thing to monitor and explain, with no gain in ranking.

**What would change my mind.** A test set where either variable adds clear ranking power.

### 14. Scale to 600 points at 50 to 1 odds with 20 points to double the odds
**Decision.** Factor 28.85 and offset 487.12, so a neutral bin is worth 80 points.

**Evidence.** Points equal the model exactly for every borrower (checked in notebook 03). These are common industry scaling choices, and they make scores easy to read.

**Alternatives rejected.** Reporting raw probabilities, which are harder for a credit officer to use and explain.

**What would change my mind.** A bank with its own existing scale, which the new scorecard should match.

### 15. Present the cutoff as a trade-off, not one best answer
**Decision.** Show approval rate, approved default rate and defaulters declined for cutoffs from 500 to 620, using 540 as the worked example.

**Evidence.** At 540 the bank declines 10% of applicants and 55% of defaulters, and the approved default rate falls from 6.7% to 3.4%. Above about 560 the gains get much smaller.

**Alternatives rejected.** Picking a single "optimal" cutoff, because there are no loan amounts or profit figures to optimise against.

**What would change my mind.** Loan amounts and margins, which would allow a profit-based cutoff.

---

## Monitoring (notebook 04)

### 16. PSI on deciles of training scores, plus CSI per variable
**Decision.** Use training scores as the baseline, cut into 10 decile bands, and compute PSI for the new population. Run CSI on each variable's bins with the same function. Test both on Kaggle's unlabelled `cs-test.csv` and on a simulated drift.

**Evidence.** On `cs-test.csv` the PSI is 0.00017. When high-utilization borrowers were made 3 times as likely to appear (13.3% to 31.4%), the score PSI was only 0.093, under the 0.1 line, but utilization's CSI was 0.185 and approvals at 540 fell from 89.7% to 82.2%.

**Alternatives rejected.** Monitoring the score PSI alone, which in this test would have called a real shift "stable". Comparing only means, which can miss changes in shape.

**What would change my mind.** Real monthly application data with dates, which would allow monitoring on actual new applicants instead of a simulation.

---

## Checks that support these decisions

- **Leakage.** Four variables have IV above 0.5, which can signal leakage. Borrowers in the 90-days-late "1+" bin default at 41.3%, not close to 100%, so there is no sign of the past-due columns overlapping the target. Without dates I cannot fully confirm this.
- **Overfitting.** Test Gini 0.716 and KS 0.559 against train 0.717 and 0.556.
