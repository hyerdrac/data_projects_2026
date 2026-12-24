# Café Sales Data Cleaning Challenge

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. Data cleaning and preparation are critical parts of any data science project, as real-world datasets are often messy and incomplete. This project walks through the data cleaning process step by step on a synthetic café sales dataset.

- **Goal:** Identify common data quality issues, clean and standardize key variables (item names, prices, and locations), and handle missing or inconsistent values using business logic rather than aggressive deletion—preserving analytical value while reducing unnecessary data loss.
- **Tech Stack:** `Python` · `pandas` · `numpy` · `Jupyter Notebook`

## Dataset

- **Source:** [Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training/data)
- **Description:** The Dirty Cafe Sales dataset contains 10,000 rows of synthetic data representing sales transactions in a cafe. This dataset is intentionally "dirty," with missing values, inconsistent data, and errors introduced to provide a realistic scenario for data cleaning and exploratory data analysis (EDA). It can be used to practice cleaning techniques, data wrangling, and feature engineering. (Based on the original dataset description)

> The raw dataset is not included in this repository.

## Workflow & Methodology

- Inspecting data types, missing values, and inconsistent entries across all columns
- Standardizing categorical variables (item names, payment methods, and locations)
- Recovering missing or corrupted numeric fields using business logic and cross-column relationships
- Reducing unnecessary row deletion to preserve the dataset's analytical value

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/06-cafe-sales-data-cleaning

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```