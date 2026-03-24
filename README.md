# MSCS 634 Lab 4: Regression Techniques and Regularization

## Purpose
This lab explores regression analysis using the Diabetes dataset from `sklearn.datasets`. The notebook implements and compares Simple Linear Regression, Multiple Linear Regression, Polynomial Regression, Ridge Regression, and Lasso Regression. The purpose is to understand how different regression methods perform and how regularization can reduce overfitting.

## Key Insights
The results show that using multiple predictors generally improves performance compared with a single-feature linear model. Polynomial regression demonstrates the tradeoff between underfitting and overfitting as model complexity increases. Ridge and Lasso regression show how regularization helps control complexity, improve generalization, and in the case of Lasso, shrink some coefficients toward zero.

## Challenges and Decisions
One key decision was selecting BMI as the feature for simple and polynomial regression because it has a relatively strong relationship with the target. Another important step was using standardization before Ridge and Lasso regression to ensure fair coefficient penalization. The lab also required comparing several models using MAE, MSE, RMSE, and R², which helped build a more complete understanding of model performance.
