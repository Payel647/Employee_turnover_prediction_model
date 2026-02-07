## Employee Turnover Prediction using Logistic Regression

### Problem Statement

Employee attrition leads to increased hiring costs, productivity loss, and project delays.
This project aims to build a **machine learning classification model** that predicts whether an employee is likely to leave the company based on HR-related features.

### Models Implemented

* **Logistic Regression (Baseline Model)**
* **Logistic Regression with L1 Regularization (Lasso)**
* **Logistic Regression with L2 Regularization (Ridge)**

### Dataset Description

* **Rows:** 900
* **Features:** 15
* **Target Variable:** Employee_Turnover (1 = Left, 0 = Stayed)

## Key features include:

* Job Satisfaction
* Monthly Income
* Age
* Work-Life Balance
* Training Hours
* Annual Bonus
* Years at Company
* Department & Role (Encoded)

### Evaluation Metrics

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score

### Results & Conclusion

Regularized Logistic Regression models (L1 & L2) outperformed the baseline model by:

* Reducing overfitting
* Improving generalization performance

**Final Recommendation:**
Logistic Regression with **Regularization** is the most reliable model for predicting employee turnover in this dataset.
