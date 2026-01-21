# 🛡️ Online Payment Fraud Detection

## 📌 Project Overview
Online payment systems are widely used today, but they also face an increasing risk of fraudulent transactions.  
This project focuses on detecting **fraudulent online payments** using **machine learning techniques** and real-world transaction data.

The dataset used in this project is sourced from **Kaggle** and contains historical online transaction records labeled as **fraudulent** or **non-fraudulent**.

---

## 🎯 Project Objectives
- Perform Exploratory Data Analysis (EDA)
- Understand transaction behavior and fraud patterns
- Handle highly imbalanced datasets
- Build and evaluate machine learning models
- Identify the best-performing model for fraud detection

---

## 📂 Dataset Information
- **Source**: Kaggle – Online Payment Fraud Detection  
- **Total Records**: 6,362,620  
- **Target Variable**: `isFraud`

### 🔢 Features Description
| Feature | Description |
|------|------------|
| step | Time unit (1 step = 1 hour) |
| type | Type of transaction |
| amount | Transaction amount |
| nameOrig | Sender account |
| oldbalanceOrg | Sender balance before transaction |
| newbalanceOrig | Sender balance after transaction |
| nameDest | Receiver account |
| oldbalanceDest | Receiver balance before transaction |
| newbalanceDest | Receiver balance after transaction |
| isFraud | Fraud indicator (0 = Non-Fraud, 1 = Fraud) |

---

## 🔍 Exploratory Data Analysis (EDA)
Key observations from EDA:
- The dataset contains **no missing values**
- The target variable is **highly imbalanced**
- Fraud mostly occurs in **TRANSFER** and **CASH_OUT** transactions
- Fraudulent transactions are commonly associated with **low account balances**
- Transaction amounts and balances are **right-skewed**

---

## 🧠 Machine Learning Models Used
- Logistic Regression
- Random Forest Classifier

### ⚖️ Handling Class Imbalance
- Used **RandomUnderSampler** from `imbalanced-learn`
- Applied `class_weight='balanced'`
- Used **Stratified K-Fold Cross Validation**

---

## 📊 Model Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Curve

---

## 🏆 Results
- **Random Forest Classifier** achieved the best performance
- ROC-AUC score of approximately **0.99**
- Demonstrates strong ability to distinguish fraudulent and non-fraudulent transactions

---

## 🛠️ Technologies & Tools
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- TensorFlow
- Tabulate

---

## 📦 Installation

### Using requirements.txt
```bash
pip install -r requirements.txt
