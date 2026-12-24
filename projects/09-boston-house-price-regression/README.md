# Boston House Price Regression Analysis

![Residual Analysis Output](./outputs/output_9_0.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate--Advanced-orange?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project investigates the key determinants of housing prices using the **Boston Housing Dataset**. Going beyond simple correlation, it applies **Multiple Linear Regression (OLS)** techniques to quantify how socio-economic and environmental factors influence property values.

- **Goal:** Identify significant predictors via **VIF (Variance Inflation Factor)** analysis, validate OLS assumptions using residual diagnostics (**Breusch–Pagan**, **Durbin–Watson**, and **Q-Q plots**), and address heteroscedasticity by transitioning to a **Log-Linear model**.
- **Tech Stack:** `Python` · `pandas` · `statsmodels` · `matplotlib` · `seaborn`

## Dataset

- **Source:** [Boston House Prices-Advanced Regression Techniques](https://www.kaggle.com/datasets/fedesoriano/the-boston-houseprice-data)
- **Description:**  The Boston house-price data of Harrison, D. and Rubinfeld, D.L. 'Hedonic prices and the demand for clean air', J. Environ. Economics & Management, vol.5, 81-102, 1978. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **Exploratory Data Analysis (EDA):** Analyzed the distribution of housing prices and relationships between socio-economic variables.
- **Initial Model Construction:** Trained an initial Multiple Linear Regression (OLS) model using the complete set of 13 independent variables.
- **Multicollinearity Diagnostic:** Calculated Variance Inflation Factors (VIF) to identify and remove highly correlated variables such as `TAX`.
- **Statistical Refinement:** Improved model parsimony by removing statistically insignificant variables ($p > 0.05$) such as `AGE` and `INDUS`.
- **Residual Analysis & Diagnostics:** Conducted comprehensive error analysis using **Breusch–Pagan** (heteroscedasticity) and **Durbin–Watson** (autocorrelation).
- **Log-Linear Transformation:** Re-trained the model using a log-transformed dependent variable ($\log(MEDV)$) to address non-linearity and stabilize error variance.
- **Model Optimization:** Re-evaluated the model after removing the `ZN` variable to ensure all remaining predictors were highly significant ($p < 0.01$).
- **Performance Comparison:** Compared model fit using **Log-Likelihood**, **AIC/BIC**, and residual plots across iterations.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/09-boston-house-price-regression

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```