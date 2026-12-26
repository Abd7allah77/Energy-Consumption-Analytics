# Energy Consumption Analytics

Data Analysis — Final Project (Project 15)

**Goal:** understand how energy usage changes with time and conditions (hour, weekday/weekend, season and temperature),
using almost four years of real household meter data.

## Data sources

| File | Source |
|------|--------|
| `data/household_power_consumption.zip` | Individual Household Electric Power Consumption — UCI Machine Learning Repository (Hebrail & Berard, 2006). https://doi.org/10.24432/C58K54 |
| `data/weather_sceaux_hourly.csv` | Hourly temperature and humidity for Sceaux, France — Open-Meteo Historical Weather API (https://open-meteo.com, CC BY 4.0) |

## Project contents

```
01_Submission/
├── Energy_Consumption_Analytics.ipynb   # main notebook (all 7 parts)
├── data/
│   ├── household_power_consumption.zip  # raw minute-level meter data (UCI)
│   ├── weather_sceaux_hourly.csv        # raw hourly weather (Open-Meteo)
│   └── energy_hourly_clean.csv          # clean hourly data (created by the notebook)
├── figures/                             # all charts (created by the notebook)
├── report/
│   └── Energy_Consumption_Analytics_Report.docx
├── presentation/
│   └── Energy_Consumption_Analytics_Presentation.pptx
├── requirements.txt
└── README.md
```

## Notebook structure

| Part | Topic | Owner |
|------|-------|-------|
| 1 | Data Acquisition & Understanding | Member 1 |
| 2 | Data Cleaning | Member 7 |
| 3 | Feature Engineering & Selection | Member 2 |
| 4 | Exploratory Data Analysis & Visualization | Member 3 |
| 5.1–5.3 | Conditional probability & Bayes | Member 2 |
| 5.4 | Hypothesis tests & correlation | Member 4 |
| 5.5–5.6 | Distribution fitting, OLS & diagnostics | Member 6 |
| 6 | PCA & Insight Visualization | Member 5 |
| 7 | Results validation & recommendations | Member 6 |

## How to run

1. Install Python 3.10 or newer.
2. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
3. Open the notebook from this folder and run all cells (takes about 1 minute):
   ```
   jupyter notebook Energy_Consumption_Analytics.ipynb
   ```

## Main findings

- Two daily peaks: 7–8 AM and 8–9 PM. P(high usage | hour) goes from 0.02 at night to 0.60 at 9 PM.
- Weekend days use 19% more energy than weekdays (p < 0.001).
- Winter days use 95% more energy than summer days (p < 0.001); August is the lowest month (holidays).
- Colder days mean higher consumption (r = −0.55); an additional 1 °C is associated with 0.76 kWh less use per day in the fitted model.
- Daily consumption is best described by a Normal distribution (P(day > 40 kWh) ≈ 0.08).
- PCA + K-Means find three types of day: working days, home-all-day days and away days.

## Notebook history

Run `git clone Energy_History.bundle notebook-history` and then `git -C notebook-history log --oneline`. Tags v1.0 and v1.1 preserve the project before and after validation changes. These snapshots record maintenance, not individual student contributions.
