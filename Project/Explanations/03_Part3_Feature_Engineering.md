# Part 3 — Feature Engineering & Selection (Member 2)

**Goal of this part:** create the columns we need to study *time* and *conditions*, then check which ones matter most.

---

## Cell: the `get_season` function
```python
def get_season(month):
    if month in (12, 1, 2): return "Winter"
    if month in (3, 4, 5):  return "Spring"
    if month in (6, 7, 8):  return "Summer"
    return "Autumn"
```
Meteorological seasons for the northern hemisphere (France). Used with `df["month"].apply(get_season)`.

## Cell: creating the features
| Code | Creates | Notes |
|------|---------|-------|
| `df["timestamp"].dt.hour` | `hour` (0–23) | |
| `.dt.day_name()` | `day_name` ("Monday"…) | for readable charts |
| `.dt.day_of_week` | `day_of_week` (Mon = 0 … Sun = 6) | |
| `.dt.month`, `.dt.year` | `month`, `year` | |
| `.dt.normalize()` | `date` | the timestamp at midnight → used to group by day |
| `(day_of_week >= 5).astype(int)` | `is_weekend` (1/0) | **the weekday/weekend flag required by the brief** |
| `np.where(is_weekend == 1, "Weekend", "Weekday")` | `day_type` | text version for charts |
| `month.apply(get_season)` | `season` | |
| `pd.cut(hour, bins=[-1,5,11,17,23], labels=[...])` | `time_of_day` | Night 0–5, Morning 6–11, Afternoon 12–17, Evening 18–23 |
| `pd.cut(temperature, bins=[-50,5,15,25,50], labels=[...])` | `temp_band` | Cold < 5, Cool 5–15, Mild 15–25, Hot > 25 °C |
| `(15 - temperature).clip(lower=0)` | `heating_degrees` | how many degrees below 15 °C (0 if warmer) |
| `(temperature - 22).clip(lower=0)` | `cooling_degrees` | how many degrees above 22 °C (0 if cooler) |
| `df["energy_kwh"].shift(1)` | `prev_hour_kwh` | the value one row before |

**`pd.cut`** splits a number into ranges. `bins=[-1, 5, 11, 17, 23]` means (−1, 5], (5, 11], (11, 17], (17, 23].

**The gap fix for `prev_hour_kwh`:**
```python
df.loc[df["timestamp"].diff() != pd.Timedelta(hours=1), "prev_hour_kwh"] = np.nan
```
Where hours were removed in Part 2, the row before is not really the previous hour, so we set it to missing.

## Cell: value counts
Prints how many hours fall in each category. Groups are balanced (each season ≈ 8,500 hours), except `Hot (>25)`,
which is rare in Paris (634 hours).

---

## 3.1 Feature selection

### Data leakage
We do **not** use `Global_intensity`, `Global_reactive_power` or the sub-meters as features. They are measured
by the same meter at the same moment, and the sub-meters are literally parts of the total. Using them would "predict"
the target perfectly without telling us anything — this is called *data leakage*.

### Cell: computing the scores
```python
X = selection_data[candidates]; y = selection_data["energy_kwh"]
mi = mutual_info_regression(X, y, random_state=42)
X.corrwith(y).abs()
```
- `corrwith(y).abs()` – absolute Pearson correlation of each feature with energy (0 = none, 1 = perfect straight line).
- `mutual_info_regression` – how much knowing the feature reduces uncertainty about the energy, **for any shape of relationship**.
- `random_state=42` – makes the result the same every run.

### Results
| Feature | Correlation | Mutual information | Meaning |
|---------|------------|-------------------|---------|
| prev_hour_kwh | 0.71 | 0.54 | strongest — energy changes slowly from one hour to the next |
| hour | 0.33 | 0.21 | strong, non-linear (two peaks per day) |
| month | 0.04 | 0.12 | almost no linear link, but clear non-linear seasonal effect |
| temperature_c | 0.19 | 0.06 | useful |
| heating_degrees | 0.17 | 0.05 | useful |
| humidity, weekend, day_of_week, cooling | small | ≈ 0.01–0.02 | weak on an hourly basis |

Chart `03_feature_selection` shows both rankings side by side.

**Key lesson:** correlation alone would have told us `month` does not matter — mutual information shows it does.
`is_weekend` is weak per hour but matters per day (Part 5).
