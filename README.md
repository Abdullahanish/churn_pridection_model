# Telco Customer Churn Prediction System

## Project Overview
This project builds an end-to-end Machine Learning pipeline to predict customer churn for a telecommunications company. By analyzing customer behavior, the system identifies those at risk of leaving, allowing the business to take proactive retention measures.

## Objectives
- Perform Exploratory Data Analysis (EDA) to find churn drivers.
- Clean and preprocess the Telco Churn dataset.
- Train and compare Logistic Regression and K-Nearest Neighbors (KNN) models.
- Evaluate models using Accuracy, Precision, Recall, and F1-score.

## Dataset
- **Source:** IBM Telco Customer Churn (accessed via GitHub/Kaggle).
- **Features:** 21 columns including demographics, services, and account information.
- **Target:** `Churn` (Yes/No).

## How to Run
1. Ensure you have Python installed.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook churn_prediction.ipynb
   ```
4. Run all cells to see the analysis and model results.

## Key Findings
- Customers with Month-to-month contracts and Fiber optic internet have higher churn rates.
- Short tenure is a strong indicator of churn risk.
- Logistic Regression provides a solid baseline for prediction with high interpretability.
