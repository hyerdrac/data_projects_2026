# K-Means Clustering – Quakes Geographical Analysis

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project applies the **K-Means clustering** algorithm to earthquake (`quakes`) data to identify underlying geographical patterns.

- **Goal:** Determine the optimal number of clusters ($K=3$) using the **Elbow Method** and **Silhouette Analysis**, then group earthquake events into three distinct clusters based on their geographical characteristics.
- **Tech Stack:** `Python` · `matplotlib` · `seaborn` · `scikit-learn`

## Dataset

- **Source:** [Quakes](https://www.kaggle.com/datasets/mathurinache/quakes/data)
- **Description:**  Dataset from Smoothing Methods in Statistics (ftp stat.cmu.edu/datasets)
Simonoff, J.S. (1996). Smoothing Methods in Statistics. New York: Springer-Verlag.
(Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- Examined the dataset structure and descriptive statistics to understand the characteristics of the quakes data.
- Performed Exploratory Data Analysis (EDA) to investigate distributions, relationships, and geographical patterns.
- Determined the optimal number of clusters ($K=3$) using the **Elbow Method** and **Silhouette Analysis**.
- Implemented the **K-Means clustering** algorithm with three clusters.
- Visualized and evaluated the clustering results to interpret the geographical distribution of earthquake events.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/26-quakes-kmeans-clustering

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook
```