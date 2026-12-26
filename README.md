# Quantifying Green Equity in Los Angeles

Does income shape how much shade a neighborhood gets? This project compares tree canopy and household income across 2,454 census tracts in Los Angeles County.

**[View the interactive StoryMap](https://storymaps.arcgis.com/stories/73f87fce185d4cc9b179c98cbc165b47)**

![Side-by-side maps of tree canopy and median household income by census tract in Los Angeles](map_canopy_income.jpg)

## Key findings

Average tree canopy rises with income. Tracts in the highest-income quarter have **2.1 times** the canopy of tracts in the lowest.

| Median household income | Average tree canopy |
| --- | --- |
| Lowest quarter ($66,565 or less) | 11.1% |
| Second quarter (up to $88,571) | 13.8% |
| Third quarter (up to $115,219) | 16.6% |
| Highest quarter ($115,219 or more) | 23.2% |

- Income and canopy move together across the county (Spearman rank correlation of 0.54).
- Canopy averages 12.8% in majority-Hispanic tracts and 10.0% in majority-Black tracts, compared with 22.9% in majority-white tracts.
- One tract in Brentwood has 46% canopy. One tract in Watts has 5%.

## Data

[`la_county_tracts_canopy_income.csv`](la_county_tracts_canopy_income.csv) has one row for each of the 2,454 tracts.

| Column | Description | Source |
| --- | --- | --- |
| `geoid`, `tract` | 2020 census tract ID and name | U.S. Census Bureau |
| `place` | Approximate location | CalEnviroScreen 5.0 (draft) |
| `population` | Tract population | CalEnviroScreen 5.0 (draft) |
| `median_household_income` | Median household income in dollars. Values above $250,000 appear as 250001. | [American Community Survey](https://www.census.gov/programs-surveys/acs), 5-year estimates |
| `tree_canopy_pct` | Share of land covered by tree canopy | [LA County Enterprise GIS](https://www.arcgis.com/home/item.html?id=87ed4ed088f14b07be2dcff51500f68f), 2020 imagery |
| `calenviroscreen5_draft_percentile` | Statewide environmental burden percentile. Final scores may differ. | [California OEHHA](https://data.ca.gov/dataset/draft-calenviroscreen-5-0), 2026 |

The race and ethnicity figures use American Community Survey data that is not included in the file.

## Method

1. Joined tree canopy, median household income, and CalEnviroScreen scores by census tract.
2. Kept the 2,454 tracts with values for both canopy and income.
3. Compared average canopy across four income groups and measured the rank correlation.
4. Mapped the results in ArcGIS Online and published them as an ArcGIS StoryMap.

## Limitations

- The analysis shows correlation, not cause. It does not test the effect of past policies such as redlining.
- Tract averages can hide differences between blocks.

## About

Created by Jeonghyun Song, B.A. Urban Studies, University of California, Irvine.

This project began as coursework for GIS for Planning and Policy (Spring 2026) and was updated in December 2026.

Related project: [Mapping the Heat in Los Angeles](https://github.com/Song-Urban-GIS/Mapping-the-Heat-Spatial-Analysis-of-Urban-Heat-Islands-and-Mitigation-Strategies-in-Los-Angeles)
