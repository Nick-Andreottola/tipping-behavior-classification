# Tipping-Behavior-Classification Project

## Overview
Machine learning project to determine if a customer would leave a "good tip"(>15%) using Logistic Regression, Decision Tree, and Random Forest models with feature engineering and cross-validation.

## Models Used
- Logistic Regression  
- Decision Tree  
- Random Forest
- Dummy model for baseline

## Steps Performed
- Data cleaning and preprocessing  
- One-hot encoding for categorical variables  
- Feature engineering  
- Model training and evaluation  
- Cross-validation for performance comparison
- Performed an 80/20 train-test split and evaluated the Logistic Regression model using a confusion matrix and classification report to assess accuracy, precision, recall, and F1-score.

## Results
- Logistic Regression: ~90% accuracy
- Decision Tree Classifier: ~86% accuracy
- Random Forest Classifier: ~75% accuracy
- Baseline(dummy) model: ~55% accuracy

## Tools & Libraries
- Python  
- pandas  
- scikit-learn
- NumPy
- Matplotlib

## Key Takeaway
Logistic Regression performed the best after preprocessing and feature engineering, showing strong predictive performance on this dataset likely due to the relationship in the data is close to linear.
