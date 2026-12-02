# Dataset Guide

The following data files document the steps from publicly sourced raw data to the complete-case country-year analysis. **Country-level averages are unweighted** and should not be confused with world population-weighted estimates.

| Folder | File | Purpose | Records |
| --- | --- | --- | ---: |
| `raw/` | `Agriculture_Rural_Development_WDI.csv` | Original World Bank WDI agricultural export. Contains metadata rows preceding the actual wide table. | Original source export |
| `raw/` | `CoAHD_Original.csv` | Original FAO/World Bank Cost and Affordability of a Healthy Diet export; several indicators and units. | 7,654 data rows |
| `cleaned/` | `Clean_Agriculture_2017_2023.csv` | Long-form 2017–2023 WDI records for value added, agriculture employment, and cereal yield. | 4,925 |
| `cleaned/` | `Clean_CoAHD_2017_2023.csv` | 2017–2023 healthy-diet cost in PPP units and unable-to-afford percentage. | 2,191 |
| `processed/` | `SAS_Combined_Agriculture_CoAHD_2017_2023.csv` | Matched five-indicator table used for core analysis, keyed by Country Code and Year. | **976 country-years / 141 countries** |
| `analysis/` | `Country_Level_Agricultural_Performance.csv` | One record per country with mean yield, mean unaffordability, mean diet cost and a yield-based High/Low grouping. | 141 |

## Preparation and traceability

1. Filter the agriculture export to the three WDI indicators and 2017–2023, reshape wide years into rows, and remove null values.
2. Filter CoAHD to healthy-diet cost and diet unaffordability for 2017–2023. For cost, use the **PPP_PS_D** unit in the raw export to avoid accidentally mixing local-currency records.
3. Match on **Country Code** and **Year**, retaining rows for which all five indicators are present. The final analysis table has 976 records, including repeated country observations across years.
4. Derive country-level averages separately; do not treat the country-average summary as the underlying 976-row analysis table.

The High/Low grouping in the summary is based on **country-average cereal yield**, not a composite agricultural performance score. It has 71 High and 70 Low countries; the split threshold in this file is approximately **3,298.61 kg/ha** (the sample median of country-average yields). This grouping is an exploratory supporting dataset. The paper's analysis of value-added and employment median splits uses different measures and must not be described as this same group.

## Reproducibility notes

- The Tableau Prep flow documents source cleaning but may need its absolute Windows paths and output locations updated on another computer.
- This repository includes supplied CSV outputs; it does not imply all downstream operations were authored as a single automated pipeline.
- Some country-years are excluded by complete-case matching. A missing country should not be interpreted as having low or zero unaffordability.
- No household-level data, population weighting, or causal estimates are included.
- Source attribution: World Bank World Development Indicators (WDI) and FAO / World Bank Cost and Affordability of a Healthy Diet (CoAHD).
