# Part 2 — Data Cleaning (Member 7)

**Goal of this part:** turn 2 million raw minute readings into a clean, complete hourly table joined with the weather.

---

## Step 1 — Check impossible values
```python
power = power_raw.drop(columns=["Date", "Time"]).copy()
(power[numeric_cols] < 0).sum()
```
- We drop `Date` and `Time` because we already have `timestamp`. `.copy()` keeps the raw data untouched.
- No column has negative values.
- Voltage is between 223 and 254 V. France uses 230 V ± 10% (207–253 V), so it is normal (one value is just above, which is common in real grids).

**Result:** no sensor errors to fix.

## Step 2 — The "other" consumption
```python
total_wh = power["Global_active_power"] * 1000 / 60
power["Other_wh"] = total_wh - Sub_metering_1 - Sub_metering_2 - Sub_metering_3
power["Other_wh"] = power["Other_wh"].clip(lower=0)
```
- `Global_active_power` is in **kW** (average over the minute). Energy in one minute = kW × 1000 / 60 → **Wh**.
- The sub-meters are already in Wh. Total minus the 3 sub-meters = energy used by everything else (lights, heating, TV…).
- 1,050 minutes are slightly below 0 because of rounding in the meters → `clip(lower=0)` sets them to 0.

## Step 3 — Minutes to hours
```python
minute = power.set_index("timestamp")
hourly_mean = minute.resample("h").mean()
valid_minutes = minute["Global_active_power"].resample("h").count()
```
- `set_index("timestamp")` lets us use time functions.
- `resample("h").mean()` groups the minutes into hours and takes the average. Missing minutes are ignored.
- `count()` tells how many valid minutes each hour has.

Building the hourly table:
| Column | Formula | Why |
|--------|---------|-----|
| `energy_kwh` | mean kW × 1 hour | average power over 1 hour = energy in kWh |
| `kitchen_kwh`, `laundry_kwh`, `heater_ac_kwh`, `other_kwh` | mean Wh per minute × 60 / 1000 | 60 minutes, Wh → kWh |
| `voltage` | mean voltage | kept for reference |

```python
hourly.loc[valid_minutes < 45] = np.nan
```
Hours with fewer than 45 of 60 minutes are not trusted → marked missing. **438 hours.**

## Step 4 — Missing hours
```python
missing = hourly["energy_kwh"].isna()
gap_id = (missing != missing.shift()).cumsum()
gap_size = missing.groupby(gap_id).transform("sum")
short_gap = missing & (gap_size <= 3)
hourly.loc[short_gap] = hourly.interpolate(limit_area="inside").loc[short_gap]
hourly = hourly.dropna()
```
- Same "block" trick as Part 1, but on hours; `transform("sum")` writes the size of the gap on every hour of that gap.
- `short_gap` = missing hours inside gaps of **3 hours or less**.
- `interpolate()` draws a straight line between the hour before and the hour after the gap. We only copy those values
  into the short gaps.
- Everything still missing (long outages) is removed with `dropna()`.

**Result:** 8 hours filled, 430 hours removed.

## Step 5 — Keep complete days only
The first day starts at 17:24 and the last ends at 21:02. We count hours per day and keep the period between the first
and the last day that has all 24 hours. **Result:** 17 Dec 2006 00:00 → 25 Nov 2010 23:00.

## Step 6 — Weather
```python
weather = weather_raw.rename(columns={...: "timestamp", ...: "temperature_c", ...: "humidity_pct"})
weather["timestamp"] = pd.to_datetime(weather["timestamp"])
weather = weather.drop_duplicates("timestamp").set_index("timestamp").asfreq("h").interpolate()
df = hourly.join(weather, how="left")
```
- Rename the columns to short names (we use positions because the original names contain the ° symbol).
- `drop_duplicates` – in case an hour repeats when clocks go back in October.
- `asfreq("h")` – makes sure every hour exists (adds the missing hour when clocks go forward); `interpolate()` fills it.
- `join(..., how="left")` – adds temperature and humidity to every energy hour with the same timestamp.

**Result:** 0 missing weather values. `reset_index()` turns `timestamp` back into a normal column.

## Step 7 — Outliers
```python
hour_of_day = df["timestamp"].dt.hour
q1 = df.groupby(hour_of_day)["energy_kwh"].transform(lambda s: s.quantile(0.25))
q3 = ... quantile(0.75)
outliers = df["energy_kwh"] > q3 + 3 * (q3 - q1)
```
- For every hour of the day, we compute Q1 and Q3 of all readings at that hour. `transform` puts these values back on every row.
- A reading is flagged if it is above **Q3 + 3 × IQR** for its hour.

**Result:** 772 hours (2.3%), max 6.56 kWh. Chart `02_outliers_by_hour` shows them.

**Decision: keep them.** They happen at normal times and are realistic for a house; they are the peaks we want to study.

## Summary table and saving
A small table compares raw vs clean: 2,075,259 minutes → 34,132 hours, 25,979 missing → 0.
`df.to_csv("data/energy_hourly_clean.csv", index=False)` saves the clean data.

---

## Possible questions (short answers)
- **Why hourly?** Enough detail for daily routines, same resolution as the weather, 60× smaller.
- **Why 45 minutes?** 75% coverage still gives a reliable average.
- **Why only fill gaps ≤ 3 hours?** Energy changes smoothly over a few hours; filling days would be inventing data.
- **Why 3 × IQR and not 1.5?** 1.5 would flag many normal busy hours; 3 only flags extreme ones.
- **Why keep outliers?** No sign of meter error; removing them hides real peaks.
