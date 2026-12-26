# 00 — Folder Guide: what every file is

## The two main folders

| Folder | Submit it? | What it is for |
|--------|------------|----------------|
| `Project/` | **Yes** | Everything the instructor receives |
| `02_Not_For_Submission/` | **No** | Help for the team: steps, roles, explanations, project log |

---

## `Project/`

| File / folder | What it is | Who made it / how |
|---------------|-----------|-------------------|
| `Energy_Consumption_Analytics.ipynb` | **The main deliverable.** One Jupyter Notebook with 7 parts across seven members. It contains the code, the outputs (tables, charts) and the explanations. | Written by the team; outputs are produced by running it |
| `data/household_power_consumption.zip` | **Raw energy data** (real). One reading per minute for one house near Paris, Dec 2006 – Nov 2010, 2,075,259 rows. Kept zipped (20 MB instead of 127 MB); pandas reads the zip directly. | Downloaded from the UCI Machine Learning Repository |
| `data/weather_sceaux_hourly.csv` | **Raw weather data** (real). Hourly temperature and humidity for the same place and period. The first 3 lines are information about the location, then the table starts. | Downloaded from the Open-Meteo Historical Weather API |
| `data/energy_hourly_clean.csv` | **Clean data** produced by Part 2: 34,132 hourly rows with energy, sub-meters, voltage and weather. | Created automatically when the notebook runs |
| `figures/` | All 22 charts as PNG images. Used in the report and the slides. | Created automatically by the `save_fig()` function |
| `report/Energy_Consumption_Analytics_Report.docx` | The written report (11 sections). | Member 6 (with sections from every member) |
| `presentation/Energy_Consumption_Analytics_Presentation.pptx` | The slides (14 slides). | Member 6 (each member presents their own slides) |
| `requirements.txt` | List of Python libraries needed. `pip install -r requirements.txt` installs them all. | — |
| `README.md` | Short description of the project, the data sources, the folder layout and how to run it. The instructor usually reads this first. | — |

### The figures, one by one

| File | Part | Shows |
|------|------|-------|
| `01_missing_per_month.png` | 1 | Missing minutes in each month of the raw data |
| `02_outliers_by_hour.png` | 2 | Box plot of hourly energy for each hour of the day |
| `03_feature_selection.png` | 3 | Feature ranking by correlation and mutual information |
| `04_distributions.png` | 4 | Histograms of hourly and daily energy (univariate) |
| `05_hourly_profile.png` | 4 | Average energy by hour + split by sub-meter |
| `06_weekday_vs_weekend.png` | 4 | Hourly profile for weekdays vs weekends |
| `07_heatmap_day_hour.png` | 4 | Average energy for every day-of-week × hour |
| `08_monthly_trend.png` | 4 | Average daily energy per month over 4 years |
| `09_seasons_and_months.png` | 4 | Box plot by season + bar chart by month |
| `10_seasons_by_submeter.png` | 4 | Which sub-meter uses the energy in each season |
| `11_temperature_effect.png` | 4 | Daily energy vs daily temperature |
| `12_temperature_bands_and_correlation.png` | 4 | Energy by temperature band + correlation matrix |
| `12b_multivariate_pairplot.png` | 4 | Pair plot of 5 daily variables by season (multivariate) |
| `13_probability_high_usage_by_hour.png` | 5 | P(usage > threshold \| hour) |
| `14_pca_explained_variance.png` | 6 | Variance explained by each principal component |
| `15_pca_scatter.png` | 6 | Days in PCA space, by season and by day type |
| `16_pca_loadings.png` | 6 | Which hours drive PC1 and PC2 |
| `17_choosing_k.png` | 6 | Elbow method and silhouette score for K-Means |
| `18_kmeans_clusters.png` | 6 | The 3 clusters in PCA space |
| `19_cluster_profiles.png` | 6 | Average day of each cluster |
| `20_distribution_fit.png` | 5 | Normal / Lognormal / Gamma fits + Q-Q plot |
| `21_regression_residuals.png` | 5 | Residual checks for the regression model |

---

## `02_Not_For_Submission/`

| File | What it is |
|------|-----------|
| `README.md` | Index of this folder |
| `STEPS.md` | Step-by-step checklist from installing Python to submitting (including Git versioning) |
| `TEAM_GUIDE.md` | The split of work: each member's role, numbers to remember, questions the instructor may ask, who presents which slide |
| `PROJECT_REPORT.md` | Log of how the project was built and a line-by-line check against the project brief (PDF) |
| `Explanations/` | Detailed explanation of everything: this file, one file per notebook part, and a statistics concepts file |
