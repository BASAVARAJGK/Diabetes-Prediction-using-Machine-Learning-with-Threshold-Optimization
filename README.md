# Diabetes Prediction using Machine Learning

## 📌 Overview

This project predicts the likelihood of diabetes using clinical data. The focus is on maximizing recall to minimize missed diabetic cases.

## ⚙️ Workflow

* Data Cleaning (handling invalid zero values)
* Exploratory Data Analysis (EDA)
* Feature Scaling
* Model Training (Logistic Regression, Random Forest, XGBoost)
* Threshold Optimization
* Model Evaluation (Confusion Matrix, ROC-AUC)

## 📊 Results

* Best Model: XGBoost with threshold tuning (0.2)
* Recall (Diabetic): ~82%
* Balanced performance with reduced false negatives

## 🧠 Key Insight

Glucose levels were the strongest predictor of diabetes.

## 🚀 Future Improvements

* Feature engineering
* Hyperparameter tuning (advanced)
* Deployment using Flask/Streamlit
