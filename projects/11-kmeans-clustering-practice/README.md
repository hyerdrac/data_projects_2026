# K-Means Clustering Practice (2D)

![Cluster Result](./outputs/cluster_plot.png)

![Type](https://img.shields.io/badge/Type-Local%20Code-2166AC?style=flat-square)
![Level](https://img.shields.io/badge/Level-Beginner-success?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. This project applies the **K-Means Clustering** algorithm to partition a 2D synthetic dataset into distinct groups based on spatial similarity and statistical distribution.

- **Goal:** Partition a synthetic dataset designed for clustering practice into **three optimal groups** using Euclidean distance and centroid-based partitioning.
- **Tech Stack:** `R` · `cluster` · `ggplot2`

## Dataset

- **Source:** [KMeans Clustering 2D Dataset](https://www.kaggle.com/datasets/neurocipher/kmeans-clustering-2d-dataset)
- **Description:**  

    This CSV file contains 150 two-dimensional data points with two numerical features:

    📍 x – Horizontal coordinate

    📍 y – Vertical coordinate

    The data was synthetically generated from three Gaussian distributions, forming three natural clusters:

    🟡 Top cluster around (0, 5)

    🟣 Bottom-left cluster around (-3, 0)

    🟢 Bottom-right cluster around (3, 0)

    This dataset is ideal for:

    🤖 Practicing K-Means clustering

    📉 Demonstrating the Elbow Method

    📊 Visualizing cluster behavior in 2D

    (Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- **Clustering:** Applied the K-Means algorithm with $K=3$ and `nstart=25` to find stable centroids and avoid local optima.
- **Visualization:** Created a scatter plot using `ggplot2` with color-coded clusters and confidence ellipses to visualize the boundaries between the three groups.

## How to Run

```bash
# 1. Navigate to this project folder
cd projects/11-kmeans-clustering-practice

# 2. Open the R script or project file in RStudio
# Ensure required packages are installed:
# install.packages(c("cluster", "ggplot2"))
```