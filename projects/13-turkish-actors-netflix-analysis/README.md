# Top 10 Actor/Actress Appearances in Turkish Shows & Movies

![Bar Plot](./outputs/output_6_0.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project explores Turkish cinema and television through the lens of performer visibility. Rather than focusing solely on "stardom," the analysis identifies the industry's most prolific talents by measuring appearance frequencies across the catalog, highlighting the familiar faces that define sectoral continuity.

- **Goal:** Transform raw, comma-separated `Cast` strings into an actionable frequency report and visualize the top 10 most active performers using clear data storytelling techniques.
- **Tech Stack:** `Python` · `pandas` · `matplotlib` (`pyplot`) · `Jupyter Notebook`

## Dataset

- **Source:** [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Description:**   Netflix is one of the most popular media and video streaming platforms. They have over 8000 movies or tv shows available on their platform, as of mid-2021, they have over 200M Subscribers globally. This tabular dataset consists of listings of all the movies and tv shows available on Netflix, along with details such as - cast, directors, ratings, release year, duration, etc. (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **Data Parsing:** Cleaned the `cast` column by splitting comma-separated strings into Python lists to handle multi-actor entries per production.
- **Structural Transformation:** Used the `.explode()` method to unnest lists so that each actor's appearance is counted as an individual observation.
- **Frequency Analysis:** Aggregated counts with `.value_counts()` to measure project volume for each unique performer.
- **Top-N Filtering:** Sliced the results to focus on the **Top 10** most prolific performers for visual clarity.
- **Visual Design:** Applied a vibrant yet balanced color palette (`Set2` / `flare`) to enhance readability and visual appeal.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/13-turkish-actors-netflix-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```