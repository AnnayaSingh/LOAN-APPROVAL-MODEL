<div align="center">

# 🏦 Loan Approval Prediction Model

<br/>

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Latest-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![Pandas](https://img.shields.io/badge/Pandas-Latest-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<br/>

> A supervised machine learning pipeline that predicts loan eligibility using Logistic Regression, Decision Tree, and Random Forest — complete with a Tkinter desktop GUI for live predictions.

<br/>

![Accuracy](https://img.shields.io/badge/Best%20Accuracy-79%25-3b82f6?style=flat-square)
![AUC Score](https://img.shields.io/badge/AUC%20Score-0.75-10b981?style=flat-square)
![Models](https://img.shields.io/badge/Models%20Tested-3-f59e0b?style=flat-square)
![Records](https://img.shields.io/badge/Dataset-614%20Records-ec4899?style=flat-square)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Pipeline](#-pipeline)
- [Models & Results](#-models--results)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Tech Stack](#-tech-stack)

---

## 🔍 Overview

This project builds an end-to-end loan approval prediction system — from raw data ingestion to a fully functional desktop GUI.

| | |
|---|---|
| **Problem Type** | Binary Classification |
| **Target Variable** | `Loan_Status` — `Y` (Approved) / `N` (Rejected) |
| **Dataset Size** | 614 rows × 12 features |
| **Best Model** | Random Forest (Accuracy: ~79%, AUC: 0.75) |
| **Interface** | Tkinter Desktop GUI |

---

## 🗃️ Dataset

The dataset contains **12 features** describing applicant demographics and financial attributes.

| Feature | Type | Description | Values |
|---|---|---|---|
| `Loan_ID` | Identifier | Unique application ID | LP001002… |
| `Gender` | Categorical | Applicant gender | Male / Female |
| `Married` | Categorical | Marital status | Yes / No |
| `Dependents` | Categorical | Number of dependents | 0, 1, 2, 3+ |
| `Education` | Categorical | Education level | Graduate / Not Graduate |
| `Self_Employed` | Categorical | Self-employment status | Yes / No |
| `ApplicantIncome` | Numerical | Monthly applicant income | Continuous |
| `CoapplicantIncome` | Numerical | Monthly co-applicant income | Continuous |
| `LoanAmount` | Numerical | Requested loan amount (₹ thousands) | Continuous |
| `Loan_Amount_Term` | Numerical | Repayment term in months | 12 – 480 |
| `Credit_History` | Numerical | Credit history meets guidelines | 0 or 1 |
| `Property_Area` | Categorical | Location of property | Urban / Semiurban / Rural |
| **`Loan_Status`** | **🎯 Target** | **Loan approval outcome** | **Y / N** |

> **Preprocessing:** Categorical columns are encoded using `LabelEncoder`. Missing values are imputed using mode (categorical) and mean (numerical). `Loan_ID` is dropped before training.

---

## ⚙️ Pipeline
```
Raw CSV Data
     │
     ▼
┌─────────────────────────────┐
│  1. Data Loading & EDA      │  ← Pandas, Matplotlib, Seaborn
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  2. Preprocessing           │  ← LabelEncoder, fillna()
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  3. Train / Test Split      │  ← 80% train · 20% test
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  4. Model Training          │  ← LR · DT · RF
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  5. Evaluation              │  ← Accuracy, F1, ROC-AUC
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  6. Tkinter GUI             │  ← Live prediction app
└─────────────────────────────┘
```

---

## 📊 Models & Results

| Model | Accuracy | Precision | Recall | F1 Score | AUC |
|---|:---:|:---:|:---:|:---:|:---:|
| Logistic Regression | ~78% | ~80% | ~91% | ~85% | — |
| Decision Tree | ~71% | ~76% | ~82% | ~79% | — |
| **🌲 Random Forest** | **~79%** | **~81%** | **~92%** | **~86%** | **0.75** |
```
Logistic Regression  ████████████████████████████████████████░░░░░░░░░░  78%
Decision Tree        ███████████████████████████████████░░░░░░░░░░░░░░░░  71%
Random Forest        █████████████████████████████████████████░░░░░░░░░░  79% ★
```

> ✅ **Random Forest** selected as the best model — highest accuracy, best recall, AUC = **0.75**.

---

## 🛠️ Installation

**Prerequisites:** Python 3.8+ and Jupyter Notebook
```bash
# 1. Clone the repository
git clone https://github.com/your-username/loan-approval-model.git
cd loan-approval-model

# 2. Create a virtual environment (optional)
python -m venv venv
source venv/bin/activate        # macOS/Linux
venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

---

## 🚀 Usage
```bash
jupyter notebook LOAN_APPROVAL_MODEL.ipynb
```

Run all cells top to bottom. The **final cell** launches the Tkinter GUI:
```
┌─────────────────────────────────────┐
│     Loan Approval Prediction        │
├─────────────────────────────────────┤
│  Gender:         [ Male ▾ ]         │
│  Married:        [ Yes  ▾ ]         │
│  Applicant Income: [______]         │
│  Loan Amount:      [______]         │
│  Credit History:   [______]         │
│  Property Area:  [ Urban ▾ ]        │
│                                     │
│        [ Predict Loan Status ]      │
│                                     │
│  Result: ✅ Loan Approved           │
└─────────────────────────────────────┘
```
```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, roc_auc_score

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

rf = RandomForestClassifier()
rf.fit(X_train, y_train)

print("Accuracy :", accuracy_score(y_test, rf.predict(X_test)))
print("AUC Score:", roc_auc_score(y_test, rf.predict_proba(X_test)[:, 1]))
```

---

## 📁 Project Structure
```
loan-approval-model/
│
├── 📓 LOAN_APPROVAL_MODEL.ipynb   # Main notebook (EDA → Training → GUI)
├── 📄 README.md                   # Project documentation
└── 📊 loan_data.csv               # Dataset (614 records)
```

---

## 🧰 Tech Stack

| Library | Purpose |
|---|---|
| `numpy` | Numerical computing |
| `pandas` | Data loading & manipulation |
| `matplotlib` + `seaborn` | Visualisation — histograms, heatmaps, ROC curves |
| `scikit-learn` | ML models, preprocessing, metrics |
| `tkinter` | Desktop GUI for live prediction |

---

<div align="center">


[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)

</div>
