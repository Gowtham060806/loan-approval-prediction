# Loan Approval Prediction

## Problem Statement
Predicting whether a loan application will be Approved or Rejected based on applicant financial and personal details.

## Dataset
Kaggle Loan Approval Dataset — 4269 records, 13 features (income, loan amount, cibil score, assets, etc.)

## Approach
- Data cleaning (stripped whitespace in columns and values)
- Exploratory Data Analysis: class distribution, correlation heatmap
- Encoded categorical features (education, self_employed, loan_status)
- Train-test split (80/20, stratified)
- Trained Logistic Regression & Random Forest models

## Results
- *Random Forest Accuracy: 98%*
- Precision, Recall, F1-score: 0.98 across both classes

## Key Insight
cibil_score is by far the most important feature (~80% importance) — 
it almost single-handedly determines loan approval in this dataset.

## Tech Stack
Python, Pandas, Scikit-learn, Seaborn, Matplotlib

## Files
- 01_eda.ipynb — full analysis notebook
- loan_approval_dataset.csv — dataset
- loan_approval_model.pkl — saved trained model