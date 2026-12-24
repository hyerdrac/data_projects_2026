# Heart Failure Prediction Analysis

![Model Performance Analysis](./outputs/output_18_0.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate--Advanced-orange?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project builds and evaluates a machine learning classification model to predict heart failure risk from clinical data. By rigorously handling biologically impossible missing values without data leakage, engineering clinical interaction features, and calibrating the decision threshold, it aims to prioritize patient safety by minimizing false negative predictions.

- **Goal:** Model the relationship between clinical indicators and heart disease presence—imputing invalid values safely, capturing complex clinical interactions (`ChestPainType` × `ST_Slope`), shifting the decision boundary to maximize sensitivity, and evaluating diagnostic performance.
- **Tech Stack:** `Python` · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `seaborn` · `Jupyter Notebook`

## Dataset

- **Source:** [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction)
- **Description:** Cardiovascular diseases (CVDs) are the number 1 cause of death globally, taking an estimated 17.9 million lives each year, which accounts for 31% of all deaths worldwide. Four out of 5CVD deaths are due to heart attacks and strokes, and one-third of these deaths occur prematurely in people under 70 years of age. Heart failure is a common event caused by CVDs and this dataset contains 11 features that can be used to predict a possible heart disease. People with cardiovascular disease or who are at high cardiovascular risk (due to the presence of one or more risk factors such as hypertension, diabetes, hyperlipidaemia or already established disease) need early detection and management wherein a machine learning model can be of great help. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **EDA & Encoding:** Inspected dataset structure and summary statistics; encoded binary categorical variables (`0`/`1`) and applied One-Hot Encoding to multi-class variables.
- **Leak-Free Imputation:** Identified biologically impossible zeros in `RestingBP` and `Cholesterol`, replaced them with `NaN`, strictly applied `train_test_split` first to prevent data leakage, and imputed missing values using **`IterativeImputer` (MICE)**.
- **Feature Engineering:** Created clinical interaction features by multiplying one-hot encoded `ChestPainType` and `ST_Slope` columns.
- **Modeling & Threshold Optimization:** Trained a classification model, analyzed initial predictions, and shifted the **decision threshold to `0.35`** to minimize False Negatives.
- **Final Diagnostic Metrics (Threshold = `0.35`):**
  - **Recall / Sensitivity:** `0.96`
  - **Precision:** `0.83`
  - **Accuracy:** `0.87`
  - **F1 Score:** `0.89`
- **Visualization:** Generated diagnostic plots including Confusion Matrix, ROC Curve, Precision-Recall (PR) Curve, and Probability Distribution.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/23-heart-failure-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```