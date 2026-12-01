\# EnergiX AI – Explainable Energy Consumption Forecasting



\### Explainable Machine Learning for Peak Energy Consumption Forecasting and Energy Efficiency Analysis



\## Project Overview

EnergiX AI is a machine learning-based research project focused on building electricity consumption forecasting, peak-demand analysis, and energy efficiency assessment using historical electricity consumption and meteorological data.



The project combines time-series analysis, weather observations, exploratory data analysis, and machine learning to understand electricity demand patterns and evaluate predictive performance.



\## Research Objectives

\- Analyse building electricity consumption patterns.

\- Identify hourly, daily, monthly, and peak-demand behaviour.

\- Explore relationships between weather conditions and electricity consumption.

\- Develop and compare machine learning models.

\- Evaluate one-hour-ahead electricity power forecasting.

\- Examine model feature importance to support interpretability.



\## Datasets

| Dataset | Description | Resolution |

|---|---|---|

| multi\_purpose\_building.csv | Building electricity consumption | 1 minute |

| meteo.csv | Meteorological observations | 5 minutes |

| variable\_dictionary (1).xlsx | Dataset variable descriptions | Reference |



The electricity dataset contains 525,600 observations, while the weather dataset contains 105,120 observations, covering 2025.



\## Methodology

1\. Data loading and preprocessing

2\. Timestamp processing and temporal alignment

3\. Hourly data aggregation and integration

4\. Exploratory Data Analysis

5\. Feature engineering

6\. Chronological training and testing split

7\. Machine learning model development

8\. Model evaluation and feature importance analysis



\## Machine Learning Models

\- Linear Regression

\- Ridge Regression

\- Decision Tree

\- Random Forest

\- Extra Trees

\- XGBoost



\## Model Performance



| Model | MAE (kW) | RMSE (kW) | R² |

|---|---:|---:|---:|

| XGBoost | 0.5943 | 1.0414 | 0.6654 |

| Extra Trees | 0.606 | 1.059 | 0.654 |

| Random Forest | 0.671 | 1.100 | 0.627 |

| Ridge Regression | 0.751 | 1.301 | 0.478 |

| Linear Regression | 0.751 | 1.302 | 0.477 |

| Decision Tree | 0.916 | 1.528 | 0.280 |



\*\*Best-performing model:\*\* XGBoost



\## Visualisations



The `figures/` directory contains 15 exported notebook visualisations covering:



\- Hourly electricity power consumption

\- Average electricity consumption by hour

\- Monthly average electricity consumption

\- Electricity consumption distribution

\- Monthly electricity consumption

\- Hourly consumption pattern

\- Daily average electricity demand

\- Top 10 peak electricity demand periods

\- Temperature and electricity demand relationship

\- Temperature and electricity demand correlation

\- Actual vs predicted one-hour-ahead power

\- XGBoost prediction error analysis

\- XGBoost feature importance

\- Comparative performance of six ML models

\- Training time comparison of six ML models



\## Explainability

Feature importance analysis is used to examine the contribution of model input features to predictions. This supports interpretation of the forecasting model.



\## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, Jupyter Notebook, Machine Learning.



\## Project Structure



```text

EnergiX-AI/

├── figures/

├── python file.ipynb

├── multi\_purpose\_building.csv

├── meteo.csv

├── variable\_dictionary (1).xlsx

└── README.md

```



\## Research Outcome

XGBoost achieved the best predictive performance among the six evaluated models, with an MAE of 0.5943 kW, RMSE of 1.0414 kW, and R² of 0.6654.



The analysis provides insights into building electricity demand patterns, peak consumption periods, and the role of weather-related features in forecasting.

## Project Visualisations

The following figures present the exploratory analysis, peak-demand patterns, forecasting performance, and model evaluation results.

### 1. Electricity Consumption Analysis

![Hourly Electricity Power Consumption](figures/figure_01.png)

![Average Electricity Consumption by Hour](figures/figure_02.png)

![Monthly Average Electricity Consumption](figures/figure_03.png)

![Distribution of Electricity Consumption](figures/figure_04.png)

![Monthly Electricity Consumption](figures/figure_05.png)

![Hourly Electricity Consumption Pattern](figures/figure_06.png)

![Daily Average Electricity Demand Pattern](figures/figure_07.png)

### 2. Peak Demand and Weather Analysis

![Top 10 Peak Electricity Demand Periods](figures/figure_08.png)

![Temperature and Electricity Demand Relationship](figures/figure_09.png)

![Temperature and Electricity Demand Correlation](figures/figure_10.png)

### 3. Machine Learning Model Evaluation

![Actual vs Predicted One-Hour-Ahead Power](figures/figure_11.png)

![XGBoost Prediction Error Analysis](figures/figure_12.png)

![XGBoost Feature Importance](figures/figure_13.png)

![Comparative Performance of Six Machine Learning Models](figures/figure_14.png)

![Training Time Comparison of Six Machine Learning Models](figures/figure_15.png)



\## Author

\*\*Sharmeen Fatima\*\*



MBA – Artificial Intelligence \& Data Science



