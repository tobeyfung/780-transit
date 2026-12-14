# Transportation Convenience Across 230 U.S. Cities

A Transportation Convenience Score (0–100) that compares U.S. cities on public transit funding, transit ridership, and walkability, built for people who live without a car.

[![Slides](https://img.shields.io/badge/Slides-PDF-red?logo=adobeacrobatreader)](slides/transit-slides.pdf) [![Notebook](https://img.shields.io/badge/Notebook-PDF-blue?logo=jupyter)](docs/transit-notebook.pdf)


---

## Executive Summary

**Big cities score highest on transportation convenience, with a median score of about 26 against about 23 for medium and small cities, but the gap between tiers is small compared with the spread inside each tier.**

| **22** | **0.03** | **+58%** |
|:---|:---|:---|
| Small and medium cities score at or above the big-city average of 32.1 | Correlation between population growth and change in score | Ridership change in big cities, 2020 to 2023 |

- **Score drivers:** Walkability has the strongest correlation with the score (0.85), ahead of ridership (0.77) and funding (0.70).
- **Regions:** The Northeast scores highest in every tier, and small Southern cities score lowest (15.3).

---

## Data Structure Overview

Six public sources were cleaned and joined into one city-year table on City, State, and Year, then scored with equal weights on funding per capita, ridership per capita, and walkability.

**Sources:**
- U.S. Census Bureau city population estimates
- FTA total funding time series
- FTA National Transit Database monthly ridership
- Social Data Commons (UVA) walkability index
- U.S. EPA National Walkability Index
- U.S. Census Bureau 2010 place boundaries

![Data model: four cleaned tables joined into one merged panel](images/data-model.png)

*Figure 1. Data model: four cleaned tables joined into one merged panel.*

---

## Key Insights

### 1. Big cities lead, and the lead is growing

Big cities averaged about 31 in 2020 and about 34 in 2023, while medium and small cities stayed flat. Ridership rose in every tier since 2020, most in big cities.

![Median convenience score and ridership change by city size tier](images/summary-tiers.png)

*Figure 2. Median convenience score and ridership change by city size tier.*

### 2. 22 small and medium cities match the big-city average

11 small and 11 medium cities meet or exceed the big-city average of 32.1. Olympia, WA leads at 57.3, followed by Miami (50.1) and Salt Lake City (48.5).

![Small and medium cities at or above the big-city average](images/summary-benchmark.png)

*Figure 3. Small and medium cities at or above the big-city average.*

### 3. Population growth does not explain convenience

Across 230 cities, population growth from 2020 to 2023 and the change in score have a correlation of about 0.03, so fast-growing cities did not reliably get easier to live in without a car.

![Population growth vs change in convenience score, 230 cities](images/graph10.png)

*Figure 4. Population growth vs. change in convenience score, 230 cities.*

---

## Caveats

- **Imperfect joins.** The sources use four different geographies, and many records that did not match were dropped to reach 230 cities.
- **Equal weights are a modeling choice.** Other weightings would change the rankings.
- **COVID-19 is in the window.** 2020–2023 covers the ridership drop and recovery.
- **Correlations, not causes.** Funding is not service quality, and income, density, and car ownership are not controlled for.

---

## Team

Team 3: Ryan Jiang, Chenxi Wu, Jingyu Zhang, and Tobey Fung
