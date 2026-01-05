# Dualitas dan Analisis Sensitivitas
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** duality, dual, primal, shadow price, sensitivity analysis, reduced cost

---

## 1. Pendahuluan

```
DUALITAS DAN ANALISIS SENSITIVITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP DUALITAS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Setiap masalah LP (PRIMAL) memiliki masalah LP pasangan      │   │
│  │   yang disebut DUAL"                                            │   │
│  │                                                                  │   │
│  │  Jika PRIMAL adalah maximization, maka DUAL adalah minimization│   │
│  │  (dan sebaliknya)                                               │   │
│  │                                                                  │   │
│  │  Primal dan Dual memiliki hubungan matematis yang kuat!        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA PENTING?                                                       │
│  • Memberikan insight ekonomis (shadow prices)                        │
│  • Solusi dual = informasi nilai marginal resources                   │
│  • Kadang dual lebih mudah diselesaikan dari primal                   │
│  • Basis untuk sensitivity analysis                                   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami hubungan primal-dual                                      │
│  • Mampu membentuk masalah dual dari primal                           │
│  • Memahami shadow price dan reduced cost                             │
│  • Mampu melakukan analisis sensitivitas                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konstruksi Dual dari Primal

```
KONSTRUKSI MASALAH DUAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN KONVERSI PRIMAL → DUAL:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           PRIMAL (P)              │       DUAL (D)              │   │
│  │  ─────────────────────────────────┼─────────────────────────────│   │
│  │  Objective: MAXIMIZE              │  Objective: MINIMIZE        │   │
│  │  n variabel (xⱼ)                  │  m variabel (yᵢ)            │   │
│  │  m kendala                        │  n kendala                  │   │
│  │  Koefisien Z: cⱼ                  │  RHS kendala: cⱼ           │   │
│  │  RHS kendala: bᵢ                  │  Koefisien Z: bᵢ           │   │
│  │  ─────────────────────────────────┼─────────────────────────────│   │
│  │  Kendala i: ≤                     │  Variabel yᵢ: ≥ 0          │   │
│  │  Kendala i: ≥                     │  Variabel yᵢ: ≤ 0          │   │
│  │  Kendala i: =                     │  Variabel yᵢ: bebas        │   │
│  │  ─────────────────────────────────┼─────────────────────────────│   │
│  │  Variabel xⱼ: ≥ 0                 │  Kendala j: ≥               │   │
│  │  Variabel xⱼ: ≤ 0                 │  Kendala j: ≤               │   │
│  │  Variabel xⱼ: bebas               │  Kendala j: =               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOEFISIEN MATRIX:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Primal: A × x ≤ b                                              │   │
│  │  Dual:   Aᵀ × y ≥ c   (A transpose)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Contoh Konstruksi Dual

```
CONTOH: PRIMAL KE DUAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRIMAL (P):                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Max Z = 3x₁ + 5x₂                                               │   │
│  │  s.t.                                                           │   │
│  │      x₁ + 2x₂ ≤ 8        (Kendala 1, variabel dual: y₁)        │   │
│  │      3x₁ + 2x₂ ≤ 12      (Kendala 2, variabel dual: y₂)        │   │
│  │      x₁, x₂ ≥ 0                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IDENTIFIKASI:                                                          │
│  • n = 2 variabel, m = 2 kendala                                      │
│  • c = [3, 5], b = [8, 12]                                            │
│  • A = | 1  2 |                                                        │
│        | 3  2 |                                                        │
│                                                                         │
│  DUAL (D):                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Min W = 8y₁ + 12y₂                                              │   │
│  │  s.t.                                                           │   │
│  │      y₁ + 3y₂ ≥ 3        (dari kolom 1 primal, RHS = c₁)       │   │
│  │      2y₁ + 2y₂ ≥ 5       (dari kolom 2 primal, RHS = c₂)       │   │
│  │      y₁, y₂ ≥ 0                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI TRANSPOSE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PRIMAL                           DUAL                          │   │
│  │  ┌───────────┐                   ┌───────────┐                 │   │
│  │  │ 1   2 │ 8 │                   │ 1   3 │ 3 │                 │   │
│  │  │ 3   2 │12 │     ───►          │ 2   2 │ 5 │                 │   │
│  │  │───────────│                   │───────────│                 │   │
│  │  │ 3   5 │   │                   │ 8  12 │   │                 │   │
│  │  └───────────┘                   └───────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Teorema Dualitas

```
TEOREMA DUALITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WEAK DUALITY THEOREM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk setiap solusi feasible x (primal) dan y (dual):         │   │
│  │                                                                  │   │
│  │              Z(x) ≤ W(y)                                        │   │
│  │                                                                  │   │
│  │  Nilai objective primal feasible ≤ nilai objective dual feasible│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRONG DUALITY THEOREM:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jika primal memiliki solusi optimal x*, maka dual juga        │   │
│  │  memiliki solusi optimal y*, dan:                              │   │
│  │                                                                  │   │
│  │              Z* = W*                                            │   │
│  │                                                                  │   │
│  │  Nilai optimal primal = nilai optimal dual                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPLEMENTARY SLACKNESS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Pada solusi optimal:                                           │   │
│  │                                                                  │   │
│  │  • Jika kendala primal TIDAK binding (slack > 0)               │   │
│  │    → variabel dual terkait = 0                                 │   │
│  │                                                                  │   │
│  │  • Jika variabel dual > 0                                      │   │
│  │    → kendala primal terkait harus binding                      │   │
│  │                                                                  │   │
│  │  Secara matematis:                                              │   │
│  │  yᵢ × (bᵢ - Σaᵢⱼxⱼ) = 0   untuk semua i                        │   │
│  │  xⱼ × (Σaᵢⱼyᵢ - cⱼ) = 0   untuk semua j                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN PRIMAL-DUAL:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Primal           │  Dual                                     │    │
│  │  ─────────────────┼───────────────────────────────────────────│    │
│  │  Optimal          │  Optimal (Z* = W*)                        │    │
│  │  Unbounded        │  Infeasible                               │    │
│  │  Infeasible       │  Unbounded atau Infeasible                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Shadow Price (Harga Bayangan)

```
SHADOW PRICE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Shadow price adalah PERUBAHAN nilai optimal Z* jika          │   │
│  │   RHS kendala (bᵢ) bertambah SATU UNIT"                         │   │
│  │                                                                  │   │
│  │  Shadow price = Nilai optimal variabel dual (y*)               │   │
│  │                                                                  │   │
│  │  Juga disebut: Dual price, Marginal value                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI EKONOMIS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jika kendala = kapasitas sumber daya:                         │   │
│  │                                                                  │   │
│  │  Shadow price = NILAI MARGINAL sumber daya tersebut            │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Kendala jam mesin: shadow price = Rp 2.000/jam              │   │
│  │  • Artinya: setiap tambahan 1 jam mesin akan menaikkan         │   │
│  │    profit sebesar Rp 2.000                                     │   │
│  │                                                                  │   │
│  │  KEGUNAAN:                                                      │   │
│  │  • Menentukan apakah worth menambah kapasitas                  │   │
│  │  • Pricing resources internal                                  │   │
│  │  • Negotiasi dengan supplier                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN PENTING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Shadow price hanya berlaku dalam RANGE tertentu             │   │
│  │    (allowable increase/decrease)                                │   │
│  │                                                                  │   │
│  │  • Kendala non-binding memiliki shadow price = 0               │   │
│  │    (menambah resource yang tidak terpakai tidak berguna)       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Reduced Cost

```
REDUCED COST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Reduced cost variabel xⱼ adalah seberapa banyak koefisien   │   │
│  │   cⱼ harus DITINGKATKAN agar variabel tersebut menjadi        │   │
│  │   positif (masuk ke basis)"                                     │   │
│  │                                                                  │   │
│  │  Reduced cost = Koefisien di Row Z pada tabel optimal          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk variabel BASIC:                                          │   │
│  │      Reduced cost = 0 (sudah dalam solusi)                     │   │
│  │                                                                  │   │
│  │  Untuk variabel NON-BASIC:                                      │   │
│  │      Reduced cost > 0: variabel tidak perlu masuk basis        │   │
│  │                       (koefisien profit-nya kurang)            │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Reduced cost x₃ = 5                                         │   │
│  │  • Artinya: profit per unit x₃ harus naik 5 unit               │   │
│  │    agar x₃ layak diproduksi                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN DENGAN DUAL:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Reduced cost xⱼ = Σaᵢⱼyᵢ - cⱼ                                  │   │
│  │                                                                  │   │
│  │  = (penggunaan resource × shadow price) - profit per unit      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Analisis Sensitivitas

```
ANALISIS SENSITIVITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menganalisis seberapa SENSITIF solusi optimal terhadap       │   │
│  │   perubahan PARAMETER model LP"                                 │   │
│  │                                                                  │   │
│  │  Menjawab pertanyaan "What If?":                                │   │
│  │  • Bagaimana jika profit produk A naik?                        │   │
│  │  • Bagaimana jika kapasitas mesin bertambah?                   │   │
│  │  • Apakah solusi masih optimal?                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS PERUBAHAN:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PERUBAHAN KOEFISIEN FUNGSI TUJUAN (cⱼ)                     │   │
│  │     • Apakah basis optimal berubah?                            │   │
│  │     • Range allowable increase/decrease                        │   │
│  │                                                                  │   │
│  │  2. PERUBAHAN RHS KENDALA (bᵢ)                                 │   │
│  │     • Bagaimana Z* berubah?                                    │   │
│  │     • Menggunakan shadow price                                 │   │
│  │                                                                  │   │
│  │  3. MENAMBAH VARIABEL BARU                                      │   │
│  │     • Apakah variabel baru layak diproduksi?                   │   │
│  │                                                                  │   │
│  │  4. MENAMBAH KENDALA BARU                                       │   │
│  │     • Apakah solusi masih feasible?                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Sensitivity Range

```
RANGE SENSITIVITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RANGE UNTUK KOEFISIEN cⱼ:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ALLOWABLE INCREASE: Seberapa cⱼ bisa naik tanpa mengubah     │   │
│  │                      basis optimal                              │   │
│  │                                                                  │   │
│  │  ALLOWABLE DECREASE: Seberapa cⱼ bisa turun tanpa mengubah    │   │
│  │                      basis optimal                              │   │
│  │                                                                  │   │
│  │  Dalam range ini:                                               │   │
│  │  • Basis optimal TIDAK berubah                                 │   │
│  │  • Nilai optimal variabel TIDAK berubah                        │   │
│  │  • Nilai Z* BERUBAH sesuai dengan perubahan cⱼ                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANGE UNTUK RHS bᵢ:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ALLOWABLE INCREASE: Seberapa bᵢ bisa naik                     │   │
│  │  ALLOWABLE DECREASE: Seberapa bᵢ bisa turun                    │   │
│  │                                                                  │   │
│  │  Dalam range ini:                                               │   │
│  │  • Basis optimal TIDAK berubah                                 │   │
│  │  • Shadow price TETAP berlaku                                  │   │
│  │  • ΔZ* = shadow price × Δbᵢ                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH OUTPUT SOLVER:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Variable │ Value │ Reduced Cost│ Allow.Inc │ Allow.Dec      │    │
│  │  ─────────┼───────┼─────────────┼───────────┼───────────────│    │
│  │    x₁     │   2   │      0      │    3      │    0.5        │    │
│  │    x₂     │   3   │      0      │    1      │    2          │    │
│  │  ─────────┼───────┼─────────────┼───────────┼───────────────│    │
│  │Constraint │  RHS  │ Shadow Price│ Allow.Inc │ Allow.Dec     │    │
│  │  ─────────┼───────┼─────────────┼───────────┼───────────────│    │
│  │   C1      │   8   │    2.25     │    4      │    2          │    │
│  │   C2      │  12   │    0.25     │    6      │    4          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Contoh Analisis Sensitivitas

```
CONTOH ANALISIS SENSITIVITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOLUSI OPTIMAL:                                                        │
│  x₁ = 2, x₂ = 3, Z* = 21                                               │
│  Shadow prices: y₁ = 2.25, y₂ = 0.25                                   │
│                                                                         │
│  PERTANYAAN 1: Jika kapasitas kendala 1 naik dari 8 ke 10?             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Δb₁ = 10 - 8 = 2                                               │   │
│  │  Cek: 2 ≤ Allowable Increase (misal 4) ✓                       │   │
│  │                                                                  │   │
│  │  ΔZ* = shadow price × Δb₁                                      │   │
│  │      = 2.25 × 2 = 4.5                                          │   │
│  │                                                                  │   │
│  │  Z* baru = 21 + 4.5 = 25.5                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERTANYAAN 2: Berapa harga maksimum untuk menambah 1 jam mesin?       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jawab: Shadow price = Rp 2.25 per jam                         │   │
│  │  Layak membeli jika harga < Rp 2.25 per jam                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERTANYAAN 3: Jika profit x₁ naik dari 3 ke 4, apakah optimal sama?  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Perubahan = 4 - 3 = 1                                         │   │
│  │  Cek: 1 ≤ Allowable Increase c₁ (misal 3) ✓                    │   │
│  │                                                                  │   │
│  │  Basis optimal TIDAK berubah: x₁ = 2, x₂ = 3                   │   │
│  │  Z* baru = 4(2) + 5(3) = 8 + 15 = 23                           │   │
│  │                                                                  │   │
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
│  DUALITAS:                                                              │
│  • Setiap LP primal memiliki LP dual pasangannya                      │
│  • Primal Max ↔ Dual Min                                               │
│  • Koefisien dan RHS saling bertukar                                  │
│  • Strong duality: Z* = W*                                             │
│                                                                         │
│  SHADOW PRICE:                                                          │
│  • Nilai optimal variabel dual                                        │
│  • Perubahan Z* jika RHS kendala naik 1 unit                          │
│  • Nilai marginal dari sumber daya                                    │
│  • Hanya berlaku dalam range tertentu                                 │
│                                                                         │
│  REDUCED COST:                                                          │
│  • Koefisien Row Z pada tabel optimal                                 │
│  • Seberapa cⱼ harus naik agar variabel non-basic menjadi basic      │
│                                                                         │
│  ANALISIS SENSITIVITAS:                                                 │
│  • Mempelajari dampak perubahan parameter                             │
│  • Perubahan cⱼ: cek range, basis tetap/berubah                       │
│  • Perubahan bᵢ: gunakan shadow price dalam range                     │
│  • Allowable increase/decrease                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Dari primal berikut, buatlah masalah dual:
   Max Z = 4x₁ + 3x₂
   s.t.
       2x₁ + x₂ ≤ 10
       x₁ + 3x₂ ≤ 15
       x₁, x₂ ≥ 0

2. Jelaskan perbedaan shadow price dan reduced cost!

3. Jika shadow price kendala kapasitas = 5, dan allowable increase = 10,
   berapa perubahan Z* jika kapasitas naik 8 unit?

4. Variabel x₃ non-basic dengan reduced cost = 7.
   Apa artinya? Kapan x₃ akan diproduksi?

5. Jelaskan teorema strong duality!
```

---

## 12. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction

---

## 13. Topik Selanjutnya

**Permasalahan Transportasi**
- Formulasi transportation problem
- Metode North-West Corner
- Metode Vogel's Approximation Method (VAM)
- MODI method untuk optimasi
