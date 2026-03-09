# ❤️ Heart Disease Prediction

This project analyzes medical and lifestyle data to study factors associated with heart disease and build a predictive classification model.

The analysis combines **statistical testing, exploratory data analysis, and machine learning** to identify important predictors of heart disease.

---

## 🔍 Analysis Overview

The study follows a structured statistical workflow:

1. Data understanding
2. Descriptive analysis
3. Statistical hypothesis testing
4. Data preprocessing
5. Classification modeling
6. Model evaluation

---

## 📊 Statistical Findings

Several statistical tests were used to evaluate relationships between variables and heart disease.

Key observations:

- **Age** shows a strong relationship with heart disease risk  
  (Mann-Whitney U test, p-value ≈ 3.57e-94)

- **Cholesterol** levels significantly differ between individuals with and without heart disease  
  (p-value ≈ 4.47e-31)

- **Smoking** shows a statistically significant association with heart disease  
  (Chi-square test, p-value ≈ 0.016)

Other variables such as **gender, stress level, alcohol intake, and exercise hours** did not show strong statistical significance in this dataset.

---

## 🧹 Data Preprocessing

Before training the models, several preprocessing steps were applied:

- encoding categorical variables
- standardizing numerical features
- splitting the dataset into training and testing subsets

---

## 🤖 Machine Learning Models

Two classification models were implemented:

### Logistic Regression
A probabilistic classification model used to estimate the likelihood of heart disease.

### K-Nearest Neighbors (KNN)
A distance-based algorithm that classifies observations based on their nearest neighbors.

---

## 📈 Model Evaluation

Model performance was evaluated using:

- Confusion Matrix
- ROC Curve
- Precision-Recall analysis

Logistic Regression provided more stable and interpretable results for this dataset.

---
