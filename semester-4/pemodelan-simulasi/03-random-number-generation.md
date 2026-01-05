# Random Number Generation
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** random number, PRNG, LCG, inverse transform, acceptance-rejection

---

## 1. Pendahuluan

```
RANDOM NUMBER GENERATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA RANDOM NUMBER PENTING?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Simulasi stochastic memerlukan random numbers untuk:          │   │
│  │                                                                  │   │
│  │  • Generate ARRIVAL TIMES                                      │   │
│  │  • Generate SERVICE TIMES                                      │   │
│  │  • Model UNCERTAINTY dan VARIABILITY                           │   │
│  │  • Monte Carlo sampling                                        │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  RANDOM NUMBER ──► TRANSFORMATION ──► RANDOM VARIATE      ││   │
│  │  │   U ~ U(0,1)       (Inverse, etc)     X ~ any dist.       ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Semua random variates dimulai dari U(0,1)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRUE RANDOM vs PSEUDO-RANDOM:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TRUE RANDOM                   PSEUDO-RANDOM                    │   │
│  │  ┌──────────────────────┐     ┌──────────────────────┐         │   │
│  │  │ From physical source │     │ From mathematical    │         │   │
│  │  │ Truly unpredictable  │     │ algorithm (PRNG)     │         │   │
│  │  │ Not reproducible     │     │ DETERMINISTIC        │         │   │
│  │  │ Slow                 │     │ REPRODUCIBLE (seed)  │         │   │
│  │  │                      │     │ Fast                 │         │   │
│  │  └──────────────────────┘     └──────────────────────┘         │   │
│  │                                                                  │   │
│  │  Simulasi menggunakan PSEUDO-RANDOM (reproducibility penting!) │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep Pseudo-Random Number Generator (PRNG)              │
│  • Menguasai Linear Congruential Generator (LCG)                      │
│  • Memahami metode transformasi (Inverse, Accept-Reject)              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Properties of Good Random Numbers

```
PROPERTIES OF GOOD RANDOM NUMBERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KRITERIA RANDOM NUMBER GENERATOR (RNG):                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. UNIFORMITY                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Numbers distributed UNIFORMLY between 0 and 1         │ │   │
│  │     │                                                        │ │   │
│  │     │ Freq.                                                  │ │   │
│  │     │  ▲   ┌───────────────────────────────────┐             │ │   │
│  │     │  │   │                                   │             │ │   │
│  │     │  │   │        Equal frequency            │             │ │   │
│  │     │  │   │                                   │             │ │   │
│  │     │  └───┴───────────────────────────────────┴───► Value   │ │   │
│  │     │      0                                   1             │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. INDEPENDENCE                                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Each number is INDEPENDENT of others                  │ │   │
│  │     │ No correlation between successive numbers             │ │   │
│  │     │ U_i and U_{i+1} tidak berkorelasi                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. LONG PERIOD                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Sequence does not repeat for a LONG time             │ │   │
│  │     │ Period should be > # of random numbers needed        │ │   │
│  │     │ Modern PRNGs: period > 2^128                         │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. REPRODUCIBILITY                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Same SEED → Same sequence                             │ │   │
│  │     │ Important for debugging and verification             │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. SPEED                                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Fast generation (millions of numbers needed)          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Linear Congruential Generator (LCG)

```
LINEAR CONGRUENTIAL GENERATOR (LCG)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU LCG?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Algoritma paling populer dan sederhana untuk PRNG"           │   │
│  │                                                                  │   │
│  │  FORMULA:                                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │    X_{n+1} = (a · X_n + c) mod m                          ││   │
│  │  │                                                            ││   │
│  │  │    U_{n+1} = X_{n+1} / m                                  ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Parameters:                                                    │   │
│  │  • X_0 : Seed (starting value)                                │   │
│  │  • a   : Multiplier                                           │   │
│  │  • c   : Increment                                            │   │
│  │  • m   : Modulus (determines period)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LCG:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Parameters: a=5, c=3, m=16, X_0=7                             │   │
│  │                                                                  │   │
│  │  X_1 = (5 × 7 + 3) mod 16 = 38 mod 16 = 6    → U = 6/16 = 0.375│   │
│  │  X_2 = (5 × 6 + 3) mod 16 = 33 mod 16 = 1    → U = 1/16 = 0.063│   │
│  │  X_3 = (5 × 1 + 3) mod 16 = 8  mod 16 = 8    → U = 8/16 = 0.500│   │
│  │  X_4 = (5 × 8 + 3) mod 16 = 43 mod 16 = 11   → U = 11/16= 0.688│   │
│  │  X_5 = (5 × 11+ 3) mod 16 = 58 mod 16 = 10   → U = 10/16= 0.625│   │
│  │  ...                                                            │   │
│  │                                                                  │   │
│  │  Period = m (maximum) = 16 for full period LCG                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FULL PERIOD CONDITIONS (Hull-Dobell Theorem):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  LCG has FULL PERIOD (m) if and only if:                       │   │
│  │                                                                  │   │
│  │  1. c dan m relatively prime (GCD(c,m) = 1)                   │   │
│  │  2. a-1 divisible by all prime factors of m                   │   │
│  │  3. If m divisible by 4, then a-1 divisible by 4              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POPULAR LCG PARAMETERS:                                                │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Name           │ m            │ a          │ c     │Period  │    │
│  │─────────────────┼──────────────┼────────────┼───────┼────────│    │
│  │  MINSTD         │ 2^31-1       │ 16807      │ 0     │ ~2^31  │    │
│  │  RANDU (bad!)   │ 2^31         │ 65539      │ 0     │ ~2^29  │    │
│  │  glibc          │ 2^31         │ 1103515245 │ 12345 │ 2^31   │    │
│  │  Microsoft VC++ │ 2^32         │ 214013     │ 2531011│2^32   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Other PRNGs

```
OTHER PSEUDO-RANDOM NUMBER GENERATORS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MODERN PRNGs (Better than LCG):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MERSENNE TWISTER (MT19937)                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Most widely used PRNG                               │ │   │
│  │     │ • Period: 2^19937 - 1 (astronomically large)         │ │   │
│  │     │ • 623-dimensional equidistribution                   │ │   │
│  │     │ • Default in Python, NumPy, MATLAB                   │ │   │
│  │     │ • NOT cryptographically secure                       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. PCG (Permuted Congruential Generator)                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Modern, fast, statistically excellent              │ │   │
│  │     │ • Small state (128 bits)                             │ │   │
│  │     │ • NumPy default since version 1.17                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. XORSHIFT                                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Very fast (bitwise operations only)                │ │   │
│  │     │ • Simple implementation                              │ │   │
│  │     │ • Period: 2^128 - 1                                  │ │   │
│  │     │ • Used in games and non-critical applications        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Generator      │ Period   │ Speed  │ Quality │ Use Case     │    │
│  │─────────────────┼──────────┼────────┼─────────┼──────────────│    │
│  │  LCG            │ ~2^31    │ Fast   │ Poor    │ Teaching     │    │
│  │  Mersenne       │ ~2^19937 │ Medium │ Good    │ Simulation   │    │
│  │  PCG            │ ~2^128   │ Fast   │ Excellent│Modern sim.  │    │
│  │  Xorshift       │ ~2^128   │ V.Fast │ Good    │ Games        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Testing Random Numbers

```
TESTING RANDOM NUMBERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA TESTING PENTING?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BAD random numbers → INVALID simulation results               │   │
│  │                                                                  │   │
│  │  "Garbage In, Garbage Out"                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STATISTICAL TESTS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CHI-SQUARE TEST (Uniformity)                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Divide [0,1] into k equal intervals                 │ │   │
│  │     │ • Count observations in each interval                 │ │   │
│  │     │ • Compare observed vs expected frequencies            │ │   │
│  │     │                                                        │ │   │
│  │     │ χ² = Σ (O_i - E_i)² / E_i                             │ │   │
│  │     │                                                        │ │   │
│  │     │ If χ² < χ²_critical → Accept uniformity              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. KOLMOGOROV-SMIRNOV TEST (Uniformity)                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Compare empirical CDF with theoretical CDF          │ │   │
│  │     │ • D = max|F_n(x) - F(x)|                              │ │   │
│  │     │ • If D < D_critical → Accept uniformity               │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. RUNS TEST (Independence)                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Count "runs" (sequences above/below median)        │ │   │
│  │     │ • Too few runs → positive correlation                 │ │   │
│  │     │ • Too many runs → negative correlation                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. AUTOCORRELATION TEST (Independence)                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Test correlation between U_i and U_{i+k}           │ │   │
│  │     │ • Should be close to zero                            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIEHARD/NIST TEST SUITES:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Comprehensive test batteries                               │   │
│  │  • NIST Statistical Test Suite (for cryptography)             │   │
│  │  • TestU01 (extensive academic tests)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Inverse Transform Method

```
INVERSE TRANSFORM METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Mengubah U ~ Uniform(0,1) menjadi X ~ any distribution        │   │
│  │                                                                  │   │
│  │  ALGORITMA:                                                     │   │
│  │  1. Generate U ~ Uniform(0,1)                                  │   │
│  │  2. X = F^(-1)(U)    where F is the CDF                       │   │
│  │                                                                  │   │
│  │      ┌─────────────────────────────────────────────────────┐   │   │
│  │      │ F(x)                                                │   │   │
│  │      │  ▲  1 ─────────────────────────────●                │   │   │
│  │      │  │                              ╱                   │   │   │
│  │      │  │ u ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─●                    │   │   │
│  │      │  │                          ╱ │                     │   │   │
│  │      │  │                        ╱   │                     │   │   │
│  │      │  │                      ╱     │                     │   │   │
│  │      │  0 ──────────────────────────────────► x            │   │   │
│  │      │                          x = F^(-1)(u)              │   │   │
│  │      └─────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: EXPONENTIAL DISTRIBUTION                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PDF: f(x) = λe^(-λx)                                          │   │
│  │  CDF: F(x) = 1 - e^(-λx)                                       │   │
│  │                                                                  │   │
│  │  Inverse:                                                       │   │
│  │  U = 1 - e^(-λx)                                               │   │
│  │  e^(-λx) = 1 - U                                               │   │
│  │  -λx = ln(1 - U)                                               │   │
│  │  x = -ln(1 - U) / λ                                            │   │
│  │                                                                  │   │
│  │  Since (1-U) ~ U(0,1), we can use:                             │   │
│  │  X = -ln(U) / λ  = -β·ln(U)   where β = 1/λ                   │   │
│  │                                                                  │   │
│  │  PYTHON:                                                        │   │
│  │  import numpy as np                                             │   │
│  │  lam = 2  # λ = 2                                              │   │
│  │  U = np.random.random()                                        │   │
│  │  X = -np.log(U) / lam   # Exponential(2)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: DISCRETE DISTRIBUTION                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  X = {1, 2, 3, 4} with p = {0.2, 0.3, 0.35, 0.15}             │   │
│  │                                                                  │   │
│  │  CDF: F(1)=0.2, F(2)=0.5, F(3)=0.85, F(4)=1.0                 │   │
│  │                                                                  │   │
│  │  If U < 0.20       → X = 1                                     │   │
│  │  If 0.20 ≤ U < 0.50 → X = 2                                   │   │
│  │  If 0.50 ≤ U < 0.85 → X = 3                                   │   │
│  │  If 0.85 ≤ U        → X = 4                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Acceptance-Rejection Method

```
ACCEPTANCE-REJECTION METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN DIGUNAKAN?                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Ketika inverse of CDF SULIT atau TIDAK ADA closed form        │   │
│  │  Contoh: Normal distribution, Beta, Gamma                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Use a PROPOSAL distribution g(x) that bounds f(x)          │   │
│  │  2. Generate candidate from g(x)                               │   │
│  │  3. Accept or reject based on probability                      │   │
│  │                                                                  │   │
│  │  ALGORITHM:                                                     │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  1. Find constant c such that f(x) ≤ c·g(x) for all x    ││   │
│  │  │                                                            ││   │
│  │  │  2. Generate Y from g(x)                                  ││   │
│  │  │                                                            ││   │
│  │  │  3. Generate U ~ Uniform(0,1)                             ││   │
│  │  │                                                            ││   │
│  │  │  4. If U ≤ f(Y) / (c·g(Y)):                              ││   │
│  │  │        Accept: X = Y                                      ││   │
│  │  │     Else:                                                  ││   │
│  │  │        Reject: Go to step 2                               ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  VISUAL:                                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │       c·g(x)                                              ││   │
│  │  │  ▲    ╱    ╲                                              ││   │
│  │  │  │   ╱      ╲  ← Proposal envelope                        ││   │
│  │  │  │  ╱  f(x)  ╲                                            ││   │
│  │  │  │ ╱   /\    ╲                                            ││   │
│  │  │  │╱   /  \    ╲ ← Target distribution                    ││   │
│  │  │  └────────────────► x                                     ││   │
│  │  │    Accept if point falls under f(x)                       ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Efficiency = 1/c (smaller c = more efficient)                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Special Techniques

```
SPECIAL TECHNIQUES FOR COMMON DISTRIBUTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NORMAL DISTRIBUTION (Box-Muller Transform):                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Generate TWO standard normal from TWO uniform:                │   │
│  │                                                                  │   │
│  │  U_1, U_2 ~ Uniform(0,1)                                       │   │
│  │                                                                  │   │
│  │  Z_1 = √(-2 ln U_1) · cos(2π U_2)                             │   │
│  │  Z_2 = √(-2 ln U_1) · sin(2π U_2)                             │   │
│  │                                                                  │   │
│  │  Z_1, Z_2 ~ N(0,1)                                             │   │
│  │                                                                  │   │
│  │  For N(μ, σ²):  X = μ + σZ                                    │   │
│  │                                                                  │   │
│  │  PYTHON:                                                        │   │
│  │  import numpy as np                                             │   │
│  │  U1 = np.random.random()                                       │   │
│  │  U2 = np.random.random()                                       │   │
│  │  Z1 = np.sqrt(-2*np.log(U1)) * np.cos(2*np.pi*U2)             │   │
│  │  Z2 = np.sqrt(-2*np.log(U1)) * np.sin(2*np.pi*U2)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POISSON (via Exponential inter-arrivals):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Count arrivals in unit time when inter-arrival ~ Exp(λ)      │   │
│  │                                                                  │   │
│  │  ALGORITHM:                                                     │   │
│  │  1. n = 0, P = 1                                               │   │
│  │  2. Generate U ~ Uniform(0,1)                                  │   │
│  │  3. P = P × U                                                  │   │
│  │  4. If P ≥ e^(-λ): n = n + 1, go to step 2                   │   │
│  │  5. Return X = n                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SUMMARY OF METHODS:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Distribution   │ Method                                      │    │
│  │─────────────────┼─────────────────────────────────────────────│    │
│  │  Uniform        │ PRNG directly                               │    │
│  │  Exponential    │ Inverse Transform: -ln(U)/λ                │    │
│  │  Normal         │ Box-Muller Transform                        │    │
│  │  Poisson        │ Counting exponentials                       │    │
│  │  Binomial       │ Sum of Bernoullis                           │    │
│  │  Triangular     │ Inverse Transform (piecewise)               │    │
│  │  General        │ Acceptance-Rejection                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Python Implementation

```
PYTHON IMPLEMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LCG IMPLEMENTATION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  class LCG:                                                     │   │
│  │      def __init__(self, seed=1, a=1103515245, c=12345,         │   │
│  │                   m=2**31):                                     │   │
│  │          self.state = seed                                      │   │
│  │          self.a = a                                             │   │
│  │          self.c = c                                             │   │
│  │          self.m = m                                             │   │
│  │                                                                  │   │
│  │      def random(self):                                          │   │
│  │          self.state = (self.a * self.state + self.c) % self.m  │   │
│  │          return self.state / self.m                            │   │
│  │                                                                  │   │
│  │      def exponential(self, lam=1):                             │   │
│  │          u = self.random()                                      │   │
│  │          return -np.log(u) / lam                               │   │
│  │                                                                  │   │
│  │  # Usage                                                        │   │
│  │  rng = LCG(seed=42)                                            │   │
│  │  for _ in range(5):                                             │   │
│  │      print(f"U = {rng.random():.4f}")                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USING NUMPY (Recommended):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import numpy as np                                             │   │
│  │                                                                  │   │
│  │  # Set seed for reproducibility                                │   │
│  │  np.random.seed(42)                                             │   │
│  │                                                                  │   │
│  │  # Uniform(0,1)                                                 │   │
│  │  u = np.random.random(1000)                                    │   │
│  │                                                                  │   │
│  │  # Exponential (rate λ=2)                                       │   │
│  │  exp_samples = np.random.exponential(scale=0.5, size=1000)     │   │
│  │  # OR using inverse transform:                                  │   │
│  │  exp_samples = -np.log(np.random.random(1000)) / 2             │   │
│  │                                                                  │   │
│  │  # Normal (μ=10, σ=2)                                          │   │
│  │  norm_samples = np.random.normal(loc=10, scale=2, size=1000)   │   │
│  │                                                                  │   │
│  │  # Poisson (λ=5)                                                │   │
│  │  pois_samples = np.random.poisson(lam=5, size=1000)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RANDOM NUMBERS:                                                        │
│  • True random vs Pseudo-random                                       │
│  • Simulasi menggunakan PRNG (reproducible)                           │
│                                                                         │
│  PROPERTIES OF GOOD RNG:                                                │
│  • Uniformity, Independence, Long period, Reproducibility, Speed     │
│                                                                         │
│  LINEAR CONGRUENTIAL GENERATOR (LCG):                                   │
│  • X_{n+1} = (aX_n + c) mod m                                         │
│  • Simple but limited quality                                         │
│                                                                         │
│  MODERN PRNGS:                                                          │
│  • Mersenne Twister (MT19937): Default in Python                      │
│  • PCG: Modern, excellent quality                                     │
│                                                                         │
│  TESTING:                                                               │
│  • Chi-Square (uniformity)                                            │
│  • Kolmogorov-Smirnov (uniformity)                                    │
│  • Runs test (independence)                                           │
│                                                                         │
│  GENERATING VARIATES:                                                   │
│  • Inverse Transform: X = F^(-1)(U)                                   │
│  • Acceptance-Rejection: when inverse not available                   │
│  • Box-Muller: Normal distribution                                    │
│                                                                         │
│  KEY FORMULAS:                                                          │
│  • Exponential: X = -ln(U)/λ                                          │
│  • Normal (Box-Muller): Z = √(-2lnU₁)·cos(2πU₂)                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan True Random dan Pseudo-Random number!

2. Sebutkan 5 kriteria Random Number Generator yang baik!

3. Dengan LCG (a=5, c=3, m=8, X_0=1), hitung 5 bilangan random pertama!

4. Jelaskan cara generate Exponential(λ=3) dari Uniform(0,1)!

5. Jelaskan konsep Inverse Transform Method!

6. Kapan menggunakan Acceptance-Rejection Method?

7. Jelaskan Box-Muller Transform untuk generate Normal distribution!
```

---

## 12. Referensi

1. Law, A.M. - Simulation Modeling and Analysis (Ch. 7)
2. L'Ecuyer, P. - Random Number Generation
3. NumPy Random Documentation

---

## 13. Topik Selanjutnya

**Discrete Event Simulation**
- Event-Driven Simulation
- Simulation Clock
- Event List Management
