# waste-water-survey
📊 Wastewater SARS-CoV-2 Surveillance Data Analysis
📌 Project Overview

This project focuses on analyzing wastewater surveillance data to monitor SARS-CoV-2 (COVID-19) trends.
The goal is to use data analysis techniques to identify patterns, variability, and early warning signals for potential outbreaks.

🎯 Objectives

Analyze viral concentration trends in wastewater

Identify patterns and anomalies in detection rates

Perform statistical analysis for better understanding

Use visualization techniques to uncover insights

Support early detection of disease outbreaks


🗂️ Dataset Description

Dataset Type: Time-series wastewater data

Total Records: ~837,000+

Columns: 16

Key Features:

ptc_15d → Percent change in viral concentration

detect_prop_15d → Detection proportion

population_served → Population covered

date_start, date_end → Sampling period


🧹 Data Cleaning & Preprocessing

Handled missing values:

Numerical → Median

Categorical → "Unknown"

Removed duplicate records

Converted data types (datetime, numeric, categorical)

Handled outliers using IQR method


New columns created:

year → Extracted from date

month → Extracted from date

sampling_duration → Difference between start and end date

detection_level → Categorized detection rate:

Low (0–50)

Medium (50–80)

High (80–100)


📊 Exploratory Data Analysis (EDA)

🔹 Univariate Analysis

Histogram → Distribution of viral concentration

Boxplot → Outliers and spread

🔹 Bivariate Analysis

Scatter Plot → Relationship between viral concentration and detection

Line Chart → Trend over time

🔹 Multivariate Analysis

Heatmap → Correlation between variables

Pairplot → Multiple variable relationships


📈 Statistical Analysis

Mean (ptc_15d): 24.79

Median (ptc_15d): -7.0

Standard Deviation: 129.63

Variance: 16804.35


📌 Observations:

Data is highly right-skewed

Presence of extreme outliers

High variability in viral concentration


🔍 Key Insights

Viral levels show high fluctuation with sudden spikes

Detection rates are consistently high (~88%)

Majority of samples fall under high detection category

Clear time-based peaks indicate possible outbreak waves


🚀 Conclusion

This project demonstrates that wastewater data is a powerful tool for early outbreak detection.
By analyzing trends and patterns, authorities can take preventive actions and improve public health response.

🛠️ Tools & Technologies

Python

Pandas

NumPy

Matplotlib

Seaborn


📌 Future Enhancements

Use real-time or updated datasets

Build dashboards using Power BI / Tableau

Apply machine learning for prediction
Automate analysis pipelines
