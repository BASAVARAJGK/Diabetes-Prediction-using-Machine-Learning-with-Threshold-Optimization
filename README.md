# 🩺 Diabetes Prediction using Machine Learning

## 📌 Overview

This project builds a machine learning model to predict diabetes based on clinical features such as Glucose, BMI, and Age.
The primary objective is to **minimize false negatives**, ensuring that diabetic patients are not missed — a critical requirement in healthcare applications.

---

## 📊 Dataset Features

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age
* Outcome (Target)

---

## 🧹 Data Preprocessing

* Identified invalid zero values in medical features
* Replaced zeros with NaN for:

  * Glucose, BloodPressure, SkinThickness, Insulin, BMI
* Applied imputation:

  * Mean → Glucose, BloodPressure, BMI
  * Median → SkinThickness, Insulin
* Standardized features using StandardScaler

---

## 📈 Exploratory Data Analysis

* Glucose identified as the **strongest predictor**
* BMI shows moderate correlation
* Blood Pressure shows weak separation

---

## 🤖 Models Evaluated

| Model                     | Recall (1) | Precision (1) | False Negatives | False Positives |
| ------------------------- | ---------- | ------------- | --------------- | --------------- |
| Logistic Regression (0.5) | 0.62       | 0.67          | 21              | 17              |
| Logistic Regression (0.2) | 0.89       | 0.52          | 6               | 46              |
| Random Forest             | 0.65       | 0.68          | 19              | 17              |
| XGBoost (0.3)             | 0.80       | 0.59          | 11              | 31              |
| **XGBoost (0.2)**         | **0.82**   | **0.58**      | **10**          | **33**          |

---

## ⚙️ Optimization Techniques

* Threshold tuning to improve recall
* ROC-AUC analysis (AUC ≈ 0.82)
* GridSearchCV for hyperparameter tuning
* Class imbalance handled using `scale_pos_weight`

---

## 📊 Evaluation Metrics

* Accuracy
* Precision
* Recall (**primary focus**)
* Confusion Matrix
* ROC-AUC Score

---

## 🏆 Final Model

**XGBoost with threshold = 0.2**

### ✔️ Performance:

* Recall (Diabetic): ~82%
* Significant reduction in false negatives
* Balanced trade-off between recall and precision

---

## 🧠 Key Insight

In healthcare applications, **recall is more important than accuracy**, as missing a diabetic patient can lead to severe consequences.

---

## 🚀 Workflow Summary

1. Data Cleaning
2. Exploratory Data Analysis
3. Feature Scaling
4. Model Training
5. Threshold Optimization
6. Model Comparison
7. Final Model Selection

---

## 🔮 Future Improvements

* Feature importance using SHAP
* Hyperparameter tuning (advanced search)
* Deployment using Streamlit or Flask
* Real-time API integration

---

## 👤 Author

Basavaraj
