# Sistem Bilangan
**Persona:** Dr. Ir. Slamet Widodo, M.T.
**Mata Kuliah:** Matematika Dasar 1
**Kode:** 01195
**SKS:** 3
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** bilangan, real, rasional, irasional, integer, natural, operasi, sifat bilangan

---

## 1. Pendahuluan

```
SISTEM BILANGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MATEMATIKA adalah bahasa universal yang menjadi fondasi SAINS dan     │
│  TEKNOLOGI. Sistem bilangan adalah dasar dari semua matematika.        │
│                                                                         │
│  HIERARKI SISTEM BILANGAN:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │                 ℂ (Bilangan Kompleks)                   │    │   │
│  │  │    ┌───────────────────────────────────────────────┐    │    │   │
│  │  │    │              ℝ (Bilangan Real)                │    │    │   │
│  │  │    │    ┌─────────────────────────────────────┐    │    │    │   │
│  │  │    │    │         ℚ (Bilangan Rasional)       │    │    │    │   │
│  │  │    │    │    ┌───────────────────────────┐    │    │    │    │   │
│  │  │    │    │    │    ℤ (Bilangan Bulat)     │    │    │    │    │   │
│  │  │    │    │    │   ┌───────────────────┐   │    │    │    │    │   │
│  │  │    │    │    │   │  ℕ (Bil. Asli)    │   │    │    │    │    │   │
│  │  │    │    │    │   └───────────────────┘   │    │    │    │    │   │
│  │  │    │    │    └───────────────────────────┘    │    │    │    │   │
│  │  │    │    └─────────────────────────────────────┘    │    │    │   │
│  │  │    └───────────────────────────────────────────────┘    │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami berbagai jenis sistem bilangan                      │   │
│  │ • Menguasai sifat-sifat operasi bilangan                       │   │
│  │ • Memahami konsep nilai mutlak                                 │   │
│  │ • Menerapkan pertidaksamaan                                    │   │
│  │ • Mengenal sistem bilangan dalam komputer                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Bilangan Asli (ℕ)

```
BILANGAN ASLI (NATURAL NUMBERS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Bilangan asli adalah bilangan bulat positif yang digunakan untuk     │
│  MENGHITUNG.                                                           │
│                                                                         │
│  NOTASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ℕ = {1, 2, 3, 4, 5, 6, 7, 8, ...}                              │   │
│  │                                                                  │   │
│  │  Atau dengan 0:                                                 │   │
│  │  ℕ₀ = {0, 1, 2, 3, 4, 5, ...}                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT-SIFAT:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. TERTUTUP terhadap penjumlahan                               │   │
│  │     a + b ∈ ℕ, untuk semua a, b ∈ ℕ                            │   │
│  │     Contoh: 3 + 5 = 8 ∈ ℕ                                      │   │
│  │                                                                  │   │
│  │  2. TERTUTUP terhadap perkalian                                 │   │
│  │     a × b ∈ ℕ, untuk semua a, b ∈ ℕ                            │   │
│  │     Contoh: 4 × 6 = 24 ∈ ℕ                                     │   │
│  │                                                                  │   │
│  │  3. TIDAK TERTUTUP terhadap pengurangan                         │   │
│  │     a - b tidak selalu ∈ ℕ                                     │   │
│  │     Contoh: 3 - 5 = -2 ∉ ℕ                                     │   │
│  │                                                                  │   │
│  │  4. TIDAK TERTUTUP terhadap pembagian                           │   │
│  │     a ÷ b tidak selalu ∈ ℕ                                     │   │
│  │     Contoh: 5 ÷ 2 = 2.5 ∉ ℕ                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRINSIP INDUKSI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Setiap bilangan asli memiliki "penerus" (successor)            │   │
│  │  n → n + 1                                                      │   │
│  │  1 → 2 → 3 → 4 → 5 → ...                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Bilangan Bulat (ℤ)

```
BILANGAN BULAT (INTEGERS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Bilangan bulat mencakup bilangan asli, nol, dan bilangan negatif.    │
│                                                                         │
│  NOTASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ℤ = {..., -3, -2, -1, 0, 1, 2, 3, ...}                         │   │
│  │                                                                  │   │
│  │  Pembagian:                                                     │   │
│  │  • ℤ⁺ = {1, 2, 3, ...}     (Bilangan bulat positif)            │   │
│  │  • ℤ⁻ = {..., -3, -2, -1}  (Bilangan bulat negatif)            │   │
│  │  • {0}                     (Nol)                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI (Garis Bilangan):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ←───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───→                  │   │
│  │     -5  -4  -3  -2  -1   0   1   2   3   4   5                  │   │
│  │      ←───── negatif ─────┼───── positif ─────→                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT-SIFAT OPERASI:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  TERTUTUP: penjumlahan, pengurangan, perkalian                  │   │
│  │  TIDAK TERTUTUP: pembagian (5 ÷ 2 = 2.5 ∉ ℤ)                   │   │
│  │                                                                  │   │
│  │  ELEMEN IDENTITAS:                                              │   │
│  │  • Penjumlahan: 0 (a + 0 = a)                                  │   │
│  │  • Perkalian: 1 (a × 1 = a)                                    │   │
│  │                                                                  │   │
│  │  INVERS:                                                        │   │
│  │  • Invers penjumlahan: -a (a + (-a) = 0)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATURAN TANDA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  (+) × (+) = (+)      5 × 3 = 15                               │   │
│  │  (+) × (-) = (-)      5 × (-3) = -15                           │   │
│  │  (-) × (+) = (-)      (-5) × 3 = -15                           │   │
│  │  (-) × (-) = (+)      (-5) × (-3) = 15                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Bilangan Rasional (ℚ)

```
BILANGAN RASIONAL (RATIONAL NUMBERS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Bilangan rasional adalah bilangan yang dapat dinyatakan sebagai       │
│  PECAHAN p/q dimana p, q ∈ ℤ dan q ≠ 0.                               │
│                                                                         │
│  NOTASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │            p                                                    │   │
│  │  ℚ = { ─── | p, q ∈ ℤ, q ≠ 0 }                                 │   │
│  │            q                                                    │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  1/2, 3/4, -5/7, 2/1 = 2, 0/5 = 0                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BENTUK DESIMAL:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Bilangan rasional menghasilkan desimal:                        │   │
│  │                                                                  │   │
│  │  1. TEPAT (terminating)                                         │   │
│  │     1/2 = 0.5                                                   │   │
│  │     3/4 = 0.75                                                  │   │
│  │     1/8 = 0.125                                                 │   │
│  │                                                                  │   │
│  │  2. BERULANG (repeating)                                        │   │
│  │     1/3 = 0.333... = 0.3̄                                        │   │
│  │     2/7 = 0.285714285714... = 0.2̄8̄5̄7̄1̄4̄                         │   │
│  │     1/6 = 0.1666... = 0.16̄                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI PECAHAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PENJUMLAHAN:                                                   │   │
│  │    a     c     ad + bc                                          │   │
│  │   ─── + ─── = ─────────                                         │   │
│  │    b     d       bd                                             │   │
│  │                                                                  │   │
│  │  Contoh: 1/2 + 1/3 = (1×3 + 1×2)/(2×3) = 5/6                   │   │
│  │                                                                  │   │
│  │  PERKALIAN:                                                     │   │
│  │    a     c     a × c                                            │   │
│  │   ─── × ─── = ─────────                                         │   │
│  │    b     d     b × d                                            │   │
│  │                                                                  │   │
│  │  Contoh: 2/3 × 4/5 = 8/15                                      │   │
│  │                                                                  │   │
│  │  PEMBAGIAN:                                                     │   │
│  │    a     c     a     d     a × d                                │   │
│  │   ─── ÷ ─── = ─── × ─── = ─────────                             │   │
│  │    b     d     b     c     b × c                                │   │
│  │                                                                  │   │
│  │  Contoh: 2/3 ÷ 4/5 = 2/3 × 5/4 = 10/12 = 5/6                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Bilangan Irasional

```
BILANGAN IRASIONAL (IRRATIONAL NUMBERS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Bilangan irasional adalah bilangan real yang TIDAK DAPAT dinyatakan  │
│  sebagai pecahan p/q. Desimalnya TIDAK BERULANG dan TIDAK BERAKHIR.   │
│                                                                         │
│  CONTOH TERKENAL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  π (pi) = 3.14159265358979...                                   │   │
│  │  Rasio keliling terhadap diameter lingkaran                     │   │
│  │                                                                  │   │
│  │  e (euler) = 2.71828182845904...                                │   │
│  │  Basis logaritma natural                                        │   │
│  │                                                                  │   │
│  │  √2 = 1.41421356237309...                                       │   │
│  │  Diagonal persegi dengan sisi 1                                 │   │
│  │                                                                  │   │
│  │  √3 = 1.73205080756887...                                       │   │
│  │                                                                  │   │
│  │  φ (phi, golden ratio) = 1.61803398874989...                    │   │
│  │  φ = (1 + √5) / 2                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PEMBUKTIAN √2 IRASIONAL:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pembuktian dengan kontradiksi:                                 │   │
│  │                                                                  │   │
│  │  Asumsikan √2 = p/q (dalam bentuk sederhana, FPB(p,q) = 1)     │   │
│  │  Maka: 2 = p²/q²                                                │   │
│  │        2q² = p²                                                 │   │
│  │                                                                  │   │
│  │  → p² genap → p genap → p = 2k untuk suatu k                   │   │
│  │  → 2q² = 4k² → q² = 2k² → q genap                              │   │
│  │                                                                  │   │
│  │  Kontradiksi! p dan q keduanya genap, tidak sederhana.         │   │
│  │  Maka √2 irasional. ∎                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AKAR KUADRAT:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  √n rasional jika dan hanya jika n = kuadrat sempurna          │   │
│  │                                                                  │   │
│  │  Kuadrat sempurna: 1, 4, 9, 16, 25, 36, 49, 64, 81, 100, ...   │   │
│  │  √1 = 1, √4 = 2, √9 = 3, √16 = 4, ...                          │   │
│  │                                                                  │   │
│  │  √2, √3, √5, √6, √7, √8, ... → irasional                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Bilangan Real (ℝ)

```
BILANGAN REAL (REAL NUMBERS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Bilangan real adalah GABUNGAN bilangan rasional dan irasional.       │
│  Setiap titik pada garis bilangan mewakili satu bilangan real.        │
│                                                                         │
│  NOTASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ℝ = ℚ ∪ (ℝ - ℚ)                                                │   │
│  │      (rasional) (irasional)                                     │   │
│  │                                                                  │   │
│  │  ℝ mencakup semua: -∞ ← ... → +∞                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GARIS BILANGAN:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ←─────────────────────────────────────────────────────────────→│   │
│  │      │         │    │  │   │    │         │                     │   │
│  │     -2       -√2   -1  0   1   √2         π                     │   │
│  │                                                                  │   │
│  │  Setiap titik pada garis = bilangan real                       │   │
│  │  Bilangan real bersifat KONTINU (tidak ada "lubang")           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT-SIFAT BILANGAN REAL:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. TERTUTUP: +, -, ×, ÷ (kecuali ÷ 0)                         │   │
│  │                                                                  │   │
│  │  2. KOMUTATIF:                                                  │   │
│  │     a + b = b + a                                               │   │
│  │     a × b = b × a                                               │   │
│  │                                                                  │   │
│  │  3. ASOSIATIF:                                                  │   │
│  │     (a + b) + c = a + (b + c)                                   │   │
│  │     (a × b) × c = a × (b × c)                                   │   │
│  │                                                                  │   │
│  │  4. DISTRIBUTIF:                                                │   │
│  │     a × (b + c) = a×b + a×c                                    │   │
│  │                                                                  │   │
│  │  5. IDENTITAS:                                                  │   │
│  │     a + 0 = a                                                   │   │
│  │     a × 1 = a                                                   │   │
│  │                                                                  │   │
│  │  6. INVERS:                                                     │   │
│  │     a + (-a) = 0                                                │   │
│  │     a × (1/a) = 1, untuk a ≠ 0                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Nilai Mutlak

```
NILAI MUTLAK (ABSOLUTE VALUE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Nilai mutlak |x| adalah JARAK bilangan x dari titik nol.             │
│                                                                         │
│                    ⎧  x,  jika x ≥ 0                                   │
│  |x| = ⎨                                                               │
│                    ⎩ -x,  jika x < 0                                   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  |5| = 5                                                        │   │
│  │  |-5| = 5                                                       │   │
│  │  |0| = 0                                                        │   │
│  │  |3 - 7| = |-4| = 4                                             │   │
│  │  |√2 - 2| = |1.414... - 2| = |-0.585...| = 0.585...            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT-SIFAT:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. |x| ≥ 0 untuk semua x                                      │   │
│  │  2. |x| = 0 jika dan hanya jika x = 0                          │   │
│  │  3. |-x| = |x|                                                  │   │
│  │  4. |x × y| = |x| × |y|                                        │   │
│  │  5. |x/y| = |x|/|y|, y ≠ 0                                     │   │
│  │  6. |x + y| ≤ |x| + |y|  (Ketaksamaan Segitiga)               │   │
│  │  7. ||x| - |y|| ≤ |x - y|                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERSAMAAN NILAI MUTLAK:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  |x| = a (a > 0) → x = a atau x = -a                           │   │
│  │                                                                  │   │
│  │  Contoh: |x - 3| = 5                                            │   │
│  │  → x - 3 = 5 atau x - 3 = -5                                   │   │
│  │  → x = 8 atau x = -2                                           │   │
│  │                                                                  │   │
│  │  |2x + 1| = 7                                                   │   │
│  │  → 2x + 1 = 7 atau 2x + 1 = -7                                 │   │
│  │  → x = 3 atau x = -4                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERTIDAKSAMAAN NILAI MUTLAK:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  |x| < a → -a < x < a                                          │   │
│  │  |x| > a → x < -a atau x > a                                   │   │
│  │                                                                  │   │
│  │  Contoh: |x - 2| < 3                                            │   │
│  │  → -3 < x - 2 < 3                                               │   │
│  │  → -1 < x < 5                                                   │   │
│  │                                                                  │   │
│  │  |2x + 1| ≥ 5                                                   │   │
│  │  → 2x + 1 ≤ -5 atau 2x + 1 ≥ 5                                 │   │
│  │  → x ≤ -3 atau x ≥ 2                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Pertidaksamaan Linear

```
PERTIDAKSAMAAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SIMBOL:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <   : kurang dari                                              │   │
│  │  >   : lebih dari                                               │   │
│  │  ≤   : kurang dari atau sama dengan                            │   │
│  │  ≥   : lebih dari atau sama dengan                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT PERTIDAKSAMAAN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Jika a < b dan c ∈ ℝ, maka a + c < b + c                   │   │
│  │                                                                  │   │
│  │  2. Jika a < b dan c > 0, maka ac < bc                         │   │
│  │     (kali positif, arah tetap)                                  │   │
│  │                                                                  │   │
│  │  3. Jika a < b dan c < 0, maka ac > bc                         │   │
│  │     (kali negatif, arah BERUBAH)                               │   │
│  │                                                                  │   │
│  │  4. Jika a < b dan b < c, maka a < c (transitif)               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Selesaikan: 2x - 3 < 7                                         │   │
│  │                                                                  │   │
│  │  2x - 3 < 7                                                     │   │
│  │  2x < 10         (tambah 3 kedua sisi)                          │   │
│  │  x < 5           (bagi 2, positif, arah tetap)                  │   │
│  │                                                                  │   │
│  │  Solusi: x ∈ (-∞, 5)                                           │   │
│  │                                                                  │   │
│  │  ←────────────────○                                             │   │
│  │                   5                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH DENGAN KC NEGATIF:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Selesaikan: -3x + 6 ≥ 12                                       │   │
│  │                                                                  │   │
│  │  -3x + 6 ≥ 12                                                   │   │
│  │  -3x ≥ 6         (kurangi 6)                                    │   │
│  │  x ≤ -2          (bagi -3, BALIK arah!)                        │   │
│  │                                                                  │   │
│  │  Solusi: x ∈ (-∞, -2]                                          │   │
│  │                                                                  │   │
│  │  ←────────────────●                                             │   │
│  │                  -2                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI INTERVAL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  (a, b) = {x | a < x < b}         ○─────○  (terbuka)           │   │
│  │  [a, b] = {x | a ≤ x ≤ b}         ●─────●  (tertutup)          │   │
│  │  (a, b] = {x | a < x ≤ b}         ○─────●  (setengah terbuka)  │   │
│  │  [a, b) = {x | a ≤ x < b}         ●─────○  (setengah terbuka)  │   │
│  │  (a, ∞) = {x | x > a}             ○─────→                       │   │
│  │  [a, ∞) = {x | x ≥ a}             ●─────→                       │   │
│  │  (-∞, b) = {x | x < b}            ←─────○                       │   │
│  │  (-∞, b] = {x | x ≤ b}            ←─────●                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Sistem Bilangan Komputer

```
SISTEM BILANGAN DALAM KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Komputer menggunakan sistem bilangan BINER (basis 2).                 │
│                                                                         │
│  SISTEM BILANGAN:                                                      │
│  ┌─────────────────┬──────────┬─────────────────────────────────────┐  │
│  │     Sistem      │  Basis   │  Digit                              │  │
│  ├─────────────────┼──────────┼─────────────────────────────────────┤  │
│  │ Desimal         │    10    │  0, 1, 2, 3, 4, 5, 6, 7, 8, 9      │  │
│  │ Biner           │    2     │  0, 1                               │  │
│  │ Oktal           │    8     │  0, 1, 2, 3, 4, 5, 6, 7            │  │
│  │ Heksadesimal    │    16    │  0-9, A, B, C, D, E, F             │  │
│  └─────────────────┴──────────┴─────────────────────────────────────┘  │
│                                                                         │
│  KONVERSI DESIMAL → BINER:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Contoh: 25₁₀ = ?₂                                              │   │
│  │                                                                  │   │
│  │  25 ÷ 2 = 12 sisa 1  ↑                                         │   │
│  │  12 ÷ 2 = 6 sisa 0   │                                         │   │
│  │  6 ÷ 2 = 3 sisa 0    │  Baca dari bawah                        │   │
│  │  3 ÷ 2 = 1 sisa 1    │                                         │   │
│  │  1 ÷ 2 = 0 sisa 1    │                                         │   │
│  │                                                                  │   │
│  │  25₁₀ = 11001₂                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONVERSI BINER → DESIMAL:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Contoh: 11001₂ = ?₁₀                                           │   │
│  │                                                                  │   │
│  │  1   1   0   0   1                                              │   │
│  │  ×   ×   ×   ×   ×                                              │   │
│  │  2⁴  2³  2²  2¹  2⁰                                             │   │
│  │  16  8   4   2   1                                              │   │
│  │                                                                  │   │
│  │  = 1×16 + 1×8 + 0×4 + 0×2 + 1×1                                │   │
│  │  = 16 + 8 + 0 + 0 + 1                                           │   │
│  │  = 25₁₀                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HEKSADESIMAL:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Desimal : 0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15     │   │
│  │  Hex     : 0  1  2  3  4  5  6  7  8  9  A  B  C  D  E  F      │   │
│  │                                                                  │   │
│  │  Contoh: FF₁₆ = 15×16 + 15×1 = 255₁₀                           │   │
│  │          1A₁₆ = 1×16 + 10×1 = 26₁₀                              │   │
│  │                                                                  │   │
│  │  Penggunaan: warna (RGB), alamat memory                         │   │
│  │  #FF0000 = merah, #00FF00 = hijau, #0000FF = biru              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HIERARKI BILANGAN:                                                    │
│  ℕ ⊂ ℤ ⊂ ℚ ⊂ ℝ ⊂ ℂ                                                   │
│                                                                         │
│  • ℕ (Asli): {1, 2, 3, ...}                                           │
│  • ℤ (Bulat): {..., -2, -1, 0, 1, 2, ...}                             │
│  • ℚ (Rasional): pecahan p/q, desimal tepat/berulang                  │
│  • Irasional: desimal tak berulang (π, √2, e)                         │
│  • ℝ (Real): ℚ ∪ Irasional                                            │
│                                                                         │
│  SIFAT OPERASI:                                                        │
│  • Komutatif, Asosiatif, Distributif                                  │
│  • Elemen identitas: 0 (penjumlahan), 1 (perkalian)                   │
│                                                                         │
│  NILAI MUTLAK:                                                         │
│  • |x| = jarak ke 0                                                   │
│  • |x| = a → x = ±a                                                   │
│  • |x| < a → -a < x < a                                               │
│                                                                         │
│  PERTIDAKSAMAAN:                                                       │
│  • Kali/bagi negatif: BALIK arah                                      │
│  • Notasi interval: (a,b), [a,b], [a,b), (a,b]                        │
│                                                                         │
│  SISTEM KOMPUTER:                                                      │
│  • Biner (basis 2), Oktal (8), Heksadesimal (16)                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Identifikasi
Tentukan jenis bilangan (ℕ, ℤ, ℚ, Irasional, ℝ):
a) -7
b) 3/4
c) √16
d) √5
e) 0
f) π/2

### Latihan 2: Nilai Mutlak
Selesaikan:
a) |2x - 5| = 11
b) |3x + 2| < 8
c) |x - 4| ≥ 3

### Latihan 3: Konversi
a) Ubah 42₁₀ ke biner
b) Ubah 110101₂ ke desimal
c) Ubah 2F₁₆ ke desimal

---

## 12. Referensi

1. Stewart, James. "Calculus: Early Transcendentals."
2. Purcell, Edwin J. "Kalkulus dan Geometri Analitis."
3. Bartle, Robert G. "Introduction to Real Analysis."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Teori Himpunan**
- Definisi dan notasi himpunan
- Operasi himpunan (gabungan, irisan, komplemen)
- Diagram Venn
- Himpunan kuasa
