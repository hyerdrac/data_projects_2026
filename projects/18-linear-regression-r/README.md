# Linear Regression Analysis (R)

![Scatter Plot](./outputs/scatterplot_lm.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project focuses on building and evaluating a simple linear regression model to examine the relationship between two numerical variables. By fitting a regression line to observed data, it quantifies how changes in an independent variable (`x`) affect a dependent variable (`y`).

- **Goal:** Model the linear relationship between `x` and `y`, estimate its strength and direction, and evaluate model performance on test data using standard error metrics.
- **Tech Stack:** `R` · `ggplot2` · `rstatix` · `RStudio`

## Dataset

- **Source:** [Linear Regression](https://www.kaggle.com/datasets/andonians/random-linear-regression/data)
- **Description:** The training dataset is a CSV file with 700 data pairs (x,y). The x-values are numbers between 0 and 100. The corresponding y-values have been generated using the Excel function NORMINV(RAND(), x, 3). Consequently, the best estimate for y should be x. The test dataset is a CSV file with 300 data pairs. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- Loaded and inspected the dataset using structural and summary statistics
- Performed exploratory data analysis (EDA) and visualized variable relationships with scatter plots
- Built a simple linear regression model using `lm()`
- Visualized the fitted regression line along with confidence intervals
- Evaluated model performance on the test set using:
  - **RMSE** (Root Mean Squared Error)
  - **MSE** (Mean Squared Error)
  - **MAE** (Mean Absolute Error)
  - **$R^2$** (Coefficient of Determination)
- Generated diagnostic plots to assess linear regression model assumptions

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/18-linear-regression-r

# 2. Open the R script or project file in RStudio
# Ensure required packages are installed:
# install.packages(c("ggplot2", "rstatix"))
```