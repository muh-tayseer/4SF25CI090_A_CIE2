# Google Play Store Apps: EDA and Feature Engineering

**Name:** Muhammad Tayseer | **USN:** 4SF25CI090 | **Section:** A

## Overview
This project explores the Google Play Store apps dataset. It covers data cleaning, exploratory data analysis (EDA) and feature engineering using Python and Pandas.

## Dataset
- **Source:** https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv
- **File:** `googleplaystore.csv` (original, 10,841 rows x 13 columns, 7.3 MB in memory)
- **Domain:** Mobile apps. Each row is one app, with its category, rating, reviews, size, installs, type, price, content rating, genres, last update date, version and Android version.

## Objectives
- Load and inspect the data
- Find and fix data quality problems
- Explore patterns with statistics and plots
- Create useful new features and check them

## Methodology
1. **Understanding:** shape, data types, memory usage, sample rows.
2. **Cleaning:** removed 1 corrupted row, 483 exact duplicates and 698 repeated app names. Converted Reviews, Installs, Price and Size to numbers and Last Updated to a date. Filled a few small gaps. Left Rating and Size_MB missing on purpose.
3. **EDA:** descriptive statistics, outliers (IQR method), univariate, bivariate and multivariate plots, and 14 written observations.
4. **Feature engineering:** 15 new features, checked for data types, missing values and leakage.
5. **Saving:** cleaned and final CSV files.

## Key findings
- 92% of apps are free and 82% are rated for everyone.
- Reviews and Installs are extremely skewed. A few apps hold most of them.
- Reviews and Installs are strongly related (Spearman correlation 0.97).
- Ratings stay between 4.0 and 4.5 for most apps. Paid apps average 4.26 and free apps 4.17.
- Price and category change the rating very little.
- About 84% of apps were last updated in 2017 or 2018.

## Engineered features (15)
| Type | Features |
|---|---|
| Date and time | Update_Year, Update_Month, Update_Weekday, Days_Since_Update |
| Mathematical | Reviews_per_Install, Log_Reviews, Name_Length |
| Categorical and encoding | Is_Free, Is_Family_Friendly, Genre_Count, Android_Min_Version |
| Binning | Price_Group, Installs_Level, Size_Group |
| Aggregation | Category_App_Count |

## Dataset dimensions
| Stage | Rows | Columns |
|---|---|---|
| Original | 10,841 | 13 |
| Cleaned | 9,659 | 13 |
| Final | 9,659 | 28 |

## Assumptions and limitations
- Installs is a minimum threshold (10,000+ is stored as 10,000).
- Rating (1,463) and Size_MB (1,228) have missing values that were not filled.
- For repeated app names, the row with the most reviews was kept.
- The data ends in August 2018.

## Files
| File | Description |
|---|---|
| `EDA_FeatureEngineering.ipynb` | Full notebook (code, outputs, explanations) |
| `googleplaystore.csv` | Original dataset |
| `googleplaystore_cleaned.csv` | Cleaned dataset |
| `googleplaystore_final.csv` | Cleaned data plus engineered features |
| `README.md` | This file |

## How to run
1. Install the libraries: `pip install pandas numpy matplotlib seaborn jupyter`
2. Keep `googleplaystore.csv` in the same folder as the notebook.
3. Open `EDA_FeatureEngineering.ipynb` and choose Run All.
