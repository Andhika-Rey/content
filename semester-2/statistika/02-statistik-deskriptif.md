# Statistik Deskriptif: Ukuran Pemusatan
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** mean, median, modus, rata-rata, ukuran tendensi sentral, pemusatan data

---

## 1. Pendahuluan

```
STATISTIK DESKRIPTIF: UKURAN PEMUSATAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ukuran Pemusatan (Measures of Central Tendency) adalah nilai yang    │
│  merepresentasikan "PUSAT" atau "TENGAH" dari suatu kumpulan data.    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA PENTING?                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Data Mentah:  72, 85, 91, 78, 88, 65, 92, 70, 83, 81          │   │
│  │                                                                  │   │
│  │  Pertanyaan: "Bagaimana gambaran UMUM dari data ini?"          │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐     │   │
│  │  │  Jawabannya adalah UKURAN PEMUSATAN!                  │     │   │
│  │  │  Satu angka yang "mewakilil" seluruh data             │     │   │
│  │  └────────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIGA UKURAN PEMUSATAN UTAMA:                                          │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │      MEAN         │  │     MEDIAN        │  │     MODUS         │  │
│  │   (Rata-rata)     │  │   (Nilai Tengah)  │  │    (Mode)         │  │
│  │                   │  │                   │  │                   │  │
│  │  Jumlah semua     │  │  Nilai yang       │  │  Nilai yang       │  │
│  │  data dibagi      │  │  membagi data     │  │  paling sering    │  │
│  │  jumlah data      │  │  menjadi dua      │  │  muncul           │  │
│  │                   │  │  bagian sama      │  │                   │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mean (Rata-rata)

### 2.1 Definisi Mean

```
MEAN (RATA-RATA)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Mean adalah jumlah SELURUH nilai data dibagi dengan BANYAKNYA data.  │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Mean Populasi:              Mean Sampel:                       │   │
│  │                                                                  │   │
│  │        Σxᵢ                         Σxᵢ                          │   │
│  │   μ = ─────                   x̄ = ─────                        │   │
│  │         N                            n                          │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  Σxᵢ = jumlah seluruh data                                     │   │
│  │  N   = jumlah data populasi                                     │   │
│  │  n   = jumlah data sampel                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK MEAN:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Menggunakan SEMUA data                                      │   │
│  │  ✓ Paling umum digunakan                                       │   │
│  │  ✗ SENSITIF terhadap outlier (nilai ekstrem)                  │   │
│  │  ✓ Hanya untuk data INTERVAL atau RASIO                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Contoh Perhitungan Mean

```
CONTOH: MENGHITUNG MEAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data nilai ujian 10 mahasiswa:                                        │
│  72, 85, 91, 78, 88, 65, 92, 70, 83, 81                                │
│                                                                         │
│  LANGKAH PERHITUNGAN:                                                  │
│                                                                         │
│  1. Jumlahkan semua data:                                              │
│     Σx = 72 + 85 + 91 + 78 + 88 + 65 + 92 + 70 + 83 + 81              │
│     Σx = 805                                                           │
│                                                                         │
│  2. Hitung jumlah data:                                                │
│     n = 10                                                              │
│                                                                         │
│  3. Hitung mean:                                                       │
│           Σx     805                                                   │
│     x̄ = ──── = ──── = 80.5                                           │
│            n      10                                                    │
│                                                                         │
│  INTERPRETASI:                                                         │
│  "Rata-rata nilai ujian mahasiswa adalah 80.5"                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Mean untuk Data Berkelompok

```
MEAN DATA BERKELOMPOK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │           Σ(fᵢ × xᵢ)                                            │   │
│  │     x̄ = ─────────────                                          │   │
│  │             Σfᵢ                                                 │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  fᵢ = frekuensi kelas ke-i                                     │   │
│  │  xᵢ = nilai tengah kelas ke-i                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────┬───────────┬──────────┬───────────────┐                │
│  │   Kelas     │ Nilai     │ Frekuensi│  f × x        │                │
│  │   Interval  │ Tengah(x) │   (f)    │               │                │
│  ├─────────────┼───────────┼──────────┼───────────────┤                │
│  │   60-69     │    64.5   │     3    │    193.5      │                │
│  │   70-79     │    74.5   │     5    │    372.5      │                │
│  │   80-89     │    84.5   │     8    │    676.0      │                │
│  │   90-99     │    94.5   │     4    │    378.0      │                │
│  ├─────────────┼───────────┼──────────┼───────────────┤                │
│  │   Total     │     -     │    20    │   1620.0      │                │
│  └─────────────┴───────────┴──────────┴───────────────┘                │
│                                                                         │
│        1620                                                             │
│  x̄ = ────── = 81                                                      │
│         20                                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.4 Jenis-jenis Mean

```
JENIS-JENIS MEAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ARITHMETIC MEAN (Rata-rata Aritmatika)                            │
│     Yang paling umum digunakan                                         │
│                                                                         │
│            x₁ + x₂ + ... + xₙ                                          │
│     x̄ = ─────────────────────                                         │
│                  n                                                      │
│                                                                         │
│  2. WEIGHTED MEAN (Rata-rata Tertimbang)                               │
│     Setiap data memiliki bobot berbeda                                 │
│                                                                         │
│            Σ(wᵢ × xᵢ)                                                  │
│     x̄ᵥ = ─────────────                                                │
│              Σwᵢ                                                        │
│                                                                         │
│     Contoh: Menghitung IPK dengan bobot SKS                            │
│                                                                         │
│  3. GEOMETRIC MEAN (Rata-rata Geometri)                                │
│     Untuk data pertumbuhan / rasio                                     │
│                                                                         │
│     G = ⁿ√(x₁ × x₂ × ... × xₙ)                                        │
│                                                                         │
│  4. HARMONIC MEAN (Rata-rata Harmonik)                                 │
│     Untuk data kecepatan / rate                                        │
│                                                                         │
│                n                                                        │
│     H = ─────────────────                                              │
│          1/x₁ + 1/x₂ + ... + 1/xₙ                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.5 Contoh Weighted Mean (IPK)

```
CONTOH: MENGHITUNG IPK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────┬──────────┬───────────┬───────────────┐          │
│  │    Mata Kuliah    │   SKS    │   Nilai   │  SKS × Nilai  │          │
│  │                   │   (w)    │    (x)    │               │          │
│  ├───────────────────┼──────────┼───────────┼───────────────┤          │
│  │  Kalkulus         │    3     │     3.5   │    10.5       │          │
│  │  Fisika           │    4     │     3.0   │    12.0       │          │
│  │  Bahasa Inggris   │    2     │     4.0   │     8.0       │          │
│  │  Algoritma        │    3     │     3.5   │    10.5       │          │
│  │  Basis Data       │    3     │     3.0   │     9.0       │          │
│  ├───────────────────┼──────────┼───────────┼───────────────┤          │
│  │  Total            │   15     │     -     │    50.0       │          │
│  └───────────────────┴──────────┴───────────┴───────────────┘          │
│                                                                         │
│         Σ(SKS × Nilai)     50.0                                        │
│  IPK = ──────────────── = ────── = 3.33                                │
│            Σ SKS            15                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Median (Nilai Tengah)

### 3.1 Definisi Median

```
MEDIAN (NILAI TENGAH)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Median adalah nilai yang MEMBAGI data terurut menjadi DUA BAGIAN     │
│  SAMA BESAR (50% di kiri, 50% di kanan).                              │
│                                                                         │
│  LANGKAH MENGHITUNG:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. URUTKAN data dari kecil ke besar                           │   │
│  │  2. Cari posisi tengah:                                         │   │
│  │                                                                  │   │
│  │     • Jika n GANJIL:  Median = x₍ₙ₊₁₎/₂                        │   │
│  │                                                                  │   │
│  │     • Jika n GENAP:   Median = (x₍ₙ/₂₎ + x₍ₙ/₂₊₁₎) / 2       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK MEDIAN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ TIDAK sensitif terhadap outlier                             │   │
│  │  ✓ Baik untuk data dengan distribusi miring (skewed)          │   │
│  │  ✓ Dapat digunakan untuk data ORDINAL, interval, rasio        │   │
│  │  ✗ Tidak menggunakan semua informasi data                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Perhitungan Median

```
CONTOH: MENGHITUNG MEDIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Data dengan n GANJIL                                        │
│  ─────────────────────────────────                                      │
│  Data: 72, 85, 91, 78, 88, 65, 92                                      │
│                                                                         │
│  1. Urutkan: 65, 72, 78, 85, 88, 91, 92                                │
│              └─┴─┴─┘  ↑  └─┴─┴─┘                                       │
│               3 data  │   3 data                                        │
│                    Median                                               │
│                                                                         │
│  2. n = 7 (ganjil)                                                     │
│     Posisi median = (7+1)/2 = 4                                        │
│     Median = x₄ = 85                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 2: Data dengan n GENAP                                         │
│  ────────────────────────────────                                       │
│  Data: 72, 85, 91, 78, 88, 65, 92, 70                                  │
│                                                                         │
│  1. Urutkan: 65, 70, 72, 78, 85, 88, 91, 92                            │
│              └─┴─┴─┴─┘     └─┴─┴─┴─┘                                   │
│                4 data  ↑    4 data                                      │
│                     Median                                              │
│                                                                         │
│  2. n = 8 (genap)                                                      │
│     Posisi: n/2 = 4 dan n/2+1 = 5                                      │
│     Median = (x₄ + x₅) / 2                                             │
│            = (78 + 85) / 2                                              │
│            = 81.5                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Median untuk Data Berkelompok

```
MEDIAN DATA BERKELOMPOK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ⎛  n/2 - F  ⎞                                      │   │
│  │  Median = L + ⎜ ────────── ⎟ × c                                 │   │
│  │              ⎝     f     ⎠                                      │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  L = batas bawah kelas median                                   │   │
│  │  n = total frekuensi                                            │   │
│  │  F = frekuensi kumulatif sebelum kelas median                  │   │
│  │  f = frekuensi kelas median                                     │   │
│  │  c = lebar kelas                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH:                                                              │
│  1. Hitung n/2 untuk menentukan kelas median                          │
│  2. Buat tabel frekuensi kumulatif                                    │
│  3. Identifikasi kelas median (kumulatif pertama ≥ n/2)              │
│  4. Substitusi ke rumus                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Modus (Mode)

### 4.1 Definisi Modus

```
MODUS (MODE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Modus adalah nilai yang PALING SERING MUNCUL dalam data.             │
│                                                                         │
│  KARAKTERISTIK MODUS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Dapat digunakan untuk SEMUA jenis data (nominal juga)      │   │
│  │  ✓ Tidak terpengaruh outlier                                   │   │
│  │  ✓ Mudah ditemukan                                             │   │
│  │  ✗ Mungkin tidak ada (semua nilai berbeda)                    │   │
│  │  ✗ Mungkin lebih dari satu (bimodal, multimodal)              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS BERDASARKAN JUMLAH MODUS:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  UNIMODAL    :  Satu modus                                      │   │
│  │  BIMODAL     :  Dua modus                                       │   │
│  │  MULTIMODAL  :  Lebih dari dua modus                           │   │
│  │  ANTIMODAL   :  Tidak ada modus (semua frekuensi sama)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Perhitungan Modus

```
CONTOH: MENENTUKAN MODUS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: UNIMODAL                                                    │
│  Data: 5, 7, 7, 7, 8, 9, 9, 10                                         │
│                                                                         │
│  Frekuensi:                                                            │
│  5 → 1 kali                                                            │
│  7 → 3 kali  ← TERBANYAK                                              │
│  8 → 1 kali                                                            │
│  9 → 2 kali                                                            │
│  10 → 1 kali                                                           │
│                                                                         │
│  Modus = 7                                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 2: BIMODAL                                                     │
│  Data: 2, 3, 3, 3, 5, 7, 7, 7, 9                                       │
│                                                                         │
│  Frekuensi:                                                            │
│  2 → 1 kali                                                            │
│  3 → 3 kali  ← TERBANYAK                                              │
│  5 → 1 kali                                                            │
│  7 → 3 kali  ← TERBANYAK                                              │
│  9 → 1 kali                                                            │
│                                                                         │
│  Modus = 3 dan 7 (bimodal)                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 3: UNTUK DATA NOMINAL                                          │
│  Warna favorit: Merah, Biru, Merah, Hijau, Merah, Biru                │
│                                                                         │
│  Merah → 3 kali ← TERBANYAK                                           │
│  Biru  → 2 kali                                                        │
│  Hijau → 1 kali                                                        │
│                                                                         │
│  Modus = Merah                                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Modus untuk Data Berkelompok

```
MODUS DATA BERKELOMPOK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ⎛    d₁     ⎞                                      │   │
│  │  Modus = L + ⎜ ────────── ⎟ × c                                  │   │
│  │              ⎝  d₁ + d₂  ⎠                                      │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  L  = batas bawah kelas modus                                   │   │
│  │  d₁ = selisih frekuensi kelas modus dengan kelas sebelumnya    │   │
│  │  d₂ = selisih frekuensi kelas modus dengan kelas sesudahnya    │   │
│  │  c  = lebar kelas                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELAS MODUS = kelas dengan FREKUENSI TERTINGGI                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Perbandingan Mean, Median, Modus

### 5.1 Tabel Perbandingan

```
PERBANDINGAN UKURAN PEMUSATAN

┌───────────────┬──────────────────┬──────────────────┬──────────────────┐
│   Aspek       │      MEAN        │     MEDIAN       │     MODUS        │
├───────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Definisi      │ Jumlah data ÷    │ Nilai tengah     │ Nilai paling     │
│               │ banyak data      │ data terurut     │ sering muncul    │
├───────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Skala data    │ Interval, Rasio  │ Ordinal,         │ Semua skala      │
│ minimal       │                  │ Interval, Rasio  │ (termasuk        │
│               │                  │                  │ Nominal)         │
├───────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Pengaruh      │ SANGAT           │ TIDAK            │ TIDAK            │
│ outlier       │ terpengaruh      │ terpengaruh      │ terpengaruh      │
├───────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Keunikan      │ Selalu satu      │ Selalu satu      │ Bisa lebih       │
│               │                  │ (atau rata-rata  │ dari satu        │
│               │                  │ dua nilai)       │                  │
├───────────────┼──────────────────┼──────────────────┼──────────────────┤
│ Penggunaan    │ Data numerik     │ Data dengan      │ Data kategori,   │
│               │ tanpa outlier    │ outlier/skewed   │ frekuensi paling │
│               │                  │                  │ umum             │
└───────────────┴──────────────────┴──────────────────┴──────────────────┘
```

### 5.2 Pengaruh Outlier

```
PENGARUH OUTLIER TERHADAP MEAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data TANPA outlier:  70, 75, 78, 80, 82, 85, 90                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Mean   = (70+75+78+80+82+85+90) / 7 = 560/7 = 80              │   │
│  │  Median = 80 (nilai ke-4)                                       │   │
│  │  Modus  = tidak ada (semua berbeda)                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Data DENGAN outlier:  70, 75, 78, 80, 82, 85, 200                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Mean   = (70+75+78+80+82+85+200) / 7 = 670/7 = 95.7           │   │
│  │  Median = 80 (nilai ke-4) → TIDAK BERUBAH                      │   │
│  │  Modus  = tidak ada                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KESIMPULAN:                                                           │
│  • Mean naik DRASTIS (80 → 95.7) karena outlier 200                   │
│  • Median TETAP 80, tidak terpengaruh outlier                         │
│  • Untuk data dengan outlier, MEDIAN lebih representatif              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Hubungan dengan Distribusi

```
HUBUNGAN MEAN, MEDIAN, MODUS DENGAN DISTRIBUSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DISTRIBUSI SIMETRIS (Normal)                                       │
│                                                                         │
│                   ╱╲                                                    │
│                  ╱  ╲                                                   │
│                 ╱    ╲                                                  │
│                ╱      ╲                                                 │
│           ────╱────────╲────                                           │
│                   │                                                     │
│            Mean = Median = Modus                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  2. DISTRIBUSI MIRING KANAN (Positively Skewed)                        │
│                                                                         │
│            ╱╲                                                           │
│           ╱  ╲                                                          │
│          ╱    ╲____                                                     │
│         ╱          ───────                                              │
│     ───╱                                                                │
│        │   │     │                                                      │
│       Mo  Md   Mean                                                     │
│                                                                         │
│     Modus < Median < Mean                                               │
│     (ekor panjang ke kanan tarik mean)                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  3. DISTRIBUSI MIRING KIRI (Negatively Skewed)                         │
│                                                                         │
│                          ╱╲                                             │
│                         ╱  ╲                                            │
│               _________╱    ╲                                           │
│         ──────              ╲───                                        │
│                │     │   │                                              │
│              Mean   Md  Mo                                              │
│                                                                         │
│     Mean < Median < Modus                                               │
│     (ekor panjang ke kiri tarik mean)                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Kapan Menggunakan Ukuran Mana?

```
PANDUAN PEMILIHAN UKURAN PEMUSATAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GUNAKAN MEAN JIKA:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Data berskala interval atau rasio                           │   │
│  │  • Distribusi data relatif simetris                            │   │
│  │  • Tidak ada outlier yang ekstrem                              │   │
│  │  • Ingin menggunakan data untuk perhitungan lanjutan           │   │
│  │                                                                  │   │
│  │  Contoh: Rata-rata nilai ujian, rata-rata pendapatan (normal)  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUNAKAN MEDIAN JIKA:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Ada outlier atau nilai ekstrem                              │   │
│  │  • Distribusi data miring (skewed)                             │   │
│  │  • Data berskala ordinal, interval, atau rasio                 │   │
│  │  • Ingin nilai yang "khas" tanpa pengaruh ekstrem             │   │
│  │                                                                  │   │
│  │  Contoh: Median pendapatan, median harga rumah                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUNAKAN MODUS JIKA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Data berskala nominal (kategori)                            │   │
│  │  • Ingin tahu nilai yang paling populer/sering                 │   │
│  │  • Diperlukan nilai yang bisa dicapai (bukan rata-rata)       │   │
│  │                                                                  │   │
│  │  Contoh: Warna paling populer, ukuran sepatu tersering         │   │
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
│  1. MEAN (Rata-rata)                                                   │
│     • Jumlah data ÷ banyak data                                       │
│     • Sensitif terhadap outlier                                       │
│     • Untuk data interval/rasio                                       │
│                                                                         │
│  2. MEDIAN (Nilai Tengah)                                              │
│     • Nilai yang membagi data terurut 50%-50%                         │
│     • Tidak sensitif outlier                                          │
│     • Untuk data ordinal ke atas                                      │
│                                                                         │
│  3. MODUS (Mode)                                                        │
│     • Nilai paling sering muncul                                      │
│     • Dapat digunakan untuk semua skala (termasuk nominal)            │
│     • Bisa tidak ada atau lebih dari satu                             │
│                                                                         │
│  4. PEMILIHAN                                                          │
│     • Data simetris tanpa outlier → MEAN                              │
│     • Data miring atau ada outlier → MEDIAN                           │
│     • Data kategori / frekuensi → MODUS                               │
│                                                                         │
│  5. HUBUNGAN DENGAN DISTRIBUSI                                         │
│     • Simetris: Mean = Median = Modus                                 │
│     • Miring kanan: Modus < Median < Mean                             │
│     • Miring kiri: Mean < Median < Modus                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

```
LATIHAN

1. Hitung mean, median, dan modus dari data berikut:
   a. 12, 15, 18, 18, 20, 22, 25
   b. 45, 50, 55, 60, 65, 70, 150

2. Jelaskan mengapa pada soal 1b, median lebih tepat 
   digunakan daripada mean!

3. Data nilai ujian (berkelompok):
   ┌─────────────┬──────────┐
   │  Interval   │ Frekuensi│
   ├─────────────┼──────────┤
   │   50-59     │     4    │
   │   60-69     │     8    │
   │   70-79     │    12    │
   │   80-89     │    10    │
   │   90-99     │     6    │
   └─────────────┴──────────┘
   
   Hitung mean, median, dan modus!

4. Data kategori tempat tinggal mahasiswa:
   Kos: 45, Rumah Ortu: 30, Kontrak: 15, Asrama: 10
   
   Tentukan modusnya!
```

---

## 9. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Triola, M. F. (2018). *Elementary Statistics*. Pearson.
3. Sudjana. (2005). *Metoda Statistika*. Tarsito.

---

## 10. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Ukuran Penyebaran**
- Range (Jangkauan)
- Kuartil dan Persentil
- Varians dan Standar Deviasi
- Koefisien Variasi
