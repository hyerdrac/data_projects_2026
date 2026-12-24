# A/B Test Evaluation: Revenue & Conversion Analysis

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate--Advanced-orange?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project rigorously evaluates an A/B test designed to measure the impact of a new product variant on user revenue and conversion. By thoroughly checking statistical assumptions, identifying severe zero-inflation, and adapting the testing strategy to focus on conversion rates, it provides a clear, data-driven rollout recommendation.

- **Goal:** Determine whether the treatment variant statistically outperforms the control group—validating assumptions on continuous revenue data, addressing extreme zero-inflation, evaluating conversion rates categorically, and translating p-values into an actionable business decision.
- **Tech Stack:** `Python` · `pandas` · `numpy` · `scipy` · `Jupyter Notebook`

## Dataset

- **Source:** [A/B test data](https://www.kaggle.com/datasets/sergylog/ab-test-data/data)
- **Description:** The site launched an A/B test in order to increase income. The excel file contains raw data on the results of the experiment (user_id), sample type (variant_name) and income brought by the user (revenue).
The task is to analyze the results of the experiment and write your recommendations. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **Data Inspection:** Loaded user revenue data for the Control ($n = 4,984$) and Variant ($n = 5,016$) groups.
- **Assumption Checking:**
  - **Shapiro–Wilk test** for normality ($p = 0.0000$, non-normal).
  - **Levene's test** for homogeneity of variance ($p = 0.2037$, homogeneous).
- **Distribution & Zero-Inflation Diagnosis:** Identified extreme zero-inflation and severe right-skewness (25th, 50th, and 75th percentiles all equal to `0.0`), visualized via `seaborn` boxplots.
- **Strategic Reframing:** Recognized that standard non-parametric tests (e.g., Mann–Whitney U) would lose statistical power due to massive ties at zero, and reframed the problem from *average revenue per user* to *conversion rate*.
- **Feature Engineering & Testing:**
  - Created a binary feature `CONVERTED` (`1` if `REVENUE > 0`, else `0`).
  - Constructed a 2×2 contingency table and executed a **Chi-Square Test of Independence** ($p = 0.5406$).
- **Business Recommendation:** Concluded there is no statistically significant difference in conversion rates between groups—recommended **halting deployment** of the variant to save engineering resources for more impactful hypotheses.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/24-revenue-conversion-ab-test

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```