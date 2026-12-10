# Sales-Prediction-using-Multiple-Linear-Regression
# Multiple Linear Regression - Sales Prediction

## Introduction

Multiple Linear Regression is a supervised machine learning technique used to predict a dependent variable based on two or more independent variables.

This project focuses on predicting product sales using the Sample Superstore dataset. The model identifies the relationship between different business factors and sales.

## Problem Statement

Predicting sales based on multiple factors is useful for understanding business performance. This project develops a regression model to estimate sales using selected features from the dataset.

## Dataset Description

Dataset Name: Sample - Superstore.csv

File Format: CSV

The dataset contains information about product sales and business transactions.

## Input Features

The following independent variables are used:

- Quantity
- Discount
- Profit

**Target Variable:**
- Sales

## Software Requirements

- Python
- Jupyter Notebook
- Pandas
- Scikit-learn
- Matplotlib

## Methodology

**1. Data Import**

Imported the required libraries and loaded the CSV dataset using Pandas.

**2. Data Understanding**

Examined the dataset structure, number of records, column names, data types, and statistical information.

**3. Feature Selection**

Selected multiple independent variables and one dependent variable for prediction.

**4. Data Splitting**

Split the dataset into training and testing sets using an 80:20 ratio.

**5. Model Development**

Created a Multiple Linear Regression model using Scikit-learn.

**6. Model Training**

Trained the model using the training dataset with the fit() method.

**7. Prediction**

Generated sales predictions using the predict() method.

**8. Performance Evaluation**

Evaluated the model using Mean Absolute Error and R-squared score.

**9. Visualization**

Displayed the actual and predicted sales values using Matplotlib.

## Model Evaluation Metrics

**Mean Absolute Error (MAE):**

Measures the average difference between actual sales and predicted sales.

**R-squared Score:**

Measures how well the regression model explains the variation in the target variable.

## Results

The developed model generates predicted sales values based on Quantity, Discount, and Profit. The actual and predicted values are compared to understand the prediction performance.

## Conclusion

This project demonstrates the implementation of Multiple Linear Regression for sales prediction. By using multiple independent variables, the model provides an understanding of how different business factors are related to sales.
