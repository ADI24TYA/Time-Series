# 🛋️ Time Series Forecasting: Sales of Furniture

This project demonstrates time series forecasting using SARIMA on furniture sales data. The goal is to predict future sales trends based on historical patterns.

## 📌 Project Structure

- `Time Series Modelling - Sales_of_Furniture.ipynb` – Main notebook for data processing, visualization, and SARIMA modeling.

## 📊 Problem Statement

Forecast monthly sales of furniture using time series modeling techniques. Identify trends, seasonality, and make data-driven business decisions for future inventory or budgeting.

## 📁 Dataset

The dataset appears to be from a superstore with different product categories. The data set contains information about products, sales, profits, and so on that you can use to identify key areas for improvement within the furniture company.


## 📑 Folder Structure
```
Furniture Sales Time Series/
├── data/
│   └── Super_Store.csv
├── Notebook/
│   └── Sales_of_Furniture (Time-Series Forecast).ipynb
└── README.md
│
└── Problem Statement.docx


## 🔍 Exploratory Data Analysis

- Removed unrelated product categories.
- Grouped by `Order Date` and aggregated by `Sales`.
- Visualized trends, seasonality using:
  - Line plots
  - Rolling statistics
  - Seasonal Decomposition (trend, seasonal, residual)

## 🧠 Model Used

### SARIMA (Seasonal AutoRegressive Integrated Moving Average)

SARIMA Model Components:
- **AR (p)**: Autoregressive part
- **I (d)**: Differencing for stationarity
- **MA (q)**: Moving average
- **Seasonality (P, D, Q, S)**

Model is evaluated using:
- **Root Mean Square Error (RMSE)**
- **Train-Test Split Visualization**

## 📈 Forecasting

- Forecasted future furniture sales values.
- Plotted actual vs predicted sales for model performance assessment.

## 🧰 Libraries Used

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `statsmodels`
- `warnings` 

## 💡 Key Takeaways

- Time series decomposition revealed clear trends and seasonality in furniture sales.
- SARIMA proved to be a suitable model for capturing seasonal patterns in the data.
- Forecasting can support demand planning and stock optimization in retail.