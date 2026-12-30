# Air-Temperature-Time-Series
Time series forecasting of monthly mean air temperature using Python. Covers data cleaning, exploratory analysis of trend and seasonality, stationarity testing, model building and evaluation in Jupyter Notebook to predict future temperatures from historical data.
Monthly Mean Air Temperature Forecasting
## 📌 Project Overview
This project analyzes historical temperature data and develops forecasting models to predict monthly mean surface air temperatures (°C). The dataset contains monthly temperature records from the Changi Climate Station, Singapore (Source: National Environment Agency, data.gov.sg), spanning from January 1982 to June 2020 (462 months).

## 🎯 Objectives
Analyze historical temperature trends, seasonality, and stationarity.
Build and compare statistical time-series models and machine learning models.
Forecast monthly mean air temperatures for upcoming months accurately.
## 📂 Dataset Summary
File: surface-air-temperature-monthly-mean.csv
Records: 462 monthly observations (2 columns: month, mean_temp)
Time Period: January 1982 – June 2020
Data Quality: No missing values or duplicate entries.
Dataset link :https://d3ilbtxij3aepc.cloudfront.net/projects/AI-Capstone-Projects/PRAICP-1003-AirTempTS.zip
Statistic	Mean Temp (°C)
Mean	27.67
Standard Deviation	0.81
Minimum	25.40
25th Percentile	27.10
Median (50%)	27.70
75th Percentile	28.30
Maximum	29.50
## 🔄 Methodology & Workflow
Data Loading & Cleaning: Parsed date columns, validated numeric temperature values, checked for duplicates, and handled continuity with time-based indexing.
Exploratory Data Analysis (EDA): Visualized historical monthly temperatures and 12-month rolling averages to observe long-term trends.
Time-Series Analysis: Performed seasonal decomposition, Augmented Dickey-Fuller (ADF) stationarity test, and ACF/PACF analysis.
Model Building:
Statistical Models: Holt-Winters Exponential Smoothing, SARIMAX
Machine Learning Models: Linear Regression, Random Forest Regressor, Gradient Boosting Regressor
Evaluation: Compared model performance using MAE (Mean Absolute Error) and RMSE (Root Mean Squared Error).
Forecasting: Generated future temperature predictions and saved the final trained model using joblib.
## 🛠️ Tools & Technologies
Language: Python 3
Libraries: Pandas, NumPy, Matplotlib, Statsmodels, Scikit-learn, Joblib
