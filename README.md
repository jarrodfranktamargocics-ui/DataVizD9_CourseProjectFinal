# Agricultural Development & Healthy-Diet Affordability

**Assessing the Relationship Between Agricultural Development and the Affordability of Healthy Diets (2017–2023)**

A data analytics and visualization course project examining how agricultural structure, cereal productivity, and economic access to a healthy diet vary across countries. Developed for **SDG 2: Zero Hunger**, with an audience-centered interactive dashboard created in Tableau.

> **Repository status:** Original, cleaned, processed, and selected summary datasets are included along with a Tableau Prep cleaning flow. The final packaged Tableau dashboard, ACM paper, and presentation are not yet included because they are still being finalized.

## Project overview

Producing more food does not necessarily make nutritious diets affordable. This study compares three agricultural measures—agricultural value added, agricultural employment, and cereal yield—with two food-access measures: the cost of a healthy diet and the proportion of people unable to afford one. The goal is to communicate cross-country patterns without implying that correlations establish cause and effect.

The analysis covers **2017–2023** and uses **976 complete matched country-year observations across 141 countries**, based on the current research manuscript. The values are descriptive and should not be interpreted as population-weighted global estimates.

## Research questions

1. How do agricultural value added, agricultural employment, and cereal yield relate to the PPP cost of a healthy diet and the proportion unable to afford it?
2. How do these five measures differ across countries and over time?
3. Do countries with higher agricultural shares of GDP and employment also have higher diet unaffordability?
4. Do countries with higher cereal yield have lower diet unaffordability and lower PPP diet cost?
5. What country-level patterns emerge after combining the datasets by **Country Code** and **Year**?

## Data and methods

| Source | Indicators used |
| --- | --- |
| World Bank — World Development Indicators (WDI), Agriculture & Rural Development | Agriculture, forestry and fishing value added (% of GDP); employment in agriculture (%); cereal yield (kg/hectare) |
| FAO / World Bank — Cost and Affordability of a Healthy Diet (CoAHD) | Healthy-diet cost (PPP dollars/person/day); population unable to afford a healthy diet (%) |

Records are matched by country code and year and restricted to complete observations for all five measures. The study uses descriptive statistics, distributions, scatter plots, Pearson correlations, yearly trends, geographic comparisons, and median-split comparisons of the separate agricultural indicators. **No single agricultural performance score is created.**

Primary sources: [World Bank WDI](https://data.worldbank.org/) · [FAO Food Prices for Nutrition](https://www.fao.org/food-prices-for-nutrition/)

## Dashboard walkthrough

The project uses a continuous, scrollable dashboard with three clearly labeled sections:

| Section | Intended audience | What it communicates |
| --- | --- | --- |
| **Global overview** | All viewers | KPI summaries, geographic distribution of diet unaffordability, and highest/lowest country comparisons |
| **Farming Productivity & Healthy Food Access** | **Asenath**, small-scale vegetable farmer | Agricultural employment and cereal yield in relation to diet unaffordability, with a year selection |
| **Healthy Food & Household Affordability** | **Jessie**, working parent and household food buyer | Healthy-diet cost and unaffordability trends, a country selector, and a correlation matrix |

Interactive controls are scoped to relevant charts: the farmer section uses a **Year** selection and the household section a **Country** selection. The precomputed correlation matrix summarizes pooled data and is **not** recalculated by the country filter. Viewers should read each chart's title and data coverage before comparing results.

**Published dashboard:** _Link to be added after publication and final interaction testing._

## Selected findings

The latest manuscript reports the following Pearson correlations across the matched country-year observations:

| Relationship with diet unaffordability | Pearson r |
| --- | ---: |
| Agricultural employment | +0.76 |
| Agricultural value added (% of GDP) | +0.69 |
| Cereal yield | -0.51 |
| Healthy-diet cost | +0.14 |

Between 2017 and 2023, the unweighted mean healthy-diet cost increased from roughly **PPP $3.07** to **PPP $4.33** per person per day, while mean unaffordability fluctuated instead of rising in parallel. Country-level differences were substantial. These results describe associations, **not causal effects**, and the dataset omits income and other potentially important explanatory factors.

## Repository structure

```text
SDG2_Agriculture_Healthy_Diet/
├── README.md
├── .gitignore
├── data/
│   ├── raw/
│   │   ├── Agriculture_Rural_Development_WDI.csv
│   │   └── CoAHD_Original.csv
│   ├── cleaned/
│   │   ├── Clean_Agriculture_2017_2023.csv
│   │   └── Clean_CoAHD_2017_2023.csv
│   ├── processed/
│   │   └── SAS_Combined_Agriculture_CoAHD_2017_2023.csv
│   ├── analysis/
│   │   └── Country_Level_Agricultural_Performance.csv
│   └── README.md
├── tableau/
│   ├── prep/
│   │   ├── FINAL-DATAVIZ.tfl
│   │   └── README.md
│   └── dashboard/                 # Final .twbx to be added
├── paper/                         # Final ACM paper to be added
└── presentation/                  # Final slides to be added
```

### Data lineage

The two original source files are retained without modifying their contents. The agricultural WDI export includes metadata lines before the actual data table, so Tableau Prep or other preparation steps must select the data section rather than treating its first line as the table header. The cleaned CSVs represent long-format, filtered indicators. The combined CSV is the **976-row, 141-country complete-case analysis table** used for the published research results. The 141-row country performance summary contains country averages and an exploratory High/Low cereal-yield classification; it is **not** a unified agricultural performance index.

The Tableau Prep flow in `tableau/prep/` documents the two-source cleaning work. It still references original Windows paths and output destinations, so other users must reconnect the file inputs and set their own output paths before running it. The final matched CSV is supplied as a separate reproducible data artifact; the included flow alone does not document every downstream merge/export step. Read `data/README.md` and `tableau/prep/README.md` before rerunning.

## How to explore the materials

1. Inspect `data/README.md` to understand original, cleaned, combined, and summary files. Open `tableau/prep/FINAL-DATAVIZ.tfl` in Tableau Prep Builder to inspect the cleaning flow (reconnect local file paths as needed). When available, open the final `.twbx` in `tableau/dashboard/` with Tableau Desktop or Tableau Public.
2. Read the ACM-format research paper under `paper/` for the dataset definitions, analysis, figures, limitations, and references.
3. Review the slides under `presentation/` for the audience-oriented explanation and project presentation.
4. Use the published Tableau link above once it has been supplied and verified.

## Team

**Group 9 — 4CSD | University of Santo Tomas**

- Aasen Sofia P. Abelardo
- Jesus Carlos G. Lazaro
- Jarrod Frank B. Tamargo

## Notes on interpretation

- This study uses **unweighted country means**, not population-weighted world estimates.
- Some country-years are excluded because one or more indicators are missing.
- Cereal yield is a measure of cereal production, not vegetable yield or total farm productivity.
- Correlation is not causation; country-level findings are not direct household or individual-farm predictions.
- Please consult the final paper for definitions, limitations, and citations once uploaded.

## Attribution

Data: World Bank World Development Indicators and FAO/World Bank CoAHD. Figures and visualizations: project team, using SAS Viya and Tableau. For formal source citations and the team's AI-tool disclosure, see the final research paper once added.
