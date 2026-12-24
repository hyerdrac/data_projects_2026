# Ordinary Least Squares (OLS) – Manual Implementation

![Project Banner](./outputs/output_28_0.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project implements **Ordinary Least Squares (OLS) simple linear regression from scratch**, without relying on high-level regression libraries. All core components are computed step by step to emphasize regression mechanics, residual diagnostics, and statistical inference rather than predictive optimization.

- **Goal:** Manually compute OLS coefficients ($\beta_0, \beta_1$), generate predictions, inspect residual assumptions, and evaluate model significance using ANOVA, $R^2$, Adjusted $R^2$, and the F-test.
- **Tech Stack:** `Python` · `numpy` · `pandas` · `matplotlib` · `seaborn` · `Jupyter Notebook`

> No built-in regression libraries (e.g. `statsmodels`, `sklearn`) were used for model estimation.

## Dataset

- **Source:** [Salary Data - Dataset for Linear Regression](https://www.kaggle.com/datasets/shubham47/salary-data-dataset-for-linear-regression)
- **Description:** Simply use for linear regression (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- Manual implementation of **Ordinary Least Squares (OLS)** for simple linear regression
- Estimation of regression coefficients $\beta_0$ and $\beta_1$ without built-in regression libraries
- Generation of fitted values, residuals, and standardized residuals
- Residual diagnostics using scatter plots (standardized residuals vs. fitted values)
- Construction of the **ANOVA table** (SSR, SSE, SST)
- Evaluation of model fit using **$R^2$** and **Adjusted $R^2$**
- Assessment of overall model significance using the **F-test**

## Key Takeaways

- OLS regression can be implemented from first principles without relying on ready-made libraries
- Residual analysis is essential for validating linear regression assumptions
- The ANOVA framework provides a clear decomposition of explained and unexplained variation
- $R^2$ alone is not sufficient; Adjusted $R^2$ and the F-test give a more reliable assessment of model significance
- Understanding the underlying mathematics improves interpretability and trust in regression results

> **Note:** This project is intended as a **foundational statistical learning exercise**. The focus is on understanding the mechanics, assumptions, and interpretation of OLS regression rather than on model optimization or predictive performance.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/03-ordinary-least-square

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```