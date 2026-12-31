# AutoMPG — Vehicle Fuel Efficiency Prediction

## Project Overview

AutoMPG is a Machine Learning regression project that predicts vehicle fuel efficiency (Miles Per Gallon) using vehicle specifications.

The project explores different regression algorithms and compares their performance using standard evaluation metrics.

## Objectives

- Understand and prepare a real-world dataset.
- Build regression models using Scikit-learn.
- Apply feature scaling and categorical encoding.
- Understand regularisation and polynomial features.
- Compare model performance and generalisation.
- Select and save a suitable regression model.

## Dataset

**Source:** UCI Machine Learning Repository — Auto MPG Dataset.

The dataset contains vehicle information such as:
- Cylinders
- Displacement
- Horsepower
- Weight
- Acceleration
- Model year
- Origin

**Target variable:** MPG

## Machine Learning Algorithms

1. Multiple Linear Regression
2. Polynomial Regression
3. Ridge Regression
4. Lasso Regression

## Preprocessing

- Missing-value imputation using median and most-frequent strategies.
- Standardization of numerical features.
- One-Hot Encoding of categorical features.
- Train-test splitting.
- Scikit-learn Pipeline and ColumnTransformer.

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Structure

```text
AutoMPG-Regression/
├── data/
├── notebooks/
├── results/
├── src/
├── README.md
├── requirements.txt
└── .gitignore
```

## Results

Model comparison and evaluation results are available in:

`results/model_comparison.csv`

The best-performing model is selected based on test-set evaluation.

## Key Learnings

- Regression modelling
- Feature engineering and preprocessing
- Data leakage prevention
- Regularisation
- Model evaluation
- Model comparison and generalisation

## Project Status

Completed — 
- For numerical features we used median and for categorical features we used most frequent during preprocessing data for missing values.
- model evaluation for linear regression is as follows:
    MAE: 2.288
    MSE: 8.339
    RMSE: 2.888
    R2 Score: 0.845
- Out of Multiple Linear Regression,Polynomial Regression, Ridge Regression , Lasso Regression, @Polynomial regression was evaluated the best model on the basis of RMSE with value 2.6