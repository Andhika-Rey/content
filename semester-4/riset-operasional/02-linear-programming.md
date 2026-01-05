# Linear Programming (Formulasi)
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Fundamental
**Keywords:** linear programming, LP, optimisasi, formulasi, fungsi tujuan, constraint

---

## 1. Pendahuluan

```
LINEAR PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU LINEAR PROGRAMMING?                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Teknik matematika untuk mencari solusi OPTIMAL                │   │
│  │   (maximum atau minimum) dari fungsi tujuan LINEAR              │   │
│  │   dengan mempertimbangkan kendala-kendala LINEAR"               │   │
│  │                                                                  │   │
│  │  LINEAR = semua fungsi berbentuk ax₁ + bx₂ + cx₃ + ...         │   │
│  │           (tidak ada x², xy, sin(x), log(x), dll)              │   │
│  │                                                                  │   │
│  │  PROGRAMMING = Planning/Programming (bukan coding!)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SEJARAH:                                                               │
│  • George Dantzig (1947): Mengembangkan Metode Simplex               │
│  • Awalnya untuk logistik militer AS                                 │
│  • Sekarang digunakan di berbagai industri                           │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami asumsi dan struktur LP                                    │
│  • Mampu memformulasikan berbagai masalah ke model LP                 │
│  • Mengenal terminologi LP                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Struktur Model Linear Programming

```
STRUKTUR MODEL LP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BENTUK UMUM LP:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNGSI TUJUAN:                                                 │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Maximize (atau Minimize):                                 ││   │
│  │  │                                                            ││   │
│  │  │  Z = c₁x₁ + c₂x₂ + c₃x₃ + ... + cₙxₙ                      ││   │
│  │  │                                                            ││   │
│  │  │  Dimana:                                                   ││   │
│  │  │  • Z = nilai fungsi tujuan                                ││   │
│  │  │  • cⱼ = koefisien (parameter) variabel xⱼ                 ││   │
│  │  │  • xⱼ = decision variable (variabel keputusan)            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  KENDALA (CONSTRAINTS):                                         │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Subject to:                                               ││   │
│  │  │                                                            ││   │
│  │  │  a₁₁x₁ + a₁₂x₂ + ... + a₁ₙxₙ  ≤ b₁                        ││   │
│  │  │  a₂₁x₁ + a₂₂x₂ + ... + a₂ₙxₙ  ≤ b₂                        ││   │
│  │  │  ...                                                       ││   │
│  │  │  aₘ₁x₁ + aₘ₂x₂ + ... + aₘₙxₙ  ≤ bₘ                        ││   │
│  │  │                                                            ││   │
│  │  │  Dimana:                                                   ││   │
│  │  │  • aᵢⱼ = koefisien teknis (technological coefficients)   ││   │
│  │  │  • bᵢ = right-hand side (RHS) / kapasitas                ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  NON-NEGATIVITY:                                                │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  x₁, x₂, x₃, ..., xₙ ≥ 0                                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Asumsi Linear Programming

```
ASUMSI-ASUMSI LP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  4 ASUMSI UTAMA:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PROPORTIONALITY (Proporsionalitas)                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Kontribusi setiap variabel terhadap fungsi tujuan    │ │   │
│  │     │  dan penggunaan sumber daya PROPORSIONAL dengan       │ │   │
│  │     │  nilai variabel tersebut                               │ │   │
│  │     │                                                         │ │   │
│  │     │  ✓ Valid:  Profit = 5x (jika x=10, profit=50)         │ │   │
│  │     │  ✗ Invalid: Profit = 5x² (non-linear)                 │ │   │
│  │     │  ✗ Invalid: Diskon kuantitas (economies of scale)     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. ADDITIVITY (Aditivitas)                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Total nilai fungsi = JUMLAH kontribusi individual    │ │   │
│  │     │  Tidak ada interaksi antar variabel                   │ │   │
│  │     │                                                         │ │   │
│  │     │  ✓ Valid:  Z = 5x₁ + 3x₂                               │ │   │
│  │     │  ✗ Invalid: Z = 5x₁ + 3x₂ + 2x₁x₂ (ada interaksi)     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. DIVISIBILITY (Dapat Dibagi)                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Decision variables dapat mengambil nilai PECAHAN     │ │   │
│  │     │  (continuous values)                                   │ │   │
│  │     │                                                         │ │   │
│  │     │  ✓ Valid:  x₁ = 25.7 unit                              │ │   │
│  │     │  Jika harus bulat → Integer Programming               │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. CERTAINTY (Kepastian)                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Semua koefisien (cⱼ, aᵢⱼ, bᵢ) diketahui dengan PASTI │ │   │
│  │     │  Bersifat deterministik                                │ │   │
│  │     │                                                         │ │   │
│  │     │  Jika ada ketidakpastian → Stochastic Programming     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Jenis Kendala (Constraints)

```
JENIS-JENIS KENDALA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN TANDA:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. LESS THAN OR EQUAL (≤)                                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Kendala KAPASITAS / MAKSIMUM                          │ │   │
│  │     │  Contoh: 2x₁ + 3x₂ ≤ 100 (kapasitas mesin 100 jam)    │ │   │
│  │     │                                                         │ │   │
│  │     │  Sumber daya yang DIGUNAKAN ≤ yang TERSEDIA           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. GREATER THAN OR EQUAL (≥)                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Kendala MINIMUM / KEBUTUHAN MINIMAL                   │ │   │
│  │     │  Contoh: x₁ + x₂ ≥ 50 (minimal produksi 50 unit)      │ │   │
│  │     │                                                         │ │   │
│  │     │  Yang DIPENUHI ≥ yang DIBUTUHKAN                       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. EQUAL (=)                                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Kendala PERSAMAAN / KESEIMBANGAN                      │ │   │
│  │     │  Contoh: x₁ + x₂ = 100 (total produksi tepat 100)     │ │   │
│  │     │                                                         │ │   │
│  │     │  Harus persis sama                                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH JENIS KENDALA:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Jenis             │  Contoh                                  │    │
│  │  ──────────────────┼──────────────────────────────────────────│    │
│  │  Kapasitas (≤)     │  Jam mesin, ruang gudang, budget        │    │
│  │  Minimum (≥)       │  Demand minimum, nutrisi minimum        │    │
│  │  Balance (=)       │  Supply = Demand, mix ratio             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Langkah Formulasi LP

```
LANGKAH-LANGKAH FORMULASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSES FORMULASI LP:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STEP 1: IDENTIFIKASI DECISION VARIABLES                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Apa yang harus DIPUTUSKAN?                             ││   │
│  │  │  • Biasanya: berapa banyak, berapa unit, dsb              ││   │
│  │  │  • Gunakan simbol: x₁, x₂, ... atau xₐ, xᵦ, ...          ││   │
│  │  │  • Definisikan dengan JELAS                               ││   │
│  │  │                                                            ││   │
│  │  │  Contoh: x₁ = jumlah unit produk A yang diproduksi       ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 2: IDENTIFIKASI FUNGSI TUJUAN                            │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Apa yang ingin di-MAKSIMALKAN atau di-MINIMALKAN?      ││   │
│  │  │  • Biasanya: profit, revenue (max) atau cost, time (min)  ││   │
│  │  │  • Tuliskan dalam bentuk linear                           ││   │
│  │  │                                                            ││   │
│  │  │  Contoh: Max Z = 50x₁ + 40x₂ (maximize profit)            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 3: IDENTIFIKASI CONSTRAINTS                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Apa saja BATASAN/LIMITASI?                             ││   │
│  │  │  • Cari kata: maksimal, minimal, tersedia, harus, dst     ││   │
│  │  │  • Tuliskan dalam bentuk pertidaksamaan/persamaan linear  ││   │
│  │  │                                                            ││   │
│  │  │  Contoh: 2x₁ + 3x₂ ≤ 120 (labor hours constraint)        ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 4: TAMBAHKAN NON-NEGATIVITY                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  x₁, x₂, ..., xₙ ≥ 0                                       ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh 1: Masalah Produksi

```
CONTOH 1: PRODUCT MIX PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERMASALAHAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PT ABC memproduksi 2 jenis produk: Standard (S) dan Deluxe (D)│   │
│  │                                                                  │   │
│  │  Data produksi:                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  Resource          │  Standard │  Deluxe  │  Tersedia  │   │   │
│  │  │  ──────────────────┼───────────┼──────────┼────────────│   │   │
│  │  │  Machining (jam)   │    2      │    4     │   100 jam  │   │   │
│  │  │  Assembly (jam)    │    4      │    3     │   120 jam  │   │   │
│  │  │  ──────────────────┼───────────┼──────────┼────────────│   │   │
│  │  │  Profit/unit (Rp)  │   40.000  │  50.000  │            │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  Tentukan kombinasi produksi untuk memaksimalkan profit!        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STEP 1: Decision Variables                                     │   │
│  │      xₛ = jumlah unit Standard yang diproduksi                 │   │
│  │      xᴅ = jumlah unit Deluxe yang diproduksi                   │   │
│  │                                                                  │   │
│  │  STEP 2: Objective Function                                     │   │
│  │      Maximize Z = 40.000xₛ + 50.000xᴅ                          │   │
│  │                                                                  │   │
│  │  STEP 3: Constraints                                            │   │
│  │      2xₛ + 4xᴅ ≤ 100    (Machining)                            │   │
│  │      4xₛ + 3xᴅ ≤ 120    (Assembly)                             │   │
│  │                                                                  │   │
│  │  STEP 4: Non-negativity                                         │   │
│  │      xₛ, xᴅ ≥ 0                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODEL LENGKAP:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Max Z = 40.000xₛ + 50.000xᴅ                                    │   │
│  │  s.t.                                                           │   │
│  │      2xₛ + 4xᴅ ≤ 100                                            │   │
│  │      4xₛ + 3xᴅ ≤ 120                                            │   │
│  │      xₛ, xᴅ ≥ 0                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh 2: Masalah Diet

```
CONTOH 2: DIET PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERMASALAHAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Seorang peternak ingin membuat campuran pakan dengan biaya    │   │
│  │  MINIMUM yang memenuhi kebutuhan nutrisi hewan.                │   │
│  │                                                                  │   │
│  │  Data:                                                          │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │  Nutrisi    │  Bahan A  │  Bahan B  │  Kebutuhan Min    │ │   │
│  │  │  ───────────┼───────────┼───────────┼───────────────────│ │   │
│  │  │  Protein    │    3      │    2      │   ≥ 30 gram      │ │   │
│  │  │  Karbohidrat│    4      │    5      │   ≥ 40 gram      │ │   │
│  │  │  ───────────┼───────────┼───────────┼───────────────────│ │   │
│  │  │  Biaya/kg   │   Rp 5.000│  Rp 4.000 │                   │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  (Angka menunjukkan kandungan nutrisi per kg bahan)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Decision Variables:                                            │   │
│  │      x₁ = kg bahan A yang digunakan                            │   │
│  │      x₂ = kg bahan B yang digunakan                            │   │
│  │                                                                  │   │
│  │  Objective Function (MINIMIZE cost):                            │   │
│  │      Min Z = 5.000x₁ + 4.000x₂                                  │   │
│  │                                                                  │   │
│  │  Constraints (≥ karena MINIMAL):                                │   │
│  │      3x₁ + 2x₂ ≥ 30    (Protein minimal)                       │   │
│  │      4x₁ + 5x₂ ≥ 40    (Karbohidrat minimal)                   │   │
│  │                                                                  │   │
│  │  Non-negativity:                                                │   │
│  │      x₁, x₂ ≥ 0                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERHATIKAN: Ini masalah MINIMISASI dengan kendala ≥                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh 3: Masalah Investasi

```
CONTOH 3: INVESTMENT PORTFOLIO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERMASALAHAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Seorang investor memiliki Rp 100 juta untuk diinvestasikan    │   │
│  │  ke dalam 3 instrumen: Saham (S), Obligasi (O), Deposito (D)   │   │
│  │                                                                  │   │
│  │  Data:                                                          │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │  Instrumen  │  Return   │  Risiko  │                     │ │   │
│  │  │  ───────────┼───────────┼──────────│                     │ │   │
│  │  │  Saham      │   12%     │  Tinggi  │                     │ │   │
│  │  │  Obligasi   │    8%     │  Sedang  │                     │ │   │
│  │  │  Deposito   │    5%     │  Rendah  │                     │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  Kebijakan investasi:                                           │   │
│  │  • Maksimal 40% dana untuk saham (risiko tinggi)               │   │
│  │  • Minimal 20% dana untuk deposito (jaminan likuiditas)        │   │
│  │  • Investasi obligasi minimal sama dengan saham                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Decision Variables (dalam juta Rp):                            │   │
│  │      xₛ = dana untuk Saham                                      │   │
│  │      xₒ = dana untuk Obligasi                                   │   │
│  │      xᴅ = dana untuk Deposito                                   │   │
│  │                                                                  │   │
│  │  Objective Function:                                            │   │
│  │      Max Z = 0.12xₛ + 0.08xₒ + 0.05xᴅ                          │   │
│  │                                                                  │   │
│  │  Constraints:                                                   │   │
│  │      xₛ + xₒ + xᴅ = 100      (total dana)                      │   │
│  │      xₛ ≤ 40                  (maks 40% untuk saham)            │   │
│  │      xᴅ ≥ 20                  (min 20% untuk deposito)          │   │
│  │      xₒ ≥ xₛ  atau  xₒ - xₛ ≥ 0  (obligasi ≥ saham)           │   │
│  │                                                                  │   │
│  │  Non-negativity:                                                │   │
│  │      xₛ, xₒ, xᴅ ≥ 0                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Contoh 4: Masalah Blending

```
CONTOH 4: BLENDING PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERMASALAHAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebuah SPBU perlu membuat 10.000 liter bensin jenis Premium   │   │
│  │  dengan mencampur 2 jenis crude oil.                           │   │
│  │                                                                  │   │
│  │  Data:                                                          │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │  Crude Oil   │  Kandungan Octane  │  Biaya/liter        │ │   │
│  │  │  ────────────┼────────────────────┼─────────────────────│ │   │
│  │  │  Crude A     │       90           │  Rp 8.000           │ │   │
│  │  │  Crude B     │       80           │  Rp 6.000           │ │   │
│  │  │  ────────────┼────────────────────┼─────────────────────│ │   │
│  │  │  Premium     │       ≥ 85         │                     │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  Tambahan: Crude A tersedia maksimal 6.000 liter               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Decision Variables:                                            │   │
│  │      x₁ = liter Crude A yang digunakan                         │   │
│  │      x₂ = liter Crude B yang digunakan                         │   │
│  │                                                                  │   │
│  │  Objective Function:                                            │   │
│  │      Min Z = 8.000x₁ + 6.000x₂                                  │   │
│  │                                                                  │   │
│  │  Constraints:                                                   │   │
│  │      x₁ + x₂ = 10.000           (total produksi)               │   │
│  │      90x₁ + 80x₂ ≥ 85(10.000)   (octane requirement)           │   │
│  │      → 90x₁ + 80x₂ ≥ 850.000                                   │   │
│  │      x₁ ≤ 6.000                  (ketersediaan Crude A)        │   │
│  │                                                                  │   │
│  │  Non-negativity:                                                │   │
│  │      x₁, x₂ ≥ 0                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Tips Formulasi

```
TIPS FORMULASI LP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KATA KUNCI UNTUK IDENTIFIKASI:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  OBJECTIVE FUNCTION:                                            │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  MAXIMIZE:                                              │    │   │
│  │  │  "maksimalkan", "terbesar", "optimal", "profit",       │    │   │
│  │  │  "revenue", "return"                                    │    │   │
│  │  │                                                         │    │   │
│  │  │  MINIMIZE:                                              │    │   │
│  │  │  "minimalkan", "terkecil", "murah", "cost", "biaya",   │    │   │
│  │  │  "waktu", "jarak"                                      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  CONSTRAINTS:                                                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  ≤ (less than):                                        │    │   │
│  │  │  "tersedia", "kapasitas", "paling banyak",             │    │   │
│  │  │  "tidak lebih dari", "maksimal", "budget"              │    │   │
│  │  │                                                         │    │   │
│  │  │  ≥ (greater than):                                     │    │   │
│  │  │  "minimal", "setidaknya", "paling sedikit",            │    │   │
│  │  │  "harus memenuhi", "requirement", "demand"             │    │   │
│  │  │                                                         │    │   │
│  │  │  = (equal):                                             │    │   │
│  │  │  "tepat", "harus sama dengan", "balance"               │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH PRAKTIS:                                                       │
│  1. Baca masalah dengan teliti                                        │
│  2. Identifikasi: Apa yang dicari? (decision variables)              │
│  3. Identifikasi: Apa tujuannya? (max or min)                        │
│  4. Identifikasi: Apa batasannya? (constraints)                      │
│  5. Cek satuan dan konsistensi                                       │
│  6. Tambahkan non-negativity                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LINEAR PROGRAMMING:                                                    │
│  • Teknik optimisasi dengan fungsi linear                             │
│  • Dikembangkan oleh George Dantzig (1947)                            │
│                                                                         │
│  ASUMSI LP:                                                             │
│  1. Proportionality: Kontribusi proporsional                          │
│  2. Additivity: Total = jumlah individual                             │
│  3. Divisibility: Variabel bisa pecahan                               │
│  4. Certainty: Semua parameter diketahui pasti                        │
│                                                                         │
│  KOMPONEN MODEL:                                                        │
│  • Decision Variables (xⱼ): Apa yang diputuskan                       │
│  • Objective Function (Z): Apa yang dioptimalkan                      │
│  • Constraints: Batasan yang harus dipenuhi                           │
│  • Non-negativity: xⱼ ≥ 0                                             │
│                                                                         │
│  JENIS KENDALA:                                                         │
│  • ≤ : Kapasitas/maksimum                                             │
│  • ≥ : Kebutuhan/minimum                                              │
│  • = : Keseimbangan/persamaan                                         │
│                                                                         │
│  JENIS MASALAH:                                                         │
│  • Product mix, Diet, Investment, Blending, dll                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan 4 asumsi Linear Programming!

2. Formulasikan masalah berikut:
   Pabrik mebel memproduksi Lemari dan Rak.
   • Lemari: butuh 4 jam mesin, 2 jam finishing, profit Rp 100.000
   • Rak: butuh 2 jam mesin, 3 jam finishing, profit Rp 60.000
   • Tersedia: 80 jam mesin, 60 jam finishing
   Tentukan produksi optimal untuk maximize profit!

3. Formulasikan masalah diet:
   Tersedia 2 jenis makanan A dan B.
   • Makanan A: 3 unit protein, 2 unit vitamin, biaya Rp 10.000/porsi
   • Makanan B: 2 unit protein, 4 unit vitamin, biaya Rp 8.000/porsi
   • Kebutuhan: minimal 24 unit protein, minimal 20 unit vitamin
   Minimize total biaya!

4. Apa perbedaan antara masalah maximization dan minimization?

5. Jelaskan kapan menggunakan constraint ≤, ≥, dan =!
```

---

## 13. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction

---

## 14. Topik Selanjutnya

**Metode Grafis**
- Penyelesaian LP dengan metode grafis
- Feasible region dan corner points
- Identifikasi solusi optimal
