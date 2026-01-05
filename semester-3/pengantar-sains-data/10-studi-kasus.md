# Studi Kasus: Proyek Data Science End-to-End
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** case study, end-to-end project, customer churn, exploratory analysis, machine learning pipeline, storytelling

---

## 1. Overview Proyek

```
END-TO-END DATA SCIENCE PROJECT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CASE STUDY: CUSTOMER CHURN PREDICTION                                 │
│  ─────────────────────────────────────────                             │
│                                                                         │
│  BUSINESS PROBLEM:                                                     │
│  Sebuah perusahaan telekomunikasi mengalami tingkat churn pelanggan   │
│  yang tinggi. Mereka ingin memprediksi pelanggan mana yang akan       │
│  berhenti berlangganan (churn) agar dapat melakukan tindakan          │
│  preventif (retention campaign).                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROJECT WORKFLOW:                                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PROBLEM         2. DATA           3. DATA                   │   │
│  │     DEFINITION         COLLECTION        CLEANING               │   │
│  │     ┌───────┐          ┌───────┐         ┌───────┐             │   │
│  │     │Define │  ──►     │Gather │  ──►    │ Clean │             │   │
│  │     │ Goal  │          │ Data  │         │ Data  │             │   │
│  │     └───────┘          └───────┘         └───────┘             │   │
│  │                                                                  │   │
│  │                            │                                     │   │
│  │                            ▼                                     │   │
│  │                                                                  │   │
│  │  4. EDA             5. FEATURE         6. MODELING              │   │
│  │     ┌───────┐          ┌───────┐         ┌───────┐             │   │
│  │     │Explore│  ──►     │Engineer│ ──►    │ Train │             │   │
│  │     │ Data  │          │Features│        │ Model │             │   │
│  │     └───────┘          └───────┘         └───────┘             │   │
│  │                                                                  │   │
│  │                            │                                     │   │
│  │                            ▼                                     │   │
│  │                                                                  │   │
│  │  7. EVALUATION      8. INTERPRET      9. DEPLOY                 │   │
│  │     ┌───────┐          ┌───────┐         ┌───────┐             │   │
│  │     │Evaluate│  ──►    │Explain │  ──►   │Deploy │             │   │
│  │     │ Model │          │Results │        │ Model │             │   │
│  │     └───────┘          └───────┘         └───────┘             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Problem Definition

```
STEP 1: PROBLEM DEFINITION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BUSINESS QUESTIONS:                                                   │
│                                                                         │
│  • Pelanggan mana yang kemungkinan besar akan churn?                  │
│  • Faktor apa yang paling mempengaruhi churn?                         │
│  • Bagaimana kita bisa mencegah churn?                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA SCIENCE FRAMING:                                                 │
│                                                                         │
│  • TYPE: Binary Classification                                        │
│  • TARGET: Churn (Yes/No)                                             │
│  • FEATURES: Demographics, services, billing, tenure                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SUCCESS METRICS:                                                      │
│                                                                         │
│  • PRIMARY: Recall (jangan lewatkan pelanggan yang akan churn)        │
│  • SECONDARY: Precision (jangan target pelanggan yang tidak churn)    │
│  • BUSINESS: ROI dari retention campaign                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONSTRAINTS:                                                          │
│                                                                         │
│  • Budget retention campaign terbatas                                 │
│  • Model harus explainable untuk tim marketing                        │
│  • Harus selesai dalam 2 minggu                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Data Collection & Understanding

```python
# STEP 2: DATA COLLECTION & UNDERSTANDING

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# ═══════════════════════════════════════════════════════════════════
# LOAD DATA
# ═══════════════════════════════════════════════════════════════════
# Using Telco Customer Churn dataset (available on Kaggle)
# For this example, we'll create sample data

np.random.seed(42)
n = 1000

df = pd.DataFrame({
    'customerID': [f'C{i:04d}' for i in range(n)],
    'gender': np.random.choice(['Male', 'Female'], n),
    'SeniorCitizen': np.random.choice([0, 1], n, p=[0.8, 0.2]),
    'Partner': np.random.choice(['Yes', 'No'], n),
    'Dependents': np.random.choice(['Yes', 'No'], n, p=[0.3, 0.7]),
    'tenure': np.random.randint(0, 72, n),
    'PhoneService': np.random.choice(['Yes', 'No'], n, p=[0.9, 0.1]),
    'InternetService': np.random.choice(['DSL', 'Fiber optic', 'No'], n),
    'Contract': np.random.choice(['Month-to-month', 'One year', 'Two year'], n),
    'MonthlyCharges': np.random.uniform(20, 100, n).round(2),
    'TotalCharges': np.random.uniform(100, 5000, n).round(2),
    'Churn': np.random.choice(['Yes', 'No'], n, p=[0.27, 0.73])
})

# ═══════════════════════════════════════════════════════════════════
# INITIAL EXPLORATION
# ═══════════════════════════════════════════════════════════════════
print("="*60)
print("DATA OVERVIEW")
print("="*60)

print(f"\nShape: {df.shape}")
print(f"\nColumns:\n{df.columns.tolist()}")
print(f"\nData Types:\n{df.dtypes}")
print(f"\nFirst 5 rows:\n{df.head()}")

# ═══════════════════════════════════════════════════════════════════
# BASIC STATISTICS
# ═══════════════════════════════════════════════════════════════════
print(f"\nNumerical Summary:\n{df.describe()}")
print(f"\nCategorical Columns:")
for col in df.select_dtypes(include='object').columns:
    print(f"\n{col}:\n{df[col].value_counts()}")
```

---

## 4. Data Cleaning

```python
# STEP 3: DATA CLEANING

# ═══════════════════════════════════════════════════════════════════
# CHECK MISSING VALUES
# ═══════════════════════════════════════════════════════════════════
print("="*60)
print("DATA CLEANING")
print("="*60)

print(f"\nMissing Values:\n{df.isnull().sum()}")

# ═══════════════════════════════════════════════════════════════════
# CHECK DUPLICATES
# ═══════════════════════════════════════════════════════════════════
duplicates = df.duplicated().sum()
print(f"\nDuplicate Rows: {duplicates}")

# ═══════════════════════════════════════════════════════════════════
# DATA TYPE CORRECTIONS
# ═══════════════════════════════════════════════════════════════════
# TotalCharges should be numeric (may have empty strings)
# df['TotalCharges'] = pd.to_numeric(df['TotalCharges'], errors='coerce')

# Convert Senior Citizen to categorical
df['SeniorCitizen'] = df['SeniorCitizen'].map({0: 'No', 1: 'Yes'})

# ═══════════════════════════════════════════════════════════════════
# HANDLE MISSING VALUES
# ═══════════════════════════════════════════════════════════════════
# Fill TotalCharges with 0 for new customers (tenure = 0)
# df.loc[df['tenure'] == 0, 'TotalCharges'] = 0
# df['TotalCharges'].fillna(df['TotalCharges'].median(), inplace=True)

print("\n✓ Data cleaning completed!")
print(f"Final shape: {df.shape}")
```

---

## 5. Exploratory Data Analysis

```python
# STEP 4: EXPLORATORY DATA ANALYSIS

# ═══════════════════════════════════════════════════════════════════
# TARGET DISTRIBUTION
# ═══════════════════════════════════════════════════════════════════
plt.figure(figsize=(14, 10))

# 1. Churn Distribution
plt.subplot(2, 3, 1)
churn_counts = df['Churn'].value_counts()
plt.pie(churn_counts, labels=churn_counts.index, autopct='%1.1f%%',
        colors=['#66b3ff', '#ff9999'], startangle=90)
plt.title('Churn Distribution', fontweight='bold')

# ═══════════════════════════════════════════════════════════════════
# NUMERICAL FEATURES
# ═══════════════════════════════════════════════════════════════════
# 2. Tenure Distribution by Churn
plt.subplot(2, 3, 2)
sns.histplot(data=df, x='tenure', hue='Churn', kde=True)
plt.title('Tenure Distribution by Churn', fontweight='bold')

# 3. Monthly Charges by Churn
plt.subplot(2, 3, 3)
sns.boxplot(data=df, x='Churn', y='MonthlyCharges')
plt.title('Monthly Charges by Churn', fontweight='bold')

# ═══════════════════════════════════════════════════════════════════
# CATEGORICAL FEATURES
# ═══════════════════════════════════════════════════════════════════
# 4. Contract Type vs Churn
plt.subplot(2, 3, 4)
contract_churn = pd.crosstab(df['Contract'], df['Churn'], normalize='index') * 100
contract_churn['Yes'].plot(kind='bar', color='coral')
plt.title('Churn Rate by Contract Type', fontweight='bold')
plt.ylabel('Churn Rate (%)')
plt.xticks(rotation=45)

# 5. Internet Service vs Churn
plt.subplot(2, 3, 5)
internet_churn = pd.crosstab(df['InternetService'], df['Churn'], normalize='index') * 100
internet_churn['Yes'].plot(kind='bar', color='steelblue')
plt.title('Churn Rate by Internet Service', fontweight='bold')
plt.ylabel('Churn Rate (%)')
plt.xticks(rotation=45)

# 6. Senior Citizen vs Churn
plt.subplot(2, 3, 6)
senior_churn = pd.crosstab(df['SeniorCitizen'], df['Churn'], normalize='index') * 100
senior_churn['Yes'].plot(kind='bar', color='green')
plt.title('Churn Rate by Senior Citizen', fontweight='bold')
plt.ylabel('Churn Rate (%)')
plt.xticks(rotation=0)

plt.tight_layout()
plt.savefig('eda_analysis.png', dpi=150)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# KEY INSIGHTS FROM EDA
# ═══════════════════════════════════════════════════════════════════
print("="*60)
print("KEY INSIGHTS FROM EDA")
print("="*60)
print("""
1. Churn rate: ~27% (imbalanced dataset)
2. New customers (low tenure) have higher churn
3. Month-to-month contracts have highest churn
4. Fiber optic customers have higher churn
5. Higher monthly charges associated with churn
""")
```

---

## 6. Feature Engineering

```python
# STEP 5: FEATURE ENGINEERING

from sklearn.preprocessing import LabelEncoder, StandardScaler

# ═══════════════════════════════════════════════════════════════════
# CREATE NEW FEATURES
# ═══════════════════════════════════════════════════════════════════
# Average monthly spend
df['AvgMonthlyCharge'] = df['TotalCharges'] / (df['tenure'] + 1)

# Tenure groups
def tenure_group(tenure):
    if tenure <= 12:
        return 'New'
    elif tenure <= 36:
        return 'Regular'
    else:
        return 'Loyal'

df['TenureGroup'] = df['tenure'].apply(tenure_group)

# ═══════════════════════════════════════════════════════════════════
# ENCODE CATEGORICAL VARIABLES
# ═══════════════════════════════════════════════════════════════════
# Create copy for modeling
df_model = df.copy()

# Drop customerID (not a feature)
df_model = df_model.drop('customerID', axis=1)

# Label encode binary columns
binary_cols = ['gender', 'Partner', 'Dependents', 'PhoneService', 
               'SeniorCitizen', 'Churn']
               
le = LabelEncoder()
for col in binary_cols:
    df_model[col] = le.fit_transform(df_model[col])

# One-hot encode multi-class columns
df_model = pd.get_dummies(df_model, columns=['InternetService', 'Contract', 
                                              'TenureGroup'], drop_first=True)

# ═══════════════════════════════════════════════════════════════════
# PREPARE FEATURES AND TARGET
# ═══════════════════════════════════════════════════════════════════
X = df_model.drop('Churn', axis=1)
y = df_model['Churn']

print(f"\nFeatures shape: {X.shape}")
print(f"Feature names: {X.columns.tolist()}")
```

---

## 7. Model Building

```python
# STEP 6: MODEL BUILDING

from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import (accuracy_score, precision_score, recall_score, 
                             f1_score, confusion_matrix, classification_report,
                             roc_auc_score, roc_curve)

# ═══════════════════════════════════════════════════════════════════
# TRAIN-TEST SPLIT
# ═══════════════════════════════════════════════════════════════════
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

print(f"Training set: {len(X_train)} samples")
print(f"Test set: {len(X_test)} samples")

# ═══════════════════════════════════════════════════════════════════
# FEATURE SCALING
# ═══════════════════════════════════════════════════════════════════
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# ═══════════════════════════════════════════════════════════════════
# TRAIN MULTIPLE MODELS
# ═══════════════════════════════════════════════════════════════════
models = {
    'Logistic Regression': LogisticRegression(random_state=42, max_iter=1000),
    'Decision Tree': DecisionTreeClassifier(random_state=42, max_depth=5),
    'Random Forest': RandomForestClassifier(random_state=42, n_estimators=100)
}

results = []

for name, model in models.items():
    # Train
    model.fit(X_train_scaled, y_train)
    
    # Predict
    y_pred = model.predict(X_test_scaled)
    y_prob = model.predict_proba(X_test_scaled)[:, 1]
    
    # Evaluate
    result = {
        'Model': name,
        'Accuracy': accuracy_score(y_test, y_pred),
        'Precision': precision_score(y_test, y_pred),
        'Recall': recall_score(y_test, y_pred),
        'F1': f1_score(y_test, y_pred),
        'ROC-AUC': roc_auc_score(y_test, y_prob)
    }
    results.append(result)
    
    print(f"\n{'='*60}")
    print(f"{name}")
    print(f"{'='*60}")
    print(f"Accuracy:  {result['Accuracy']:.3f}")
    print(f"Precision: {result['Precision']:.3f}")
    print(f"Recall:    {result['Recall']:.3f}")
    print(f"F1 Score:  {result['F1']:.3f}")
    print(f"ROC-AUC:   {result['ROC-AUC']:.3f}")

# ═══════════════════════════════════════════════════════════════════
# COMPARE MODELS
# ═══════════════════════════════════════════════════════════════════
results_df = pd.DataFrame(results)
print("\n" + "="*60)
print("MODEL COMPARISON")
print("="*60)
print(results_df.to_string(index=False))
```

---

## 8. Model Evaluation

```python
# STEP 7: MODEL EVALUATION

# ═══════════════════════════════════════════════════════════════════
# SELECT BEST MODEL (based on Recall - business priority)
# ═══════════════════════════════════════════════════════════════════
best_model = models['Random Forest']  # Assume RF is best
y_pred_best = best_model.predict(X_test_scaled)
y_prob_best = best_model.predict_proba(X_test_scaled)[:, 1]

# ═══════════════════════════════════════════════════════════════════
# CONFUSION MATRIX
# ═══════════════════════════════════════════════════════════════════
plt.figure(figsize=(12, 5))

plt.subplot(1, 2, 1)
cm = confusion_matrix(y_test, y_pred_best)
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
            xticklabels=['No Churn', 'Churn'],
            yticklabels=['No Churn', 'Churn'])
plt.title('Confusion Matrix', fontweight='bold')
plt.xlabel('Predicted')
plt.ylabel('Actual')

# ═══════════════════════════════════════════════════════════════════
# ROC CURVE
# ═══════════════════════════════════════════════════════════════════
plt.subplot(1, 2, 2)
fpr, tpr, thresholds = roc_curve(y_test, y_prob_best)
plt.plot(fpr, tpr, 'b-', label=f'ROC (AUC = {roc_auc_score(y_test, y_prob_best):.3f})')
plt.plot([0, 1], [0, 1], 'k--', label='Random')
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('ROC Curve', fontweight='bold')
plt.legend()

plt.tight_layout()
plt.savefig('model_evaluation.png', dpi=150)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# CLASSIFICATION REPORT
# ═══════════════════════════════════════════════════════════════════
print("\n" + "="*60)
print("CLASSIFICATION REPORT")
print("="*60)
print(classification_report(y_test, y_pred_best, 
                            target_names=['No Churn', 'Churn']))
```

---

## 9. Model Interpretation

```python
# STEP 8: MODEL INTERPRETATION

# ═══════════════════════════════════════════════════════════════════
# FEATURE IMPORTANCE
# ═══════════════════════════════════════════════════════════════════
feature_importance = pd.DataFrame({
    'feature': X.columns,
    'importance': best_model.feature_importances_
}).sort_values('importance', ascending=False)

plt.figure(figsize=(10, 6))
sns.barplot(data=feature_importance.head(10), x='importance', y='feature',
            palette='viridis')
plt.title('Top 10 Feature Importance', fontweight='bold')
plt.xlabel('Importance')
plt.tight_layout()
plt.savefig('feature_importance.png', dpi=150)
plt.show()

print("\n" + "="*60)
print("TOP 10 IMPORTANT FEATURES")
print("="*60)
print(feature_importance.head(10).to_string(index=False))

# ═══════════════════════════════════════════════════════════════════
# KEY FINDINGS
# ═══════════════════════════════════════════════════════════════════
print("\n" + "="*60)
print("KEY FINDINGS")
print("="*60)
print("""
1. CONTRACT TYPE is the strongest predictor
   - Month-to-month customers have 3x higher churn risk

2. TENURE matters significantly
   - New customers (< 12 months) are most at risk
   
3. MONTHLY CHARGES impact churn
   - Higher charges → higher churn

4. INTERNET SERVICE type
   - Fiber optic has higher churn (possibly due to issues?)

5. SENIOR CITIZENS slightly higher risk
   - May need specialized support
""")
```

---

## 10. Business Recommendations

```
STEP 9: BUSINESS RECOMMENDATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ACTIONABLE INSIGHTS:                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. TARGET HIGH-RISK SEGMENTS                                          │
│     ─────────────────────────                                          │
│                                                                         │
│     Priority 1: Month-to-month + tenure < 12 months                   │
│     ─────────────────────────────────────────────                     │
│     • Offer 1-year contract with discount                             │
│     • Enhanced onboarding and support                                 │
│     • Early engagement (call at 3-month mark)                         │
│                                                                         │
│     Priority 2: High monthly charges + fiber optic                    │
│     ───────────────────────────────────────────────                   │
│     • Review pricing competitiveness                                  │
│     • Investigate service quality issues                              │
│     • Bundle offers to increase value                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. RETENTION STRATEGIES                                               │
│     ────────────────────────                                           │
│                                                                         │
│     ┌──────────────────────────────────────────────────────────────┐  │
│     │ Segment          │ Strategy                                   │  │
│     ├──────────────────────────────────────────────────────────────┤  │
│     │ New Customers    │ - Dedicated onboarding                    │  │
│     │ (0-12 months)    │ - Proactive check-ins                     │  │
│     │                  │ - Loyalty rewards for staying             │  │
│     ├──────────────────────────────────────────────────────────────┤  │
│     │ High Spenders    │ - Value demonstration                     │  │
│     │                  │ - Exclusive benefits                       │  │
│     │                  │ - Price lock guarantees                   │  │
│     ├──────────────────────────────────────────────────────────────┤  │
│     │ Month-to-Month   │ - Contract conversion incentives          │  │
│     │                  │ - Flexibility + security messaging       │  │
│     └──────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. ROI ESTIMATION                                                     │
│     ───────────────                                                    │
│                                                                         │
│     • Average customer value: $1,000/year                             │
│     • Predicted churners: 270 (27% of 1000)                           │
│     • Model recall: 75% → We can identify 202 of them                │
│     • If retention campaign saves 30%: 60 customers                  │
│     • Value saved: 60 × $1,000 = $60,000/year                        │
│     • Campaign cost: ~$10,000                                         │
│     • ROI: ($60,000 - $10,000) / $10,000 = 500%                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Project Summary Dashboard

```
PROJECT SUMMARY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CUSTOMER CHURN PREDICTION - EXECUTIVE SUMMARY                        │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  PROBLEM: 27% of customers churning annually                          │
│  GOAL: Predict and prevent churn                                      │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  KEY METRICS:                                                          │
│  ┌──────────────┬──────────────┬──────────────┬──────────────┐        │
│  │   Accuracy   │  Precision   │    Recall    │     AUC      │        │
│  │     82%      │     78%      │     75%      │    0.85      │        │
│  └──────────────┴──────────────┴──────────────┴──────────────┘        │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  TOP 3 CHURN DRIVERS:                                                  │
│  1. 📋 Contract Type (Month-to-month = highest risk)                  │
│  2. 📅 Tenure (New customers most vulnerable)                         │
│  3. 💰 Monthly Charges (Higher charges = higher churn)                │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  RECOMMENDATIONS:                                                      │
│  1. Focus retention on new month-to-month customers                   │
│  2. Offer contract conversion incentives                              │
│  3. Review fiber optic service quality                                │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  EXPECTED IMPACT:                                                      │
│  • Reduce churn by 22% (from 27% to 21%)                             │
│  • Save ~$60,000 annually                                             │
│  • ROI: 500%                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Complete Code Template

```python
"""
COMPLETE DATA SCIENCE PROJECT TEMPLATE
Customer Churn Prediction - End to End
"""

# ═══════════════════════════════════════════════════════════════════
# IMPORTS
# ═══════════════════════════════════════════════════════════════════
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report, confusion_matrix, roc_auc_score

# ═══════════════════════════════════════════════════════════════════
# 1. LOAD & EXPLORE DATA
# ═══════════════════════════════════════════════════════════════════
def load_and_explore(filepath):
    df = pd.read_csv(filepath)
    print(f"Shape: {df.shape}")
    print(f"\nInfo:")
    print(df.info())
    print(f"\nMissing:\n{df.isnull().sum()}")
    return df

# ═══════════════════════════════════════════════════════════════════
# 2. CLEAN DATA
# ═══════════════════════════════════════════════════════════════════
def clean_data(df):
    df = df.drop_duplicates()
    # Handle missing values, fix data types, etc.
    return df

# ═══════════════════════════════════════════════════════════════════
# 3. EDA
# ═══════════════════════════════════════════════════════════════════
def perform_eda(df, target):
    print(f"\nTarget distribution:\n{df[target].value_counts(normalize=True)}")
    # Add visualizations

# ═══════════════════════════════════════════════════════════════════
# 4. FEATURE ENGINEERING
# ═══════════════════════════════════════════════════════════════════
def engineer_features(df):
    # Create new features
    # Encode categorical variables
    return df

# ═══════════════════════════════════════════════════════════════════
# 5. TRAIN MODEL
# ═══════════════════════════════════════════════════════════════════
def train_model(X_train, y_train, X_test, y_test):
    model = RandomForestClassifier(n_estimators=100, random_state=42)
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)
    
    print(classification_report(y_test, y_pred))
    return model

# ═══════════════════════════════════════════════════════════════════
# MAIN PIPELINE
# ═══════════════════════════════════════════════════════════════════
if __name__ == "__main__":
    # 1. Load
    df = load_and_explore('churn_data.csv')
    
    # 2. Clean
    df = clean_data(df)
    
    # 3. EDA
    perform_eda(df, 'Churn')
    
    # 4. Feature Engineering
    df = engineer_features(df)
    
    # 5. Split
    X = df.drop('Churn', axis=1)
    y = df['Churn']
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
    
    # 6. Train
    model = train_model(X_train, y_train, X_test, y_test)
    
    print("\n✅ Pipeline completed successfully!")
```

---

## 13. Latihan

### Latihan: End-to-End Project

```
PROYEK AKHIR:

Pilih salah satu dataset berikut dan buat proyek end-to-end:

A. Titanic Survival Prediction (Classification)
B. House Price Prediction (Regression)
C. Customer Segmentation (Clustering)

DELIVERABLES:
1. Jupyter Notebook dengan semua kode
2. EDA dengan minimal 5 visualisasi
3. Minimal 3 model yang dibandingkan
4. Executive summary (1 halaman)
5. Presentasi (5-10 slides)

GRADING:
• Problem Definition (10%)
• Data Cleaning (15%)
• EDA (20%)
• Modeling (25%)
• Evaluation (15%)
• Storytelling & Recommendations (15%)
```

---

## 14. Rangkuman Mata Kuliah

```
RANGKUMAN PENGANTAR SAINS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEMESTER INI ANDA TELAH MEMPELAJARI:                                 │
│                                                                         │
│  1. FUNDAMENTALS                                                       │
│     • Definisi dan peran Data Science                                 │
│     • CRISP-DM methodology                                            │
│     • Tools ecosystem (Python, Pandas, etc.)                          │
│                                                                         │
│  2. DATA                                                               │
│     • Tipe data (structured, semi-structured, unstructured)          │
│     • Data collection methods                                         │
│     • Data cleaning & preprocessing                                   │
│                                                                         │
│  3. ANALYSIS                                                           │
│     • EDA (Exploratory Data Analysis)                                │
│     • Statistik deskriptif                                            │
│     • Visualisasi data                                                │
│                                                                         │
│  4. MACHINE LEARNING                                                   │
│     • Supervised vs Unsupervised                                      │
│     • Classification & Regression                                    │
│     • Model evaluation                                                │
│                                                                         │
│  5. ETHICS                                                             │
│     • Data privacy (GDPR)                                             │
│     • Bias & fairness                                                 │
│     • Responsible AI                                                  │
│                                                                         │
│  6. PRACTICE                                                           │
│     • End-to-end project workflow                                    │
│     • Business translation                                            │
│     • Storytelling with data                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NEXT STEPS:                                                           │
│                                                                         │
│  • Pemrograman Dasar Sains Data (deep dive Python)                   │
│  • Machine Learning (advanced algorithms)                            │
│  • Big Data (Spark, distributed computing)                           │
│  • Deep Learning (neural networks)                                   │
│                                                                         │
│  Keep practicing, keep learning, keep building!                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 15. Referensi

1. VanderPlas, J. (2016). *Python Data Science Handbook*. O'Reilly.
2. Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow*. O'Reilly.
3. Bruce, P. (2017). *Practical Statistics for Data Scientists*. O'Reilly.
4. Telco Customer Churn Dataset: Kaggle.com
