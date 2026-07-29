# WEEK-8-PROJECT
CAPSTONE PROJECT
# Global Health & Life Expectancy Trends Dashboard

**AnalystLab Africa — Data Analytics Internship (Batch B) — Week 8 Capstone Project**

Author: Okoli Amarachi Veronica

---

## 📌 Project Objective

This project applies the complete data analytics workflow — cleaning, analysis, visualization, and interpretation — to explore global progress in **health and life expectancy outcomes** from 1960 to the present, using the World Bank's World Development Indicators (WDI) dataset.

**Guiding question:** How have life expectancy, child and maternal mortality, and health spending changed over time, and what do these trends reveal about global health progress and remaining gaps?

## 📊 Dataset

- **Source:** [World Bank World Development Indicators (WDI)](https://datatopics.worldbank.org/world-development-indicators/) — Bulk CSV download
- **Coverage:** 264 countries, regions, and income-group aggregates, 1960–2024
- **Indicators used:**

| Indicator | WDI Code | Description |
|---|---|---|
| Life Expectancy at Birth | `SP.DYN.LE00.IN` | Average years a newborn is expected to live |
| Infant Mortality Rate | `SP.DYN.IMRT.IN` | Deaths per 1,000 live births, under age 1 |
| Under-5 Mortality Rate | `SH.DYN.MORT` | Deaths per 1,000 live births, under age 5 |
| Maternal Mortality Ratio | `SH.STA.MMRT` | Deaths per 100,000 live births |
| Health Expenditure (% of GDP) | `SH.XPD.CHEX.GD.ZS` | Current health spending as a share of GDP |

*(Note: the dataset was originally scoped around Technology & Internet Adoption indicators before switching focus to Health & Life Expectancy indicators for the final analysis.)*

## 🧹 Data Cleaning (Power Query)

1. Filtered the dataset to the 5 health indicators above (by Indicator Code).
2. Unpivoted year columns (1960–2024) into `Year` and `Value` columns — converting wide format into long/tidy format for time-series analysis.
3. Set correct data types: `Year` as Whole Number, `Value` as Decimal Number.
4. Removed rows with missing values rather than estimating figures, to preserve data integrity.
5. Retained all 264 countries/regions in the model and used Power BI's **Top N filtering** to dynamically surface top-performing countries per indicator, rather than pre-selecting a fixed list.

## 📈 Dashboard

Built in **Power BI Desktop**, two pages:

- **Health Overview** — KPI cards (Life Expectancy, Infant Mortality, Health Expenditure %, Maternal Mortality, Under-5 Mortality), Life Expectancy trend, Infant Mortality trend, Health Expenditure % trend, Top 10 Countries by Life Expectancy
- **Child and Maternal Health** — Under-5 Mortality trend, Maternal Mortality trend, Top 10 Countries by Lowest Under-5 Mortality

Both pages share **synced Country and Year slicers** for interactive filtering.

## 🔑 Key Findings

| Indicator | 1960 (earliest) | Latest (2023/2024) |
|---|---|---|
| Life Expectancy (years) | 72.0 | 84.0 |
| Infant Mortality (per 1,000) | 99.0 | 19.66 |
| Under-5 Mortality (per 1,000) | 151.0 | 25.86 |
| Maternal Mortality (per 100,000) | 397.0 | 121.24 |
| Health Expenditure (% of GDP) | 5.43% | 9.57% |

- Life expectancy rose from 72 to 84 years, reflecting long-term healthcare and living-standard gains.
- Infant and under-5 mortality both fell by ~80%, showing major progress in child healthcare.
- Health expenditure as a share of GDP nearly doubled.
- Maternal mortality declined overall but spiked around 2021 (160.96) before falling again — a possible pandemic-related disruption.
- Andorra, San Marino, and Japan rank in the global Top 10 for both life expectancy and lowest under-5 mortality.

## 💡 Recommendations

1. Sustain and scale interventions driving falling child mortality (vaccination, maternal care access).
2. Investigate the 2021 maternal mortality spike and build health-system resilience against future shocks.
3. Study top-performing countries (Japan, Andorra, San Marino) as case studies for health-system design.
4. Continue increasing health expenditure share, given its historical link to improved outcomes.
5. Prioritize continuity of maternal/child healthcare during crises to protect hard-won progress.

## 📁 Repository Contents

```
├── README.md                          # This file
├── data/                              # (Optional — see note below)
├── WDI_Health_Dashboard.pbix           # Power BI dashboard file
├── Capstone_Report.pdf                 # Final written report
└── screenshots/                       # Dashboard page screenshots
```

*Raw dataset not included due to file size — download directly from the [World Bank WDI page](https://datatopics.worldbank.org/world-development-indicators/).*

## 🛠️ Tools Used

Power BI Desktop · Power Query · DAX · World Bank WDI Data

## 📹 Demo Video

[Link to be added]

---

#AnalystLabAfrica #DataAnalytics #PowerBI #DataVisualization #WorldBank #DataAnalysis #BusinessIntelligence #PowerQuery #DAX #DataStorytelling
