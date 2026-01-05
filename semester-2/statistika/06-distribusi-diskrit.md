# Distribusi Probabilitas Diskrit
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** distribusi diskrit, binomial, poisson, nilai harapan, varians, variabel acak

---

## 1. Pendahuluan

```
DISTRIBUSI PROBABILITAS DISKRIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Distribusi Probabilitas adalah fungsi yang memberikan probabilitas   │
│  untuk setiap nilai yang mungkin dari VARIABEL ACAK.                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VARIABEL ACAK (Random Variable)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Variabel acak adalah nilai numerik yang ditentukan oleh       │   │
│  │  hasil percobaan acak.                                          │   │
│  │                                                                  │   │
│  │  Notasi: X, Y, Z (huruf kapital)                                │   │
│  │  Nilai: x, y, z (huruf kecil)                                   │   │
│  │                                                                  │   │
│  │  JENIS:                                                         │   │
│  │  ┌─────────────────────────┬─────────────────────────────────┐ │   │
│  │  │      DISKRIT            │         KONTINU               │ │   │
│  │  ├─────────────────────────┼─────────────────────────────────┤ │   │
│  │  │ Nilai TERHITUNG        │ Nilai tidak terhitung          │ │   │
│  │  │ (countable)            │ (rentang kontinu)              │ │   │
│  │  │ Contoh: 0, 1, 2, ...   │ Contoh: tinggi, berat          │ │   │
│  │  └─────────────────────────┴─────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DISTRIBUSI YANG AKAN DIPELAJARI:                                      │
│                                                                         │
│  ┌───────────────────────┐    ┌───────────────────────┐               │
│  │   DISTRIBUSI          │    │   DISTRIBUSI          │               │
│  │   BINOMIAL            │    │   POISSON             │               │
│  │                       │    │                       │               │
│  │   Sukses/gagal dalam  │    │   Kejadian jarang     │               │
│  │   n percobaan         │    │   dalam interval      │               │
│  └───────────────────────┘    └───────────────────────┘               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Variabel Acak Diskrit

### 2.1 Fungsi Probabilitas

```
FUNGSI PROBABILITAS (PMF - Probability Mass Function)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Fungsi f(x) = P(X = x) yang memberikan probabilitas untuk           │
│  setiap nilai x yang mungkin.                                          │
│                                                                         │
│  SYARAT:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. f(x) ≥ 0    untuk semua x                                  │   │
│  │  2. Σf(x) = 1   (jumlah semua probabilitas = 1)                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  Lempar 2 koin, X = jumlah Gambar yang muncul                         │
│                                                                         │
│  ┌──────────────────┬───────────────────────────────────────────────┐  │
│  │   Outcome        │  X (jumlah Gambar)                            │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │   AA             │           0                                   │  │
│  │   AG             │           1                                   │  │
│  │   GA             │           1                                   │  │
│  │   GG             │           2                                   │  │
│  └──────────────────┴───────────────────────────────────────────────┘  │
│                                                                         │
│  Distribusi Probabilitas:                                              │
│  ┌──────────┬──────────┬──────────┬──────────┐                        │
│  │    x     │    0     │    1     │    2     │                        │
│  ├──────────┼──────────┼──────────┼──────────┤                        │
│  │  f(x)    │   1/4    │   2/4    │   1/4    │                        │
│  └──────────┴──────────┴──────────┴──────────┘                        │
│                                                                         │
│  Verifikasi: 1/4 + 2/4 + 1/4 = 4/4 = 1 ✓                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Fungsi Distribusi Kumulatif

```
FUNGSI DISTRIBUSI KUMULATIF (CDF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     F(x) = P(X ≤ x) = Σ f(t)    untuk semua t ≤ x              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH (lanjutan):                                                    │
│  ┌──────────┬──────────┬──────────┬──────────┬──────────┐             │
│  │    x     │   < 0    │    0     │    1     │    2     │             │
│  ├──────────┼──────────┼──────────┼──────────┼──────────┤             │
│  │  F(x)    │    0     │   1/4    │   3/4    │    1     │             │
│  └──────────┴──────────┴──────────┴──────────┴──────────┘             │
│                                                                         │
│  GRAFIK CDF:                                                           │
│       F(x)                                                              │
│         │                                     ●─────                   │
│      1  ├─────────────────────────────────────┤                        │
│         │                        ●────────────┤                        │
│     3/4 ├─────────────────────────┤                                    │
│         │           ●────────────┤                                     │
│     1/4 ├────────────┤                                                 │
│         │                                                               │
│       0 └────┬──────┬──────┬──────┬────                                │
│              0      1      2      x                                     │
│                                                                         │
│  KEGUNAAN:                                                             │
│  P(X ≤ 1) = F(1) = 3/4                                                │
│  P(X > 1) = 1 - F(1) = 1 - 3/4 = 1/4                                  │
│  P(X ≥ 1) = 1 - P(X < 1) = 1 - F(0) = 1 - 1/4 = 3/4                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Nilai Harapan (Expected Value)

### 3.1 Definisi Nilai Harapan

```
NILAI HARAPAN (EXPECTED VALUE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Nilai harapan adalah rata-rata TEORITIS dari variabel acak.          │
│  Disebut juga: mean populasi, ekspektasi.                              │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     E(X) = μ = Σ x · P(X = x) = Σ x · f(x)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  X = jumlah Gambar dari 2 koin                                        │
│                                                                         │
│  ┌──────────┬──────────┬──────────┬──────────┐                        │
│  │    x     │    0     │    1     │    2     │                        │
│  ├──────────┼──────────┼──────────┼──────────┤                        │
│  │  f(x)    │   1/4    │   2/4    │   1/4    │                        │
│  │ x·f(x)   │ 0×1/4=0  │ 1×2/4=1/2│ 2×1/4=1/2│                        │
│  └──────────┴──────────┴──────────┴──────────┘                        │
│                                                                         │
│  E(X) = 0 + 1/2 + 1/2 = 1                                              │
│                                                                         │
│  INTERPRETASI:                                                         │
│  Rata-rata jumlah Gambar yang muncul dari 2 koin adalah 1.            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Sifat Nilai Harapan

```
SIFAT-SIFAT NILAI HARAPAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. E(c) = c                  (konstanta tetap konstanta)              │
│                                                                         │
│  2. E(cX) = c·E(X)            (konstanta bisa keluar)                  │
│                                                                         │
│  3. E(X + c) = E(X) + c       (konstanta tambah tetap)                 │
│                                                                         │
│  4. E(X + Y) = E(X) + E(Y)    (linearitas)                             │
│                                                                         │
│  5. E(aX + b) = a·E(X) + b    (kombinasi linear)                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH:                                                               │
│  Jika E(X) = 5, maka:                                                  │
│  • E(3X) = 3 × 5 = 15                                                  │
│  • E(X + 10) = 5 + 10 = 15                                             │
│  • E(2X + 3) = 2 × 5 + 3 = 13                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  UNTUK FUNGSI g(X):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     E[g(X)] = Σ g(x) · f(x)                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Contoh: E(X²) = Σ x² · f(x)                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Varians Variabel Acak

### 4.1 Definisi Varians

```
VARIANS VARIABEL ACAK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Varians mengukur penyebaran nilai-nilai X dari mean-nya.             │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Var(X) = σ² = E[(X - μ)²]                                  │   │
│  │                                                                  │   │
│  │     atau (rumus komputasi):                                     │   │
│  │                                                                  │   │
│  │     Var(X) = E(X²) - [E(X)]²                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STANDAR DEVIASI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     σ = √Var(X) = √σ²                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  X = jumlah Gambar dari 2 koin, E(X) = 1                              │
│                                                                         │
│  E(X²) = 0²×(1/4) + 1²×(2/4) + 2²×(1/4)                               │
│        = 0 + 2/4 + 4/4 = 6/4 = 1.5                                     │
│                                                                         │
│  Var(X) = E(X²) - [E(X)]² = 1.5 - 1² = 0.5                            │
│  σ = √0.5 ≈ 0.707                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Sifat Varians

```
SIFAT-SIFAT VARIANS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. Var(c) = 0                (konstanta tidak bervariasi)             │
│                                                                         │
│  2. Var(cX) = c²·Var(X)       (kuadrat konstanta keluar)               │
│                                                                         │
│  3. Var(X + c) = Var(X)       (tambah konstanta tidak ubah varians)   │
│                                                                         │
│  4. Var(aX + b) = a²·Var(X)   (hanya koefisien X yang berpengaruh)    │
│                                                                         │
│  5. Jika X dan Y INDEPENDEN:                                           │
│     Var(X + Y) = Var(X) + Var(Y)                                       │
│     Var(X - Y) = Var(X) + Var(Y)  (tetap +, bukan -)                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH:                                                               │
│  Jika Var(X) = 4, maka:                                                │
│  • Var(3X) = 9 × 4 = 36                                                │
│  • Var(X + 10) = 4 (tidak berubah)                                     │
│  • Var(2X + 3) = 4 × 4 = 16                                            │
│                                                                         │
│  STD DEVIASI:                                                          │
│  • σ(3X) = |3| × σ(X) = 3 × 2 = 6                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Distribusi Binomial

### 5.1 Karakteristik Binomial

```
DISTRIBUSI BINOMIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERCOBAAN BERNOULLI:                                                  │
│  Percobaan dengan hanya 2 outcome: SUKSES (p) atau GAGAL (q = 1-p)    │
│                                                                         │
│  DISTRIBUSI BINOMIAL:                                                  │
│  Jumlah sukses dalam n percobaan Bernoulli INDEPENDEN.                │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. n percobaan INDEPENDEN                                     │   │
│  │  2. Setiap percobaan: SUKSES atau GAGAL                        │   │
│  │  3. P(sukses) = p KONSTAN untuk setiap percobaan               │   │
│  │  4. X = jumlah sukses dalam n percobaan                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI:                                                               │
│  X ~ Bin(n, p) atau X ~ B(n, p)                                        │
│                                                                         │
│  CONTOH SITUASI BINOMIAL:                                              │
│  • Lempar koin 10 kali, hitung jumlah Gambar                          │
│  • Ujian 20 soal pilihan ganda, hitung jawaban benar (menebak)        │
│  • Survey 100 orang, hitung yang setuju                               │
│  • Produksi 50 barang, hitung yang cacat                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Rumus Binomial

```
RUMUS DISTRIBUSI BINOMIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROBABILITAS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     P(X = x) = C(n,x) × p^x × (1-p)^(n-x)                      │   │
│  │                                                                  │   │
│  │     dimana:                                                     │   │
│  │     C(n,x) = n! / [x!(n-x)!]   (kombinasi)                     │   │
│  │     n = jumlah percobaan                                        │   │
│  │     x = jumlah sukses (0, 1, 2, ..., n)                        │   │
│  │     p = probabilitas sukses per percobaan                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NILAI HARAPAN DAN VARIANS:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     E(X) = μ = n × p                                           │   │
│  │     Var(X) = σ² = n × p × (1-p)                               │   │
│  │     σ = √[n × p × (1-p)]                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  C(n,x) - KOMBINASI:                                                   │
│  C(5,2) = 5!/(2!×3!) = (5×4)/(2×1) = 10                               │
│  C(6,3) = 6!/(3!×3!) = (6×5×4)/(3×2×1) = 20                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Contoh Perhitungan Binomial

```
CONTOH: DISTRIBUSI BINOMIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                 │
│  Koin dilempar 5 kali. X = jumlah Gambar.                             │
│  n = 5, p = 0.5                                                        │
│                                                                         │
│  1. P(X = 3)?                                                          │
│     P(X = 3) = C(5,3) × (0.5)³ × (0.5)²                               │
│              = 10 × 0.125 × 0.25                                       │
│              = 0.3125                                                  │
│                                                                         │
│  2. P(X = 0)?                                                          │
│     P(X = 0) = C(5,0) × (0.5)⁰ × (0.5)⁵                               │
│              = 1 × 1 × 0.03125                                         │
│              = 0.03125                                                 │
│                                                                         │
│  3. P(X ≥ 3)?                                                          │
│     P(X ≥ 3) = P(X=3) + P(X=4) + P(X=5)                               │
│              = 0.3125 + 0.15625 + 0.03125                              │
│              = 0.5                                                     │
│                                                                         │
│  4. E(X) dan Var(X)?                                                   │
│     E(X) = n × p = 5 × 0.5 = 2.5                                       │
│     Var(X) = n × p × (1-p) = 5 × 0.5 × 0.5 = 1.25                     │
│     σ = √1.25 ≈ 1.118                                                  │
│                                                                         │
│  TABEL DISTRIBUSI:                                                     │
│  ┌───────┬─────────┐                                                   │
│  │   x   │  P(X=x) │                                                   │
│  ├───────┼─────────┤                                                   │
│  │   0   │ 0.03125 │                                                   │
│  │   1   │ 0.15625 │                                                   │
│  │   2   │ 0.31250 │  ← modus                                         │
│  │   3   │ 0.31250 │  ← modus                                         │
│  │   4   │ 0.15625 │                                                   │
│  │   5   │ 0.03125 │                                                   │
│  └───────┴─────────┘                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.4 Grafik Distribusi Binomial

```
BENTUK DISTRIBUSI BINOMIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Bentuk tergantung nilai p:                                            │
│                                                                         │
│  p = 0.5 (SIMETRIS)          p = 0.2 (MIRING KANAN)                   │
│                                                                         │
│      │     ▓                       │  ▓                                │
│      │    ▓▓▓                      │  ▓▓                               │
│      │   ▓▓▓▓▓                     │  ▓▓▓                              │
│      │  ▓▓▓▓▓▓▓                    │  ▓▓▓▓                             │
│      └───────────                  │  ▓▓▓▓▓                            │
│       0 1 2 3 4 5                  └───────────                        │
│                                     0 1 2 3 4 5                         │
│                                                                         │
│  p = 0.8 (MIRING KIRI)                                                 │
│                                                                         │
│      │            ▓                                                     │
│      │           ▓▓                                                     │
│      │          ▓▓▓                                                     │
│      │         ▓▓▓▓                                                     │
│      │        ▓▓▓▓▓                                                     │
│      └───────────                                                       │
│       0 1 2 3 4 5                                                       │
│                                                                         │
│  KESIMPULAN:                                                           │
│  • p = 0.5: simetris                                                   │
│  • p < 0.5: miring kanan (ekor ke kanan)                              │
│  • p > 0.5: miring kiri (ekor ke kiri)                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Distribusi Poisson

### 6.1 Karakteristik Poisson

```
DISTRIBUSI POISSON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PENGGUNAAN:                                                           │
│  Menghitung jumlah kejadian yang terjadi dalam interval WAKTU,        │
│  RUANG, atau VOLUME tertentu.                                          │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Kejadian terjadi secara ACAK dan INDEPENDEN                │   │
│  │  2. Rata-rata kejadian per interval KONSTAN (λ)                │   │
│  │  3. Probabilitas 2 kejadian bersamaan = 0                      │   │
│  │  4. X = jumlah kejadian dalam interval (0, 1, 2, 3, ...)      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI:                                                               │
│  X ~ Poisson(λ) atau X ~ Poi(λ)                                        │
│                                                                         │
│  CONTOH SITUASI POISSON:                                               │
│  • Jumlah pelanggan datang per jam                                    │
│  • Jumlah telepon masuk per menit                                     │
│  • Jumlah kesalahan ketik per halaman                                 │
│  • Jumlah kecelakaan per bulan                                        │
│  • Jumlah bakteri per mililiter                                       │
│  • Jumlah cacat produksi per meter kain                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Rumus Poisson

```
RUMUS DISTRIBUSI POISSON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROBABILITAS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              e^(-λ) × λ^x                                       │   │
│  │     P(X=x) = ─────────────    untuk x = 0, 1, 2, 3, ...        │   │
│  │                  x!                                             │   │
│  │                                                                  │   │
│  │     dimana:                                                     │   │
│  │     λ (lambda) = rata-rata kejadian per interval               │   │
│  │     e ≈ 2.71828 (bilangan Euler)                               │   │
│  │     x = jumlah kejadian yang diinginkan                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NILAI HARAPAN DAN VARIANS:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     E(X) = λ                                                    │   │
│  │     Var(X) = λ                                                  │   │
│  │     σ = √λ                                                      │   │
│  │                                                                  │   │
│  │  CATATAN: Mean = Varians = λ (ciri khas Poisson!)              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Contoh Perhitungan Poisson

```
CONTOH: DISTRIBUSI POISSON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                 │
│  Rata-rata 3 pelanggan datang per jam (λ = 3).                        │
│                                                                         │
│  1. P(tepat 5 pelanggan dalam 1 jam)?                                  │
│                                                                         │
│     P(X = 5) = e^(-3) × 3^5 / 5!                                       │
│              = 0.0498 × 243 / 120                                      │
│              = 12.0954 / 120                                           │
│              ≈ 0.1008 (10.08%)                                         │
│                                                                         │
│  2. P(tidak ada pelanggan dalam 1 jam)?                                │
│                                                                         │
│     P(X = 0) = e^(-3) × 3^0 / 0!                                       │
│              = 0.0498 × 1 / 1                                          │
│              ≈ 0.0498 (4.98%)                                          │
│                                                                         │
│  3. P(kurang dari 3 pelanggan)?                                        │
│                                                                         │
│     P(X < 3) = P(X=0) + P(X=1) + P(X=2)                               │
│              = 0.0498 + 0.1494 + 0.2240                                │
│              ≈ 0.4232 (42.32%)                                         │
│                                                                         │
│  4. P(minimal 1 pelanggan)?                                            │
│                                                                         │
│     P(X ≥ 1) = 1 - P(X = 0)                                           │
│              = 1 - 0.0498                                              │
│              ≈ 0.9502 (95.02%)                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.4 Skala Waktu Berbeda

```
POISSON DENGAN SKALA WAKTU BERBEDA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Jika λ diketahui untuk interval tertentu, dapat disesuaikan          │
│  untuk interval lain:                                                  │
│                                                                         │
│  CONTOH:                                                               │
│  Rata-rata 3 pelanggan per JAM (λ₁ = 3/jam)                           │
│                                                                         │
│  └──► Untuk 2 jam:    λ₂ = 3 × 2 = 6 pelanggan per 2 jam             │
│  └──► Untuk 30 menit: λ₃ = 3 × 0.5 = 1.5 pelanggan per 30 menit      │
│  └──► Untuk 10 menit: λ₄ = 3 × (10/60) = 0.5 per 10 menit            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  SOAL:                                                                 │
│  Rata-rata ada 3 pelanggan per jam.                                    │
│  P(tepat 4 pelanggan dalam 2 jam)?                                     │
│                                                                         │
│  Untuk 2 jam: λ = 6                                                    │
│                                                                         │
│  P(X = 4) = e^(-6) × 6^4 / 4!                                          │
│           = 0.00248 × 1296 / 24                                        │
│           ≈ 0.1339 (13.39%)                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Perbandingan Binomial dan Poisson

```
PERBANDINGAN BINOMIAL VS POISSON

┌───────────────────────────┬─────────────────────────────────────────────┐
│       BINOMIAL            │              POISSON                        │
├───────────────────────────┼─────────────────────────────────────────────┤
│ n percobaan TETAP         │ Jumlah kejadian tak terbatas potensial    │
├───────────────────────────┼─────────────────────────────────────────────┤
│ Sukses/gagal per trial    │ Kejadian dalam interval                    │
├───────────────────────────┼─────────────────────────────────────────────┤
│ Parameter: n, p           │ Parameter: λ                               │
├───────────────────────────┼─────────────────────────────────────────────┤
│ E(X) = np                 │ E(X) = λ                                   │
│ Var(X) = np(1-p)          │ Var(X) = λ                                 │
├───────────────────────────┼─────────────────────────────────────────────┤
│ X = 0, 1, 2, ..., n       │ X = 0, 1, 2, ... (tak terbatas)           │
├───────────────────────────┼─────────────────────────────────────────────┤
│ Contoh: koin, true/false  │ Contoh: antrian, kecelakaan               │
└───────────────────────────┴─────────────────────────────────────────────┘

POISSON SEBAGAI APROKSIMASI BINOMIAL:

Jika n BESAR dan p KECIL (kejadian jarang), maka:
Binomial(n, p) ≈ Poisson(λ = np)

Aturan praktis: n ≥ 20 dan p ≤ 0.05
                atau n ≥ 100 dan np ≤ 10
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VARIABEL ACAK DISKRIT                                              │
│     • Nilai terhitung (countable)                                     │
│     • PMF: f(x) = P(X = x), Σf(x) = 1                                 │
│     • CDF: F(x) = P(X ≤ x)                                            │
│                                                                         │
│  2. NILAI HARAPAN & VARIANS                                            │
│     • E(X) = Σ x·f(x)                                                 │
│     • Var(X) = E(X²) - [E(X)]²                                        │
│                                                                         │
│  3. DISTRIBUSI BINOMIAL: X ~ Bin(n, p)                                 │
│     • n percobaan independen, sukses/gagal                            │
│     • P(X=x) = C(n,x) × p^x × (1-p)^(n-x)                             │
│     • E(X) = np, Var(X) = np(1-p)                                     │
│                                                                         │
│  4. DISTRIBUSI POISSON: X ~ Poi(λ)                                     │
│     • Kejadian dalam interval waktu/ruang                             │
│     • P(X=x) = e^(-λ) × λ^x / x!                                      │
│     • E(X) = Var(X) = λ                                               │
│                                                                         │
│  5. APROKSIMASI                                                        │
│     • Poisson ≈ Binomial jika n besar, p kecil                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

1. BINOMIAL
   Sebuah tes memiliki 10 soal pilihan ganda dengan 4 pilihan.
   Jika menjawab dengan menebak:
   a. P(menjawab benar tepat 5 soal)
   b. P(menjawab benar minimal 7 soal)
   c. Nilai harapan jumlah jawaban benar

2. BINOMIAL
   Tingkat keberhasilan operasi adalah 90%.
   Dari 8 pasien:
   a. P(semua operasi berhasil)
   b. P(minimal 6 operasi berhasil)
   c. E(X) dan σ

3. POISSON
   Rata-rata 4 kecelakaan per minggu di suatu persimpangan.
   a. P(tepat 2 kecelakaan minggu ini)
   b. P(tidak ada kecelakaan)
   c. P(lebih dari 5 kecelakaan)

4. POISSON
   Rata-rata 2 error per halaman dalam buku.
   a. P(tidak ada error di halaman tertentu)
   b. P(maksimal 2 error dalam 3 halaman)
```

---

## 10. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Ross, S. (2014). *A First Course in Probability*. Pearson.
3. Montgomery, D. C. (2017). *Applied Statistics*. Wiley.

---

## 11. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Distribusi Kontinu**
- Distribusi Uniform
- Distribusi Normal
- Standarisasi dan Z-score
