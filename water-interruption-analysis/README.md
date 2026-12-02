# Addis Ababa Water Interruption Analysis (2020)

## Project Overview

This project examines household-level water service interruptions across six sub-cities of Addis Ababa, Ethiopia. It uses observations collected during the dry season (May 2020) and wet season (August 2020).

The analysis converts colour-coded hourly observations in the original Excel workbook into a structured dataset suitable for data analysis.

## Dataset

The dataset was obtained from the University of Oxford REACH research project.

- Source: https://ora.ox.ac.uk/objects/uuid:72b9aa27-0d04-45af-8717-7cb62a6bc2df
- Study location: Addis Ababa, Ethiopia
- Seasons: Dry season and wet season
- Coverage: 30 household records per season across six sub-cities
- Observation period represented in the workbook: 10 days per season, with 240 hourly observations per household

## Data Processing

The original workbook stores hourly observations using cell background colours rather than ordinary cell values.

The workbook Notes sheet identifies the categories:

- Black: Interruption
- Blue: Daytime
- Green: Nighttime

Processing included workbook inspection, colour-based extraction, metadata completion, validation, and CSV export.

## Processed Dataset

- 14,400 observations
- 7 columns
- 2 seasons
- 60 household-season records
- 3 observation categories

### Observation Counts

| Observation | Count |
|---|---:|
| Interruption | 6,214 |
| Daytime | 4,288 |
| Nighttime | 3,898 |
| **Total** | **14,400** |

Validation confirmed no missing values or duplicate rows.

## Important Data Limitation

Although the workbook Notes sheet identifies the wet season as August 2020, the hourly column headers in both seasonal sheets contain timestamps from May 4 to May 13, 2020.

The original timestamps have been preserved. The wet-season dates should be interpreted cautiously until this discrepancy is verified with the data source.

## Project Structure

- `data/raw/addis_ababa_water_interruption_2020.xlsx`
- `data/processed/addis_ababa_water_interruption_cleaned.csv`
- `notebooks/01_data_understanding_cleaning.ipynb`

## Tools

Python, pandas, openpyxl, and Jupyter Notebook.

## Current Phase

**Phase 1: Data Understanding and Cleaning**

The next phase will focus on exploratory data analysis, including seasonal comparisons, interruption patterns, and differences across sub-cities.
