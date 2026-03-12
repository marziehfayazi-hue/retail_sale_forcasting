# Retail Sales Forecasting using Time Series Analysis

This project applies time series analysis to forecast future retail sales based on historical sales data.

The goal is to understand trends and seasonal patterns in retail sales and build a forecasting model that can predict future demand.

---

# Dataset

The dataset used in this project contains historical weekly retail sales data.

Dataset source:  
https://www.kaggle.com/datasets/yasserh/walmart-dataset

Key columns used in this project:

- **Date** – Week of sales
- **Weekly_Sales** – Total weekly sales amount

Each row represents the sales for a specific week.

---

# Problem

Retail businesses need accurate sales forecasts to support:

- inventory planning
- supply chain management
- staffing decisions
- financial planning

Time series forecasting models allow businesses to analyze historical patterns and predict future sales trends.


---

# Methodology

The project follows a standard time series forecasting workflow.

## 1 Data Preparation

The dataset was cleaned and prepared by:

- converting the Date column to datetime format
- sorting the dataset by time
- aggregating weekly sales into a time series

---

## 2 Exploratory Analysis

The time series was visualized to identify:

- overall sales trends
- fluctuations in weekly sales
- potential seasonal patterns

Understanding the structure of the data helps guide model selection.

---

## 3 Time Series Decomposition

Seasonal decomposition was applied to separate the time series into:

- **Trend** – long-term direction of sales
- **Seasonality** – repeating patterns over time
- **Residual** – random noise

This step helps reveal underlying patterns in the sales data.

---

## 4 ARIMA Forecasting Model

An **ARIMA (AutoRegressive Integrated Moving Average)** model was used to forecast future sales.

The ARIMA model captures:

- autoregressive behavior in past values
- differencing to handle trends
- moving average components to model residual errors

The model was trained on historical sales data.

---

## 5 Forecasting Future Sales

The trained model was used to forecast sales for future time periods.

Predicted sales values were plotted alongside historical data to visualize expected trends.

---

## 6 Model Evaluation

The forecasting model was evaluated using standard regression metrics:

- **MAE (Mean Absolute Error)**
- **RMSE (Root Mean Squared Error)**

These metrics measure the difference between predicted sales and actual observed sales.

---

# Results

The ARIMA model was able to capture the general sales trend and produce reasonable forecasts for upcoming weeks.

Comparing predicted values to actual sales shows how closely the model follows real market behavior.

While simple ARIMA models provide a useful baseline forecast, more advanced models could further improve accuracy.



# Running the Project

Install dependencies:

---

# Methodology

The project follows a standard time series forecasting workflow.

## 1 Data Preparation

The dataset was cleaned and prepared by:

- converting the Date column to datetime format
- sorting the dataset by time
- aggregating weekly sales into a time series

---

## 2 Exploratory Analysis

The time series was visualized to identify:

- overall sales trends
- fluctuations in weekly sales
- potential seasonal patterns

Understanding the structure of the data helps guide model selection.

---

## 3 Time Series Decomposition

Seasonal decomposition was applied to separate the time series into:

- **Trend** – long-term direction of sales
- **Seasonality** – repeating patterns over time
- **Residual** – random noise

This step helps reveal underlying patterns in the sales data.

---

## 4 ARIMA Forecasting Model

An **ARIMA (AutoRegressive Integrated Moving Average)** model was used to forecast future sales.

The ARIMA model captures:

- autoregressive behavior in past values
- differencing to handle trends
- moving average components to model residual errors

The model was trained on historical sales data.

---

## 5 Forecasting Future Sales

The trained model was used to forecast sales for future time periods.

Predicted sales values were plotted alongside historical data to visualize expected trends.

---

## 6 Model Evaluation

The forecasting model was evaluated using standard regression metrics:

- **MAE (Mean Absolute Error)**
- **RMSE (Root Mean Squared Error)**

These metrics measure the difference between predicted sales and actual observed sales.

---

# Results

The ARIMA model was able to capture the general sales trend and produce reasonable forecasts for upcoming weeks.

Comparing predicted values to actual sales shows how closely the model follows real market behavior.

While simple ARIMA models provide a useful baseline forecast, more advanced models could further improve accuracy.

---

# Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Statsmodels

Scikit-learn

---

# Running the Project

Install dependencies:
Run the notebook: notebooks/sales_forecasting.ipynb
