# Transformasi Linear
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** transformasi linear, rotasi, refleksi, proyeksi, kernel, range

---

## 1. Pendahuluan

```
TRANSFORMASI LINEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Transformasi linear adalah fungsi T: ℝⁿ → ℝᵐ yang memenuhi:          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ADITIF:  T(u⃗ + v⃗) = T(u⃗) + T(v⃗)                           │   │
│  │                                                                  │   │
│  │  2. HOMOGEN: T(cu⃗) = cT(u⃗)  untuk semua skalar c               │   │
│  │                                                                  │   │
│  │  Atau digabung:                                                  │   │
│  │  T(au⃗ + bv⃗) = aT(u⃗) + bT(v⃗)  (SUPERPOSISI)                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONSEKUENSI:                                                           │
│  • T(0⃗) = 0⃗  (selalu memetakan origin ke origin)                      │
│  • T(-v⃗) = -T(v⃗)                                                       │
│                                                                         │
│  CONTOH TRANSFORMASI LINEAR:                                            │
│  ✓ Rotasi                    ✗ Translasi (geser)                       │
│  ✓ Refleksi                  ✗ f(x) = x + 1                            │
│  ✓ Scaling                   ✗ f(x) = x²                               │
│  ✓ Proyeksi                  ✗ f(x) = |x|                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Representasi Matriks

```
REPRESENTASI MATRIKS TRANSFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEOREMA:                                                               │
│  Setiap transformasi linear T: ℝⁿ → ℝᵐ dapat direpresentasikan        │
│  sebagai perkalian matriks:                                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     T(x⃗) = Ax⃗                                                   │   │
│  │                                                                  │   │
│  │  dimana A ∈ ℝᵐˣⁿ adalah MATRIKS TRANSFORMASI                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENCARI MATRIKS TRANSFORMASI:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kolom ke-j dari A = T(e⃗ⱼ)                                     │   │
│  │                                                                  │   │
│  │  dimana e⃗ⱼ adalah vektor basis standar ke-j                    │   │
│  │                                                                  │   │
│  │  A = [T(e⃗₁) | T(e⃗₂) | ... | T(e⃗ₙ)]                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  T: ℝ² → ℝ², T(x, y) = (2x + y, x - y)                                 │
│                                                                         │
│  T(e⃗₁) = T([1,0]) = [2×1 + 0, 1 - 0] = [2, 1]  ← kolom 1              │
│  T(e⃗₂) = T([0,1]) = [2×0 + 1, 0 - 1] = [1, -1] ← kolom 2              │
│                                                                         │
│      ┌─────────┐                                                       │
│  A = │ 2    1  │                                                       │
│      │ 1   -1  │                                                       │
│      └─────────┘                                                       │
│                                                                         │
│  VERIFIKASI:                                                            │
│  T([3,2]) = [2×3+2, 3-2] = [8, 1]                                      │
│  A[3,2]ᵀ = [2 1][3] = [8]  ✓                                          │
│            [1 -1][2]   [1]                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Transformasi Geometri 2D

### 3.1 Scaling (Penskalaan)

```
SCALING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNIFORM SCALING (skala sama di semua arah):                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌───────┐                                               │   │
│  │     A = │ c   0 │    c > 1: memperbesar                        │   │
│  │         │ 0   c │    0 < c < 1: memperkecil                    │   │
│  │         └───────┘    c < 0: membalik + skala                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NON-UNIFORM SCALING (skala berbeda tiap sumbu):                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌─────────┐                                             │   │
│  │     A = │ sx   0  │    sx = faktor skala sumbu x               │   │
│  │         │ 0   sy  │    sy = faktor skala sumbu y               │   │
│  │         └─────────┘                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  Skala 2× horizontal, 3× vertikal:                                     │
│      ┌───────┐                                                         │
│  A = │ 2   0 │                                                         │
│      │ 0   3 │                                                         │
│      └───────┘                                                         │
│                                                                         │
│  VISUALISASI:                                                           │
│       y                      y                                          │
│       │    ○                 │         ○                               │
│       │   /│                 │        /│                               │
│       │  ○─┼             →   │       ○─┼───                            │
│       └────────── x          └─────────────── x                        │
│        original               scaled                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Rotasi

```
ROTASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ROTASI θ derajat BERLAWANAN ARAH JARUM JAM dari origin:               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────────────────────┐                                 │   │
│  │     A = │ cos(θ)   -sin(θ)   │                                 │   │
│  │         │ sin(θ)    cos(θ)   │                                 │   │
│  │         └─────────────────────┘                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH ROTASI 90°:                                                     │
│  θ = 90°, cos(90°) = 0, sin(90°) = 1                                   │
│                                                                         │
│      ┌─────────┐                                                       │
│  A = │ 0   -1  │                                                       │
│      │ 1    0  │                                                       │
│      └─────────┘                                                       │
│                                                                         │
│  [1, 0]ᵀ → [0, 1]ᵀ   (sumbu x → sumbu y)                              │
│  [0, 1]ᵀ → [-1, 0]ᵀ  (sumbu y → -sumbu x)                             │
│                                                                         │
│  CONTOH ROTASI 45°:                                                     │
│  cos(45°) = sin(45°) = 1/√2 ≈ 0.707                                    │
│                                                                         │
│      ┌───────────────────┐                                             │
│  A = │ 0.707    -0.707   │                                             │
│      │ 0.707     0.707   │                                             │
│      └───────────────────┘                                             │
│                                                                         │
│  SIFAT MATRIKS ROTASI:                                                  │
│  • det(R) = 1                                                          │
│  • Rᵀ = R⁻¹ (matriks ortogonal)                                        │
│  • R₁R₂ = rotasi θ₁ + θ₂                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Refleksi

```
REFLEKSI (PENCERMINAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REFLEKSI TERHADAP SUMBU X:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌──────────┐                                            │   │
│  │     A = │  1    0  │    (x, y) → (x, -y)                       │   │
│  │         │  0   -1  │                                            │   │
│  │         └──────────┘                                            │   │
│  │                                                                  │   │
│  │     y          y                                                │   │
│  │     │  ●       │                                                │   │
│  │     │ /    →   │─────                                          │   │
│  │     └─────     │ \                                              │   │
│  │                │  ●                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REFLEKSI TERHADAP SUMBU Y:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌──────────┐                                            │   │
│  │     A = │ -1    0  │    (x, y) → (-x, y)                       │   │
│  │         │  0    1  │                                            │   │
│  │         └──────────┘                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REFLEKSI TERHADAP GARIS y = x:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌─────────┐                                             │   │
│  │     A = │  0   1  │    (x, y) → (y, x)                         │   │
│  │         │  1   0  │    (menukar koordinat)                     │   │
│  │         └─────────┘                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REFLEKSI TERHADAP ORIGIN:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌──────────┐                                            │   │
│  │     A = │ -1    0  │    (x, y) → (-x, -y)                      │   │
│  │         │  0   -1  │    (rotasi 180°)                          │   │
│  │         └──────────┘                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT MATRIKS REFLEKSI:                                                │
│  • det(R) = -1                                                          │
│  • R² = I (refleksi dua kali = kembali)                                │
│  • R = Rᵀ = R⁻¹                                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Proyeksi

```
PROYEKSI ORTOGONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROYEKSI KE SUMBU X:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌─────────┐                                             │   │
│  │     A = │  1   0  │    (x, y) → (x, 0)                         │   │
│  │         │  0   0  │                                             │   │
│  │         └─────────┘                                             │   │
│  │                                                                  │   │
│  │     y         y                                                 │   │
│  │     │  ●      │                                                 │   │
│  │     │  │  →   │                                                 │   │
│  │     └──●──    └──●───                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROYEKSI KE SUMBU Y:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌─────────┐                                             │   │
│  │     A = │  0   0  │    (x, y) → (0, y)                         │   │
│  │         │  0   1  │                                             │   │
│  │         └─────────┘                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROYEKSI KE GARIS MELALUI ORIGIN (arah u⃗):                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              u⃗u⃗ᵀ                                                │   │
│  │     P = ────────────    (untuk unit vektor u⃗)                  │   │
│  │             u⃗ᵀu⃗                                                │   │
│  │                                                                  │   │
│  │     atau jika u⃗ adalah unit vektor:                            │   │
│  │                                                                  │   │
│  │     P = u⃗u⃗ᵀ                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Proyeksi ke garis y = x (arah u⃗ = [1/√2, 1/√2]ᵀ)             │
│                                                                         │
│  P = ┌───────────────┐   ┌─────────┐                                   │
│      │ 1/2    1/2    │ = │ 0.5  0.5│                                   │
│      │ 1/2    1/2    │   │ 0.5  0.5│                                   │
│      └───────────────┘   └─────────┘                                   │
│                                                                         │
│  SIFAT MATRIKS PROYEKSI:                                                │
│  • P² = P (idempoten: proyeksi ulang = sama)                           │
│  • P = Pᵀ (simetris)                                                   │
│  • rank(P) = 1 (untuk proyeksi ke garis)                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Shear (Geser)

```
TRANSFORMASI SHEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HORIZONTAL SHEAR:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌─────────┐                                             │   │
│  │     A = │  1   k  │    (x, y) → (x + ky, y)                    │   │
│  │         │  0   1  │                                             │   │
│  │         └─────────┘                                             │   │
│  │                                                                  │   │
│  │     ┌───┐    ┌───╱   Miring ke kanan (k > 0)                  │   │
│  │     │   │ →  │  ╱                                              │   │
│  │     └───┘    └─╱                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERTICAL SHEAR:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌─────────┐                                             │   │
│  │     A = │  1   0  │    (x, y) → (x, kx + y)                    │   │
│  │         │  k   1  │                                             │   │
│  │         └─────────┘                                             │   │
│  │                                                                  │   │
│  │     ┌───┐    ╱───╮   Miring ke atas (k > 0)                   │   │
│  │     │   │ → ╱    │                                              │   │
│  │     └───┘  └─────┘                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT SHEAR:                                                           │
│  • det(A) = 1 (luas tetap)                                             │
│  • Eigenvalue: λ₁ = λ₂ = 1                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Kernel dan Range

```
KERNEL DAN RANGE TRANSFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KERNEL (NULL SPACE):                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ker(T) = N(A) = {x⃗ ∈ ℝⁿ : T(x⃗) = 0⃗}                          │   │
│  │                                                                  │   │
│  │  Himpunan semua vektor yang dipetakan ke vektor nol             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANGE (COLUMN SPACE):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  range(T) = C(A) = {T(x⃗) : x⃗ ∈ ℝⁿ}                             │   │
│  │                                                                  │   │
│  │  Himpunan semua vektor yang dapat dicapai oleh T                │   │
│  │  = span dari kolom-kolom A                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANK-NULLITY THEOREM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  dim(ker(T)) + dim(range(T)) = n                                │   │
│  │                                                                  │   │
│  │  nullity(A)  +  rank(A)      = n                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│      ┌───────────┐                                                     │
│  A = │ 1   2   3 │  (T: ℝ³ → ℝ²)                                      │
│      │ 2   4   6 │                                                     │
│      └───────────┘                                                     │
│                                                                         │
│  Baris 2 = 2 × Baris 1                                                 │
│  rank(A) = 1                                                           │
│  nullity(A) = 3 - 1 = 2                                                │
│                                                                         │
│  range(T) = span{[1, 2]ᵀ}  (garis di ℝ²)                              │
│  ker(T) = bidang di ℝ³ (2 dimensi)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Komposisi Transformasi

```
KOMPOSISI TRANSFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Jika T₁ dan T₂ adalah transformasi linear dengan matriks A dan B:    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  (T₂ ∘ T₁)(x⃗) = T₂(T₁(x⃗)) = B(Ax⃗) = (BA)x⃗                     │   │
│  │                                                                  │   │
│  │  Matriks komposisi = BA                                         │   │
│  │                                                                  │   │
│  │  PERHATIKAN: Urutan terbalik! (T₂ setelah T₁ = BA, bukan AB)   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  Rotasi 90° diikuti refleksi terhadap sumbu x                          │
│                                                                         │
│  R = ┌─────────┐   (rotasi 90°)                                        │
│      │ 0   -1  │                                                       │
│      │ 1    0  │                                                       │
│      └─────────┘                                                       │
│                                                                         │
│  F = ┌──────────┐  (refleksi sumbu x)                                  │
│      │  1    0  │                                                      │
│      │  0   -1  │                                                      │
│      └──────────┘                                                      │
│                                                                         │
│  Komposisi (refleksi SETELAH rotasi):                                  │
│  FR = ┌──────────┐ ┌─────────┐   ┌─────────┐                           │
│       │  1    0  │ │ 0   -1  │ = │ 0   -1  │                           │
│       │  0   -1  │ │ 1    0  │   │-1    0  │                           │
│       └──────────┘ └─────────┘   └─────────┘                           │
│                                                                         │
│  Komposisi (rotasi SETELAH refleksi):                                  │
│  RF = ┌─────────┐ ┌──────────┐   ┌─────────┐                           │
│       │ 0   -1  │ │  1    0  │ = │ 0    1  │  ← BERBEDA!              │
│       │ 1    0  │ │  0   -1  │   │ 1    0  │                           │
│       └─────────┘ └──────────┘   └─────────┘                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Transformasi Invers

```
TRANSFORMASI INVERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Transformasi T⁻¹ sehingga T⁻¹(T(x⃗)) = x⃗                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jika T memiliki matriks A, maka:                               │   │
│  │  T⁻¹ memiliki matriks A⁻¹                                       │   │
│  │                                                                  │   │
│  │  T⁻¹ ada jika dan hanya jika det(A) ≠ 0                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  Rotasi θ → Invers = Rotasi -θ                                         │
│                                                                         │
│  R(θ) = ┌─────────────────────┐                                        │
│         │ cos(θ)   -sin(θ)   │                                        │
│         │ sin(θ)    cos(θ)   │                                        │
│         └─────────────────────┘                                        │
│                                                                         │
│  R(θ)⁻¹ = R(-θ) = ┌─────────────────────┐                              │
│                   │ cos(θ)    sin(θ)   │   = R(θ)ᵀ                    │
│                   │-sin(θ)    cos(θ)   │                              │
│                   └─────────────────────┘                              │
│                                                                         │
│  TRANSFORMASI NON-INVERTIBLE:                                           │
│  • Proyeksi: det = 0, informasi hilang                                 │
│  • Rank < n: dimension collapse                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TRANSFORMASI LINEAR                                                 │
│     • T(au⃗ + bv⃗) = aT(u⃗) + bT(v⃗)                                     │
│     • T(x⃗) = Ax⃗                                                        │
│                                                                         │
│  2. MATRIKS TRANSFORMASI 2D                                             │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ Scaling:  [sx  0 ]   Rotasi θ: [cosθ  -sinθ]              │    │
│     │           [0   sy]             [sinθ   cosθ]              │    │
│     │                                                              │    │
│     │ Refleksi sumbu x: [1   0]   Proyeksi ke x: [1  0]         │    │
│     │                   [0  -1]                   [0  0]         │    │
│     │                                                              │    │
│     │ Shear horizontal: [1  k]                                    │    │
│     │                   [0  1]                                    │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. KERNEL & RANGE                                                      │
│     • ker(T) = {x⃗ : T(x⃗) = 0⃗}                                         │
│     • range(T) = {T(x⃗) : x⃗ ∈ domain}                                  │
│     • Rank-Nullity: nullity + rank = n                                 │
│                                                                         │
│  4. KOMPOSISI                                                           │
│     • T₂ ∘ T₁ → matriks BA (urutan terbalik!)                         │
│                                                                         │
│  5. INVERS                                                              │
│     • T⁻¹ ada jika det(A) ≠ 0                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

1. Tentukan matriks transformasi untuk:
   T(x, y) = (3x - y, 2x + 4y)

2. Gambarkan hasil transformasi persegi satuan oleh:
   A = ┌───────┐
       │ 2   0 │
       │ 0   3 │
       └───────┘

3. Temukan matriks untuk rotasi 60° berlawanan arah jarum jam.

4. Komposisikan: rotasi 90° diikuti refleksi terhadap y = x.
   Apa matriks akhirnya?

5. Diberikan proyeksi ke sumbu x:
   P = ┌───────┐
       │ 1   0 │
       │ 0   0 │
       └───────┘
   a. Cari ker(P) dan range(P)
   b. Verifikasi rank-nullity theorem

6. Apakah transformasi berikut linear? Jelaskan.
   a. T(x, y) = (x + 1, y)
   b. T(x, y) = (2x, 3y)
   c. T(x, y) = (xy, x)
```

---

## 10. Referensi

1. Strang, G. (2016). *Introduction to Linear Algebra*. Wellesley-Cambridge.
2. Lay, D. C. (2016). *Linear Algebra and Its Applications*. Pearson.
3. Anton, H. (2019). *Elementary Linear Algebra*. Wiley.

---

## 11. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Kalkulus Multivariabel**
- Fungsi banyak variabel
- Turunan parsial dan gradien
- Jacobian dan Hessian
- Aplikasi dalam optimisasi
