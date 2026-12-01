# Diabetes Prediction System Using Machine Learning

## 1. Problem

The goal of this project is to predict whether a person has diabetes using different health-related indicators. I used machine learning classification models to study the data and compare their performance.

## 2. Dataset

I used the Diabetes Health Indicators dataset based on the BRFSS 2015 survey. It contains 253,680 records and 21 input features, with `Diabetes_binary` as the target variable. The target has two classes: 0 (No Diabetes) and 1 (Diabetes).

## 3. Preprocessing

First, I checked the dataset for missing values and duplicate records. Then, I separated the input features and target variable. I divided the data into 80% training data and 20% testing data using stratified splitting. I kept binary and ordinal features in their original numeric form and applied StandardScaler to numeric and ordinal features. I also used class weighting to handle class imbalance during model training.

## 4. Best Model and Key Metrics

I trained and compared Logistic Regression, SVM and Random Forest models. Logistic Regression was selected as the final model because it achieved the highest F1-score (0.4413) and ROC-AUC (0.8196).

Its other test results were:

- Accuracy: 0.7316
- Precision: 0.3108
- Recall: 0.7608
- PR-AUC: 0.3926

## 5. Three Major Findings

1. The target distribution is imbalanced, with more people without diabetes than people with diabetes.
2. The diabetes rate generally increases across age groups and is higher among people reporting poorer general health.
3. Among the selected features, BMI has the highest positive correlation (0.22) with diabetes, followed by Phys