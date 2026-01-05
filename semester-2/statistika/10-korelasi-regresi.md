# Korelasi dan Regresi Linear
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** korelasi, regresi linear, pearson, R-squared, scatter plot, prediksi

---

## 1. Pendahuluan

```
HUBUNGAN ANTAR VARIABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dalam statistik, kita sering ingin mempelajari HUBUNGAN antara        │
│  dua atau lebih variabel.                                               │
│                                                                         │
│  DUA KONSEP UTAMA:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KORELASI                        REGRESI                        │   │
│  │  ─────────                       ─────────                       │   │
│  │  Mengukur KEKUATAN               Memodelkan HUBUNGAN            │   │
│  │  dan ARAH hubungan               untuk PREDIKSI                 │   │
│  │                                                                  │   │
│  │  "Seberapa kuat X dan Y          "Jika X berubah, berapa       │   │
│  │   berhubungan?"                   Y berubah?"                   │   │
│  │                                                                  │   │
│  │  Simetris: r(X,Y) = r(Y,X)       Tidak simetris: Y = f(X)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS VARIABEL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  X = Variabel INDEPENDEN (prediktor, explanatory)              │   │
│  │  Y = Variabel DEPENDEN (respons, outcome)                      │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • X = jam belajar, Y = nilai ujian                            │   │
│  │  • X = tinggi badan, Y = berat badan                           │   │
│  │  • X = pengeluaran iklan, Y = penjualan                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Scatter Plot

```
SCATTER PLOT (DIAGRAM PENCAR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Grafik yang menampilkan pasangan data (x, y) sebagai titik-titik      │
│  pada bidang koordinat                                                  │
│                                                                         │
│  POLA HUBUNGAN:                                                         │
│                                                                         │
│  1. KORELASI POSITIF          2. KORELASI NEGATIF                      │
│     Y │         ●●●              Y │ ●●●                               │
│       │       ●●●                  │   ●●●                             │
│       │     ●●●                    │     ●●●                           │
│       │   ●●●                      │       ●●●                         │
│       │ ●●●                        │         ●●●                       │
│       └──────────── X              └──────────── X                     │
│     X ↑ → Y ↑                    X ↑ → Y ↓                            │
│                                                                         │
│  3. TIDAK ADA KORELASI        4. HUBUNGAN NON-LINEAR                   │
│     Y │   ●   ●   ●              Y │       ●●●                         │
│       │ ●   ●   ●   ●            │     ●●     ●●                      │
│       │   ●   ●   ●              │   ●●         ●●                    │
│       │ ●   ●   ●   ●            │ ●●             ●●                  │
│       │   ●   ●   ●              │●                 ●                  │
│       └──────────── X            └──────────── X                       │
│     Tidak ada pola               Korelasi linear ≈ 0                   │
│                                  tapi ada hubungan!                    │
│                                                                         │
│  INFORMASI DARI SCATTER PLOT:                                          │
│  • Arah hubungan (positif/negatif)                                     │
│  • Kekuatan hubungan (titik-titik rapat/tersebar)                     │
│  • Bentuk hubungan (linear/non-linear)                                 │
│  • Outlier (titik yang menyimpang jauh)                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Korelasi Pearson

### 3.1 Definisi dan Rumus

```
KOEFISIEN KORELASI PEARSON (r)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Ukuran KEKUATAN dan ARAH hubungan LINEAR antara dua variabel         │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              Σ(xᵢ - x̄)(yᵢ - ȳ)                                  │   │
│  │     r = ─────────────────────────────                            │   │
│  │         √[Σ(xᵢ - x̄)²] √[Σ(yᵢ - ȳ)²]                            │   │
│  │                                                                  │   │
│  │     Atau dalam bentuk kovarians:                                 │   │
│  │                                                                  │   │
│  │              Cov(X, Y)        Sxy                                │   │
│  │     r = ──────────────── = ─────────                             │   │
│  │           Sx × Sy          Sx × Sy                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RUMUS KOMPUTASI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              n(Σxy) - (Σx)(Σy)                                   │   │
│  │     r = ─────────────────────────────────────                    │   │
│  │         √[n(Σx²)-(Σx)²] × √[n(Σy²)-(Σy)²]                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT KORELASI PEARSON:                                                │
│  • -1 ≤ r ≤ 1                                                          │
│  • r > 0: korelasi positif                                             │
│  • r < 0: korelasi negatif                                             │
│  • r = 0: tidak ada korelasi linear                                    │
│  • Simetris: r(X,Y) = r(Y,X)                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Interpretasi Korelasi

```
INTERPRETASI KOEFISIEN KORELASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SKALA INTERPRETASI:                                                    │
│  ┌────────────────────┬────────────────────────────────────┐           │
│  │     |r|            │     Interpretasi                   │           │
│  ├────────────────────┼────────────────────────────────────┤           │
│  │   0.00 - 0.19      │     Sangat lemah / tidak ada      │           │
│  │   0.20 - 0.39      │     Lemah                          │           │
│  │   0.40 - 0.59      │     Sedang                         │           │
│  │   0.60 - 0.79      │     Kuat                           │           │
│  │   0.80 - 1.00      │     Sangat kuat                    │           │
│  └────────────────────┴────────────────────────────────────┘           │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│  r = -1.0        r = -0.7        r = 0          r = 0.7         r = 1.0│
│   ●●●             ●●              ●●●●           ●●              ●●●  │
│     ●●●         ●●●●            ●●●●●●           ●●●●           ●●●   │
│       ●●●         ●●●●          ●●●●●●             ●●●●       ●●●     │
│         ●●●         ●●●●      ●●●●●●●                ●●●●   ●●●       │
│           ●●●         ●●●●                              ●●●●●●        │
│  Perfect     Kuat          Tidak ada        Kuat      Perfect         │
│  Negative    Negative      korelasi       Positive    Positive        │
│                                                                         │
│  CATATAN PENTING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  KORELASI ≠ KAUSALITAS                                         │   │
│  │                                                                  │   │
│  │  • r tinggi tidak berarti X MENYEBABKAN Y                      │   │
│  │  • Mungkin ada variabel ketiga yang mempengaruhi keduanya      │   │
│  │  • Korelasi hanya mengukur HUBUNGAN, bukan SEBAB-AKIBAT       │   │
│  │                                                                  │   │
│  │  Contoh: Ada korelasi antara penjualan es krim dan kematian    │   │
│  │  akibat tenggelam. Bukan berarti es krim menyebabkan           │   │
│  │  tenggelam! (Faktor ketiga: cuaca panas)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Contoh Perhitungan Korelasi

```
CONTOH: MENGHITUNG KORELASI PEARSON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA: Jam belajar (X) dan Nilai ujian (Y)                             │
│  ┌────┬───────┬───────┬───────┬───────┬───────┐                        │
│  │  i │   x   │   y   │  x²   │  y²   │  xy   │                        │
│  ├────┼───────┼───────┼───────┼───────┼───────┤                        │
│  │  1 │   2   │  65   │   4   │ 4225  │  130  │                        │
│  │  2 │   3   │  70   │   9   │ 4900  │  210  │                        │
│  │  3 │   4   │  72   │  16   │ 5184  │  288  │                        │
│  │  4 │   5   │  80   │  25   │ 6400  │  400  │                        │
│  │  5 │   6   │  85   │  36   │ 7225  │  510  │                        │
│  ├────┼───────┼───────┼───────┼───────┼───────┤                        │
│  │  Σ │  20   │ 372   │  90   │27934  │ 1538  │                        │
│  └────┴───────┴───────┴───────┴───────┴───────┘                        │
│                                                                         │
│  n = 5                                                                  │
│                                                                         │
│  PERHITUNGAN:                                                           │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  Pembilang:                                                             │
│  n(Σxy) - (Σx)(Σy) = 5(1538) - (20)(372)                               │
│                    = 7690 - 7440                                        │
│                    = 250                                                │
│                                                                         │
│  Penyebut:                                                              │
│  √[n(Σx²)-(Σx)²] = √[5(90) - (20)²] = √[450 - 400] = √50 = 7.07       │
│  √[n(Σy²)-(Σy)²] = √[5(27934) - (372)²]                                │
│                  = √[139670 - 138384] = √1286 = 35.86                  │
│                                                                         │
│  HASIL:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │          250                                                    │   │
│  │  r = ─────────────── = 0.986                                    │   │
│  │       7.07 × 35.86                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  r = 0.986 → Korelasi positif SANGAT KUAT                              │
│  Semakin banyak jam belajar, semakin tinggi nilai ujian               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Regresi Linear Sederhana

### 4.1 Model Regresi

```
MODEL REGRESI LINEAR SEDERHANA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERSAMAAN GARIS REGRESI:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Ŷ = a + bX                                                  │   │
│  │                                                                  │   │
│  │  atau                                                            │   │
│  │                                                                  │   │
│  │     Ŷ = b₀ + b₁X                                                │   │
│  │                                                                  │   │
│  │  dimana:                                                         │   │
│  │  Ŷ = nilai Y yang diprediksi                                    │   │
│  │  a atau b₀ = intercept (nilai Y saat X = 0)                     │   │
│  │  b atau b₁ = slope (kemiringan garis)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI SLOPE (b):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  b menunjukkan PERUBAHAN rata-rata Y untuk setiap               │   │
│  │  peningkatan SATU UNIT X                                        │   │
│  │                                                                  │   │
│  │  • b > 0: hubungan positif (garis naik)                        │   │
│  │  • b < 0: hubungan negatif (garis turun)                       │   │
│  │  • b = 0: tidak ada hubungan linear                            │   │
│  │                                                                  │   │
│  │  Contoh: Ŷ = 50 + 5X                                            │   │
│  │  Setiap tambahan 1 jam belajar, nilai naik 5 poin              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│       Y │                      ●                                       │
│         │                   ●                                          │
│         │                ● ╱                                           │
│         │             ● ╱                                              │
│         │          ● ╱   Garis regresi                                 │
│         │       ●  ╱     Ŷ = a + bX                                    │
│       a ├──────●╱                                                      │
│         │     ╱                                                        │
│         └────╱──────────────────── X                                   │
│            0                                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Rumus Koefisien Regresi

```
RUMUS KOEFISIEN REGRESI (LEAST SQUARES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE KUADRAT TERKECIL (Least Squares):                              │
│  Mencari garis yang meminimalkan jumlah kuadrat residual               │
│  (selisih antara Y aktual dan Ŷ prediksi)                              │
│                                                                         │
│  RUMUS SLOPE (b₁):                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         Σ(xᵢ - x̄)(yᵢ - ȳ)       n(Σxy) - (Σx)(Σy)              │   │
│  │  b₁ = ───────────────────── = ─────────────────────              │   │
│  │           Σ(xᵢ - x̄)²            n(Σx²) - (Σx)²                  │   │
│  │                                                                  │   │
│  │                    Sxy                                           │   │
│  │     atau  b₁ = ─────────                                         │   │
│  │                    Sxx                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RUMUS INTERCEPT (b₀):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     b₀ = ȳ - b₁x̄                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN:                                                               │
│  • Garis regresi SELALU melewati titik (x̄, ȳ)                         │
│  • b₁ = r × (Sy/Sx) → hubungan dengan korelasi                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Contoh Perhitungan Regresi

```
CONTOH: MENGHITUNG REGRESI LINEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Menggunakan data dari contoh korelasi sebelumnya:                     │
│  n = 5, Σx = 20, Σy = 372, Σx² = 90, Σxy = 1538                        │
│                                                                         │
│  LANGKAH 1: Hitung rata-rata                                           │
│  x̄ = 20/5 = 4                                                          │
│  ȳ = 372/5 = 74.4                                                       │
│                                                                         │
│  LANGKAH 2: Hitung slope (b₁)                                           │
│  ─────────────────────────────────────────────────────────────────     │
│         n(Σxy) - (Σx)(Σy)       5(1538) - (20)(372)                    │
│  b₁ = ───────────────────── = ─────────────────────                    │
│         n(Σx²) - (Σx)²          5(90) - (20)²                          │
│                                                                         │
│         7690 - 7440       250                                           │
│     = ───────────────  = ────── = 5                                    │
│         450 - 400          50                                           │
│                                                                         │
│  LANGKAH 3: Hitung intercept (b₀)                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  b₀ = ȳ - b₁x̄ = 74.4 - 5(4) = 74.4 - 20 = 54.4                        │
│                                                                         │
│  PERSAMAAN REGRESI:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Ŷ = 54.4 + 5X                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • Jika jam belajar = 0, nilai prediksi = 54.4                         │
│  • Setiap tambahan 1 jam belajar, nilai naik 5 poin                   │
│                                                                         │
│  PREDIKSI:                                                              │
│  Jika X = 7 jam, Ŷ = 54.4 + 5(7) = 54.4 + 35 = 89.4                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Koefisien Determinasi (R²)

```
KOEFISIEN DETERMINASI (R²)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Proporsi variabilitas Y yang dapat DIJELASKAN oleh hubungan          │
│  linear dengan X                                                        │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     R² = r²    (untuk regresi sederhana)                        │   │
│  │                                                                  │   │
│  │           SSR         SSE                                        │   │
│  │     R² = ───── = 1 - ─────                                       │   │
│  │           SST         SST                                        │   │
│  │                                                                  │   │
│  │  dimana:                                                         │   │
│  │  SST = Σ(yᵢ - ȳ)²     (Total Sum of Squares)                    │   │
│  │  SSR = Σ(Ŷᵢ - ȳ)²     (Regression Sum of Squares)               │   │
│  │  SSE = Σ(yᵢ - Ŷᵢ)²   (Error/Residual Sum of Squares)           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEKOMPOSISI VARIABILITAS:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     SST = SSR + SSE                                              │   │
│  │     ───   ───   ───                                              │   │
│  │     Total = Explained + Unexplained                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • 0 ≤ R² ≤ 1                                                          │
│  • R² = 0.85 berarti 85% variabilitas Y dijelaskan oleh X             │
│  • Sisa 15% disebabkan faktor lain (tidak tercakup model)             │
│                                                                         │
│  CONTOH:                                                                │
│  r = 0.986                                                              │
│  R² = (0.986)² = 0.972                                                  │
│  → 97.2% variasi nilai ujian dapat dijelaskan oleh jam belajar        │
│                                                                         │
│  VISUALISASI:                                                           │
│  ┌───────────────────────────────────────────────────────┐             │
│  │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░████████│             │
│  │◄──────────── R² = 97.2% ──────────────►│◄── 2.8% ──►│             │
│  │        Dijelaskan oleh X               │ Tidak       │             │
│  │                                         │ dijelaskan  │             │
│  └───────────────────────────────────────────────────────┘             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Residual dan Asumsi Regresi

```
ANALISIS RESIDUAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI RESIDUAL:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     eᵢ = yᵢ - Ŷᵢ = nilai aktual - nilai prediksi               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│       Y │          ●  ← y aktual                                       │
│         │        ╱ │                                                   │
│         │      ╱   │ residual = y - Ŷ                                 │
│         │    ╱     ↓                                                   │
│         │  ╱ ──────● ← Ŷ prediksi                                      │
│         │╱                                                             │
│         └───────────────────── X                                       │
│                                                                         │
│  ASUMSI REGRESI LINEAR:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. LINEARITAS                                                  │   │
│  │     Hubungan antara X dan Y adalah linear                       │   │
│  │                                                                  │   │
│  │  2. INDEPENDENSI                                                │   │
│  │     Residual independen satu sama lain                          │   │
│  │                                                                  │   │
│  │  3. HOMOSKEDASTISITAS                                           │   │
│  │     Varians residual konstan untuk semua nilai X               │   │
│  │                                                                  │   │
│  │  4. NORMALITAS                                                  │   │
│  │     Residual berdistribusi normal                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PLOT RESIDUAL YANG BAIK:                                              │
│                                                                         │
│    Residual │    ●      ●                                              │
│           0 ├────────●──────●─────────                                 │
│             │  ●        ●      ●                                       │
│             └──────────────────────── Ŷ                               │
│             Tersebar acak di sekitar 0                                 │
│                                                                         │
│  PLOT RESIDUAL BERMASALAH:                                             │
│                                                                         │
│    Residual │●  ●                   ●  ●                               │
│           0 ├────────●────●───────────────                             │
│             │       ●●●●●                                              │
│             └──────────────────────── Ŷ                               │
│             Pola U → hubungan non-linear                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Uji Signifikansi Regresi

```
UJI HIPOTESIS UNTUK REGRESI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. UJI SIGNIFIKANSI SLOPE (β₁)                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  H₀: β₁ = 0 (tidak ada hubungan linear)                                 │
│  H₁: β₁ ≠ 0 (ada hubungan linear)                                       │
│                                                                         │
│  STATISTIK UJI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           b₁                       Se                            │   │
│  │     t = ──────     dimana  Sb₁ = ──────────                      │   │
│  │          Sb₁                     √Σ(xᵢ-x̄)²                      │   │
│  │                                                                  │   │
│  │         _______________                                          │   │
│  │        ╱ Σ(yᵢ - Ŷᵢ)²                                             │   │
│  │  Se = ╱  ─────────────   (Standard Error of Estimate)           │   │
│  │     ╲╱       n - 2                                               │   │
│  │                                                                  │   │
│  │     df = n - 2                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEPUTUSAN:                                                             │
│  • Tolak H₀ jika |t| > t_{α/2, n-2}                                     │
│  • Atau tolak H₀ jika p-value < α                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  2. UJI SIGNIFIKANSI KORELASI (ρ)                                       │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  H₀: ρ = 0     H₁: ρ ≠ 0                                               │
│                                                                         │
│  STATISTIK UJI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │              r√(n-2)                                             │   │
│  │     t = ───────────────    df = n - 2                           │   │
│  │           √(1 - r²)                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Prediksi dengan Regresi

```
PREDIKSI MENGGUNAKAN MODEL REGRESI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS PREDIKSI:                                                        │
│                                                                         │
│  1. ESTIMASI MEAN (Confidence Interval for E(Y|X))                     │
│     Mengestimasi RATA-RATA Y untuk nilai X tertentu                   │
│                                                                         │
│  2. PREDIKSI INDIVIDUAL (Prediction Interval)                          │
│     Memprediksi NILAI Y individual untuk nilai X tertentu             │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Confidence Interval (untuk mean):                              │   │
│  │                        ____________________                      │   │
│  │                       ╱ 1    (x₀ - x̄)²                          │   │
│  │  Ŷ ± t_{α/2} × Se × ╱  ── + ─────────────                       │   │
│  │                   ╲╱   n    Σ(xᵢ - x̄)²                          │   │
│  │                                                                  │   │
│  │  Prediction Interval (untuk individual):                        │   │
│  │                        ________________________                  │   │
│  │                       ╱      1    (x₀ - x̄)²                      │   │
│  │  Ŷ ± t_{α/2} × Se × ╱  1 + ── + ─────────────                   │   │
│  │                   ╲╱       n    Σ(xᵢ - x̄)²                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN:                                                               │
│  • Prediction interval LEBIH LEBAR dari Confidence interval           │
│  • Interval paling sempit saat x₀ = x̄                                  │
│  • Semakin jauh x₀ dari x̄, interval semakin lebar                     │
│                                                                         │
│  VISUALISASI:                                                           │
│       Y │            ╱  Prediction Interval (lebar)                    │
│         │          ╱  ╱  Confidence Interval (sempit)                  │
│         │        ╱  ╱╱╲╲                                               │
│         │      ╱  ╱╱    ╲╲                                             │
│         │    ╱  ╱╱        ╲╲                                           │
│         │  ╱  ╱╱  Garis     ╲╲                                         │
│         │╱  ╱╱   Regresi      ╲╲                                       │
│         └──────────────────────── X                                    │
│               x̄                                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. KORELASI                                                            │
│     • Mengukur kekuatan dan arah hubungan LINEAR                       │
│     • Koefisien Pearson: -1 ≤ r ≤ 1                                    │
│     • r = ±1: korelasi sempurna                                        │
│     • r = 0: tidak ada korelasi linear                                 │
│     • KORELASI ≠ KAUSALITAS                                            │
│                                                                         │
│  2. REGRESI LINEAR SEDERHANA                                            │
│     • Persamaan: Ŷ = b₀ + b₁X                                          │
│     • b₁ (slope): perubahan Y per unit X                               │
│     • b₀ (intercept): nilai Y saat X = 0                               │
│     • Metode: Least Squares (minimkan SSE)                             │
│                                                                         │
│  3. KOEFISIEN DETERMINASI (R²)                                          │
│     • R² = r² (untuk regresi sederhana)                                │
│     • 0 ≤ R² ≤ 1                                                        │
│     • Proporsi variabilitas Y yang dijelaskan oleh X                   │
│                                                                         │
│  4. RESIDUAL                                                            │
│     • eᵢ = yᵢ - Ŷᵢ                                                      │
│     • Asumsi: linear, independen, homoskedastis, normal               │
│                                                                         │
│  5. UJI SIGNIFIKANSI                                                    │
│     • H₀: β₁ = 0 vs H₁: β₁ ≠ 0                                         │
│     • Gunakan uji t dengan df = n - 2                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Data berikut menunjukkan pengeluaran iklan (X, juta Rp) dan
   penjualan (Y, juta Rp):
   
   X: 2, 4, 6, 8, 10
   Y: 50, 65, 75, 90, 100
   
   a. Gambar scatter plot
   b. Hitung koefisien korelasi Pearson
   c. Tentukan persamaan regresi
   d. Hitung R² dan interpretasikan
   e. Prediksi penjualan jika pengeluaran iklan = 7 juta

2. Korelasi antara tinggi dan berat badan r = 0.75.
   a. Interpretasikan nilai korelasi ini
   b. Berapa R²? Apa artinya?
   c. Apakah tinggi badan MENYEBABKAN berat badan tertentu?

3. Dari data 20 mahasiswa, diperoleh:
   x̄ = 5 (jam belajar), ȳ = 70 (nilai), 
   Sxy = 80, Sxx = 40, Syy = 500
   
   a. Hitung koefisien korelasi
   b. Tentukan persamaan regresi
   c. Hitung R²

4. Jelaskan perbedaan antara Confidence Interval dan Prediction
   Interval dalam konteks regresi.

5. Mengapa korelasi tinggi tidak selalu berarti ada hubungan
   sebab-akibat? Berikan contoh.
```

---

## 11. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Devore, J. L. (2015). *Probability and Statistics*. Cengage Learning.
3. Montgomery, D. C. (2017). *Applied Statistics*. Wiley.
4. Kutner, M. H. (2005). *Applied Linear Statistical Models*. McGraw-Hill.

---

## 12. Penutup

```
PENUTUP MATA KULIAH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SELAMAT! Anda telah menyelesaikan mata kuliah                         │
│  STATISTIKA DAN PROBABILITAS                                           │
│                                                                         │
│  MATERI YANG TELAH DIPELAJARI:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  01. Pengantar Statistika                                       │   │
│  │  02. Statistik Deskriptif                                       │   │
│  │  03. Ukuran Penyebaran                                          │   │
│  │  04. Visualisasi Data                                           │   │
│  │  05. Probabilitas Dasar                                         │   │
│  │  06. Distribusi Probabilitas Diskrit                            │   │
│  │  07. Distribusi Probabilitas Kontinu                            │   │
│  │  08. Sampling dan Distribusi Sampling                           │   │
│  │  09. Pengujian Hipotesis                                        │   │
│  │  10. Korelasi dan Regresi Linear                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEMAMPUAN YANG DIKUASAI:                                               │
│  ✓ Mengumpulkan dan mengorganisir data                                 │
│  ✓ Menghitung ukuran pemusatan dan penyebaran                          │
│  ✓ Memvisualisasikan data secara efektif                               │
│  ✓ Menghitung probabilitas kejadian                                    │
│  ✓ Menggunakan berbagai distribusi probabilitas                        │
│  ✓ Memahami konsep sampling dan estimasi                               │
│  ✓ Melakukan pengujian hipotesis                                       │
│  ✓ Menganalisis hubungan antar variabel                                │
│                                                                         │
│  "Statistik adalah grammar of science"                                 │
│                           - Karl Pearson                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
