# Teen Mental Health & Social Media Visualization

![Bar Plot](./outputs/bar_1.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project focuses on analyzing and visualizing the impact of social media habits and demographic factors on the mental health of teenagers. Using **Exploratory Data Analysis (EDA)** in R, it examines how variables such as platform preference and daily usage hours relate to psychological indicators like stress and depression.

- **Goal:** Transform raw survey data into clear visual insights—comparing average daily usage across platforms, identifying gender-based consumption patterns, and exploring the relationship between stress levels, screen time, and academic performance.
- **Tech Stack:** `R` · `ggplot2` · `dplyr` · `RStudio`

## Dataset

- **Source:** [Social Media Impact on Teen Mental Health](https://www.kaggle.com/datasets/algozee/teenager-menthal-healy)
- **Description:** This dataset studies how social media use affects the mental health of teenagers. It includes daily habits like social media hours, sleep, stress, anxiety, and physical activity. The goal is to understand if high social media use is linked with problems like stress, anxiety, and depression. The data helps in analyzing behavior and building machine learning models to predict mental health risk. Overall, this dataset is useful for basic research and for creating models that can help in early detection of mental health issues in teenagers. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **Data Preprocessing:**
  - Cleaned and transformed character variables into `factors` for proper categorical analysis.
  - Re-coded `depression_label` (`0`/`1`) into descriptive labels (`"no"`/`"yes"`) for clearer visualizations.
- **Exploratory Data Analysis (EDA):**
  - **Daily Usage by Platform:** Filtered platform data and used `summarise()` to compute average hours, visualized with `geom_col`.
  - **Gender-Based Consumption:** Analyzed mean usage hours per gender using a minimal plot theme.
  - **Psychological Profiling:** Created bar charts showing the frequency distribution of stress levels among participants.
  - **Performance Analysis:** Used scatter plots (`geom_point`) to inspect correlations between social media screen time and academic success.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/19-teen-mental-health-visualization

# 2. Open the R script or project file in RStudio
# Ensure required packages are installed:
# install.packages(c("ggplot2", "dplyr"))
```