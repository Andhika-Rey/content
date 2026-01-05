# Statistik Deskriptif
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** statistik deskriptif, mean, median, mode, variance, standard deviation, percentile, distribution, probability

---

## 1. Pengertian Statistik Deskriptif

```
STATISTIK DESKRIPTIF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STATISTIK DESKRIPTIF = metode untuk merangkum dan mendeskripsikan    │
│  karakteristik utama dari dataset.                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN:                                                               │
│  • Merangkum data dalam bentuk yang mudah dipahami                    │
│  • Menggambarkan pola dan tren                                        │
│  • Menjadi dasar untuk analisis lebih lanjut                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                    DESCRIPTIVE STATISTICS                              │
│                              │                                         │
│           ┌──────────────────┼──────────────────┐                     │
│           │                  │                  │                     │
│           ▼                  ▼                  ▼                     │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐         │
│  │  MEASURES OF    │ │  MEASURES OF    │ │  MEASURES OF    │         │
│  │  CENTRAL        │ │  DISPERSION     │ │  SHAPE          │         │
│  │  TENDENCY       │ │  (Variability)  │ │                 │         │
│  │                 │ │                 │ │                 │         │
│  │  • Mean         │ │  • Range        │ │  • Skewness     │         │
│  │  • Median       │ │  • Variance     │ │  • Kurtosis     │         │
│  │  • Mode         │ │  • Std Dev      │ │                 │         │
│  │                 │ │  • IQR          │ │                 │         │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Measures of Central Tendency

```
UKURAN PEMUSATAN (Central Tendency)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Menunjukkan "pusat" atau nilai tipikal dari data.                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. MEAN (Rata-rata)                                                   │
│  ───────────────────                                                   │
│                                                                         │
│        Σxᵢ      x₁ + x₂ + x₃ + ... + xₙ                               │
│  μ = ──────  =  ────────────────────────                              │
│         n                  n                                           │
│                                                                         │
│  Data: [10, 20, 30, 40, 50]                                            │
│  Mean = (10 + 20 + 30 + 40 + 50) / 5 = 150 / 5 = 30                   │
│                                                                         │
│  import numpy as np                                                    │
│  data = [10, 20, 30, 40, 50]                                           │
│  np.mean(data)  # 30.0                                                 │
│                                                                         │
│  ⚠ Sensitive to outliers!                                            │
│  Data: [10, 20, 30, 40, 500]                                           │
│  Mean = 120 (not representative)                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. MEDIAN (Nilai Tengah)                                              │
│  ────────────────────────                                              │
│                                                                         │
│  Nilai tengah ketika data diurutkan.                                  │
│                                                                         │
│  Odd:  [10, 20, 30, 40, 50]  → Median = 30 (elemen ke-3)              │
│  Even: [10, 20, 30, 40]      → Median = (20 + 30) / 2 = 25            │
│                                                                         │
│  np.median(data)  # 30.0                                               │
│                                                                         │
│  ✓ Robust to outliers!                                                │
│  Data: [10, 20, 30, 40, 500]                                           │
│  Median = 30 (still representative)                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. MODE (Modus)                                                       │
│  ───────────────                                                       │
│                                                                         │
│  Nilai yang paling sering muncul.                                     │
│                                                                         │
│  Data: [1, 2, 2, 3, 3, 3, 4, 4]                                        │
│  Mode = 3 (appears 3 times)                                            │
│                                                                         │
│  from scipy import stats                                               │
│  stats.mode(data)  # ModeResult(mode=3, count=3)                      │
│                                                                         │
│  Unimodal  : 1 mode                                                   │
│  Bimodal   : 2 modes                                                  │
│  Multimodal: > 2 modes                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.1 When to Use Which?

```
CHOOSING THE RIGHT MEASURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────┬──────────────────────────────────────────────────────┐ │
│  │ Measure    │ Best When                                            │ │
│  ├────────────┼──────────────────────────────────────────────────────┤ │
│  │ MEAN       │ • Data is normally distributed                      │ │
│  │            │ • No significant outliers                           │ │
│  │            │ • Interval or ratio scale                           │ │
│  ├────────────┼──────────────────────────────────────────────────────┤ │
│  │ MEDIAN     │ • Data is skewed                                    │ │
│  │            │ • Outliers present                                  │ │
│  │            │ • Ordinal data                                      │ │
│  │            │ • Income, house prices                              │ │
│  ├────────────┼──────────────────────────────────────────────────────┤ │
│  │ MODE       │ • Categorical data                                  │ │
│  │            │ • Most common value matters                         │ │
│  │            │ • Nominal scale                                     │ │
│  └────────────┴──────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RELATIONSHIP IN DIFFERENT DISTRIBUTIONS:                              │
│                                                                         │
│  Normal:        Left-Skewed:       Right-Skewed:                       │
│       ╱╲              ╱╲                  ╱╲                            │
│      ╱  ╲            ╱  ╲                ╱  ╲                           │
│     ╱    ╲          ╱    ╲              ╱    ╲                          │
│    ╱      ╲        ╱      ╲            ╱      ╲                         │
│   ╱────────╲      ╱────────╲          ╱────────╲                        │
│       │               │                    │                            │
│   mean=median    mean<median           mean>median                     │
│   =mode                                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Measures of Dispersion

```
UKURAN PENYEBARAN (Dispersion/Variability)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Menunjukkan seberapa "tersebar" data dari pusatnya.                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. RANGE                                                              │
│  ─────────                                                             │
│                                                                         │
│  Range = Maximum - Minimum                                             │
│                                                                         │
│  Data: [10, 20, 30, 40, 50]                                            │
│  Range = 50 - 10 = 40                                                  │
│                                                                         │
│  np.ptp(data)  # 40 (peak to peak)                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. VARIANCE (Ragam)                                                   │
│  ──────────────────                                                    │
│                                                                         │
│  Rata-rata dari kuadrat deviasi dari mean.                            │
│                                                                         │
│          Σ(xᵢ - μ)²                                                    │
│  σ² = ──────────────  (Population)                                    │
│             n                                                          │
│                                                                         │
│          Σ(xᵢ - x̄)²                                                    │
│  s² = ──────────────  (Sample, with Bessel's correction)             │
│           n - 1                                                        │
│                                                                         │
│  np.var(data, ddof=0)   # Population variance                         │
│  np.var(data, ddof=1)   # Sample variance (default in pandas)        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. STANDARD DEVIATION (Simpangan Baku)                                │
│  ──────────────────────────────────────                                │
│                                                                         │
│  Akar kuadrat dari variance. Dalam unit yang sama dengan data.        │
│                                                                         │
│  σ = √σ²  (Population)                                                │
│  s = √s²  (Sample)                                                    │
│                                                                         │
│  np.std(data, ddof=0)   # Population std                              │
│  np.std(data, ddof=1)   # Sample std                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.1 Variance Example

```
CALCULATING VARIANCE STEP BY STEP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data: [2, 4, 6, 8, 10]                                                │
│                                                                         │
│  Step 1: Calculate mean                                                │
│  μ = (2 + 4 + 6 + 8 + 10) / 5 = 6                                     │
│                                                                         │
│  Step 2: Calculate deviations from mean                               │
│  ┌───────┬──────────┬──────────────┐                                   │
│  │  xᵢ   │  xᵢ - μ  │  (xᵢ - μ)²  │                                   │
│  ├───────┼──────────┼──────────────┤                                   │
│  │   2   │   -4     │     16       │                                   │
│  │   4   │   -2     │      4       │                                   │
│  │   6   │    0     │      0       │                                   │
│  │   8   │   +2     │      4       │                                   │
│  │  10   │   +4     │     16       │                                   │
│  ├───────┼──────────┼──────────────┤                                   │
│  │       │   Sum=0  │   Sum=40     │                                   │
│  └───────┴──────────┴──────────────┘                                   │
│                                                                         │
│  Step 3: Variance                                                      │
│  σ² = 40 / 5 = 8  (population)                                        │
│  s² = 40 / 4 = 10 (sample)                                            │
│                                                                         │
│  Step 4: Standard Deviation                                            │
│  σ = √8 = 2.83  (population)                                          │
│  s = √10 = 3.16 (sample)                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Percentiles and Quartiles

```
PERCENTILES AND QUARTILES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERCENTILE (Persentil)                                                │
│  ──────────────────────                                                │
│                                                                         │
│  Nilai di bawah dimana persentase tertentu dari data jatuh.           │
│                                                                         │
│  P₅₀ = Median (50th percentile)                                       │
│  P₂₅ = 25% data di bawah nilai ini                                    │
│  P₇₅ = 75% data di bawah nilai ini                                    │
│                                                                         │
│  np.percentile(data, 25)   # Q1                                       │
│  np.percentile(data, 50)   # Q2 = Median                              │
│  np.percentile(data, 75)   # Q3                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  QUARTILES                                                             │
│  ─────────                                                             │
│                                                                         │
│       │ Min │───────│ Q1 │───────│ Q2 │───────│ Q3 │───────│ Max │    │
│       │     │  25%  │    │  25%  │    │  25%  │    │  25%  │     │    │
│                                                                         │
│  Q1 = 25th percentile (First quartile)                                │
│  Q2 = 50th percentile (Median)                                        │
│  Q3 = 75th percentile (Third quartile)                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERQUARTILE RANGE (IQR)                                             │
│  ─────────────────────────                                             │
│                                                                         │
│  IQR = Q3 - Q1                                                         │
│                                                                         │
│  Represents the middle 50% of data.                                   │
│  Used for outlier detection.                                          │
│                                                                         │
│  Q1, Q2, Q3 = np.percentile(data, [25, 50, 75])                        │
│  IQR = Q3 - Q1                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FIVE-NUMBER SUMMARY:                                                  │
│                                                                         │
│  Min, Q1, Median, Q3, Max                                             │
│                                                                         │
│  df['column'].describe()                                               │
│  # Returns: count, mean, std, min, 25%, 50%, 75%, max                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Measures of Shape

```
UKURAN BENTUK DISTRIBUSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SKEWNESS (Kemiringan)                                              │
│  ────────────────────────                                              │
│                                                                         │
│  Mengukur asimetri distribusi.                                        │
│                                                                         │
│  Left-Skewed       Symmetric         Right-Skewed                     │
│  (Negative)                          (Positive)                        │
│       ╱╲               ╱╲                  ╱╲                          │
│      ╱  ╲             ╱  ╲                ╱  ╲                         │
│     ╱    ╲           ╱    ╲              ╱    ╲                        │
│    ╱      ╲         ╱      ╲            ╱      ╲                       │
│  ─╱────────╲───   ─╱────────╲───     ─╱────────╲───                   │
│  skew < 0         skew ≈ 0           skew > 0                         │
│                                                                         │
│  from scipy.stats import skew                                          │
│  skew(data)                                                            │
│                                                                         │
│  Interpretation:                                                       │
│  │skew│ < 0.5   → Approximately symmetric                             │
│  0.5 < │skew│ < 1 → Moderately skewed                                 │
│  │skew│ > 1     → Highly skewed                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. KURTOSIS (Keruncingan)                                             │
│  ─────────────────────────                                             │
│                                                                         │
│  Mengukur "ketajaman" puncak dan "berat" ekor distribusi.             │
│                                                                         │
│  Platykurtic       Mesokurtic        Leptokurtic                      │
│  (Flat)            (Normal)          (Peaked)                         │
│                                                                         │
│      ___              ╱╲                 █                             │
│     ╱   ╲            ╱  ╲               ╱╲                             │
│    ╱     ╲          ╱    ╲             ╱  ╲                            │
│   ╱───────╲        ╱──────╲           ╱────╲                           │
│  kurtosis < 0     kurtosis = 0      kurtosis > 0                      │
│  (excess)         (excess)          (excess)                          │
│                                                                         │
│  from scipy.stats import kurtosis                                      │
│  kurtosis(data)  # Excess kurtosis (Normal = 0)                       │
│                                                                         │
│  High kurtosis → More outliers, heavy tails                           │
│  Low kurtosis  → Fewer outliers, light tails                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Probability Distributions

```
COMMON PROBABILITY DISTRIBUTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. NORMAL (Gaussian) DISTRIBUTION                                     │
│  ─────────────────────────────────                                     │
│                                                                         │
│  "Bell curve" - paling umum dalam data science.                       │
│                                                                         │
│                   ┌─────────────────────────────────┐                  │
│                   │          ╱ ╲                    │                  │
│                   │         ╱   ╲                   │                  │
│                   │        ╱     ╲                  │                  │
│                   │       ╱       ╲                 │                  │
│                   │      ╱    μ    ╲                │                  │
│                   │     ╱           ╲               │                  │
│                   │    ╱             ╲              │                  │
│                   │───╱───────────────╲────         │                  │
│                   │   ◄── 68% ──►      │            │                  │
│                   │   ◄───── 95% ─────►│            │                  │
│                   │   ◄─────── 99.7% ─────────►     │                  │
│                   │   μ-3σ  μ-2σ  μ-σ  μ  μ+σ μ+2σ μ+3σ               │
│                   └─────────────────────────────────┘                  │
│                                                                         │
│  Empirical Rule (68-95-99.7):                                         │
│  • 68% within ±1σ                                                     │
│  • 95% within ±2σ                                                     │
│  • 99.7% within ±3σ                                                   │
│                                                                         │
│  from scipy import stats                                               │
│  stats.norm.pdf(x, loc=mean, scale=std)  # Probability density       │
│  stats.norm.cdf(x, loc=mean, scale=std)  # Cumulative probability    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. UNIFORM DISTRIBUTION                                               │
│  ───────────────────────                                               │
│                                                                         │
│  Semua nilai dalam range memiliki probabilitas sama.                  │
│                                                                         │
│       │  ┌─────────────────────────┐                                   │
│   P   │  │                         │                                   │
│       │  │                         │                                   │
│       └──┴─────────────────────────┴──                                 │
│           a                       b                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. BINOMIAL DISTRIBUTION                                              │
│  ────────────────────────                                              │
│                                                                         │
│  Jumlah sukses dalam n percobaan independen.                          │
│                                                                         │
│  stats.binom.pmf(k, n, p)  # P(X = k)                                 │
│  Example: Flip coin 10 times, P(5 heads)?                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. POISSON DISTRIBUTION                                               │
│  ───────────────────────                                               │
│                                                                         │
│  Jumlah events dalam interval waktu/ruang tertentu.                   │
│                                                                         │
│  stats.poisson.pmf(k, mu)  # P(X = k)                                 │
│  Example: 5 customers/hour, P(3 customers in next hour)?              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Z-Score (Standard Score)

```
Z-SCORE (STANDARD SCORE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Z-Score = berapa standard deviations dari mean.                       │
│                                                                         │
│        x - μ                                                           │
│  z = ─────────                                                         │
│          σ                                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE:                                                              │
│                                                                         │
│  Skor ujian: μ = 70, σ = 10                                           │
│  Andi dapat 85. Berapa z-score?                                       │
│                                                                         │
│  z = (85 - 70) / 10 = 1.5                                             │
│                                                                         │
│  Artinya: Andi 1.5 standard deviations di atas rata-rata.             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERPRETATION:                                                       │
│                                                                         │
│  z = 0    → At the mean                                               │
│  z = 1    → 1 std above mean (~84th percentile)                       │
│  z = 2    → 2 std above mean (~97.7th percentile)                     │
│  z = -1   → 1 std below mean (~16th percentile)                       │
│  z = -2   → 2 std below mean (~2.3rd percentile)                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PYTHON:                                                               │
│                                                                         │
│  from scipy import stats                                               │
│                                                                         │
│  # Calculate z-score                                                   │
│  z = (x - mean) / std                                                  │
│  # Or:                                                                 │
│  z = stats.zscore(data)                                                │
│                                                                         │
│  # Z-score to percentile                                               │
│  percentile = stats.norm.cdf(z) * 100                                  │
│                                                                         │
│  # Percentile to z-score                                               │
│  z = stats.norm.ppf(percentile / 100)                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Python Implementation

```python
# COMPLETE DESCRIPTIVE STATISTICS EXAMPLE

import numpy as np
import pandas as pd
from scipy import stats

# Sample dataset
data = [23, 45, 56, 32, 67, 34, 89, 12, 43, 55, 78, 23, 34, 56, 67]

# Convert to numpy array
arr = np.array(data)

print("="*50)
print("DESCRIPTIVE STATISTICS")
print("="*50)

# ═══════════════════════════════════════════════════════════════════
# MEASURES OF CENTRAL TENDENCY
# ═══════════════════════════════════════════════════════════════════
print("\n--- Central Tendency ---")
print(f"Mean:   {np.mean(arr):.2f}")
print(f"Median: {np.median(arr):.2f}")
print(f"Mode:   {stats.mode(arr, keepdims=True).mode[0]}")

# ═══════════════════════════════════════════════════════════════════
# MEASURES OF DISPERSION
# ═══════════════════════════════════════════════════════════════════
print("\n--- Dispersion ---")
print(f"Range:    {np.ptp(arr)}")
print(f"Variance: {np.var(arr, ddof=1):.2f} (sample)")
print(f"Std Dev:  {np.std(arr, ddof=1):.2f} (sample)")

# ═══════════════════════════════════════════════════════════════════
# PERCENTILES AND QUARTILES
# ═══════════════════════════════════════════════════════════════════
print("\n--- Percentiles ---")
q1, q2, q3 = np.percentile(arr, [25, 50, 75])
print(f"Q1 (25%): {q1}")
print(f"Q2 (50%): {q2}")
print(f"Q3 (75%): {q3}")
print(f"IQR:      {q3 - q1}")

# ═══════════════════════════════════════════════════════════════════
# SHAPE
# ═══════════════════════════════════════════════════════════════════
print("\n--- Shape ---")
print(f"Skewness: {stats.skew(arr):.3f}")
print(f"Kurtosis: {stats.kurtosis(arr):.3f}")

# ═══════════════════════════════════════════════════════════════════
# FIVE-NUMBER SUMMARY
# ═══════════════════════════════════════════════════════════════════
print("\n--- Five-Number Summary ---")
print(f"Min:    {np.min(arr)}")
print(f"Q1:     {q1}")
print(f"Median: {q2}")
print(f"Q3:     {q3}")
print(f"Max:    {np.max(arr)}")

# Using pandas for quick summary
df = pd.DataFrame({'values': data})
print(f"\n--- Pandas describe() ---")
print(df['values'].describe())
```

---

## 9. Latihan

### Latihan 1: Perhitungan Manual

```
SOAL:

Diberikan data nilai ujian:
78, 82, 85, 88, 90, 92, 95, 68, 72, 75

Hitung (secara manual, kemudian verifikasi dengan Python):
1. Mean
2. Median
3. Mode
4. Range
5. Variance (sample)
6. Standard Deviation (sample)
7. Q1, Q2, Q3
8. IQR
```

### Latihan 2: Interpretasi

```
SOAL:

Distribusi gaji karyawan memiliki:
Mean = Rp 8.000.000
Median = Rp 5.500.000
Std Dev = Rp 4.000.000

1. Apa yang bisa disimpulkan dari perbedaan mean dan median?
2. Berapa z-score karyawan dengan gaji Rp 12.000.000?
3. Jika gaji terdistribusi normal, berapa persentase karyawan
   yang bergaji > Rp 10.000.000?
```

---

## 10. Rangkuman

```
RINGKASAN STATISTIK DESKRIPTIF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CENTRAL TENDENCY                                                   │
│     • Mean: Average, sensitive to outliers                            │
│     • Median: Middle value, robust to outliers                        │
│     • Mode: Most frequent value                                       │
│                                                                         │
│  2. DISPERSION                                                         │
│     • Range = Max - Min                                               │
│     • Variance = Average squared deviation                            │
│     • Std Dev = √Variance (same unit as data)                        │
│     • IQR = Q3 - Q1 (middle 50%)                                     │
│                                                                         │
│  3. PERCENTILES/QUARTILES                                              │
│     • Q1 (25%), Q2 (50%=Median), Q3 (75%)                            │
│     • Five-number summary: Min, Q1, Q2, Q3, Max                       │
│                                                                         │
│  4. SHAPE                                                              │
│     • Skewness: Symmetry (positive = right tail)                     │
│     • Kurtosis: Peakedness and tail weight                           │
│                                                                         │
│  5. Z-SCORE                                                            │
│     • z = (x - μ) / σ                                                 │
│     • Standardizes data to mean=0, std=1                              │
│                                                                         │
│  6. DISTRIBUTIONS                                                      │
│     • Normal: Bell curve, 68-95-99.7 rule                            │
│     • Uniform, Binomial, Poisson                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Bruce, P., & Bruce, A. (2017). *Practical Statistics for Data Scientists*. O'Reilly.
2. Walpole, R.E. (2016). *Probability & Statistics for Engineers & Scientists*.
3. SciPy Documentation: https://docs.scipy.org/doc/scipy/

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Visualisasi Data**
- Principles of effective visualization
- Matplotlib dan Seaborn
- Chart selection guide
- Interactive visualizations
