### Pharmaceutical Sales Analysis & Forecasting 

An analysis of historical pharmaceutical sales data aiming to identify trends and seasonality, with particular attention to the respiratory-drug category R03.

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Scikit-Learn](https://img.shields.io/badge/-Scikit_Learn-0D1117?style=flat-square&logo=scikitlearn)

----
#### Overview

Six years of recorded pharmaceutical sales data were analyzed in order to identify trends and seasonal patterns. With a primary focus on respiratory drugs (R03), daily and monthly sales were visualized and simple time-series forecasting models were created using lag features, with their performances evaluated against actual sales using MAE and RMSE.
<p align="left">
  <img src="images/monthly_r03_sales_actual_vs_forecasting_models.png" width="700">
</p>

---

#### Tools & Libraries

- Python
- pandas
- NumPy
- Matplotlib
- Scikit-Learn

**Data Source:** https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data

----
#### Project Objectives

1. Identify sales trends of R03 drug class.
2. Establish various time-features involving historical sales data.
3. With selected time-features, forecast R03 near-future sales using historical daily sales data.
4. Forecast R03 near-future sales using aggregated historical monthly sales data.
5. Examine how well a forecasting model, such as linear regression, performs compared with a naive baseline.

<p align="left">
  <img src="images/average_monthly_r03_sales.png" width="700">
</p>

#### Workflow

#### 1. Data Preparation
- Examine and prepare dataset including the parsing of dates
#### 2. Compare R03 sales to other drug classes
- Aggregate R03 sales by month and visualize in order to identify trends, if any
- Compare R03 sales with another drug class in order to identify uniqueness/patterns

#### 3. Create Time Features & split data as a Time-Series
- Create lag time-features for both daily and monthly-aggregated sales data
- Create a naive baseline and examine MAE and RMSE

#### 4. Create other Forecasting Models and compare their errors of predictions
- Train/test daily and monthly sales data with a linear model and random forest regressor
- Examine MAE and RMSE for each set of data and each model
- Create a table to compare MAE and RMSE values of the naive baseline with each model
- Plot actual sales data against predicted sales data derived from each model
- Conclude with a discussion as to whether monthly-aggregation improved forecasting
----

#### Key Findings
- R03 sales are increased during certain months (Oct, Dec, Jan), suggesting a potential seasonal pattern. 
- For daily sales prediction, the Linear Regression model achieved the best overall performance, with a MAE of 5.89 and RMSE of 8.23.
- Both Linear Regression and Random Forest tended to underestimate the variability in sales and performed poorly in capturing extreme sales spikes.
- For monthly sales prediction, Linear Regression again achieved the best overall performance, with a MAE of 62.14 and RMSE of 73.13.
- Monthly aggregation resulted in larger prediction errors across the models tested. Adding time-based features and using more complex models did not reduce prediction error, suggesting that greater model complexity did not necessarily improve performance.
<p align="left">
  <img src="images/linear_regression_model_residual_plot.png" width="700">
</p>

---
#### Repository Structure
```text
pharmaceutical-sales-analysis/
│
├── data/
│   └── salesdata_copy.csv
│
├── notebooks/
│   ├── 01_data_exploration_and_preparation.ipynb
│   ├── 02_daily_R03_forecasting.ipynb
│   └── 03_monthly_R03_forecasting.ipynb
│
├── images/
│   ├── average_monthly_r03_sales.png
│   ├── monthly_r03_sales_actual_vs_forecasting_models.png
│   └── linear_regression_model_residual_plot.png
│  
├── README.md
└── requirements.txt

```
---

#### Future Work

- Investigate additional time-based features to better capture seasonal patterns in sales, including grouping months into broader seasonal periods (e.g. winter months) to determine whether these patterns improve prediction accuracy
- Explore dedicated time-series forecasting methods, such as ARIMA and SARIMA, to determine whether they can better capture the seasonal patterns observed in the data

----------------------------------


### Author

This project was completed as part of my data analytics portfolio to develop practical skills in 
exploratory data analysis, Scikit-Learn model training, and scientific communication using Python.

-----
