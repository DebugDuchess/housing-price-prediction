# Housing Price Prediction

Machine learning project focused on comparing regression and regularization techniques for housing price prediction.

## Overview

This project compares linear and non-linear regression models after applying data preprocessing and feature engineering. It also explores regularization and hyperparameter tuning techniques.

## Models

- Linear Regression (OLS)
- Ridge Regression
- Lasso Regression
- Random Forest Regressor

## Key Techniques

- Data preprocessing
- Skewness transformation
- Categorical encoding
- Feature scaling
- L1 and L2 regularization
- GridSearchCV
- RandomizedSearchCV
- Model comparison using R², RMSE, MAE and MAPE

## Key Findings

- Random Forest outperformed the linear and regularized models on this dataset.
- RandomizedSearchCV achieved the same best Random Forest result as GridSearchCV while requiring fewer parameter evaluations.
- Ridge did not improve performance after preprocessing.
- Lasso retained all features after tuning.

## Technologies

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
