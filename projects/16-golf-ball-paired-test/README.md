# Paired Hypothesis Testing – Golf Ball Coating Analysis

![Box Plot](./outputs/boxplot.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate-yellow?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project is a comparative statistical analysis evaluating the impact of surface coatings on the aerodynamic performance and driving distance of golf balls. By comparing uncoated control groups with coated experimental units under consistent mechanical force, it examines how surface modifications affect travel distance.

- **Goal:** Determine whether applying a cut-resistant surface coating produces a statistically significant difference in golf ball driving distance using paired hypothesis testing (**Paired T-Test / Wilcoxon Signed-Rank Test**).
- **Tech Stack:** `R` · `tidyverse` · `rstatix` · `ggpubr` · `RStudio`

## Dataset

- **Source:** [Golf ball testing data set from Par Inc](https://www.kaggle.com/datasets/ipravin/golf-ball-testing-data-set-from-par-inc/data)
- **Description:** Par Inc., is a major manufacturer of golf equipment. Management believes that Par’s market share could be increased with the introduction of a cut-resistant, longer-lasting golf ball. Therefore, the research group at Par has been investigating a new golf ball coating designed to resist cuts and provide a more durable ball. The tests with the coating have been promising. One of the researchers voiced concern about the effect of the new coating on driving distances. Par would like the new cut-resistant ball to offer driving distances comparable to those of the current-model golf ball. To compare the driving distances for the two balls, 40 balls of both the new and current models were subjected to distance tests. The testing was performed with a mechanical hitting machine so that any difference between the mean distances for the two models could be attributed to a difference in the design. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- Formulated null and alternative hypotheses to evaluate the impact of surface coating on golf ball travel distance.
- Conducted assumption checks, including the **Shapiro–Wilk test** for normality, to validate the choice of statistical test.
- Applied the **Wilcoxon Signed-Rank Test** as a non-parametric approach to assess the significance of differences between coated and uncoated groups.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/16-golf-ball-paired-test

# 2. Open the R script or project file in RStudio
# Ensure required packages are installed:
# install.packages(c("tidyverse", "rstatix", "ggpubr"))
```