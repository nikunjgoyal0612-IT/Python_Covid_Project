# COVID-19 Data Analysis Using Python

## Project Overview

This project analyzes the global impact of the COVID-19 pandemic
using Python and real-world datasets.

The analysis focuses on confirmed cases, deaths, and recoveries
across different countries and regions from January 22, 2020,
to May 29, 2021.

The objective is to understand COVID-19 trends through data
cleaning, exploratory data analysis, transformation, merging,
and data visualization.

This project was completed as part of my Data Analytics
Bootcamp at Coding Ninjas.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- Microsoft Excel
- GitHub

## Dataset Description

The project uses an Excel workbook containing three datasets:

1. Confirmed Cases Dataset
   - 276 geographical records
   - 498 columns

2. Deaths Dataset
   - 276 geographical records
   - 498 columns

3. Recovered Cases Dataset
   - 261 geographical records
   - 498 columns

Each dataset contains:

- Province/State
- Country/Region
- Latitude
- Longitude
- Daily cumulative COVID-19 counts

Time Period: January 22, 2020, to May 29, 2021.

## Project Objectives

1. Load and explore COVID-19 datasets using Pandas.
2. Handle missing values and inconsistent date formats.
3. Clean and prepare datasets for analysis.
4. Analyze confirmed cases, deaths, and recovery trends.
5. Identify countries with significant COVID-19 outbreaks.
6. Transform datasets from wide to long format.
7. Merge confirmed, deaths, and recovered datasets.
8. Visualize COVID-19 trends using Matplotlib.

## Project Workflow

Data Loading
    |
Data Cleaning
    |
Date Standardization
    |
Data Transformation
    |
Data Merging
    |
Exploratory Data Analysis
    |
Data Visualization
    |
Insights and Conclusions

## Data Cleaning

The following preprocessing steps were performed:

- Replaced missing province names with "All Provinces".
- Handled missing latitude and longitude values.
- Standardized inconsistent date column formats.
- Converted case-count columns to numeric types.
- Applied forward filling to missing time-series values.
- Handled remaining missing values.
- Verified data quality after cleaning.

## Exploratory Data Analysis

The analysis covers:

### 1. Confirmed Cases Analysis
- Confirmed COVID-19 cases across countries.
- Comparison of countries with the highest cases.
- COVID-19 trends in China.

### 2. Daily Cases Analysis
- Peak daily confirmed cases in Germany, France, and Italy.
- Identification of the highest single-day increase.

### 3. Recovery Analysis
- Recovery rate comparison between Canada and Australia.
- Monthly recovery trends in the United States.

### 4. Deaths Analysis
- Canadian provincial death-rate comparisons.
- Countries with the highest average daily deaths.
- Cumulative COVID-19 deaths in the United States.

### 5. Data Transformation
- Converted wide-format datasets into long-format data.
- Aggregated records at the country level.
- Prepared datasets for analysis and visualization.

### 6. Data Merging
- Merged confirmed cases, deaths, and recoveries.
- Used Country/Region and Date as merging keys.
- Analyzed monthly COVID-19 progression.

## Key Findings

1. The United States recorded the highest cumulative
   confirmed cases in the dataset.

2. France experienced the highest single-day increase
   in confirmed cases among Germany, France, and Italy.

3. Canada had a higher reported recovery ratio than
   Australia on December 31, 2020.

4. Quebec had the highest reported death-to-confirmed
   ratio among Canadian provincial entries.

5. The United States recorded the highest average daily
   increase in reported deaths during the dataset period.

6. COVID-19 trends varied significantly across regions,
   highlighting differences in reported cases,
   recoveries, and mortality.

## Data Limitations

- The dataset ends on May 29, 2021.
- Reported figures may include retrospective corrections.
- Recovery reporting is incomplete for certain countries.
- US recovery values become unreliable after
  December 13, 2020.
- Reported death-to-confirmed ratios do not represent
  infection fatality rates.

## Project Conclusion

This project demonstrates practical data analytics skills
using Python.

It covers data loading, data cleaning, exploratory data
analysis, time-series analysis, data transformation,
data merging, and visualization.

The project provides insights into the progression
of COVID-19 across countries and highlights the importance
of data quality when analyzing public-health datasets.

## How to Run the Project

1. Download the project files from this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Upload the Excel dataset.
4. Update the dataset file path if necessary.
5. Run the notebook cells sequentially.
6. Review the outputs, visualizations, and observations.

## Author

Nikunj Goyal

Data Analytics Student | Coding Ninjas

Skills: Python, SQL, Excel, Pandas, NumPy,
Matplotlib, Power BI
