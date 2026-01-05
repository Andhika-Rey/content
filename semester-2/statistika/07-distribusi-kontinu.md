# Distribusi Probabilitas Kontinu
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** distribusi kontinu, distribusi normal, z-score, distribusi uniform, standarisasi

---

## 1. Pendahuluan

```
DISTRIBUSI PROBABILITAS KONTINU

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Variabel Acak KONTINU memiliki nilai yang TIDAK TERHITUNG            │
│  (uncountable) dalam suatu interval.                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PERBEDAAN DISKRIT vs KONTINU:                                         │
│  ┌─────────────────────────┬───────────────────────────────────────┐   │
│  │       DISKRIT           │           KONTINU                     │   │
│  ├─────────────────────────┼───────────────────────────────────────┤   │
│  │ Nilai: 0, 1, 2, 3, ...  │ Nilai: semua angka dalam interval    │   │
│  │ P(X = x) bisa > 0       │ P(X = x) = 0 untuk nilai tunggal     │   │
│  │ Jumlah probabilitas = 1 │ Luas di bawah kurva = 1              │   │
│  │ PMF: f(x)               │ PDF: f(x) (densitas)                 │   │
│  │ Contoh: jumlah anak     │ Contoh: tinggi, berat, waktu         │   │
│  └─────────────────────────┴───────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DISTRIBUSI YANG DIPELAJARI:                                           │
│                                                                         │
│  ┌───────────────────────┐    ┌───────────────────────┐               │
│  │   DISTRIBUSI          │    │   DISTRIBUSI          │               │
│  │   UNIFORM             │    │   NORMAL              │               │
│  │                       │    │   (Gaussian)          │               │
│  │   Semua nilai sama    │    │   Kurva lonceng       │               │
│  │   kemungkinannya      │    │   "Bell curve"        │               │
│  └───────────────────────┘    └───────────────────────┘               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Fungsi Densitas Probabilitas (PDF)

### 2.1 Definisi PDF

```
FUNGSI DENSITAS PROBABILITAS (PDF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk variabel acak kontinu X:                                        │
│                                                                         │
│  • f(x) disebut PDF (Probability Density Function)                    │
│  • f(x) ≥ 0 untuk semua x                                             │
│  • Total luas di bawah kurva = 1                                       │
│                                                                         │
│  PROBABILITAS = LUAS DI BAWAH KURVA:                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     P(a ≤ X ≤ b) = ∫[a→b] f(x) dx = luas antara a dan b        │   │
│  │                                                                  │   │
│  │                    f(x)                                          │   │
│  │                     ╱╲                                           │   │
│  │                    ╱  ╲                                          │   │
│  │                   ╱████╲                                         │   │
│  │                  ╱██████╲                                        │   │
│  │          ───────╱████████╲───────                               │   │
│  │                 │    │    │                                      │   │
│  │                 a    ↑    b                                      │   │
│  │                  P(a≤X≤b)                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENTING:                                                              │
│  • P(X = a) = 0 (probabilitas titik tunggal = 0)                      │
│  • P(a ≤ X ≤ b) = P(a < X < b) = P(a ≤ X < b) = P(a < X ≤ b)         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 CDF untuk Variabel Kontinu

```
FUNGSI DISTRIBUSI KUMULATIF (CDF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     F(x) = P(X ≤ x) = ∫[-∞→x] f(t) dt                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT:                                                                │
│  • F(-∞) = 0                                                          │
│  • F(+∞) = 1                                                          │
│  • F(x) tidak pernah turun (non-decreasing)                          │
│                                                                         │
│  HUBUNGAN PDF DAN CDF:                                                 │
│  • CDF = integral PDF                                                  │
│  • PDF = turunan CDF   →   f(x) = F'(x)                               │
│                                                                         │
│  MENGHITUNG PROBABILITAS DENGAN CDF:                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  P(X ≤ a) = F(a)                                               │   │
│  │  P(X > a) = 1 - F(a)                                           │   │
│  │  P(a < X ≤ b) = F(b) - F(a)                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Distribusi Uniform Kontinu

### 3.1 Definisi dan Rumus

```
DISTRIBUSI UNIFORM KONTINU

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Distribusi dimana semua nilai dalam interval [a, b] memiliki         │
│  KEMUNGKINAN YANG SAMA.                                                │
│                                                                         │
│  NOTASI: X ~ Uniform(a, b)                                             │
│                                                                         │
│  PDF:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ⎧  1                                               │   │
│  │     f(x) = ⎨ ─────    untuk a ≤ x ≤ b                         │   │
│  │              ⎩ b - a                                            │   │
│  │              ⎧  0      untuk x < a atau x > b                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GRAFIK:                                                               │
│        f(x)                                                             │
│          │                                                              │
│    1/(b-a)├──────────────────────                                       │
│          │  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│                                          │
│          │  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│                                          │
│          │  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│                                          │
│        0 └──┴───────────────┴────                                       │
│             a               b                                           │
│                                                                         │
│  Luas = (b-a) × 1/(b-a) = 1 ✓                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Nilai Harapan dan Varians

```
NILAI HARAPAN DAN VARIANS UNIFORM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │            a + b                                                │   │
│  │     E(X) = ─────   (titik tengah interval)                     │   │
│  │              2                                                  │   │
│  │                                                                  │   │
│  │              (b - a)²                                           │   │
│  │     Var(X) = ─────────                                          │   │
│  │                 12                                              │   │
│  │                                                                  │   │
│  │              b - a                                              │   │
│  │     σ = ───────────                                             │   │
│  │             √12                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  X ~ Uniform(0, 10)                                                    │
│                                                                         │
│  E(X) = (0 + 10)/2 = 5                                                 │
│  Var(X) = (10-0)²/12 = 100/12 ≈ 8.33                                   │
│  σ = 10/√12 ≈ 2.89                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Contoh Perhitungan

```
CONTOH: DISTRIBUSI UNIFORM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                 │
│  Bus kota lewat setiap 15 menit. Jika seseorang datang ke halte       │
│  secara acak, berapa probabilitas ia menunggu:                         │
│                                                                         │
│  X = waktu tunggu ~ Uniform(0, 15)                                     │
│  f(x) = 1/15 untuk 0 ≤ x ≤ 15                                         │
│                                                                         │
│  1. Kurang dari 5 menit?                                               │
│     P(X < 5) = (5 - 0) × (1/15) = 5/15 = 1/3 ≈ 33.3%                  │
│                                                                         │
│  2. Antara 3 dan 7 menit?                                              │
│     P(3 < X < 7) = (7 - 3) × (1/15) = 4/15 ≈ 26.7%                    │
│                                                                         │
│  3. Lebih dari 10 menit?                                               │
│     P(X > 10) = (15 - 10) × (1/15) = 5/15 = 1/3 ≈ 33.3%               │
│                                                                         │
│  4. Rata-rata waktu tunggu?                                            │
│     E(X) = (0 + 15)/2 = 7.5 menit                                      │
│                                                                         │
│  GRAFIK:                                                               │
│       f(x)                                                              │
│         │                                                               │
│    1/15 ├─────────────────────────────                                 │
│         │  │▓▓▓│░░░░░░░│▓▓▓▓▓│                                         │
│       0 └──┴───┴───────┴─────┴────                                      │
│            0   5       10    15                                         │
│            ◄P1►        ◄─P3─►                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Distribusi Normal

### 4.1 Definisi Distribusi Normal

```
DISTRIBUSI NORMAL (GAUSSIAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Distribusi Normal adalah distribusi PALING PENTING dalam statistik.  │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Kurva berbentuk LONCENG (bell curve)                        │   │
│  │  • SIMETRIS terhadap mean (μ)                                  │   │
│  │  • Mean = Median = Modus = μ                                   │   │
│  │  • Ekor memanjang ke -∞ dan +∞ (asimtotik)                     │   │
│  │  • Total luas di bawah kurva = 1                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI: X ~ N(μ, σ²) atau X ~ Normal(μ, σ)                           │
│                                                                         │
│  PDF:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │               1           -(x-μ)²/(2σ²)                        │   │
│  │     f(x) = ─────── × e                                         │   │
│  │            σ√(2π)                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARAMETER:                                                            │
│  • μ (mean): menentukan LOKASI/PUSAT kurva                            │
│  • σ (standar deviasi): menentukan LEBAR/PENYEBARAN kurva            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Bentuk Kurva Normal

```
PENGARUH PARAMETER μ DAN σ

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PENGARUH μ (MEAN): Menggeser kurva ke kiri/kanan                     │
│                                                                         │
│        │       ╱╲                                                       │
│        │      ╱  ╲          ╱╲                                         │
│        │     ╱    ╲        ╱  ╲                                        │
│        │    ╱      ╲      ╱    ╲                                       │
│        └───╱────────╲────╱──────╲────                                  │
│           μ₁=0      │  μ₂=5                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  PENGARUH σ (STD DEV): Mengubah lebar kurva                           │
│                                                                         │
│        │       ╱╲  σ kecil (tinggi, sempit)                            │
│        │      ╱  ╲                                                      │
│        │     ╱ ╱╲ ╲  σ besar (pendek, lebar)                           │
│        │    ╱ ╱  ╲ ╲                                                   │
│        │   ╱ ╱    ╲ ╲                                                  │
│        └──╱─╱──────╲─╲───                                              │
│            μ                                                            │
│                                                                         │
│  σ kecil → data TERPUSAT (homogen)                                    │
│  σ besar → data TERSEBAR (heterogen)                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Aturan Empiris (68-95-99.7)

```
ATURAN EMPIRIS DISTRIBUSI NORMAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                               ╱╲                                        │
│                              ╱  ╲                                       │
│                             ╱    ╲                                      │
│                            ╱      ╲                                     │
│                           ╱        ╲                                    │
│                          ╱          ╲                                   │
│                ─────────╱────────────╲─────────                        │
│                ◄─────────── 68% ───────────►                           │
│            ◄─────────────── 95% ───────────────►                       │
│         ◄───────────────── 99.7% ─────────────────►                    │
│                                                                         │
│                μ-3σ  μ-2σ  μ-σ   μ   μ+σ  μ+2σ  μ+3σ                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  PERSENTASE DATA:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • 68.27% data dalam μ ± 1σ                                    │   │
│  │  • 95.45% data dalam μ ± 2σ                                    │   │
│  │  • 99.73% data dalam μ ± 3σ                                    │   │
│  │                                                                  │   │
│  │  • P(X < μ) = P(X > μ) = 50% (simetri)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  IQ ~ N(100, 15²)                                                      │
│  • 68% orang memiliki IQ antara 85 - 115                              │
│  • 95% orang memiliki IQ antara 70 - 130                              │
│  • 99.7% orang memiliki IQ antara 55 - 145                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Distribusi Normal Standar

### 5.1 Definisi Z-Score

```
DISTRIBUSI NORMAL STANDAR DAN Z-SCORE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DISTRIBUSI NORMAL STANDAR:                                            │
│  Normal dengan μ = 0 dan σ = 1                                         │
│  Notasi: Z ~ N(0, 1)                                                   │
│                                                                         │
│  Z-SCORE (STANDARISASI):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         X - μ                                                   │   │
│  │     Z = ─────                                                   │   │
│  │           σ                                                     │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  X = nilai asli                                                 │   │
│  │  μ = mean populasi                                              │   │
│  │  σ = standar deviasi populasi                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI Z-SCORE:                                                 │
│  • Z = 0    → X tepat di mean                                         │
│  • Z = 1    → X 1 standar deviasi di ATAS mean                        │
│  • Z = -2   → X 2 standar deviasi di BAWAH mean                       │
│                                                                         │
│  TRANSFORMASI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     X ~ N(μ, σ²)  ──standarisasi──►  Z ~ N(0, 1)               │   │
│  │                                                                  │   │
│  │     X = μ + Z·σ   ──desandarisasi──►  dari Z kembali ke X     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Tabel Z (Normal Standar)

```
CARA MENGGUNAKAN TABEL Z

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tabel Z memberikan P(Z < z) = luas di KIRI nilai z                   │
│                                                                         │
│  CONTOH TABEL (sebagian):                                              │
│  ┌──────┬────────┬────────┬────────┬────────┬────────┐                │
│  │  z   │  .00   │  .01   │  .02   │  .03   │  .04   │                │
│  ├──────┼────────┼────────┼────────┼────────┼────────┤                │
│  │  0.0 │ .5000  │ .5040  │ .5080  │ .5120  │ .5160  │                │
│  │  0.5 │ .6915  │ .6950  │ .6985  │ .7019  │ .7054  │                │
│  │  1.0 │ .8413  │ .8438  │ .8461  │ .8485  │ .8508  │                │
│  │  1.5 │ .9332  │ .9345  │ .9357  │ .9370  │ .9382  │                │
│  │  2.0 │ .9772  │ .9778  │ .9783  │ .9788  │ .9793  │                │
│  └──────┴────────┴────────┴────────┴────────┴────────┘                │
│                                                                         │
│  CARA BACA:                                                            │
│  • P(Z < 1.00) = 0.8413                                               │
│  • P(Z < 1.5) = 0.9332                                                 │
│  • P(Z < 1.96) ≈ 0.975                                                │
│                                                                         │
│  UNTUK Z NEGATIF:                                                      │
│  • Gunakan simetri: P(Z < -z) = 1 - P(Z < z)                         │
│  • P(Z < -1) = 1 - P(Z < 1) = 1 - 0.8413 = 0.1587                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Menghitung Probabilitas Normal

```
MENGHITUNG PROBABILITAS DISTRIBUSI NORMAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH:                                                              │
│  1. Konversi X ke Z menggunakan: Z = (X - μ) / σ                      │
│  2. Gunakan tabel Z atau kalkulator                                    │
│  3. Hitung probabilitas yang diminta                                   │
│                                                                         │
│  TIPE PROBABILITAS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  P(X < a)                 P(X > a)                              │   │
│  │  ┌──────────────┐        ┌──────────────┐                      │   │
│  │  │▓▓▓▓▓▓        │        │        ▓▓▓▓▓▓│                      │   │
│  │  │▓▓▓▓▓▓╱╲      │        │      ╱╲▓▓▓▓▓▓│                      │   │
│  │  ├─────╱──╲─────┤        ├─────╱──╲─────┤                      │   │
│  │        a                        a                               │   │
│  │  = P(Z < z_a)            = 1 - P(Z < z_a)                       │   │
│  │                                                                  │   │
│  │  P(a < X < b)                                                   │   │
│  │  ┌──────────────┐                                               │   │
│  │  │    ▓▓▓▓▓     │                                               │   │
│  │  │   ╱▓▓▓▓╲     │                                               │   │
│  │  ├──╱──────╲────┤                                               │   │
│  │      a    b                                                      │   │
│  │  = P(Z < z_b) - P(Z < z_a)                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh Perhitungan Normal

### 6.1 Contoh Lengkap

```
CONTOH: DISTRIBUSI NORMAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                 │
│  Tinggi mahasiswa ~ N(170 cm, 6² cm²)                                  │
│  μ = 170 cm, σ = 6 cm                                                  │
│                                                                         │
│  1. P(tinggi < 176 cm)?                                                │
│                                                                         │
│     Z = (176 - 170) / 6 = 6/6 = 1                                      │
│     P(X < 176) = P(Z < 1) = 0.8413 = 84.13%                           │
│                                                                         │
│  2. P(tinggi > 180 cm)?                                                │
│                                                                         │
│     Z = (180 - 170) / 6 = 10/6 ≈ 1.67                                  │
│     P(X > 180) = 1 - P(Z < 1.67)                                       │
│                = 1 - 0.9525                                             │
│                = 0.0475 = 4.75%                                         │
│                                                                         │
│  3. P(160 < tinggi < 175)?                                             │
│                                                                         │
│     Z₁ = (160 - 170) / 6 = -10/6 ≈ -1.67                              │
│     Z₂ = (175 - 170) / 6 = 5/6 ≈ 0.83                                 │
│                                                                         │
│     P(-1.67 < Z < 0.83) = P(Z < 0.83) - P(Z < -1.67)                  │
│                        = 0.7967 - 0.0475                               │
│                        = 0.7492 = 74.92%                               │
│                                                                         │
│  4. Berapa tinggi yang memisahkan 10% mahasiswa tertinggi?            │
│     (Cari X sehingga P(X > x) = 0.10)                                  │
│                                                                         │
│     P(X > x) = 0.10  →  P(X < x) = 0.90                               │
│     Cari z di tabel: P(Z < z) = 0.90 → z ≈ 1.28                       │
│     X = μ + z·σ = 170 + 1.28 × 6 = 177.68 cm                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Nilai Z Penting

```
NILAI Z YANG SERING DIGUNAKAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │     z     │   P(Z < z)   │   P(Z > z)   │   P(-z < Z < z)       │ │
│  ├───────────┼──────────────┼──────────────┼───────────────────────┤ │
│  │   1.00    │    0.8413    │    0.1587    │      0.6827 (68%)    │ │
│  │   1.28    │    0.9000    │    0.1000    │      0.8000 (80%)    │ │
│  │   1.645   │    0.9500    │    0.0500    │      0.9000 (90%)    │ │
│  │   1.96    │    0.9750    │    0.0250    │      0.9500 (95%)    │ │
│  │   2.00    │    0.9772    │    0.0228    │      0.9545 (95.5%)  │ │
│  │   2.33    │    0.9901    │    0.0099    │      0.9802 (98%)    │ │
│  │   2.576   │    0.9950    │    0.0050    │      0.9900 (99%)    │ │
│  │   3.00    │    0.9987    │    0.0013    │      0.9973 (99.7%)  │ │
│  └───────────┴──────────────┴──────────────┴───────────────────────┘ │
│                                                                         │
│  PENTING UNTUK INTERVAL KEPERCAYAAN:                                   │
│  • z = 1.645 untuk 90% confidence                                     │
│  • z = 1.96  untuk 95% confidence                                     │
│  • z = 2.576 untuk 99% confidence                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Aplikasi Distribusi Normal

```
CONTOH APLIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. QUALITY CONTROL                                                    │
│     Berat produk ~ N(500g, 10g²)                                       │
│     Spesifikasi: 480g - 520g                                           │
│                                                                         │
│     Z₁ = (480-500)/10 = -2                                             │
│     Z₂ = (520-500)/10 = 2                                              │
│     P(480 < X < 520) = P(-2 < Z < 2) = 0.9545                         │
│     Produk cacat ≈ 4.55%                                               │
│                                                                         │
│  2. PENILAIAN/GRADING                                                  │
│     Nilai ujian ~ N(75, 10²)                                           │
│     Batas A: top 10%                                                   │
│                                                                         │
│     Z untuk top 10% = 1.28                                             │
│     Batas A = 75 + 1.28 × 10 = 87.8                                   │
│                                                                         │
│  3. RENTANG NORMAL (MEDIS)                                             │
│     Kolesterol "normal" = 95% tengah                                  │
│     Kolesterol ~ N(200, 30²)                                           │
│                                                                         │
│     μ ± 1.96σ = 200 ± 1.96 × 30                                       │
│     Rentang = 200 ± 58.8 = [141.2, 258.8]                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DISTRIBUSI KONTINU                                                 │
│     • P(X = x) = 0                                                     │
│     • Probabilitas = luas di bawah kurva PDF                          │
│     • Total luas = 1                                                   │
│                                                                         │
│  2. DISTRIBUSI UNIFORM: X ~ Uniform(a, b)                              │
│     • f(x) = 1/(b-a) untuk a ≤ x ≤ b                                  │
│     • E(X) = (a+b)/2                                                   │
│     • Var(X) = (b-a)²/12                                               │
│                                                                         │
│  3. DISTRIBUSI NORMAL: X ~ N(μ, σ²)                                    │
│     • Kurva lonceng, simetris                                          │
│     • E(X) = μ, Var(X) = σ²                                           │
│     • Aturan 68-95-99.7                                                │
│                                                                         │
│  4. Z-SCORE DAN STANDARISASI                                           │
│     • Z = (X - μ) / σ                                                  │
│     • Z ~ N(0, 1) (normal standar)                                     │
│     • Gunakan tabel Z untuk probabilitas                               │
│                                                                         │
│  5. NILAI Z PENTING                                                    │
│     • z = 1.645 → 90%                                                  │
│     • z = 1.96 → 95%                                                   │
│     • z = 2.576 → 99%                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

1. X ~ Uniform(5, 15)
   a. Gambarkan PDF
   b. Hitung E(X) dan σ
   c. P(8 < X < 12)

2. Waktu pengerjaan soal ~ N(45 menit, 8² menit²)
   a. P(selesai dalam 30 menit)
   b. P(selesai antara 40-60 menit)
   c. Berapa menit yang dibutuhkan 90% mahasiswa?

3. Berat bayi lahir ~ N(3.2 kg, 0.4² kg²)
   a. P(berat < 2.5 kg) [berat lahir rendah]
   b. P(berat > 4 kg)
   c. Rentang berat 95% bayi normal

4. Nilai ujian ~ N(70, 12²)
   a. Batas nilai A jika A = top 15%
   b. Batas nilai C jika bottom 20% = D/E
   c. Persentase yang mendapat B (antara 70-85)
```

---

## 10. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Ross, S. (2014). *A First Course in Probability*. Pearson.
3. Montgomery, D. C. (2017). *Applied Statistics*. Wiley.

---

## 11. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Sampling dan Estimasi**
- Distribusi sampling
- Central Limit Theorem
- Estimasi titik dan interval
- Interval kepercayaan
