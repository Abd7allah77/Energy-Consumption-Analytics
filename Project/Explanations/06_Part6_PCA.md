# Part 6 — PCA & Insight Visualization (Member 5)

**Goal of this part:** reduce each day (24 hourly values) to 2 numbers so we can see which days look alike, then group them.

---

## Cell: building the daily profiles
```python
profiles = df.pivot_table(index="date", columns="hour", values="energy_kwh")
profiles = profiles.loc[profiles.index.isin(daily["date"])].dropna()
shape = profiles.div(profiles.sum(axis=1), axis=0)
X_scaled = StandardScaler().fit_transform(shape)
```
- `pivot_table` → one row per day, 24 columns (hour 0 … 23).
- Keep only the 1,418 complete days.
- `div(sum)` → every hour becomes a **share of that day's total** (the row adds up to 1). We compare *when* energy is
  used, not *how much*.
- `StandardScaler` → every column gets mean 0 and std 1, so each hour has the same weight in PCA.
- `info` holds each day's total, day type and season for colouring the charts.

## Cell: explained variance — chart `14_pca_explained_variance`
```python
pca_full = PCA().fit(X_scaled)
explained = pca_full.explained_variance_ratio_
```
Bars = variance of each component, line = cumulative.
**PC1 + PC2 = 32.6%**; 11 components are needed for 80%. Real daily routines are noisy, so the information is spread out.
That is normal for human behaviour data.

## Cell: PCA scatter — chart `15_pca_scatter`
```python
pca = PCA(n_components=2); components = pca.fit_transform(X_scaled)
```
Each point is one day. Left: coloured by season. Right: coloured by weekday/weekend.
Weekdays sit mostly on the right (high PC1 = strong morning/evening peaks), weekends lower down (more afternoon use),
and there is a line of summer days on the far left (flat days = holidays, house empty).

## Cell: loadings — chart `16_pca_loadings`
`pca.components_` tells how much each hour contributes to each component.
- **PC1:** positive for 7–8 AM and 7–10 PM, negative for night and midday → measures how "peaky" the day is
  (typical working day = high PC1).
- **PC2:** positive for night/early morning, negative for afternoon → separates quiet, night-heavy days (nobody home)
  from days with afternoon activity (someone home).

---

## 6.1 K-Means

### Choosing k — chart `17_choosing_k`
```python
for k in range(2, 9):
    model = KMeans(n_clusters=k, n_init=10, random_state=42).fit(components)
    inertia.append(model.inertia_); silhouette.append(silhouette_score(components, model.labels_))
```
- **Inertia:** total distance of points to their cluster centre (always falls as k grows; look for the "elbow").
- **Silhouette:** −1 to 1, how well each point fits its own cluster vs the nearest other one. Highest = **k = 3 (0.43)**.
- `n_init=10` tries 10 starting positions and keeps the best; `random_state=42` makes it repeatable.

### Clusters — charts `18_kmeans_clusters` and `19_cluster_profiles`
The summary table counts days, average kWh, share of weekends and seasons per cluster.

| Cluster | Days | kWh/day | Description |
|---------|------|---------|-------------|
| 0 – Working day | 637 | 24.2 | 93% weekdays. Peak at 7 AM, low midday, big evening peak |
| 1 – Home all day | 536 | 31.3 | Half are weekends. High from morning to night — most expensive |
| 2 – Away / low use | 245 | 20.3 | Half in summer. Flat and low all day — holidays |

The last chart plots the average **kWh** (not shares) of each cluster by hour, so the shapes are easy to compare.

---

## Possible questions (short answers)
- **PCA in simple words?** New axes that keep the most variation, so 24 columns can be shown in 2.
- **Only 32.6%?** Human routines are noisy; the plot still shows clear groups and the clusters make sense.
- **Why shares and not kWh?** Otherwise PCA would mainly separate winter (big) days from summer (small) days.
- **Why standardize?** So no hour dominates because of its scale.
- **Why K-Means on 2 components?** It is what we can see and check visually, and it removes noise from the other 22.
