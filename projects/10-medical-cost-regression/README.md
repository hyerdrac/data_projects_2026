# Medical Cost Regression Analysis

![Regression Analysis Output](./outputs/model_v2.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project predicts annual medical insurance costs (`charges`) using demographic and health-related attributes. Because insurance expenditures often exhibit non-linear relationships and right-skewed distributions, the workflow moves beyond a basic linear model to incorporate **log-transformation**, **feature engineering**, and **model refinement**.

- **Goal:** Build a robust regression model to estimate healthcare expenditures and maximize explanatory power ($R^2$) by capturing significant predictors and key interactions such as BMI and smoking status.
- **Tech Stack:** `R` · `caret` · `ggplot2`

## Dataset

- **Source:** [Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Description:**  Machine Learning with R by Brett Lantz is a book that provides an introduction to machine learning using R. As far as I can tell, Packt Publishing does not make its datasets available online unless you buy the book and create a user account which can be a problem if you are checking the book out from the library or borrowing the book from a friend. All of these datasets are in the public domain but simply needed some cleaning up and recoding to match the format in the book. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **Initial Modeling & Visualization:**
  - Applied a **Log-Transformation** to the `charges` column to normalize its right-skewed distribution.
  - Split the data into training (80%) and testing (20%) sets using **stratified sampling** to maintain a consistent target distribution.
  - Trained a baseline **OLS (Ordinary Least Squares)** model and visualized initial *Actual vs. Predicted* results to diagnose errors.
- **Feature Engineering & Model Refinement:**
  - Introduced **interaction terms** (`bmi * smoker`) and **polynomial features** ($Age^2$) to capture the accelerating nature of medical costs.
  - Trained an optimized second model using the enhanced feature set.
- **Final Evaluation:**
  - Visualized the refined model's performance, reducing systematic bias in high-cost predictions.
  - Improved explanatory power from an initial **$R^2 = 0.77$** to a final **$R^2 = 0.79$**.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/10-medical-cost-regression

# 2. Open the R script or project file in RStudio
# Ensure required packages are installed:
# install.packages(c("caret", "ggplot2"))
```