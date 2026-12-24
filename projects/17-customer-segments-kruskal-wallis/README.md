# Kruskal-Wallis Analysis on Customer Segments

![Box Plot](./outputs/boxplot.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project examines differences in post-purchase sales across various customer segments. By comparing multiple independent groups, it evaluates whether customer segmentation has a measurable impact on sales performance.

- **Goal:** Determine whether statistically significant differences exist in `Sales_After` values among `Customer_Segment` groups using non-parametric methods (**Kruskal–Wallis test** and **Dunn's post-hoc analysis**), since normality and homogeneity of variances are not satisfied.
- **Tech Stack:** `R` · `dplyr` · `ggplot2` · `ggpubr` · `rstatix` · `RStudio`

## Dataset

- **Source:** [Sales and Satisfaction](https://www.kaggle.com/datasets/matinmahmoudi/sales-and-satisfaction/data)
- **Description:** One dataset contains missing values (NaNs) and the other does not. These datasets contain information on sales and customer satisfaction before and after an intervention, as well as purchase data for control and treatment groups. The dataset is synthetic and was created for use in statistical analysis. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- Performed exploratory data analysis to inspect dataset structure and summary statistics.
- Converted categorical variables into factor format for proper statistical handling.
- Tested parametric assumptions:
  - Applied the **Shapiro–Wilk test** to assess normality.
  - Used **Levene's test** to evaluate homogeneity of variances.
- Determined that parametric assumptions were violated and selected a non-parametric approach.
- Applied the **Kruskal–Wallis test** to compare multiple independent customer segments.
- Conducted **Dunn's post-hoc test** to identify pairwise differences between segments.
- Visualized the results using boxplots annotated with significant p-values.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/17-customer-segments-kruskal-wallis

# 2. Open the R script or project file in RStudio
# Ensure required packages are installed:
# install.packages(c("dplyr", "ggplot2", "ggpubr", "rstatix"))
```