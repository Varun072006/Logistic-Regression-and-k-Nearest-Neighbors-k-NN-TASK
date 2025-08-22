# Loan Default Prediction — Logistic Regression (Binary)

## 📌 Project Overview
A bank wants to predict whether a customer will **default on a loan**.  
We use **Logistic Regression** (binary classification) to build a predictive model that helps the bank make data-driven lending decisions.

---

## 📝 Introduction
Loan default prediction is a crucial problem in the banking sector.  
When customers apply for loans, banks face the challenge of deciding who is likely to repay and who might default.  
By using historical customer data (such as income, loan amount, credit score, dependents, and employment years), we can train a machine learning model to predict the likelihood of default.  

This project applies **Logistic Regression** because it is simple, interpretable, and effective for **binary classification problems**.

---

## 📂 Dataset
- **File**: `loan_default.csv`  
- **Columns**:
  - `loan_amount`  
  - `annual_income`  
  - `credit_score`  
  - `num_dependents`  
  - `employment_years`  
  - `defaulted` (target: 1 = default, 0 = not default)  

---

## 🎯 Scenario Task
1. Load the dataset.  
2. Scale numeric features.  
3. Fit **Logistic Regression** to predict `defaulted`.  
4. Report:
   - Accuracy  
   - Precision  
   - Recall  
   - F1 Score  
   - ROC-AUC  
5. Identify which feature most increases **default probability**.  

---

## 🛠 Tech Stack
- Python  
- Pandas, NumPy  
- scikit-learn  

---

## 📊 Steps Performed
1. **Data Preparation**  
   - Load dataset using Pandas  
   - Define features (X) and target (y)  
   - Split into train/test sets  

2. **Feature Scaling**  
   - Apply `StandardScaler` to normalize numeric features  

3. **Model Training**  
   - Train `LogisticRegression` model on scaled data  

4. **Model Evaluation**  
   - Evaluate with Accuracy, Precision, Recall, F1, and ROC-AUC  

5. **Feature Importance**  
   - Analyze logistic regression coefficients  
   - Identify features that increase or decrease probability of default  

---

## Image:

**ROC Curve for Loan Default Prediction**

![ROC Curve](ROCcurve.png)


## ✅ Conclusion
This project demonstrates how Logistic Regression can be used for **loan default prediction**.  
Key findings:
- Model evaluation metrics (Accuracy, Precision, Recall, F1, ROC-AUC) show predictive performance.  
- **Credit score** and **loan amount** are typically the most influential features affecting default probability.  
- Banks can use such a model to **reduce risk**, make better lending decisions, and improve financial stability.  # Logistic-Regression-and-k-Nearest-Neighbors-k-NN-TASK
