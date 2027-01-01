# Healthcare Data Analysis and Patient Insights

### End-to-End Data Analysis and Preprocessing Using Python

---

## Project Overview

This project focuses on analyzing and preprocessing a comprehensive healthcare dataset using Python. The objective is to ensure data quality through systematic data cleaning, duplicate removal, text standardization, date parsing, outlier checking, feature engineering, and exploratory data analysis (EDA) supported by visual insights.

The cleaned workflow and visualizations provide a reliable foundation for understanding patient demographics, medical condition trends, hospital admission patterns, length of stay, and billing behavior.

---
## Repository Contents
- [healthcare_data_analysis2(1).ipynb](healthcare_data_analysis2(1).ipynb) – Main Jupyter Notebook containing data cleaning, IQR outlier checks, and visualizations.
- [README.md](README.md) – Project documentation, workflow overview, key findings, and limitations.
- [healthcare_dataset.csv](healthcare_dataset.csv) – Dataset used for analysis.
---

## Dataset Information

The dataset includes patient demographics, medical conditions, hospital admission and discharge dates, doctors, hospitals, insurance providers, billing amounts, room numbers, admission types, medications, and test results.

| Dataset Details | Information |
| :--- | :--- |
| **Target Domain** | Healthcare & Patient Analytics |
| **Records & Columns** | 55,500 records and 15 columns (54,966 after deduplication) |
| **Key Operations** | Data Cleaning, Text Standardization, IQR Outlier Check, Feature Engineering, EDA |
| **Final Output** | Documented Jupyter Notebook & Visualizations |

**Original Dataset:** `healthcare_dataset.csv`

---

## Tools and Technologies

* **Python** – Core programming language used for data analysis.
* **Jupyter Notebook** – Interactive environment used to execute and document the workflow.
* **Pandas & NumPy** – Used for data manipulation, cleaning, and numerical calculations.
* **Matplotlib & Seaborn** – Used for generating exploratory data visualizations and plots.

---

## Data Pre-processing & Workflow

The analysis and preparation pipeline was structured into the following sequential steps:

### 1. Data Loading and Initial Inspection
* Imported `healthcare_dataset.csv` using Pandas.
* Inspected dataset shape, column names, data types, missing values, and initial records using `head()`, `shape`, `columns`, `info()`, `describe()`, and `isnull().sum()`.

### 2. Data Cleaning & Standardization
* Identified and removed **534 duplicate rows**, reducing the dataset from 55,500 to **54,966 records**.
* Standardized text formatting in `Name` and `Doctor` using `.str.title()` and trimmed whitespace in `Hospital` using `.str.strip()`.
* Converted `Date of Admission` and `Discharge Date` columns to `datetime` objects using `pd.to_datetime()`.
* Identified **106 records with negative `Billing Amount` values** and created a filtered copy (`billing_df`) containing non-negative billing entries for financial metrics while keeping `df` for demographic and overall counts.

### 3. Outlier Checking (IQR Method)
* Ran an Interquartile Range (`1.5 × IQR`) check across `Age`, `Billing Amount`, and `Room Number`, returning **0 statistical outliers** due to wide bounds.
* Kept `billing_df` for financial summaries and charts because statistical IQR bounds do not automatically flag negative billing entries.

### 4. Feature Engineering
* **Length of Stay:** Calculated hospital stay duration in days (`Discharge Date - Date of Admission`).
* **Age Group:** Grouped patient ages into bins (`0-18`, `19-35`, `36-50`, `51-65`, `66+`).
* **Admission Year & Admission Month:** Extracted admission year and month name for trend analysis.

### 5. Exploratory Data Analysis (Without Visualization)
* **GroupBy Analysis:** Aggregated average `Billing Amount` by `Medical Condition` using `billing_df`.
* **Yearly Admissions Summary:** Counted total hospital admissions per `Admission Year` (2019–2024).

### 6. Exploratory Data Analysis & Visualizations
Created separate charts tailored to each analytical situation using a consistent teal theme (plus a dedicated palette for grouped comparisons), titles, axis labels, and Markdown notes:
1. **Histogram:** Patient Age Distribution
2. **Pie Chart:** Gender Distribution
3. **Bar Chart (Countplot):** Distribution of Medical Conditions
4. **Bar Chart (Countplot):** Distribution of Admission Types
5. **Histogram:** Distribution of Hospital Billing Amount
6. **Horizontal Bar Chart:** Average Billing by Medical Condition
7. **Line Chart:** Monthly Hospital Admission Trends
8. **Boxplot:** Hospital Stay (Length of Stay) by Medical Condition
9. **Scatter Plot:** Relationship Between Age and Billing Amount
10. **Grouped Bar Chart:** Medical Conditions by Gender

---

## Key Findings & Observations

1. **Balanced Demographics:** Male (50.0%) and Female (50.0%) patients are evenly represented, with ages from 13 to 89 (average ~51.5 years).
2. **Uniform Categories:** Medical conditions and admission types appear at relatively even frequencies across the dataset.
3. **Average Billing by Condition:** Mean billing amounts cluster closely around ~$25,500 across conditions, with Obesity (~$25,859) and Diabetes (~$25,714) slightly higher than Cancer (~$25,206).
4. **Negative Billing Records:** 106 records contain negative `Billing Amount` values (down to about `-2008.49`) and are excluded from `billing_df` for financial plots.
5. **Admission Volume:** Annual admissions stay steady around 10,800–11,200 from 2020–2023, with partial-year counts in 2019 (7,300) and 2024 (3,827).
6. **Length of Stay & Billing vs. Age:** Length-of-stay distributions are similar across conditions, and billing amounts show a wide spread across ages with no strong linear trend.

---

## Conclusion

Combining systematic cleaning, `df` vs. `billing_df` separation, IQR outlier verification, and consistent visualizations provides a clear, reproducible overview of patient demographics, admissions, and billing patterns.

---

## Limitations and Considerations

* **Negative Billing Exclusion:** 106 negative billing rows remain in `df` for demographic/record counts but are excluded from `billing_df` for financial metrics.
* **Wide IQR Bounds:** Statistical IQR checks returned 0 outliers despite negative billing values, reinforcing the need for domain-based filtering.
* **Synthetic Uniformity & Partial Years:** Relatively uniform distributions suggest synthetic/sampled data, and 2019/2024 represent partial-year coverage.
