# 🚀 IBM HR Analytics: End-to-End Machine Learning Pipeline

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Engineering-green.svg)
![Status](https://img.shields.io/badge/Status-Production_Ready-brightgreen.svg)

## 📌 The Business Problem
Employee turnover is a massive financial drain, costing companies thousands of dollars in recruitment, onboarding, and lost productivity. This project utilizes the **IBM HR Analytics Attrition Dataset** to move beyond reactive HR metrics and build a predictive, machine learning-driven workforce strategy.

By identifying the hidden mathematical drivers of flight risk, this pipeline enables leadership to proactively retain high-value talent before they hand in their resignation.

## 💡 Key Business Insights
Before building the predictive model, the exploratory data analysis uncovered several critical, actionable insights:
1. **The Overtime Trap:** Employees working overtime while sitting in the lowest salary quartile represent the absolute highest risk for immediate turnover. 
2. **The 15-Mile Rule:** Commutes exceeding 15 miles significantly degrade long-term retention, acting as a massive friction multiplier.
3. **The Golden Handcuffs:** Stock options only retain talent while vesting. Retention drops dramatically for employees who have maxed out or fully exercised their options (Level 3).
4. **Managerial Stagnation:** Employees experiencing 0 years with a new manager or 4+ years with the same manager show acute flight risk spikes.

## ⚙️ Data Architecture & Pipeline Engineering
This project was built with a strict focus on production-grade data engineering to prevent data leakage, handle severe statistical skewness, and eliminate mathematical redundancy.

### Feature Engineering & Optimization
* **Multicollinearity Pruning:** Removed highly correlated variables (e.g., `JobLevel` dropped in favor of `MonthlyIncome`, `YearsWithCurrManager` dropped for `YearsAtCompany`) to stabilize coefficient weights.
* **Zero-Variance Removal:** Pruned static columns (`StandardHours`, `EmployeeCount`) to prevent gradient descent optimization traps.
* **Addressing Skewness:** Applied `RobustScaler` (Median/IQR) and Logarithmic transformations to heavily right-skewed data (e.g., `MonthlyIncome`) to protect the model from high-earning outliers.
* **Unified Preprocessing Engine:** Built a cohesive Scikit-Learn `ColumnTransformer` to route categorical data to `OneHotEncoder` and `OrdinalEncoder`, while simultaneously routing continuous data to `StandardScaler`, `MinMaxScaler`, and `RobustScaler`.
