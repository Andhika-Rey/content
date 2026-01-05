# Sistem Persamaan Linear
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** sistem linear, eliminasi gauss, bentuk eselon, solusi, least squares

---

## 1. Pendahuluan

```
SISTEM PERSAMAAN LINEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Kumpulan persamaan linear yang harus dipenuhi SECARA BERSAMAAN        │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  2x + 3y - z = 1                                                │   │
│  │   x - y + 2z = 5                                                │   │
│  │  3x + y + z = 8                                                 │   │
│  │                                                                  │   │
│  │  3 persamaan, 3 variabel (x, y, z)                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BENTUK MATRIKS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Ax = b                                                       │   │
│  │                                                                  │   │
│  │  ┌─────────────┐ ┌───┐   ┌───┐                                  │   │
│  │  │ 2   3   -1  │ │ x │   │ 1 │                                  │   │
│  │  │ 1  -1    2  │ │ y │ = │ 5 │                                  │   │
│  │  │ 3   1    1  │ │ z │   │ 8 │                                  │   │
│  │  └─────────────┘ └───┘   └───┘                                  │   │
│  │       A           x       b                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI DI DATA SCIENCE:                                              │
│  • Regresi Linear: Xβ = y                                              │
│  • Sistem rekomendasi                                                   │
│  • Network flow                                                         │
│  • Balancing chemical equations                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis Solusi

```
JENIS SOLUSI SISTEM LINEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TCA KEMUNGKINAN SOLUSI:                                               │
│                                                                         │
│  1. SOLUSI UNIK (Tepat satu)                                           │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  x + y = 3                     y                             │    │
│     │  x - y = 1                     │    ╲                        │    │
│     │                                │     ╲●(2,1)                 │    │
│     │  Solusi: x = 2, y = 1          │      ╲                      │    │
│     │                                └───────────── x              │    │
│     │  Dua garis berpotongan di SATU TITIK                        │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. TAK HINGGA SOLUSI                                                   │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  x + y = 2                     y                             │    │
│     │  2x + 2y = 4                   │    ╲                        │    │
│     │                                │     ╲╲╲ (garis sama)       │    │
│     │  Persamaan 2 = 2 × Persamaan 1 │      ╲╲╲                   │    │
│     │  Solusi: semua (x, y)          └───────────── x              │    │
│     │  di garis x + y = 2                                          │    │
│     │  Dua garis BERIMPIT (sama)                                   │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. TIDAK ADA SOLUSI (Inconsistent)                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  x + y = 2                     y                             │    │
│     │  x + y = 5                     │    ╲  ╲                     │    │
│     │                                │     ╲  ╲ (garis paralel)   │    │
│     │  Tidak mungkin dipenuhi       │      ╲  ╲                   │    │
│     │  bersamaan                     └───────────── x              │    │
│     │  Dua garis SEJAJAR (tidak berpotongan)                      │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  KONDISI SOLUSI (untuk Ax = b, A matriks n×n):                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Solusi unik: det(A) ≠ 0, rank(A) = rank([A|b]) = n          │   │
│  │  • Tak hingga: rank(A) = rank([A|b]) < n                       │   │
│  │  • Tidak ada: rank(A) ≠ rank([A|b])                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Matriks Augmented

```
MATRIKS AUGMENTED

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Matriks yang menggabungkan koefisien A dengan vektor b                │
│                                                                         │
│  NOTASI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  [A | b]                                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  Sistem:                          Matriks Augmented:                   │
│   2x + 3y = 7                     ┌───────│───┐                        │
│   x - y = 1                       │ 2   3 │ 7 │                        │
│                                   │ 1  -1 │ 1 │                        │
│                                   └───────┴───┘                        │
│                                      A     b                           │
│                                                                         │
│  OPERASI BARIS ELEMENTER (ERO):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SWAP: Tukar dua baris                                       │   │
│  │     Rᵢ ↔ Rⱼ                                                     │   │
│  │                                                                  │   │
│  │  2. SCALE: Kali satu baris dengan skalar ≠ 0                   │   │
│  │     Rᵢ ← c × Rᵢ                                                 │   │
│  │                                                                  │   │
│  │  3. REPLACE: Tambah kelipatan baris ke baris lain              │   │
│  │     Rᵢ ← Rᵢ + c × Rⱼ                                            │   │
│  │                                                                  │   │
│  │  ERO tidak mengubah SOLUSI sistem!                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Eliminasi Gauss

```
ELIMINASI GAUSS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN:                                                                │
│  Mengubah matriks augmented menjadi BENTUK ESELON BARIS                │
│  lalu selesaikan dengan SUBSTITUSI MUNDUR                              │
│                                                                         │
│  BENTUK ESELON BARIS (REF):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Baris nol (jika ada) di bawah                               │   │
│  │  2. Pivot (leading entry ≠ 0) lebih kanan dari baris atas      │   │
│  │  3. Semua elemen di bawah pivot = 0                             │   │
│  │                                                                  │   │
│  │  Contoh REF:  ┌─────────────│───┐                               │   │
│  │               │ 2   3   1   │ 5 │  ← pivot                      │   │
│  │               │ 0  -1   4   │ 3 │      ← pivot                  │   │
│  │               │ 0   0   2   │ 1 │          ← pivot              │   │
│  │               └─────────────┴───┘                               │   │
│  │               (bentuk segitiga atas)                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LENGKAP:                                                        │
│  ─────────────────────────────────────────────────────────────────     │
│  Sistem:                                                                │
│   x + 2y + 3z = 9                                                      │
│  2x - y + z = 8                                                        │
│  3x + y - z = 3                                                        │
│                                                                         │
│  LANGKAH 1: Bentuk matriks augmented                                   │
│  ┌─────────────│───┐                                                   │
│  │ 1   2   3   │ 9 │  R₁                                              │
│  │ 2  -1   1   │ 8 │  R₂                                              │
│  │ 3   1  -1   │ 3 │  R₃                                              │
│  └─────────────┴───┘                                                   │
│                                                                         │
│  LANGKAH 2: R₂ ← R₂ - 2R₁, R₃ ← R₃ - 3R₁                              │
│  ┌─────────────│────┐                                                  │
│  │ 1   2   3   │  9 │                                                  │
│  │ 0  -5  -5   │-10 │                                                  │
│  │ 0  -5 -10   │-24 │                                                  │
│  └─────────────┴────┘                                                  │
│                                                                         │
│  LANGKAH 3: R₃ ← R₃ - R₂                                               │
│  ┌─────────────│────┐                                                  │
│  │ 1   2   3   │  9 │                                                  │
│  │ 0  -5  -5   │-10 │                                                  │
│  │ 0   0  -5   │-14 │  ← Bentuk REF                                   │
│  └─────────────┴────┘                                                  │
│                                                                         │
│  LANGKAH 4: Substitusi mundur                                          │
│  -5z = -14  →  z = 14/5 = 2.8                                          │
│  -5y - 5z = -10  →  y = (10 - 5×2.8)/5 = -0.8                         │
│  x + 2y + 3z = 9  →  x = 9 - 2(-0.8) - 3(2.8) = 2.2                   │
│                                                                         │
│  SOLUSI: x = 2.2, y = -0.8, z = 2.8                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Eliminasi Gauss-Jordan

```
ELIMINASI GAUSS-JORDAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN:                                                                │
│  Mengubah matriks augmented menjadi BENTUK ESELON BARIS TEREDUKSI     │
│  (RREF) sehingga solusi LANGSUNG terbaca                               │
│                                                                         │
│  BENTUK RREF:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Memenuhi semua syarat REF                                   │   │
│  │  2. Setiap pivot = 1                                            │   │
│  │  3. Pivot adalah satu-satunya elemen ≠ 0 di kolomnya           │   │
│  │                                                                  │   │
│  │  Contoh RREF:  ┌───────────│───┐                                │   │
│  │                │ 1   0   0 │ 2 │  ← pivot = 1                   │   │
│  │                │ 0   1   0 │ 3 │      ← pivot = 1               │   │
│  │                │ 0   0   1 │ 5 │          ← pivot = 1           │   │
│  │                └───────────┴───┘                                │   │
│  │                                                                  │   │
│  │                Solusi: x = 2, y = 3, z = 5                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ─────────────────────────────────────────────────────────────────     │
│  Lanjutan dari REF sebelumnya:                                         │
│  ┌─────────────│────┐                                                  │
│  │ 1   2   3   │  9 │                                                  │
│  │ 0  -5  -5   │-10 │                                                  │
│  │ 0   0  -5   │-14 │                                                  │
│  └─────────────┴────┘                                                  │
│                                                                         │
│  LANGKAH 1: Buat pivot = 1                                             │
│  R₂ ← R₂/(-5), R₃ ← R₃/(-5)                                           │
│  ┌─────────────│──────┐                                                │
│  │ 1   2   3   │  9   │                                                │
│  │ 0   1   1   │  2   │                                                │
│  │ 0   0   1   │ 2.8  │                                                │
│  └─────────────┴──────┘                                                │
│                                                                         │
│  LANGKAH 2: Eliminasi ke atas                                          │
│  R₂ ← R₂ - R₃, R₁ ← R₁ - 3R₃                                          │
│  ┌─────────────│──────┐                                                │
│  │ 1   2   0   │ 0.6  │                                                │
│  │ 0   1   0   │-0.8  │                                                │
│  │ 0   0   1   │ 2.8  │                                                │
│  └─────────────┴──────┘                                                │
│                                                                         │
│  LANGKAH 3: R₁ ← R₁ - 2R₂                                              │
│  ┌─────────────│──────┐                                                │
│  │ 1   0   0   │ 2.2  │                                                │
│  │ 0   1   0   │-0.8  │                                                │
│  │ 0   0   1   │ 2.8  │                                                │
│  └─────────────┴──────┘                                                │
│                                                                         │
│  SOLUSI: x = 2.2, y = -0.8, z = 2.8 (sama dengan hasil sebelumnya)    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Sistem dengan Tak Hingga Solusi

```
SISTEM DENGAN TAK HINGGA SOLUSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  x + 2y + z = 4                                                 │   │
│  │  2x + 4y + 2z = 8   (= 2 × persamaan 1)                        │   │
│  │  x + 2y + 3z = 6                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Matriks augmented:                                                     │
│  ┌─────────────│───┐                                                   │
│  │ 1   2   1   │ 4 │                                                   │
│  │ 2   4   2   │ 8 │                                                   │
│  │ 1   2   3   │ 6 │                                                   │
│  └─────────────┴───┘                                                   │
│                                                                         │
│  Eliminasi: R₂ ← R₂ - 2R₁, R₃ ← R₃ - R₁                               │
│  ┌─────────────│───┐                                                   │
│  │ 1   2   1   │ 4 │                                                   │
│  │ 0   0   0   │ 0 │  ← baris nol                                     │
│  │ 0   0   2   │ 2 │                                                   │
│  └─────────────┴───┘                                                   │
│                                                                         │
│  Tukar baris dan lanjutkan:                                            │
│  ┌─────────────│───┐                                                   │
│  │ 1   2   0   │ 3 │                                                   │
│  │ 0   0   1   │ 1 │                                                   │
│  │ 0   0   0   │ 0 │                                                   │
│  └─────────────┴───┘                                                   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • z = 1 (fixed)                                                       │
│  • x + 2y = 3                                                          │
│  • y adalah VARIABEL BEBAS (free variable)                             │
│                                                                         │
│  SOLUSI PARAMETRIK:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  y = t       (parameter bebas, t ∈ ℝ)                           │   │
│  │  x = 3 - 2t                                                     │   │
│  │  z = 1                                                          │   │
│  │                                                                  │   │
│  │  Solusi: (3-2t, t, 1) untuk semua t ∈ ℝ                        │   │
│  │                                                                  │   │
│  │  Contoh: t=0 → (3, 0, 1)                                        │   │
│  │          t=1 → (1, 1, 1)                                        │   │
│  │          t=2 → (-1, 2, 1)                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Sistem Tanpa Solusi (Inconsistent)

```
SISTEM TANPA SOLUSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  x + y + z = 1                                                  │   │
│  │  x + y + z = 2   ← Kontradiksi!                                │   │
│  │  x + 2y + 3z = 4                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Matriks augmented:                                                     │
│  ┌───────────│───┐                                                     │
│  │ 1   1   1 │ 1 │                                                     │
│  │ 1   1   1 │ 2 │                                                     │
│  │ 1   2   3 │ 4 │                                                     │
│  └───────────┴───┘                                                     │
│                                                                         │
│  Eliminasi: R₂ ← R₂ - R₁, R₃ ← R₃ - R₁                                │
│  ┌───────────│───┐                                                     │
│  │ 1   1   1 │ 1 │                                                     │
│  │ 0   0   0 │ 1 │  ← BARIS INKONSISTEN                               │
│  │ 0   1   2 │ 3 │                                                     │
│  └───────────┴───┘                                                     │
│                                                                         │
│  PENANDA INKONSISTEN:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Baris dengan bentuk: [0  0  0  ...  0 | c]  dimana c ≠ 0      │   │
│  │                                                                  │   │
│  │  Artinya: 0 = c (kontradiksi!)                                  │   │
│  │                                                                  │   │
│  │  Sistem TIDAK MEMILIKI SOLUSI                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONDISI RANK:                                                          │
│  rank(A) = 2                                                           │
│  rank([A|b]) = 3                                                       │
│  rank(A) ≠ rank([A|b]) → TIDAK ADA SOLUSI                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Least Squares (Sistem Overdetermined)

```
LEAST SQUARES SOLUTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Jika sistem Ax = b TIDAK memiliki solusi eksak (overdetermined),     │
│  kita mencari x yang MEMINIMALKAN error                                │
│                                                                         │
│  RUMUS NORMAL EQUATIONS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  AᵀAx = Aᵀb                                                     │   │
│  │                                                                  │   │
│  │  x̂ = (AᵀA)⁻¹Aᵀb   (least squares solution)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  x̂ meminimalkan ‖Ax - b‖² (sum of squared errors)                     │
│                                                                         │
│  CONTOH - REGRESI LINEAR:                                               │
│  ─────────────────────────────────────────────────────────────────     │
│  Data: (1, 2), (2, 3), (3, 5)                                          │
│  Model: y = β₀ + β₁x                                                   │
│                                                                         │
│  Sistem (overdetermined, 3 persamaan, 2 unknown):                      │
│  β₀ + 1β₁ = 2                                                          │
│  β₀ + 2β₁ = 3                                                          │
│  β₀ + 3β₁ = 5                                                          │
│                                                                         │
│  Bentuk matriks:                                                        │
│  ┌─────────┐ ┌────┐   ┌───┐                                            │
│  │ 1    1  │ │ β₀ │   │ 2 │                                            │
│  │ 1    2  │ │ β₁ │ = │ 3 │                                            │
│  │ 1    3  │ └────┘   │ 5 │                                            │
│  └─────────┘          └───┘                                            │
│      X          β        y                                              │
│                                                                         │
│  Normal equations: XᵀXβ = Xᵀy                                          │
│                                                                         │
│  XᵀX = ┌───────────┐    Xᵀy = ┌────┐                                   │
│        │ 3     6   │          │ 10 │                                   │
│        │ 6    14   │          │ 25 │                                   │
│        └───────────┘          └────┘                                   │
│                                                                         │
│  Solusi: β₀ = 0, β₁ = 1.5                                              │
│  Garis terbaik: y = 0 + 1.5x = 1.5x                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Homogeneous Systems

```
SISTEM HOMOGEN (Ax = 0)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Sistem linear dengan vektor b = 0                                     │
│                                                                         │
│  CONTOH:                                                                │
│  x + 2y - z = 0                                                        │
│  2x - y + z = 0                                                        │
│  3x + y = 0                                                            │
│                                                                         │
│  SIFAT PENTING:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SELALU memiliki solusi trivial: x = 0                       │   │
│  │                                                                  │   │
│  │  2. Jika rank(A) = n (full rank):                               │   │
│  │     Hanya solusi trivial x = 0                                  │   │
│  │                                                                  │   │
│  │  3. Jika rank(A) < n:                                           │   │
│  │     Tak hingga banyak solusi non-trivial                        │   │
│  │     Membentuk SUBSPACE (null space of A)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NULL SPACE (Kernel):                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  N(A) = {x ∈ ℝⁿ : Ax = 0}                                       │   │
│  │                                                                  │   │
│  │  Himpunan semua x yang "dimatikan" oleh A                       │   │
│  │                                                                  │   │
│  │  dim(N(A)) = n - rank(A)   (nullity)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI:                                                              │
│  • Eigenvalue problem: (A - λI)x = 0                                   │
│  • Principal Component Analysis (PCA)                                  │
│  • Dimensionality reduction                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SISTEM LINEAR Ax = b                                                │
│     • Solusi unik: det(A) ≠ 0                                          │
│     • Tak hingga solusi: rank(A) = rank([A|b]) < n                     │
│     • Tidak ada solusi: rank(A) ≠ rank([A|b])                          │
│                                                                         │
│  2. ELIMINASI GAUSS                                                     │
│     • Ubah ke bentuk REF (segitiga atas)                               │
│     • Gunakan substitusi mundur                                         │
│                                                                         │
│  3. ELIMINASI GAUSS-JORDAN                                              │
│     • Ubah ke bentuk RREF                                              │
│     • Solusi langsung terbaca                                          │
│                                                                         │
│  4. OPERASI BARIS ELEMENTER                                             │
│     • Swap, Scale, Replace                                              │
│     • Tidak mengubah solusi                                             │
│                                                                         │
│  5. LEAST SQUARES                                                       │
│     • Untuk sistem overdetermined                                       │
│     • x̂ = (AᵀA)⁻¹Aᵀb                                                   │
│                                                                         │
│  6. SISTEM HOMOGEN (Ax = 0)                                             │
│     • Selalu punya solusi trivial                                       │
│     • Null space: dim = n - rank(A)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Selesaikan dengan eliminasi Gauss:
   x + y + z = 6
   2x - y + z = 3
   x + 2y - z = 2

2. Selesaikan dengan eliminasi Gauss-Jordan:
   2x + y = 5
   4x + 3y = 11

3. Tentukan apakah sistem berikut konsisten:
   x + y = 2
   2x + 2y = 5

4. Cari solusi umum (parametrik):
   x + 2y + z = 4
   2x + 4y + 2z = 8

5. Gunakan least squares untuk mencari garis terbaik
   yang melewati titik: (1, 1), (2, 2), (3, 4), (4, 5)

6. Cari null space dari:
   A = ┌───────────┐
       │ 1   2   3 │
       │ 4   5   6 │
       │ 7   8   9 │
       └───────────┘
```

---

## 12. Referensi

1. Strang, G. (2016). *Introduction to Linear Algebra*. Wellesley-Cambridge.
2. Lay, D. C. (2016). *Linear Algebra and Its Applications*. Pearson.
3. Boyd, S. (2018). *Introduction to Applied Linear Algebra*. Cambridge.

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Eigenvalue dan Eigenvector**
- Definisi eigenvalue dan eigenvector
- Karakteristik polynomial
- Diagonalisasi matriks
- Aplikasi di PCA dan machine learning
