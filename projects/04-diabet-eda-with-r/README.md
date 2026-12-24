# Exploratory Data Analysis (EDA) with R

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project focuses on performing **exploratory data analysis (EDA)** using **R** and **ggplot2**. It aims to uncover the structure of the dataset, inspect relationships between numerical variables, and communicate distributions clearly through visualizations.

- **Goal:** Inspect basic descriptive statistics, visualize relationships between numerical variables, and analyze variable distributions using histograms.
- **Tech Stack:** `R` · `ggplot2` · `Base R` · `RStudio`

## Dataset

- **Source:** [Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
- **Description:** This dataset is originally from the National Institute of Diabetes and Digestive and Kidney Diseases. The objective of the dataset is to diagnostically predict whether or not a patient has diabetes, based on certain diagnostic measurements included in the dataset. Several constraints were placed on the selection of these instances from a larger database. In particular, all patients here are females at least 21 years old of Pima Indian heritage. (Based on the original dataset description)

> The raw dataset is not included in this repository.

## Workflow & Methodology

- Loaded the dataset into R
- Performed initial data inspection using `head()`, `str()`, and `summary()`
- Created scatter plots to analyze relationships between numerical variables
- Added linear regression trend lines using `geom_smooth(method = "lm")`
- Visualized variable distributions using histograms and a correlation heatmap

## Visualizations & Outputs

### Correlation Heatmap

![Correlation Heatmap](./outputs/corr_heatmap.png)

Shows the correlation structure among numerical variables in the dataset, helping identify strong positive or negative relationships and potential multicollinearity.

### Scatter Plots

![Age vs Pregnancies](./outputs/corr_age_pregnancies.png)
![Insulin vs Skin Thickness](./outputs/corr_insulin_skinthickness.png)
![BMI vs Skin Thickness](./outputs/corr_bmi_skinthickness.png)
![Additional Relationship Plot](./outputs/Rplot.png)

Visualizes pairwise relationships between numerical variables, with linear regression lines added to highlight overall trends.

### Histograms

![Age Distribution](./outputs/hist_age.png)
![Blood Pressure Distribution](./outputs/hist_bloodpressure.png)
![BMI Distribution](./outputs/hist_bmi.png)

Illustrates the distribution of key variables, providing insight into spread, central tendency, and possible skewness.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/04-diabet-eda-with-r

# 2. Open the R script or project file in RStudio
# Ensure the required package is installed:
# install.packages("ggplot2")
```