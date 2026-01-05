# Eigenvalue dan Eigenvector
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** eigenvalue, eigenvector, diagonalisasi, PCA, karakteristik polynomial

---

## 1. Pendahuluan

```
EIGENVALUE DAN EIGENVECTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INTUISI:                                                               │
│  Ketika matriks A mengalikan vektor v, hasilnya adalah vektor          │
│  yang BISA BERUBAH arah dan panjang.                                   │
│                                                                         │
│  EIGENVECTOR adalah vektor khusus yang ketika dikalikan dengan A,      │
│  hasilnya TETAP SEARAH, hanya berubah SKALA.                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Av⃗ = λv⃗                                                     │   │
│  │                                                                  │   │
│  │  Dimana:                                                         │   │
│  │  • v⃗ = EIGENVECTOR (vektor yang arahnya tidak berubah)         │   │
│  │  • λ = EIGENVALUE (skalar pengali / faktor skala)               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│       │          ●                                                     │
│       │         /│                                                     │
│       │        / │  Av⃗ = λv⃗ (hanya diperbesar, arah sama)            │
│       │       /  │                                                     │
│       │      /   │                                                     │
│       │     ●────┼──  v⃗ (eigenvector)                                 │
│       │    /     │                                                     │
│       │   /      │                                                     │
│       └──────────┴───                                                  │
│                                                                         │
│  MENGAPA PENTING?                                                       │
│  • PCA: eigenvector = arah variasi maksimum                            │
│  • Stability analysis                                                   │
│  • Google PageRank: eigenvector dari adjacency matrix                  │
│  • Quantum mechanics                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Definisi Formal

```
DEFINISI EIGENVALUE DAN EIGENVECTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Untuk matriks bujur sangkar A ∈ ℝⁿˣⁿ:                                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  λ adalah EIGENVALUE dari A jika ada vektor v⃗ ≠ 0⃗ sehingga:    │   │
│  │                                                                  │   │
│  │     Av⃗ = λv⃗                                                     │   │
│  │                                                                  │   │
│  │  v⃗ disebut EIGENVECTOR yang bersesuaian dengan λ               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN PENTING:                                                       │
│  • v⃗ TIDAK BOLEH vektor nol (0⃗)                                       │
│  • Jika v⃗ adalah eigenvector, maka cv⃗ juga eigenvector (c ≠ 0)        │
│  • Eigenvalue bisa: positif, negatif, nol, atau kompleks               │
│                                                                         │
│  INTERPRETASI EIGENVALUE:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  λ > 1  : Diperbesar (stretch)                                  │   │
│  │  λ = 1  : Tidak berubah                                         │   │
│  │  0 < λ < 1 : Dikecilkan (shrink)                               │   │
│  │  λ = 0  : Ditekan ke nol                                        │   │
│  │  λ < 0  : Dibalik arah DAN diskala                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Mencari Eigenvalue

```
MENCARI EIGENVALUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH DERIVASI:                                                      │
│  ─────────────────────────────────────────────────────────────────     │
│  Av⃗ = λv⃗                                                               │
│  Av⃗ - λv⃗ = 0⃗                                                          │
│  Av⃗ - λIv⃗ = 0⃗                                                         │
│  (A - λI)v⃗ = 0⃗                                                         │
│                                                                         │
│  Ini adalah sistem homogen. Untuk solusi non-trivial (v⃗ ≠ 0⃗):         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     det(A - λI) = 0                                              │   │
│  │                                                                  │   │
│  │     ↑ PERSAMAAN KARAKTERISTIK                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH (Matriks 2×2):                                                  │
│  ─────────────────────────────────────────────────────────────────     │
│      ┌───────┐                                                         │
│  A = │ 4   1 │                                                         │
│      │ 2   3 │                                                         │
│      └───────┘                                                         │
│                                                                         │
│  A - λI = ┌───────────┐   ┌───────┐   ┌─────────────┐                  │
│           │ 4   1     │ - │ λ   0 │ = │ 4-λ    1    │                  │
│           │ 2   3     │   │ 0   λ │   │  2    3-λ   │                  │
│           └───────────┘   └───────┘   └─────────────┘                  │
│                                                                         │
│  det(A - λI) = (4-λ)(3-λ) - (1)(2) = 0                                 │
│              = 12 - 4λ - 3λ + λ² - 2 = 0                               │
│              = λ² - 7λ + 10 = 0                                        │
│              = (λ - 5)(λ - 2) = 0                                      │
│                                                                         │
│  EIGENVALUE: λ₁ = 5, λ₂ = 2                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Mencari Eigenvector

```
MENCARI EIGENVECTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk setiap eigenvalue λ, selesaikan: (A - λI)v⃗ = 0⃗                  │
│                                                                         │
│  CONTOH (lanjutan):                                                     │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  UNTUK λ₁ = 5:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  (A - 5I)v⃗ = 0⃗                                                  │   │
│  │                                                                  │   │
│  │  ┌─────────────┐ ┌────┐   ┌───┐                                 │   │
│  │  │ 4-5    1   │ │ x  │   │ 0 │                                 │   │
│  │  │  2    3-5  │ │ y  │ = │ 0 │                                 │   │
│  │  └─────────────┘ └────┘   └───┘                                 │   │
│  │                                                                  │   │
│  │  ┌─────────────┐ ┌────┐   ┌───┐                                 │   │
│  │  │ -1    1    │ │ x  │   │ 0 │                                 │   │
│  │  │  2   -2    │ │ y  │ = │ 0 │                                 │   │
│  │  └─────────────┘ └────┘   └───┘                                 │   │
│  │                                                                  │   │
│  │  -x + y = 0  →  y = x                                           │   │
│  │                                                                  │   │
│  │  Eigenvector: v⃗₁ = t[1, 1]ᵀ  (t ≠ 0)                           │   │
│  │  Pilih t=1: v⃗₁ = [1, 1]ᵀ                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNTUK λ₂ = 2:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  (A - 2I)v⃗ = 0⃗                                                  │   │
│  │                                                                  │   │
│  │  ┌─────────────┐ ┌────┐   ┌───┐                                 │   │
│  │  │  2    1    │ │ x  │   │ 0 │                                 │   │
│  │  │  2    1    │ │ y  │ = │ 0 │                                 │   │
│  │  └─────────────┘ └────┘   └───┘                                 │   │
│  │                                                                  │   │
│  │  2x + y = 0  →  y = -2x                                         │   │
│  │                                                                  │   │
│  │  Eigenvector: v⃗₂ = t[1, -2]ᵀ  (t ≠ 0)                          │   │
│  │  Pilih t=1: v⃗₂ = [1, -2]ᵀ                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERIFIKASI:                                                            │
│  Av⃗₁ = [4 1][1] = [5] = 5[1] = 5v⃗₁  ✓                                │
│        [2 3][1]   [5]    [1]                                           │
│                                                                         │
│  Av⃗₂ = [4 1][ 1] = [ 2] = 2[ 1] = 2v⃗₂  ✓                             │
│        [2 3][-2]   [-4]    [-2]                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Sifat-Sifat Eigenvalue

```
SIFAT-SIFAT EIGENVALUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk matriks A ∈ ℝⁿˣⁿ dengan eigenvalue λ₁, λ₂, ..., λₙ:             │
│                                                                         │
│  1. TRACE                                                               │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  tr(A) = λ₁ + λ₂ + ... + λₙ                                 │    │
│     │                                                              │    │
│     │  Contoh: A = [4 1]  tr(A) = 7                               │    │
│     │              [2 3]  λ₁ + λ₂ = 5 + 2 = 7  ✓                  │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. DETERMINAN                                                          │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  det(A) = λ₁ × λ₂ × ... × λₙ                                │    │
│     │                                                              │    │
│     │  Contoh: det(A) = 4×3 - 1×2 = 10                            │    │
│     │          λ₁ × λ₂ = 5 × 2 = 10  ✓                            │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. EIGENVALUE MATRIKS KHUSUS                                           │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  • A⁻¹ memiliki eigenvalue: 1/λ₁, 1/λ₂, ...                 │    │
│     │  • Aᵏ memiliki eigenvalue: λ₁ᵏ, λ₂ᵏ, ...                    │    │
│     │  • A + cI memiliki eigenvalue: λ₁+c, λ₂+c, ...              │    │
│     │  • cA memiliki eigenvalue: cλ₁, cλ₂, ...                    │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  4. MATRIKS SIMETRIS                                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  • Semua eigenvalue REAL                                    │    │
│     │  • Eigenvector untuk λ berbeda → ORTOGONAL                  │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  5. MATRIKS SEGITIGA & DIAGONAL                                         │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  Eigenvalue = elemen diagonal                               │    │
│     │                                                              │    │
│     │  ┌─────────────┐                                            │    │
│     │  │ 3   *   *   │  Eigenvalue: 3, 5, 2                       │    │
│     │  │ 0   5   *   │                                            │    │
│     │  │ 0   0   2   │                                            │    │
│     │  └─────────────┘                                            │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Diagonalisasi

```
DIAGONALISASI MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Matriks A dapat didiagonalisasi jika:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     A = PDP⁻¹                                                   │   │
│  │                                                                  │   │
│  │  dimana:                                                         │   │
│  │  D = matriks diagonal berisi eigenvalue                         │   │
│  │  P = matriks dengan kolom berisi eigenvector                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYARAT DIAGONALISASI:                                                  │
│  A diagonalizable jika memiliki n eigenvector independen linear        │
│                                                                         │
│  CONTOH (lanjutan):                                                     │
│  ─────────────────────────────────────────────────────────────────     │
│  A = [4 1]    λ₁=5, v⃗₁=[1,1]ᵀ    λ₂=2, v⃗₂=[1,-2]ᵀ                   │
│      [2 3]                                                             │
│                                                                         │
│  P = [v⃗₁ | v⃗₂] = ┌─────────┐    D = ┌───────┐                         │
│                   │ 1    1  │        │ 5   0 │                         │
│                   │ 1   -2  │        │ 0   2 │                         │
│                   └─────────┘        └───────┘                         │
│                                                                         │
│  VERIFIKASI: A = PDP⁻¹                                                  │
│                                                                         │
│  KEGUNAAN DIAGONALISASI:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Menghitung Aᵏ dengan EFISIEN:                               │   │
│  │     Aᵏ = PDᵏP⁻¹                                                 │   │
│  │                                                                  │   │
│  │     Dᵏ = ┌──────────┐  ← cukup pangkatkan diagonal             │   │
│  │          │ λ₁ᵏ   0  │                                          │   │
│  │          │  0   λ₂ᵏ │                                          │   │
│  │          └──────────┘                                          │   │
│  │                                                                  │   │
│  │  2. Memahami perilaku transformasi                              │   │
│  │  3. Solving differential equations                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Eigendecomposition Matriks Simetris

```
EIGENDECOMPOSITION MATRIKS SIMETRIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk matriks simetris A (A = Aᵀ):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     A = QΛQᵀ                                                    │   │
│  │                                                                  │   │
│  │  dimana:                                                         │   │
│  │  Q = matriks ORTONORMAL (QᵀQ = I)                               │   │
│  │      kolom Q = eigenvector yang dinormalisasi                   │   │
│  │  Λ = matriks diagonal berisi eigenvalue                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│      ┌───────┐                                                         │
│  A = │ 2   1 │  (simetris)                                            │
│      │ 1   2 │                                                         │
│      └───────┘                                                         │
│                                                                         │
│  Persamaan karakteristik:                                               │
│  det(A - λI) = (2-λ)² - 1 = λ² - 4λ + 3 = (λ-3)(λ-1) = 0              │
│  λ₁ = 3, λ₂ = 1                                                        │
│                                                                         │
│  Eigenvector (dinormalisasi):                                           │
│  v⃗₁ = [1/√2, 1/√2]ᵀ   (untuk λ₁ = 3)                                  │
│  v⃗₂ = [1/√2, -1/√2]ᵀ  (untuk λ₂ = 1)                                  │
│                                                                         │
│  Q = ┌────────────────┐    Λ = ┌───────┐                               │
│      │ 1/√2    1/√2  │        │ 3   0 │                               │
│      │ 1/√2   -1/√2  │        │ 0   1 │                               │
│      └────────────────┘        └───────┘                               │
│                                                                         │
│  A = QΛQᵀ                                                              │
│                                                                         │
│  APLIKASI:                                                              │
│  • PCA (Principal Component Analysis)                                  │
│  • Spectral clustering                                                  │
│  • Covariance matrix decomposition                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aplikasi di Data Science

```
APLIKASI EIGENVALUE DI DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PRINCIPAL COMPONENT ANALYSIS (PCA)                                  │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  • Covariance matrix C = (1/n)XᵀX                           │    │
│     │  • Eigenvector C = arah principal component                 │    │
│     │  • Eigenvalue = varians yang dijelaskan                     │    │
│     │                                                              │    │
│     │  Langkah:                                                    │    │
│     │  1. Standardisasi data X                                    │    │
│     │  2. Hitung covariance matrix C                              │    │
│     │  3. Hitung eigenvalue dan eigenvector                       │    │
│     │  4. Urutkan berdasarkan eigenvalue (besar ke kecil)        │    │
│     │  5. Pilih k eigenvector teratas                             │    │
│     │  6. Proyeksikan data: X_new = XW                            │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. GOOGLE PAGERANK                                                     │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  • Web = graph, pages = nodes, links = edges                │    │
│     │  • Transition matrix M                                       │    │
│     │  • PageRank = eigenvector untuk eigenvalue = 1              │    │
│     │  • Mr⃗ = r⃗  (steady state)                                   │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. SPECTRAL CLUSTERING                                                 │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  • Laplacian matrix dari similarity graph                   │    │
│     │  • Eigenvector dengan eigenvalue terkecil                   │    │
│     │  • Gunakan sebagai fitur untuk clustering                   │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  4. SINGULAR VALUE DECOMPOSITION (SVD)                                  │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  A = UΣVᵀ                                                   │    │
│     │                                                              │    │
│     │  • Singular values σ = √(eigenvalue dari AᵀA)              │    │
│     │  • Aplikasi: recommender systems, image compression        │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                            │
│     • Av⃗ = λv⃗ (eigenvalue λ, eigenvector v⃗)                          │
│     • v⃗ ≠ 0⃗                                                            │
│                                                                         │
│  2. MENCARI EIGENVALUE                                                  │
│     • Persamaan karakteristik: det(A - λI) = 0                         │
│                                                                         │
│  3. MENCARI EIGENVECTOR                                                 │
│     • Selesaikan: (A - λI)v⃗ = 0⃗                                        │
│                                                                         │
│  4. SIFAT                                                               │
│     • tr(A) = Σλᵢ                                                      │
│     • det(A) = Πλᵢ                                                      │
│     • Matriks simetris: eigenvalue real, eigenvector ortogonal        │
│                                                                         │
│  5. DIAGONALISASI                                                       │
│     • A = PDP⁻¹ (jika n eigenvector independen)                        │
│     • Kegunaan: Aᵏ = PDᵏP⁻¹                                            │
│                                                                         │
│  6. MATRIKS SIMETRIS                                                    │
│     • A = QΛQᵀ (Q ortonormal)                                          │
│                                                                         │
│  7. APLIKASI                                                            │
│     • PCA, PageRank, spectral clustering, SVD                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Cari eigenvalue dan eigenvector dari:
   A = ┌───────┐
       │ 3   1 │
       │ 1   3 │
       └───────┘

2. Cari eigenvalue dari matriks segitiga:
   B = ┌─────────────┐
       │ 2   1   3   │
       │ 0   4   5   │
       │ 0   0   1   │
       └─────────────┘

3. Verifikasi bahwa tr(A) = λ₁ + λ₂ dan det(A) = λ₁ × λ₂ untuk:
   A = ┌───────┐
       │ 5   2 │
       │ 2   2 │
       └───────┘

4. Diagonalisasikan matriks:
   C = ┌───────┐
       │ 1   2 │
       │ 0   3 │
       └───────┘
   Tuliskan P, D, dan P⁻¹.

5. Hitung A⁴ menggunakan diagonalisasi:
   A = ┌───────┐
       │ 2   0 │
       │ 0   3 │
       └───────┘

6. Jelaskan mengapa eigenvalue matriks simetris selalu real.
```

---

## 11. Referensi

1. Strang, G. (2016). *Introduction to Linear Algebra*. Wellesley-Cambridge.
2. Lay, D. C. (2016). *Linear Algebra and Its Applications*. Pearson.
3. Aggarwal, C. C. (2020). *Linear Algebra and Optimization for ML*. Springer.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Transformasi Linear**
- Definisi transformasi linear
- Representasi matriks transformasi
- Transformasi geometri (rotasi, refleksi, proyeksi)
- Kernel dan range transformasi
