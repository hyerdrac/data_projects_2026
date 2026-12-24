# Retail Store Sales Data Cleaning Challenge

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project revisits and strengthens data cleaning skills by systematically performing and explaining the data cleaning process step by step on a retail store sales dataset, highlighting common real-world data quality issues and practical solutions.

- **Goal:** Identify common data quality issues, clean and standardize key variables (such as item names and prices), and handle missing or inconsistent values using business logic rather than aggressive deletion—preserving analytical value while reducing unnecessary data loss.
- **Tech Stack:** `Python` · `pandas` · `numpy` · `Jupyter Notebook`

## Dataset

- **Source:** [Retail Store Sales: Dirty for Data Cleaning](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)
- **Description:** The Dirty Retail Store Sales dataset contains 12,575 rows of synthetic data representing sales transactions from a retail store. The dataset includes eight product categories with 25 items per category, each having static prices. It is designed to simulate real-world sales data, including intentional "dirtiness" such as missing or inconsistent values. This dataset is suitable for practicing data cleaning, exploratory data analysis (EDA), and feature engineering. (Based on the original dataset description)

> The raw dataset is not included in this repository.

## Workflow & Methodology

- Inspecting data types, missing values, and inconsistent entries across all columns
- Standardizing key variables such as item names and prices
- Recovering missing or inconsistent values using business logic and static price mappings
- Reducing unnecessary row deletion to preserve the dataset's analytical value

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/07-retail-store-sales-data-cleaning

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```