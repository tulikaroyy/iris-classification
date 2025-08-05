# Iris Flower Classification using Machine Learning

## Overview

This project applies supervised machine learning algorithms to classify iris flowers into three species: Setosa, Versicolor, and Virginica based on their petal and sepal measurements. The goal is to build, evaluate, and compare various classification models on the Iris dataset.

## Dataset

- **Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/iris)
- **Attributes:**
  - Sepal length (cm)
  - Sepal width (cm)
  - Petal length (cm)
  - Petal width (cm)
  - Target class: 
    - 0: Setosa  
    - 1: Versicolor  
    - 2: Virginica  

## Models Used

- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Support Vector Machine (SVM)  
- Decision Tree  
- Random Forest  
- Gradient Boosting  
- XGBoost  
- CatBoost  

## Evaluation Metrics

- Accuracy Score  
- Confusion Matrix  
- Classification Report  
- Train-Test Split Accuracy  
- Cross-Validation Score  
- Final Model Evaluation using Real Inputs

## Final Results (Sample Test Cases)

| Test Case | Input Features | Predicted Label | Expected Label | Result     |
|----------|----------------|------------------|----------------|------------|
| TC1      | [5.1, 3.5, 1.4, 0.2] | 0 (Setosa)      | 0 (Setosa)    | ✅ Correct |
| TC2      | [7.0, 3.2, 4.7, 1.4] | 1 (Versicolor)  | 1 (Versicolor)| ✅ Correct |
| TC3      | [6.3, 3.3, 6.0, 2.5] | 2 (Virginica)   | 2 (Virginica) | ✅ Correct |

