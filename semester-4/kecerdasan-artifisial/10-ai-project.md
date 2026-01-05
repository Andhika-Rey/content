# AI Project dan Etika Kecerdasan Buatan
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** computer vision, image classification, object detection, image segmentation, opencv, cnn, yolo

## 1. Pendahuluan

Dokumen ini membahas aspek praktis dalam pengembangan proyek AI dari awal hingga deployment, serta aspek etika yang krusial dalam penerapan teknologi AI. Pemahaman kedua aspek ini penting untuk menjadi praktisi AI yang responsible.

```
┌─────────────────────────────────────────────────────────────┐
│                 AI PROJECT LIFECYCLE                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐                │
│   │ Problem  │──▶│   Data   │──▶│  Model   │                │
│   │ Define   │   │ Collect  │   │ Building │                │
│   └──────────┘   └──────────┘   └──────────┘                │
│        │                              │                      │
│        │                              ▼                      │
│        │         ┌──────────┐   ┌──────────┐                │
│        │         │ Deploy & │◀──│ Evaluate │                │
│        │         │ Monitor  │   │ & Tune   │                │
│        │         └──────────┘   └──────────┘                │
│        │              │                                      │
│        └──────────────┴───────▶ ITERATE                     │
│                                                              │
│   ┌────────────────────────────────────────────────────┐    │
│   │                    ETHICS                          │    │
│   │   Fairness │ Transparency │ Privacy │ Accountability│   │
│   └────────────────────────────────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Etika dalam Kecerdasan Buatan

### 2.1 Prinsip-Prinsip Etika AI

```
┌─────────────────────────────────────────────────────────────┐
│                 PRINSIP ETIKA AI                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌───────────────────┐    ┌───────────────────┐            │
│   │     FAIRNESS      │    │  TRANSPARENCY     │            │
│   │  ─────────────    │    │  ─────────────    │            │
│   │  Model tidak      │    │  Keputusan model  │            │
│   │  diskriminatif    │    │  dapat dijelaskan │            │
│   │  terhadap grup    │    │  (explainability) │            │
│   │  tertentu         │    │                   │            │
│   └───────────────────┘    └───────────────────┘            │
│                                                              │
│   ┌───────────────────┐    ┌───────────────────┐            │
│   │     PRIVACY       │    │ ACCOUNTABILITY    │            │
│   │  ─────────────    │    │  ─────────────    │            │
│   │  Melindungi data  │    │  Ada pihak yang   │            │
│   │  pribadi dan      │    │  bertanggung      │            │
│   │  privasi pengguna │    │  jawab atas       │            │
│   │                   │    │  keputusan AI     │            │
│   └───────────────────┘    └───────────────────┘            │
│                                                              │
│   ┌───────────────────┐    ┌───────────────────┐            │
│   │  BENEFICENCE      │    │ NON-MALEFICENCE   │            │
│   │  ─────────────    │    │  ─────────────    │            │
│   │  AI harus memberi │    │  AI tidak boleh   │            │
│   │  manfaat bagi     │    │  menyebabkan      │            │
│   │  manusia          │    │  kerugian         │            │
│   └───────────────────┘    └───────────────────┘            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Bias dalam AI

Bias dapat muncul dari berbagai sumber dalam pipeline ML:

```
┌─────────────────────────────────────────────────────────────┐
│                  SOURCES OF BIAS                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   1. DATA BIAS                                               │
│      ┌────────────────────────────────────────────────────┐ │
│      │ • Historical bias: Data mencerminkan bias masa     │ │
│      │   lalu                                             │ │
│      │ • Sample bias: Data tidak representatif            │ │
│      │ • Label bias: Annotator memiliki bias              │ │
│      │ • Measurement bias: Cara pengumpulan data bias     │ │
│      └────────────────────────────────────────────────────┘ │
│                                                              │
│   2. ALGORITHM BIAS                                          │
│      ┌────────────────────────────────────────────────────┐ │
│      │ • Feature selection yang tidak tepat               │ │
│      │ • Optimisasi metrik yang tidak sesuai             │ │
│      │ • Proxy variables yang mengandung bias            │ │
│      └────────────────────────────────────────────────────┘ │
│                                                              │
│   3. DEPLOYMENT BIAS                                         │
│      ┌────────────────────────────────────────────────────┐ │
│      │ • Model digunakan di konteks yang berbeda         │ │
│      │ • Feedback loop yang memperkuat bias              │ │
│      │ • Kurangnya monitoring terhadap fairness          │ │
│      └────────────────────────────────────────────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Mengukur dan Memitigasi Bias

```python
# pip install fairlearn aif360

from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import confusion_matrix
import numpy as np
import pandas as pd

# Simulasi data dengan protected attribute (gender)
np.random.seed(42)
n_samples = 1000

# Generate features
X = np.random.randn(n_samples, 10)

# Protected attribute: gender (0 = female, 1 = male)
gender = np.random.choice([0, 1], size=n_samples)

# Bias: probability of positive outcome higher for male
prob_positive = np.where(gender == 1, 0.7, 0.3)
y = np.random.binomial(1, prob_positive)

# Create dataframe
data = pd.DataFrame(X, columns=[f'feature_{i}' for i in range(10)])
data['gender'] = gender
data['outcome'] = y

print("Distribution of outcomes by gender:")
print(data.groupby('gender')['outcome'].mean())
```

#### Fairness Metrics

```python
def calculate_fairness_metrics(y_true, y_pred, protected_attr):
    """
    Menghitung berbagai fairness metrics
    """
    # Split berdasarkan protected attribute
    mask_group0 = protected_attr == 0
    mask_group1 = protected_attr == 1
    
    # Positive rate per group
    pos_rate_group0 = y_pred[mask_group0].mean()
    pos_rate_group1 = y_pred[mask_group1].mean()
    
    # Demographic Parity (Statistical Parity)
    demographic_parity = pos_rate_group0 / pos_rate_group1 if pos_rate_group1 > 0 else np.inf
    
    # True Positive Rate per group (Equal Opportunity)
    tpr_group0 = y_pred[(mask_group0) & (y_true == 1)].mean()
    tpr_group1 = y_pred[(mask_group1) & (y_true == 1)].mean()
    
    equalized_odds = tpr_group0 / tpr_group1 if tpr_group1 > 0 else np.inf
    
    results = {
        'Positive Rate (Group 0)': pos_rate_group0,
        'Positive Rate (Group 1)': pos_rate_group1,
        'Demographic Parity Ratio': demographic_parity,
        'TPR (Group 0)': tpr_group0,
        'TPR (Group 1)': tpr_group1,
        'Equalized Odds Ratio': equalized_odds
    }
    
    return results

# Train model
X_features = data.drop(['gender', 'outcome'], axis=1).values
y_labels = data['outcome'].values
protected = data['gender'].values

X_train, X_test, y_train, y_test, prot_train, prot_test = train_test_split(
    X_features, y_labels, protected, test_size=0.2, random_state=42
)

model = RandomForestClassifier(random_state=42)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

# Calculate fairness
fairness = calculate_fairness_metrics(y_test, y_pred, prot_test)
for metric, value in fairness.items():
    print(f"{metric}: {value:.4f}")
```

#### Menggunakan Fairlearn

```python
from fairlearn.metrics import MetricFrame, selection_rate, false_positive_rate
from fairlearn.reductions import ExponentiatedGradient, DemographicParity

# Metrik dengan Fairlearn
metric_frame = MetricFrame(
    metrics={
        'selection_rate': selection_rate,
        'accuracy': lambda y, yp: (y == yp).mean(),
    },
    y_true=y_test,
    y_pred=y_pred,
    sensitive_features=prot_test
)

print("Metrics by group:")
print(metric_frame.by_group)

# Mitigasi dengan ExponentiatedGradient
mitigator = ExponentiatedGradient(
    estimator=RandomForestClassifier(random_state=42),
    constraints=DemographicParity()
)

mitigator.fit(X_train, y_train, sensitive_features=prot_train)
y_pred_fair = mitigator.predict(X_test)

# Bandingkan fairness setelah mitigasi
print("\nAfter Mitigation:")
fairness_after = calculate_fairness_metrics(y_test, y_pred_fair, prot_test)
for metric, value in fairness_after.items():
    print(f"{metric}: {value:.4f}")
```

### 2.4 Explainability dan Interpretability

#### Using SHAP (SHapley Additive exPlanations)

```python
# pip install shap

import shap

# Train model untuk explainability
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Create explainer
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)

# Summary plot
shap.summary_plot(shap_values[1], X_test, 
                  feature_names=[f'feature_{i}' for i in range(10)])

# Force plot untuk single prediction
shap.force_plot(explainer.expected_value[1], 
                shap_values[1][0], 
                X_test[0])
```

#### Using LIME (Local Interpretable Model-agnostic Explanations)

```python
# pip install lime

from lime.lime_tabular import LimeTabularExplainer

# Create LIME explainer
explainer = LimeTabularExplainer(
    X_train,
    feature_names=[f'feature_{i}' for i in range(10)],
    class_names=['Negative', 'Positive'],
    mode='classification'
)

# Explain single prediction
idx = 0
exp = explainer.explain_instance(
    X_test[idx],
    model.predict_proba,
    num_features=5
)

# Show explanation
exp.show_in_notebook()
# atau
exp.as_list()
```

---

## 3. Privacy dalam AI

### 3.1 Teknik Privacy-Preserving ML

```
┌─────────────────────────────────────────────────────────────┐
│              PRIVACY-PRESERVING TECHNIQUES                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌───────────────────────────────────────────────────────┐ │
│   │                 DIFFERENTIAL PRIVACY                   │ │
│   │                                                        │ │
│   │   Data ──▶ [Add Noise] ──▶ Model Training             │ │
│   │                                                        │ │
│   │   Menjamin output tidak mengungkap informasi          │ │
│   │   individual dalam dataset                            │ │
│   └───────────────────────────────────────────────────────┘ │
│                                                              │
│   ┌───────────────────────────────────────────────────────┐ │
│   │                 FEDERATED LEARNING                     │ │
│   │                                                        │ │
│   │   Device 1 ──┐                                        │ │
│   │   Device 2 ──┼──▶ [Aggregate Models] ──▶ Global Model  │ │
│   │   Device 3 ──┘                                        │ │
│   │                                                        │ │
│   │   Data tetap di perangkat, hanya model yang dikirim   │ │
│   └───────────────────────────────────────────────────────┘ │
│                                                              │
│   ┌───────────────────────────────────────────────────────┐ │
│   │               SECURE MULTI-PARTY COMPUTATION           │ │
│   │                                                        │ │
│   │   Beberapa pihak berkolaborasi tanpa mengungkap       │ │
│   │   data masing-masing                                  │ │
│   └───────────────────────────────────────────────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Differential Privacy

```python
# pip install diffprivlib

from diffprivlib.models import GaussianNB, LogisticRegression
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split

# Load data
iris = load_iris()
X, y = iris.data, iris.target
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Standard model
from sklearn.naive_bayes import GaussianNB as SklearnGNB
standard_model = SklearnGNB()
standard_model.fit(X_train, y_train)
print(f"Standard GaussianNB Accuracy: {standard_model.score(X_test, y_test):.4f}")

# Differentially private model
epsilon = 1.0  # Privacy budget (smaller = more privacy, less accuracy)
dp_model = GaussianNB(epsilon=epsilon)
dp_model.fit(X_train, y_train)
print(f"DP GaussianNB (ε={epsilon}) Accuracy: {dp_model.score(X_test, y_test):.4f}")

# Demonstrasi trade-off privacy vs accuracy
for eps in [0.1, 0.5, 1.0, 5.0, 10.0]:
    dp_model = GaussianNB(epsilon=eps)
    dp_model.fit(X_train, y_train)
    acc = dp_model.score(X_test, y_test)
    print(f"ε = {eps:5.1f} → Accuracy: {acc:.4f}")
```

---

## 4. Project Development Workflow

### 4.1 Problem Definition

```python
# Template Project Definition

project_config = {
    "name": "Customer Churn Prediction",
    "objective": "Memprediksi customer yang akan churn untuk retention campaign",
    "success_metrics": {
        "primary": "Recall >= 0.80 (catch most churners)",
        "secondary": "Precision >= 0.60 (minimize false alarms)",
        "business": "Reduce churn rate by 15%"
    },
    "constraints": {
        "latency": "< 100ms per prediction",
        "privacy": "No direct PII in features",
        "fairness": "Equal opportunity across customer segments"
    },
    "stakeholders": ["Marketing Team", "Data Science", "Engineering"],
    "timeline": "3 months",
    "data_sources": ["CRM", "Transaction Database", "Support Tickets"]
}
```

### 4.2 Data Collection dan Preparation

```python
import pandas as pd
import numpy as np
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.impute import SimpleImputer

class DataPipeline:
    """
    Pipeline untuk data preparation
    """
    
    def __init__(self):
        self.numerical_imputer = SimpleImputer(strategy='median')
        self.categorical_imputer = SimpleImputer(strategy='most_frequent')
        self.scaler = StandardScaler()
        self.label_encoders = {}
        self.fitted = False
    
    def fit(self, df, numerical_cols, categorical_cols, target_col=None):
        """Fit the pipeline on training data"""
        # Fit numerical imputer dan scaler
        if numerical_cols:
            self.numerical_imputer.fit(df[numerical_cols])
            self.scaler.fit(self.numerical_imputer.transform(df[numerical_cols]))
        
        # Fit categorical imputer dan encoders
        if categorical_cols:
            self.categorical_imputer.fit(df[categorical_cols])
            for col in categorical_cols:
                le = LabelEncoder()
                le.fit(df[col].astype(str))
                self.label_encoders[col] = le
        
        self.numerical_cols = numerical_cols
        self.categorical_cols = categorical_cols
        self.fitted = True
        
        return self
    
    def transform(self, df):
        """Transform data using fitted pipeline"""
        if not self.fitted:
            raise ValueError("Pipeline has not been fitted yet")
        
        df_transformed = df.copy()
        
        # Transform numerical
        if self.numerical_cols:
            num_imputed = self.numerical_imputer.transform(df[self.numerical_cols])
            num_scaled = self.scaler.transform(num_imputed)
            df_transformed[self.numerical_cols] = num_scaled
        
        # Transform categorical
        if self.categorical_cols:
            for col in self.categorical_cols:
                df_transformed[col] = df[col].astype(str)
                # Handle unseen categories
                known_classes = set(self.label_encoders[col].classes_)
                df_transformed[col] = df_transformed[col].apply(
                    lambda x: x if x in known_classes else 'unknown'
                )
                # Add 'unknown' to classes if not present
                if 'unknown' not in self.label_encoders[col].classes_:
                    self.label_encoders[col].classes_ = np.append(
                        self.label_encoders[col].classes_, 'unknown'
                    )
                df_transformed[col] = self.label_encoders[col].transform(df_transformed[col])
        
        return df_transformed
    
    def fit_transform(self, df, numerical_cols, categorical_cols, target_col=None):
        """Fit and transform in one step"""
        self.fit(df, numerical_cols, categorical_cols, target_col)
        return self.transform(df)

# Contoh penggunaan
# pipeline = DataPipeline()
# X_train = pipeline.fit_transform(train_df, num_cols, cat_cols)
# X_test = pipeline.transform(test_df)
```

### 4.3 Exploratory Data Analysis (EDA)

```python
import matplotlib.pyplot as plt
import seaborn as sns

class EDAReport:
    """
    Automated EDA Report Generator
    """
    
    def __init__(self, df, target_col=None):
        self.df = df
        self.target_col = target_col
        
    def basic_info(self):
        """Informasi dasar dataset"""
        print("=" * 60)
        print("DATASET OVERVIEW")
        print("=" * 60)
        print(f"Shape: {self.df.shape}")
        print(f"Memory Usage: {self.df.memory_usage(deep=True).sum() / 1024**2:.2f} MB")
        print(f"\nColumn Types:")
        print(self.df.dtypes.value_counts())
        
    def missing_analysis(self):
        """Analisis missing values"""
        print("\n" + "=" * 60)
        print("MISSING VALUES ANALYSIS")
        print("=" * 60)
        missing = self.df.isnull().sum()
        missing_pct = (missing / len(self.df)) * 100
        missing_df = pd.DataFrame({
            'Missing': missing,
            'Percentage': missing_pct
        })
        missing_df = missing_df[missing_df['Missing'] > 0].sort_values('Missing', ascending=False)
        if len(missing_df) > 0:
            print(missing_df)
        else:
            print("No missing values found!")
            
    def numerical_summary(self):
        """Statistik deskriptif untuk numerical columns"""
        print("\n" + "=" * 60)
        print("NUMERICAL SUMMARY")
        print("=" * 60)
        print(self.df.describe())
        
    def categorical_summary(self):
        """Summary untuk categorical columns"""
        print("\n" + "=" * 60)
        print("CATEGORICAL SUMMARY")
        print("=" * 60)
        cat_cols = self.df.select_dtypes(include=['object', 'category']).columns
        for col in cat_cols:
            print(f"\n{col}:")
            print(self.df[col].value_counts().head(10))
            
    def target_distribution(self):
        """Distribusi target variable"""
        if self.target_col:
            print("\n" + "=" * 60)
            print("TARGET DISTRIBUTION")
            print("=" * 60)
            print(self.df[self.target_col].value_counts(normalize=True))
            
    def correlation_matrix(self, figsize=(12, 10)):
        """Plot correlation matrix"""
        num_cols = self.df.select_dtypes(include=[np.number]).columns
        if len(num_cols) > 1:
            plt.figure(figsize=figsize)
            corr = self.df[num_cols].corr()
            mask = np.triu(np.ones_like(corr, dtype=bool))
            sns.heatmap(corr, mask=mask, annot=True, cmap='coolwarm', 
                       center=0, fmt='.2f', square=True)
            plt.title('Correlation Matrix')
            plt.tight_layout()
            plt.show()
            
    def generate_full_report(self):
        """Generate complete EDA report"""
        self.basic_info()
        self.missing_analysis()
        self.numerical_summary()
        self.categorical_summary()
        self.target_distribution()
        self.correlation_matrix()

# Contoh penggunaan
# eda = EDAReport(df, target_col='churn')
# eda.generate_full_report()
```

### 4.4 Model Training Framework

```python
from sklearn.model_selection import cross_val_score, GridSearchCV
from sklearn.metrics import classification_report
import joblib
import json
from datetime import datetime

class ModelExperiment:
    """
    Framework untuk eksperimen model
    """
    
    def __init__(self, experiment_name, save_dir='experiments'):
        self.experiment_name = experiment_name
        self.save_dir = save_dir
        self.results = []
        self.best_model = None
        self.best_score = 0
        
    def train_and_evaluate(self, model, X_train, y_train, X_test, y_test, 
                          model_name, cv=5):
        """Train model and evaluate"""
        start_time = datetime.now()
        
        # Cross-validation
        cv_scores = cross_val_score(model, X_train, y_train, cv=cv, scoring='f1')
        
        # Train
        model.fit(X_train, y_train)
        
        # Predict
        y_pred = model.predict(X_test)
        
        # Metrics
        from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
        
        result = {
            'model_name': model_name,
            'cv_mean': cv_scores.mean(),
            'cv_std': cv_scores.std(),
            'test_accuracy': accuracy_score(y_test, y_pred),
            'test_precision': precision_score(y_test, y_pred, average='weighted'),
            'test_recall': recall_score(y_test, y_pred, average='weighted'),
            'test_f1': f1_score(y_test, y_pred, average='weighted'),
            'training_time': (datetime.now() - start_time).total_seconds()
        }
        
        self.results.append(result)
        
        # Track best model
        if result['test_f1'] > self.best_score:
            self.best_score = result['test_f1']
            self.best_model = model
            self.best_model_name = model_name
        
        print(f"\n{model_name}:")
        print(f"  CV Score: {result['cv_mean']:.4f} ± {result['cv_std']:.4f}")
        print(f"  Test F1:  {result['test_f1']:.4f}")
        
        return result
    
    def compare_models(self):
        """Bandingkan semua model yang sudah ditraining"""
        df_results = pd.DataFrame(self.results)
        df_results = df_results.sort_values('test_f1', ascending=False)
        
        print("\n" + "=" * 60)
        print("MODEL COMPARISON")
        print("=" * 60)
        print(df_results[['model_name', 'cv_mean', 'test_f1', 'training_time']])
        
        # Visualization
        plt.figure(figsize=(10, 6))
        plt.barh(df_results['model_name'], df_results['test_f1'], 
                alpha=0.7, color='steelblue')
        plt.xlabel('F1 Score')
        plt.title('Model Comparison')
        plt.xlim([0, 1])
        plt.grid(True, alpha=0.3, axis='x')
        plt.tight_layout()
        plt.show()
        
        return df_results
    
    def save_best_model(self, filepath=None):
        """Simpan model terbaik"""
        if filepath is None:
            filepath = f"{self.save_dir}/{self.experiment_name}_best_model.joblib"
        
        joblib.dump(self.best_model, filepath)
        
        # Save metadata
        metadata = {
            'experiment_name': self.experiment_name,
            'model_name': self.best_model_name,
            'best_score': self.best_score,
            'timestamp': datetime.now().isoformat()
        }
        
        with open(filepath.replace('.joblib', '_metadata.json'), 'w') as f:
            json.dump(metadata, f, indent=2)
        
        print(f"Model saved to {filepath}")

# Contoh penggunaan
"""
experiment = ModelExperiment('churn_prediction')

from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.svm import SVC

models = [
    (LogisticRegression(max_iter=200), 'Logistic Regression'),
    (RandomForestClassifier(n_estimators=100), 'Random Forest'),
    (GradientBoostingClassifier(n_estimators=100), 'Gradient Boosting'),
]

for model, name in models:
    experiment.train_and_evaluate(model, X_train, y_train, X_test, y_test, name)

experiment.compare_models()
experiment.save_best_model()
"""
```

---

## 5. MLOps dan Model Deployment

### 5.1 Model Versioning dengan MLflow

```python
# pip install mlflow

import mlflow
import mlflow.sklearn
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score, f1_score

# Set experiment
mlflow.set_experiment("churn_prediction")

# Start run
with mlflow.start_run(run_name="random_forest_v1"):
    # Log parameters
    params = {
        'n_estimators': 100,
        'max_depth': 10,
        'min_samples_split': 5
    }
    mlflow.log_params(params)
    
    # Train model
    model = RandomForestClassifier(**params, random_state=42)
    model.fit(X_train, y_train)
    
    # Evaluate
    y_pred = model.predict(X_test)
    
    # Log metrics
    metrics = {
        'accuracy': accuracy_score(y_test, y_pred),
        'f1_score': f1_score(y_test, y_pred, average='weighted')
    }
    mlflow.log_metrics(metrics)
    
    # Log model
    mlflow.sklearn.log_model(model, "model")
    
    print(f"Run ID: {mlflow.active_run().info.run_id}")
    print(f"Metrics: {metrics}")
```

### 5.2 Simple REST API dengan FastAPI

```python
# pip install fastapi uvicorn

# File: app.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import joblib
import numpy as np

app = FastAPI(title="ML Prediction API")

# Load model
model = joblib.load("model.joblib")

class PredictionInput(BaseModel):
    features: list[float]
    
class PredictionOutput(BaseModel):
    prediction: int
    probability: list[float]

@app.get("/")
def root():
    return {"message": "ML Prediction API is running"}

@app.get("/health")
def health():
    return {"status": "healthy"}

@app.post("/predict", response_model=PredictionOutput)
def predict(input_data: PredictionInput):
    try:
        features = np.array(input_data.features).reshape(1, -1)
        prediction = model.predict(features)[0]
        probability = model.predict_proba(features)[0].tolist()
        
        return PredictionOutput(
            prediction=int(prediction),
            probability=probability
        )
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

# Run: uvicorn app:app --reload
```

### 5.3 Docker Container

```dockerfile
# Dockerfile
FROM python:3.9-slim

WORKDIR /app

# Copy requirements
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

```text
# requirements.txt
fastapi==0.100.0
uvicorn==0.22.0
scikit-learn==1.3.0
numpy==1.24.0
joblib==1.3.0
```

```bash
# Build dan run
docker build -t ml-api .
docker run -p 8000:8000 ml-api
```

### 5.4 Model Monitoring

```python
# Contoh monitoring script

import numpy as np
from datetime import datetime
from collections import deque

class ModelMonitor:
    """
    Monitor model performance in production
    """
    
    def __init__(self, model, window_size=1000):
        self.model = model
        self.window_size = window_size
        self.predictions = deque(maxlen=window_size)
        self.ground_truth = deque(maxlen=window_size)
        self.features_history = deque(maxlen=window_size)
        self.alerts = []
        
    def log_prediction(self, features, prediction, actual=None):
        """Log prediction untuk monitoring"""
        self.predictions.append(prediction)
        self.features_history.append(features)
        
        if actual is not None:
            self.ground_truth.append(actual)
    
    def check_data_drift(self, baseline_stats):
        """Deteksi data drift menggunakan statistical tests"""
        if len(self.features_history) < 100:
            return None
            
        current_data = np.array(list(self.features_history))
        current_means = current_data.mean(axis=0)
        current_stds = current_data.std(axis=0)
        
        # Simple drift detection: compare means
        drift_scores = np.abs(current_means - baseline_stats['mean']) / baseline_stats['std']
        
        # Alert if drift score > 2 (2 standard deviations)
        drifted_features = np.where(drift_scores > 2)[0]
        
        if len(drifted_features) > 0:
            alert = {
                'type': 'data_drift',
                'timestamp': datetime.now().isoformat(),
                'drifted_features': drifted_features.tolist(),
                'drift_scores': drift_scores[drifted_features].tolist()
            }
            self.alerts.append(alert)
            return alert
        
        return None
    
    def check_prediction_drift(self, baseline_distribution):
        """Deteksi perubahan distribusi prediksi"""
        if len(self.predictions) < 100:
            return None
        
        current_distribution = np.mean(list(self.predictions))
        drift = abs(current_distribution - baseline_distribution)
        
        if drift > 0.1:  # threshold 10%
            alert = {
                'type': 'prediction_drift',
                'timestamp': datetime.now().isoformat(),
                'current_rate': current_distribution,
                'baseline_rate': baseline_distribution,
                'drift': drift
            }
            self.alerts.append(alert)
            return alert
        
        return None
    
    def calculate_performance(self):
        """Hitung performance metrics"""
        if len(self.ground_truth) < 50:
            return None
        
        predictions = np.array(list(self.predictions))
        actuals = np.array(list(self.ground_truth))
        
        accuracy = (predictions == actuals).mean()
        
        return {
            'accuracy': accuracy,
            'sample_size': len(predictions),
            'timestamp': datetime.now().isoformat()
        }

# Contoh penggunaan
# monitor = ModelMonitor(model)
# 
# for features, actual in streaming_data:
#     prediction = model.predict(features)
#     monitor.log_prediction(features, prediction, actual)
#     
#     # Check for issues
#     data_drift = monitor.check_data_drift(baseline_stats)
#     if data_drift:
#         send_alert(data_drift)
```

---

## 6. End-to-End Project Example

### 6.1 Complete Churn Prediction Project

```python
"""
End-to-End Customer Churn Prediction Project
"""

import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix, roc_auc_score
import warnings
warnings.filterwarnings('ignore')

# ============================================================
# STEP 1: LOAD DATA
# ============================================================
print("=" * 60)
print("STEP 1: LOADING DATA")
print("=" * 60)

# Generate synthetic data untuk contoh
np.random.seed(42)
n_samples = 5000

data = pd.DataFrame({
    'customer_id': range(n_samples),
    'tenure': np.random.randint(1, 72, n_samples),
    'monthly_charges': np.random.uniform(20, 120, n_samples),
    'total_charges': np.random.uniform(100, 8000, n_samples),
    'contract': np.random.choice(['Month-to-month', 'One year', 'Two year'], n_samples),
    'payment_method': np.random.choice(['Credit card', 'Bank transfer', 'Electronic check'], n_samples),
    'num_support_tickets': np.random.randint(0, 10, n_samples),
    'online_security': np.random.choice(['Yes', 'No'], n_samples),
    'churn': np.random.choice([0, 1], n_samples, p=[0.73, 0.27])
})

print(f"Dataset shape: {data.shape}")
print(f"Churn rate: {data['churn'].mean():.2%}")

# ============================================================
# STEP 2: EXPLORATORY DATA ANALYSIS
# ============================================================
print("\n" + "=" * 60)
print("STEP 2: EXPLORATORY DATA ANALYSIS")
print("=" * 60)

print("\nBasic Statistics:")
print(data.describe())

print("\nChurn by Contract Type:")
print(data.groupby('contract')['churn'].mean())

# ============================================================
# STEP 3: DATA PREPARATION
# ============================================================
print("\n" + "=" * 60)
print("STEP 3: DATA PREPARATION")
print("=" * 60)

# Separate features and target
feature_cols = ['tenure', 'monthly_charges', 'total_charges', 
                'contract', 'payment_method', 'num_support_tickets', 
                'online_security']
target_col = 'churn'

X = data[feature_cols].copy()
y = data[target_col].copy()

# Encode categorical variables
categorical_cols = ['contract', 'payment_method', 'online_security']
label_encoders = {}

for col in categorical_cols:
    le = LabelEncoder()
    X[col] = le.fit_transform(X[col])
    label_encoders[col] = le

print("Encoded features:")
print(X.head())

# Train-test split
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# Scale numerical features
numerical_cols = ['tenure', 'monthly_charges', 'total_charges', 'num_support_tickets']
scaler = StandardScaler()
X_train[numerical_cols] = scaler.fit_transform(X_train[numerical_cols])
X_test[numerical_cols] = scaler.transform(X_test[numerical_cols])

print(f"\nTraining set: {X_train.shape[0]} samples")
print(f"Test set: {X_test.shape[0]} samples")

# ============================================================
# STEP 4: MODEL TRAINING
# ============================================================
print("\n" + "=" * 60)
print("STEP 4: MODEL TRAINING")
print("=" * 60)

models = {
    'Logistic Regression': LogisticRegression(max_iter=200, random_state=42),
    'Random Forest': RandomForestClassifier(n_estimators=100, random_state=42),
    'Gradient Boosting': GradientBoostingClassifier(n_estimators=100, random_state=42)
}

results = {}
best_model = None
best_score = 0

for name, model in models.items():
    # Cross-validation
    cv_scores = cross_val_score(model, X_train, y_train, cv=5, scoring='roc_auc')
    
    # Train
    model.fit(X_train, y_train)
    
    # Evaluate
    y_pred = model.predict(X_test)
    y_prob = model.predict_proba(X_test)[:, 1]
    
    test_auc = roc_auc_score(y_test, y_prob)
    
    results[name] = {
        'cv_auc_mean': cv_scores.mean(),
        'cv_auc_std': cv_scores.std(),
        'test_auc': test_auc
    }
    
    print(f"\n{name}:")
    print(f"  CV AUC: {cv_scores.mean():.4f} ± {cv_scores.std():.4f}")
    print(f"  Test AUC: {test_auc:.4f}")
    
    if test_auc > best_score:
        best_score = test_auc
        best_model = model
        best_model_name = name

# ============================================================
# STEP 5: MODEL EVALUATION
# ============================================================
print("\n" + "=" * 60)
print("STEP 5: DETAILED EVALUATION - " + best_model_name)
print("=" * 60)

y_pred = best_model.predict(X_test)
y_prob = best_model.predict_proba(X_test)[:, 1]

print("\nClassification Report:")
print(classification_report(y_test, y_pred))

print("\nConfusion Matrix:")
print(confusion_matrix(y_test, y_pred))

# Feature importance (for tree-based models)
if hasattr(best_model, 'feature_importances_'):
    print("\nFeature Importance:")
    importance_df = pd.DataFrame({
        'feature': feature_cols,
        'importance': best_model.feature_importances_
    }).sort_values('importance', ascending=False)
    print(importance_df)

# ============================================================
# STEP 6: SAVE MODEL
# ============================================================
print("\n" + "=" * 60)
print("STEP 6: SAVING MODEL")
print("=" * 60)

import joblib

# Save model
joblib.dump(best_model, 'churn_model.joblib')

# Save preprocessing objects
preprocessing = {
    'label_encoders': label_encoders,
    'scaler': scaler,
    'feature_cols': feature_cols,
    'numerical_cols': numerical_cols,
    'categorical_cols': categorical_cols
}
joblib.dump(preprocessing, 'preprocessing.joblib')

print("Model and preprocessing saved successfully!")

# ============================================================
# STEP 7: INFERENCE EXAMPLE
# ============================================================
print("\n" + "=" * 60)
print("STEP 7: INFERENCE EXAMPLE")
print("=" * 60)

def predict_churn(customer_data, model_path='churn_model.joblib', 
                  preprocessing_path='preprocessing.joblib'):
    """
    Predict churn untuk customer baru
    """
    # Load model dan preprocessing
    model = joblib.load(model_path)
    prep = joblib.load(preprocessing_path)
    
    # Prepare input
    df = pd.DataFrame([customer_data])
    
    # Encode categorical
    for col in prep['categorical_cols']:
        df[col] = prep['label_encoders'][col].transform(df[col])
    
    # Scale numerical
    df[prep['numerical_cols']] = prep['scaler'].transform(df[prep['numerical_cols']])
    
    # Predict
    X = df[prep['feature_cols']]
    prediction = model.predict(X)[0]
    probability = model.predict_proba(X)[0]
    
    return {
        'will_churn': bool(prediction),
        'churn_probability': float(probability[1]),
        'stay_probability': float(probability[0])
    }

# Contoh prediksi
new_customer = {
    'tenure': 12,
    'monthly_charges': 75.5,
    'total_charges': 900.0,
    'contract': 'Month-to-month',
    'payment_method': 'Electronic check',
    'num_support_tickets': 3,
    'online_security': 'No'
}

result = predict_churn(new_customer)
print(f"\nPrediction for new customer:")
print(f"  Will Churn: {result['will_churn']}")
print(f"  Churn Probability: {result['churn_probability']:.2%}")

print("\n" + "=" * 60)
print("PROJECT COMPLETED SUCCESSFULLY!")
print("=" * 60)
```

---

## 7. Ringkasan

### 7.1 AI Ethics Checklist

| Aspek | Pertanyaan Kunci | Tindakan |
|-------|------------------|----------|
| **Fairness** | Apakah model memberikan hasil yang adil untuk semua grup? | Ukur fairness metrics, gunakan mitigation techniques |
| **Privacy** | Apakah data personal dilindungi? | Gunakan differential privacy, anonymization |
| **Transparency** | Bisakah keputusan model dijelaskan? | Gunakan SHAP, LIME untuk explainability |
| **Accountability** | Siapa bertanggung jawab jika ada kesalahan? | Dokumentasi, audit trail |
| **Consent** | Apakah pengguna data telah memberikan persetujuan? | Implementasi consent management |

### 7.2 Project Development Checklist

```
┌─────────────────────────────────────────────────────────────┐
│                 AI PROJECT CHECKLIST                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   □ Problem definition jelas dengan success metrics          │
│   □ Data collection dengan memperhatikan privacy             │
│   □ EDA lengkap untuk memahami data                          │
│   □ Data preprocessing dan feature engineering               │
│   □ Multiple model comparison                                │
│   □ Hyperparameter tuning                                    │
│   □ Evaluasi dengan metrik yang tepat                        │
│   □ Fairness dan bias assessment                             │
│   □ Model interpretability                                   │
│   □ Model versioning dan documentation                       │
│   □ Deployment pipeline                                      │
│   □ Monitoring dan alerting                                  │
│   □ Retraining strategy                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 8. Referensi dan Bacaan Lanjutan

1. **Fairness in Machine Learning**
   - Fairlearn Documentation: https://fairlearn.org/
   - AI Fairness 360 (IBM): https://aif360.mybluemix.net/

2. **Explainability**
   - SHAP: https://shap.readthedocs.io/
   - LIME: https://github.com/marcotcr/lime

3. **MLOps**
   - MLflow: https://mlflow.org/
   - DVC: https://dvc.org/

4. **AI Ethics Guidelines**
   - IEEE Ethics Guidelines
   - EU AI Act
   - Google AI Principles

---

*Dokumen ini merupakan bagian akhir dari materi Kecerdasan Artifisial untuk Sains Data*
*Selamat menyelesaikan perkuliahan ini dan sukses dalam menerapkan AI secara etis!*
