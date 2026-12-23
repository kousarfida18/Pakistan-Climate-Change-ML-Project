# Pakistan Climate Change Analysis and Prediction Using Machine Learning (1960–2025)

## 1. Project Overview
This project analyzes historical climate change patterns in Pakistan and uses Machine Learning techniques to predict future temperature and rainfall trends.

The study focuses on four provinces:
- Balochistan
- Sindh
- Khyber Pakhtunkhwa (KPK)
- Punjab

Historical ERA5 climate data from 1960 to 2025 is used for analysis and prediction.

## 2. Project Objectives
- Analyze long-term temperature and rainfall trends.
- Explore seasonal climate patterns across four provinces.
- Apply Machine Learning models for climate prediction.
- Compare model performance using evaluation metrics.
- Generate future climate forecasts for 2026–2030.

## 3. Dataset Description
- Data Source: ERA5 Reanalysis Dataset
- Time Period: 1960–2025
- Frequency: Monthly
- Study Areas: Four provinces of Pakistan
- Main Variables: Temperature and Rainfall
- Province-wise Dataset: 3,168 records
- Machine Learning Dataset: 3,120 records after feature engineering.

## 4. Methodology
The project follows these major steps:

1. Data acquisition and extraction.
2. Data preprocessing and cleaning.
3. Province-wise climate data preparation.
4. Exploratory Data Analysis (EDA).
5. Feature engineering using lag variables.
6. Chronological train-test splitting.
7. Model training and evaluation.
8. Future climate forecasting.

## 5. Machine Learning Models
The following models and forecasting approaches were used:

- Random Forest Regressor
- XGBoost Regressor
- SARIMA
- Seasonal Naive Baseline
- Climatology Baseline

## 6. Model Evaluation
Models were evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R-squared (R²)

XGBoost achieved the best temperature performance among the two main Machine Learning models, while Random Forest performed slightly better for rainfall. The climatology baseline performed better than both ML models for overall rainfall prediction.

## 7. Future Forecasting
The project generates monthly temperature and rainfall forecasts for four provinces from 2026 to 2030.

Total forecast records: 240.

## 8. Repository Contents
- `main.ipynb` — Complete project workflow and implementation.
- Graph files — Climate trends and analysis visualizations.
- `README.md` — Project documentation.

## 9. Tools and Libraries
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Statsmodels

## 10. Conclusion
This project provides a data-driven analysis of historical climate patterns in four provinces of Pakistan and explores future temperature and rainfall trends using Machine Learning and time-series forecasting techniques.

## Dataset Source and Access
This project uses the ERA5 Monthly Averaged Data on Single Levels provided by the Copernicus Climate Change Service (C3S).

- **Dataset:** ERA5 Monthly Averaged Data on Single Levels
- **Study Period:** 1960–2025
- **Temporal Resolution:** Monthly
- **Geographical Coverage:** Pakistan (four selected provinces)

**Official Dataset Link:**

https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels-monthly-means

The original dataset is not included in this repository. Users can access and download the required data from the official Copernicus Climate Data Store.
