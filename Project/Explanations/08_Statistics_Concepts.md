# 08 — Concepts Explained Simply

Read this if any word in the project is unclear. Each concept has: **what it is**, **where we used it**, **how to say it in one sentence**.

---

## Data & cleaning

**kW vs kWh** — kW is power (how fast energy is used right now); kWh is energy (power × time). A 2 kW heater for 3 hours = 6 kWh.
*Used:* converting minutes to hours in Part 2.

**Resampling** — changing the time resolution, e.g. minutes → hours with `resample("h").mean()`.

**Interpolation** — estimating a missing value from the values before and after it (a straight line between them).
*Used:* filling short gaps (≤ 3 hours).

**Outlier / IQR rule** — IQR = Q3 − Q1 (the middle 50% of the data). A value above Q3 + 3·IQR is far from normal.
*Used:* Part 2 (flagged, then kept).

**Data leakage** — using a feature that already contains the answer, which gives fake good results. *Used:* why we excluded the sub-meters and current from feature selection.

---

## Features & selection

**Feature engineering** — creating new useful columns from existing ones (hour, weekend flag, season…).

**Pearson correlation (r)** — −1 to 1; measures how well two variables follow a **straight line**. 0 = no linear link.

**Spearman correlation (ρ)** — the same but on ranks, so it also works for curved (but always-increasing/decreasing) relationships.

**Mutual information** — how much knowing one variable reduces uncertainty about another, for **any** shape of relationship. 0 = independent.

---

## Probability

**Probability** — a number from 0 to 1. With a 0/1 column, the mean is the probability of 1.

**Conditional probability P(A | B)** — probability of A **when we already know** B. Example: P(high usage | hour = 21) = 0.60.

**Bayes' rule** — P(A | B) = P(B | A) × P(A) / P(B). Lets us "reverse" a conditional probability.

**Probability distribution** — a mathematical curve describing how values are spread. Normal (bell curve), Lognormal and Gamma (right-skewed, only positive).

**Fitting a distribution** — finding the parameters (e.g. mean, std) that best match the data.

**AIC** — fit score with a penalty for more parameters. Lower is better. Used to choose the Normal.

**Q-Q plot** — data quantiles vs model quantiles. On the line = good fit.

---

## Hypothesis testing

**H0 / H1** — H0 = "no difference / no relationship"; H1 = what we want to show.

**p-value** — the probability of getting results this extreme if H0 were true. Small p (< α) → reject H0.

**α = 0.05** — the risk we accept of rejecting H0 when it is actually true (5%).

**Reject vs fail to reject** — we never "prove H0"; we only say the data is not strong enough against it.

**One-sided vs two-sided** — two-sided: "different"; one-sided: "greater" (or "smaller"). We used one-sided for winter > summer.

| Test | Use | Needs normal data? |
|------|-----|--------------------|
| Shapiro-Wilk | checks if data is normal | — |
| Welch t-test | compare 2 means, unequal variances | roughly (fine for big samples) |
| Mann-Whitney U | compare 2 groups using ranks | no |
| One-way ANOVA | compare 3+ means | roughly |
| Kruskal-Wallis | compare 3+ groups using ranks | no |
| Chi-square independence | are 2 categorical variables related? | no (counts) |
| Pearson test | is the correlation different from 0? | roughly |
| KS test | does data follow a given distribution? | — |

**Central Limit Theorem (CLT)** — averages of many values are close to normal even when the values are not. This is why t-tests work with hundreds of days.

---

## Modeling

**OLS linear regression** — finds the straight-line formula y = b0 + b1·x1 + b2·x2 + … with the smallest squared errors.

**Coefficient** — the change in y when that x increases by 1, keeping the others fixed.

**Dummy variable** — a 0/1 column for a category (is_weekend, is_august).

**R²** — the share of the variation in y explained by the model (0 to 1).

**Residual** — actual − predicted. Residuals should be centred on 0 with no clear pattern.

**Confidence interval (95%)** — range that contains the true coefficient with 95% confidence. If it does not include 0, the effect is significant.

---

## Dimensionality reduction & clustering

**Standardization** — rescale each column to mean 0, std 1.

**PCA** — creates new axes (principal components) ordered by how much variation they keep; we keep the first 2 to plot.

**Explained variance ratio** — share of the total variation kept by each component.

**Loadings** — how much each original column (hour) contributes to a component.

**K-Means** — puts points into k groups so each point is close to its group's centre.

**Elbow method** — plot inertia vs k; the bend suggests a good k.

**Silhouette score** — −1 to 1; how well points fit their own cluster compared with others. Higher is better.
