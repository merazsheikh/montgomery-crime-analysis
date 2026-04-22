# Montgomery County Crime Analysis (2016–2022)

Exploratory data analysis of 306,094 reported crime records from Montgomery County, Maryland (2016–2022). 20 visualizations answering 10 research questions about geography, time, seasonality, and the COVID-19 impact on crime patterns.

## Context

Completed as coursework for Kingston University's MSc Data Science programme (CI7330 Data Analytics & Visualisation, Coursework 1).

Group project: Meraz Jalaluddin Sheikh, Yahye Osman, George Harakopoulos, Ahmed Elmi.

**My contribution:** Worked across all phases with the group — data cleaning, transformation, analysis, visualization, and report writing. Collaborated on research questions and findings.

## Research questions answered

1. Which police response areas saw the most crimes (2016–2022)?
2. How does crime vary across seasons of the year?
3. Are regions with the highest Category A crimes the same as those with high overall crime?
4. Which districts feature the lowest police presence based on reported crimes?
5. Are there days of the week with more crime?
6. How has the rate and location of assault-related crimes changed over years?
7. Did COVID-19 change the rate of specific crimes?
8. Which police forces were most and least responsive?
9. Which districts' crimes are spread over the widest area?
10. What was the highest month for crime during COVID?

## Methods

- **Data cleaning:** 306K rows, handled 865K null cells using contextual imputation — PRA-based location filling, parent-column filling for hierarchical fields (Beat → Sector → PRA), "Unknown" placeholders where bias risk existed
- **Feature engineering:** Added Offense Category (A/B/Other), Pre/Post COVID flag, Season, Day/Month/Year breakdowns, Standard Distance for geographic spread
- **Statistical analysis:** Spearman rank correlation, mean/median/standard deviation, standard distance formula for geographic spread
- **Visualization:** 20 targeted plots — bar charts, heatmaps, time-series, geographic scatter with spread circles, stacked bars, regression models

## Key findings

- **Top 5 PRAs accounted for disproportionate crime** — 5,500+ reports at the top PRA alone
- **Seasonal variation was minimal** — 23–26% of crimes distributed across all four seasons
- **Category A and overall crime regions moderately correlated** — Spearman ρ = 0.42, indicating severity-targeted policing needs different geographic priorities than general crime response
- **Assault in residential areas** was the dominant pattern across years
- **Drug/Narcotic Violations dropped sharply during COVID**, while Identity Theft rose
- **Bethesda had the longest police dispatch delay** (average ~350 minutes); Takoma Park had the fastest response

## Files

- `report.pdf` — full group research report with all 20 visualizations

## Tech

Python · pandas · NumPy · matplotlib · seaborn · Spearman correlation