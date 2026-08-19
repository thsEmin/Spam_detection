# Email Spam Detection with XGBoost

An end-to-end machine learning project that analyzes continuous word and character frequency attributes to classify email spam using gradient-boosted decision trees (XGBoost).

## Project Overview
- **Dataset**: UCI Spambase Dataset (4,601 records, 57 numerical features)
- **Model**: XGBoost Classifier (~0.98+ ROC-AUC)
- **Data Strategy**: Stratified 70% Train / 15% Validation / 15% Test split to prevent data leakage

## Tech Stack
- Python 3.10
- XGBoost, Scikit-Learn
- Pandas, NumPy

##  How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt