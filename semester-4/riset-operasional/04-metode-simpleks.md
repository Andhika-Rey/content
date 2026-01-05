# Metode Simpleks
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** simplex method, simpleks, tabel simpleks, pivot, slack variable, basis

---

## 1. Pendahuluan

```
METODE SIMPLEKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU METODE SIMPLEKS?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Algoritma ITERATIF untuk menyelesaikan masalah Linear        │   │
│  │   Programming dengan JUMLAH VARIABEL BERAPAPUN"                 │   │
│  │                                                                  │   │
│  │  • Dikembangkan oleh George Dantzig (1947)                     │   │
│  │  • Metode paling populer untuk LP                              │   │
│  │  • Bergerak dari corner point ke corner point                  │   │
│  │  • Setiap iterasi memperbaiki nilai fungsi tujuan              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA SIMPLEX?                                                       │
│  • Metode grafis hanya untuk 2 variabel                               │
│  • Masalah praktis sering melibatkan ratusan variabel                 │
│  • Simplex dapat menangani masalah skala besar                        │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami bentuk standar LP                                         │
│  • Mampu membuat dan menginterpretasi tabel simpleks                  │
│  • Mampu melakukan iterasi pivot                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Bentuk Standar LP

```
BENTUK STANDAR (STANDARD FORM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYARAT BENTUK STANDAR:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Fungsi tujuan: MAXIMIZATION                                 │   │
│  │  2. Semua kendala: berbentuk PERSAMAAN (=)                     │   │
│  │  3. Semua variabel: NON-NEGATIVE (≥ 0)                         │   │
│  │  4. RHS (bᵢ): NON-NEGATIVE (≥ 0)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONVERSI KE BENTUK STANDAR:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MINIMIZATION → MAXIMIZATION                                 │   │
│  │     Min Z = 3x₁ + 2x₂                                           │   │
│  │     → Max Z' = -3x₁ - 2x₂   (Z = -Z')                          │   │
│  │                                                                  │   │
│  │  2. KENDALA ≤ → PERSAMAAN (tambah SLACK variable)              │   │
│  │     2x₁ + 3x₂ ≤ 12                                              │   │
│  │     → 2x₁ + 3x₂ + s₁ = 12   (s₁ = slack, s₁ ≥ 0)               │   │
│  │                                                                  │   │
│  │  3. KENDALA ≥ → PERSAMAAN (kurangi SURPLUS, tambah ARTIFICIAL) │   │
│  │     x₁ + x₂ ≥ 5                                                 │   │
│  │     → x₁ + x₂ - e₁ + a₁ = 5   (e₁ = surplus, a₁ = artificial) │   │
│  │                                                                  │   │
│  │  4. KENDALA = → Tambah ARTIFICIAL variable                     │   │
│  │     x₁ + x₂ = 10                                                │   │
│  │     → x₁ + x₂ + a₁ = 10                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS VARIABEL TAMBAHAN:                                               │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Variabel    │  Kendala  │  Koefisien di Z                    │    │
│  │  ────────────┼───────────┼────────────────────────────────────│    │
│  │  Slack (s)   │    ≤      │  0                                 │    │
│  │  Surplus (e) │    ≥      │  0                                 │    │
│  │  Artificial  │   ≥, =    │  -M (Big M method)                 │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Contoh Konversi ke Bentuk Standar

```
CONTOH KONVERSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH ASLI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Max Z = 3x₁ + 5x₂                                               │   │
│  │  s.t.                                                           │   │
│  │      x₁ + 2x₂ ≤ 8        (Kendala 1)                            │   │
│  │      3x₁ + 2x₂ ≤ 12      (Kendala 2)                            │   │
│  │      x₁, x₂ ≥ 0                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONVERSI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tambahkan slack variables s₁ dan s₂:                           │   │
│  │                                                                  │   │
│  │  Max Z = 3x₁ + 5x₂ + 0s₁ + 0s₂                                  │   │
│  │  s.t.                                                           │   │
│  │      x₁ + 2x₂ + s₁ = 8                                          │   │
│  │      3x₁ + 2x₂ + s₂ = 12                                        │   │
│  │      x₁, x₂, s₁, s₂ ≥ 0                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI SLACK:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  s₁ = 8 - (x₁ + 2x₂)                                            │   │
│  │       = Sisa kapasitas kendala 1 yang TIDAK terpakai           │   │
│  │                                                                  │   │
│  │  s₂ = 12 - (3x₁ + 2x₂)                                          │   │
│  │       = Sisa kapasitas kendala 2 yang TIDAK terpakai           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Terminologi Simplex

```
TERMINOLOGI SIMPLEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ISTILAH PENTING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BASIC VARIABLES (Variabel Basis):                           │   │
│  │     • Variabel yang nilainya > 0 (atau = bᵢ)                   │   │
│  │     • Jumlah = banyaknya kendala (m variabel)                  │   │
│  │                                                                  │   │
│  │  2. NON-BASIC VARIABLES (Variabel Non-Basis):                   │   │
│  │     • Variabel yang nilainya = 0                               │   │
│  │     • Sisanya: n - m variabel                                  │   │
│  │                                                                  │   │
│  │  3. BASIC FEASIBLE SOLUTION (BFS):                              │   │
│  │     • Solusi dimana variabel basis ≥ 0                         │   │
│  │     • Berkorespondensi dengan corner point                     │   │
│  │                                                                  │   │
│  │  4. PIVOT:                                                      │   │
│  │     • Operasi baris elementer untuk pindah ke BFS baru         │   │
│  │     • Menukar variabel basis dengan non-basis                  │   │
│  │                                                                  │   │
│  │  5. ENTERING VARIABLE:                                          │   │
│  │     • Variabel non-basis yang akan masuk ke basis              │   │
│  │     • Dipilih berdasarkan koefisien Z terbesar positif         │   │
│  │                                                                  │   │
│  │  6. LEAVING VARIABLE:                                           │   │
│  │     • Variabel basis yang akan keluar dari basis               │   │
│  │     • Dipilih berdasarkan minimum ratio test                   │   │
│  │                                                                  │   │
│  │  7. PIVOT ELEMENT:                                              │   │
│  │     • Elemen pada perpotongan kolom entering dan baris leaving │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Struktur Tabel Simpleks

```
STRUKTUR TABEL SIMPLEKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT TABEL:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────┬─────┬─────┬─────┬─────┬─────┬───────┐                │   │
│  │  │ Basis│  x₁ │  x₂ │  s₁ │  s₂ │  RHS│ Ratio │                │   │
│  │  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                │   │
│  │  │  Z   │ -c₁ │ -c₂ │  0  │  0  │  0  │   -   │  ← Row Z      │   │
│  │  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                │   │
│  │  │  s₁  │ a₁₁ │ a₁₂ │  1  │  0  │ b₁  │       │  ← Row 1      │   │
│  │  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                │   │
│  │  │  s₂  │ a₂₁ │ a₂₂ │  0  │  1  │ b₂  │       │  ← Row 2      │   │
│  │  └──────┴─────┴─────┴─────┴─────┴─────┴───────┘                │   │
│  │           ↑                                                      │   │
│  │      Kolom variabel                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KETERANGAN:                                                            │
│  • Kolom Basis: variabel yang sedang menjadi basis                    │
│  • Row Z: koefisien fungsi tujuan (dalam bentuk Z - c₁x₁ - c₂x₂ = 0)  │
│  • RHS: nilai right-hand side                                         │
│  • Ratio: untuk minimum ratio test                                    │
│                                                                         │
│  INITIAL BFS (Solusi Awal):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Basis awal = slack variables (s₁, s₂, ...)                    │   │
│  │  Non-basis = decision variables (x₁, x₂, ...)                  │   │
│  │                                                                  │   │
│  │  Nilai awal:                                                    │   │
│  │  x₁ = 0, x₂ = 0 (non-basis)                                    │   │
│  │  s₁ = b₁, s₂ = b₂ (basis)                                      │   │
│  │  Z = 0                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Algoritma Simplex

```
ALGORITMA SIMPLEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSEDUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STEP 0: SETUP                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Konversi ke bentuk standar                             ││   │
│  │  │  • Buat tabel simpleks awal                               ││   │
│  │  │  • Basis awal = slack variables                           ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 1: OPTIMALITY TEST                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Cek Row Z (baris fungsi tujuan)                          ││   │
│  │  │                                                            ││   │
│  │  │  Jika SEMUA koefisien ≥ 0 (non-negatif):                  ││   │
│  │  │      → OPTIMAL! STOP                                      ││   │
│  │  │  Jika ada koefisien < 0 (negatif):                        ││   │
│  │  │      → Lanjut ke Step 2                                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 2: PILIH ENTERING VARIABLE                               │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Pilih kolom dengan koefisien Z PALING NEGATIF            ││   │
│  │  │  (untuk maximize)                                         ││   │
│  │  │                                                            ││   │
│  │  │  Kolom ini = PIVOT COLUMN                                 ││   │
│  │  │  Variabel di kolom ini = ENTERING variable                ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 3: MINIMUM RATIO TEST (Pilih Leaving Variable)          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Untuk setiap baris kendala:                              ││   │
│  │  │      Ratio = RHS / (koefisien di pivot column)            ││   │
│  │  │                                                            ││   │
│  │  │  HANYA hitung ratio jika koefisien > 0                    ││   │
│  │  │  Pilih baris dengan RATIO TERKECIL (non-negatif)          ││   │
│  │  │                                                            ││   │
│  │  │  Baris ini = PIVOT ROW                                    ││   │
│  │  │  Variabel basis di baris ini = LEAVING variable           ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 4: PIVOT OPERATION                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  a) Tentukan pivot element (perpotongan)                  ││   │
│  │  │  b) Jadikan pivot row menjadi: pivot element = 1          ││   │
│  │  │     (bagi seluruh baris dengan pivot element)             ││   │
│  │  │  c) Jadikan kolom pivot = unit column (0 kecuali pivot)   ││   │
│  │  │     (gunakan operasi baris elementer)                     ││   │
│  │  │  d) Update kolom basis                                    ││   │
│  │  │  e) Kembali ke Step 1                                     ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Lengkap Metode Simplex

```
CONTOH LENGKAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Max Z = 3x₁ + 5x₂                                               │   │
│  │  s.t.                                                           │   │
│  │      x₁ + 2x₂ ≤ 8                                               │   │
│  │      3x₁ + 2x₂ ≤ 12                                             │   │
│  │      x₁, x₂ ≥ 0                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BENTUK STANDAR:                                                        │
│  Max Z = 3x₁ + 5x₂ + 0s₁ + 0s₂                                         │
│  s.t. x₁ + 2x₂ + s₁ = 8                                                │
│       3x₁ + 2x₂ + s₂ = 12                                              │
│                                                                         │
│  TABEL AWAL (Iterasi 0):                                                │
│  ┌──────┬─────┬─────┬─────┬─────┬─────┬───────┐                        │
│  │ Basis│  x₁ │  x₂ │  s₁ │  s₂ │ RHS │ Ratio │                        │
│  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                        │
│  │  Z   │ -3  │ -5  │  0  │  0  │  0  │   -   │                        │
│  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                        │
│  │  s₁  │  1  │ [2] │  1  │  0  │  8  │ 8/2=4 │ ← Pivot Row           │
│  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                        │
│  │  s₂  │  3  │  2  │  0  │  1  │ 12  │12/2=6 │                        │
│  └──────┴─────┴─────┴─────┴─────┴─────┴───────┘                        │
│               ↑                                                         │
│          Pivot Column (koefisien -5 paling negatif)                    │
│          Entering: x₂, Leaving: s₁, Pivot element: 2                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Lanjutan Contoh (Iterasi)

```
LANJUTAN: ITERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ITERASI 1 (setelah pivot pada x₂):                                     │
│                                                                         │
│  Operasi baris:                                                         │
│  • Row 1 baru = Row 1 lama / 2                                         │
│  • Row 2 baru = Row 2 lama - 2 × Row 1 baru                            │
│  • Row Z baru = Row Z lama + 5 × Row 1 baru                            │
│                                                                         │
│  ┌──────┬─────┬─────┬─────┬─────┬─────┬───────┐                        │
│  │ Basis│  x₁ │  x₂ │  s₁ │  s₂ │ RHS │ Ratio │                        │
│  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                        │
│  │  Z   │-0.5 │  0  │ 2.5 │  0  │ 20  │   -   │ ← Z = 20              │
│  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                        │
│  │  x₂  │ 0.5 │  1  │ 0.5 │  0  │  4  │ 4/0.5=8│                       │
│  ├──────┼─────┼─────┼─────┼─────┼─────┼───────┤                        │
│  │  s₂  │ [2] │  0  │ -1  │  1  │  4  │ 4/2=2 │ ← Pivot Row           │
│  └──────┴─────┴─────┴─────┴─────┴─────┴───────┘                        │
│               ↑                                                         │
│          Pivot Column (koefisien -0.5 masih negatif)                   │
│          Entering: x₁, Leaving: s₂, Pivot element: 2                   │
│                                                                         │
│  ITERASI 2 (setelah pivot pada x₁):                                     │
│                                                                         │
│  ┌──────┬─────┬─────┬─────┬─────┬─────┐                                │
│  │ Basis│  x₁ │  x₂ │  s₁ │  s₂ │ RHS │                                │
│  ├──────┼─────┼─────┼─────┼─────┼─────┤                                │
│  │  Z   │  0  │  0  │ 2.25│ 0.25│ 21  │ ← OPTIMAL (semua ≥ 0)        │
│  ├──────┼─────┼─────┼─────┼─────┼─────┤                                │
│  │  x₂  │  0  │  1  │ 0.75│-0.25│  3  │                                │
│  ├──────┼─────┼─────┼─────┼─────┼─────┤                                │
│  │  x₁  │  1  │  0  │-0.5 │ 0.5 │  2  │                                │
│  └──────┴─────┴─────┴─────┴─────┴─────┘                                │
│                                                                         │
│  SOLUSI OPTIMAL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  x₁ = 2, x₂ = 3, s₁ = 0, s₂ = 0                                 │   │
│  │  Z* = 21                                                         │   │
│  │                                                                  │   │
│  │  Verifikasi: Z = 3(2) + 5(3) = 6 + 15 = 21 ✓                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Interpretasi Hasil

```
INTERPRETASI TABEL OPTIMAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MEMBACA SOLUSI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. NILAI VARIABEL KEPUTUSAN:                                   │   │
│  │     Lihat kolom RHS untuk variabel di kolom Basis               │   │
│  │     Variabel non-basis = 0                                      │   │
│  │                                                                  │   │
│  │  2. NILAI FUNGSI TUJUAN (Z*):                                   │   │
│  │     Lihat kolom RHS di Row Z                                    │   │
│  │                                                                  │   │
│  │  3. SLACK = 0:                                                  │   │
│  │     Kendala yang BINDING (fully utilized)                       │   │
│  │                                                                  │   │
│  │  4. SLACK > 0:                                                  │   │
│  │     Kendala yang NON-BINDING (ada sisa kapasitas)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH INTERPRETASI:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Solusi: x₁ = 2, x₂ = 3, Z* = 21                                │   │
│  │                                                                  │   │
│  │  Artinya:                                                       │   │
│  │  • Produksi 2 unit produk 1 dan 3 unit produk 2               │   │
│  │  • Profit maksimum = Rp 21                                     │   │
│  │                                                                  │   │
│  │  Slack values:                                                  │   │
│  │  • s₁ = 0: Kendala 1 fully used (tidak ada sisa)              │   │
│  │  • s₂ = 0: Kendala 2 fully used (tidak ada sisa)              │   │
│  │                                                                  │   │
│  │  Cek kendala:                                                   │   │
│  │  • 2 + 2(3) = 8 ≤ 8 ✓ (binding)                               │   │
│  │  • 3(2) + 2(3) = 12 ≤ 12 ✓ (binding)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Kasus Khusus

```
KASUS KHUSUS DALAM SIMPLEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. UNBOUNDED SOLUTION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Terjadi ketika pada minimum ratio test, SEMUA koefisien       │   │
│  │  di pivot column ≤ 0 (tidak ada ratio positif)                 │   │
│  │                                                                  │   │
│  │  → Z dapat ditingkatkan tanpa batas (Z → ∞)                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. MULTIPLE OPTIMAL SOLUTIONS:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Terjadi ketika di tabel optimal, ada variabel NON-BASIS       │   │
│  │  dengan koefisien Row Z = 0                                    │   │
│  │                                                                  │   │
│  │  → Ada solusi optimal lain yang bisa ditemukan                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DEGENERACY:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Terjadi ketika variabel BASIS memiliki nilai = 0              │   │
│  │  Atau ketika ada TIE pada minimum ratio test                   │   │
│  │                                                                  │   │
│  │  → Bisa menyebabkan cycling (iterasi tanpa progress)           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. INFEASIBLE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Terdeteksi saat menggunakan artificial variables              │   │
│  │  Jika artificial variable masih di basis dengan nilai > 0     │   │
│  │  pada solusi "optimal"                                         │   │
│  │                                                                  │   │
│  │  → Tidak ada solusi feasible                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE SIMPLEX:                                                        │
│  • Algoritma iteratif untuk LP dengan n variabel                      │
│  • Bergerak dari corner point ke corner point                         │
│  • Setiap iterasi memperbaiki nilai Z                                 │
│                                                                         │
│  BENTUK STANDAR:                                                        │
│  • Maximization, persamaan (=), semua variabel ≥ 0                   │
│  • Slack variable (s): untuk kendala ≤                                │
│  • Surplus + Artificial: untuk kendala ≥ atau =                       │
│                                                                         │
│  ALGORITMA:                                                             │
│  1. Setup tabel awal                                                   │
│  2. Optimality test (Row Z ≥ 0?)                                      │
│  3. Pilih entering variable (koefisien Z paling negatif)              │
│  4. Minimum ratio test (pilih leaving variable)                       │
│  5. Pivot operation                                                    │
│  6. Ulangi dari step 2                                                │
│                                                                         │
│  TERMINOLOGI:                                                           │
│  • Basic vs Non-basic variables                                       │
│  • Entering vs Leaving variable                                       │
│  • Pivot row, column, element                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Selesaikan LP berikut dengan metode Simplex:
   Max Z = 2x₁ + 3x₂
   s.t.
       x₁ + x₂ ≤ 4
       x₁ + 2x₂ ≤ 6
       x₁, x₂ ≥ 0

2. Jelaskan fungsi slack variable!

3. Apa yang dimaksud dengan:
   a) Entering variable
   b) Leaving variable
   c) Pivot element

4. Bagaimana cara mendeteksi solusi unbounded?

5. Jelaskan kondisi optimalitas dalam metode Simplex!
```

---

## 13. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction

---

## 14. Topik Selanjutnya

**Dualitas dan Analisis Sensitivitas**
- Primal dan Dual LP
- Hubungan primal-dual
- Shadow price dan sensitivity analysis
