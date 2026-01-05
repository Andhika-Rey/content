# Metode Grafis
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Fundamental
**Keywords:** metode grafis, graphical method, feasible region, corner point, optimal solution

---

## 1. Pendahuluan

```
METODE GRAFIS LINEAR PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU METODE GRAFIS?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Metode penyelesaian LP dengan VISUALISASI pada bidang        │   │
│  │   koordinat 2 dimensi (x₁, x₂)"                                 │   │
│  │                                                                  │   │
│  │  KETERBATASAN:                                                  │   │
│  │  • Hanya untuk masalah dengan 2 variabel keputusan             │   │
│  │  • Untuk 3+ variabel → gunakan metode Simplex                  │   │
│  │                                                                  │   │
│  │  KEGUNAAN:                                                      │   │
│  │  • Memahami konsep LP secara visual                            │   │
│  │  • Dasar untuk memahami metode Simplex                         │   │
│  │  • Masalah sederhana dengan 2 variabel                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Mampu menggambar garis kendala pada bidang koordinat               │
│  • Memahami konsep feasible region                                    │
│  • Mampu menemukan solusi optimal dengan metode grafis                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Terminologi Penting

```
TERMINOLOGI METODE GRAFIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ISTILAH-ISTILAH KUNCI:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CONSTRAINT LINE (Garis Kendala)                             │   │
│  │     Garis yang merepresentasikan kendala pada bidang grafik    │   │
│  │     Contoh: 2x₁ + 3x₂ = 12 → garis lurus                       │   │
│  │                                                                  │   │
│  │  2. FEASIBLE REGION (Daerah Layak)                              │   │
│  │     Area yang memenuhi SEMUA kendala secara simultan           │   │
│  │     Solusi optimal PASTI berada di dalam region ini            │   │
│  │                                                                  │   │
│  │  3. CORNER POINT (Titik Sudut)                                  │   │
│  │     Titik perpotongan garis-garis kendala                      │   │
│  │     Juga disebut extreme point atau vertex                     │   │
│  │                                                                  │   │
│  │  4. OBJECTIVE FUNCTION LINE (Garis Fungsi Tujuan)              │   │
│  │     Garis yang merepresentasikan nilai Z tertentu              │   │
│  │     Contoh: Z = 5x₁ + 3x₂ = 15 → iso-profit line               │   │
│  │                                                                  │   │
│  │  5. OPTIMAL SOLUTION (Solusi Optimal)                           │   │
│  │     Titik dalam feasible region yang memberikan                │   │
│  │     nilai Z terbaik (max atau min)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CORNER POINT THEOREM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jika LP memiliki solusi optimal, maka solusi tersebut       │   │
│  │   PASTI berada di salah satu CORNER POINT dari feasible       │   │
│  │   region"                                                       │   │
│  │                                                                  │   │
│  │  → Cukup evaluasi Z pada semua corner points!                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Langkah-Langkah Metode Grafis

```
LANGKAH METODE GRAFIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSEDUR PENYELESAIAN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STEP 1: GAMBAR GARIS KENDALA                                   │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Ubah pertidaksamaan menjadi persamaan (=)              ││   │
│  │  │  • Cari 2 titik pada garis (biasanya intercepts)          ││   │
│  │  │  • Gambar garis yang menghubungkan 2 titik                ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 2: TENTUKAN ARAH PERTIDAKSAMAAN                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Uji titik (0,0) atau titik lain                        ││   │
│  │  │  • Arsir sisi yang MEMENUHI pertidaksamaan               ││   │
│  │  │  • Untuk ≤: biasanya ke arah origin (0,0)                ││   │
│  │  │  • Untuk ≥: biasanya menjauhi origin                     ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 3: IDENTIFIKASI FEASIBLE REGION                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Cari IRISAN (intersection) dari semua area            ││   │
│  │  │  • Termasuk non-negativity (kuadran I)                   ││   │
│  │  │  • Region ini adalah feasible region                     ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 4: TENTUKAN CORNER POINTS                                │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Cari koordinat semua titik sudut feasible region      ││   │
│  │  │  • Hitung dengan substitusi atau eliminasi               ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                         ▼                                       │   │
│  │  STEP 5: EVALUASI FUNGSI TUJUAN                                │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Hitung nilai Z pada setiap corner point               ││   │
│  │  │  • Pilih yang memberikan nilai Z terbaik                 ││   │
│  │  │    - Untuk MAX: pilih Z terbesar                         ││   │
│  │  │    - Untuk MIN: pilih Z terkecil                         ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Menggambar Garis Kendala

```
TEKNIK MENGGAMBAR GARIS KENDALA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CARA MENCARI 2 TITIK (INTERCEPT METHOD):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Contoh: Kendala 2x₁ + 4x₂ ≤ 40                                 │   │
│  │                                                                  │   │
│  │  Ubah menjadi: 2x₁ + 4x₂ = 40                                   │   │
│  │                                                                  │   │
│  │  Titik 1 (x₁-intercept): set x₂ = 0                            │   │
│  │      2x₁ + 4(0) = 40                                            │   │
│  │      x₁ = 20                                                    │   │
│  │      Titik: (20, 0)                                             │   │
│  │                                                                  │   │
│  │  Titik 2 (x₂-intercept): set x₁ = 0                            │   │
│  │      2(0) + 4x₂ = 40                                            │   │
│  │      x₂ = 10                                                    │   │
│  │      Titik: (0, 10)                                             │   │
│  │                                                                  │   │
│  │  Gambar garis dari (20, 0) ke (0, 10)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ILUSTRASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  x₂                                                             │   │
│  │   ▲                                                              │   │
│  │  10├───●                                                         │   │
│  │   │    \                                                         │   │
│  │   │     \                                                        │   │
│  │   │      \   2x₁ + 4x₂ = 40                                     │   │
│  │   │       \                                                      │   │
│  │   │        \                                                     │   │
│  │   │         \                                                    │   │
│  │   │          \                                                   │   │
│  │   └───────────●────────────────► x₁                             │   │
│  │   0          20                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Menentukan Arah Arsir

```
MENENTUKAN ARAH PERTIDAKSAMAAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE UJI TITIK:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Gunakan titik uji (biasanya origin = (0,0) kalau tidak        │   │
│  │  melewati garis)                                                │   │
│  │                                                                  │   │
│  │  Contoh: 2x₁ + 4x₂ ≤ 40                                         │   │
│  │                                                                  │   │
│  │  Uji titik (0, 0):                                              │   │
│  │      2(0) + 4(0) ≤ 40                                           │   │
│  │      0 ≤ 40  ✓ TRUE                                             │   │
│  │                                                                  │   │
│  │  Karena TRUE → arsir SISI yang mengandung (0,0)                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ILUSTRASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  x₂                                                             │   │
│  │   ▲                                                              │   │
│  │  10├───●                                                         │   │
│  │   │░░░░\                                                         │   │
│  │   │░░░░░\    ← Arsir sisi origin                                │   │
│  │   │░░░░░░\                                                       │   │
│  │   │░(0,0)░\                                                      │   │
│  │   │░░░░░░░░\                                                     │   │
│  │   │░░░░░░░░░\                                                    │   │
│  │   │░░░░░░░░░░\                                                   │   │
│  │   └───────────●────────────────► x₁                             │   │
│  │   0          20                                                  │   │
│  │                                                                  │   │
│  │  Untuk ≥ : Arsir sisi yang TIDAK mengandung (0,0)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh Lengkap: Masalah Maksimisasi

```
CONTOH 1: MAKSIMISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MODEL LP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Max Z = 5x₁ + 4x₂                                               │   │
│  │  s.t.                                                           │   │
│  │      x₁ + x₂ ≤ 5         (Kendala 1)                            │   │
│  │      2x₁ + x₂ ≤ 8        (Kendala 2)                            │   │
│  │      x₁, x₂ ≥ 0          (Non-negativity)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 1 & 2: GAMBAR GARIS KENDALA                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kendala 1: x₁ + x₂ = 5                                         │   │
│  │      Titik: (5, 0) dan (0, 5)                                   │   │
│  │                                                                  │   │
│  │  Kendala 2: 2x₁ + x₂ = 8                                        │   │
│  │      Titik: (4, 0) dan (0, 8)                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GRAFIK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  x₂                                                             │   │
│  │   ▲                                                              │   │
│  │  8├─────●                                                        │   │
│  │   │      \                                                       │   │
│  │   │       \                2x₁ + x₂ = 8                         │   │
│  │  5├────────●                                                     │   │
│  │   │░░░░░░░░/\              x₁ + x₂ = 5                          │   │
│  │   │░░░░░░░/░░\                                                   │   │
│  │  2├░░░░░░B░░░░\                                                  │   │
│  │   │░░░░░░░░░░░░\                                                 │   │
│  │   │░░░░░░░░░░░░░\                                                │   │
│  │   └─A───────C────●───► x₁                                       │   │
│  │   0    3    4    5                                               │   │
│  │                                                                  │   │
│  │  Feasible Region: Area yang diarsir (OABC)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 3 & 4: CORNER POINTS                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  O = (0, 0)    → Origin                                        │   │
│  │  A = (4, 0)    → Intercept x₁ dari kendala 2                   │   │
│  │  B = (3, 2)    → Perpotongan kendala 1 dan 2                   │   │
│  │  C = (0, 5)    → Intercept x₂ dari kendala 1                   │   │
│  │                                                                  │   │
│  │  Mencari B:                                                     │   │
│  │      x₁ + x₂ = 5    → x₂ = 5 - x₁                              │   │
│  │      2x₁ + x₂ = 8                                               │   │
│  │      2x₁ + (5 - x₁) = 8                                        │   │
│  │      x₁ = 3, x₂ = 2                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 5: EVALUASI FUNGSI TUJUAN                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Corner Point  │  Z = 5x₁ + 4x₂                               │    │
│  │  ──────────────┼──────────────────────────────────────────────│    │
│  │  O(0, 0)       │  Z = 5(0) + 4(0) = 0                         │    │
│  │  A(4, 0)       │  Z = 5(4) + 4(0) = 20                        │    │
│  │  B(3, 2)       │  Z = 5(3) + 4(2) = 23  ← OPTIMAL             │    │
│  │  C(0, 5)       │  Z = 5(0) + 4(5) = 20                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  SOLUSI OPTIMAL: x₁ = 3, x₂ = 2, Z* = 23                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Lengkap: Masalah Minimisasi

```
CONTOH 2: MINIMISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MODEL LP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Min Z = 3x₁ + 2x₂                                               │   │
│  │  s.t.                                                           │   │
│  │      x₁ + x₂ ≥ 4         (Kendala 1)                            │   │
│  │      2x₁ + x₂ ≥ 6        (Kendala 2)                            │   │
│  │      x₁, x₂ ≥ 0          (Non-negativity)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GRAFIK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  x₂                                                             │   │
│  │   ▲                                                              │   │
│  │  6├─────●                                                        │   │
│  │   │     /\                                                       │   │
│  │   │    /░░\            2x₁ + x₂ = 6                             │   │
│  │  4├───●░░░░\                                                     │   │
│  │   │  /░B░░░░\           x₁ + x₂ = 4                             │   │
│  │   │ /░░░░░░░░\                                                   │   │
│  │  2├/░░░░░░░░░░\                                                  │   │
│  │   │░░░░░░░░░░░░\                                                 │   │
│  │   └───────────────────► x₁                                      │   │
│  │   0    2    3   4                                                │   │
│  │                                                                  │   │
│  │  Feasible Region: Area TANPA BATAS ke kanan atas               │   │
│  │  (unbounded region)                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CORNER POINTS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A = (0, 6)    → Intercept x₂ dari kendala 2                   │   │
│  │  B = (2, 2)    → Perpotongan kendala 1 dan 2                   │   │
│  │  C = (4, 0)    → Intercept x₁ dari kendala 1                   │   │
│  │                                                                  │   │
│  │  Mencari B:                                                     │   │
│  │      x₁ + x₂ = 4     → x₂ = 4 - x₁                             │   │
│  │      2x₁ + x₂ = 6                                               │   │
│  │      2x₁ + (4 - x₁) = 6                                        │   │
│  │      x₁ = 2, x₂ = 2                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EVALUASI FUNGSI TUJUAN:                                                │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Corner Point  │  Z = 3x₁ + 2x₂                               │    │
│  │  ──────────────┼──────────────────────────────────────────────│    │
│  │  A(0, 6)       │  Z = 3(0) + 2(6) = 12                        │    │
│  │  B(2, 2)       │  Z = 3(2) + 2(2) = 10  ← OPTIMAL             │    │
│  │  C(4, 0)       │  Z = 3(4) + 2(0) = 12                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  SOLUSI OPTIMAL: x₁ = 2, x₂ = 2, Z* = 10                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Kasus Khusus dalam LP

```
KASUS KHUSUS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MULTIPLE OPTIMAL SOLUTIONS (Solusi Optimal Ganda):                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Terjadi ketika garis fungsi tujuan PARALEL dengan             │   │
│  │  salah satu garis kendala yang aktif                           │   │
│  │                                                                  │   │
│  │  Contoh: Max Z = 2x₁ + 4x₂                                     │   │
│  │          s.t. x₁ + 2x₂ ≤ 10   (paralel dengan Z)              │   │
│  │                                                                  │   │
│  │  → Ada INFINITELY MANY optimal solutions                       │   │
│  │    sepanjang garis kendala                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. UNBOUNDED SOLUTION (Solusi Tidak Terbatas):                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Feasible region tidak terbatas dan fungsi tujuan dapat        │   │
│  │  ditingkatkan terus tanpa batas                                │   │
│  │                                                                  │   │
│  │  Contoh: Max Z = 2x₁ + x₂                                      │   │
│  │          s.t. -x₁ + x₂ ≤ 4                                     │   │
│  │                                                                  │   │
│  │  → Z dapat → ∞ (tidak ada solusi optimal)                      │   │
│  │  → Biasanya menandakan model yang salah                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. INFEASIBLE (Tidak Ada Solusi Layak):                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tidak ada irisan dari semua kendala                           │   │
│  │  (feasible region = kosong)                                    │   │
│  │                                                                  │   │
│  │  Contoh: x₁ + x₂ ≤ 4   DAN   x₁ + x₂ ≥ 6                      │   │
│  │                                                                  │   │
│  │  → Kendala saling bertentangan                                 │   │
│  │  → Tidak mungkin dipenuhi secara bersamaan                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. DEGENERACY:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Lebih dari 2 garis kendala bertemu di satu titik             │   │
│  │  (untuk 2 variabel)                                            │   │
│  │                                                                  │   │
│  │  → Dapat menyebabkan masalah dalam metode Simplex             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Metode Iso-Profit Line

```
METODE ISO-PROFIT LINE (ALTERNATIF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Iso-profit line = garis dengan nilai Z yang SAMA            │   │
│  │  • Contoh: Z = 10 → 5x₁ + 4x₂ = 10                             │   │
│  │  • Semua garis iso-profit PARALEL satu sama lain               │   │
│  │  • Geser garis ke arah yang meningkatkan/menurunkan Z          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROSEDUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Gambar garis iso-profit awal (Z = nilai sembarang)         │   │
│  │                                                                  │   │
│  │  2. Untuk MAXIMIZE:                                             │   │
│  │     Geser garis sejajar ke arah yang MENJAUH dari origin       │   │
│  │     sampai titik terakhir dalam feasible region                │   │
│  │                                                                  │   │
│  │  3. Untuk MINIMIZE:                                             │   │
│  │     Geser garis sejajar MENDEKATI origin                       │   │
│  │     sampai titik terakhir dalam feasible region                │   │
│  │                                                                  │   │
│  │  4. Titik terakhir yang disentuh = solusi optimal              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ILUSTRASI (MAXIMIZE):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  x₂                                                             │   │
│  │   ▲                                                              │   │
│  │   │          ╱╱╱                                                 │   │
│  │   │        ╱╱╱   Z = 23 (optimal)                               │   │
│  │   │      ╱╱╱●                                                    │   │
│  │   │    ╱╱╱                                                       │   │
│  │   │  ╱╱╱     Z = 15                                             │   │
│  │   │╱╱╱                                                           │   │
│  │   │╱     Z = 10                                                  │   │
│  │   │                                                              │   │
│  │   └───────────────────────────► x₁                              │   │
│  │                                                                  │   │
│  │   Arah pergeseran: menjauh dari origin (untuk maximize)        │   │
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
│  METODE GRAFIS:                                                         │
│  • Penyelesaian LP secara visual untuk 2 variabel                     │
│  • Dasar pemahaman untuk metode Simplex                               │
│                                                                         │
│  LANGKAH-LANGKAH:                                                       │
│  1. Gambar garis kendala (cari 2 intercept)                           │
│  2. Tentukan arah arsir (uji titik origin)                            │
│  3. Identifikasi feasible region (irisan semua area)                  │
│  4. Tentukan corner points (titik perpotongan)                        │
│  5. Evaluasi Z pada setiap corner point                               │
│  6. Pilih corner point dengan Z terbaik                               │
│                                                                         │
│  CORNER POINT THEOREM:                                                  │
│  Solusi optimal LP PASTI di salah satu corner point                   │
│                                                                         │
│  KASUS KHUSUS:                                                          │
│  • Multiple optimal solutions: Z paralel dengan kendala               │
│  • Unbounded: Feasible region tidak terbatas                          │
│  • Infeasible: Tidak ada feasible region                              │
│  • Degeneracy: > 2 kendala bertemu di 1 titik                        │
│                                                                         │
│  METODE ISO-PROFIT:                                                     │
│  Geser garis iso-profit sampai titik terakhir di feasible region     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Selesaikan LP berikut dengan metode grafis:
   Max Z = 4x₁ + 3x₂
   s.t.
       2x₁ + x₂ ≤ 10
       x₁ + 2x₂ ≤ 8
       x₁, x₂ ≥ 0

2. Selesaikan LP berikut dengan metode grafis:
   Min Z = 2x₁ + 3x₂
   s.t.
       x₁ + x₂ ≥ 5
       x₁ + 2x₂ ≥ 6
       x₁, x₂ ≥ 0

3. Identifikasi jenis kasus khusus:
   Max Z = 2x₁ + 4x₂
   s.t.
       x₁ + 2x₂ ≤ 10
       x₁ + 2x₂ ≥ 15
       x₁, x₂ ≥ 0

4. Jelaskan Corner Point Theorem!

5. Apa perbedaan antara unbounded dan infeasible?
```

---

## 12. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction

---

## 13. Topik Selanjutnya

**Metode Simpleks**
- Bentuk standar LP
- Tabel simpleks
- Iterasi pivot
