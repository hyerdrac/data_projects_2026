# Telco Customer Churn Prediction – ML Modeling

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. Building on [02-churn-analysis-data-drift](../02-churn-analysis-data-drift/)—where customer churn was explored alongside data drift—this project focuses directly on training, comparing, and refining machine learning models for customer churn prediction.

- **Goal:** Explore and clean the data, build churn prediction models, and evaluate how feature engineering and feature selection affect model performance.
- **Tech Stack:** `Python` · `pandas` · `scikit-learn`

## Dataset

- **Source:** [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn/data)
- **Description:**  "Predict behavior to retain customers. You can analyze all relevant customer data and develop focused customer retention programs." [IBM Sample Data Sets] (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- Conducted Exploratory Data Analysis (EDA) and data preparation
- Trained and evaluated baseline churn prediction models using **Logistic Regression** and **Random Forest**
- Performed **feature selection** by removing selected variables
- Re-trained and compared Logistic Regression and Random Forest models using the reduced feature set
- Analyzed and compared model performance across different feature configurations

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/08-telco-churn-ml-modeling

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```