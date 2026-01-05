# Probability and Statistics for Simulation
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** probability, statistics, random variable, distribution, expected value, variance

---

## 1. Pendahuluan

```
PROBABILITY AND STATISTICS FOR SIMULATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA PROBABILITY & STATISTICS?                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Simulasi STOCHASTIC memerlukan pemahaman:                      │   │
│  │                                                                  │   │
│  │  1. PROBABILITY                                                 │   │
│  │     • Mengukur ketidakpastian kejadian                         │   │
│  │     • Dasar untuk random events dalam simulasi                 │   │
│  │                                                                  │   │
│  │  2. RANDOM VARIABLES                                            │   │
│  │     • Model untuk quantities yang bervariasi                   │   │
│  │     • Arrival times, service times, demands                    │   │
│  │                                                                  │   │
│  │  3. PROBABILITY DISTRIBUTIONS                                   │   │
│  │     • Pattern dari random events                               │   │
│  │     • Input modeling untuk simulasi                            │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  REAL WORLD     PROBABILITY      SIMULATION                ││   │
│  │  │  RANDOMNESS ──► DISTRIBUTION ──► MODEL                     ││   │
│  │  │  (Data)         (Pattern)        (Random variates)         ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep probability dan random variable                    │
│  • Menguasai probability distributions untuk simulasi                 │
│  • Memahami statistical measures dan aplikasinya                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Probability

```
KONSEP PROBABILITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI PROBABILITY:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Ukuran KEMUNGKINAN suatu kejadian akan terjadi"              │   │
│  │                                                                  │   │
│  │  P(A) = Number of favorable outcomes                           │   │
│  │         ─────────────────────────────                           │   │
│  │         Total number of outcomes                                │   │
│  │                                                                  │   │
│  │  Range: 0 ≤ P(A) ≤ 1                                           │   │
│  │  • P(A) = 0  : Impossible event                                │   │
│  │  • P(A) = 1  : Certain event                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TERMINOLOGY:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  EXPERIMENT    : Proses yang menghasilkan outcome              │   │
│  │  SAMPLE SPACE  : Semua possible outcomes (S atau Ω)            │   │
│  │  EVENT         : Subset dari sample space                      │   │
│  │                                                                  │   │
│  │  Contoh: Roll a die                                            │   │
│  │  • Sample Space: S = {1, 2, 3, 4, 5, 6}                       │   │
│  │  • Event A (even): A = {2, 4, 6}                              │   │
│  │  • P(A) = 3/6 = 0.5                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROBABILITY RULES:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. COMPLEMENT                                                  │   │
│  │     P(A') = 1 - P(A)                                           │   │
│  │                                                                  │   │
│  │  2. ADDITION (OR)                                               │   │
│  │     P(A ∪ B) = P(A) + P(B) - P(A ∩ B)                          │   │
│  │     If mutually exclusive: P(A ∪ B) = P(A) + P(B)              │   │
│  │                                                                  │   │
│  │  3. MULTIPLICATION (AND)                                        │   │
│  │     P(A ∩ B) = P(A) × P(B|A)                                   │   │
│  │     If independent: P(A ∩ B) = P(A) × P(B)                     │   │
│  │                                                                  │   │
│  │  4. CONDITIONAL                                                 │   │
│  │     P(A|B) = P(A ∩ B) / P(B)                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Random Variables

```
RANDOM VARIABLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU RANDOM VARIABLE?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Fungsi yang memetakan outcome ke nilai NUMERIK"              │   │
│  │                                                                  │   │
│  │  X : S → R (dari sample space ke bilangan real)                │   │
│  │                                                                  │   │
│  │  Contoh: X = jumlah customer yang datang per jam               │   │
│  │          Y = waktu service seorang customer                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS RANDOM VARIABLE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DISCRETE                        CONTINUOUS                    │   │
│  │  ┌────────────────────┐         ┌────────────────────┐         │   │
│  │  │ Nilai COUNTABLE    │         │ Nilai dalam RANGE  │         │   │
│  │  │ (dapat dihitung)   │         │ (tak terhingga)    │         │   │
│  │  │                    │         │                    │         │   │
│  │  │ P(X)               │         │ f(x)               │         │   │
│  │  │  ▲                 │         │  ▲                 │         │   │
│  │  │  │ ▌ ▌             │         │  │  /\             │         │   │
│  │  │  │ ▌ ▌ ▌           │         │  │ /  \            │         │   │
│  │  │  │ ▌ ▌ ▌ ▌         │         │  │/    \___        │         │   │
│  │  │  └───────── X      │         │  └─────────── x    │         │   │
│  │  │  0  1  2  3  4     │         │                    │         │   │
│  │  └────────────────────┘         └────────────────────┘         │   │
│  │                                                                  │   │
│  │  Contoh:                        Contoh:                        │   │
│  │  • # customers                  • Service time                 │   │
│  │  • # defects                    • Waiting time                 │   │
│  │  • # arrivals                   • Inter-arrival time           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROBABILITY FUNCTIONS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DISCRETE: PMF (Probability Mass Function)                     │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  p(x) = P(X = x)                                          ││   │
│  │  │  • Σ p(x) = 1                                             ││   │
│  │  │  • 0 ≤ p(x) ≤ 1                                           ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  CONTINUOUS: PDF (Probability Density Function)                │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  f(x) ≥ 0                                                  ││   │
│  │  │  ∫ f(x)dx = 1                                             ││   │
│  │  │  P(a ≤ X ≤ b) = ∫[a,b] f(x)dx                             ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  CDF (Cumulative Distribution Function)                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  F(x) = P(X ≤ x)                                          ││   │
│  │  │  0 ≤ F(x) ≤ 1                                             ││   │
│  │  │  F(x) is non-decreasing                                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Expected Value and Variance

```
EXPECTED VALUE AND VARIANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EXPECTED VALUE (Mean, μ):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Nilai RATA-RATA yang diharapkan dari random variable"        │   │
│  │                                                                  │   │
│  │  DISCRETE:                                                      │   │
│  │  E[X] = Σ x · p(x)                                             │   │
│  │                                                                  │   │
│  │  CONTINUOUS:                                                    │   │
│  │  E[X] = ∫ x · f(x) dx                                          │   │
│  │                                                                  │   │
│  │  Contoh (Discrete):                                            │   │
│  │  X = {1, 2, 3} with p(1)=0.2, p(2)=0.5, p(3)=0.3              │   │
│  │  E[X] = 1(0.2) + 2(0.5) + 3(0.3) = 0.2 + 1.0 + 0.9 = 2.1      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VARIANCE (σ²):                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Ukuran PENYEBARAN nilai dari mean"                           │   │
│  │                                                                  │   │
│  │  Var(X) = E[(X - μ)²] = E[X²] - (E[X])²                        │   │
│  │                                                                  │   │
│  │  DISCRETE:                                                      │   │
│  │  Var(X) = Σ (x - μ)² · p(x)                                    │   │
│  │                                                                  │   │
│  │  CONTINUOUS:                                                    │   │
│  │  Var(X) = ∫ (x - μ)² · f(x) dx                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STANDARD DEVIATION (σ):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  σ = √Var(X) = √σ²                                             │   │
│  │                                                                  │   │
│  │  Dalam satuan SAMA dengan random variable (bukan squared)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROPERTIES:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  E[aX + b] = aE[X] + b                                         │   │
│  │  Var(aX + b) = a²Var(X)                                        │   │
│  │  E[X + Y] = E[X] + E[Y]                                        │   │
│  │  Var(X + Y) = Var(X) + Var(Y) + 2Cov(X,Y)                     │   │
│  │  If independent: Var(X + Y) = Var(X) + Var(Y)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Discrete Distributions

```
DISCRETE DISTRIBUTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BERNOULLI DISTRIBUTION                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Single trial dengan 2 outcomes (success/failure)              │   │
│  │                                                                  │   │
│  │  X ∈ {0, 1}                                                    │   │
│  │  P(X=1) = p    (success)                                       │   │
│  │  P(X=0) = 1-p  (failure)                                       │   │
│  │                                                                  │   │
│  │  E[X] = p                                                       │   │
│  │  Var(X) = p(1-p)                                               │   │
│  │                                                                  │   │
│  │  Contoh: Customer buys (1) or not (0)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BINOMIAL DISTRIBUTION                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  n independent Bernoulli trials                                │   │
│  │                                                                  │   │
│  │  X = number of successes in n trials                           │   │
│  │  X ~ Bin(n, p)                                                 │   │
│  │                                                                  │   │
│  │  P(X=k) = C(n,k) · p^k · (1-p)^(n-k)                          │   │
│  │                                                                  │   │
│  │  E[X] = np                                                      │   │
│  │  Var(X) = np(1-p)                                              │   │
│  │                                                                  │   │
│  │  Contoh: 10 customers, each buys with p=0.3                   │   │
│  │          What's P(3 customers buy)?                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. POISSON DISTRIBUTION                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Number of events in a fixed interval                          │   │
│  │  (when events occur at constant average rate)                 │   │
│  │                                                                  │   │
│  │  X ~ Poisson(λ)                                                │   │
│  │                                                                  │   │
│  │  P(X=k) = (λ^k · e^(-λ)) / k!                                 │   │
│  │                                                                  │   │
│  │  E[X] = λ                                                       │   │
│  │  Var(X) = λ                                                    │   │
│  │                                                                  │   │
│  │  ★ SANGAT PENTING untuk simulasi arrivals ★                   │   │
│  │                                                                  │   │
│  │  Contoh: λ = 5 customers/hour                                  │   │
│  │          What's P(exactly 3 customers in next hour)?           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. GEOMETRIC DISTRIBUTION                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Number of trials until FIRST success                          │   │
│  │                                                                  │   │
│  │  X ~ Geom(p)                                                   │   │
│  │  P(X=k) = (1-p)^(k-1) · p                                      │   │
│  │                                                                  │   │
│  │  E[X] = 1/p                                                     │   │
│  │  Var(X) = (1-p)/p²                                             │   │
│  │                                                                  │   │
│  │  Contoh: How many customers until first sale?                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Continuous Distributions

```
CONTINUOUS DISTRIBUTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. UNIFORM DISTRIBUTION                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Equal probability across interval [a, b]                      │   │
│  │                                                                  │   │
│  │  X ~ Uniform(a, b)                                             │   │
│  │                                                                  │   │
│  │  f(x) = 1/(b-a)  for a ≤ x ≤ b                                 │   │
│  │                                                                  │   │
│  │  f(x)                                                          │   │
│  │   ▲     ┌────────────┐                                         │   │
│  │   │     │            │                                         │   │
│  │   └─────┴────────────┴───► x                                   │   │
│  │         a            b                                         │   │
│  │                                                                  │   │
│  │  E[X] = (a+b)/2                                                │   │
│  │  Var(X) = (b-a)²/12                                            │   │
│  │                                                                  │   │
│  │  ★ U(0,1) adalah dasar random number generation ★             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. EXPONENTIAL DISTRIBUTION                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Time between events in Poisson process                         │   │
│  │  (MEMORYLESS property)                                         │   │
│  │                                                                  │   │
│  │  X ~ Exp(λ)   atau   X ~ Exp(β) where β = 1/λ                  │   │
│  │                                                                  │   │
│  │  f(x) = λe^(-λx)  for x ≥ 0                                    │   │
│  │                                                                  │   │
│  │  f(x)                                                          │   │
│  │   ▲                                                            │   │
│  │   │\                                                           │   │
│  │   │ \                                                          │   │
│  │   │  \_____                                                    │   │
│  │   └──────────────► x                                           │   │
│  │                                                                  │   │
│  │  E[X] = 1/λ = β                                                │   │
│  │  Var(X) = 1/λ² = β²                                            │   │
│  │                                                                  │   │
│  │  ★ SANGAT PENTING untuk inter-arrival times ★                 │   │
│  │                                                                  │   │
│  │  Contoh: λ=5/hour → avg inter-arrival = 1/5 hour = 12 min     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. NORMAL (GAUSSIAN) DISTRIBUTION                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Bell-shaped, symmetric distribution                           │   │
│  │                                                                  │   │
│  │  X ~ N(μ, σ²)                                                  │   │
│  │                                                                  │   │
│  │  f(x) = (1/σ√2π) · e^(-(x-μ)²/2σ²)                            │   │
│  │                                                                  │   │
│  │  f(x)                                                          │   │
│  │   ▲       ∩                                                    │   │
│  │   │      / \                                                   │   │
│  │   │     /   \                                                  │   │
│  │   │   _/     \_                                                │   │
│  │   └─────────────► x                                            │   │
│  │         μ                                                      │   │
│  │                                                                  │   │
│  │  E[X] = μ                                                       │   │
│  │  Var(X) = σ²                                                   │   │
│  │                                                                  │   │
│  │  Standard Normal: Z ~ N(0, 1)                                  │   │
│  │  Z = (X - μ)/σ                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. TRIANGULAR DISTRIBUTION                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Defined by min (a), mode (c), max (b)                         │   │
│  │  Used when only estimates available                            │   │
│  │                                                                  │   │
│  │  X ~ Triangular(a, c, b)                                       │   │
│  │                                                                  │   │
│  │  f(x)                                                          │   │
│  │   ▲          /\                                                │   │
│  │   │         /  \                                               │   │
│  │   │        /    \                                              │   │
│  │   │       /      \                                             │   │
│  │   └──────/────────\──────► x                                   │   │
│  │         a    c    b                                            │   │
│  │                                                                  │   │
│  │  E[X] = (a + b + c)/3                                          │   │
│  │                                                                  │   │
│  │  Contoh: Service time min=2, mode=5, max=10 minutes           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Relationships in Simulation

```
DISTRIBUTION RELATIONSHIPS IN SIMULATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POISSON-EXPONENTIAL RELATIONSHIP:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  If arrivals follow POISSON(λ) process:                        │   │
│  │  Then inter-arrival times follow EXPONENTIAL(λ)                │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  POISSON                    EXPONENTIAL                   ││   │
│  │  │  ───────                    ───────────                   ││   │
│  │  │  # arrivals per hour       Time between arrivals         ││   │
│  │  │  λ = 5 customers/hr        β = 1/5 hr = 12 min avg       ││   │
│  │  │                                                            ││   │
│  │  │     │ │   │  │ │  │ ───► Time                             ││   │
│  │  │     ↑─↑───↑──↑─↑──↑                                       ││   │
│  │  │     Arrivals      Inter-arrival times                     ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON SIMULATION SCENARIOS:                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Phenomenon          │ Distribution        │ Parameters      │    │
│  │──────────────────────┼─────────────────────┼─────────────────│    │
│  │  # Arrivals/hour     │ Poisson             │ λ (rate)        │    │
│  │  Time between arrival│ Exponential         │ λ or β=1/λ      │    │
│  │  Service time        │ Exponential/Normal  │ λ or (μ,σ)      │    │
│  │  Task duration       │ Triangular          │ (a, c, b)       │    │
│  │  Batch size          │ Uniform(discrete)   │ (a, b)          │    │
│  │  # Defects           │ Poisson             │ λ               │    │
│  │  Pass/Fail           │ Bernoulli           │ p               │    │
│  │  # Successes in n    │ Binomial            │ (n, p)          │    │
│  │  Measurement error   │ Normal              │ (μ, σ)          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Python Examples

```
PYTHON EXAMPLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GENERATING RANDOM VARIATES:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import numpy as np                                             │   │
│  │  from scipy import stats                                        │   │
│  │                                                                  │   │
│  │  # Uniform                                                      │   │
│  │  uniform_rv = np.random.uniform(0, 10, size=1000)              │   │
│  │                                                                  │   │
│  │  # Exponential (λ=2, so β=0.5)                                 │   │
│  │  exp_rv = np.random.exponential(scale=0.5, size=1000)          │   │
│  │                                                                  │   │
│  │  # Poisson (λ=5)                                                │   │
│  │  pois_rv = np.random.poisson(lam=5, size=1000)                 │   │
│  │                                                                  │   │
│  │  # Normal (μ=10, σ=2)                                          │   │
│  │  norm_rv = np.random.normal(loc=10, scale=2, size=1000)        │   │
│  │                                                                  │   │
│  │  # Triangular (a=2, c=5, b=10)                                 │   │
│  │  tri_rv = np.random.triangular(2, 5, 10, size=1000)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CALCULATING PROBABILITIES:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from scipy import stats                                        │   │
│  │                                                                  │   │
│  │  # Poisson: P(X=3) when λ=5                                    │   │
│  │  prob = stats.poisson.pmf(k=3, mu=5)                           │   │
│  │  print(f"P(X=3) = {prob:.4f}")  # 0.1404                       │   │
│  │                                                                  │   │
│  │  # Exponential: P(X < 10) when λ=0.1 (β=10)                    │   │
│  │  prob = stats.expon.cdf(x=10, scale=10)                        │   │
│  │  print(f"P(X<10) = {prob:.4f}")  # 0.6321                      │   │
│  │                                                                  │   │
│  │  # Normal: P(X < 12) when μ=10, σ=2                            │   │
│  │  prob = stats.norm.cdf(x=12, loc=10, scale=2)                  │   │
│  │  print(f"P(X<12) = {prob:.4f}")  # 0.8413                      │   │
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
│  PROBABILITY:                                                           │
│  • P(A) = favorable outcomes / total outcomes                         │
│  • Rules: Complement, Addition, Multiplication, Conditional           │
│                                                                         │
│  RANDOM VARIABLE:                                                       │
│  • Function dari sample space ke nilai numerik                        │
│  • Discrete (countable) vs Continuous (range)                         │
│  • PMF untuk discrete, PDF untuk continuous                           │
│                                                                         │
│  EXPECTED VALUE & VARIANCE:                                             │
│  • E[X] = Σ x·p(x) atau ∫ x·f(x)dx                                    │
│  • Var(X) = E[(X-μ)²] = E[X²] - (E[X])²                               │
│                                                                         │
│  DISCRETE DISTRIBUTIONS:                                                │
│  • Bernoulli: Single trial (success/failure)                          │
│  • Binomial: # successes in n trials                                  │
│  • Poisson: # events in interval (★ARRIVALS★)                        │
│  • Geometric: # trials until first success                           │
│                                                                         │
│  CONTINUOUS DISTRIBUTIONS:                                              │
│  • Uniform: Equal probability in [a,b]                                │
│  • Exponential: Inter-arrival times (★FUNDAMENTAL★)                  │
│  • Normal: Bell-shaped, symmetric                                     │
│  • Triangular: When only estimates available                          │
│                                                                         │
│  KEY RELATIONSHIP:                                                      │
│  Poisson arrivals ↔ Exponential inter-arrival times                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan perbedaan Discrete dan Continuous random variable!

2. Jika customer datang dengan rate 10/jam (Poisson), 
   berapa probabilitas datang tepat 8 customer dalam 1 jam?

3. Dari soal #2, berapa rata-rata waktu antar kedatangan (inter-arrival)?

4. Service time berdistribusi Exponential dengan mean 5 menit.
   Berapa P(service time < 3 menit)?

5. Jelaskan hubungan Poisson dan Exponential distribution!

6. Kapan menggunakan Triangular distribution dalam simulasi?

7. Hitung E[X] dan Var(X) untuk:
   X ~ Binomial(n=10, p=0.3)
```

---

## 11. Referensi

1. Law, A.M. - Simulation Modeling and Analysis (Ch. 4)
2. Ross, S.M. - Introduction to Probability and Statistics
3. SciPy Documentation - scipy.stats

---

## 12. Topik Selanjutnya

**Random Number Generation**
- Pseudo-Random Number Generators
- Linear Congruential Generator
- Testing Random Numbers
