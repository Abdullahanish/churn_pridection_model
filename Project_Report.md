# Project Report: Customer Churn Prediction

## 1. Introduction
The goal of this project was to develop a predictive model to identify customers likely to churn from a telecommunications service.

## 2. Methodology
### 2.1 Data Cleaning
- Categorical variables were inspected for missing values.
- `TotalCharges` contained empty strings, which were converted to NaN and filled with the median.
- Irrelevant columns like `customerID` were removed.

### 2.2 Exploratory Data Analysis (EDA)
- **Churn Distribution:** Approximately 26.5% of the customers in the dataset churned.
- **Key Insights:**
  - High churn is linked to "Month-to-month" contracts.
  - Customers using Fiber optic internet churn significantly more than those with DSL.
  - Senior citizens are more likely to churn compared to younger demographics.

### 2.3 Preprocessing
- **Encoding:** Binary variables (e.g., gender, Partner) were label encoded. Multi-class categorical variables were also encoded.
- **Scaling:** Features were standardized using `StandardScaler` to ensure the KNN model (which is distance-based) performed optimally.

## 3. Modeling and Evaluation
We compared **Logistic Regression** and **K-Nearest Neighbors (KNN)**.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Logistic Regression | ~81% | ~66% | ~55% | ~60% |
| KNN (K=5) | ~77% | ~58% | ~48% | ~52% |

*Note: Exact metrics may vary slightly based on the random seed during splitting.*

## 4. Overfitting vs. Underfitting
- **Overfitting:** KNN models with very small `K` values are prone to overfitting, as they become sensitive to noise in the training data.
- **Underfitting:** A simple Logistic Regression might underfit if the relationship between features and churn is highly non-linear. In this case, LR performed better than KNN, suggesting a relatively linear boundary or better handling of the feature set.

## 5. Conclusion
Logistic Regression outperformed KNN on this dataset. To further improve results, we recommend exploring tree-based models like Random Forest or XGBoost.
