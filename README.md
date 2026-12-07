# Heavy Equipment Resale Price Prediction

An academic machine learning project focused on predicting the selling price of used heavy equipment from equipment specifications, manufacturing year, operational hours, vendor information, and transaction-related features.

## Project Overview

The goal was to build and compare regression models for heavy-equipment price prediction and improve validation performance through feature engineering, hyperparameter tuning, and weighted ensembling.

## Workflow

- Explored the training data and examined feature distributions and relationships.
- Preprocessed numerical and categorical features and engineered additional predictors.
- Compared six regression models: Ridge Regression, Random Forest, CatBoost, LightGBM, XGBoost, and HistGradientBoosting.
- Tuned the stronger boosting models and evaluated them using Root Mean Squared Logarithmic Error (RMSLE).
- Combined model predictions using a weighted ensemble.

## Validation Result

The final weighted ensemble achieved a **0.1950 validation RMSLE** and **0.19044 Public Leaderboard RMSLE**.

| Model | Ensemble weight |
|---|---:|
| XGBoost | 50% |
| LightGBM | 45% |
| HistGradientBoosting | 5% |

This is the score on the notebook's validation split; it is not a Kaggle leaderboard score.

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, CatBoost, Matplotlib

## Dataset

The project uses data from the Kaggle **Heavy Equipment Selling Price Prediction Challenge**. The dataset is not included in this repository. To rerun the notebook, obtain access to the original dataset through Kaggle and update the CSV input paths in the data-loading section to match your environment.

## Reproducibility

The notebook contains the analysis, model code, and saved outputs so that the workflow and reported validation result can be reviewed without rerunning the notebook. Reproducing the training process requires the original dataset and compatible Python packages.
