# Model Evaluation dan Validasi
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** computer vision, image classification, object detection, image segmentation, opencv, cnn, yolo

## 1. Pendahuluan

Model evaluation adalah proses kritis dalam machine learning untuk mengukur seberapa baik model yang dibangun dapat melakukan prediksi pada data baru. Evaluasi yang tepat memastikan model dapat digeneralisasi dengan baik dan tidak hanya menghafal data training.

```
┌─────────────────────────────────────────────────────────────┐
│                    ML WORKFLOW                               │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐ │
│   │   Data   │──▶│  Model   │──▶│ Evaluate │──▶│  Deploy  │ │
│   │ Prepare  │   │ Training │   │  Model   │   │  Model   │ │
│   └──────────┘   └──────────┘   └──────────┘   └──────────┘ │
│                                       │                      │
│                                       ▼                      │
│                              ┌────────────────┐              │
│                              │ Metrics:       │              │
│                              │ • Accuracy     │              │
│                              │ • Precision    │              │
│                              │ • Recall       │              │
│                              │ • F1-Score     │              │
│                              │ • AUC-ROC      │              │
│                              │ • MSE/RMSE     │              │
│                              └────────────────┘              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Train-Test Split dan Cross-Validation

### 2.1 Train-Test Split

Pembagian data menjadi set training dan testing adalah langkah fundamental.

```python
from sklearn.model_selection import train_test_split
from sklearn.datasets import load_iris
import numpy as np

# Load dataset
iris = load_iris()
X, y = iris.data, iris.target

# Split data (80% training, 20% testing)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, 
    test_size=0.2, 
    random_state=42,
    stratify=y  # Menjaga proporsi kelas
)

print(f"Training set: {X_train.shape[0]} samples")
print(f"Testing set: {X_test.shape[0]} samples")
```

### 2.2 K-Fold Cross-Validation

```
┌─────────────────────────────────────────────────────────────┐
│                   5-FOLD CROSS-VALIDATION                    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Fold 1: [TEST][Train][Train][Train][Train] → Score 1      │
│   Fold 2: [Train][TEST][Train][Train][Train] → Score 2      │
│   Fold 3: [Train][Train][TEST][Train][Train] → Score 3      │
│   Fold 4: [Train][Train][Train][TEST][Train] → Score 4      │
│   Fold 5: [Train][Train][Train][Train][TEST] → Score 5      │
│                                                              │
│   Final Score = Mean(Score 1, 2, 3, 4, 5) ± Std             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```python
from sklearn.model_selection import cross_val_score, KFold
from sklearn.ensemble import RandomForestClassifier

# Inisialisasi model
model = RandomForestClassifier(n_estimators=100, random_state=42)

# K-Fold Cross-Validation
kfold = KFold(n_splits=5, shuffle=True, random_state=42)

# Hitung cross-validation scores
cv_scores = cross_val_score(model, X, y, cv=kfold, scoring='accuracy')

print(f"CV Scores: {cv_scores}")
print(f"Mean Accuracy: {cv_scores.mean():.4f} ± {cv_scores.std():.4f}")
```

### 2.3 Stratified K-Fold

Untuk data dengan distribusi kelas yang tidak seimbang:

```python
from sklearn.model_selection import StratifiedKFold

# Stratified K-Fold menjaga proporsi kelas
stratified_kfold = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)

cv_scores = cross_val_score(model, X, y, cv=stratified_kfold, scoring='accuracy')
print(f"Stratified CV Mean: {cv_scores.mean():.4f}")
```

### 2.4 Leave-One-Out Cross-Validation (LOOCV)

```python
from sklearn.model_selection import LeaveOneOut

loo = LeaveOneOut()
cv_scores = cross_val_score(model, X, y, cv=loo, scoring='accuracy')
print(f"LOOCV Accuracy: {cv_scores.mean():.4f}")
```

---

## 3. Metrik Evaluasi untuk Klasifikasi

### 3.1 Confusion Matrix

```
┌─────────────────────────────────────────────────────────────┐
│                    CONFUSION MATRIX                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│                        Predicted                             │
│                    ┌─────────┬─────────┐                     │
│                    │ Positive│ Negative│                     │
│         ┌──────────┼─────────┼─────────┤                     │
│         │ Positive │   TP    │   FN    │ Actual Positive     │
│  Actual ├──────────┼─────────┼─────────┤                     │
│         │ Negative │   FP    │   TN    │ Actual Negative     │
│         └──────────┴─────────┴─────────┘                     │
│                                                              │
│   TP = True Positive   (Correctly predicted positive)        │
│   TN = True Negative   (Correctly predicted negative)        │
│   FP = False Positive  (Type I Error - False alarm)          │
│   FN = False Negative  (Type II Error - Missed detection)    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```python
from sklearn.metrics import confusion_matrix, classification_report
from sklearn.linear_model import LogisticRegression
import seaborn as sns
import matplotlib.pyplot as plt

# Train model
model = LogisticRegression(max_iter=200)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)

# Confusion Matrix
cm = confusion_matrix(y_test, y_pred)
print("Confusion Matrix:")
print(cm)

# Visualisasi
plt.figure(figsize=(8, 6))
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
            xticklabels=iris.target_names,
            yticklabels=iris.target_names)
plt.xlabel('Predicted')
plt.ylabel('Actual')
plt.title('Confusion Matrix')
plt.show()
```

### 3.2 Accuracy, Precision, Recall, dan F1-Score

```
┌─────────────────────────────────────────────────────────────┐
│                  CLASSIFICATION METRICS                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│                     TP + TN                                  │
│   Accuracy = ─────────────────────                           │
│               TP + TN + FP + FN                              │
│                                                              │
│                      TP                                      │
│   Precision = ───────────────                                │
│                  TP + FP                                     │
│                                                              │
│                   TP                                         │
│   Recall = ───────────────                                   │
│              TP + FN                                         │
│                                                              │
│                 2 × Precision × Recall                       │
│   F1-Score = ─────────────────────────                       │
│                Precision + Recall                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```python
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score

# Hitung metrik
accuracy = accuracy_score(y_test, y_pred)
precision = precision_score(y_test, y_pred, average='weighted')
recall = recall_score(y_test, y_pred, average='weighted')
f1 = f1_score(y_test, y_pred, average='weighted')

print(f"Accuracy:  {accuracy:.4f}")
print(f"Precision: {precision:.4f}")
print(f"Recall:    {recall:.4f}")
print(f"F1-Score:  {f1:.4f}")

# Classification Report lengkap
print("\nClassification Report:")
print(classification_report(y_test, y_pred, target_names=iris.target_names))
```

### 3.3 ROC Curve dan AUC

```
┌─────────────────────────────────────────────────────────────┐
│                    ROC CURVE                                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   True Positive Rate (Sensitivity)                           │
│   1.0 ┤                        ╭───────────                  │
│       │                    ╭───╯                             │
│   0.8 ┤                ╭───╯                                 │
│       │            ╭───╯      Perfect                        │
│   0.6 ┤        ╭───╯          Classifier                     │
│       │    ╭───╯              (AUC = 1.0)                    │
│   0.4 ┤╭───╯                                                 │
│       │                    Random                            │
│   0.2 ┤                    Classifier                        │
│       │                    (AUC = 0.5)                       │
│   0.0 ┼────┬────┬────┬────┬────┬                             │
│      0.0  0.2  0.4  0.6  0.8  1.0                            │
│           False Positive Rate (1 - Specificity)              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```python
from sklearn.metrics import roc_curve, roc_auc_score, auc
from sklearn.preprocessing import label_binarize
from sklearn.multiclass import OneVsRestClassifier

# Binary classification example
from sklearn.datasets import make_classification

X_bin, y_bin = make_classification(n_samples=1000, n_features=20, 
                                    n_classes=2, random_state=42)
X_train_bin, X_test_bin, y_train_bin, y_test_bin = train_test_split(
    X_bin, y_bin, test_size=0.2, random_state=42)

# Train model
model_bin = LogisticRegression(max_iter=200)
model_bin.fit(X_train_bin, y_train_bin)

# Prediksi probabilitas
y_prob = model_bin.predict_proba(X_test_bin)[:, 1]

# ROC Curve
fpr, tpr, thresholds = roc_curve(y_test_bin, y_prob)
roc_auc = auc(fpr, tpr)

# Plot ROC Curve
plt.figure(figsize=(8, 6))
plt.plot(fpr, tpr, color='blue', lw=2, 
         label=f'ROC curve (AUC = {roc_auc:.4f})')
plt.plot([0, 1], [0, 1], color='gray', lw=2, linestyle='--', 
         label='Random Classifier')
plt.xlim([0.0, 1.0])
plt.ylim([0.0, 1.05])
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('Receiver Operating Characteristic (ROC) Curve')
plt.legend(loc="lower right")
plt.grid(True, alpha=0.3)
plt.show()

print(f"AUC-ROC Score: {roc_auc:.4f}")
```

### 3.4 Precision-Recall Curve

```python
from sklearn.metrics import precision_recall_curve, average_precision_score

# Precision-Recall curve
precision_vals, recall_vals, _ = precision_recall_curve(y_test_bin, y_prob)
ap_score = average_precision_score(y_test_bin, y_prob)

plt.figure(figsize=(8, 6))
plt.plot(recall_vals, precision_vals, color='green', lw=2,
         label=f'Precision-Recall curve (AP = {ap_score:.4f})')
plt.xlabel('Recall')
plt.ylabel('Precision')
plt.title('Precision-Recall Curve')
plt.legend(loc="lower left")
plt.grid(True, alpha=0.3)
plt.show()
```

---

## 4. Metrik Evaluasi untuk Regresi

### 4.1 Mean Squared Error (MSE) dan RMSE

```
┌─────────────────────────────────────────────────────────────┐
│                  REGRESSION METRICS                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│                    n                                         │
│                   Σ (yᵢ - ŷᵢ)²                               │
│                  i=1                                         │
│   MSE = ─────────────────────                                │
│                   n                                          │
│                                                              │
│                                                              │
│   RMSE = √MSE                                                │
│                                                              │
│                    n                                         │
│                   Σ |yᵢ - ŷᵢ|                                │
│                  i=1                                         │
│   MAE = ─────────────────────                                │
│                   n                                          │
│                                                              │
│                        Σ(yᵢ - ŷᵢ)²                           │
│   R² = 1 - ─────────────────────                             │
│                Σ(yᵢ - ȳ)²                                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```python
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score
from sklearn.linear_model import LinearRegression
from sklearn.datasets import make_regression
import numpy as np

# Generate regression data
X_reg, y_reg = make_regression(n_samples=200, n_features=5, 
                                noise=10, random_state=42)
X_train_reg, X_test_reg, y_train_reg, y_test_reg = train_test_split(
    X_reg, y_reg, test_size=0.2, random_state=42)

# Train model
reg_model = LinearRegression()
reg_model.fit(X_train_reg, y_train_reg)
y_pred_reg = reg_model.predict(X_test_reg)

# Hitung metrik
mse = mean_squared_error(y_test_reg, y_pred_reg)
rmse = np.sqrt(mse)
mae = mean_absolute_error(y_test_reg, y_pred_reg)
r2 = r2_score(y_test_reg, y_pred_reg)

print(f"MSE:  {mse:.4f}")
print(f"RMSE: {rmse:.4f}")
print(f"MAE:  {mae:.4f}")
print(f"R²:   {r2:.4f}")
```

### 4.2 Mean Absolute Percentage Error (MAPE)

```python
def mape(y_true, y_pred):
    """Calculate Mean Absolute Percentage Error"""
    y_true, y_pred = np.array(y_true), np.array(y_pred)
    # Hindari division by zero
    mask = y_true != 0
    return np.mean(np.abs((y_true[mask] - y_pred[mask]) / y_true[mask])) * 100

mape_score = mape(y_test_reg, y_pred_reg)
print(f"MAPE: {mape_score:.2f}%")
```

### 4.3 Residual Analysis

```python
# Analisis Residual
residuals = y_test_reg - y_pred_reg

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Plot 1: Predicted vs Actual
axes[0].scatter(y_test_reg, y_pred_reg, alpha=0.6)
axes[0].plot([y_test_reg.min(), y_test_reg.max()], 
             [y_test_reg.min(), y_test_reg.max()], 
             'r--', lw=2)
axes[0].set_xlabel('Actual Values')
axes[0].set_ylabel('Predicted Values')
axes[0].set_title('Predicted vs Actual')

# Plot 2: Residual Distribution
axes[1].hist(residuals, bins=20, edgecolor='black', alpha=0.7)
axes[1].axvline(x=0, color='r', linestyle='--')
axes[1].set_xlabel('Residuals')
axes[1].set_ylabel('Frequency')
axes[1].set_title('Residual Distribution')

plt.tight_layout()
plt.show()
```

---

## 5. Overfitting dan Underfitting

### 5.1 Konsep Bias-Variance Tradeoff

```
┌─────────────────────────────────────────────────────────────┐
│                 BIAS-VARIANCE TRADEOFF                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Error                                                      │
│     ▲                                                        │
│     │     ╲                      Total Error                 │
│     │      ╲    ╱───────────────────────                     │
│     │       ╲  ╱                                             │
│     │        ╲╱                                              │
│     │        ╱╲                                              │
│     │       ╱  ╲_______________   Variance                   │
│     │      ╱                                                 │
│     │     ╱                                                  │
│     │────────────────────────────   Bias                     │
│     │                                                        │
│     └───────────────────────────────▶ Model Complexity       │
│                                                              │
│   Low ◄─────── Complexity ───────▶ High                      │
│   Underfitting              Overfitting                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 Deteksi Overfitting

```python
from sklearn.model_selection import learning_curve

def plot_learning_curve(estimator, X, y, title="Learning Curve"):
    """Plot learning curve untuk mendeteksi overfitting"""
    train_sizes, train_scores, val_scores = learning_curve(
        estimator, X, y, 
        train_sizes=np.linspace(0.1, 1.0, 10),
        cv=5, 
        scoring='accuracy',
        n_jobs=-1
    )
    
    train_mean = train_scores.mean(axis=1)
    train_std = train_scores.std(axis=1)
    val_mean = val_scores.mean(axis=1)
    val_std = val_scores.std(axis=1)
    
    plt.figure(figsize=(10, 6))
    plt.plot(train_sizes, train_mean, 'o-', color='blue', 
             label='Training Score')
    plt.fill_between(train_sizes, 
                     train_mean - train_std, 
                     train_mean + train_std, 
                     alpha=0.1, color='blue')
    
    plt.plot(train_sizes, val_mean, 'o-', color='green', 
             label='Validation Score')
    plt.fill_between(train_sizes, 
                     val_mean - val_std, 
                     val_mean + val_std, 
                     alpha=0.1, color='green')
    
    plt.xlabel('Training Set Size')
    plt.ylabel('Score')
    plt.title(title)
    plt.legend(loc='lower right')
    plt.grid(True, alpha=0.3)
    plt.show()

# Contoh penggunaan
from sklearn.tree import DecisionTreeClassifier
plot_learning_curve(DecisionTreeClassifier(max_depth=None), X, y, 
                    "Learning Curve - Deep Decision Tree")
```

### 5.3 Validation Curve

```python
from sklearn.model_selection import validation_curve

def plot_validation_curve(estimator, X, y, param_name, param_range):
    """Plot validation curve untuk tuning hyperparameter"""
    train_scores, val_scores = validation_curve(
        estimator, X, y, 
        param_name=param_name,
        param_range=param_range,
        cv=5, 
        scoring='accuracy',
        n_jobs=-1
    )
    
    train_mean = train_scores.mean(axis=1)
    train_std = train_scores.std(axis=1)
    val_mean = val_scores.mean(axis=1)
    val_std = val_scores.std(axis=1)
    
    plt.figure(figsize=(10, 6))
    plt.semilogx(param_range, train_mean, 'o-', color='blue', 
                 label='Training Score')
    plt.fill_between(param_range, 
                     train_mean - train_std, 
                     train_mean + train_std, 
                     alpha=0.1, color='blue')
    
    plt.semilogx(param_range, val_mean, 'o-', color='green', 
                 label='Validation Score')
    plt.fill_between(param_range, 
                     val_mean - val_std, 
                     val_mean + val_std, 
                     alpha=0.1, color='green')
    
    plt.xlabel(param_name)
    plt.ylabel('Score')
    plt.title(f'Validation Curve ({param_name})')
    plt.legend(loc='best')
    plt.grid(True, alpha=0.3)
    plt.show()

# Contoh: Validation curve untuk C di SVM
from sklearn.svm import SVC
param_range = [0.001, 0.01, 0.1, 1, 10, 100]
plot_validation_curve(SVC(kernel='rbf'), X, y, 'C', param_range)
```

---

## 6. Hyperparameter Tuning

### 6.1 Grid Search

```python
from sklearn.model_selection import GridSearchCV

# Definisi hyperparameter grid
param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [3, 5, 10, None],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4]
}

# Grid Search dengan Cross-Validation
rf = RandomForestClassifier(random_state=42)
grid_search = GridSearchCV(
    rf, 
    param_grid, 
    cv=5, 
    scoring='accuracy',
    n_jobs=-1,
    verbose=1
)

grid_search.fit(X_train, y_train)

print(f"Best Parameters: {grid_search.best_params_}")
print(f"Best CV Score: {grid_search.best_score_:.4f}")

# Evaluasi pada test set
best_model = grid_search.best_estimator_
test_score = best_model.score(X_test, y_test)
print(f"Test Score: {test_score:.4f}")
```

### 6.2 Randomized Search

```python
from sklearn.model_selection import RandomizedSearchCV
from scipy.stats import randint, uniform

# Distribusi probabilitas untuk hyperparameter
param_distributions = {
    'n_estimators': randint(50, 300),
    'max_depth': randint(3, 20),
    'min_samples_split': randint(2, 20),
    'min_samples_leaf': randint(1, 10),
    'max_features': uniform(0.1, 0.9)
}

# Randomized Search
random_search = RandomizedSearchCV(
    RandomForestClassifier(random_state=42),
    param_distributions,
    n_iter=50,  # Jumlah kombinasi yang dicoba
    cv=5,
    scoring='accuracy',
    n_jobs=-1,
    random_state=42,
    verbose=1
)

random_search.fit(X_train, y_train)

print(f"Best Parameters: {random_search.best_params_}")
print(f"Best CV Score: {random_search.best_score_:.4f}")
```

### 6.3 Bayesian Optimization dengan Optuna

```python
# pip install optuna

import optuna
from sklearn.model_selection import cross_val_score

def objective(trial):
    """Fungsi objektif untuk optimasi"""
    params = {
        'n_estimators': trial.suggest_int('n_estimators', 50, 300),
        'max_depth': trial.suggest_int('max_depth', 3, 20),
        'min_samples_split': trial.suggest_int('min_samples_split', 2, 20),
        'min_samples_leaf': trial.suggest_int('min_samples_leaf', 1, 10),
        'max_features': trial.suggest_float('max_features', 0.1, 1.0)
    }
    
    model = RandomForestClassifier(**params, random_state=42)
    scores = cross_val_score(model, X_train, y_train, cv=5, scoring='accuracy')
    
    return scores.mean()

# Jalankan optimasi
study = optuna.create_study(direction='maximize')
study.optimize(objective, n_trials=50, show_progress_bar=True)

print(f"Best Parameters: {study.best_params}")
print(f"Best CV Score: {study.best_value:.4f}")
```

---

## 7. Model Selection dan Comparison

### 7.1 Perbandingan Multiple Models

```python
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.svm import SVC
from sklearn.neighbors import KNeighborsClassifier
from sklearn.naive_bayes import GaussianNB

# Dictionary of models
models = {
    'Logistic Regression': LogisticRegression(max_iter=200),
    'Decision Tree': DecisionTreeClassifier(max_depth=5),
    'Random Forest': RandomForestClassifier(n_estimators=100),
    'Gradient Boosting': GradientBoostingClassifier(n_estimators=100),
    'SVM': SVC(kernel='rbf'),
    'KNN': KNeighborsClassifier(n_neighbors=5),
    'Naive Bayes': GaussianNB()
}

# Evaluasi setiap model
results = {}
for name, model in models.items():
    cv_scores = cross_val_score(model, X, y, cv=5, scoring='accuracy')
    results[name] = {
        'mean': cv_scores.mean(),
        'std': cv_scores.std(),
        'scores': cv_scores
    }
    print(f"{name:25s} Accuracy: {cv_scores.mean():.4f} ± {cv_scores.std():.4f}")

# Visualisasi perbandingan
import pandas as pd

df_results = pd.DataFrame({
    'Model': list(results.keys()),
    'Mean Accuracy': [results[m]['mean'] for m in results],
    'Std': [results[m]['std'] for m in results]
})
df_results = df_results.sort_values('Mean Accuracy', ascending=True)

plt.figure(figsize=(10, 6))
plt.barh(df_results['Model'], df_results['Mean Accuracy'], 
         xerr=df_results['Std'], alpha=0.7, capsize=5)
plt.xlabel('Accuracy')
plt.title('Model Comparison')
plt.xlim([0, 1])
plt.grid(True, alpha=0.3, axis='x')
plt.tight_layout()
plt.show()
```

### 7.2 Statistical Significance Testing

```python
from scipy import stats

# Perbandingan dua model dengan paired t-test
model1_scores = results['Random Forest']['scores']
model2_scores = results['Gradient Boosting']['scores']

t_stat, p_value = stats.ttest_rel(model1_scores, model2_scores)
print(f"T-statistic: {t_stat:.4f}")
print(f"P-value: {p_value:.4f}")

if p_value < 0.05:
    print("Perbedaan signifikan pada level 0.05")
else:
    print("Tidak ada perbedaan signifikan pada level 0.05")
```

---

## 8. Handling Imbalanced Data

### 8.1 Teknik Resampling

```
┌─────────────────────────────────────────────────────────────┐
│              HANDLING IMBALANCED DATA                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Undersampling              Oversampling                    │
│   ┌─────────────┐           ┌─────────────┐                  │
│   │ ● ● ● ● ●   │           │ ● ● ● ● ●   │                  │
│   │ ● ● ● ● ●   │   ——▶     │ ● ● ● ● ●   │                  │
│   │ ● ● ● ● ●   │           │ ○ ○ ○ ○ ○   │                  │
│   │ ○ ○         │           │ ○ ○ ○ ○ ○   │                  │
│   └─────────────┘           │ ○ ○ ○ ○ ○   │                  │
│         ↓                   └─────────────┘                  │
│   ┌─────────────┐                                            │
│   │ ● ● ●       │   ● = Majority class                       │
│   │ ○ ○         │   ○ = Minority class                       │
│   └─────────────┘                                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

```python
# pip install imbalanced-learn

from imblearn.over_sampling import SMOTE, RandomOverSampler
from imblearn.under_sampling import RandomUnderSampler
from imblearn.combine import SMOTETomek
from collections import Counter

# Buat dataset imbalanced
from sklearn.datasets import make_classification
X_imb, y_imb = make_classification(
    n_samples=1000, 
    n_classes=2, 
    weights=[0.9, 0.1],  # 90% class 0, 10% class 1
    random_state=42
)

print(f"Original distribution: {Counter(y_imb)}")

# SMOTE (Synthetic Minority Over-sampling Technique)
smote = SMOTE(random_state=42)
X_smote, y_smote = smote.fit_resample(X_imb, y_imb)
print(f"After SMOTE: {Counter(y_smote)}")

# Random Undersampling
rus = RandomUnderSampler(random_state=42)
X_rus, y_rus = rus.fit_resample(X_imb, y_imb)
print(f"After Random Undersampling: {Counter(y_rus)}")

# Kombinasi SMOTE + Tomek Links
smote_tomek = SMOTETomek(random_state=42)
X_st, y_st = smote_tomek.fit_resample(X_imb, y_imb)
print(f"After SMOTE-Tomek: {Counter(y_st)}")
```

### 8.2 Class Weight Adjustment

```python
from sklearn.ensemble import RandomForestClassifier

# Menggunakan class_weight='balanced'
model_balanced = RandomForestClassifier(
    n_estimators=100,
    class_weight='balanced',  # Otomatis adjustment
    random_state=42
)

# Atau dengan custom weights
model_custom = RandomForestClassifier(
    n_estimators=100,
    class_weight={0: 1, 1: 10},  # Class 1 diberi bobot lebih tinggi
    random_state=42
)
```

### 8.3 Metrik untuk Imbalanced Data

```python
from sklearn.metrics import balanced_accuracy_score, matthews_corrcoef
from sklearn.metrics import cohen_kappa_score

# Untuk data imbalanced, gunakan metrik yang lebih informatif
y_pred_imb = model_balanced.fit(X_imb, y_imb).predict(X_imb)

print(f"Accuracy: {accuracy_score(y_imb, y_pred_imb):.4f}")
print(f"Balanced Accuracy: {balanced_accuracy_score(y_imb, y_pred_imb):.4f}")
print(f"Matthews Correlation: {matthews_corrcoef(y_imb, y_pred_imb):.4f}")
print(f"Cohen's Kappa: {cohen_kappa_score(y_imb, y_pred_imb):.4f}")
```

---

## 9. Evaluasi Model Deep Learning

### 9.1 Training History Visualization

```python
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Dropout
from tensorflow.keras.callbacks import EarlyStopping

# Build model
model = Sequential([
    Dense(64, activation='relu', input_shape=(X.shape[1],)),
    Dropout(0.3),
    Dense(32, activation='relu'),
    Dropout(0.3),
    Dense(len(np.unique(y)), activation='softmax')
])

model.compile(
    optimizer='adam',
    loss='sparse_categorical_crossentropy',
    metrics=['accuracy']
)

# Early stopping callback
early_stop = EarlyStopping(
    monitor='val_loss',
    patience=10,
    restore_best_weights=True
)

# Train
history = model.fit(
    X_train, y_train,
    epochs=100,
    batch_size=32,
    validation_split=0.2,
    callbacks=[early_stop],
    verbose=1
)

# Plot training history
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Loss
axes[0].plot(history.history['loss'], label='Training Loss')
axes[0].plot(history.history['val_loss'], label='Validation Loss')
axes[0].set_xlabel('Epoch')
axes[0].set_ylabel('Loss')
axes[0].set_title('Model Loss')
axes[0].legend()
axes[0].grid(True, alpha=0.3)

# Accuracy
axes[1].plot(history.history['accuracy'], label='Training Accuracy')
axes[1].plot(history.history['val_accuracy'], label='Validation Accuracy')
axes[1].set_xlabel('Epoch')
axes[1].set_ylabel('Accuracy')
axes[1].set_title('Model Accuracy')
axes[1].legend()
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
```

### 9.2 Callbacks untuk Monitoring

```python
from tensorflow.keras.callbacks import ModelCheckpoint, ReduceLROnPlateau, TensorBoard

# Checkpoint: Simpan model terbaik
checkpoint = ModelCheckpoint(
    'best_model.keras',
    monitor='val_accuracy',
    save_best_only=True,
    mode='max',
    verbose=1
)

# Reduce learning rate when plateau
reduce_lr = ReduceLROnPlateau(
    monitor='val_loss',
    factor=0.2,
    patience=5,
    min_lr=1e-6,
    verbose=1
)

# TensorBoard logging
tensorboard = TensorBoard(
    log_dir='./logs',
    histogram_freq=1
)

callbacks = [checkpoint, reduce_lr, tensorboard, early_stop]
```

---

## 10. Model Persistence dan Deployment

### 10.1 Menyimpan dan Memuat Model

```python
import joblib
import pickle

# Dengan joblib (recommended untuk scikit-learn)
joblib.dump(best_model, 'random_forest_model.joblib')

# Memuat model
loaded_model = joblib.load('random_forest_model.joblib')

# Dengan pickle
with open('model.pkl', 'wb') as f:
    pickle.dump(best_model, f)

with open('model.pkl', 'rb') as f:
    loaded_model = pickle.load(f)

# Untuk Deep Learning (Keras)
model.save('keras_model.keras')
loaded_keras_model = tf.keras.models.load_model('keras_model.keras')
```

### 10.2 Membuat Pipeline untuk Deployment

```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.compose import ColumnTransformer

# Full pipeline termasuk preprocessing
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', RandomForestClassifier(n_estimators=100))
])

# Train pipeline
pipeline.fit(X_train, y_train)

# Predict dengan pipeline
predictions = pipeline.predict(X_test)

# Save pipeline
joblib.dump(pipeline, 'full_pipeline.joblib')
```

---

## 11. Praktik Terbaik Model Evaluation

### 11.1 Checklist Evaluasi Model

```
┌─────────────────────────────────────────────────────────────┐
│              MODEL EVALUATION CHECKLIST                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   □ Data split dilakukan dengan benar (stratified jika      │
│     diperlukan)                                              │
│                                                              │
│   □ Cross-validation digunakan untuk estimasi performa      │
│     yang robust                                              │
│                                                              │
│   □ Metrik evaluasi sesuai dengan problem (classification   │
│     vs regression, balanced vs imbalanced)                   │
│                                                              │
│   □ Tidak ada data leakage (test set tidak pernah dilihat   │
│     saat training atau preprocessing)                        │
│                                                              │
│   □ Model dibandingkan dengan baseline sederhana            │
│                                                              │
│   □ Hyperparameter tuning dilakukan dengan validation set   │
│     terpisah                                                 │
│                                                              │
│   □ Learning curve dianalisis untuk mendeteksi              │
│     overfitting/underfitting                                 │
│                                                              │
│   □ Model final dievaluasi pada test set yang belum         │
│     pernah digunakan                                         │
│                                                              │
│   □ Confidence interval atau uncertainty dilaporkan         │
│                                                              │
│   □ Model disimpan dengan reproducibility yang baik         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 11.2 Contoh Complete Evaluation Workflow

```python
from sklearn.model_selection import train_test_split, StratifiedKFold
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import (
    accuracy_score, precision_score, recall_score, 
    f1_score, classification_report, confusion_matrix
)
import numpy as np

def complete_evaluation_workflow(X, y, model, random_state=42):
    """
    Complete workflow untuk evaluasi model
    """
    # 1. Split data
    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=random_state, stratify=y
    )
    
    # 2. Create pipeline
    pipeline = Pipeline([
        ('scaler', StandardScaler()),
        ('model', model)
    ])
    
    # 3. Cross-validation
    cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=random_state)
    cv_scores = cross_val_score(pipeline, X_train, y_train, cv=cv, scoring='accuracy')
    
    print("=" * 60)
    print("CROSS-VALIDATION RESULTS")
    print("=" * 60)
    print(f"CV Scores: {cv_scores}")
    print(f"Mean CV Accuracy: {cv_scores.mean():.4f} ± {cv_scores.std():.4f}")
    
    # 4. Train pada seluruh training data
    pipeline.fit(X_train, y_train)
    
    # 5. Predict pada test set
    y_pred = pipeline.predict(X_test)
    
    # 6. Hitung metrik
    print("\n" + "=" * 60)
    print("TEST SET RESULTS")
    print("=" * 60)
    print(f"Accuracy:  {accuracy_score(y_test, y_pred):.4f}")
    print(f"Precision: {precision_score(y_test, y_pred, average='weighted'):.4f}")
    print(f"Recall:    {recall_score(y_test, y_pred, average='weighted'):.4f}")
    print(f"F1-Score:  {f1_score(y_test, y_pred, average='weighted'):.4f}")
    
    print("\n" + "=" * 60)
    print("CLASSIFICATION REPORT")
    print("=" * 60)
    print(classification_report(y_test, y_pred))
    
    print("\n" + "=" * 60)
    print("CONFUSION MATRIX")
    print("=" * 60)
    print(confusion_matrix(y_test, y_pred))
    
    return pipeline, cv_scores

# Jalankan workflow
model = RandomForestClassifier(n_estimators=100, random_state=42)
trained_pipeline, scores = complete_evaluation_workflow(X, y, model)
```

---

## 12. Ringkasan

| Aspek | Teknik | Kapan Digunakan |
|-------|--------|-----------------|
| **Validasi** | Train-Test Split | Dataset besar |
| | K-Fold CV | Dataset sedang |
| | LOOCV | Dataset kecil |
| **Klasifikasi** | Accuracy | Data balanced |
| | Precision/Recall | Data imbalanced |
| | F1-Score | Keseimbangan precision-recall |
| | AUC-ROC | Perbandingan model |
| **Regresi** | MSE/RMSE | Error sensitif terhadap outlier |
| | MAE | Error robust terhadap outlier |
| | R² | Proporsi variance explained |
| **Tuning** | Grid Search | Parameter sedikit |
| | Random Search | Parameter banyak |
| | Bayesian Opt | Optimasi efisien |
| **Imbalanced** | SMOTE | Oversampling |
| | Undersampling | Data majority banyak |
| | Class weights | Tanpa modifikasi data |

---

*Dokumen ini merupakan bagian dari materi Kecerdasan Artifisial untuk Sains Data*
