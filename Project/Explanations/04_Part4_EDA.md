# Part 4 — Exploratory Data Analysis & Visualization (Member 3)

**Goal of this part:** use charts to find the patterns. The brief asks for **univariate and multivariate** analysis
with Matplotlib and Seaborn — both are here.

---

## Cell: the daily table
```python
daily = df.groupby("date").agg(total_kwh=("energy_kwh", "sum"), peak_kwh=("energy_kwh", "max"),
                               hours=("energy_kwh", "size"), avg_temp=("temperature_c", "mean"), ...)
daily = daily[daily["hours"] == 24]
```
- One row per day: total energy, the highest hour, average temperature, energy per sub-meter, day type, season, month.
- `agg(new_name=(column, function))` is "named aggregation".
- We keep only days with all 24 hours, so totals are fair. **Result: 1,418 complete days, 26.2 kWh/day on average.**

---

## 4.1 Univariate analysis (one variable at a time)
**Chart `04_distributions`:** histograms of hourly and daily kWh.
- Hourly skewness 1.30 → strongly right-skewed (many low hours, a few very high).
- Daily skewness 0.56 → much more symmetric (adding 24 hours averages things out).

---

## 4.2 onwards — Bivariate & multivariate analysis

### 4.2 Average daily profile — chart `05_hourly_profile`
```python
hourly_profile = df.groupby("hour")[["energy_kwh"]].mean()
sub_profile = df.groupby("hour")[list(METER_NAMES)].mean()
```
- Left: average kWh for each hour → morning peak 7–8 AM, evening peak 8–9 PM (highest at 20:00), lowest at 3–5 AM.
- Right: stacked area chart by sub-meter → the water heater runs in the morning; "other" (lights, heating) makes the evening peak.

**Sub-meter share table:** water heater & AC 35.5%, kitchen 6.2%, laundry 7.1%, other 51.2%.

### 4.3 Weekday vs weekend — chart `06_weekday_vs_weekend`
`sns.lineplot(..., hue="day_type")` draws one line per day type.
Weekdays: sharp 7 AM peak, low in the afternoon (people at work). Weekends: high all day.
**Weekend 29.6 vs weekday 24.8 kWh/day (+19.1%).**

### 4.4 Heatmap — chart `07_heatmap_day_hour`
`pivot_table(index="day_name", columns="hour", values="energy_kwh")` builds a 7 × 24 table of averages; `sns.heatmap`
colours it. Darkest cells: every evening and weekend middays.

### 4.5 Monthly trend and seasons
- **`08_monthly_trend`:** `resample("MS").mean() * 24` = average kWh per day for each month. A wave: high every winter,
  low every summer, very low in **August 2008** (family away).
- **`09_seasons_and_months`:** box plot by season + bar chart by month. Winter 34.0, Spring 26.5, Autumn 27.2, Summer 17.4 kWh/day.
- **`10_seasons_by_submeter`:** stacked bars. "Other" (heating, lights) grows the most in winter.

### 4.6 Temperature
- **`11_temperature_effect`:** `sns.regplot(..., order=2)` – scatter of daily kWh vs daily temperature with a curved
  (2nd-order) trend line. Colder → more energy.
- **`12_temperature_bands_and_correlation`:** left, average kWh per temperature band; right, correlation matrix
  (`df[cols].corr()` + `sns.heatmap(annot=True)`). Energy vs temperature ≈ −0.19 per hour (much stronger per day, see Part 5).

### 4.7 Multivariate view — chart `12b_multivariate_pairplot`
```python
sns.pairplot(daily[pair_cols + ["season"]], hue="season", corner=True)
```
Every pair of 5 daily variables (total, temperature, peak, water heater, other) in one grid, coloured by season.
`corner=True` shows only the lower half (the upper half would repeat it). Winter points sit at low temperature and high energy.

---

## Summary to remember
- 26.2 kWh/day; peaks 7–8 AM and 8–9 PM.
- Weekend +19%.
- Winter 34.0 vs summer 17.4 kWh/day; August lowest.
- Colder → more energy. Humidity and cooling are not important for this house.
