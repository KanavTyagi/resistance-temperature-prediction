# Resistance–Temperature Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KanavTyagi/resistance-temperature-prediction/blob/main/resistance_temperature_prediction.ipynb)

A machine learning project that predicts the **protective-earth resistance** of EKG medical devices from **temperature**, using a Random Forest regressor. I built it during my internship at **CSIR National Physical Laboratory (India)**, as part of electrical safety testing to **IEC 60601**.

This notebook covers the Random Forest regression stage on a 2,000-reading subset of the test data.

## Overview

The notebook walks through a complete regression workflow:

1. **Data loading & inspection**: reads the readings from Excel and checks shape, dtypes and summary statistics with pandas.
2. **Cleaning**: drops the non-numeric unit column (`ohm`).
3. **Exploratory analysis**: a seaborn pairplot and a correlation heatmap to look at the resistance–temperature relationship.
4. **Modelling**: an 80/20 train/test split (`random_state=42`) and a `RandomForestRegressor` with 100 trees.
5. **Evaluation**: Mean Squared Error, R² score, an actual-vs-predicted scatter plot and feature importances.
6. **Persistence**: saves the trained model with `joblib` so it can be reused without retraining.

## Results

| Metric | Value |
|---|---|
| R² score | **0.859** |
| Mean Squared Error | 7.84 × 10⁻⁶ |

Temperature is the only input feature, so its importance is 1.0.

## Tech stack

Python · pandas · scikit-learn · seaborn · matplotlib · joblib · Google Colab

## Running it

**In Colab:** click the badge above, run the first cell and upload your dataset when prompted.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook resistance_temperature_prediction.ipynb
```

When running locally, remove the `google.colab` upload and Drive-mount lines and put `Main.xlsx` next to the notebook.

## Dataset format

The dataset is not included in this repo. The notebook expects an Excel file named `Main.xlsx` with these columns:

| Column | Description |
|---|---|
| `Ressistance ` | Measured resistance in ohms (target) |
| *(unnamed)* | Unit label (`ohm`), dropped during cleaning |
| `temp ` | Temperature (feature) |

Note that the column names include a trailing space, as in the original data.
