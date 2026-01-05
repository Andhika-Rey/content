# Pengantar Machine Learning
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** machine learning, supervised learning, unsupervised learning, classification, regression, scikit-learn, model evaluation

---

## 1. Apa itu Machine Learning?

```
MACHINE LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "Machine Learning is the field of study that gives computers the     │
│   ability to learn without being explicitly programmed."              │
│                                           - Arthur Samuel, 1959        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TRADITIONAL PROGRAMMING vs MACHINE LEARNING:                          │
│                                                                         │
│  TRADITIONAL:                                                          │
│  ┌─────────────┐                                                       │
│  │    DATA     │──────┐                                               │
│  └─────────────┘      │     ┌─────────────┐     ┌─────────────┐       │
│                       ├────►│   PROGRAM   │────►│   OUTPUT    │       │
│  ┌─────────────┐      │     └─────────────┘     └─────────────┘       │
│  │   RULES     │──────┘                                               │
│  └─────────────┘                                                       │
│                                                                         │
│  MACHINE LEARNING:                                                     │
│  ┌─────────────┐                                                       │
│  │    DATA     │──────┐                                               │
│  └─────────────┘      │     ┌─────────────┐     ┌─────────────┐       │
│                       ├────►│   ML ALGO   │────►│   RULES     │       │
│  ┌─────────────┐      │     └─────────────┘     └─────────────┘       │
│  │   OUTPUT    │──────┘                          (Model)              │
│  └─────────────┘                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ML learns PATTERNS from DATA to make PREDICTIONS.                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Types of Machine Learning

```
TYPES OF MACHINE LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                        MACHINE LEARNING                                │
│                              │                                         │
│         ┌────────────────────┼────────────────────┐                   │
│         │                    │                    │                   │
│         ▼                    ▼                    ▼                   │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐           │
│  │ SUPERVISED  │      │UNSUPERVISED │      │REINFORCEMENT│           │
│  │  LEARNING   │      │  LEARNING   │      │  LEARNING   │           │
│  │             │      │             │      │             │           │
│  │ Has labels  │      │ No labels   │      │ Reward-based│           │
│  └─────────────┘      └─────────────┘      └─────────────┘           │
│         │                    │                    │                   │
│    ┌────┴────┐          ┌────┴────┐              │                   │
│    │         │          │         │              │                   │
│    ▼         ▼          ▼         ▼              ▼                   │
│ Classi-  Regres-    Cluste-  Dimensio-    Game AI,                  │
│ fication  sion      ring      nality      Robotics                   │
│                              Reduction                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. SUPERVISED LEARNING                                                │
│     ─────────────────────                                              │
│     • Data has INPUT (X) and LABEL/TARGET (y)                         │
│     • Model learns mapping: X → y                                     │
│     • Examples: Spam detection, Price prediction                      │
│                                                                         │
│  2. UNSUPERVISED LEARNING                                              │
│     ───────────────────────                                            │
│     • Data has INPUT only, NO labels                                  │
│     • Model finds hidden PATTERNS                                     │
│     • Examples: Customer segmentation, Anomaly detection              │
│                                                                         │
│  3. REINFORCEMENT LEARNING                                             │
│     ─────────────────────────                                          │
│     • Agent learns through interaction with environment               │
│     • Receives REWARDS for good actions                               │
│     • Examples: Game AI, Self-driving cars                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Supervised Learning

```
SUPERVISED LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data memiliki INPUT (features) dan OUTPUT (target/label).            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. CLASSIFICATION (Klasifikasi)                                       │
│     ─────────────────────────────                                      │
│     Predict DISCRETE categories.                                      │
│                                                                         │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │                                                                │  │
│     │   ●●●●             ▲▲▲▲                                       │  │
│     │   ●●●●             ▲▲▲▲    Two classes: ● and ▲               │  │
│     │   ●●●●             ▲▲▲▲                                       │  │
│     │                                                                │  │
│     │   Model learns DECISION BOUNDARY to separate classes          │  │
│     │                                                                │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                                                         │
│     Examples:                                                          │
│     • Is this email spam or not? (Binary)                             │
│     • What digit is this? 0-9 (Multiclass)                            │
│     • Is this transaction fraudulent?                                 │
│                                                                         │
│     Algorithms: Logistic Regression, Decision Tree, SVM, KNN, etc.   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. REGRESSION (Regresi)                                               │
│     ────────────────────                                               │
│     Predict CONTINUOUS numerical values.                              │
│                                                                         │
│     ┌───────────────────────────────────────────────────────────────┐  │
│     │   y                                                            │  │
│     │   │              ●  ●                                          │  │
│     │   │         ● ●────────── ← Predicted line                    │  │
│     │   │      ●●                                                    │  │
│     │   │   ●                                                        │  │
│     │   └────────────────────── x                                   │  │
│     │                                                                │  │
│     │   Model learns to FIT a line/curve through data               │  │
│     │                                                                │  │
│     └───────────────────────────────────────────────────────────────┘  │
│                                                                         │
│     Examples:                                                          │
│     • Predict house prices                                            │
│     • Predict stock prices                                            │
│     • Predict temperature                                             │
│                                                                         │
│     Algorithms: Linear Regression, Ridge, Lasso, Random Forest, etc. │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Unsupervised Learning

```
UNSUPERVISED LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data TIDAK memiliki label. Model menemukan pola sendiri.             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. CLUSTERING                                                         │
│     ──────────                                                         │
│     Group similar data points together.                               │
│                                                                         │
│     Before:                 After K-Means (k=3):                      │
│                                                                         │
│        ·  ·                     ● ●                                    │
│     ·  ·  ·                    ● ● ●                                   │
│                           ─────────────────                            │
│        ·  ·                    ▲ ▲                                     │
│     ·  ·  ·                   ▲ ▲ ▲                                    │
│                           ─────────────────                            │
│        ·  ·                    ■ ■                                     │
│     ·  ·  ·                   ■ ■ ■                                    │
│                                                                         │
│     Examples:                                                          │
│     • Customer segmentation                                           │
│     • Document grouping                                               │
│     • Image compression                                               │
│                                                                         │
│     Algorithms: K-Means, DBSCAN, Hierarchical Clustering             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. DIMENSIONALITY REDUCTION                                           │
│     ────────────────────────                                           │
│     Reduce number of features while preserving information.           │
│                                                                         │
│     100 features ──► PCA ──► 10 features                              │
│                                                                         │
│     Uses:                                                              │
│     • Visualization (3D → 2D)                                         │
│     • Remove noise                                                    │
│     • Speed up training                                               │
│                                                                         │
│     Algorithms: PCA, t-SNE, UMAP                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. ML Workflow

```
MACHINE LEARNING WORKFLOW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DATA           2. DATA          3. FEATURE                 │   │
│  │     COLLECTION        PREPARATION      ENGINEERING             │   │
│  │     ┌───────┐        ┌───────┐        ┌───────┐               │   │
│  │     │ Gather │ ──►   │ Clean │  ──►   │Select/│               │   │
│  │     │  Data  │        │ Data  │        │Create │               │   │
│  │     └───────┘        └───────┘        └───────┘               │   │
│  │                                                                  │   │
│  │                          │                                       │   │
│  │                          ▼                                       │   │
│  │                                                                  │   │
│  │  4. TRAIN/TEST      5. MODEL          6. MODEL                 │   │
│  │     SPLIT              TRAINING          EVALUATION            │   │
│  │     ┌───────┐        ┌───────┐        ┌───────┐               │   │
│  │     │ Split │  ──►   │ Train │  ──►   │Evaluate│               │   │
│  │     │ Data  │        │ Model │        │Metrics │               │   │
│  │     └───────┘        └───────┘        └───────┘               │   │
│  │                                                                  │   │
│  │                          │                                       │   │
│  │                          ▼                                       │   │
│  │                                                                  │   │
│  │  7. HYPERPARAMETER  8. DEPLOYMENT                              │   │
│  │     TUNING                                                      │   │
│  │     ┌───────┐        ┌───────┐                                 │   │
│  │     │ Tune  │  ──►   │Deploy │                                 │   │
│  │     │Params │        │ Model │                                 │   │
│  │     └───────┘        └───────┘                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Train/Test Split

```
TRAIN/TEST SPLIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY SPLIT?                                                            │
│  • Train on subset, test on unseen data                               │
│  • Evaluate generalization ability                                    │
│  • Prevent overfitting                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPICAL SPLITS:                                                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │████████████████████████████████████████│░░░░░░░░░░│             │   │
│  │           TRAINING (80%)               │TEST (20%)│             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OR WITH VALIDATION:                                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │████████████████████████████│▒▒▒▒▒▒▒▒▒▒│░░░░░░░░░░│             │   │
│  │      TRAINING (70%)        │VAL (15%) │TEST (15%)│             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PYTHON CODE:                                                          │
│  ────────────                                                          │
│                                                                         │
│  from sklearn.model_selection import train_test_split                 │
│                                                                         │
│  # Simple split                                                        │
│  X_train, X_test, y_train, y_test = train_test_split(                 │
│      X, y,                                                             │
│      test_size=0.2,      # 20% for test                               │
│      random_state=42,    # Reproducibility                            │
│      stratify=y          # Maintain class ratio (for classification) │
│  )                                                                     │
│                                                                         │
│  print(f"Training: {len(X_train)}, Test: {len(X_test)}")              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Introduction to Scikit-Learn

```
SCIKIT-LEARN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Scikit-learn = library ML paling populer di Python.                  │
│  • Konsisten API                                                       │
│  • Banyak algoritma built-in                                          │
│  • Excellent documentation                                            │
│                                                                         │
│  pip install scikit-learn                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONSISTENT API PATTERN:                                               │
│                                                                         │
│  from sklearn.some_module import SomeModel                            │
│                                                                         │
│  # 1. Create model instance                                           │
│  model = SomeModel(hyperparameters)                                   │
│                                                                         │
│  # 2. Train model                                                      │
│  model.fit(X_train, y_train)                                          │
│                                                                         │
│  # 3. Make predictions                                                 │
│  predictions = model.predict(X_test)                                  │
│                                                                         │
│  # 4. Evaluate                                                         │
│  score = model.score(X_test, y_test)                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON IMPORTS:                                                       │
│                                                                         │
│  # Classification                                                      │
│  from sklearn.linear_model import LogisticRegression                  │
│  from sklearn.tree import DecisionTreeClassifier                      │
│  from sklearn.ensemble import RandomForestClassifier                  │
│  from sklearn.neighbors import KNeighborsClassifier                   │
│  from sklearn.svm import SVC                                          │
│                                                                         │
│  # Regression                                                          │
│  from sklearn.linear_model import LinearRegression, Ridge, Lasso      │
│  from sklearn.tree import DecisionTreeRegressor                       │
│  from sklearn.ensemble import RandomForestRegressor                   │
│                                                                         │
│  # Clustering                                                          │
│  from sklearn.cluster import KMeans, DBSCAN                           │
│                                                                         │
│  # Metrics                                                             │
│  from sklearn.metrics import accuracy_score, mean_squared_error       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Classification Example

```python
# COMPLETE CLASSIFICATION EXAMPLE

from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import (accuracy_score, classification_report,
                             confusion_matrix)
import numpy as np

# ═══════════════════════════════════════════════════════════════════
# 1. LOAD DATA
# ═══════════════════════════════════════════════════════════════════
iris = load_iris()
X = iris.data        # Features: sepal/petal length/width
y = iris.target      # Labels: 0=setosa, 1=versicolor, 2=virginica

print(f"Features shape: {X.shape}")
print(f"Target shape: {y.shape}")
print(f"Class names: {iris.target_names}")

# ═══════════════════════════════════════════════════════════════════
# 2. TRAIN/TEST SPLIT
# ═══════════════════════════════════════════════════════════════════
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

print(f"\nTraining samples: {len(X_train)}")
print(f"Test samples: {len(X_test)}")

# ═══════════════════════════════════════════════════════════════════
# 3. FEATURE SCALING
# ═══════════════════════════════════════════════════════════════════
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# ═══════════════════════════════════════════════════════════════════
# 4. TRAIN MODEL
# ═══════════════════════════════════════════════════════════════════
model = KNeighborsClassifier(n_neighbors=5)
model.fit(X_train_scaled, y_train)

# ═══════════════════════════════════════════════════════════════════
# 5. PREDICT & EVALUATE
# ═══════════════════════════════════════════════════════════════════
y_pred = model.predict(X_test_scaled)

print(f"\nAccuracy: {accuracy_score(y_test, y_pred):.2%}")
print(f"\nClassification Report:\n{classification_report(y_test, y_pred)}")
print(f"\nConfusion Matrix:\n{confusion_matrix(y_test, y_pred)}")
```

---

## 9. Model Evaluation Metrics

```
EVALUATION METRICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CLASSIFICATION METRICS:                                               │
│  ───────────────────────                                               │
│                                                                         │
│  CONFUSION MATRIX:                                                     │
│                                                                         │
│                    Predicted                                           │
│                  Neg      Pos                                          │
│           ┌──────────┬──────────┐                                      │
│   Actual  │    TN    │    FP    │   ← Type I Error                    │
│     Neg   │(True Neg)│(False Pos│                                      │
│           ├──────────┼──────────┤                                      │
│   Actual  │    FN    │    TP    │                                      │
│     Pos   │(False Neg│(True Pos)│   ← Type II Error                   │
│           └──────────┴──────────┘                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY METRICS:                                                          │
│                                                                         │
│                    TP + TN                                             │
│  Accuracy = ─────────────────────                                     │
│              TP + TN + FP + FN                                        │
│                                                                         │
│                     TP                                                 │
│  Precision = ───────────────  (Of predicted positive, how many true?) │
│                TP + FP                                                 │
│                                                                         │
│                     TP                                                 │
│  Recall = ───────────────────  (Of actual positive, how many found?) │
│             TP + FN                                                    │
│                                                                         │
│                     2 × Precision × Recall                            │
│  F1-Score = ─────────────────────────────  (Harmonic mean)           │
│                  Precision + Recall                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REGRESSION METRICS:                                                   │
│  ───────────────────                                                   │
│                                                                         │
│  MAE (Mean Absolute Error) = (1/n) Σ|yᵢ - ŷᵢ|                         │
│                                                                         │
│  MSE (Mean Squared Error) = (1/n) Σ(yᵢ - ŷᵢ)²                        │
│                                                                         │
│  RMSE (Root MSE) = √MSE                                               │
│                                                                         │
│  R² (Coefficient of Determination) = 1 - (SS_res / SS_tot)           │
│      Range: 0 to 1 (higher is better)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Overfitting vs Underfitting

```
OVERFITTING vs UNDERFITTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNDERFITTING          GOOD FIT            OVERFITTING                 │
│  (High Bias)                               (High Variance)             │
│                                                                         │
│     ●  ●  ●              ●  ●  ●              ●  ●  ●                  │
│    ────────             ╱─────╲           ╱─╲╱─╲╱─╲                    │
│     ●  ●  ●            ●      ●         ●         ●                   │
│                                                                         │
│  Model too simple     Model captures     Model too complex            │
│  Misses patterns      true pattern       Learns noise                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BIAS-VARIANCE TRADEOFF:                                               │
│                                                                         │
│   Error                                                                │
│     │                                                                  │
│     │  ╲                                                               │
│     │   ╲  Total Error                                                │
│     │    ╲___________╲                                                 │
│     │       ╲      ╱                                                   │
│     │  Bias  ╲    ╱  Variance                                         │
│     │         ──╱──                                                    │
│     │           ╲                                                      │
│     └────────────────────── Model Complexity                          │
│              ▲                                                         │
│         Sweet spot                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SOLUTIONS:                                                            │
│                                                                         │
│  UNDERFITTING:                  OVERFITTING:                          │
│  • More features                • More training data                  │
│  • More complex model           • Feature selection                   │
│  • Less regularization          • More regularization                 │
│                                  • Cross-validation                   │
│                                  • Early stopping                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Cross-Validation

```
CROSS-VALIDATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  K-FOLD CROSS-VALIDATION:                                              │
│                                                                         │
│  Data dibagi menjadi K bagian, train K kali dengan test set berbeda.  │
│                                                                         │
│  Example: 5-Fold CV                                                    │
│                                                                         │
│  Fold 1: [Test][Train][Train][Train][Train]  → Accuracy₁              │
│  Fold 2: [Train][Test][Train][Train][Train]  → Accuracy₂              │
│  Fold 3: [Train][Train][Test][Train][Train]  → Accuracy₃              │
│  Fold 4: [Train][Train][Train][Test][Train]  → Accuracy₄              │
│  Fold 5: [Train][Train][Train][Train][Test]  → Accuracy₅              │
│                                                                         │
│  Final score = mean(Accuracy₁, ..., Accuracy₅)                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PYTHON CODE:                                                          │
│                                                                         │
│  from sklearn.model_selection import cross_val_score                  │
│                                                                         │
│  # K-Fold CV                                                           │
│  scores = cross_val_score(model, X, y, cv=5, scoring='accuracy')      │
│                                                                         │
│  print(f"Scores: {scores}")                                            │
│  print(f"Mean: {scores.mean():.3f} (+/- {scores.std():.3f})")         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHY USE CV?                                                           │
│  • More reliable estimate                                             │
│  • Reduces variance in evaluation                                     │
│  • Better use of limited data                                         │
│  • Helps detect overfitting                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

### Latihan 1: Classification

```
SOAL:

Menggunakan Iris dataset:

1. Load dataset dengan load_iris()
2. Split data (80% train, 20% test)
3. Train model dengan:
   a) Logistic Regression
   b) Decision Tree
   c) Random Forest
4. Bandingkan accuracy ketiga model
5. Tampilkan confusion matrix untuk model terbaik
```

### Latihan 2: Regression

```
SOAL:

Menggunakan Boston Housing atau California Housing dataset:

1. Load dataset
2. Explore data (EDA singkat)
3. Train Linear Regression model
4. Evaluate dengan MSE, RMSE, dan R²
5. Visualisasi: actual vs predicted values
```

---

## 13. Rangkuman

```
RINGKASAN MACHINE LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ML TYPES                                                           │
│     • Supervised: Has labels (Classification, Regression)             │
│     • Unsupervised: No labels (Clustering, Dim. Reduction)           │
│     • Reinforcement: Reward-based learning                            │
│                                                                         │
│  2. WORKFLOW                                                           │
│     Data → Clean → Split → Train → Evaluate → Deploy                  │
│                                                                         │
│  3. TRAIN/TEST SPLIT                                                   │
│     • 80/20 or 70/15/15 (train/val/test)                             │
│     • Use stratify for classification                                 │
│                                                                         │
│  4. SCIKIT-LEARN PATTERN                                               │
│     model = Model()                                                   │
│     model.fit(X_train, y_train)                                       │
│     predictions = model.predict(X_test)                               │
│                                                                         │
│  5. EVALUATION                                                         │
│     • Classification: Accuracy, Precision, Recall, F1                 │
│     • Regression: MAE, MSE, RMSE, R²                                  │
│                                                                         │
│  6. KEY CONCEPTS                                                       │
│     • Overfitting: Model too complex, learns noise                   │
│     • Underfitting: Model too simple, misses patterns                │
│     • Cross-validation: More reliable evaluation                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Referensi

1. Géron, A. (2022). *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow* (3rd ed.). O'Reilly.
2. Scikit-learn Documentation: https://scikit-learn.org/stable/
3. Müller, A.C., & Guido, S. (2016). *Introduction to Machine Learning with Python*. O'Reilly.

---

## 15. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Etika dalam Data Science**
- Data privacy
- Bias in ML models
- Responsible AI
- Legal considerations (GDPR, etc.)
