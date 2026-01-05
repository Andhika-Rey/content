# Aplikasi di Data Science
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** regresi linear, PCA, SVD, logistic regression, aplikasi

---

## 1. Pendahuluan

```
MATEMATIKA SEBAGAI FONDASI DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PETA KONEKSI:                                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       ALJABAR LINEAR          KALKULUS                          │   │
│  │            │                      │                             │   │
│  │     ┌──────┴──────┐        ┌──────┴──────┐                      │   │
│  │     │             │        │             │                      │   │
│  │  Matriks    Eigenvalue   Gradien    Optimisasi                 │   │
│  │     │             │        │             │                      │   │
│  │     └──────┬──────┘        └──────┬──────┘                      │   │
│  │            │                      │                             │   │
│  │            └──────────┬───────────┘                             │   │
│  │                       │                                         │   │
│  │              MACHINE LEARNING                                   │   │
│  │                       │                                         │   │
│  │       ┌───────────────┼───────────────┐                        │   │
│  │       │               │               │                        │   │
│  │   Regression        PCA          Classification                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DALAM BAB INI:                                                         │
│  Kita akan melihat bagaimana semua konsep yang telah dipelajari        │
│  DIGUNAKAN dalam algoritma Data Science yang nyata                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Linear Regression

```
LINEAR REGRESSION SEBAGAI OPTIMISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan data (xᵢ, yᵢ), cari model linear y = Xβ                     │
│                                                                         │
│  BENTUK MATRIKS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────┐ ┌────┐   ┌────┐                             │   │
│  │  │ 1  x₁₁  x₁₂ ...│ │ β₀ │   │ y₁ │                             │   │
│  │  │ 1  x₂₁  x₂₂ ...│ │ β₁ │   │ y₂ │                             │   │
│  │  │ ⋮   ⋮    ⋮     │ │ β₂ │ ≈ │ ⋮  │                             │   │
│  │  │ 1  xₙ₁  xₙ₂ ...│ │ ⋮  │   │ yₙ │                             │   │
│  │  └────────────────┘ └────┘   └────┘                             │   │
│  │        X              β        y                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI OBJEKTIF (Mean Squared Error):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  L(β) = ‖Xβ - y‖² = (Xβ - y)ᵀ(Xβ - y)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI ANALITIK (Normal Equation):                                     │
│  ∇L = 2Xᵀ(Xβ - y) = 0                                                  │
│  XᵀXβ = Xᵀy                                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     β* = (XᵀX)⁻¹Xᵀy                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MATEMATIKA YANG DIGUNAKAN:                                             │
│  • Perkalian matriks (Xᵀy, XᵀX)                                        │
│  • Invers matriks (XᵀX)⁻¹                                              │
│  • Gradien (∇L)                                                         │
│  • Optimisasi (∇L = 0)                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Ridge Regression (L2 Regularization)

```
RIDGE REGRESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Linear regression dengan regularisasi L2                              │
│                                                                         │
│  FUNGSI OBJEKTIF:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     L(β) = ‖Xβ - y‖² + λ‖β‖²                                    │   │
│  │                                                                  │   │
│  │     MSE term    Regularization term                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI:                                                                │
│  ∇L = 2Xᵀ(Xβ - y) + 2λβ = 0                                           │
│  (XᵀX + λI)β = Xᵀy                                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     β* = (XᵀX + λI)⁻¹Xᵀy                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EFEK λ:                                                                │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │  λ = 0   : Linear regression biasa                            │     │
│  │  λ kecil : Sedikit shrinkage                                   │     │
│  │  λ besar : β mendekati 0 (underfitting)                       │     │
│  │  λ → ∞   : β → 0                                               │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
│  KEUNTUNGAN:                                                            │
│  • (XᵀX + λI) SELALU invertible (mengatasi multikolinearitas)         │
│  • Mengurangi overfitting                                               │
│  • Lebih stabil secara numerik                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Principal Component Analysis (PCA)

```
PRINCIPAL COMPONENT ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN:                                                                │
│  Reduksi dimensi dengan mempertahankan VARIANS maksimum                │
│                                                                         │
│  LANGKAH-LANGKAH:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STANDARDISASI DATA                                          │   │
│  │     X̃ = (X - μ) / σ   (mean = 0, std = 1)                      │   │
│  │                                                                  │   │
│  │  2. HITUNG COVARIANCE MATRIX                                    │   │
│  │     C = (1/n) X̃ᵀX̃                                               │   │
│  │                                                                  │   │
│  │  3. HITUNG EIGENVALUE & EIGENVECTOR                             │   │
│  │     Cv⃗ = λv⃗                                                     │   │
│  │                                                                  │   │
│  │  4. URUTKAN EIGENVALUE (BESAR → KECIL)                          │   │
│  │     λ₁ ≥ λ₂ ≥ ... ≥ λₙ                                          │   │
│  │                                                                  │   │
│  │  5. PILIH TOP k EIGENVECTOR                                     │   │
│  │     W = [v⃗₁ | v⃗₂ | ... | v⃗ₖ]  ∈ ℝⁿˣᵏ                          │   │
│  │                                                                  │   │
│  │  6. PROYEKSIKAN DATA                                            │   │
│  │     Z = X̃W  ∈ ℝᵐˣᵏ                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • Eigenvector = arah principal component                              │
│  • Eigenvalue = varians yang dijelaskan oleh PC tersebut              │
│  • Explained variance ratio = λᵢ / Σλⱼ                                 │
│                                                                         │
│  VISUALISASI:                                                           │
│       y                ↗ PC1 (arah varians maksimum)                   │
│       │    ● ●                                                         │
│       │   ●   ●        ↑ PC2 (ortogonal ke PC1)                       │
│       │  ●  ●  ●                                                       │
│       │   ●   ●                                                        │
│       │    ● ●                                                         │
│       └──────────── x                                                  │
│                                                                         │
│  MATEMATIKA YANG DIGUNAKAN:                                             │
│  • Covariance matrix (simetris)                                        │
│  • Eigendecomposition                                                   │
│  • Proyeksi vektor                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Singular Value Decomposition (SVD)

```
SINGULAR VALUE DECOMPOSITION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Setiap matriks A ∈ ℝᵐˣⁿ dapat didekomposisi menjadi:                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     A = UΣVᵀ                                                    │   │
│  │                                                                  │   │
│  │  U ∈ ℝᵐˣᵐ : matriks ortogonal (left singular vectors)         │   │
│  │  Σ ∈ ℝᵐˣⁿ : matriks diagonal (singular values σ₁≥σ₂≥...≥0)    │   │
│  │  V ∈ ℝⁿˣⁿ : matriks ortogonal (right singular vectors)        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN DENGAN EIGEN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • AᵀA = VΣᵀUᵀUΣVᵀ = VΣ²Vᵀ                                     │   │
│  │    → V = eigenvector dari AᵀA                                  │   │
│  │    → σᵢ² = eigenvalue dari AᵀA                                  │   │
│  │                                                                  │   │
│  │  • AAᵀ = UΣVᵀVΣᵀUᵀ = UΣ²Uᵀ                                     │   │
│  │    → U = eigenvector dari AAᵀ                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LOW-RANK APPROXIMATION:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Aₖ = Σᵢ₌₁ᵏ σᵢ u⃗ᵢ v⃗ᵢᵀ   (rank-k approximation)                 │   │
│  │                                                                  │   │
│  │  Eckart-Young Theorem:                                          │   │
│  │  Aₖ adalah aproksimasi rank-k TERBAIK dari A                   │   │
│  │  dalam Frobenius norm                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI:                                                              │
│  • Image compression                                                    │
│  • Recommender systems (matrix factorization)                          │
│  • Latent Semantic Analysis (NLP)                                      │
│  • Noise reduction                                                      │
│  • Pseudoinverse: A⁺ = VΣ⁺Uᵀ                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Logistic Regression

```
LOGISTIC REGRESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Binary Classification                                         │
│  Prediksi P(y = 1 | x⃗)                                                  │
│                                                                         │
│  MODEL:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  P(y=1|x⃗) = σ(w⃗ᵀx⃗ + b) = 1 / (1 + e^(-(w⃗ᵀx⃗+b)))                │   │
│  │                                                                  │   │
│  │  σ(z) = 1/(1+e⁻ᶻ)   (sigmoid function)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIGMOID FUNCTION:                                                      │
│       1 │          ────────────                                        │
│         │        ╱                                                      │
│     0.5 │──────╋──────                                                 │
│         │    ╱                                                          │
│       0 │────────────                                                  │
│         └─────┼─────── z                                               │
│               0                                                         │
│                                                                         │
│  LOSS FUNCTION (Cross-Entropy / Log Loss):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  L(w⃗) = -Σᵢ [yᵢ log(p̂ᵢ) + (1-yᵢ) log(1-p̂ᵢ)]                    │   │
│  │                                                                  │   │
│  │  dimana p̂ᵢ = σ(w⃗ᵀx⃗ᵢ + b)                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPTIMISASI:                                                            │
│  Tidak ada closed-form solution, gunakan gradient descent              │
│                                                                         │
│  GRADIEN:                                                               │
│  ∂L/∂w⃗ = Σᵢ (p̂ᵢ - yᵢ) x⃗ᵢ = Xᵀ(p̂ - y)                                 │
│                                                                         │
│  UPDATE RULE:                                                           │
│  w⃗ ← w⃗ - α Xᵀ(p̂ - y)                                                  │
│                                                                         │
│  MATEMATIKA YANG DIGUNAKAN:                                             │
│  • Produk matriks-vektor                                               │
│  • Chain rule (backpropagation)                                        │
│  • Gradient descent                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Neural Network Basics

```
NEURAL NETWORK - MATEMATIKA DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SINGLE LAYER:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INPUT      WEIGHTS       ACTIVATION      OUTPUT                │   │
│  │                                                                  │   │
│  │   x⃗    →    W, b    →    σ(Wx⃗ + b)   →    ŷ                   │   │
│  │                                                                  │   │
│  │  (n×1)     (m×n)          (m×1)           (m×1)                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MULTI-LAYER (DEEP):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Layer 1: h⃗₁ = σ(W₁x⃗ + b₁)                                     │   │
│  │  Layer 2: h⃗₂ = σ(W₂h⃗₁ + b₂)                                    │   │
│  │  ...                                                            │   │
│  │  Output:  ŷ = softmax(Wₗh⃗ₗ₋₁ + bₗ)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BACKPROPAGATION:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Gunakan CHAIN RULE untuk menghitung gradien                   │   │
│  │                                                                  │   │
│  │  ∂L     ∂L    ∂ŷ    ∂h⃗ₗ₋₁         ∂h⃗₁                          │   │
│  │  ── = ─── × ─── × ────── × ... × ────                          │   │
│  │  ∂W₁   ∂ŷ    ∂h⃗ₗ₋₁  ∂h⃗ₗ₋₂         ∂W₁                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MATEMATIKA YANG DIGUNAKAN:                                             │
│  • Perkalian matriks (forward pass)                                    │
│  • Chain rule (backpropagation)                                        │
│  • Gradient descent variants (SGD, Adam)                               │
│  • Jacobian (untuk layer-wise gradients)                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Recommender Systems

```
RECOMMENDER SYSTEMS - MATRIX FACTORIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  User-item rating matrix R ∈ ℝᵐˣⁿ (banyak missing values)             │
│                                                                         │
│            Item 1  Item 2  Item 3  ...                                 │
│  User 1  │   5       ?       3     ...                                 │
│  User 2  │   ?       4       ?     ...                                 │
│  User 3  │   2       ?       5     ...                                 │
│   ...    │  ...     ...     ...    ...                                 │
│                                                                         │
│  MATRIX FACTORIZATION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     R ≈ PQᵀ                                                     │   │
│  │                                                                  │   │
│  │  P ∈ ℝᵐˣᵏ : user latent factors                                │   │
│  │  Q ∈ ℝⁿˣᵏ : item latent factors                                │   │
│  │  k << min(m, n) : number of latent factors                     │   │
│  │                                                                  │   │
│  │  r̂ᵤᵢ = p⃗ᵤ · q⃗ᵢ                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OBJECTIVE:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  min   Σ (rᵤᵢ - p⃗ᵤ·q⃗ᵢ)² + λ(‖P‖² + ‖Q‖²)                       │   │
│  │  P,Q (u,i)∈Ω                                                     │   │
│  │                                                                  │   │
│  │  Ω = set of observed ratings                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPTIMISASI:                                                            │
│  • Alternating Least Squares (ALS)                                     │
│  • Stochastic Gradient Descent                                         │
│                                                                         │
│  HUBUNGAN DENGAN SVD:                                                   │
│  Matrix factorization mirip dengan truncated SVD                       │
│  R ≈ UₖΣₖVₖᵀ ≈ (UₖΣₖ^(1/2))(Σₖ^(1/2)Vₖᵀ) = PQᵀ                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN - KONEKSI MATEMATIKA DI DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA              MATEMATIKA YANG DIGUNAKAN                       │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  Linear Regression      Perkalian matriks, invers, normal equation     │
│                                                                         │
│  Ridge/Lasso           Regularization, optimisasi constrained          │
│                                                                         │
│  PCA                    Eigendecomposition, covariance matrix          │
│                                                                         │
│  SVD                    Singular value decomposition, low-rank approx  │
│                                                                         │
│  Logistic Regression    Sigmoid, cross-entropy, gradient descent       │
│                                                                         │
│  Neural Networks        Chain rule, Jacobian, backpropagation          │
│                                                                         │
│  Recommender Systems    Matrix factorization, ALS, SGD                 │
│                                                                         │
│  SVM                    Lagrange multipliers, KKT, duality             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  PESAN UTAMA:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Matematika adalah BAHASA dari Machine Learning.                │   │
│  │  Memahami fondasi matematika memungkinkan Anda untuk:          │   │
│  │                                                                  │   │
│  │  • Memahami MENGAPA algoritma bekerja                          │   │
│  │  • Debug dan troubleshoot masalah                               │   │
│  │  • Mengembangkan algoritma baru                                 │   │
│  │  • Reading research papers                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. LINEAR REGRESSION
   Data: X = [[1,1], [1,2], [1,3]], y = [2, 4, 5]
   Hitung β = (XᵀX)⁻¹Xᵀy

2. RIDGE REGRESSION
   Dengan data yang sama dan λ = 0.5,
   hitung β = (XᵀX + λI)⁻¹Xᵀy
   Bandingkan dengan hasil OLS.

3. PCA
   Data: X = [[2,3], [3,4], [4,5], [5,6]]
   a. Hitung covariance matrix
   b. Hitung eigenvalue dan eigenvector
   c. Proyeksikan ke PC1

4. SVD
   A = [[1,2], [3,4], [5,6]]
   a. Hitung AᵀA dan eigenvalue-nya
   b. Tentukan singular values

5. LOGISTIC REGRESSION
   Untuk satu iterasi gradient descent dengan α = 0.1:
   X = [[1,1], [1,2]], y = [0, 1], w = [0, 0]
   Update w menggunakan ∇L.

6. MATRIX FACTORIZATION
   Rating matrix: R = [[5, ?, 3], [?, 4, ?], [2, ?, 5]]
   Jika P dan Q sudah diketahui, hitung prediksi untuk missing values.
```

---

## 11. Referensi

1. Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*. Springer.
2. Goodfellow, I. et al. (2016). *Deep Learning*. MIT Press.
3. Murphy, K. P. (2012). *Machine Learning: A Probabilistic Perspective*. MIT Press.
4. Aggarwal, C. C. (2020). *Linear Algebra and Optimization for ML*. Springer.

---

## 12. Penutup Mata Kuliah

```
PENUTUP - MATEMATIKA SAINS DATA 2

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TOPIK YANG TELAH DIPELAJARI:                                           │
│                                                                         │
│  ✓ Pengantar Aljabar Linear                                            │
│  ✓ Vektor dan Operasi Vektor                                           │
│  ✓ Matriks dan Operasi Matriks                                         │
│  ✓ Determinan dan Invers Matriks                                       │
│  ✓ Sistem Persamaan Linear                                             │
│  ✓ Eigenvalue dan Eigenvector                                          │
│  ✓ Transformasi Linear                                                  │
│  ✓ Kalkulus Multivariabel                                              │
│  ✓ Optimisasi                                                           │
│  ✓ Aplikasi di Data Science                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  LANGKAH SELANJUTNYA:                                                   │
│                                                                         │
│  • Machine Learning (menerapkan fondasi ini)                           │
│  • Deep Learning (neural networks)                                      │
│  • Statistical Learning Theory                                          │
│  • Convex Optimization (lanjutan)                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  "Mathematics is not about numbers, equations, computations,           │
│   or algorithms: it is about UNDERSTANDING."                           │
│                                              - William Paul Thurston   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

**Selamat! Anda telah menyelesaikan Mata Kuliah Matematika Sains Data 2** 🎓
