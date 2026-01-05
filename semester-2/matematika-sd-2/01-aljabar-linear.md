# Pengantar Aljabar Linear
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Fundamental
**Keywords:** aljabar linear, vektor, matriks, ruang vektor, data science

---

## 1. Pendahuluan

```
PENGANTAR ALJABAR LINEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Aljabar Linear adalah cabang matematika yang mempelajari:             │
│  • VEKTOR dan operasinya                                                │
│  • MATRIKS dan operasinya                                               │
│  • SISTEM PERSAMAAN LINEAR                                              │
│  • TRANSFORMASI LINEAR                                                  │
│  • RUANG VEKTOR                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  MENGAPA PENTING UNTUK DATA SCIENCE?                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DATA sebagai MATRIKS                                        │   │
│  │     Dataset = baris (sampel) × kolom (fitur)                    │   │
│  │                                                                  │   │
│  │  2. MACHINE LEARNING berbasis aljabar linear                    │   │
│  │     Regresi, PCA, Neural Networks → operasi matriks             │   │
│  │                                                                  │   │
│  │  3. TRANSFORMASI DATA                                           │   │
│  │     Normalisasi, rotasi, proyeksi → transformasi linear         │   │
│  │                                                                  │   │
│  │  4. OPTIMISASI                                                  │   │
│  │     Gradient descent, least squares → vektor dan matriks       │   │
│  │                                                                  │   │
│  │  5. EFISIENSI KOMPUTASI                                         │   │
│  │     GPU computing → operasi matriks paralel                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Skalar, Vektor, Matriks, dan Tensor

```
HIERARKI STRUKTUR DATA MATEMATIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SKALAR        VEKTOR          MATRIKS          TENSOR          │   │
│  │  (0-D)         (1-D)           (2-D)            (n-D)           │   │
│  │                                                                  │   │
│  │   5            [1]            [1 2 3]        [[[1,2],[3,4]],   │   │
│  │                [2]            [4 5 6]         [[5,6],[7,8]]]   │   │
│  │                [3]            [7 8 9]                           │   │
│  │                                                                  │   │
│  │  Satu nilai    Array 1D       Array 2D        Array n-D         │   │
│  │  a ∈ ℝ         v ∈ ℝⁿ         A ∈ ℝᵐˣⁿ       T ∈ ℝⁿ¹ˣⁿ²ˣ...   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH DI DATA SCIENCE:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SKALAR:  Satu nilai prediksi, learning rate = 0.01            │   │
│  │  VEKTOR:  Satu baris data [umur, tinggi, berat]                │   │
│  │  MATRIKS: Dataset lengkap (100 sampel × 5 fitur)               │   │
│  │  TENSOR:  Gambar RGB (tinggi × lebar × 3 channel)              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI:                                                                │
│  • Skalar: huruf kecil italic (a, b, x)                                │
│  • Vektor: huruf tebal kecil (v, x, b) atau dengan panah (v⃗)         │
│  • Matriks: huruf kapital tebal (A, B, X)                              │
│  • Tensor: huruf kapital tebal dengan subscript (𝒯ᵢⱼₖ)                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Vektor

### 3.1 Definisi dan Representasi

```
VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Vektor adalah besaran yang memiliki MAGNITUDE (besar) dan ARAH        │
│  Secara matematis: urutan teratur dari n bilangan real                 │
│                                                                         │
│  REPRESENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Vektor Kolom:        Vektor Baris:                             │   │
│  │       ┌───┐                                                      │   │
│  │       │ 1 │            [1  2  3] = v⃗ᵀ                           │   │
│  │   v⃗ = │ 2 │            (transpose dari kolom)                   │   │
│  │       │ 3 │                                                      │   │
│  │       └───┘                                                      │   │
│  │                                                                  │   │
│  │   v⃗ ∈ ℝ³ (vektor 3 dimensi)                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI DI ℝ²:                                                    │
│                                                                         │
│       y                                                                 │
│       │         ● (3, 2)                                               │
│       │        /                                                       │
│     2 ├───────●                                                        │
│       │      /│                                                        │
│       │     / │                                                        │
│       │    /  │                                                        │
│       │   /   │                                                        │
│       │  /    │                                                        │
│       │ /     │                                                        │
│       │/      │                                                        │
│       └───────┴───────── x                                             │
│       0       3                                                        │
│       v⃗ = [3, 2]ᵀ                                                     │
│                                                                         │
│  TERMINOLOGI:                                                           │
│  • KOMPONEN: elemen individual (v₁, v₂, v₃, ...)                      │
│  • DIMENSI: jumlah komponen (v ∈ ℝⁿ → dimensi n)                      │
│  • ORIGIN: titik (0, 0, ..., 0)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Operasi Vektor Dasar

```
OPERASI VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PENJUMLAHAN VEKTOR                                                  │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │         ┌───┐   ┌───┐   ┌─────┐                             │    │
│     │         │ 1 │   │ 4 │   │ 1+4 │   ┌───┐                     │    │
│     │  u⃗ + v⃗ = │ 2 │ + │ 5 │ = │ 2+5 │ = │ 5 │                     │    │
│     │         │ 3 │   │ 6 │   │ 3+6 │   │ 7 │                     │    │
│     │         └───┘   └───┘   └─────┘   │ 9 │                     │    │
│     │                                    └───┘                     │    │
│     │  Komponen-per-komponen                                       │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. PERKALIAN SKALAR                                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │         ┌───┐   ┌─────┐   ┌────┐                            │    │
│     │         │ 1 │   │ 3×1 │   │  3 │                            │    │
│     │  3 × v⃗ = 3 × │ 2 │ = │ 3×2 │ = │  6 │                            │    │
│     │         │ 3 │   │ 3×3 │   │  9 │                            │    │
│     │         └───┘   └─────┘   └────┘                            │    │
│     │                                                              │    │
│     │  Setiap komponen dikali skalar                              │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. PENGURANGAN VEKTOR                                                  │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  u⃗ - v⃗ = u⃗ + (-1)v⃗                                          │    │
│     │                                                              │    │
│     │  [4]   [1]   [4-1]   [3]                                    │    │
│     │  [5] - [2] = [5-2] = [3]                                    │    │
│     │  [6]   [3]   [6-3]   [3]                                    │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  SIFAT OPERASI:                                                         │
│  • Komutatif: u⃗ + v⃗ = v⃗ + u⃗                                          │
│  • Asosiatif: (u⃗ + v⃗) + w⃗ = u⃗ + (v⃗ + w⃗)                              │
│  • Distributif: c(u⃗ + v⃗) = cu⃗ + cv⃗                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Norma (Magnitude) Vektor

```
NORMA VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Norma adalah ukuran "PANJANG" atau "MAGNITUDE" vektor                 │
│                                                                         │
│  JENIS-JENIS NORMA:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  L1 NORM (Manhattan):                                           │   │
│  │  ‖v⃗‖₁ = |v₁| + |v₂| + ... + |vₙ|                               │   │
│  │                                                                  │   │
│  │  Contoh: v⃗ = [3, -4]                                            │   │
│  │  ‖v⃗‖₁ = |3| + |-4| = 3 + 4 = 7                                  │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │                                                                  │   │
│  │  L2 NORM (Euclidean):                                           │   │
│  │  ‖v⃗‖₂ = √(v₁² + v₂² + ... + vₙ²)                               │   │
│  │                                                                  │   │
│  │  Contoh: v⃗ = [3, -4]                                            │   │
│  │  ‖v⃗‖₂ = √(3² + (-4)²) = √(9 + 16) = √25 = 5                    │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │                                                                  │   │
│  │  L∞ NORM (Maximum):                                             │   │
│  │  ‖v⃗‖∞ = max(|v₁|, |v₂|, ..., |vₙ|)                             │   │
│  │                                                                  │   │
│  │  Contoh: v⃗ = [3, -4]                                            │   │
│  │  ‖v⃗‖∞ = max(|3|, |-4|) = max(3, 4) = 4                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNIT VEKTOR:                                                           │
│  Vektor dengan norma = 1                                               │
│  û = v⃗ / ‖v⃗‖   (normalisasi)                                         │
│                                                                         │
│  Contoh: v⃗ = [3, 4], ‖v⃗‖ = 5                                         │
│  û = [3/5, 4/5] = [0.6, 0.8]                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Matriks

### 4.1 Definisi dan Notasi

```
MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Matriks adalah susunan rectangular dari bilangan dalam BARIS          │
│  dan KOLOM                                                              │
│                                                                         │
│  NOTASI:                                                                │
│  A ∈ ℝᵐˣⁿ → matriks dengan m baris dan n kolom                        │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          kolom 1  kolom 2  kolom 3                              │   │
│  │              ↓        ↓        ↓                                │   │
│  │             ┌───────────────────┐                               │   │
│  │  baris 1 →  │  1     2     3   │  ← a₁₁ a₁₂ a₁₃               │   │
│  │  baris 2 →  │  4     5     6   │  ← a₂₁ a₂₂ a₂₃               │   │
│  │             └───────────────────┘                               │   │
│  │                                                                  │   │
│  │  A ∈ ℝ²ˣ³ (2 baris, 3 kolom)                                   │   │
│  │  aᵢⱼ = elemen baris i, kolom j                                  │   │
│  │  a₂₃ = 6                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS MATRIKS KHUSUS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MATRIKS BUJUR SANGKAR: m = n                                   │   │
│  │  ┌─────────┐                                                    │   │
│  │  │ 1  2  3 │  A ∈ ℝ³ˣ³                                         │   │
│  │  │ 4  5  6 │                                                    │   │
│  │  │ 7  8  9 │                                                    │   │
│  │  └─────────┘                                                    │   │
│  │                                                                  │   │
│  │  MATRIKS IDENTITAS: I (diagonal = 1, lainnya = 0)              │   │
│  │  ┌─────────┐                                                    │   │
│  │  │ 1  0  0 │  AI = IA = A                                       │   │
│  │  │ 0  1  0 │                                                    │   │
│  │  │ 0  0  1 │                                                    │   │
│  │  └─────────┘                                                    │   │
│  │                                                                  │   │
│  │  MATRIKS NOL: O (semua elemen = 0)                              │   │
│  │                                                                  │   │
│  │  MATRIKS DIAGONAL: hanya diagonal ≠ 0                          │   │
│  │  ┌─────────┐                                                    │   │
│  │  │ 3  0  0 │                                                    │   │
│  │  │ 0  5  0 │                                                    │   │
│  │  │ 0  0  2 │                                                    │   │
│  │  └─────────┘                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Operasi Matriks Dasar

```
OPERASI MATRIKS DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PENJUMLAHAN MATRIKS (dimensi harus sama)                           │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  ┌───────┐   ┌───────┐   ┌─────────────┐                    │    │
│     │  │ 1  2  │   │ 5  6  │   │ 1+5  2+6    │   ┌───────┐        │    │
│     │  │ 3  4  │ + │ 7  8  │ = │ 3+7  4+8    │ = │ 6   8 │        │    │
│     │  └───────┘   └───────┘   └─────────────┘   │10  12 │        │    │
│     │                                             └───────┘        │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. PERKALIAN SKALAR                                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │       ┌───────┐   ┌─────────────┐                           │    │
│     │       │ 1  2  │   │ 2×1  2×2    │   ┌───────┐               │    │
│     │  2 ×  │ 3  4  │ = │ 2×3  2×4    │ = │ 2   4 │               │    │
│     │       └───────┘   └─────────────┘   │ 6   8 │               │    │
│     │                                      └───────┘               │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. TRANSPOSE                                                           │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  ┌───────┐ᵀ    ┌─────────┐                                  │    │
│     │  │ 1  2  │     │ 1  3  5 │                                  │    │
│     │  │ 3  4  │  =  │ 2  4  6 │                                  │    │
│     │  │ 5  6  │     └─────────┘                                  │    │
│     │  └───────┘                                                   │    │
│     │  A ∈ ℝ³ˣ²  →  Aᵀ ∈ ℝ²ˣ³                                    │    │
│     │  (Aᵀ)ᵢⱼ = Aⱼᵢ                                               │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  SIFAT TRANSPOSE:                                                       │
│  • (Aᵀ)ᵀ = A                                                           │
│  • (A + B)ᵀ = Aᵀ + Bᵀ                                                  │
│  • (cA)ᵀ = cAᵀ                                                         │
│  • (AB)ᵀ = BᵀAᵀ                                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Perkalian Matriks

```
PERKALIAN MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYARAT:                                                                │
│  A ∈ ℝᵐˣⁿ × B ∈ ℝⁿˣᵖ = C ∈ ℝᵐˣᵖ                                       │
│  Kolom A = Baris B                                                      │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  cᵢⱼ = Σₖ aᵢₖ × bₖⱼ                                             │   │
│  │                                                                  │   │
│  │  (baris i dari A) · (kolom j dari B)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ┌─────────┐   ┌─────────┐                                      │   │
│  │  │ 1    2  │   │ 5    6  │                                      │   │
│  │  │ 3    4  │ × │ 7    8  │                                      │   │
│  │  └─────────┘   └─────────┘                                      │   │
│  │   (2×2)         (2×2)                                           │   │
│  │                                                                  │   │
│  │   c₁₁ = 1×5 + 2×7 = 5 + 14 = 19                                │   │
│  │   c₁₂ = 1×6 + 2×8 = 6 + 16 = 22                                │   │
│  │   c₂₁ = 3×5 + 4×7 = 15 + 28 = 43                               │   │
│  │   c₂₂ = 3×6 + 4×8 = 18 + 32 = 50                               │   │
│  │                                                                  │   │
│  │        ┌───────────┐                                            │   │
│  │   C =  │ 19    22  │                                            │   │
│  │        │ 43    50  │                                            │   │
│  │        └───────────┘                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT PERKALIAN MATRIKS:                                               │
│  • TIDAK KOMUTATIF: AB ≠ BA (umumnya)                                  │
│  • Asosiatif: (AB)C = A(BC)                                            │
│  • Distributif: A(B + C) = AB + AC                                     │
│  • AI = IA = A                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Dot Product (Perkalian Titik)

```
DOT PRODUCT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Dot product adalah perkalian dua vektor yang menghasilkan SKALAR     │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  u⃗ · v⃗ = u₁v₁ + u₂v₂ + ... + uₙvₙ = Σᵢ uᵢvᵢ                    │   │
│  │                                                                  │   │
│  │  Atau:  u⃗ · v⃗ = ‖u⃗‖ ‖v⃗‖ cos(θ)                                 │   │
│  │  dimana θ adalah sudut antara u⃗ dan v⃗                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  u⃗ = [1, 2, 3]    v⃗ = [4, 5, 6]                                       │
│  u⃗ · v⃗ = 1×4 + 2×5 + 3×6 = 4 + 10 + 18 = 32                          │
│                                                                         │
│  SUDUT ANTARA DUA VEKTOR:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                   u⃗ · v⃗                                         │   │
│  │  cos(θ) = ─────────────────                                      │   │
│  │            ‖u⃗‖ × ‖v⃗‖                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • u⃗ · v⃗ > 0: sudut lancip (θ < 90°) → arah "sama"                   │
│  • u⃗ · v⃗ = 0: tegak lurus (θ = 90°) → ORTOGONAL                      │
│  • u⃗ · v⃗ < 0: sudut tumpul (θ > 90°) → arah "berlawanan"             │
│                                                                         │
│  APLIKASI DI DATA SCIENCE:                                              │
│  • Cosine Similarity: mengukur kemiripan dokumen/vektor               │
│  • Proyeksi: komponen vektor pada arah tertentu                        │
│  • Neural Networks: weighted sum inputs                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Ruang Vektor

```
RUANG VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Ruang vektor adalah himpunan vektor yang TERTUTUP terhadap           │
│  penjumlahan vektor dan perkalian skalar                               │
│                                                                         │
│  CONTOH RUANG VEKTOR:                                                   │
│  • ℝⁿ: ruang vektor n-dimensi real                                     │
│  • ℝ²: bidang 2D (semua pasangan (x, y))                               │
│  • ℝ³: ruang 3D (semua tripel (x, y, z))                               │
│                                                                         │
│  KONSEP PENTING:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  LINEAR COMBINATION (Kombinasi Linear):                         │   │
│  │  c₁v⃗₁ + c₂v⃗₂ + ... + cₙv⃗ₙ                                      │   │
│  │                                                                  │   │
│  │  Contoh: 2[1,0] + 3[0,1] = [2,3]                                │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │                                                                  │   │
│  │  SPAN:                                                          │   │
│  │  Himpunan semua kombinasi linear dari vektor-vektor             │   │
│  │                                                                  │   │
│  │  span{[1,0], [0,1]} = ℝ² (seluruh bidang)                      │   │
│  │  span{[1,0]} = garis horizontal                                 │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │                                                                  │   │
│  │  LINEAR INDEPENDENCE (Independen Linear):                       │   │
│  │  Vektor-vektor independen jika tidak ada yang bisa              │   │
│  │  dinyatakan sebagai kombinasi linear dari yang lain            │   │
│  │                                                                  │   │
│  │  {[1,0], [0,1]} → independen                                    │   │
│  │  {[1,0], [2,0]} → dependen (kelipatan)                         │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │                                                                  │   │
│  │  BASIS:                                                         │   │
│  │  Himpunan minimal vektor independen yang span ruang            │   │
│  │                                                                  │   │
│  │  Basis standar ℝ²: {[1,0], [0,1]}                              │   │
│  │  Basis standar ℝ³: {[1,0,0], [0,1,0], [0,0,1]}                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ALJABAR LINEAR                                                      │
│     • Fondasi matematika untuk Data Science                            │
│     • Studi tentang vektor, matriks, dan transformasi                  │
│                                                                         │
│  2. HIERARKI DATA                                                       │
│     • Skalar (0D) → Vektor (1D) → Matriks (2D) → Tensor (nD)          │
│                                                                         │
│  3. OPERASI VEKTOR                                                      │
│     • Penjumlahan, perkalian skalar, pengurangan                       │
│     • Norma: L1서, L2 (Euclidean), L∞                                    │
│     • Dot product: u⃗ · v⃗ = Σ uᵢvᵢ                                     │
│                                                                         │
│  4. OPERASI MATRIKS                                                     │
│     • Penjumlahan (dimensi sama)                                       │
│     • Perkalian skalar                                                  │
│     • Transpose: Aᵀ                                                    │
│     • Perkalian matriks: AB (kolom A = baris B)                        │
│                                                                         │
│  5. MATRIKS KHUSUS                                                      │
│     • Bujur sangkar, identitas, nol, diagonal                          │
│                                                                         │
│  6. RUANG VEKTOR                                                        │
│     • Kombinasi linear, span, independen linear, basis                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

```
LATIHAN

1. Diberikan u⃗ = [2, -1, 3] dan v⃗ = [1, 4, -2]
   a. Hitung u⃗ + v⃗
   b. Hitung 3u⃗ - 2v⃗
   c. Hitung ‖u⃗‖₂ (norma Euclidean)
   d. Hitung u⃗ · v⃗
   e. Apakah u⃗ dan v⃗ ortogonal?

2. Diberikan matriks:
   A = [1 2]    B = [5 6]
       [3 4]        [7 8]
   
   a. Hitung A + B
   b. Hitung 2A
   c. Hitung Aᵀ
   d. Hitung AB
   e. Hitung BA (apakah sama dengan AB?)

3. Tentukan apakah vektor-vektor berikut independen linear:
   a. {[1,0], [0,1]}
   b. {[1,2], [2,4]}
   c. {[1,0,0], [0,1,0], [0,0,1]}
   d. {[1,1], [1,-1], [2,0]}

4. Hitung cosine similarity antara:
   u⃗ = [1, 2, 3] dan v⃗ = [4, 5, 6]

5. Normalisasi vektor v⃗ = [3, 4] menjadi unit vektor.
```

---

## 9. Referensi

1. Strang, G. (2016). *Introduction to Linear Algebra*. Wellesley-Cambridge.
2. Lay, D. C. (2016). *Linear Algebra and Its Applications*. Pearson.
3. Boyd, S. & Vandenberghe, L. (2018). *Introduction to Applied Linear Algebra*. Cambridge.

---

## 10. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Vektor dan Operasi Vektor**
- Proyeksi vektor
- Cross product (hasil kali silang)
- Sudut dan jarak
- Aplikasi vektor di data science
