# Output Analysis
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** output analysis, confidence interval, replication, steady-state, warm-up period

---

## 1. Pendahuluan

```
OUTPUT ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA OUTPUT ANALYSIS PENTING?                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Simulasi output adalah RANDOM (karena random inputs)          │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  RANDOM    ──►  SIMULATION  ──►  RANDOM OUTPUT            ││   │
│  │  │  INPUTS         MODEL            (W̄, L̄, ρ̂, etc.)        ││   │
│  │  │                                                            ││   │
│  │  │  Different runs → Different results!                      ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Single run output ≠ "True" performance measure               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GOALS OF OUTPUT ANALYSIS:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. POINT ESTIMATION                                           │   │
│  │     Estimate "true" mean performance measure                   │   │
│  │                                                                  │   │
│  │  2. CONFIDENCE INTERVALS                                       │   │
│  │     Quantify uncertainty/precision of estimates                │   │
│  │                                                                  │   │
│  │  3. COMPARISON                                                  │   │
│  │     Compare different system configurations                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES OF SIMULATION:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. TERMINATING SIMULATION                                     │   │
│  │     • Natural end point (e.g., bank closes at 5pm)            │   │
│  │     • Initial conditions matter                                │   │
│  │                                                                  │   │
│  │  2. STEADY-STATE SIMULATION                                    │   │
│  │     • Runs indefinitely (e.g., 24/7 call center)              │   │
│  │     • Interest in long-run behavior                           │   │
│  │     • Initial transient bias must be handled                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami point estimation dan confidence intervals                 │
│  • Menguasai replication method                                       │
│  • Memahami steady-state analysis dan warm-up period                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Point Estimation

```
POINT ESTIMATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS POINT ESTIMATION?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Single value estimate of population parameter"               │   │
│  │                                                                  │   │
│  │  θ̂ = estimator of true parameter θ                            │   │
│  │                                                                  │   │
│  │  Examples:                                                      │   │
│  │  • W̄ = sample mean waiting time ─► estimates E[W]             │   │
│  │  • L̄ = sample mean queue length ─► estimates E[L]             │   │
│  │  • ρ̂ = sample utilization ─► estimates ρ                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SAMPLE MEAN (Most Common Estimator):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        n                                                        │   │
│  │  X̄ = Σ X_i / n                                                 │   │
│  │       i=1                                                       │   │
│  │                                                                  │   │
│  │  Properties of good estimator:                                 │   │
│  │  • UNBIASED: E[X̄] = μ (expected value equals true mean)       │   │
│  │  • CONSISTENT: X̄ → μ as n → ∞                                 │   │
│  │  • EFFICIENT: Minimum variance among unbiased estimators       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SAMPLE VARIANCE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         n                                                       │   │
│  │  S² = Σ (X_i - X̄)² / (n-1)    (unbiased estimator of σ²)     │   │
│  │        i=1                                                      │   │
│  │                                                                  │   │
│  │  Standard Error of Mean:                                       │   │
│  │  SE(X̄) = S / √n                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Confidence Intervals

```
CONFIDENCE INTERVALS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS CONFIDENCE INTERVAL?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Interval estimate that contains true parameter with          │   │
│  │   specified probability (confidence level)"                    │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  ◄───────────── CI ─────────────►                        ││   │
│  │  │  [     Lower     μ̂     Upper      ]                      ││   │
│  │  │        ▲                  ▲                                ││   │
│  │  │        │                  │                                ││   │
│  │  │     X̄ - h              X̄ + h                              ││   │
│  │  │                                                            ││   │
│  │  │  P(Lower ≤ μ ≤ Upper) = 1 - α  (e.g., 95%)               ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULA (for mean):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CI = X̄ ± t_{α/2, n-1} × (S / √n)                              │   │
│  │        ↑        ↑           ↑                                   │   │
│  │    sample    t-critical   standard                             │   │
│  │     mean      value       error                                 │   │
│  │                                                                  │   │
│  │  HALF-WIDTH: h = t_{α/2, n-1} × (S / √n)                       │   │
│  │                                                                  │   │
│  │  Common confidence levels:                                     │   │
│  │  • 90%: α = 0.10, t_{0.05, n-1}                               │   │
│  │  • 95%: α = 0.05, t_{0.025, n-1}                              │   │
│  │  • 99%: α = 0.01, t_{0.005, n-1}                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETATION:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "95% CI = [4.2, 5.8]"                                         │   │
│  │                                                                  │   │
│  │  Meaning: If we repeat the experiment many times,              │   │
│  │  95% of the resulting intervals would contain true μ           │   │
│  │                                                                  │   │
│  │  NOT: "95% probability that μ is in this interval"            │   │
│  │  (μ is fixed, interval is random!)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FACTORS AFFECTING CI WIDTH:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CI Width = 2 × t_{α/2, n-1} × S / √n                          │   │
│  │                                                                  │   │
│  │  To reduce width:                                              │   │
│  │  • Increase n (more observations/replications)                │   │
│  │  • Accept lower confidence (not recommended)                  │   │
│  │  • Reduce variance (variance reduction techniques)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Replication Method

```
REPLICATION METHOD (Independent Replications)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS REPLICATION?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Run simulation MULTIPLE TIMES with DIFFERENT random seeds     │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Rep 1: seed=1  ────► Run ────► W̄₁ = 5.2 min             ││   │
│  │  │  Rep 2: seed=2  ────► Run ────► W̄₂ = 4.8 min             ││   │
│  │  │  Rep 3: seed=3  ────► Run ────► W̄₃ = 5.5 min             ││   │
│  │  │  ...                                                       ││   │
│  │  │  Rep n: seed=n  ────► Run ────► W̄ₙ = 5.1 min             ││   │
│  │  │                                                            ││   │
│  │  │  Overall estimate: W̄ = (W̄₁ + W̄₂ + ... + W̄ₙ) / n        ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Each replication provides ONE INDEPENDENT observation        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROCEDURE:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Make n INDEPENDENT runs (different seeds)                 │   │
│  │  2. Calculate summary statistic from each run (X̄₁,...,X̄ₙ)   │   │
│  │  3. Compute overall mean: X̄ = ΣX̄ᵢ / n                       │   │
│  │  4. Compute sample variance: S² = Σ(X̄ᵢ - X̄)² / (n-1)        │   │
│  │  5. Construct confidence interval:                            │   │
│  │     CI = X̄ ± t_{α/2, n-1} × S/√n                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXAMPLE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  10 replications, measuring average waiting time:              │   │
│  │                                                                  │   │
│  │  Rep:  1    2    3    4    5    6    7    8    9    10         │   │
│  │  W̄:  5.2  4.8  5.5  5.1  4.6  5.3  4.9  5.4  5.0  5.2         │   │
│  │                                                                  │   │
│  │  X̄ = 5.10 min                                                  │   │
│  │  S = 0.29 min                                                   │   │
│  │  t_{0.025, 9} = 2.262                                          │   │
│  │                                                                  │   │
│  │  95% CI = 5.10 ± 2.262 × (0.29/√10)                           │   │
│  │         = 5.10 ± 0.21                                          │   │
│  │         = [4.89, 5.31] min                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ADVANTAGES:                                                            │
│  • Simple to implement                                               │
│  • Independent observations (valid CI)                               │
│  • Easy variance estimation                                          │
│                                                                         │
│  DETERMINING NUMBER OF REPLICATIONS:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  n ≈ (t_{α/2} × S / h)² × (n₀-1)/(n₀-1)                       │   │
│  │                                                                  │   │
│  │  where h = desired half-width                                  │   │
│  │        S = estimated std dev from pilot runs                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Terminating Simulation Analysis

```
TERMINATING SIMULATION ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHARACTERISTICS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • NATURAL ENDING EVENT exists                                 │   │
│  │  • INITIAL CONDITIONS are part of the model                   │   │
│  │  • Run length is FINITE and well-defined                      │   │
│  │                                                                  │   │
│  │  Examples:                                                      │   │
│  │  • Bank: Opens 9am, closes 5pm (empty at start)               │   │
│  │  • Factory shift: 8-hour shift                                │   │
│  │  • Project: Until completion                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALYSIS APPROACH:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Use REPLICATION METHOD directly:                              │   │
│  │                                                                  │   │
│  │  1. Run n independent replications                            │   │
│  │  2. Each starts with SAME initial conditions                  │   │
│  │  3. Each runs until terminating event                         │   │
│  │  4. Compute statistics across replications                    │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Rep 1: │▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄│ → Y₁                          ││   │
│  │  │  Rep 2: │▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄│ → Y₂                          ││   │
│  │  │  Rep 3: │▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄│ → Y₃                          ││   │
│  │  │  ...                                                       ││   │
│  │  │        0              T (termination)                     ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON PERFORMANCE MEASURES:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Average waiting time of all customers                      │   │
│  │  • Proportion of customers waiting > 5 min                    │   │
│  │  • Number of customers served                                 │   │
│  │  • Total revenue/profit                                       │   │
│  │  • Project completion time                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Steady-State Simulation

```
STEADY-STATE SIMULATION ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHARACTERISTICS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • NO natural ending event                                     │   │
│  │  • Interest in LONG-RUN AVERAGE behavior                      │   │
│  │  • Must run "long enough" to be in steady state              │   │
│  │                                                                  │   │
│  │  Examples:                                                      │   │
│  │  • 24/7 call center                                            │   │
│  │  • Continuous manufacturing                                    │   │
│  │  • Computer network                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  THE PROBLEM: INITIALIZATION BIAS                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Performance                                                    │   │
│  │   ▲                                                            │   │
│  │   │     _______________________________________________        │   │
│  │   │    /                                                       │   │
│  │   │   /  ← TRANSIENT PERIOD        STEADY STATE →             │   │
│  │   │  /                                                         │   │
│  │   │ /                                                          │   │
│  │   │/                                                           │   │
│  │   └────────────────────────────────────────────────► Time     │   │
│  │        ↑                                                       │   │
│  │     WARM-UP                                                    │   │
│  │     PERIOD                                                     │   │
│  │                                                                  │   │
│  │  Initial conditions (empty system) BIAS early observations    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUTIONS:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. WARM-UP PERIOD (Deletion Method)                           │   │
│  │     • Delete observations during initial transient            │   │
│  │     • Only use data after warm-up period                      │   │
│  │                                                                  │   │
│  │  2. LONG RUNS                                                   │   │
│  │     • Run so long that transient effect is negligible         │   │
│  │                                                                  │   │
│  │  3. SMART INITIALIZATION                                       │   │
│  │     • Start from "typical" state instead of empty             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Warm-up Period Determination

```
WARM-UP PERIOD DETERMINATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WELCH'S METHOD (Graphical Approach):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Make m replications of length n                            │   │
│  │  2. Record Y_ij = observation j in replication i               │   │
│  │  3. Average across replications: Ȳ_j = ΣY_ij / m              │   │
│  │  4. Apply MOVING AVERAGE to smooth                             │   │
│  │  5. Plot and identify where process "levels off"              │   │
│  │                                                                  │   │
│  │  Moving Average (window size w):                               │   │
│  │  Ȳ_j(w) = (Ȳ_{j-w} + ... + Ȳ_j + ... + Ȳ_{j+w}) / (2w+1)     │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Y ▲                                                       ││   │
│  │  │    │  ○○○                                                 ││   │
│  │  │    │   ○○○ ─ ─ ─ smoothed                                ││   │
│  │  │    │     ○○─────────────────○○○○                         ││   │
│  │  │    │                        ↑                              ││   │
│  │  │    └───────────────────────────────► Time                 ││   │
│  │  │                        Warm-up ends                        ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RULES OF THUMB:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Delete 10-20% of total run length                          │   │
│  │  • Warm-up ≈ 5-10 × average time in system                   │   │
│  │  • For M/M/1: warm-up ≈ 5 × mean customer cycle time         │   │
│  │                                                                  │   │
│  │  Better to DELETE TOO MUCH than too little!                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BATCH MEANS METHOD (Alternative to Replication):                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Make ONE LONG RUN                                          │   │
│  │  2. Delete warm-up period                                      │   │
│  │  3. Divide remaining into k BATCHES of size m                 │   │
│  │  4. Compute batch means: B̄₁, B̄₂, ..., B̄ₖ                   │   │
│  │  5. Treat batch means as independent observations             │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  │←warmup→│←Batch 1→│←Batch 2→│←Batch 3→│...              ││   │
│  │  │  │ delete │   B̄₁   │   B̄₂   │   B̄₃   │                  ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Batches must be LARGE ENOUGH to be approximately independent │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Comparing System Configurations

```
COMPARING SYSTEM CONFIGURATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GOAL: Determine if System A is better than System B                   │
│                                                                         │
│  PAIRED-t CONFIDENCE INTERVAL:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Use COMMON RANDOM NUMBERS (CRN)                               │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ Rep │ Seed │ System A (X) │ System B (Y) │ D = X - Y      ││   │
│  │  │─────┼──────┼──────────────┼──────────────┼────────────────││   │
│  │  │  1  │  1   │     5.2      │     4.8      │     0.4        ││   │
│  │  │  2  │  2   │     4.9      │     4.5      │     0.4        ││   │
│  │  │  3  │  3   │     5.5      │     5.0      │     0.5        ││   │
│  │  │  4  │  4   │     5.1      │     4.7      │     0.4        ││   │
│  │  │  5  │  5   │     4.7      │     4.3      │     0.4        ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  D̄ = 0.42                                                      │   │
│  │  S_D = 0.045                                                    │   │
│  │                                                                  │   │
│  │  CI for μ_X - μ_Y: D̄ ± t_{α/2, n-1} × S_D/√n                  │   │
│  │                                                                  │   │
│  │  If CI does NOT contain 0 → Significant difference            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHY COMMON RANDOM NUMBERS?                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Without CRN:  Var(X-Y) = Var(X) + Var(Y)                     │   │
│  │  With CRN:     Var(X-Y) = Var(X) + Var(Y) - 2Cov(X,Y)        │   │
│  │                                                                  │   │
│  │  CRN induces POSITIVE correlation → Reduced variance!         │   │
│  │  → Narrower CI → Better detection of differences             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARING MORE THAN 2 SYSTEMS:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Bonferroni correction for multiple comparisons             │   │
│  │  • ANOVA (Analysis of Variance)                               │   │
│  │  • Ranking and selection procedures                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Python Example

```
PYTHON EXAMPLE: OUTPUT ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REPLICATION METHOD WITH CONFIDENCE INTERVAL:                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import numpy as np                                             │   │
│  │  from scipy import stats                                        │   │
│  │  import simpy                                                   │   │
│  │                                                                  │   │
│  │  def run_simulation(seed, sim_time=100):                       │   │
│  │      """Run one replication and return avg waiting time"""    │   │
│  │      np.random.seed(seed)                                      │   │
│  │      env = simpy.Environment()                                 │   │
│  │      server = simpy.Resource(env, capacity=1)                  │   │
│  │      waiting_times = []                                        │   │
│  │                                                                  │   │
│  │      def customer(env, server, waiting_times):                │   │
│  │          arrival = env.now                                     │   │
│  │          with server.request() as req:                        │   │
│  │              yield req                                         │   │
│  │              waiting_times.append(env.now - arrival)          │   │
│  │              yield env.timeout(np.random.exponential(0.5))    │   │
│  │                                                                  │   │
│  │      def arrivals(env, server, waiting_times):                │   │
│  │          while True:                                           │   │
│  │              yield env.timeout(np.random.exponential(1.0))    │   │
│  │              env.process(customer(env, server, waiting_times))│   │
│  │                                                                  │   │
│  │      env.process(arrivals(env, server, waiting_times))        │   │
│  │      env.run(until=sim_time)                                   │   │
│  │      return np.mean(waiting_times) if waiting_times else 0    │   │
│  │                                                                  │   │
│  │  # Run n replications                                          │   │
│  │  n_reps = 30                                                   │   │
│  │  results = [run_simulation(seed=i) for i in range(n_reps)]    │   │
│  │                                                                  │   │
│  │  # Calculate statistics                                        │   │
│  │  mean = np.mean(results)                                       │   │
│  │  std = np.std(results, ddof=1)                                 │   │
│  │  se = std / np.sqrt(n_reps)                                    │   │
│  │                                                                  │   │
│  │  # 95% Confidence Interval                                     │   │
│  │  t_critical = stats.t.ppf(0.975, n_reps - 1)                  │   │
│  │  ci_lower = mean - t_critical * se                            │   │
│  │  ci_upper = mean + t_critical * se                            │   │
│  │                                                                  │   │
│  │  print(f"Replications: {n_reps}")                             │   │
│  │  print(f"Mean waiting time: {mean:.4f}")                      │   │
│  │  print(f"Standard deviation: {std:.4f}")                      │   │
│  │  print(f"95% CI: [{ci_lower:.4f}, {ci_upper:.4f}]")          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OUTPUT:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Replications: 30                                              │   │
│  │  Mean waiting time: 0.4821                                     │   │
│  │  Standard deviation: 0.1234                                    │   │
│  │  95% CI: [0.4360, 0.5282]                                      │   │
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
│  SIMULATION OUTPUT IS RANDOM:                                           │
│  • Different runs → Different results                                 │
│  • Need statistical analysis for valid conclusions                    │
│                                                                         │
│  POINT ESTIMATION:                                                      │
│  • Sample mean X̄ estimates true mean μ                               │
│  • SE(X̄) = S/√n                                                       │
│                                                                         │
│  CONFIDENCE INTERVALS:                                                  │
│  • CI = X̄ ± t_{α/2,n-1} × S/√n                                       │
│  • 95% CI: 95% of intervals from repeated experiments contain μ      │
│                                                                         │
│  REPLICATION METHOD:                                                    │
│  • n independent runs with different seeds                           │
│  • Each run → one observation                                         │
│  • Simple and valid for CI estimation                                 │
│                                                                         │
│  TERMINATING vs STEADY-STATE:                                           │
│  • Terminating: Natural end, initial conditions matter               │
│  • Steady-state: No end, need warm-up period                         │
│                                                                         │
│  WARM-UP PERIOD:                                                        │
│  • Delete transient data (initialization bias)                       │
│  • Welch's method for determination                                   │
│  • Rule: Delete 10-20% of data                                       │
│                                                                         │
│  COMPARING SYSTEMS:                                                     │
│  • Paired-t with Common Random Numbers (CRN)                         │
│  • CI for μ_A - μ_B                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Mengapa output simulasi bersifat random?

2. Jelaskan perbedaan point estimation dan interval estimation!

3. Untuk 10 replikasi dengan X̄ = 4.5 dan S = 0.8, hitung 
   95% confidence interval!

4. Jelaskan langkah-langkah replication method!

5. Apa perbedaan terminating dan steady-state simulation?

6. Jelaskan apa itu initialization bias dan bagaimana mengatasinya!

7. Mengapa Common Random Numbers (CRN) digunakan saat 
   membandingkan sistem?
```

---

## 12. Referensi

1. Law, A.M. - Simulation Modeling and Analysis (Ch. 9-10)
2. Banks, J. - Discrete-Event System Simulation (Ch. 11-12)
3. Robinson, S. - Simulation: The Practice of Model Development

---

## 13. Topik Selanjutnya

**Verification and Validation**
- Model Verification
- Model Validation
- Credibility Assessment
