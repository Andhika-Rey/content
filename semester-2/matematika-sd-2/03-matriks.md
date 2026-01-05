# Matriks dan Operasi Matriks
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Fundamental
**Keywords:** matriks, operasi matriks, transpose, simetris, trace, rank

---

## 1. Pendahuluan

```
MATRIKS DALAM DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA = MATRIKS                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dataset dengan m sampel dan n fitur = Matriks m × n            │   │
│  │                                                                  │   │
│  │       Fitur₁  Fitur₂  Fitur₃  ... Fiturₙ                        │   │
│  │       ┌────────────────────────────────┐                        │   │
│  │  S₁   │  x₁₁    x₁₂    x₁₃   ...  x₁ₙ │                        │   │
│  │  S₂   │  x₂₁    x₂₂    x₂₃   ...  x₂ₙ │                        │   │
│  │  S₃   │  x₃₁    x₃₂    x₃₃   ...  x₃ₙ │   X ∈ ℝᵐˣⁿ             │   │
│  │  ...  │  ...    ...    ...   ...  ... │                        │   │
│  │  Sₘ   │  xₘ₁    xₘ₂    xₘ₃   ...  xₘₙ │                        │   │
│  │       └────────────────────────────────┘                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI MATRIKS:                                                      │
│  • Dataset tabular: pandas DataFrame                                   │
│  • Gambar grayscale: pixel intensity matrix                           │
│  • Adjacency matrix: representasi graf                                 │
│  • Covariance matrix: hubungan antar variabel                         │
│  • Weight matrix: parameter neural network                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis-Jenis Matriks

```
JENIS-JENIS MATRIKS KHUSUS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MATRIKS BUJUR SANGKAR (Square Matrix)                              │
│     m = n (jumlah baris = jumlah kolom)                                │
│     ┌─────────┐                                                        │
│     │ 1  2  3 │                                                        │
│     │ 4  5  6 │  A ∈ ℝ³ˣ³                                             │
│     │ 7  8  9 │                                                        │
│     └─────────┘                                                        │
│                                                                         │
│  2. MATRIKS IDENTITAS (I)                                              │
│     Diagonal = 1, lainnya = 0                                          │
│     ┌─────────┐                                                        │
│     │ 1  0  0 │                                                        │
│     │ 0  1  0 │  AI = IA = A                                          │
│     │ 0  0  1 │                                                        │
│     └─────────┘                                                        │
│                                                                         │
│  3. MATRIKS DIAGONAL                                                   │
│     Hanya diagonal utama yang tidak nol                                │
│     ┌─────────┐                                                        │
│     │ 3  0  0 │                                                        │
│     │ 0  5  0 │  diag(3, 5, 2)                                        │
│     │ 0  0  2 │                                                        │
│     └─────────┘                                                        │
│                                                                         │
│  4. MATRIKS SEGITIGA ATAS (Upper Triangular)                           │
│     Elemen di bawah diagonal = 0                                       │
│     ┌─────────┐                                                        │
│     │ 1  2  3 │                                                        │
│     │ 0  5  6 │                                                        │
│     │ 0  0  9 │                                                        │
│     └─────────┘                                                        │
│                                                                         │
│  5. MATRIKS SEGITIGA BAWAH (Lower Triangular)                          │
│     Elemen di atas diagonal = 0                                        │
│     ┌─────────┐                                                        │
│     │ 1  0  0 │                                                        │
│     │ 4  5  0 │                                                        │
│     │ 7  8  9 │                                                        │
│     └─────────┘                                                        │
│                                                                         │
│  6. MATRIKS NOL (Zero Matrix)                                          │
│     Semua elemen = 0                                                   │
│     ┌─────────┐                                                        │
│     │ 0  0  0 │                                                        │
│     │ 0  0  0 │  A + O = A                                            │
│     └─────────┘                                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Transpose Matriks

```
TRANSPOSE MATRIKS (Aᵀ)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Transpose adalah operasi menukar baris menjadi kolom                  │
│  (Aᵀ)ᵢⱼ = Aⱼᵢ                                                          │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────┐ᵀ    ┌───────────┐                                         │
│  │ 1  2  3 │     │ 1  4  7   │                                         │
│  │ 4  5  6 │  =  │ 2  5  8   │                                         │
│  │ 7  8  9 │     │ 3  6  9   │                                         │
│  └─────────┘     └───────────┘                                         │
│   (3 × 3)          (3 × 3)                                             │
│                                                                         │
│  ┌─────────┐ᵀ    ┌─────┐                                               │
│  │ 1  2  3 │     │ 1  4 │                                              │
│  │ 4  5  6 │  =  │ 2  5 │                                              │
│  └─────────┘     │ 3  6 │                                              │
│   (2 × 3)        └─────┘                                               │
│                  (3 × 2)                                               │
│                                                                         │
│  SIFAT TRANSPOSE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • (Aᵀ)ᵀ = A                                                    │   │
│  │  • (A + B)ᵀ = Aᵀ + Bᵀ                                           │   │
│  │  • (cA)ᵀ = cAᵀ                                                  │   │
│  │  • (AB)ᵀ = BᵀAᵀ   ← perhatikan urutan terbalik!                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Matriks Simetris

```
MATRIKS SIMETRIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Matriks A simetris jika A = Aᵀ                                        │
│  (Artinya: aᵢⱼ = aⱼᵢ untuk semua i, j)                                 │
│                                                                         │
│  CONTOH:                                                                │
│  ┌───────────┐                                                         │
│  │ 1   2   3 │                                                         │
│  │ 2   5   4 │  A = Aᵀ ✓ simetris                                     │
│  │ 3   4   9 │                                                         │
│  └───────────┘                                                         │
│                                                                         │
│  APLIKASI DI DATA SCIENCE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. COVARIANCE MATRIX                                           │   │
│  │     Cov(X, Y) = Cov(Y, X)                                       │   │
│  │     ┌─────────────────────────────┐                             │   │
│  │     │ Var(X₁)  Cov(X₁,X₂) ...    │                             │   │
│  │     │ Cov(X₂,X₁) Var(X₂)  ...    │  SIMETRIS                   │   │
│  │     │ ...        ...       ...    │                             │   │
│  │     └─────────────────────────────┘                             │   │
│  │                                                                  │   │
│  │  2. CORRELATION MATRIX                                          │   │
│  │     Corr(X, Y) = Corr(Y, X)                                     │   │
│  │                                                                  │   │
│  │  3. SIMILARITY MATRIX                                           │   │
│  │     sim(A, B) = sim(B, A)                                       │   │
│  │                                                                  │   │
│  │  4. ADJACENCY MATRIX (graf tidak berarah)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT MATRIKS SIMETRIS:                                                │
│  • Selalu bujur sangkar                                                │
│  • Eigenvalue selalu REAL                                              │
│  • Eigenvector orthogonal                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Perkalian Matriks-Vektor

```
PERKALIAN MATRIKS-VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  A ∈ ℝᵐˣⁿ × x⃗ ∈ ℝⁿ = b⃗ ∈ ℝᵐ                                          │
│                                                                         │
│  RUMUS:                                                                 │
│  bᵢ = Σⱼ aᵢⱼ × xⱼ = (baris i dari A) · x⃗                              │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ┌─────────┐   ┌───┐   ┌─────────────────────┐   ┌────┐         │   │
│  │  │ 1  2  3 │   │ 1 │   │ 1×1 + 2×2 + 3×3    │   │ 14 │         │   │
│  │  │ 4  5  6 │ × │ 2 │ = │ 4×1 + 5×2 + 6×3    │ = │ 32 │         │   │
│  │  └─────────┘   │ 3 │   └─────────────────────┘   └────┘         │   │
│  │   (2 × 3)      └───┘                              (2 × 1)       │   │
│  │                (3 × 1)                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. KOMBINASI LINEAR KOLOM                                      │   │
│  │     Ax⃗ = x₁(kolom 1) + x₂(kolom 2) + ... + xₙ(kolom n)         │   │
│  │                                                                  │   │
│  │     ┌─────────┐       ┌───┐   ┌───┐   ┌───┐   ┌────┐           │   │
│  │     │ 1  2  3 │[1]    │ 1 │   │ 2 │   │ 3 │   │ 14 │           │   │
│  │     │ 4  5  6 │[2] = 1│ 4 │+ 2│ 5 │+ 3│ 6 │ = │ 32 │           │   │
│  │     └─────────┘[3]    └───┘   └───┘   └───┘   └────┘           │   │
│  │                                                                  │   │
│  │  2. TRANSFORMASI LINEAR                                         │   │
│  │     Matriks A "mentransformasi" vektor x⃗ menjadi b⃗              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI:                                                              │
│  • Prediksi: ŷ = Xβ (regresi linear)                                   │
│  • Neural Network: output = W × input + bias                          │
│  • Transformasi: rotasi, scaling, proyeksi                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Perkalian Matriks-Matriks

```
PERKALIAN MATRIKS-MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYARAT:                                                                │
│  A ∈ ℝᵐˣⁿ × B ∈ ℝⁿˣᵖ = C ∈ ℝᵐˣᵖ                                       │
│  (kolom A = baris B)                                                   │
│                                                                         │
│  RUMUS:                                                                 │
│  cᵢⱼ = Σₖ aᵢₖ × bₖⱼ = (baris i dari A) · (kolom j dari B)              │
│                                                                         │
│  CONTOH DETAIL:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │       ┌───────┐   ┌───────┐                                     │   │
│  │   A = │ 1   2 │   │ 5   6 │ = B                                 │   │
│  │       │ 3   4 │   │ 7   8 │                                     │   │
│  │       └───────┘   └───────┘                                     │   │
│  │        (2×2)       (2×2)                                        │   │
│  │                                                                  │   │
│  │   c₁₁ = [1,2]·[5,7] = 1×5 + 2×7 = 19                           │   │
│  │   c₁₂ = [1,2]·[6,8] = 1×6 + 2×8 = 22                           │   │
│  │   c₂₁ = [3,4]·[5,7] = 3×5 + 4×7 = 43                           │   │
│  │   c₂₂ = [3,4]·[6,8] = 3×6 + 4×8 = 50                           │   │
│  │                                                                  │   │
│  │       ┌─────────┐                                               │   │
│  │   C = │ 19   22 │                                               │   │
│  │       │ 43   50 │                                               │   │
│  │       └─────────┘                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT:                                                                 │
│  • AB ≠ BA (umumnya TIDAK komutatif)                                   │
│  • (AB)C = A(BC) (asosiatif)                                           │
│  • A(B + C) = AB + AC (distributif)                                    │
│  • AI = IA = A                                                          │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  Perkalian naif: O(n³) untuk matriks n × n                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Trace Matriks

```
TRACE MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Trace adalah jumlah elemen diagonal utama matriks bujur sangkar       │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  tr(A) = Σᵢ aᵢᵢ = a₁₁ + a₂₂ + ... + aₙₙ                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────┐                                                           │
│  │ 1  2  3 │                                                           │
│  │ 4  5  6 │  tr(A) = 1 + 5 + 9 = 15                                  │
│  │ 7  8  9 │                                                           │
│  └─────────┘                                                           │
│                                                                         │
│  SIFAT TRACE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • tr(A + B) = tr(A) + tr(B)                                    │   │
│  │  • tr(cA) = c × tr(A)                                           │   │
│  │  • tr(Aᵀ) = tr(A)                                               │   │
│  │  • tr(AB) = tr(BA)   ← cyclic property                          │   │
│  │  • tr(ABC) = tr(BCA) = tr(CAB)                                  │   │
│  │  • tr(I) = n (untuk matriks n × n)                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI:                                                              │
│  • tr(A) = Σ eigenvalues                                               │
│  • Loss function: tr(XᵀX) = ‖X‖²_F (Frobenius norm squared)           │
│  • Variance total: tr(Σ) dalam covariance matrix                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rank Matriks

```
RANK MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Rank adalah jumlah baris (atau kolom) yang INDEPENDEN LINEAR          │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • Rank = dimensi ruang yang di-span oleh baris/kolom                  │
│  • Rank = jumlah pivot dalam bentuk eselon baris                       │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A = ┌─────────┐                                                │   │
│  │      │ 1  2  3 │  → Baris 1: [1, 2, 3]                         │   │
│  │      │ 2  4  6 │  → Baris 2: [2, 4, 6] = 2 × Baris 1           │   │
│  │      └─────────┘                                                │   │
│  │                                                                  │   │
│  │  Baris 2 = 2 × Baris 1 (DEPENDEN)                               │   │
│  │  rank(A) = 1                                                    │   │
│  │                                                                  │   │
│  │  B = ┌─────────┐                                                │   │
│  │      │ 1  0  2 │  → Semua baris independen                     │   │
│  │      │ 0  1  3 │                                                │   │
│  │      └─────────┘                                                │   │
│  │                                                                  │   │
│  │  rank(B) = 2                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT:                                                                 │
│  • rank(A) ≤ min(m, n) untuk A ∈ ℝᵐˣⁿ                                  │
│  • rank(A) = rank(Aᵀ)                                                  │
│  • Full rank: rank(A) = min(m, n)                                      │
│                                                                         │
│  FULL RANK vs RANK DEFICIENT:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Full rank    → Matriks invertible (jika bujur sangkar)        │   │
│  │  Rank deficient → Ada kolom/baris yang redundan                │   │
│  │                → Sistem tidak punya solusi unik                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Operasi Element-wise

```
OPERASI ELEMENT-WISE (HADAMARD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Operasi yang diterapkan pada elemen-per-elemen                        │
│                                                                         │
│  HADAMARD PRODUCT (⊙):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────┐       ┌───────┐       ┌─────────────┐               │   │
│  │  │ 1   2 │       │ 5   6 │       │ 1×5   2×6   │   ┌─────────┐ │   │
│  │  │ 3   4 │  ⊙    │ 7   8 │   =   │ 3×7   4×8   │ = │ 5   12  │ │   │
│  │  └───────┘       └───────┘       └─────────────┘   │21   32  │ │   │
│  │                                                     └─────────┘ │   │
│  │  (C)ᵢⱼ = (A)ᵢⱼ × (B)ᵢⱼ                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI ELEMENT-WISE LAIN:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Penjumlahan:   A + B  (sudah element-wise)                    │   │
│  │  Pembagian:     A ⊘ B  (aᵢⱼ / bᵢⱼ)                             │   │
│  │  Fungsi:        sin(A), exp(A), log(A), A²                     │   │
│  │                 diterapkan pada setiap elemen                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH exp(A):                                                         │
│  ┌───────┐           ┌───────────────┐                                 │
│  │ 0   1 │           │ e⁰    e¹      │   ┌───────────┐                │
│  │ 2   3 │  → exp → │ e²    e³      │ ≈ │ 1    2.7 │                │
│  └───────┘           └───────────────┘   │ 7.4  20  │                │
│                                           └───────────┘                │
│                                                                         │
│  APLIKASI:                                                              │
│  • Masking dalam deep learning                                         │
│  • Attention mechanisms                                                 │
│  • Feature scaling                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. JENIS MATRIKS KHUSUS                                                │
│     • Bujur sangkar, identitas, diagonal                               │
│     • Segitiga atas/bawah, nol                                         │
│                                                                         │
│  2. TRANSPOSE (Aᵀ)                                                     │
│     • Menukar baris dan kolom                                          │
│     • (AB)ᵀ = BᵀAᵀ                                                     │
│                                                                         │
│  3. MATRIKS SIMETRIS                                                    │
│     • A = Aᵀ                                                           │
│     • Contoh: covariance, correlation matrix                           │
│                                                                         │
│  4. PERKALIAN MATRIKS-VEKTOR                                            │
│     • Ax⃗ = kombinasi linear kolom A                                    │
│     • Interpretasi: transformasi linear                                │
│                                                                         │
│  5. PERKALIAN MATRIKS-MATRIKS                                           │
│     • Syarat: kolom A = baris B                                        │
│     • AB ≠ BA (tidak komutatif)                                        │
│                                                                         │
│  6. TRACE                                                               │
│     • tr(A) = jumlah diagonal                                          │
│     • tr(AB) = tr(BA)                                                  │
│                                                                         │
│  7. RANK                                                                │
│     • Jumlah baris/kolom independen linear                             │
│     • Full rank → invertible                                           │
│                                                                         │
│  8. OPERASI ELEMENT-WISE                                                │
│     • Hadamard product (⊙)                                             │
│     • Fungsi diterapkan per elemen                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Diberikan:
   A = ┌─────────┐    B = ┌─────────┐
       │ 1  2  3 │        │ 1  0  2 │
       │ 4  5  6 │        │ 0  1  1 │
       └─────────┘        │ 2  1  0 │
                          └─────────┘
   
   a. Hitung Aᵀ
   b. Hitung AB (jika memungkinkan)
   c. Apakah B simetris?

2. Hitung trace dari:
   C = ┌───────────┐
       │ 3   1   4 │
       │ 1   5   9 │
       │ 2   6   5 │
       └───────────┘

3. Tentukan rank dari matriks:
   D = ┌─────────┐
       │ 1  2  3 │
       │ 4  5  6 │
       │ 7  8  9 │
       └─────────┘

4. Hitung Hadamard product:
   ┌───────┐       ┌───────┐
   │ 2   3 │  ⊙    │ 1   4 │
   │ 1   5 │       │ 2   3 │
   └───────┘       └───────┘

5. Diberikan A = ┌───────┐  dan x⃗ = ┌───┐
                 │ 1   2 │          │ 3 │
                 │ 3   4 │          │ 2 │
                 └───────┘          └───┘
   
   a. Hitung Ax⃗
   b. Interpretasikan hasil sebagai kombinasi linear kolom
```

---

## 12. Referensi

1. Strang, G. (2016). *Introduction to Linear Algebra*. Wellesley-Cambridge.
2. Lay, D. C. (2016). *Linear Algebra and Its Applications*. Pearson.
3. Boyd, S. & Vandenberghe, L. (2018). *Introduction to Applied Linear Algebra*. Cambridge.

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Determinan dan Invers Matriks**
- Perhitungan determinan
- Sifat-sifat determinan
- Matriks invers dan cara menghitung
- Aplikasi dalam menyelesaikan sistem linear
