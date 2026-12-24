# Gym Members Exercise Tracking Classification

![Confusion Matrix](./outputs/conf_matrix.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project predicts gym members' exercise experience levels using a **Random Forest Classification Model** in R. It combines data preprocessing, multiclass classification modeling, and performance evaluation to understand how demographic, physiological, and workout-related variables contribute to fitness experience prediction.

- **Goal:** Build and evaluate a multiclass classification model predicting whether a gym member is a Beginner, Intermediate, or Expert—assessing performance through confusion matrices and ROC/AUC analysis.
- **Tech Stack:** `R` · `dplyr` · `randomForest` · `caret` · `pROC` · `ggplot2` · `RStudio`

## Dataset

- **Source:** [Gym Members Exercise Dataset](https://www.kaggle.com/datasets/valakhorasani/gym-members-exercise-dataset)
- **Description:** This dataset provides a detailed overview of gym members' exercise routines, physical attributes, and fitness metrics. It contains 973 samples of gym data, including key performance indicators such as heart rate, calories burned, and workout duration. Each entry also includes demographic data and experience levels, allowing for comprehensive analysis of fitness patterns, athlete progression, and health trends. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **Data Preprocessing:**
  - Selected relevant workout and physiological variables for classification analysis.
  - Converted categorical variables (`Gender`, `Workout_Type`) into `factors`.
  - Transformed `Experience_Level` into labeled categories (`"Beginner"`, `"Intermediate"`, `"Expert"`).
  - Normalized the `Fat_Percentage` variable for consistency.
- **Machine Learning Model:**
  - Split the dataset into training and testing sets using stratified sampling with `createDataPartition()`.
  - Built a Random Forest classification model using `randomForest()`.
  - Generated predictions on unseen test data.
- **Model Evaluation & Visualization:**
  - Created a confusion matrix with `confusionMatrix()` and visualized it as a custom-gradient heatmap in `ggplot2`.
  - Calculated probability predictions and evaluated discrimination performance using **ROC curves** and **AUC**.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/20-gym-members-classification

# 2. Open the R script or project file in RStudio
# Ensure required packages are installed:
# install.packages(c("dplyr", "randomForest", "caret", "pROC", "ggplot2"))
```