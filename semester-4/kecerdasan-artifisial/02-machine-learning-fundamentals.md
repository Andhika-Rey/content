# Machine Learning Fundamentals
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** machine learning, supervised, unsupervised, training, bias-variance, overfitting

---

## 1. Pendahuluan

```
MACHINE LEARNING FUNDAMENTALS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU MACHINE LEARNING?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "A computer program is said to LEARN from experience E with   │   │
│  │   respect to some task T and performance measure P, if its     │   │
│  │   performance at task T, as measured by P, improves with       │   │
│  │   experience E."                                                │   │
│  │                                          - Tom Mitchell (1997) │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  TRADITIONAL PROGRAMMING:                                  ││   │
│  │  │  ┌──────┐  ┌─────────┐                                    ││   │
│  │  │  │ Data │─►│         │                                    ││   │
│  │  │  └──────┘  │ Program │──► Output                          ││   │
│  │  │  ┌──────┐  │         │                                    ││   │
│  │  │  │Rules │─►│         │                                    ││   │
│  │  │  └──────┘  └─────────┘                                    ││   │
│  │  │                                                            ││   │
│  │  │  MACHINE LEARNING:                                         ││   │
│  │  │  ┌──────┐  ┌─────────┐                                    ││   │
│  │  │  │ Data │─►│         │                                    ││   │
│  │  │  └──────┘  │Learning │──► Rules (Model)                   ││   │
│  │  │  ┌───────┐ │Algorithm│                                    ││   │
│  │  │  │Output │─►│         │                                    ││   │
│  │  │  └───────┘ └─────────┘                                    ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEY INSIGHT:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Machine learning DISCOVERS patterns from DATA                 │   │
│  │  instead of being explicitly programmed                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar Machine Learning                             │
│  • Mengenal jenis-jenis ML (Supervised, Unsupervised, RL)             │
│  • Memahami pipeline training ML                                       │
│  • Menguasai konsep bias-variance tradeoff                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Types of Machine Learning

```
TYPES OF MACHINE LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  THREE MAIN TYPES:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SUPERVISED LEARNING                                         │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │   INPUT (X)  ────►  MODEL  ────►  OUTPUT (Y)          │ │   │
│  │     │     ↑                                ↑                 │ │   │
│  │     │     │         TRAINING               │                 │ │   │
│  │     │  Features                        Labels               │ │   │
│  │     │  (known)                        (known)               │ │   │
│  │     │                                                        │ │   │
│  │     │  • Learning from LABELED data                         │ │   │
│  │     │  • Goal: Predict output for new inputs                │ │   │
│  │     │  • Tasks: Classification, Regression                  │ │   │
│  │     │  • Examples: Spam detection, Price prediction         │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. UNSUPERVISED LEARNING                                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │   INPUT (X)  ────►  MODEL  ────►  PATTERNS            │ │   │
│  │     │     ↑                                                  │ │   │
│  │     │  Features              NO LABELS!                     │ │   │
│  │     │  (known)                                               │ │   │
│  │     │                                                        │ │   │
│  │     │  • Learning from UNLABELED data                       │ │   │
│  │     │  • Goal: Discover hidden patterns/structure           │ │   │
│  │     │  • Tasks: Clustering, Dimensionality Reduction        │ │   │
│  │     │  • Examples: Customer segmentation, Anomaly detection │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. REINFORCEMENT LEARNING                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │   ┌───────┐      Action      ┌─────────────┐          │ │   │
│  │     │   │ AGENT │─────────────────►│ ENVIRONMENT │          │ │   │
│  │     │   │       │◄─────────────────│             │          │ │   │
│  │     │   └───────┘  State, Reward   └─────────────┘          │ │   │
│  │     │                                                        │ │   │
│  │     │  • Learning through TRIAL and ERROR                   │ │   │
│  │     │  • Goal: Maximize cumulative reward                   │ │   │
│  │     │  • Tasks: Game playing, Robot control                 │ │   │
│  │     │  • Examples: AlphaGo, Self-driving cars               │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Type         │ Data        │ Goal           │ Feedback       │    │
│  │───────────────┼─────────────┼────────────────┼────────────────│    │
│  │  Supervised   │ Labeled     │ Predict labels │ Correct answer │    │
│  │  Unsupervised │ Unlabeled   │ Find patterns  │ None           │    │
│  │  Reinforcement│ No initial  │ Maximize reward│ Reward signal  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Supervised Learning Tasks

```
SUPERVISED LEARNING TASKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CLASSIFICATION (Predicting Categories)                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  OUTPUT: Discrete class labels                                  │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │    X₂ ▲                                                  │   │   │
│  │  │       │    ○ ○ ○                                         │   │   │
│  │  │       │  ○ ○ ○ ○ ○     Class A (○)                       │   │   │
│  │  │       │ ○ ○ ○ ○ ○                                        │   │   │
│  │  │       │─────────────────── Decision Boundary             │   │   │
│  │  │       │ × × × × ×                                        │   │   │
│  │  │       │  × × × × ×     Class B (×)                       │   │   │
│  │  │       │    × × ×                                         │   │   │
│  │  │       └──────────────────────────────────► X₁            │   │   │
│  │  │                                                          │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  TYPES:                                                         │   │
│  │  • Binary: 2 classes (spam/not spam)                           │   │
│  │  • Multi-class: >2 classes (cat/dog/bird)                      │   │
│  │  • Multi-label: Multiple labels per sample                    │   │
│  │                                                                  │   │
│  │  ALGORITHMS:                                                    │   │
│  │  Logistic Regression, Decision Tree, Random Forest, SVM,       │   │
│  │  Naive Bayes, KNN, Neural Networks                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. REGRESSION (Predicting Continuous Values)                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  OUTPUT: Continuous numerical values                           │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │    Y ▲                   ○                               │   │   │
│  │  │      │               ○          ○                        │   │   │
│  │  │      │           ○    ╱─────────                         │   │   │
│  │  │      │       ○ ╱─────                                    │   │   │
│  │  │      │   ○ ╱─────    Regression Line                     │   │   │
│  │  │      │○╱───                                              │   │   │
│  │  │      └──────────────────────────────────► X              │   │   │
│  │  │                                                          │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  EXAMPLES:                                                      │   │
│  │  • House price prediction                                      │   │
│  │  • Stock price forecasting                                     │   │
│  │  • Temperature prediction                                      │   │
│  │  • Sales forecasting                                           │   │
│  │                                                                  │   │
│  │  ALGORITHMS:                                                    │   │
│  │  Linear Regression, Polynomial Regression, Ridge, Lasso,       │   │
│  │  Decision Tree Regressor, Random Forest Regressor, SVR         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Unsupervised Learning Tasks

```
UNSUPERVISED LEARNING TASKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CLUSTERING (Grouping Similar Data)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │  BEFORE                        AFTER                     │   │   │
│  │  │                                                          │   │   │
│  │  │  ○ ○     ○ ○                 ┌─────┐   ┌─────┐          │   │   │
│  │  │   ○ ○ ○ ○                    │○ ○  │   │○ ○  │          │   │   │
│  │  │    ○   ○   ○                 │ ○ ○ │   │ ○ ○ │          │   │   │
│  │  │  ○ ○       ○ ○               └─────┘   └─────┘          │   │   │
│  │  │   ○ ○ ○ ○ ○ ○                 Cluster 1  Cluster 2      │   │   │
│  │  │    ○ ○   ○ ○                   ┌─────┐                  │   │   │
│  │  │                                │○ ○ ○│                  │   │   │
│  │  │  Unlabeled                     │ ○ ○ │ Cluster 3       │   │   │
│  │  │                                └─────┘                  │   │   │
│  │  │                                                          │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  ALGORITHMS:                                                    │   │
│  │  K-Means, Hierarchical, DBSCAN, Gaussian Mixture               │   │
│  │                                                                  │   │
│  │  APPLICATIONS:                                                  │   │
│  │  Customer segmentation, Document grouping, Image compression   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DIMENSIONALITY REDUCTION                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Reduce number of features while preserving information        │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │  HIGH DIMENSIONAL              LOW DIMENSIONAL           │   │   │
│  │  │  (many features)               (fewer features)          │   │   │
│  │  │                                                          │   │   │
│  │  │  X₁, X₂, X₃, ..., X₁₀₀    ►   Z₁, Z₂                    │   │   │
│  │  │                                                          │   │   │
│  │  │  ○ (in 100D space)         ○ (in 2D space)              │   │   │
│  │  │  Hard to visualize!        Easy to visualize!           │   │   │
│  │  │                                                          │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  ALGORITHMS:                                                    │   │
│  │  PCA, t-SNE, UMAP, Autoencoders                                │   │
│  │                                                                  │   │
│  │  APPLICATIONS:                                                  │   │
│  │  Visualization, Noise reduction, Feature extraction           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. ASSOCIATION RULE LEARNING                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Find relationships between variables                          │   │
│  │                                                                  │   │
│  │  Example: "People who buy bread also buy butter"              │   │
│  │  Rule: {bread} → {butter}  (confidence: 80%)                   │   │
│  │                                                                  │   │
│  │  ALGORITHMS: Apriori, FP-Growth                                │   │
│  │  APPLICATIONS: Market basket analysis, Recommendation         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Machine Learning Pipeline

```
MACHINE LEARNING PIPELINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  END-TO-END ML WORKFLOW:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────┐│   │
│  │  │  Data   │→ │  Data   │→ │Feature  │→ │  Model  │→ │ Model ││   │
│  │  │Collection│  │Cleaning │  │Engineer │  │Training │  │ Eval  ││   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └───────┘│   │
│  │       │            │            │            │            │     │   │
│  │       ▼            ▼            ▼            ▼            ▼     │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────┐│   │
│  │  │Raw Data │  │Clean    │  │Features │  │Trained  │  │Metrics││   │
│  │  │         │  │Data     │  │Matrix   │  │Model    │  │Report ││   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └───────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DETAILED STEPS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DATA COLLECTION                                             │   │
│  │     ├── Databases, APIs, Web scraping                          │   │
│  │     └── Surveys, Sensors, Logs                                 │   │
│  │                                                                  │   │
│  │  2. DATA CLEANING / PREPROCESSING                              │   │
│  │     ├── Handle missing values                                  │   │
│  │     ├── Remove duplicates                                      │   │
│  │     ├── Handle outliers                                        │   │
│  │     └── Data type conversion                                   │   │
│  │                                                                  │   │
│  │  3. EXPLORATORY DATA ANALYSIS (EDA)                            │   │
│  │     ├── Statistical summaries                                  │   │
│  │     ├── Visualizations                                         │   │
│  │     └── Correlation analysis                                   │   │
│  │                                                                  │   │
│  │  4. FEATURE ENGINEERING                                        │   │
│  │     ├── Feature selection                                      │   │
│  │     ├── Feature creation                                       │   │
│  │     ├── Scaling (normalization, standardization)              │   │
│  │     └── Encoding (one-hot, label)                             │   │
│  │                                                                  │   │
│  │  5. DATA SPLITTING                                              │   │
│  │     ├── Training set (70-80%)                                  │   │
│  │     ├── Validation set (10-15%)                                │   │
│  │     └── Test set (10-15%)                                      │   │
│  │                                                                  │   │
│  │  6. MODEL SELECTION & TRAINING                                 │   │
│  │     ├── Choose algorithm                                       │   │
│  │     ├── Train on training data                                 │   │
│  │     └── Tune hyperparameters                                   │   │
│  │                                                                  │   │
│  │  7. MODEL EVALUATION                                            │   │
│  │     ├── Evaluate on test set                                   │   │
│  │     ├── Compute metrics                                        │   │
│  │     └── Compare models                                         │   │
│  │                                                                  │   │
│  │  8. DEPLOYMENT                                                  │   │
│  │     ├── Save model                                             │   │
│  │     ├── Serve predictions                                      │   │
│  │     └── Monitor performance                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Train-Test Split

```
TRAIN-TEST SPLIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY SPLIT DATA?                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Cannot evaluate on SAME data used for training              │   │
│  │  • Need UNSEEN data to test generalization                     │   │
│  │  • Prevents over-optimistic performance estimates              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIMPLE TRAIN-TEST SPLIT:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────────────────────────────────────────┐             │   │
│  │  │                 ALL DATA (100%)               │             │   │
│  │  └───────────────────────────────────────────────┘             │   │
│  │                         │                                       │   │
│  │                         ▼                                       │   │
│  │  ┌────────────────────────────────────┐┌────────────────────┐  │   │
│  │  │      TRAINING SET (70-80%)         ││   TEST SET (20-30%)│  │   │
│  │  │                                    ││                    │  │   │
│  │  │  Used to TRAIN the model          ││ Used to EVALUATE   │  │   │
│  │  │                                    ││ final performance  │  │   │
│  │  └────────────────────────────────────┘└────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRAIN-VALIDATION-TEST SPLIT:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────────────────────────────────────────┐             │   │
│  │  │                 ALL DATA (100%)               │             │   │
│  │  └───────────────────────────────────────────────┘             │   │
│  │                         │                                       │   │
│  │                         ▼                                       │   │
│  │  ┌──────────────────┐┌──────────────────┐┌──────────────────┐  │   │
│  │  │  TRAINING (60%)  ││ VALIDATION (20%) ││   TEST (20%)     │  │   │
│  │  │                  ││                  ││                  │  │   │
│  │  │ Train model      ││ Tune hyperparams ││ Final evaluation │  │   │
│  │  │                  ││ Select best model││ Report results   │  │   │
│  │  └──────────────────┘└──────────────────┘└──────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON EXAMPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.model_selection import train_test_split          │   │
│  │                                                                  │   │
│  │  # Simple split                                                 │   │
│  │  X_train, X_test, y_train, y_test = train_test_split(          │   │
│  │      X, y, test_size=0.2, random_state=42                      │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  │  # With validation set                                          │   │
│  │  X_temp, X_test, y_temp, y_test = train_test_split(            │   │
│  │      X, y, test_size=0.2, random_state=42                      │   │
│  │  )                                                              │   │
│  │  X_train, X_val, y_train, y_val = train_test_split(            │   │
│  │      X_temp, y_temp, test_size=0.25, random_state=42           │   │
│  │  )                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Cross-Validation

```
CROSS-VALIDATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY CROSS-VALIDATION?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Simple split may not be representative                      │   │
│  │  • Different splits give different results                     │   │
│  │  • Wastes data (validation set not used for training)         │   │
│  │  • Cross-validation uses ALL data for training AND validation │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  K-FOLD CROSS-VALIDATION:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Split data into K equal parts (folds)                         │   │
│  │  Train K times, each time using different fold as validation   │   │
│  │                                                                  │   │
│  │  Example: 5-Fold CV                                             │   │
│  │                                                                  │   │
│  │  Fold:    │ 1 │ 2 │ 3 │ 4 │ 5 │   Score                      │   │
│  │  ─────────┼───┼───┼───┼───┼───┼──────────                     │   │
│  │  Run 1:   │VAL│TRN│TRN│TRN│TRN│   0.82                       │   │
│  │  Run 2:   │TRN│VAL│TRN│TRN│TRN│   0.85                       │   │
│  │  Run 3:   │TRN│TRN│VAL│TRN│TRN│   0.81                       │   │
│  │  Run 4:   │TRN│TRN│TRN│VAL│TRN│   0.84                       │   │
│  │  Run 5:   │TRN│TRN│TRN│TRN│VAL│   0.83                       │   │
│  │  ─────────────────────────────────────────                    │   │
│  │  Average Score: 0.83 ± 0.02                                    │   │
│  │                                                                  │   │
│  │  TRN = Training, VAL = Validation                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES OF CV:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • K-Fold: Standard, K=5 or 10 common                          │   │
│  │  • Stratified K-Fold: Preserves class distribution             │   │
│  │  • Leave-One-Out (LOOCV): K=n, extreme case                    │   │
│  │  • Time Series Split: For temporal data                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON EXAMPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.model_selection import cross_val_score           │   │
│  │  from sklearn.ensemble import RandomForestClassifier           │   │
│  │                                                                  │   │
│  │  model = RandomForestClassifier()                              │   │
│  │                                                                  │   │
│  │  # 5-fold cross-validation                                     │   │
│  │  scores = cross_val_score(model, X, y, cv=5,                  │   │
│  │                           scoring='accuracy')                  │   │
│  │                                                                  │   │
│  │  print(f"Scores: {scores}")                                    │   │
│  │  print(f"Mean: {scores.mean():.3f} (+/- {scores.std():.3f})") │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Bias-Variance Tradeoff

```
BIAS-VARIANCE TRADEOFF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ERROR DECOMPOSITION:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Total Error = Bias² + Variance + Irreducible Error            │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  BIAS: Error from wrong assumptions                       ││   │
│  │  │        (underfitting, too simple model)                   ││   │
│  │  │                                                            ││   │
│  │  │  VARIANCE: Error from sensitivity to training data        ││   │
│  │  │            (overfitting, too complex model)               ││   │
│  │  │                                                            ││   │
│  │  │  IRREDUCIBLE: Noise in data, cannot be reduced            ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUAL ANALOGY (Dart Board):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Low Bias         Low Bias         High Bias       High Bias   │   │
│  │  Low Variance     High Variance    Low Variance    High Variance│  │
│  │                                                                  │   │
│  │   ┌───────┐        ┌───────┐        ┌───────┐       ┌───────┐  │   │
│  │   │ ┌───┐ │        │   ○ ○ │        │ ┌───┐ │       │     ○ │  │   │
│  │   │ │○○○│ │        │ ○     │        │ │   │ │       │ ○     │  │   │
│  │   │ │○○○│ │        │     ○ │        │ │○○○│ │       │    ○  │  │   │
│  │   │ └───┘ │        │   ○   │        │ └───┘ │       │  ○    │  │   │
│  │   └───────┘        └───────┘        └───────┘       └───────┘  │   │
│  │    IDEAL!           Overfitting      Underfitting   Both Bad  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRADEOFF CURVE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Error ▲                                                        │   │
│  │        │ ╲                      ╱  Total Error                 │   │
│  │        │  ╲                    ╱                                │   │
│  │        │   ╲      ╱╲         ╱                                  │   │
│  │        │    ╲    ╱  ╲       ╱  Variance                        │   │
│  │        │     ╲  ╱    ╲     ╱                                    │   │
│  │        │      ╲╱      ╲   ╱                                     │   │
│  │        │       ╲       ╲╱     Bias²                            │   │
│  │        │        ╲───────────────                               │   │
│  │        └──────────────────────────────────► Model Complexity   │   │
│  │             Simple          OPTIMAL           Complex          │   │
│  │            (underfit)                        (overfit)          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Overfitting and Underfitting

```
OVERFITTING AND UNDERFITTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VISUAL COMPARISON:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  UNDERFITTING           GOOD FIT            OVERFITTING         │   │
│  │  (High Bias)            (Balanced)          (High Variance)     │   │
│  │                                                                  │   │
│  │  Y ▲                    Y ▲                  Y ▲                │   │
│  │    │  ○ ○ ○               │  ○ ○ ○             │  ○.○.○          │   │
│  │    │────────○           │  ╱╲  ○             │  ╱ ╲╱ ╲         │   │
│  │    │ ○ ○                 │ ╱  ╲╱╲             │.╱     ╲.        │   │
│  │    │○                    │╱                   │╱       ╲        │   │
│  │    └────────► X          └────────► X         └────────► X      │   │
│  │                                                                  │   │
│  │  Too simple!            Just right!          Too complex!       │   │
│  │  Misses pattern         Captures pattern     Fits noise too     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DETECTION:                                                             │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Condition     │ Training Error │ Test Error  │ Problem        │    │
│  │────────────────┼────────────────┼─────────────┼────────────────│    │
│  │  Underfitting  │ HIGH           │ HIGH        │ Model too simple│   │
│  │  Good fit      │ LOW            │ LOW         │ None            │    │
│  │  Overfitting   │ VERY LOW       │ HIGH        │ Model too complex│  │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  SOLUTIONS:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FOR UNDERFITTING:                    FOR OVERFITTING:         │   │
│  │  ┌─────────────────────────┐         ┌─────────────────────┐   │   │
│  │  │ • More complex model   │         │ • Simpler model     │   │   │
│  │  │ • Add features         │         │ • More training data│   │   │
│  │  │ • Reduce regularization│         │ • Regularization    │   │   │
│  │  │ • Train longer         │         │ • Dropout (DL)      │   │   │
│  │  │ • Better features      │         │ • Early stopping    │   │   │
│  │  │                        │         │ • Cross-validation  │   │   │
│  │  └─────────────────────────┘         └─────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEARNING CURVES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Error ▲   UNDERFITTING           Error ▲   OVERFITTING        │   │
│  │        │                                │                       │   │
│  │        │ ─────────── test              │ ─────────── test      │   │
│  │        │                                │               ╱       │   │
│  │        │ ─────────── train             │              ╱        │   │
│  │        │                                │ ........... train    │   │
│  │        └──────────────► n              └──────────────► n      │   │
│  │        Training samples                Training samples        │   │
│  │                                                                  │   │
│  │  Gap between train & test is SMALL     Gap is LARGE            │   │
│  │  Both errors HIGH                       Train LOW, Test HIGH   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Feature Engineering

```
FEATURE ENGINEERING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS FEATURE ENGINEERING?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "The process of using domain knowledge to create, select,     │   │
│  │   and transform features to improve model performance"         │   │
│  │                                                                  │   │
│  │  "Feature engineering is the key to winning ML competitions"  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEY TECHNIQUES:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SCALING / NORMALIZATION                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Min-Max: x' = (x - min) / (max - min)    → [0, 1]     │ │   │
│  │     │ Standardization: z = (x - μ) / σ         → mean=0     │ │   │
│  │     │                                                        │ │   │
│  │     │ from sklearn.preprocessing import StandardScaler      │ │   │
│  │     │ scaler = StandardScaler()                              │ │   │
│  │     │ X_scaled = scaler.fit_transform(X)                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. ENCODING CATEGORICAL VARIABLES                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ One-Hot Encoding:                                      │ │   │
│  │     │ Color: [Red, Blue, Green] → [1,0,0], [0,1,0], [0,0,1] │ │   │
│  │     │                                                        │ │   │
│  │     │ Label Encoding:                                        │ │   │
│  │     │ Size: [S, M, L] → [0, 1, 2]                           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. HANDLING MISSING VALUES                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Drop rows/columns with missing                      │ │   │
│  │     │ • Impute with mean/median/mode                        │ │   │
│  │     │ • Impute with model predictions (KNN, Regression)     │ │   │
│  │     │ • Create "missing" indicator feature                  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. FEATURE CREATION                                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Polynomial features: x² , x₁×x₂                     │ │   │
│  │     │ • Date extraction: year, month, day, dayofweek        │ │   │
│  │     │ • Aggregations: sum, mean, count                      │ │   │
│  │     │ • Domain-specific: BMI = weight/height²               │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. FEATURE SELECTION                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Filter: Correlation, mutual information             │ │   │
│  │     │ • Wrapper: Forward/backward selection                 │ │   │
│  │     │ • Embedded: L1 regularization, tree importance       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MACHINE LEARNING:                                                      │
│  • Learning patterns from data instead of explicit programming       │
│  • Improves with experience                                           │
│                                                                         │
│  TYPES OF ML:                                                           │
│  • Supervised: Labeled data → Classification, Regression             │
│  • Unsupervised: Unlabeled data → Clustering, Dimensionality Red.    │
│  • Reinforcement: Trial & error → Maximize reward                    │
│                                                                         │
│  ML PIPELINE:                                                           │
│  • Data collection → Cleaning → Feature engineering →                │
│  • Model training → Evaluation → Deployment                          │
│                                                                         │
│  DATA SPLITTING:                                                        │
│  • Train set: Learn patterns                                          │
│  • Validation set: Tune hyperparameters                              │
│  • Test set: Final evaluation (unseen data)                          │
│                                                                         │
│  CROSS-VALIDATION:                                                      │
│  • K-Fold: Use all data for training and validation                  │
│  • More reliable performance estimate                                 │
│                                                                         │
│  BIAS-VARIANCE TRADEOFF:                                                │
│  • Bias: Error from wrong assumptions (underfitting)                 │
│  • Variance: Error from sensitivity to data (overfitting)            │
│  • Goal: Find optimal complexity                                      │
│                                                                         │
│  FEATURE ENGINEERING:                                                   │
│  • Scaling, Encoding, Missing value handling                         │
│  • Feature creation and selection                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan perbedaan Traditional Programming dan Machine Learning!

2. Sebutkan 3 jenis Machine Learning dan berikan contoh masing-masing!

3. Apa perbedaan Classification dan Regression?

4. Mengapa kita perlu membagi data menjadi train dan test set?

5. Jelaskan konsep K-Fold Cross Validation!

6. Apa yang dimaksud dengan Bias-Variance Tradeoff?

7. Bagaimana cara mendeteksi dan mengatasi Overfitting?

8. Sebutkan 3 teknik Feature Engineering!
```

---

## 13. Referensi

1. Géron, A. - Hands-On Machine Learning with Scikit-Learn
2. James, G. - An Introduction to Statistical Learning
3. Mitchell, T. - Machine Learning

---

## 14. Topik Selanjutnya

**Supervised Learning**
- Linear Regression
- Logistic Regression
- Decision Trees
- Ensemble Methods
