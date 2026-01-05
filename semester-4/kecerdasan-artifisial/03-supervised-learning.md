# Supervised Learning
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** supervised learning, linear regression, logistic regression, decision tree, random forest, ensemble

---

## 1. Pendahuluan

```
SUPERVISED LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SUPERVISED LEARNING?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Learning from LABELED DATA where both input (X) and          │   │
│  │   desired output (Y) are known during training"                │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  TRAINING PHASE:                                           ││   │
│  │  │  ┌────────────────┐                                        ││   │
│  │  │  │ Features (X)   │──┐                                     ││   │
│  │  │  │ [x₁, x₂, ..xₙ] │  │    ┌─────────┐    Compare          ││   │
│  │  │  └────────────────┘  ├───►│  MODEL  │───► with ───► Update││   │
│  │  │  ┌────────────────┐  │    └─────────┘    Labels           ││   │
│  │  │  │ Labels (Y)     │──┘         ▲                          ││   │
│  │  │  │ (target)       │            │                           ││   │
│  │  │  └────────────────┘        Adjust                         ││   │
│  │  │                            weights                         ││   │
│  │  │                                                            ││   │
│  │  │  PREDICTION PHASE:                                         ││   │
│  │  │  ┌────────────────┐    ┌─────────┐    ┌────────────────┐  ││   │
│  │  │  │ New Features   │───►│ TRAINED │───►│ Predicted      │  ││   │
│  │  │  │ (X_new)        │    │  MODEL  │    │ Label (Ŷ)      │  ││   │
│  │  │  └────────────────┘    └─────────┘    └────────────────┘  ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TWO MAIN TASKS:                                                        │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Task          │ Output Type       │ Example                   │    │
│  │────────────────┼───────────────────┼───────────────────────────│    │
│  │  Classification│ Discrete (class)  │ Spam / Not spam           │    │
│  │  Regression    │ Continuous (value)│ House price = $350,000   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami algoritma Linear dan Logistic Regression                  │
│  • Menguasai Decision Tree dan cara kerjanya                          │
│  • Memahami Ensemble Methods (Random Forest, Gradient Boosting)       │
│  • Mampu mengimplementasikan supervised learning dengan Python        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Linear Regression

```
LINEAR REGRESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GOAL: Predict CONTINUOUS value using LINEAR relationship             │
│                                                                         │
│  SIMPLE LINEAR REGRESSION:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Model:  ŷ = β₀ + β₁x                                          │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │    Y ▲           ○                                       │   │   │
│  │  │      │       ○         ○                                 │   │   │
│  │  │      │    ○    ╱─────────────  ŷ = β₀ + β₁x             │   │   │
│  │  │      │  ○  ╱─────                                        │   │   │
│  │  │      │ ╱─────○   ε (error)                               │   │   │
│  │  │    β₀╱───○ ↕                                             │   │   │
│  │  │      └──────────────────────────────────► X              │   │   │
│  │  │                                                          │   │   │
│  │  │  β₀ = intercept (nilai Y saat X=0)                      │   │   │
│  │  │  β₁ = slope (kemiringan garis)                          │   │   │
│  │  │  ε  = error (residual)                                   │   │   │
│  │  │                                                          │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MULTIPLE LINEAR REGRESSION:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Model:  ŷ = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ                     │   │
│  │                                                                  │   │
│  │  Example: House Price                                           │   │
│  │  Price = β₀ + β₁(size) + β₂(bedrooms) + β₃(age) + ...         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COST FUNCTION (Mean Squared Error):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MSE = (1/n) Σ(yᵢ - ŷᵢ)²                                       │   │
│  │                                                                  │   │
│  │  Goal: Find β that MINIMIZES MSE                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.linear_model import LinearRegression              │   │
│  │  from sklearn.metrics import mean_squared_error, r2_score      │   │
│  │                                                                  │   │
│  │  # Create and train model                                       │   │
│  │  model = LinearRegression()                                     │   │
│  │  model.fit(X_train, y_train)                                    │   │
│  │                                                                  │   │
│  │  # Predictions                                                  │   │
│  │  y_pred = model.predict(X_test)                                │   │
│  │                                                                  │   │
│  │  # Evaluate                                                     │   │
│  │  print(f"MSE: {mean_squared_error(y_test, y_pred):.2f}")       │   │
│  │  print(f"R²: {r2_score(y_test, y_pred):.2f}")                  │   │
│  │  print(f"Coefficients: {model.coef_}")                         │   │
│  │  print(f"Intercept: {model.intercept_}")                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Logistic Regression

```
LOGISTIC REGRESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GOAL: Predict PROBABILITY of belonging to a CLASS                     │
│                                                                         │
│  WHY NOT LINEAR REGRESSION FOR CLASSIFICATION?                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Linear Regression         Logistic Regression                  │   │
│  │                                                                  │   │
│  │  P(Y) ▲                    P(Y) ▲                               │   │
│  │   1.5 │     ────────         1  │        ─────────────         │   │
│  │       │   ╱                     │      ╱                        │   │
│  │   1.0 │  ╱                      │     │  Sigmoid                │   │
│  │       │ ╱                       │     │   curve                 │   │
│  │   0.5 │╱                    0.5 │     │                         │   │
│  │       │                         │    ╱                          │   │
│  │   0   │──────────►X          0  │───╱───────────►X             │   │
│  │  -0.5 │ ╱                       │                               │   │
│  │       │╱                        │  Output bounded [0,1]        │   │
│  │       Can be >1 or <0!         │  Valid probability!          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIGMOID FUNCTION:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  σ(z) = 1 / (1 + e^(-z))                                       │   │
│  │                                                                  │   │
│  │  where z = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ                      │   │
│  │                                                                  │   │
│  │  P(y=1|x) = σ(z)                                               │   │
│  │                                                                  │   │
│  │  Decision: If P(y=1|x) ≥ 0.5 → Predict class 1                │   │
│  │            If P(y=1|x) < 0.5 → Predict class 0                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DECISION BOUNDARY:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    X₂ ▲                                                        │   │
│  │       │    ○ ○ ○ ○                                             │   │
│  │       │  ○ ○ ○ ○ ○      Class 1 (○)                            │   │
│  │       │ ○ ○ ○ ╲                                                │   │
│  │       │────────╲─────── Decision Boundary                      │   │
│  │       │ × × × × ╲                                              │   │
│  │       │  × × × × ×      Class 0 (×)                            │   │
│  │       │    × × × ×                                             │   │
│  │       └──────────────────────────────────► X₁                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.linear_model import LogisticRegression           │   │
│  │  from sklearn.metrics import accuracy_score, classification_report│ │
│  │                                                                  │   │
│  │  # Create and train                                             │   │
│  │  model = LogisticRegression()                                   │   │
│  │  model.fit(X_train, y_train)                                    │   │
│  │                                                                  │   │
│  │  # Predict classes                                              │   │
│  │  y_pred = model.predict(X_test)                                │   │
│  │                                                                  │   │
│  │  # Predict probabilities                                       │   │
│  │  y_prob = model.predict_proba(X_test)[:, 1]                   │   │
│  │                                                                  │   │
│  │  # Evaluate                                                     │   │
│  │  print(f"Accuracy: {accuracy_score(y_test, y_pred):.2f}")     │   │
│  │  print(classification_report(y_test, y_pred))                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Decision Trees

```
DECISION TREES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS A DECISION TREE?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A tree-like model that makes decisions based on                │   │
│  │  SEQUENTIAL QUESTIONS about features                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXAMPLE: Should I play tennis?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌─────────────────┐                         │   │
│  │                    │ Outlook?        │ ◄── Root Node           │   │
│  │                    └────────┬────────┘                         │   │
│  │           ┌─────────────────┼─────────────────┐                │   │
│  │           ▼                 ▼                 ▼                │   │
│  │     ┌──────────┐     ┌──────────┐      ┌──────────┐           │   │
│  │     │ Sunny    │     │ Overcast │      │  Rainy   │           │   │
│  │     └────┬─────┘     └────┬─────┘      └────┬─────┘           │   │
│  │          │                │                 │                  │   │
│  │          ▼                ▼                 ▼                  │   │
│  │   ┌────────────┐    ┌──────────┐     ┌────────────┐           │   │
│  │   │ Humidity?  │    │  YES     │     │   Wind?    │           │   │
│  │   └─────┬──────┘    │ (Play!)  │     └─────┬──────┘           │   │
│  │    ┌────┴────┐      └──────────┘      ┌────┴────┐             │   │
│  │    ▼         ▼                        ▼         ▼             │   │
│  │ ┌──────┐ ┌──────┐                 ┌──────┐ ┌──────┐           │   │
│  │ │High  │ │Normal│                 │Weak  │ │Strong│           │   │
│  │ │ NO   │ │ YES  │                 │ YES  │ │ NO   │           │   │
│  │ └──────┘ └──────┘                 └──────┘ └──────┘           │   │
│  │                                                                  │   │
│  │  ◄── Internal Nodes (questions)                                │   │
│  │  ◄── Leaf Nodes (decisions)                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HOW TO BUILD? (Splitting Criteria)                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. GINI IMPURITY (Classification)                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Gini = 1 - Σ(pᵢ)²                                      │ │   │
│  │     │                                                        │ │   │
│  │     │ Perfect split: Gini = 0 (all same class)              │ │   │
│  │     │ Worst split: Gini = 0.5 (50-50 for binary)            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. ENTROPY / INFORMATION GAIN                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Entropy = -Σ pᵢ log₂(pᵢ)                              │ │   │
│  │     │                                                        │ │   │
│  │     │ Information Gain = Entropy(parent) - Avg(Entropy(children))│
│  │     │ Choose split with HIGHEST information gain            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. MSE (Regression)                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ MSE = (1/n) Σ(yᵢ - ȳ)²                                │ │   │
│  │     │ Choose split that minimizes MSE in children           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ADVANTAGES & DISADVANTAGES:                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Pros                        │ Cons                           │    │
│  │──────────────────────────────┼────────────────────────────────│    │
│  │  Easy to interpret           │ Prone to overfitting           │    │
│  │  Handles numerical & categorical│ Unstable (small data change)│   │
│  │  No feature scaling needed   │ Can be biased                  │    │
│  │  Handles missing values      │ Not great for continuous      │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Regularization

```
REGULARIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY REGULARIZATION?                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Prevents OVERFITTING                                        │   │
│  │  • Penalizes large coefficients                                │   │
│  │  • Simpler models generalize better                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES OF REGULARIZATION:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. L1 REGULARIZATION (LASSO)                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Cost = MSE + λ Σ|βᵢ|                                   │ │   │
│  │     │                                                        │ │   │
│  │     │ • Adds ABSOLUTE value of coefficients                 │ │   │
│  │     │ • Can shrink coefficients to EXACTLY ZERO             │ │   │
│  │     │ • Performs feature selection                          │ │   │
│  │     │                                                        │ │   │
│  │     │ from sklearn.linear_model import Lasso                │ │   │
│  │     │ model = Lasso(alpha=0.1)                               │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. L2 REGULARIZATION (RIDGE)                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Cost = MSE + λ Σβᵢ²                                    │ │   │
│  │     │                                                        │ │   │
│  │     │ • Adds SQUARED value of coefficients                  │ │   │
│  │     │ • Shrinks coefficients but NOT to zero                │ │   │
│  │     │ • Handles multicollinearity                           │ │   │
│  │     │                                                        │ │   │
│  │     │ from sklearn.linear_model import Ridge                │ │   │
│  │     │ model = Ridge(alpha=0.1)                               │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. ELASTIC NET (L1 + L2)                                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Cost = MSE + λ₁ Σ|βᵢ| + λ₂ Σβᵢ²                       │ │   │
│  │     │                                                        │ │   │
│  │     │ Combines benefits of both L1 and L2                   │ │   │
│  │     │                                                        │ │   │
│  │     │ from sklearn.linear_model import ElasticNet           │ │   │
│  │     │ model = ElasticNet(alpha=0.1, l1_ratio=0.5)           │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALIZATION:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  β₂ ▲           L1 (Diamond)        L2 (Circle)                │   │
│  │     │              ╱╲                   ____                    │   │
│  │     │             ╱  ╲                 ╱    ╲                   │   │
│  │     │            ╱    ╲               │      │                  │   │
│  │     │           ╱      ╲              │      │                  │   │
│  │     │          ╱        ╲              ╲____╱                   │   │
│  │     │         ╲          ╱                                      │   │
│  │     │          ╲        ╱                                       │   │
│  │     │           ╲      ╱                                        │   │
│  │     │            ╲    ╱                                         │   │
│  │     │             ╲  ╱                                          │   │
│  │     │              ╲╱                                           │   │
│  │     └─────────────────────────────► β₁                         │   │
│  │                                                                  │   │
│  │  L1 tends to set coefficients to exactly 0 (corners)          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Ensemble Methods

```
ENSEMBLE METHODS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS ENSEMBLE LEARNING?                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Combining MULTIPLE models to produce BETTER predictions      │   │
│  │   than any single model alone"                                 │   │
│  │                                                                  │   │
│  │  "Wisdom of the crowd"                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BAGGING (Bootstrap Aggregating)                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  ┌──────────────────┐                                  │ │   │
│  │     │  │   Full Dataset   │                                  │ │   │
│  │     │  └────────┬─────────┘                                  │ │   │
│  │     │           │ Bootstrap sampling (with replacement)     │ │   │
│  │     │    ┌──────┼──────┬──────┐                             │ │   │
│  │     │    ▼      ▼      ▼      ▼                             │ │   │
│  │     │ ┌─────┐┌─────┐┌─────┐┌─────┐                          │ │   │
│  │     │ │Set 1││Set 2││Set 3││Set n│ ← Random subsets        │ │   │
│  │     │ └──┬──┘└──┬──┘└──┬──┘└──┬──┘                          │ │   │
│  │     │    ▼      ▼      ▼      ▼                             │ │   │
│  │     │ ┌─────┐┌─────┐┌─────┐┌─────┐                          │ │   │
│  │     │ │Tree1││Tree2││Tree3││TreeN│ ← Train independently   │ │   │
│  │     │ └──┬──┘└──┬──┘└──┬──┘└──┬──┘                          │ │   │
│  │     │    └──────┴──────┴──────┘                             │ │   │
│  │     │               │                                        │ │   │
│  │     │               ▼ AGGREGATE                              │ │   │
│  │     │         ┌───────────┐                                  │ │   │
│  │     │         │ VOTE/AVG  │ → Final Prediction              │ │   │
│  │     │         └───────────┘                                  │ │   │
│  │     │                                                        │ │   │
│  │     │ Example: Random Forest                                │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. BOOSTING                                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  ┌───────┐      ┌───────┐      ┌───────┐              │ │   │
│  │     │  │Model 1│ ──►  │Model 2│ ──►  │Model 3│ ──► ...     │ │   │
│  │     │  └───┬───┘      └───┬───┘      └───┬───┘              │ │   │
│  │     │      │              │              │                   │ │   │
│  │     │      ▼              ▼              ▼                   │ │   │
│  │     │   Errors ─────► Weights ─────► Focus on               │ │   │
│  │     │   identified    updated        hard cases             │ │   │
│  │     │                                                        │ │   │
│  │     │  Each model CORRECTS errors of previous models       │ │   │
│  │     │  Sequential learning                                  │ │   │
│  │     │                                                        │ │   │
│  │     │  Examples: AdaBoost, Gradient Boosting, XGBoost      │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Random Forest

```
RANDOM FOREST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS RANDOM FOREST?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Bagging + Decision Trees + Random Feature Selection"        │   │
│  │                                                                  │   │
│  │  Many trees → Forest!                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HOW IT WORKS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Create N bootstrap samples from training data              │   │
│  │  2. For each sample, grow a decision tree:                     │   │
│  │     • At each split, consider only √p random features         │   │
│  │     • No pruning, let tree grow fully                         │   │
│  │  3. Aggregate predictions:                                     │   │
│  │     • Classification: Majority voting                         │   │
│  │     • Regression: Average                                     │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │        Random Forest (N trees)                          │   │   │
│  │  │                                                         │   │   │
│  │  │   🌳        🌳        🌳        🌳        🌳           │   │   │
│  │  │  Tree 1   Tree 2   Tree 3   Tree 4   Tree N           │   │   │
│  │  │    │         │        │        │        │             │   │   │
│  │  │  Cat=1    Cat=0    Cat=1    Cat=1    Cat=0           │   │   │
│  │  │                                                         │   │   │
│  │  │         └────────┬────────┘                            │   │   │
│  │  │                  ▼                                      │   │   │
│  │  │           MAJORITY VOTE                                │   │   │
│  │  │           Cat=1 (3/5)                                   │   │   │
│  │  │                                                         │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.ensemble import RandomForestClassifier           │   │
│  │  from sklearn.ensemble import RandomForestRegressor            │   │
│  │                                                                  │   │
│  │  # Classification                                               │   │
│  │  rf_clf = RandomForestClassifier(                              │   │
│  │      n_estimators=100,      # Number of trees                  │   │
│  │      max_depth=10,          # Max tree depth                   │   │
│  │      min_samples_split=5,   # Min samples to split            │   │
│  │      random_state=42                                           │   │
│  │  )                                                              │   │
│  │  rf_clf.fit(X_train, y_train)                                  │   │
│  │                                                                  │   │
│  │  # Feature importance                                          │   │
│  │  importances = rf_clf.feature_importances_                     │   │
│  │  for feat, imp in zip(feature_names, importances):            │   │
│  │      print(f"{feat}: {imp:.4f}")                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ADVANTAGES:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Reduces overfitting (compared to single tree)               │   │
│  │  • Handles high dimensionality                                 │   │
│  │  • Provides feature importance                                 │   │
│  │  • Works well out-of-the-box                                   │   │
│  │  • Parallelizable                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Gradient Boosting

```
GRADIENT BOOSTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONCEPT:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Build models SEQUENTIALLY, each correcting the ERRORS        │   │
│  │   (residuals) of the previous model"                           │   │
│  │                                                                  │   │
│  │  Final prediction = Sum of all weak learners                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HOW IT WORKS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Step 1: Train initial model F₀(x) = mean(y)                  │   │
│  │                                                                  │   │
│  │  Step 2: For m = 1 to M:                                       │   │
│  │    a) Compute residuals: rᵢ = yᵢ - Fₘ₋₁(xᵢ)                   │   │
│  │    b) Train weak learner hₘ on (X, r)                         │   │
│  │    c) Update: Fₘ(x) = Fₘ₋₁(x) + α × hₘ(x)                     │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  F₀     +  α×h₁   +  α×h₂   +  α×h₃   =  Final Model     ││   │
│  │  │ (mean)    (tree)    (tree)    (tree)                      ││   │
│  │  │                                                            ││   │
│  │  │  Each hₘ focuses on RESIDUALS (what F didn't capture)     ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POPULAR IMPLEMENTATIONS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. XGBoost (eXtreme Gradient Boosting)                       │   │
│  │     • Fast, regularized, handles missing values               │   │
│  │     • Winner of many Kaggle competitions                      │   │
│  │                                                                  │   │
│  │  2. LightGBM (Light Gradient Boosting Machine)                │   │
│  │     • Even faster, leaf-wise tree growth                      │   │
│  │     • Great for large datasets                                 │   │
│  │                                                                  │   │
│  │  3. CatBoost                                                   │   │
│  │     • Best for categorical features                           │   │
│  │     • Less tuning needed                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # XGBoost                                                      │   │
│  │  import xgboost as xgb                                         │   │
│  │                                                                  │   │
│  │  model = xgb.XGBClassifier(                                    │   │
│  │      n_estimators=100,                                         │   │
│  │      max_depth=6,                                              │   │
│  │      learning_rate=0.1,    # α (shrinkage)                    │   │
│  │      subsample=0.8,                                            │   │
│  │      colsample_bytree=0.8                                      │   │
│  │  )                                                              │   │
│  │  model.fit(X_train, y_train)                                   │   │
│  │                                                                  │   │
│  │  # LightGBM                                                     │   │
│  │  import lightgbm as lgb                                        │   │
│  │                                                                  │   │
│  │  model = lgb.LGBMClassifier(                                   │   │
│  │      n_estimators=100,                                         │   │
│  │      max_depth=6,                                              │   │
│  │      learning_rate=0.1                                         │   │
│  │  )                                                              │   │
│  │  model.fit(X_train, y_train)                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Support Vector Machines

```
SUPPORT VECTOR MACHINES (SVM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONCEPT:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Find the OPTIMAL HYPERPLANE that maximizes the MARGIN        │   │
│  │   between two classes"                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LINEAR SVM:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    X₂ ▲                                                        │   │
│  │       │    ○ ○ ○                                               │   │
│  │       │  ○ ⊙ ○ ○      ⊙ = Support Vectors                     │   │
│  │       │ ○ ○ ╲         (closest points to boundary)            │   │
│  │       │     ╲                                                  │   │
│  │       │      ╲◄──── Decision Boundary (hyperplane)            │   │
│  │       │       ╲                                                │   │
│  │       │ × × × ×⊗ ←── MARGIN (maximize this!)                  │   │
│  │       │  × ⊗ × ×                                               │   │
│  │       │    × × ×                                               │   │
│  │       └──────────────────────────────────► X₁                  │   │
│  │                                                                  │   │
│  │  Goal: Maximize margin = 2/||w||                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KERNEL TRICK (Non-linear SVM):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  When data is NOT linearly separable:                          │   │
│  │                                                                  │   │
│  │    Original Space              Higher Dimension                │   │
│  │    ┌─────────────┐            ┌─────────────┐                  │   │
│  │    │ ○ ○         │   Kernel   │      ○ ○ ○  │ ← Now linearly  │   │
│  │    │   × × ×     │  ─────────►│    ╱────────│   separable!    │   │
│  │    │ ○ ○         │            │ × ×         │                  │   │
│  │    └─────────────┘            └─────────────┘                  │   │
│  │                                                                  │   │
│  │  Common Kernels:                                                │   │
│  │  • Linear: K(x,y) = x·y                                        │   │
│  │  • Polynomial: K(x,y) = (x·y + c)^d                            │   │
│  │  • RBF (Gaussian): K(x,y) = exp(-γ||x-y||²)                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.svm import SVC, SVR                              │   │
│  │                                                                  │   │
│  │  # Classification                                               │   │
│  │  model = SVC(kernel='rbf', C=1.0, gamma='scale')              │   │
│  │  model.fit(X_train, y_train)                                   │   │
│  │                                                                  │   │
│  │  # C: Regularization (trade-off margin vs errors)             │   │
│  │  # gamma: Kernel coefficient (how far influence reaches)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. K-Nearest Neighbors

```
K-NEAREST NEIGHBORS (KNN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONCEPT:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Birds of a feather flock together"                          │   │
│  │                                                                  │   │
│  │  Classify new point based on the MAJORITY CLASS of its        │   │
│  │  K NEAREST NEIGHBORS                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALGORITHM:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Calculate DISTANCE from new point to all training points  │   │
│  │  2. Select K nearest neighbors                                 │   │
│  │  3. Classification: Majority vote                              │   │
│  │     Regression: Average of neighbors' values                   │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │    X₂ ▲                                                   ││   │
│  │  │       │    ○ ○                                            ││   │
│  │  │       │  ○ ○ ○ ─┐                                         ││   │
│  │  │       │     ○   │ k=3                                     ││   │
│  │  │       │    ┌────┴─┐                                       ││   │
│  │  │       │    │ ○  ★ │ ← New point                          ││   │
│  │  │       │    │ ×    │   2 ○, 1 × → Predict ○              ││   │
│  │  │       │    └──────┘                                       ││   │
│  │  │       │  × × ×                                            ││   │
│  │  │       │    × × ×                                          ││   │
│  │  │       └──────────────────────────────────► X₁             ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DISTANCE METRICS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Euclidean: √(Σ(xᵢ - yᵢ)²)     (most common)                │   │
│  │  • Manhattan: Σ|xᵢ - yᵢ|                                       │   │
│  │  • Minkowski: (Σ|xᵢ - yᵢ|^p)^(1/p)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHOOSING K:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  K=1: Very sensitive to noise (overfitting)                   │   │
│  │  K=N: All points vote (underfitting, always predicts majority)│   │
│  │                                                                  │   │
│  │  Rule of thumb: K = √N, use ODD K for binary classification  │   │
│  │  Best: Use cross-validation to find optimal K                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.neighbors import KNeighborsClassifier           │   │
│  │  from sklearn.preprocessing import StandardScaler             │   │
│  │                                                                  │   │
│  │  # IMPORTANT: KNN requires feature scaling!                   │   │
│  │  scaler = StandardScaler()                                     │   │
│  │  X_train_scaled = scaler.fit_transform(X_train)               │   │
│  │  X_test_scaled = scaler.transform(X_test)                     │   │
│  │                                                                  │   │
│  │  model = KNeighborsClassifier(n_neighbors=5)                  │   │
│  │  model.fit(X_train_scaled, y_train)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROS & CONS:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Pros                       │ Cons                            │    │
│  │─────────────────────────────┼─────────────────────────────────│    │
│  │  Simple, no training        │ Slow prediction (calculates    │    │
│  │  No assumptions about data  │   all distances)                │    │
│  │  Works well with small data │ Memory-intensive                │    │
│  │                             │ Sensitive to irrelevant features│   │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SUPERVISED LEARNING:                                                   │
│  • Learning from labeled data (X → Y)                                 │
│  • Classification (discrete) vs Regression (continuous)              │
│                                                                         │
│  LINEAR MODELS:                                                         │
│  • Linear Regression: ŷ = β₀ + β₁x (minimize MSE)                    │
│  • Logistic Regression: Sigmoid function, probability output         │
│  • Regularization: L1 (Lasso), L2 (Ridge), Elastic Net              │
│                                                                         │
│  DECISION TREES:                                                        │
│  • Sequential questions (splits) based on features                   │
│  • Gini impurity, Entropy for splitting                              │
│  • Easy to interpret but prone to overfitting                        │
│                                                                         │
│  ENSEMBLE METHODS:                                                      │
│  • Bagging: Random Forest (parallel trees, voting)                   │
│  • Boosting: XGBoost, LightGBM (sequential, correct errors)         │
│                                                                         │
│  OTHER ALGORITHMS:                                                      │
│  • SVM: Maximize margin, kernel trick for non-linear                 │
│  • KNN: Lazy learning, majority vote of K neighbors                  │
│                                                                         │
│  KEY INSIGHTS:                                                          │
│  • No single best algorithm - depends on data                        │
│  • Start simple, add complexity if needed                            │
│  • Feature engineering often more important than algorithm           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan perbedaan Linear Regression dan Logistic Regression!

2. Apa fungsi sigmoid dan mengapa digunakan dalam Logistic Regression?

3. Bagaimana Decision Tree memilih fitur untuk splitting?

4. Apa perbedaan Bagging dan Boosting?

5. Jelaskan cara kerja Random Forest!

6. Mengapa XGBoost sering memenangkan kompetisi ML?

7. Apa yang dimaksud dengan Support Vector dan Margin pada SVM?

8. Mengapa KNN memerlukan feature scaling?
```

---

## 13. Referensi

1. Géron, A. - Hands-On Machine Learning with Scikit-Learn
2. James, G. - An Introduction to Statistical Learning
3. Hastie, T. - The Elements of Statistical Learning

---

## 14. Topik Selanjutnya

**Unsupervised Learning**
- Clustering (K-Means, Hierarchical, DBSCAN)
- Dimensionality Reduction (PCA, t-SNE)
- Anomaly Detection
