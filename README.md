# 🤖 Customer Churn Prediction using AI/ML

## 📌 Project Overview

Customer churn is a major challenge in the telecom industry, leading to significant revenue loss. Retaining existing customers is far more cost-effective than acquiring new ones.

This project builds an end-to-end **AI/ML pipeline** to predict customers who are likely to churn, enabling businesses to take proactive retention actions using data-driven insights.

---

## 🎯 Objectives

- Analyze customer behavior and identify churn patterns  
- Build predictive AI/ML models to detect high-risk customers  
- Evaluate models using appropriate performance metrics  
- Provide actionable business insights to reduce churn  

---

## 📂 Dataset

- **Dataset:** Telco Customer Churn Dataset (Kaggle)  
- **Size:** 7043 customers  
- **Features:** 21 columns  

Includes:
- Demographics (gender, senior citizen, dependents)  
- Services (internet, streaming, support)  
- Account information (tenure, contract type, billing)  
- Target variable: **Churn (Yes/No)**  

---

## 🔍 Exploratory Data Analysis (EDA)

Key findings:

- Customers with **month-to-month contracts** have the highest churn  
- **Fiber optic users** show significantly higher churn  
- Customers with **low tenure** are more likely to leave  
- Higher **monthly charges** increase churn probability  
- Dataset shows **class imbalance** (more non-churn customers)

---

## 🧪 Hypothesis Testing

- Applied **Chi-Square Test** to analyze feature relationships  
- Found a statistically significant relationship between **Internet Service** and churn (p-value ≈ 0)

---

## 🛠️ Data Preprocessing

- Converted `TotalCharges` to numeric  
- Removed missing values  
- Dropped irrelevant column (`customerID`)  
- Applied one-hot encoding for categorical variables  
- Scaled features using **StandardScaler**

---

## ⚙️ Feature Engineering

- **TotalChargesPerTenure** = TotalCharges / Tenure  
- **ServiceCount** = Number of services subscribed  

These engineered features improved model performance.

---

## ⚖️ Handling Class Imbalance

- Used `class_weight='balanced'` in Logistic Regression  
- Improved detection of churn customers (higher recall)

---

## 🤖 Models Used

- Logistic Regression (baseline model)  
- Random Forest (captures non-linear relationships)  
- XGBoost (advanced gradient boosting model)

---

## 📊 Model Evaluation

Metrics used:

- Accuracy  
- AUC-ROC Score  
- Recall (critical for identifying churn customers)  

---

## 📈 Results

| Model               | Accuracy | AUC  | Recall (Churn) |
|--------------------|----------|------|----------------|
| Logistic Regression| ~0.74    | ~0.83| ~0.79          |
| Random Forest      | ~0.78    | ~0.81| ~0.49          |
| XGBoost            | ~0.79    | ~0.83| ~0.49          |

### 🔎 Insights:
- **Logistic Regression** performs best for churn detection (high recall)  
- **XGBoost** provides best overall performance (accuracy + AUC)  
- Model selection depends on business priorities  

---

## 🔧 Hyperparameter Tuning

- Used **GridSearchCV** to tune XGBoost  
- Parameters tuned:
  - max_depth  
  - learning_rate  
  - n_estimators  

Result: Performance comparable to default → already near optimal  

---

## 📌 Feature Importance

Top features influencing churn:

- Contract Type  
- Internet Service (Fiber Optic)  
- Tenure  
- Monthly Charges  
- Payment Method  

---

## 🔍 Model Explainability (SHAP)

Used SHAP for model interpretability.

Key insights:

- Month-to-month contracts increase churn risk  
- High monthly charges increase churn probability  
- Short tenure customers are more likely to churn  

---

## 💡 Business Insights

High-risk customers:

- Month-to-month contract users  
- High monthly charge customers  
- New customers (low tenure)  
- Fiber optic users  
- Electronic check users  

---

## 🚀 Recommendations

- Promote long-term contracts (1-year / 2-year plans)  
- Offer discounts to high-risk customers  
- Improve onboarding experience for new users  
- Optimize fiber optic pricing and service quality  
- Encourage automatic payment methods  

---

## 📊 Business Impact

- Reduce customer churn rate  
- Increase customer lifetime value  
- Lower customer acquisition costs  
- Improve customer satisfaction  

---

## 🏁 Conclusion

This project demonstrates a complete end-to-end **AI/ML pipeline**, covering data exploration, feature engineering, model development, evaluation, and interpretability, with a strong focus on real-world business impact.

---

## 🛠️ Tech Stack

- Python  
- Pandas, NumPy  
- Seaborn, Matplotlib  
- Scikit-learn  
- XGBoost  
- SHAP  

---

## 📁 Project Structure
churn_project/
│
├── telecom_customer_churn_prediction.ipynb
├── customer_churn_prediction_report.pdf
├── customer_churn_prediction_presentation.pptx
├──telecom_customer_churn_prediction_notebook.pdf
└── README.md

---

## 👤 Author

- Gangadi Pranav Reddy  
