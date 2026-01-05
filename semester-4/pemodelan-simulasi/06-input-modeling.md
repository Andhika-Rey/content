# Input Modeling
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** input modeling, distribution fitting, parameter estimation, goodness-of-fit, data collection

---

## 1. Pendahuluan

```
INPUT MODELING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU INPUT MODELING?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses mengidentifikasi dan memilih PROBABILITY DISTRIBUTIONS │   │
│  │   yang merepresentasikan INPUT RANDOM dalam simulasi"           │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  REAL DATA ──► ANALYSIS ──► DISTRIBUTION ──► SIMULATION  ││   │
│  │  │  (Collected)   (Fitting)    (Model)         (Input)       ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA INPUT MODELING PENTING?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Garbage In, Garbage Out"                                     │   │
│  │                                                                  │   │
│  │  • Wrong input distributions → Invalid simulation results     │   │
│  │  • Input modeling adalah CRITICAL STEP dalam simulasi         │   │
│  │  • 30-50% effort in simulation study                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INPUT MODELING PROCESS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. COLLECT DATA          → Gather real-world observations    │   │
│  │  2. ANALYZE DATA          → Histogram, summary statistics     │   │
│  │  3. HYPOTHESIZE DIST      → Choose candidate distributions    │   │
│  │  4. ESTIMATE PARAMETERS   → MLE, MoM                          │   │
│  │  5. TEST GOODNESS-OF-FIT  → Chi-square, K-S, A-D tests       │   │
│  │  6. SELECT DISTRIBUTION   → Best fit or use empirical        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami proses input modeling                                     │
│  • Menguasai teknik distribution fitting                              │
│  • Mampu melakukan parameter estimation dan goodness-of-fit tests     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Collection

```
DATA COLLECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS DATA UNTUK SIMULASI:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INTER-ARRIVAL TIMES                                        │   │
│  │     • Time between consecutive arrivals                        │   │
│  │     • Often modeled as Exponential (Poisson process)          │   │
│  │                                                                  │   │
│  │  2. SERVICE TIMES                                               │   │
│  │     • Time to complete service                                 │   │
│  │     • Exponential, Normal, Lognormal, Triangular              │   │
│  │                                                                  │   │
│  │  3. BATCH SIZES                                                 │   │
│  │     • Number of items in a batch                               │   │
│  │     • Discrete distributions                                   │   │
│  │                                                                  │   │
│  │  4. DEMAND/QUANTITIES                                           │   │
│  │     • Customer orders, inventory demand                        │   │
│  │     • Poisson, Normal                                          │   │
│  │                                                                  │   │
│  │  5. TIME TO FAILURE                                             │   │
│  │     • Equipment reliability                                    │   │
│  │     • Weibull, Exponential                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA COLLECTION METHODS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DIRECT OBSERVATION                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Time study, work sampling                           │ │   │
│  │     │ • Stopwatch measurements                               │ │   │
│  │     │ • Most accurate but time-consuming                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. HISTORICAL RECORDS                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Transaction logs, databases                         │ │   │
│  │     │ • Already available but may be incomplete            │ │   │
│  │     │ • Check data quality!                                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. EXPERT JUDGMENT                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • When no data available                              │ │   │
│  │     │ • Ask for min, most likely, max → Triangular         │ │   │
│  │     │ • Subject to bias                                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SAMPLE SIZE CONSIDERATIONS:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Minimum: 20-30 observations (very rough)                   │   │
│  │  • Recommended: 100+ observations                              │   │
│  │  • Ideal: 200+ for reliable distribution fitting              │   │
│  │                                                                  │   │
│  │  More data → More confidence in fitted distribution           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Exploratory Data Analysis

```
EXPLORATORY DATA ANALYSIS (EDA)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH PERTAMA: VISUALIZE & SUMMARIZE                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. HISTOGRAM                                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Freq.                                                  │ │   │
│  │     │  ▲     ▄▄▄                                             │ │   │
│  │     │  │   ▄▄███▄▄                                           │ │   │
│  │     │  │  ▄██████████▄                                       │ │   │
│  │     │  │ ███████████████▄                                    │ │   │
│  │     │  └──────────────────────► Value                        │ │   │
│  │     │                                                        │ │   │
│  │     │  Shows: Shape, center, spread, outliers               │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. SUMMARY STATISTICS                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Mean (x̄)                                            │ │   │
│  │     │ • Variance (s²), Standard Deviation (s)                │ │   │
│  │     │ • Min, Max, Range                                      │ │   │
│  │     │ • Coefficient of Variation: CV = s/x̄                  │ │   │
│  │     │ • Skewness (symmetry)                                  │ │   │
│  │     │ • Kurtosis (tail heaviness)                           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. BOX PLOT                                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  ○───┬──[═══╪═══]──┬───────○                          │ │   │
│  │     │  min Q1    med   Q3       max                          │ │   │
│  │     │      ↑IQR-1.5        IQR+1.5↑                          │ │   │
│  │     │                  o outliers                            │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SHAPE IDENTIFICATION:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Shape             │ Possible Distribution                    │    │
│  │────────────────────┼──────────────────────────────────────────│    │
│  │  Symmetric bell    │ Normal                                   │    │
│  │  Right-skewed      │ Exponential, Lognormal, Weibull         │    │
│  │  Left-skewed       │ Weibull (shape < 1)                      │    │
│  │  Flat/uniform      │ Uniform                                  │    │
│  │  J-shaped          │ Exponential                              │    │
│  │  Discrete spikes   │ Poisson, Binomial                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Distribution Selection

```
DISTRIBUTION SELECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHOOSING CANDIDATE DISTRIBUTIONS:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Consider:                                                      │   │
│  │  • Physical/logical basis                                      │   │
│  │  • Shape of histogram                                          │   │
│  │  • Domain (bounded, unbounded)                                 │   │
│  │  • Discrete vs Continuous                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON DISTRIBUTIONS FOR SIMULATION:                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CONTINUOUS DISTRIBUTIONS:                                      │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ Distribution │ Params    │ Typical Use                    ││   │
│  │  │──────────────┼───────────┼────────────────────────────────││   │
│  │  │ Exponential  │ λ         │ Interarrival, service times   ││   │
│  │  │ Normal       │ μ, σ      │ Measurement errors, dimensions││   │
│  │  │ Lognormal    │ μ, σ      │ Task times, income            ││   │
│  │  │ Weibull      │ α, β      │ Reliability, time-to-failure  ││   │
│  │  │ Gamma        │ α, β      │ Service times (peaked)        ││   │
│  │  │ Triangular   │ a, c, b   │ Task durations (estimates)    ││   │
│  │  │ Uniform      │ a, b      │ Random selection              ││   │
│  │  │ Beta         │ α, β      │ Proportions, project times    ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  DISCRETE DISTRIBUTIONS:                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ Distribution │ Params │ Typical Use                       ││   │
│  │  │──────────────┼────────┼───────────────────────────────────││   │
│  │  │ Poisson      │ λ      │ Arrivals per time, defects       ││   │
│  │  │ Binomial     │ n, p   │ Pass/fail counts                 ││   │
│  │  │ Geometric    │ p      │ Trials until success             ││   │
│  │  │ Discrete Uniform│ a,b │ Random integer selection         ││   │
│  │  │ Empirical    │ data   │ When no standard fits            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DECISION TREE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              Is data DISCRETE?                                 │   │
│  │                    │                                            │   │
│  │            YES ────┴──── NO                                    │   │
│  │             │              │                                    │   │
│  │             ▼              ▼                                    │   │
│  │      Count data?    Bounded range?                             │   │
│  │         │                  │                                    │   │
│  │     YES │ NO          YES │ NO                                 │   │
│  │        ▼  ▼              ▼  ▼                                  │   │
│  │    Poisson Binomial   Uniform  Right-skewed?                   │   │
│  │    Geometric          Triangular    │                          │   │
│  │    Neg.Binomial       Beta     YES │ NO                        │   │
│  │                                   ▼  ▼                          │   │
│  │                            Exponential Normal                   │   │
│  │                            Lognormal   t-dist                  │   │
│  │                            Weibull                              │   │
│  │                            Gamma                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Parameter Estimation

```
PARAMETER ESTIMATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METHODS OF PARAMETER ESTIMATION:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. METHOD OF MOMENTS (MoM)                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Match SAMPLE MOMENTS to THEORETICAL MOMENTS         │ │   │
│  │     │ • Simple, intuitive                                    │ │   │
│  │     │ • May produce invalid estimates                       │ │   │
│  │     │                                                        │ │   │
│  │     │ Sample mean: x̄ = Σx_i / n                             │ │   │
│  │     │ Sample variance: s² = Σ(x_i - x̄)² / (n-1)             │ │   │
│  │     │                                                        │ │   │
│  │     │ Set: x̄ = E[X] and s² = Var(X), solve for params      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. MAXIMUM LIKELIHOOD ESTIMATION (MLE)                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Find params that MAXIMIZE LIKELIHOOD of data        │ │   │
│  │     │ • Statistically optimal (asymptotically)              │ │   │
│  │     │ • Preferred method                                     │ │   │
│  │     │                                                        │ │   │
│  │     │ L(θ) = Π f(x_i; θ)   (likelihood function)            │ │   │
│  │     │ θ̂ = argmax L(θ)     (MLE estimate)                   │ │   │
│  │     │                                                        │ │   │
│  │     │ Often solve: d(log L)/dθ = 0                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXAMPLES:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  EXPONENTIAL (rate λ):                                          │   │
│  │  MLE: λ̂ = 1/x̄  (reciprocal of sample mean)                    │   │
│  │                                                                  │   │
│  │  NORMAL (μ, σ²):                                                │   │
│  │  MLE: μ̂ = x̄,  σ̂² = Σ(x_i - x̄)²/n                           │   │
│  │                                                                  │   │
│  │  POISSON (λ):                                                   │   │
│  │  MLE: λ̂ = x̄  (sample mean)                                    │   │
│  │                                                                  │   │
│  │  UNIFORM (a, b):                                                │   │
│  │  MLE: â = min(x_i),  b̂ = max(x_i)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON EXAMPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from scipy import stats                                        │   │
│  │  import numpy as np                                             │   │
│  │                                                                  │   │
│  │  # Sample data (service times)                                  │   │
│  │  data = [2.1, 3.5, 1.8, 4.2, 2.9, 3.1, 2.5, 3.8, 2.2, 3.4]     │   │
│  │                                                                  │   │
│  │  # Fit Exponential                                              │   │
│  │  loc, scale = stats.expon.fit(data)                            │   │
│  │  print(f"Exponential: λ = {1/scale:.3f}")                      │   │
│  │                                                                  │   │
│  │  # Fit Normal                                                   │   │
│  │  mu, sigma = stats.norm.fit(data)                              │   │
│  │  print(f"Normal: μ = {mu:.3f}, σ = {sigma:.3f}")               │   │
│  │                                                                  │   │
│  │  # Fit Gamma                                                    │   │
│  │  a, loc, scale = stats.gamma.fit(data)                         │   │
│  │  print(f"Gamma: α = {a:.3f}, β = {scale:.3f}")                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Goodness-of-Fit Tests

```
GOODNESS-OF-FIT TESTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Test if data FITS a hypothesized distribution                │
│                                                                         │
│  HYPOTHESIS:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  H₀: Data comes from the specified distribution                │   │
│  │  H₁: Data does NOT come from the specified distribution        │   │
│  │                                                                  │   │
│  │  If p-value > α (typically 0.05): Do NOT reject H₀            │   │
│  │  If p-value ≤ α: Reject H₀ (poor fit)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON TESTS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CHI-SQUARE TEST                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Compares OBSERVED vs EXPECTED frequencies           │ │   │
│  │     │ • Data grouped into bins (histogram)                  │ │   │
│  │     │ • Works for discrete and continuous                   │ │   │
│  │     │ • Requires at least 5 observations per bin            │ │   │
│  │     │                                                        │ │   │
│  │     │ χ² = Σ (O_i - E_i)² / E_i                             │ │   │
│  │     │                                                        │ │   │
│  │     │ df = k - 1 - m  (k=bins, m=estimated parameters)      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. KOLMOGOROV-SMIRNOV (K-S) TEST                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Compares EMPIRICAL CDF vs THEORETICAL CDF           │ │   │
│  │     │ • Continuous data only                                 │ │   │
│  │     │ • No binning required                                  │ │   │
│  │     │ • More powerful for small samples                     │ │   │
│  │     │                                                        │ │   │
│  │     │ D = max|F_n(x) - F(x)|                                │ │   │
│  │     │                                                        │ │   │
│  │     │ F_n(x)      F(x) (theoretical)                        │ │   │
│  │     │  ▲  ┌─┐      ╱                                        │ │   │
│  │     │  │ ─┘ └─    ╱  ← Maximum difference D                 │ │   │
│  │     │  │        _╱                                          │ │   │
│  │     │  └────────────► x                                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. ANDERSON-DARLING (A-D) TEST                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Modified K-S with more weight on TAILS              │ │   │
│  │     │ • Better for detecting tail differences               │ │   │
│  │     │ • More powerful than K-S                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Test           │ Data Type  │ Strength                       │    │
│  │─────────────────┼────────────┼────────────────────────────────│    │
│  │  Chi-Square     │ Any        │ General purpose, interpretable │    │
│  │  K-S            │ Continuous │ No binning, small samples      │    │
│  │  Anderson-Darling│ Continuous│ Sensitive to tails            │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Python Distribution Fitting

```
PYTHON DISTRIBUTION FITTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMPLETE FITTING WORKFLOW:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import numpy as np                                             │   │
│  │  import matplotlib.pyplot as plt                                │   │
│  │  from scipy import stats                                        │   │
│  │                                                                  │   │
│  │  # 1. LOAD/GENERATE DATA                                        │   │
│  │  data = np.array([2.1, 3.5, 1.8, 4.2, 2.9, 3.1, 2.5,           │   │
│  │                   3.8, 2.2, 3.4, 1.5, 4.5, 2.8, 3.2, 2.6])     │   │
│  │                                                                  │   │
│  │  # 2. EXPLORATORY ANALYSIS                                      │   │
│  │  print(f"Mean: {np.mean(data):.2f}")                           │   │
│  │  print(f"Std:  {np.std(data):.2f}")                            │   │
│  │  print(f"Min:  {np.min(data):.2f}")                            │   │
│  │  print(f"Max:  {np.max(data):.2f}")                            │   │
│  │                                                                  │   │
│  │  plt.hist(data, bins=10, density=True, alpha=0.7)              │   │
│  │  plt.title("Histogram")                                         │   │
│  │  plt.show()                                                     │   │
│  │                                                                  │   │
│  │  # 3. FIT MULTIPLE DISTRIBUTIONS                                │   │
│  │  distributions = ['expon', 'norm', 'gamma', 'lognorm']         │   │
│  │                                                                  │   │
│  │  results = []                                                   │   │
│  │  for dist_name in distributions:                                │   │
│  │      dist = getattr(stats, dist_name)                          │   │
│  │      params = dist.fit(data)                                   │   │
│  │                                                                  │   │
│  │      # K-S test                                                 │   │
│  │      ks_stat, p_value = stats.kstest(data, dist_name,          │   │
│  │                                       args=params)              │   │
│  │                                                                  │   │
│  │      results.append({                                           │   │
│  │          'dist': dist_name,                                    │   │
│  │          'params': params,                                      │   │
│  │          'ks_stat': ks_stat,                                   │   │
│  │          'p_value': p_value                                    │   │
│  │      })                                                         │   │
│  │      print(f"{dist_name}: KS={ks_stat:.4f}, p={p_value:.4f}")  │   │
│  │                                                                  │   │
│  │  # 4. SELECT BEST FIT (highest p-value)                        │   │
│  │  best = max(results, key=lambda x: x['p_value'])               │   │
│  │  print(f"\nBest fit: {best['dist']} (p={best['p_value']:.4f}")│   │
│  │                                                                  │   │
│  │  # 5. VISUAL COMPARISON                                         │   │
│  │  x = np.linspace(min(data), max(data), 100)                    │   │
│  │  dist = getattr(stats, best['dist'])                           │   │
│  │  pdf = dist.pdf(x, *best['params'])                            │   │
│  │                                                                  │   │
│  │  plt.hist(data, bins=10, density=True, alpha=0.7)              │   │
│  │  plt.plot(x, pdf, 'r-', lw=2, label=best['dist'])              │   │
│  │  plt.legend()                                                   │   │
│  │  plt.show()                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OUTPUT EXAMPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  expon: KS=0.2341, p=0.1523                                    │   │
│  │  norm:  KS=0.1123, p=0.5821                                    │   │
│  │  gamma: KS=0.0987, p=0.7234                                    │   │
│  │  lognorm: KS=0.1456, p=0.4123                                  │   │
│  │                                                                  │   │
│  │  Best fit: gamma (p=0.7234)                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Empirical Distributions

```
EMPIRICAL DISTRIBUTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHEN TO USE EMPIRICAL DISTRIBUTION:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • No theoretical distribution fits well                       │   │
│  │  • Data has unusual shape (multimodal, heavy tails)           │   │
│  │  • Limited data but want to preserve actual values            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METHODS:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. TABLE LOOKUP (Discrete Empirical)                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Store all observed values with frequencies           │ │   │
│  │     │ • Sample randomly from table                           │ │   │
│  │     │                                                        │ │   │
│  │     │ Value : | 1  | 2  | 3  | 4  | 5  |                    │ │   │
│  │     │ Count : | 10 | 25 | 40 | 15 | 10 |                    │ │   │
│  │     │ Prob  : |.10 |.25 |.40 |.15 |.10 | = 1.00             │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. RESAMPLING (Bootstrap)                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Randomly select WITH REPLACEMENT from data          │ │   │
│  │     │ • Each observation equally likely                     │ │   │
│  │     │                                                        │ │   │
│  │     │ Data: [2.1, 3.5, 1.8, 4.2, 2.9]                       │ │   │
│  │     │ Resample: random.choice(data)                         │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. KERNEL DENSITY ESTIMATION (KDE)                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Smooth the empirical distribution                   │ │   │
│  │     │ • Creates continuous PDF from discrete data           │ │   │
│  │     │ • Bandwidth controls smoothness                       │ │   │
│  │     │                                                        │ │   │
│  │     │ from scipy import stats                               │ │   │
│  │     │ kde = stats.gaussian_kde(data)                        │ │   │
│  │     │ sample = kde.resample(n)                              │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CAUTION:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Cannot generate values OUTSIDE observed range              │   │
│  │  • May overfit to specific sample                             │   │
│  │  • Prefer theoretical distributions when possible             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INPUT MODELING PROCESS:                                                │
│  1. Collect data (observation, historical, expert)                    │
│  2. Exploratory analysis (histogram, statistics)                      │
│  3. Hypothesize distributions                                         │
│  4. Estimate parameters (MoM, MLE)                                    │
│  5. Test goodness-of-fit                                              │
│  6. Select best distribution                                          │
│                                                                         │
│  DATA ANALYSIS:                                                         │
│  • Histogram untuk visual shape                                       │
│  • Summary statistics: mean, variance, skewness                       │
│  • Box plot untuk outliers                                            │
│                                                                         │
│  PARAMETER ESTIMATION:                                                  │
│  • Method of Moments (MoM): Match sample moments                     │
│  • Maximum Likelihood (MLE): Maximize probability (preferred)         │
│                                                                         │
│  GOODNESS-OF-FIT TESTS:                                                 │
│  • Chi-Square: Observed vs Expected frequencies                       │
│  • Kolmogorov-Smirnov: Empirical vs Theoretical CDF                  │
│  • Anderson-Darling: Sensitive to tails                               │
│                                                                         │
│  EMPIRICAL DISTRIBUTION:                                                │
│  • Use when no theoretical fits                                       │
│  • Resampling, Table lookup, KDE                                      │
│                                                                         │
│  TOOLS: scipy.stats (Python), Arena Input Analyzer, ExpertFit        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan langkah-langkah input modeling dalam simulasi!

2. Sebutkan 3 metode pengumpulan data untuk simulasi!

3. Berapa minimum sample size yang direkomendasikan untuk 
   distribution fitting?

4. Jelaskan perbedaan Method of Moments dan Maximum Likelihood 
   Estimation!

5. Bagaimana cara menentukan parameter Exponential distribution 
   dari data?

6. Jelaskan 3 jenis goodness-of-fit test dan kapan menggunakannya!

7. Kapan sebaiknya menggunakan Empirical Distribution?
```

---

## 11. Referensi

1. Law, A.M. - Simulation Modeling and Analysis (Ch. 6)
2. Banks, J. - Discrete-Event System Simulation (Ch. 9)
3. SciPy Statistics Documentation

---

## 12. Topik Selanjutnya

**Output Analysis**
- Point Estimation
- Confidence Intervals
- Replication Method
