# Part 7 — Model validation and conclusions (Member 6)

**Goal of this part:** collect the results, turn them into actionable insights and deliver them in the notebook,
the report and the slides.

---

## Cell: key numbers
A `pd.Series` of the most important results, all calculated from variables created earlier (nothing typed by hand):

| Key | Value |
|-----|-------|
| Period | 17 Dec 2006 – 25 Nov 2010 |
| Complete days | 1,418 |
| Average kWh per day | 26.19 |
| Peak hour | 20:00 |
| Weekend vs weekday | +19.1% |
| Winter vs summer | +95.0% |
| Max P(high \| hour) | 0.60 at 21:00 |
| Temperature vs daily kWh (r) | −0.554 |
| Best distribution | Normal |
| Regression: kWh per +1 °C | −0.76 |
| Regression: weekend effect | +4.88 kWh |
| Regression R² | 0.394 |
| PCA variance (2 components) | 32.6% |
| Day clusters | 1 |

If the notebook is changed, these numbers update automatically — then check the report and slides still match.

## Markdown: insights, recommendations, limitations, conclusion
- **5 insights** – each one links to a part of the analysis.
- **Recommendations** – practical actions (move appliances out of the evening peak, water heater at night, insulation, etc.).
  The brief asks for **actionable insights**; these are them.
- **Limitations** – one house, unknown residents/heating, modelled weather, removed outage hours. Showing limitations
  is a sign of good analysis.
- **Conclusion** – one paragraph answering the project goal.

---

## The report (`report/Energy_Consumption_Analytics_Report.docx`)
| Section | Content | Source member |
|---------|---------|---------------|
| Title page | Title + team table + date | All |
| 1 Introduction | Context + research questions | 1 |
| 2 Data Sources | Both datasets with citations | 1 |
| 3 Methodology | The 7 workflow steps + tools | 1 |
| 4 Data Cleaning | Problems table + result | 7 |
| 5 Feature Engineering & Selection | Features + ranking | 2 |
| 6 EDA | Daily routine, weekends, seasons, temperature | 3 |
| 7 Probability & Statistical Modeling | P(high \| hour), distributions, regression | 2, 6 |
| 8 Hypothesis Testing | Table of 5 tests | 4 |
| 9 PCA & Insight Visualization | PCA + clusters | 5 |
| 10 Insights & Recommendations | | 6 |
| 11 Limitations & Conclusion | | 6 |

## The presentation (14 slides)
Title → Goal → Data → Cleaning → Features → Daily routine → Weekends → Seasons → P(high | hour) → Tests →
Distributions & regression → PCA → Recommendations → Conclusion. Presenter for each slide: see `TEAM_GUIDE.md`.

## Shared team checklist
- [ ] Names in the notebook, report, slides and README.
- [ ] Numbers in the report/slides = numbers in the notebook.
- [ ] Notebook re-run from the top with no errors and saved.
- [ ] Report and slides opened and checked visually.
- [ ] Git history exists (see `STEPS.md`, Step 3b) and the version table is updated.
- [ ] Only `Project` is zipped and submitted.
