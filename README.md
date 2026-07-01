# Predicting Cardiac Diseases in Children

## 📋 About This Project

This repository contains a **Data Science project** for the *Introduction to Data Science* course (Master in Network and Information Systems Engineering, U.Porto), focused on predicting cardiac abnormalities in pediatric patients using clinical and biometric data.

The project applies the full data science pipeline — from raw data cleaning to supervised classification — on a real-world clinical dataset from the **Real Hospital Português (RHP), Brazil**.

### 🎯 Objectives

**Main**
- Apply feature importance methods to rank pediatric variables associated with cardiac pathology.

**Secondary**
- Preprocess and clean a noisy real-world clinical dataset.
- Explore dependencies and relationships between clinical/biometric variables.

### 🩺 Dataset

- **17,873** initial patient records from RHP, used for academic purposes.
- Mix of nominal, ordinal, interval, and ratio variables (e.g., Age, Weight, Height, BMI, Heart Rate, Systolic/Diastolic Blood Pressure, Murmur, Pulses).
- After clinical filtering and cleaning (removing physiologically impossible values), the dataset was reduced to **9,289** high-quality records.

### 🔍 What's Inside

- **Raw Data Analysis** — Variable classification and identification of data quality issues (out-of-range ages, negative weights, extreme outliers in heart rate/BMI/blood pressure).
- **Data Preprocessing** — Clinical filtering pipeline, BMI recalculation, age grouping, categorical encoding, and missing value imputation (median for numeric, mode for categorical).
- **Exploratory Data Analysis** — Distribution analysis before/after cleaning, class balance, and missing data overview.
- **Feature Importance** — Comparison of Mutual Information and Logistic Regression coefficients, identifying **Sopro (heart murmur)** as the strongest predictor of cardiac abnormality.
- **Unsupervised Learning** — K-Means clustering (k=2) and PCA analysis, showing that unsupervised biometric clustering aligns with physical growth (age, weight, height) rather than clinical pathology.
- **Supervised Models** — Training and comparison of three classifiers:
  - Decision Tree
  - Support Vector Machine (SVM)
  - Naive Bayes (Bayesian Network)
- **Model Evaluation** — Confusion matrices and clinical performance metrics (Accuracy, Recall, Precision, F1-Score), with SVM achieving the best overall results (92.7% accuracy, 84.0% recall on the "Anormal" class).


*Project developed for the Introduction to Data Science course, Master in Network and Information Systems Engineering, Universidade do Porto — January 2026.*
