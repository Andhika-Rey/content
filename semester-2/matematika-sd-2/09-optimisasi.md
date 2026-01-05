# Optimisasi
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** optimisasi, convex, lagrange multiplier, constrained, regularization

---

## 1. Pendahuluan

```
OPTIMISASI DALAM DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Optimisasi adalah proses mencari nilai TERBAIK (minimal/maksimal)     │
│  dari suatu fungsi objektif                                             │
│                                                                         │
│  BENTUK UMUM:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  minimize   f(x⃗)           ← fungsi objektif                   │   │
│  │     x⃗                                                           │   │
│  │  subject to gᵢ(x⃗) ≤ 0     ← inequality constraints             │   │
│  │             hⱼ(x⃗) = 0     ← equality constraints               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI DI DATA SCIENCE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Linear Regression: min ‖Xβ - y‖²                             │   │
│  │  • Logistic Regression: max Σ log P(yᵢ|xᵢ)                      │   │
│  │  • SVM: min ‖w‖² s.t. yᵢ(w·xᵢ + b) ≥ 1                         │   │
│  │  • Neural Network: min Loss(weights)                            │   │
│  │  • Regularization: min Loss + λR(w)                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Unconstrained Optimization

```
OPTIMISASI TANPA KENDALA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  minimize f(x⃗)  dimana x⃗ ∈ ℝⁿ                                         │
│                                                                         │
│  KONDISI TITIK KRITIS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kondisi Perlu (First Order):                                   │   │
│  │  ∇f(x⃗*) = 0⃗                                                     │   │
│  │                                                                  │   │
│  │  Kondisi Cukup (Second Order):                                  │   │
│  │  H(x⃗*) definit positif → MINIMUM lokal                         │   │
│  │  H(x⃗*) definit negatif → MAKSIMUM lokal                        │   │
│  │  H(x⃗*) indefinit      → SADDLE point                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  f(x, y) = x² + 2y² - 2xy - 4x                                         │
│                                                                         │
│  ∇f = [2x - 2y - 4, 4y - 2x]ᵀ = 0⃗                                      │
│                                                                         │
│  2x - 2y = 4   →   x = y + 2                                           │
│  4y - 2x = 0   →   4y - 2(y+2) = 0 → y = 2                             │
│                    x = 4                                                │
│                                                                         │
│  Titik kritis: (4, 2)                                                  │
│                                                                         │
│  H = ┌───────┐                                                         │
│      │ 2  -2 │                                                         │
│      │-2   4 │                                                         │
│      └───────┘                                                         │
│                                                                         │
│  det(H) = 8 - 4 = 4 > 0  dan  H₁₁ = 2 > 0                             │
│  → H definit positif → (4, 2) adalah MINIMUM                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Convexity

```
FUNGSI CONVEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI GEOMETRI:                                                     │
│  Fungsi f convex jika garis penghubung dua titik pada grafik          │
│  SELALU di atas grafik                                                  │
│                                                                         │
│  DEFINISI MATEMATIS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  f(λx⃗ + (1-λ)y⃗) ≤ λf(x⃗) + (1-λ)f(y⃗)                           │   │
│  │                                                                  │   │
│  │  untuk semua x⃗, y⃗ dan 0 ≤ λ ≤ 1                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│       │               ●───────────●                                    │
│       │              ╱             ╲   garis penghubung               │
│       │             ╱   ╭─────╮     ╲                                 │
│     f │            ╱   ╱       ╲     ╲                                │
│       │           ●───╱─────────╲────●  grafik f                      │
│       │              ╱           ╲                                     │
│       └──────────────────────────────── x                              │
│                  convex                                                 │
│                                                                         │
│  SIFAT PENTING:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Setiap minimum lokal = minimum GLOBAL                        │   │
│  │  • ∇f = 0 → titik tersebut adalah minimum global               │   │
│  │  • Mudah dioptimisasi dengan gradient descent                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH FUNGSI CONVEX:                                                  │
│  ✓ f(x) = x²                                                           │
│  ✓ f(x) = eˣ                                                           │
│  ✓ f(x) = |x|                                                          │
│  ✓ f(x⃗) = ‖x⃗‖² (norm kuadrat)                                         │
│  ✓ Linear: f(x⃗) = a⃗ᵀx⃗                                                 │
│  ✓ Quadratic: f(x⃗) = x⃗ᵀAx⃗ (A definit positif)                        │
│                                                                         │
│  KONDISI CONVEXITY:                                                     │
│  f convex ⟺ H(x⃗) definit positif semidefinit ∀x⃗                       │
│  (semua eigenvalue H ≥ 0)                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Lagrange Multipliers

```
LAGRANGE MULTIPLIERS (EQUALITY CONSTRAINTS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  minimize  f(x⃗)                                                         │
│  subject to  h(x⃗) = 0                                                   │
│                                                                         │
│  METODE LAGRANGE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Bentuk fungsi Lagrangian:                                   │   │
│  │     L(x⃗, λ) = f(x⃗) + λh(x⃗)                                     │   │
│  │                                                                  │   │
│  │  2. Selesaikan sistem:                                          │   │
│  │     ∇ₓL = ∇f + λ∇h = 0⃗                                         │   │
│  │     h(x⃗) = 0                                                    │   │
│  │                                                                  │   │
│  │  λ disebut LAGRANGE MULTIPLIER                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  minimize  f(x, y) = x² + y²                                           │
│  s.t.      h(x, y) = x + y - 1 = 0                                     │
│                                                                         │
│  L = x² + y² + λ(x + y - 1)                                            │
│                                                                         │
│  ∂L/∂x = 2x + λ = 0  →  x = -λ/2                                       │
│  ∂L/∂y = 2y + λ = 0  →  y = -λ/2                                       │
│  ∂L/∂λ = x + y - 1 = 0                                                 │
│                                                                         │
│  Substitusi: -λ/2 + (-λ/2) - 1 = 0                                     │
│              -λ = 1                                                     │
│              λ = -1                                                     │
│                                                                         │
│  x = y = 1/2                                                           │
│                                                                         │
│  SOLUSI: (1/2, 1/2) dengan f* = 1/2                                    │
│                                                                         │
│  INTERPRETASI GEOMETRI:                                                 │
│  Di titik optimal, gradien f dan gradien h SEJAJAR                    │
│  ∇f = -λ∇h                                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. KKT Conditions

```
KARUSH-KUHN-TUCKER (INEQUALITY CONSTRAINTS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  minimize  f(x⃗)                                                         │
│  s.t.      gᵢ(x⃗) ≤ 0   (i = 1, ..., m)                                 │
│            hⱼ(x⃗) = 0   (j = 1, ..., p)                                 │
│                                                                         │
│  LAGRANGIAN:                                                            │
│  L(x⃗, μ, λ) = f(x⃗) + Σᵢ μᵢgᵢ(x⃗) + Σⱼ λⱼhⱼ(x⃗)                         │
│                                                                         │
│  KONDISI KKT:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STATIONARITY:                                               │   │
│  │     ∇f + Σᵢ μᵢ∇gᵢ + Σⱼ λⱼ∇hⱼ = 0⃗                               │   │
│  │                                                                  │   │
│  │  2. PRIMAL FEASIBILITY:                                         │   │
│  │     gᵢ(x⃗*) ≤ 0,  hⱼ(x⃗*) = 0                                    │   │
│  │                                                                  │   │
│  │  3. DUAL FEASIBILITY:                                           │   │
│  │     μᵢ ≥ 0                                                      │   │
│  │                                                                  │   │
│  │  4. COMPLEMENTARY SLACKNESS:                                    │   │
│  │     μᵢgᵢ(x⃗*) = 0   ∀i                                          │   │
│  │     (μᵢ = 0 ATAU gᵢ = 0)                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPLEMENTARY SLACKNESS artinya:                                       │
│  • Jika constraint tidak aktif (gᵢ < 0), maka μᵢ = 0                   │
│  • Jika μᵢ > 0, maka constraint harus aktif (gᵢ = 0)                   │
│                                                                         │
│  APLIKASI SVM:                                                          │
│  • Constraint: yᵢ(w⃗·x⃗ᵢ + b) ≥ 1                                       │
│  • Support vectors = titik dengan constraint aktif                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Regularization

```
REGULARIZATION SEBAGAI CONSTRAINED OPTIMIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH OVERFITTING:                                                   │
│  Model terlalu "memori" training data, performa buruk di test data     │
│                                                                         │
│  SOLUSI: REGULARIZATION                                                 │
│  Tambahkan penalty untuk kompleksitas model                            │
│                                                                         │
│  BENTUK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  minimize  L(w⃗) + λR(w⃗)                                         │   │
│  │                                                                  │   │
│  │  L(w⃗) = loss function (data fidelity)                           │   │
│  │  R(w⃗) = regularizer (complexity penalty)                        │   │
│  │  λ    = regularization strength                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS REGULARIZATION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  L2 (RIDGE):                                                    │   │
│  │  R(w⃗) = ‖w⃗‖² = Σᵢ wᵢ²                                          │   │
│  │  • Shrink weights ke 0 (tidak persis 0)                        │   │
│  │  • Closed-form solution: w⃗ = (XᵀX + λI)⁻¹Xᵀy                   │   │
│  │                                                                  │   │
│  │  L1 (LASSO):                                                    │   │
│  │  R(w⃗) = ‖w⃗‖₁ = Σᵢ |wᵢ|                                         │   │
│  │  • Sparse weights (banyak wᵢ = 0)                              │   │
│  │  • Feature selection                                            │   │
│  │                                                                  │   │
│  │  ELASTIC NET:                                                   │   │
│  │  R(w⃗) = α‖w⃗‖₁ + (1-α)‖w⃗‖²                                     │   │
│  │  • Kombinasi L1 dan L2                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EQUIVALENSI DENGAN CONSTRAINED:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  min L(w⃗) + λ‖w⃗‖²  ⟺  min L(w⃗)  s.t. ‖w⃗‖² ≤ t               │   │
│  │                                                                  │   │
│  │  Untuk setiap λ, ada t yang memberikan solusi sama             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Metode Optimisasi Numerik

```
METODE OPTIMISASI NUMERIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. GRADIENT DESCENT                                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  x⃗⁽ᵗ⁺¹⁾ = x⃗⁽ᵗ⁾ - α∇f(x⃗⁽ᵗ⁾)                                 │    │
│     │                                                              │    │
│     │  Kelebihan: Sederhana                                       │    │
│     │  Kekurangan: Lambat untuk fungsi ill-conditioned            │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. NEWTON'S METHOD                                                     │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  x⃗⁽ᵗ⁺¹⁾ = x⃗⁽ᵗ⁾ - H(x⃗⁽ᵗ⁾)⁻¹ ∇f(x⃗⁽ᵗ⁾)                        │    │
│     │                                                              │    │
│     │  Kelebihan: Konvergensi cepat (kuadratik)                  │    │
│     │  Kekurangan: Hitung dan invert Hessian mahal (O(n³))       │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. STOCHASTIC GRADIENT DESCENT (SGD)                                   │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  x⃗⁽ᵗ⁺¹⁾ = x⃗⁽ᵗ⁾ - α∇fᵢ(x⃗⁽ᵗ⁾)   (random sample i)            │    │
│     │                                                              │    │
│     │  Kelebihan: Cepat per iterasi, escape local minima         │    │
│     │  Kekurangan: Noisy, perlu learning rate scheduling         │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  4. MOMENTUM                                                            │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  v⃗⁽ᵗ⁺¹⁾ = βv⃗⁽ᵗ⁾ + ∇f(x⃗⁽ᵗ⁾)                                 │    │
│     │  x⃗⁽ᵗ⁺¹⁾ = x⃗⁽ᵗ⁾ - αv⃗⁽ᵗ⁺¹⁾                                    │    │
│     │                                                              │    │
│     │  β ≈ 0.9 (momentum coefficient)                             │    │
│     │  Tambah "inersia" untuk percepat konvergensi               │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  5. ADAM (Adaptive Moment Estimation)                                   │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  Kombinasi momentum + adaptive learning rate               │    │
│     │  • Track first moment (mean gradient)                       │    │
│     │  • Track second moment (variance gradient)                  │    │
│     │  • Paling populer dalam deep learning                       │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Duality

```
DUALITY DALAM OPTIMISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRIMAL PROBLEM:                                                        │
│  minimize  f(x⃗)                                                         │
│  s.t.      gᵢ(x⃗) ≤ 0                                                   │
│            hⱼ(x⃗) = 0                                                   │
│                                                                         │
│  LAGRANGIAN:                                                            │
│  L(x⃗, μ, λ) = f(x⃗) + Σᵢ μᵢgᵢ(x⃗) + Σⱼ λⱼhⱼ(x⃗)                         │
│                                                                         │
│  DUAL FUNCTION:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  g(μ, λ) = min L(x⃗, μ, λ)                                       │   │
│  │             x⃗                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DUAL PROBLEM:                                                          │
│  maximize  g(μ, λ)                                                     │
│  s.t.      μ ≥ 0                                                       │
│                                                                         │
│  DUALITY GAP:                                                           │
│  • d* = nilai optimal dual                                             │
│  • p* = nilai optimal primal                                           │
│  • d* ≤ p* (weak duality, selalu)                                      │
│  • d* = p* (strong duality, untuk masalah convex)                      │
│                                                                         │
│  KEGUNAAN DUALITY:                                                      │
│  • Kadang dual lebih mudah diselesaikan                                │
│  • Memberikan lower bound untuk primal                                 │
│  • Insight tentang struktur masalah                                    │
│  • Aplikasi: SVM dual formulation                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. OPTIMISASI UNCONSTRAINED                                            │
│     • ∇f = 0 (kondisi perlu)                                           │
│     • H definit positif → minimum                                      │
│                                                                         │
│  2. CONVEXITY                                                           │
│     • Lokal min = global min                                           │
│     • Mudah dioptimisasi                                                │
│                                                                         │
│  3. LAGRANGE MULTIPLIERS                                                │
│     • L(x, λ) = f(x) + λh(x)                                           │
│     • ∇L = 0                                                           │
│                                                                         │
│  4. KKT CONDITIONS                                                      │
│     • Stationarity, feasibility, complementary slackness               │
│                                                                         │
│  5. REGULARIZATION                                                      │
│     • L2 (Ridge): ‖w‖²                                                 │
│     • L1 (Lasso): ‖w‖₁ (sparse)                                        │
│                                                                         │
│  6. METODE NUMERIK                                                      │
│     • Gradient Descent: x ← x - α∇f                                    │
│     • Newton: x ← x - H⁻¹∇f                                            │
│     • SGD, Momentum, Adam                                               │
│                                                                         │
│  7. DUALITY                                                             │
│     • Dual ≤ Primal (weak)                                             │
│     • Dual = Primal untuk convex (strong)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Cari minimum dari f(x, y) = x² + 4y² - 2x - 8y + 5
   menggunakan kondisi ∇f = 0.

2. Gunakan Lagrange multipliers untuk:
   maximize  f(x, y) = xy
   s.t.      x + 2y = 6

3. Tentukan apakah fungsi berikut convex:
   a. f(x) = x⁴
   b. f(x) = log(x) untuk x > 0
   c. f(x, y) = x² - y²

4. Tulis kondisi KKT untuk:
   minimize  x² + y²
   s.t.      x + y ≥ 2
             x ≥ 0

5. Ridge Regression:
   Untuk data: X = [[1,1], [1,2], [1,3]], y = [2, 3, 5]
   Hitung w⃗ = (XᵀX + λI)⁻¹Xᵀy dengan λ = 1

6. Lakukan 3 iterasi gradient descent untuk:
   f(x, y) = x² + 2y² - 2xy
   mulai dari (4, 4) dengan α = 0.1
```

---

## 11. Referensi

1. Boyd, S. & Vandenberghe, L. (2004). *Convex Optimization*. Cambridge.
2. Nocedal, J. & Wright, S. (2006). *Numerical Optimization*. Springer.
3. Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Aplikasi di Data Science**
- Linear Regression sebagai optimisasi
- Logistic Regression dan MLE
- Principal Component Analysis
- Singular Value Decomposition
