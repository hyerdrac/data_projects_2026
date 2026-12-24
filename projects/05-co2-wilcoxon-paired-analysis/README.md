# Paired Analysis of CO₂ Emissions Using Wilcoxon Signed-Rank Test

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project analyzes the effect of **engine cylinder count** on **CO₂ emissions** using the **Wilcoxon Signed-Rank Test**, a non-parametric method suitable for paired data. Vehicles with the same **make, model, and vehicle class** were matched and split into 4-cylinder vs. 6-cylinder groups, supported by paired data visualizations.

- **Goal:** Construct paired observations for identical vehicle models, compare CO₂ emissions between 4-cylinder and 6-cylinder engines, and test whether 6-cylinder vehicles emit significantly more CO₂.
- **Tech Stack:** `Python` · `pandas` · `numpy` · `scipy` · `matplotlib` · `Jupyter Notebook`

## Dataset

- **Source:** [CO2 Emission by Vehicles](https://www.kaggle.com/datasets/debajyotipodder/co2-emission-by-vehicles/data)
- **Description:** This dataset captures the details of how CO2 emissions by a vehicle can vary with the different features. The dataset has been taken from Canada Government official open data website. This is a compiled version. This contains data over a period of 7 years. There are total 7385 rows and 12 columns. There are few abbreviations that has been used to describe the features. I am listing them out here. The same can be found in the Data Description sheet.

> The raw dataset is not included in this repository.

## Workflow & Methodology

### Data Preparation
- Vehicles were filtered to ensure identical make, model, and vehicle class
- Data were split into two paired groups:
  - `CO2_group4` (4-cylinder vehicles)
  - `CO2_group6` (6-cylinder vehicles)
- Missing values were handled by replacing them with the column mean

### Hypothesis Testing
The paired difference in CO₂ emissions is defined as:

$$
D = CO_{2}^{(6)} - CO_{2}^{(4)}
$$

- **Two-Sided Wilcoxon Signed-Rank Test:**
  - **Null Hypothesis ($H_0$):** $\tilde{D} = 0$
  - **Alternative Hypothesis ($H_1$):** $\tilde{D} \neq 0$
- **One-Sided Wilcoxon Signed-Rank Test:**
  - **Null Hypothesis ($H_0$):** $\tilde{D} \leq 0$
  - **Alternative Hypothesis ($H_1$):** $\tilde{D} > 0$

## Statistical Results & Visualizations

### One-Sided Wilcoxon Signed-Rank Test
- **Test statistic ($W$):** `45.0`
- **p-value:** `0.001953`

Since the p-value is less than the significance level of 0.05, the null hypothesis is rejected. This provides strong statistical evidence that **6-cylinder vehicles emit more CO₂ than 4-cylinder vehicles**.

### Visual Insights
- **Paired Line Plot:** Each line represents a matched vehicle model; all pairs show higher CO₂ emissions for 6-cylinder engines, explaining the strong Wilcoxon test result.
- **Boxplot:** The median CO₂ emission for 6-cylinder vehicles is higher, and the entire distribution is shifted upward relative to 4-cylinder vehicles—indicating a systematic effect rather than one driven by outliers.

## Key Takeaways

- Increasing the number of cylinders from 4 to 6 is associated with a statistically significant increase in CO₂ emissions.
- The paired design ensures that the observed effect is attributable to engine configuration rather than differences in vehicle make, model, or class.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/05-co2-wilcoxon-paired-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```