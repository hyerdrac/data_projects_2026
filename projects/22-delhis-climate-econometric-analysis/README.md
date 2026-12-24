# An Econometric Audit of Delhi's Climate

![Project Preview](./preview.png)

![Type](https://img.shields.io/badge/Type-External%20Notebook-20BEFF?style=flat-square)
![Level](https://img.shields.io/badge/Level-Intermediate--Advanced-orange?style=flat-square)
![Status](https://img.shields.io/badge/Archive-2026-lightgrey?style=flat-square)

[![Open in Kaggle](https://img.shields.io/badge/Open%20in-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/code/hyerdrac/an-econometric-audit-of-delhi-s-climate)

## Overview

Part of the **2026 Data Science & Statistics Practice Archive**. Originally developed as part of an Econometrics course project, this study is hosted as an external **Kaggle Notebook** and examines the underlying structure of Delhi's climate time series through formal econometric diagnostics.

- **Goal:** Apply econometric tests to Delhi's climate time series data to evaluate and understand its statistical structure.
- **Tech Stack:** `Python` · `Jupyter Notebook` · `statsmodels` · `scipy`

## Dataset

- **Source:** [Daily Climate time series data](https://www.kaggle.com/datasets/sumanthvrao/daily-climate-time-series-data)
- **Description:** The Dataset is fully dedicated for the developers who want to train the model on Weather Forecasting for Indian climate. This dataset provides data from 1st January 2013 to 24th April 2017 in the city of Delhi, India. The 4 parameters here are
meantemp, humidity, wind_speed, meanpressure.
(Based on the original dataset description)

> The raw dataset is not included in this repository. Please refer to the original Kaggle source.

## Workflow & Methodology

- Time series inspection and preparation across climate parameters (`meantemp`, `humidity`, `wind_speed`, `meanpressure`)
- Applying formal econometric diagnostic tests using `statsmodels` and `scipy`
- Interpreting the underlying statistical structure of the time series

> **Note:** The full Python code, statistical test outputs, and visualizations for this project are available in the [Kaggle Notebook](https://www.kaggle.com/code/hyerdrac/an-econometric-audit-of-delhi-s-climate).