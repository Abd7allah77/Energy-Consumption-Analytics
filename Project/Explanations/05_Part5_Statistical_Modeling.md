# Part 5 — 5.1–5.3 Member 2 · 5.4 Member 4 · 5.5–5.6 Member 6

**Goal of this part:** put numbers on the patterns (probabilities), describe the data with a probability distribution,
build a simple statistical model and *prove* the patterns with hypothesis tests.

---

## 5.1 Defining "high usage"
```python
threshold = df["energy_kwh"].quantile(0.75)            # 1.58 kWh
df["high_usage"] = (df["energy_kwh"] > threshold).astype(int)
```
The 75th percentile means 25% of hours are above it, so P(high) = 0.25. `high_usage` is 1 or 0 for every hour.

## 5.2 P(usage > threshold | hour) — **required by the brief**
```python
df.pivot_table(index="hour", columns="day_type", values="high_usage", aggfunc="mean")
```
The **mean of a 0/1 column = the share of 1s = the probability.** Grouping by hour gives P(high | hour).
Chart `13_probability_high_usage_by_hour` (dashed line = 0.25).
- Night 3–5 AM: **0.02**. Highest: **9 PM 0.60**, 8 PM 0.59, 7 PM 0.50.
- Weekdays: 7 AM = 0.61. Weekends: 0.3–0.6 all afternoon.

## 5.3 Other conditional probabilities
Same idea grouped by day type, season, temperature band and time of day:
| Condition | P(high) |
|-----------|---------|
| Weekday / Weekend | 0.23 / 0.31 |
| Winter / Spring / Summer / Autumn | 0.38 / 0.25 / 0.11 / 0.27 |
| Cold / Cool / Mild / Hot | 0.34 / 0.27 / 0.17 / 0.09 |
| Night / Morning / Afternoon / Evening | 0.04 / 0.31 / 0.23 / 0.43 |

### Bayes' rule
P(Winter | High) = P(High | Winter) × P(Winter) / P(High) = 0.380 × 0.241 / 0.25 = **0.367**.
Counting directly among high hours gives the same 0.367 → shows the rule works. Compared with P(Winter) = 0.24,
being a high-usage hour makes winter much more likely.

---

## 5.4 Hypothesis tests
**General recipe:** state H0 (no effect) and H1 → choose a test → get the p-value → if p < 0.05 reject H0.
All tests are on **daily totals** (1,418 days), because hours inside one day are not independent.

**Normality check:** `stats.shapiro(daily["total_kwh"])` → p ≈ 1.8e-13 → not perfectly normal. So each parametric
test is paired with a non-parametric one that does not need normality.

| # | Code | H0 | Result |
|---|------|----|--------|
| 1 | `stats.ttest_ind(weekend, weekday, equal_var=False)` (Welch) + `stats.mannwhitneyu` | weekday mean = weekend mean | t = 7.21, p < 0.001 → **reject**; weekend +19.1% |
| 2 | `stats.f_oneway(*seasons)` (ANOVA) + `stats.kruskal` | all 4 seasons equal | F = 246.6, H = 534.6, p < 0.001 → **reject** |
| 3 | `stats.ttest_ind(winter, summer, equal_var=False, alternative="greater")` | winter ≤ summer | t = 24.97, p < 0.001 → **reject**; winter +95% |
| 4 | `stats.chi2_contingency(pd.crosstab(temp_band, high_usage))` | high usage independent of temperature band | χ² = 750.7, df = 3, p ≈ 2e-162 → **reject** |
| 5 | `stats.pearsonr(avg_temp, total_kwh)` + `stats.spearmanr` | no correlation | r = −0.55, ρ = −0.61, p < 0.001 → **reject** |

Test 3 is **one-sided** (`alternative="greater"`) because ANOVA only says "some season differs"; this test says which.

---

## 5.5 Probability distributions
```python
params = dist.fit(x)                         # Normal
params = dist.fit(x, floc=0)                 # Lognormal and Gamma, starting at 0 (energy cannot be negative)
log_likelihood = dist.logpdf(x, *params).sum()
aic = 2 * 2 - 2 * log_likelihood
ks_p = stats.kstest(x, dist.cdf, args=params).pvalue
```
- `fit` finds the best parameters (e.g. mean and std for the Normal).
- **Log-likelihood:** how probable the data is under that distribution (higher = better).
- **AIC = 2k − 2·log-likelihood:** lower = better; `k` = number of free parameters (2 for each model here).
- **KS test:** compares the data's cumulative curve with the model's.

| Distribution | AIC | KS p |
|--------------|-----|------|
| **Normal** | **10,558** | 0.003 |
| Gamma | 10,575 | < 0.001 |
| Lognormal | 10,745 | < 0.001 |

Normal is best. Chart `20_distribution_fit`: histogram with the 3 curves + Q-Q plot (points on the red line = good fit;
the data bends away at the right end and has a few very low "away" days).

**Using it for a decision:** `best_dist.sf(40, *params)` = P(day > 40 kWh) = **0.084** (data: 0.080) → about **31 very
high days per year**. (`sf` = survival function = 1 − CDF.)

## 5.6 Statistical model: multiple linear regression (OLS)
```python
ols = smf.ols("total_kwh ~ avg_temp + is_weekend + is_august", data=model_data).fit()
```
The formula reads "explain total_kwh using avg_temp, is_weekend and is_august". OLS finds the coefficients that make the
squared errors as small as possible.

| Term | Coefficient | Meaning |
|------|-------------|---------|
| Intercept | 33.9 | predicted kWh on a 0 °C weekday outside August |
| avg_temp | **−0.76** | each extra 1 °C → 0.76 kWh less per day |
| is_weekend | **+4.9** | a weekend day uses 4.9 kWh more |
| is_august | **−7.7** | an August day uses 7.7 kWh less (holidays) |

All p < 0.001; the 95% confidence intervals do not include 0. **R² = 0.394** → the model explains 39% of the variation.
Chart `21_regression_residuals`: residuals around 0 with no strong pattern → the model is reasonable.

---

## Possible questions (short answers)
- **p-value?** The chance of results this extreme if H0 were true.
- **Why Welch?** It does not assume equal variances.
- **Not normal — is the t-test OK?** Yes: large samples (CLT) + the non-parametric tests agree.
- **Why daily totals?** Hours in the same day depend on each other.
- **KS rejects the Normal?** With 1,418 points KS notices tiny differences; the Normal is still best and predicts well.
- **Low R²?** The family's daily choices are not in the data; the effects we measured are still clear and significant.
