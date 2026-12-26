# Part 1 — Data Acquisition & Understanding (Member 1)

**Goal of this part:** load the two raw files and understand them *before* changing anything.

---

## The first notebook cell (introduction)
Not code — it is the "cover page" of the notebook: team table, version history, goal, the 5 research questions
and a description of both data sources with every column explained. Member 1 should be able to explain each column.

## The setup cell (imports)
```python
import numpy as np, pandas as pd, matplotlib.pyplot as plt, seaborn as sns
from scipy import stats
from sklearn... import StandardScaler, PCA, KMeans, silhouette_score, mutual_info_regression
import statsmodels.formula.api as smf
```
- **pandas** – tables (DataFrames). **numpy** – maths on arrays.
- **matplotlib / seaborn** – charts. **scipy.stats** – statistical tests and distributions.
- **sklearn** – scaling, PCA, K-Means, mutual information. **statsmodels** – regression with p-values.

Other lines in this cell:
- `warnings.filterwarnings("ignore")` hides library warnings so the notebook is clean.
- `DATA_DIR`, `FIG_DIR` – folder paths. `FIG_DIR.mkdir(exist_ok=True)` creates `figures/` if it does not exist.
- `SEASON_ORDER`, `DAY_ORDER` – fixed orders so charts show Winter→Autumn and Monday→Sunday.
- `METER_NAMES` – readable names for the sub-meter columns.
- `save_fig(name)` – our own small function: tidies the layout, saves the chart as PNG in `figures/` and shows it.

---

## Cell: load the power data
```python
power_raw = pd.read_csv(DATA_DIR / "household_power_consumption.zip", sep=";", na_values="?", low_memory=False)
```
- pandas can read a CSV **directly from a zip file**.
- `sep=";"` – the columns are separated by semicolons, not commas.
- `na_values="?"` – the file writes missing values as `?`. Without this, pandas would read the numbers as text.
- `low_memory=False` – reads the whole file at once so column types are detected correctly.

**Result:** 2,075,259 rows × 9 columns.

## Cells: `info()` and `describe()`
- `info()` – column names, types and non-null counts. All measurement columns are `float64` (numbers) — good.
- `describe().T` – count, mean, std, min, quartiles, max for every numeric column (`.T` turns it sideways so it is easier to read).
  We use it to look for impossible values (none here: no negatives, voltage around 240 V).

## Cell: load the weather data
```python
weather_raw = pd.read_csv(DATA_DIR / "weather_sceaux_hourly.csv", skiprows=3)
```
`skiprows=3` skips the 3 information lines at the top of the file (location, elevation, timezone).
**Result:** 34,608 hourly rows (time, temperature, humidity).

---

## 1.1 Data quality check

### Missing values table
`power_raw.isna().sum()` counts missing values per column; `.mean() * 100` gives the percentage.
**Result:** 25,979 missing values (1.25%) in every measurement column — always in the same rows, meaning the meter was
offline at those moments (not just one broken sensor).

### Timestamps
```python
power_raw["timestamp"] = pd.to_datetime(power_raw["Date"] + " " + power_raw["Time"], format="%d/%m/%Y %H:%M:%S")
```
Joins the date and time text and converts it to a real datetime. `format=` tells pandas the date is day/month/year.
Then we check:
- first and last reading → 16 Dec 2006 17:24 to 26 Nov 2010 21:02,
- duplicated timestamps → 0,
- expected minutes between first and last reading vs rows in the file → equal, so **no rows are missing**; only values are missing.

### Gap lengths
```python
is_missing = power_raw["Global_active_power"].isna()
block_id = (is_missing != is_missing.shift()).cumsum()
gap_lengths = is_missing[is_missing].groupby(block_id[is_missing]).size()
```
- `is_missing` is True/False for every minute.
- `is_missing != is_missing.shift()` is True every time the value changes (missing → not missing or the opposite).
  `cumsum()` turns this into a block number, so every continuous run gets its own id.
- Grouping the missing minutes by block id and counting gives the **length of each gap**.

**Result:** 71 gaps; 62 are ≤ 1 hour; 6 are longer than a day; the longest is 5 days.

### Chart `01_missing_per_month`
Bar chart of missing minutes per month. Most missing data is in a few months (Aug & Sep 2010, Apr 2007, Jun 2009).

---

## Why this part matters
The findings decide Part 2: short gaps can be filled, long gaps cannot; there are no impossible values to fix;
the first and last days are incomplete.
