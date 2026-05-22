# PIMA Indians Diabetes Preprocessing Pipeline

This repository contains a complete end-to-end data preprocessing and cleaning pipeline for the PIMA Indians Diabetes dataset. 

## 🛠️ Steps Implemented
1. **Data Loading:** Imported the raw dataset using Pandas.
2. **Data Cleaning:** Identified invalid `0` values in physiological columns (Glucose, Insulin, BMI, etc.) and imputed them using the column medians.
3. **Exploratory Data Analysis (EDA):** Generated distribution count plots and a feature correlation heatmap.
4. **Data Splitting:** Divided the data into Training (80%) and Testing (20%) sets.
5. **Feature Scaling:** Standardized features using `StandardScaler` to bring them to a common scale.
6. **Class Balancing:** Applied **SMOTE** (Synthetic Minority Over-sampling Technique) to handle target class imbalance.
7. **Data Export:** Saved the final cleaned, scaled, and balanced datasets as separate CSV files for the ML modeling team.

## 📁 File Structure
- `diabetes_cleaning.ipynb` - Complete Python source code
- `diabetes.csv` - Original imbalanced dataset
- `X_train_clean.csv` & `y_train.csv` - Balanced & scaled training data
- `X_test_clean.csv` & `y_test.csv` - Scaled testing data