# Miami Housing Affordability Analysis (2012–2026)

## Project Overview

This project analyzes how housing affordability in Miami has changed between 2012 and 2026. Using Zillow and FRED data, I compared home value growth, household income growth, housing cost burden, and Miami’s affordability trend relative to the national average.

## Dashboard

![Dashboard Screenshot](images/final_dashboard.png)

View the interactive Tableau dashboard here:

(https://public.tableau.com/app/profile/roger.morales7299/viz/MiamiHousingAffordabilityAnalysis2012-2026/Dashboard3?publish=yes)

## Objective

Determine whether household income growth has kept pace with rising housing costs in Miami and evaluate how affordability has changed for prospective homebuyers.

## Tools Used

- Excel
- Tableau Public

## Data Sources

- Zillow Home Value Index
- Zillow new homeowner affordability metrics
- Federal Reserve Economic Data (FRED)
- U.S. Census Bureau SAIPE income estimates

## Methodology

- Aggregated monthly observations into annual averages.
- Merged multiple datasets into a master table using year as the primary key.
- Created derived metrics, including:
  - Home Price-to-Income Ratio
  - Indexed Growth (2012 = 100)
- Built an interactive Tableau dashboard to visualize affordability trends.

## Key Findings

- Miami single-family home values increased 242% from 2012 to 2026.
- Median household income increased 97% from 2012 to 2024.
- Housing cost burden increased from 25% to 49%.
- Miami’s housing burden exceeded the national average by 16 percentage points in 2026.
- The home price-to-income ratio rose from 4.4 to 7.7 years of income.

## Skills Demonstrated

- Data cleaning and preparation
- Time series aggregation
- Data modeling and merging
- Derived metric creation
- Tableau dashboard development
- Data storytelling and reporting

## Files

- `data/miami_housing_master.csv` — cleaned master dataset
- `dashboard/miami_housing_dashboard.twb` — Tableau workbook
- `case_study/miami_housing_case_study.pdf` — written case study
- `images/final_dashboard.png` — dashboard preview