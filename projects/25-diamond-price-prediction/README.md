# Diamond Price Prediction

![Feature Importances](./outputs/output_11_1.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project builds and evaluates a machine learning regression model to predict diamond prices based on physical and gemological characteristics. By incorporating domain knowledge—such as understanding purity/clarity grading structures—and training a **Random Forest Regressor**, it delivers strong predictive performance while identifying the primary value drivers in the diamond market.

- **Goal:** Build a reliable predictive model for diamond valuation—encoding categorical gemological features safely, capturing non-linear interactions, evaluating performance ($R^2$, RMSE, MAE), and extracting feature importances to pinpoint dominant price drivers.
- **Tech Stack:** `Python` · `pandas` · `numpy` · `scikit-learn` · `seaborn` · `matplotlib` · `Jupyter Notebook`

## Dataset

- **Source:** [Diamonds Price](https://www.kaggle.com/datasets/nancyalaswad90/diamonds-prices)
- **Description:** This document explores a dataset containing prices and attributes for approximately 54,000 round-cut diamonds. There are 53,940 diamonds in the dataset with 10 features (carat, cut, color, clarity, depth, table, price, x, y, and z). Most variables are numeric in nature, but the variables cut, color, and clarity are ordered factor variables with the following levels. About the currency for the price column: it is Price ($) And About the columns x,y, and z they are diamond measurements as (( x: length in mm, y: width in mm,z: depth in mm )) . (Based on the original dataset description)

> The raw dataset can be accessed directly from Kaggle or loaded programmatically via Seaborn.

## Workflow & Methodology

- **EDA & Domain Inspection:** Loaded and inspected the diamonds dataset, analyzing distributions across numeric and categorical attributes. Investigated the `clarity` grading feature to evaluate the trade-offs between retaining granular sub-categories versus grouping them using gemological domain knowledge.
- **Encoding & Preprocessing:** Applied One-Hot Encoding (`pd.get_dummies`) on categorical features with `drop_first=True` to avoid multicollinearity.
- **Modeling:** Trained a **Random Forest Regressor** to capture complex, non-linear relationships between physical characteristics and price.
- **Evaluation Metrics (Test Set):**
  - **$R^2$:** `0.9782`
  - **RMSE:** `$578.23`
  - **MAE:** `$291.77`
- **Feature Importance Analysis:** Extracted and visualized top predictive features using `seaborn` and `matplotlib` barplots, confirming `volume` and `carat` weight as the dominant price determinants.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/25-diamond-price-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```