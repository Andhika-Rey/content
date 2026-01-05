# Sampling dan Distribusi Sampling
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** sampling, distribusi sampling, central limit theorem, estimasi, standard error

---

## 1. Pendahuluan

```
KONSEP SAMPLING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA SAMPLING?                                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  POPULASI                           SAMPEL                      │   │
│  │  ┌─────────────────┐               ┌───────────┐               │   │
│  │  │ ● ● ● ● ● ● ● ● │  ──sampling─► │ ● ● ●     │               │   │
│  │  │ ● ● ● ● ● ● ● ● │               │ ● ●       │               │   │
│  │  │ ● ● ● ● ● ● ● ● │               └───────────┘               │   │
│  │  │ ● ● ● ● ● ● ● ● │               n = ukuran sampel           │   │
│  │  └─────────────────┘                                            │   │
│  │  N = ukuran populasi                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALASAN MENGGUNAKAN SAMPEL:                                            │
│  • Biaya lebih rendah                                                  │
│  • Waktu lebih cepat                                                   │
│  • Populasi terlalu besar atau tak terhingga                          │
│  • Pengujian bersifat destruktif                                       │
│                                                                         │
│  TUJUAN SAMPLING:                                                       │
│  Menggunakan STATISTIK SAMPEL untuk mengestimasi PARAMETER POPULASI   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  POPULASI              │       SAMPEL                          │   │
│  │  Parameter             │       Statistik                       │   │
│  │  ─────────────────────────────────────────────────────────     │   │
│  │  Mean: μ               │       Mean: x̄                        │   │
│  │  Varians: σ²           │       Varians: s²                     │   │
│  │  Proporsi: p           │       Proporsi: p̂                     │   │
│  │  Std Dev: σ            │       Std Dev: s                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Metode Sampling

### 2.1 Sampling Probabilistik

```
METODE SAMPLING PROBABILISTIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SIMPLE RANDOM SAMPLING (SRS)                                       │
│     ┌─────────────────────────────────────┐                            │
│     │  Setiap anggota populasi memiliki   │                            │
│     │  peluang SAMA untuk terpilih        │                            │
│     │                                      │                            │
│     │  Metode: undian, tabel random,      │                            │
│     │          generator angka acak       │                            │
│     └─────────────────────────────────────┘                            │
│                                                                         │
│  2. SYSTEMATIC SAMPLING                                                 │
│     ┌─────────────────────────────────────┐                            │
│     │  Pilih setiap elemen ke-k           │                            │
│     │  k = N/n (interval sampling)        │                            │
│     │                                      │                            │
│     │  1  2  3  4  5  6  7  8  9 10 11 12 │                            │
│     │  ●     ●     ●     ●     ●     ●    │ (k=2)                      │
│     └─────────────────────────────────────┘                            │
│                                                                         │
│  3. STRATIFIED SAMPLING                                                 │
│     ┌─────────────────────────────────────┐                            │
│     │  Bagi populasi menjadi STRATA      │                            │
│     │  (kelompok homogen), sampel dari    │                            │
│     │  setiap stratum                     │                            │
│     │                                      │                            │
│     │  Stratum 1: ●●●                     │                            │
│     │  Stratum 2: ▲▲▲                     │                            │
│     │  Stratum 3: ■■■                     │                            │
│     └─────────────────────────────────────┘                            │
│                                                                         │
│  4. CLUSTER SAMPLING                                                    │
│     ┌─────────────────────────────────────┐                            │
│     │  Bagi populasi menjadi CLUSTER     │                            │
│     │  (kelompok heterogen), pilih        │                            │
│     │  beberapa cluster secara acak       │                            │
│     │                                      │                            │
│     │  [Cluster A] [Cluster B] [Cluster C]│                            │
│     │      ↓           ✗           ↓      │                            │
│     │   terpilih                terpilih  │                            │
│     └─────────────────────────────────────┘                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Sampling Non-Probabilistik

```
METODE SAMPLING NON-PROBABILISTIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CONVENIENCE SAMPLING                                                │
│     Memilih sampel yang mudah dijangkau                                │
│     Contoh: survei mahasiswa di kampus                                  │
│                                                                         │
│  2. PURPOSIVE/JUDGMENTAL SAMPLING                                       │
│     Memilih sampel berdasarkan kriteria tertentu                       │
│     Contoh: wawancara pakar di bidang tertentu                         │
│                                                                         │
│  3. QUOTA SAMPLING                                                      │
│     Memilih sampel berdasarkan kuota karakteristik                     │
│     Contoh: 50 laki-laki, 50 perempuan                                 │
│                                                                         │
│  4. SNOWBALL SAMPLING                                                   │
│     Responden merekomendasikan responden lain                          │
│     Contoh: penelitian populasi tersembunyi                            │
│                                                                         │
│  CATATAN:                                                               │
│  Non-probabilistik TIDAK BISA digunakan untuk inferensi statistik     │
│  yang valid karena tidak semua anggota punya peluang sama              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Distribusi Sampling

### 3.1 Konsep Distribusi Sampling

```
DISTRIBUSI SAMPLING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Distribusi probabilitas dari suatu STATISTIK yang dihitung dari       │
│  SEMUA KEMUNGKINAN SAMPEL dengan ukuran n dari populasi               │
│                                                                         │
│  PROSES:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  POPULASI  →  Ambil SEMUA  →  Hitung statistik  →  DISTRIBUSI  │   │
│  │              sampel ukuran n   dari tiap sampel    SAMPLING    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH SEDERHANA:                                                      │
│  Populasi: {2, 4, 6}    N = 3                                          │
│  Ambil sampel n = 2 dengan pengembalian                                │
│                                                                         │
│  ┌────────────┬─────────────────────────────────────┐                  │
│  │  Sampel    │    x̄ (rata-rata sampel)            │                  │
│  ├────────────┼─────────────────────────────────────┤                  │
│  │  (2,2)     │    2                                │                  │
│  │  (2,4)     │    3                                │                  │
│  │  (2,6)     │    4                                │                  │
│  │  (4,2)     │    3                                │                  │
│  │  (4,4)     │    4                                │                  │
│  │  (4,6)     │    5                                │                  │
│  │  (6,2)     │    4                                │                  │
│  │  (6,4)     │    5                                │                  │
│  │  (6,6)     │    6                                │                  │
│  └────────────┴─────────────────────────────────────┘                  │
│                                                                         │
│  Distribusi x̄: 2, 3, 3, 4, 4, 4, 5, 5, 6                              │
│  E(x̄) = 4 = μ (mean populasi)                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Distribusi Sampling Mean

```
DISTRIBUSI SAMPLING MEAN (x̄)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Jika X ~ populasi dengan mean μ dan varians σ²                       │
│  Dan kita mengambil sampel ukuran n                                    │
│                                                                         │
│  SIFAT DISTRIBUSI x̄:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     E(x̄) = μ                                                    │   │
│  │                                                                  │   │
│  │                σ²          σ                                     │   │
│  │     Var(x̄) = ────    SE = ──── (Standard Error)                │   │
│  │                n          √n                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENTING:                                                               │
│  • Mean distribusi sampling = mean populasi                            │
│  • Varians distribusi sampling LEBIH KECIL dari varians populasi      │
│  • Semakin besar n, semakin kecil variabilitas x̄                     │
│                                                                         │
│  ILUSTRASI:                                                             │
│                                                                         │
│    Populasi           Distribusi x̄ (n=4)    Distribusi x̄ (n=25)      │
│       │                    │                      │                    │
│      ╱╲                   ╱╲                     ╱╲                    │
│     ╱  ╲                 ╱  ╲                   ╱  ╲                   │
│    ╱    ╲               ╱    ╲                 ╱    ╲                  │
│   ╱      ╲             ╱──────╲               ╱──────╲                 │
│  σ besar              σ/2                     σ/5                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Central Limit Theorem (CLT)

### 4.1 Pernyataan CLT

```
CENTRAL LIMIT THEOREM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEOREMA LIMIT PUSAT (CLT):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jika X₁, X₂, ..., Xₙ adalah sampel acak dari populasi dengan  │   │
│  │  mean μ dan varians σ² (distribusi APAPUN),                    │   │
│  │                                                                  │   │
│  │  Maka untuk n CUKUP BESAR (biasanya n ≥ 30):                   │   │
│  │                                                                  │   │
│  │            x̄ - μ                                                │   │
│  │       Z = ─────── → N(0, 1)                                     │   │
│  │            σ/√n                                                  │   │
│  │                                                                  │   │
│  │  Atau: x̄ ~ N(μ, σ²/n) secara APROKSIMASI                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLIKASI PENTING:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Tidak perlu tahu distribusi populasi!                       │   │
│  │  • Distribusi sampling x̄ SELALU mendekati normal              │   │
│  │  • Syarat: n cukup besar (n ≥ 30 sebagai aturan umum)         │   │
│  │  • Jika populasi sudah normal, berlaku untuk n berapapun      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Visualisasi CLT

```
VISUALISASI CENTRAL LIMIT THEOREM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POPULASI UNIFORM (bukan normal):                                       │
│  ┌──────────────────────────┐                                          │
│  │  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │  f(x) = 1/(b-a)                         │
│  │  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │                                          │
│  └──────────────────────────┘                                          │
│                                                                         │
│  DISTRIBUSI x̄ dengan berbagai n:                                       │
│                                                                         │
│  n = 2                n = 5                n = 30                       │
│      │                   │                     │                        │
│     ╱╲                  ╱╲                   ╱╲                         │
│    ╱  ╲                ╱  ╲                 ╱  ╲                        │
│   ╱    ╲              ╱    ╲               ╱    ╲                       │
│  segitiga            mulai               NORMAL!                        │
│                      membulat                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  POPULASI SKEWED (miring):                                             │
│  ┌──────────────────────────┐                                          │
│  │▓▓▓▓                      │                                          │
│  │▓▓▓▓▓▓▓▓                  │  skewed right                            │
│  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓──────    │                                          │
│  └──────────────────────────┘                                          │
│                                                                         │
│  Dengan n = 30: distribusi x̄ menjadi SIMETRIS (normal)                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Contoh Aplikasi CLT

```
CONTOH APLIKASI CLT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                  │
│  Berat apel dari sebuah kebun memiliki μ = 150g dan σ = 20g           │
│  (distribusi tidak normal karena skewed)                               │
│                                                                         │
│  Jika diambil sampel 64 apel, berapa probabilitas rata-rata           │
│  berat sampel lebih dari 155g?                                         │
│                                                                         │
│  JAWABAN:                                                               │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  1. Karena n = 64 ≥ 30, CLT berlaku                                    │
│                                                                         │
│  2. Distribusi x̄:                                                      │
│     E(x̄) = μ = 150g                                                    │
│     SE = σ/√n = 20/√64 = 20/8 = 2.5g                                   │
│     x̄ ~ N(150, 2.5²)                                                   │
│                                                                         │
│  3. Standarisasi:                                                       │
│     Z = (x̄ - μ) / SE                                                   │
│     Z = (155 - 150) / 2.5                                              │
│     Z = 5 / 2.5 = 2                                                    │
│                                                                         │
│  4. Hitung probabilitas:                                               │
│     P(x̄ > 155) = P(Z > 2)                                              │
│                = 1 - P(Z < 2)                                          │
│                = 1 - 0.9772                                            │
│                = 0.0228 = 2.28%                                        │
│                                                                         │
│  KESIMPULAN: Ada 2.28% kemungkinan rata-rata sampel > 155g            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Standard Error

### 5.1 Definisi dan Rumus

```
STANDARD ERROR (SE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Standard Error adalah STANDAR DEVIASI dari distribusi sampling       │
│  suatu statistik                                                        │
│                                                                         │
│  RUMUS STANDARD ERROR:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  UNTUK MEAN:                                                     │   │
│  │              σ                    s                              │   │
│  │     SE(x̄) = ────  (σ diketahui)   ────  (σ tidak diketahui)     │   │
│  │             √n                    √n                             │   │
│  │                                                                  │   │
│  │  UNTUK PROPORSI:                                                 │   │
│  │                  ___________                                     │   │
│  │                 ╱ p(1-p)                                         │   │
│  │     SE(p̂) =   ╱  ───────                                        │   │
│  │             ╲╱      n                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • SE mengukur seberapa AKURAT statistik sampel mengestimasi          │
│    parameter populasi                                                   │
│  • SE KECIL = estimasi AKURAT                                          │
│  • SE BESAR = estimasi TIDAK AKURAT                                    │
│                                                                         │
│  FAKTOR YANG MEMPENGARUHI SE:                                          │
│  • σ ↑ → SE ↑ (populasi lebih bervariasi)                             │
│  • n ↑ → SE ↓ (sampel lebih besar)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Hubungan n dan SE

```
PENGARUH UKURAN SAMPEL TERHADAP SE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Misalkan σ = 10                                                       │
│                                                                         │
│  ┌────────────┬────────────┬───────────────────────────────────────┐   │
│  │     n      │   SE=σ/√n  │   Visualisasi                         │   │
│  ├────────────┼────────────┼───────────────────────────────────────┤   │
│  │     4      │   10/2=5   │   ████████████████████                │   │
│  │    16      │   10/4=2.5 │   ██████████                          │   │
│  │    25      │   10/5=2   │   ████████                            │   │
│  │   100      │   10/10=1  │   ████                                │   │
│  │   400      │   10/20=0.5│   ██                                  │   │
│  └────────────┴────────────┴───────────────────────────────────────┘   │
│                                                                         │
│  POLA:                                                                  │
│  • Menggandakan n → SE berkurang √2 ≈ 1.41 kali                       │
│  • Untuk SE berkurang SETENGAH, n harus 4 KALI lipat                  │
│  • Diminishing returns: peningkatan n besar diperlukan untuk         │
│    pengurangan SE yang signifikan                                      │
│                                                                         │
│  CONTOH:                                                                │
│  SE dari 5 ke 2.5 (-50%): n dari 4 ke 16 (+300%)                      │
│  SE dari 1 ke 0.5 (-50%): n dari 100 ke 400 (+300%)                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Estimasi Parameter

### 6.1 Estimasi Titik

```
ESTIMASI TITIK (POINT ESTIMATION)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Mengestimasi parameter populasi dengan SATU NILAI dari statistik     │
│  sampel                                                                 │
│                                                                         │
│  ESTIMATOR TITIK YANG UMUM:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Parameter Populasi  │  Estimator Titik (dari sampel)          │   │
│  ├──────────────────────┼─────────────────────────────────────────┤   │
│  │  μ (mean)            │  x̄ = Σxᵢ/n                               │   │
│  │  σ² (varians)        │  s² = Σ(xᵢ-x̄)²/(n-1)                    │   │
│  │  p (proporsi)        │  p̂ = x/n (x = jumlah sukses)            │   │
│  │  μ₁ - μ₂ (selisih)   │  x̄₁ - x̄₂                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT ESTIMATOR YANG BAIK:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. UNBIASED (Tak Bias)                                        │   │
│  │     E(estimator) = parameter                                    │   │
│  │     Contoh: E(x̄) = μ                                           │   │
│  │                                                                  │   │
│  │  2. EFFICIENT (Efisien)                                        │   │
│  │     Varians estimator sekecil mungkin                          │   │
│  │                                                                  │   │
│  │  3. CONSISTENT (Konsisten)                                     │   │
│  │     Semakin besar n, estimator mendekati parameter             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Estimasi Interval (Interval Kepercayaan)

```
INTERVAL KEPERCAYAAN (CONFIDENCE INTERVAL)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Rentang nilai yang diperkirakan mengandung parameter populasi         │
│  dengan TINGKAT KEPERCAYAAN tertentu                                   │
│                                                                         │
│  RUMUS UMUM:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     CI = estimator titik ± margin of error                      │   │
│  │     CI = estimator ± (nilai kritis × SE)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONFIDENCE INTERVAL UNTUK MEAN (σ diketahui):                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                           σ                                      │   │
│  │     CI = x̄ ± z_{α/2} × ────                                     │   │
│  │                          √n                                      │   │
│  │                                                                  │   │
│  │  dimana:                                                         │   │
│  │  z_{α/2} = nilai z untuk (1-α)% confidence                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NILAI z_{α/2} UNTUK BERBAGAI CONFIDENCE LEVEL:                        │
│  ┌───────────────────┬────────────┐                                    │
│  │  Confidence Level │  z_{α/2}   │                                    │
│  ├───────────────────┼────────────┤                                    │
│  │       90%         │   1.645    │                                    │
│  │       95%         │   1.96     │                                    │
│  │       99%         │   2.576    │                                    │
│  └───────────────────┴────────────┘                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Perhitungan CI

### 7.1 CI untuk Mean

```
CONTOH: INTERVAL KEPERCAYAAN UNTUK MEAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                  │
│  Sampel 36 mahasiswa memiliki rata-rata IPK = 3.2                      │
│  Diketahui σ populasi = 0.3                                            │
│  Tentukan 95% CI untuk mean IPK populasi                               │
│                                                                         │
│  DIKETAHUI:                                                             │
│  n = 36, x̄ = 3.2, σ = 0.3, CL = 95%                                    │
│                                                                         │
│  LANGKAH:                                                               │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  1. Nilai z untuk 95% CI:                                              │
│     z_{α/2} = z_{0.025} = 1.96                                          │
│                                                                         │
│  2. Standard Error:                                                     │
│     SE = σ/√n = 0.3/√36 = 0.3/6 = 0.05                                 │
│                                                                         │
│  3. Margin of Error:                                                    │
│     ME = z × SE = 1.96 × 0.05 = 0.098                                  │
│                                                                         │
│  4. Confidence Interval:                                                │
│     CI = x̄ ± ME                                                        │
│     CI = 3.2 ± 0.098                                                    │
│     CI = (3.102, 3.298)                                                 │
│                                                                         │
│  INTERPRETASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Dengan kepercayaan 95%, rata-rata IPK populasi mahasiswa      │   │
│  │  berada antara 3.102 dan 3.298                                  │   │
│  │                                                                  │   │
│  │      3.102    3.2    3.298                                      │   │
│  │        │◄─────┼──────►│                                         │   │
│  │         ◄── 95% CI ──►                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 CI untuk Proporsi

```
CONFIDENCE INTERVAL UNTUK PROPORSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                          ____________                           │   │
│  │                         ╱ p̂(1-p̂)                                │   │
│  │     CI = p̂ ± z_{α/2} ╱  ─────────                              │   │
│  │                     ╲╱      n                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ─────────────────────────────────────────────────────────────────     │
│  Dari survei 400 orang, 240 menyatakan puas dengan layanan            │
│  Tentukan 95% CI untuk proporsi populasi yang puas                     │
│                                                                         │
│  DIKETAHUI:                                                             │
│  n = 400, x = 240, p̂ = 240/400 = 0.6                                   │
│                                                                         │
│  LANGKAH:                                                               │
│  1. Standard Error:                                                     │
│     SE = √(0.6 × 0.4 / 400) = √(0.24/400) = √0.0006 = 0.0245          │
│                                                                         │
│  2. Margin of Error:                                                    │
│     ME = 1.96 × 0.0245 = 0.048                                         │
│                                                                         │
│  3. Confidence Interval:                                                │
│     CI = 0.6 ± 0.048 = (0.552, 0.648)                                  │
│                                                                         │
│  INTERPRETASI:                                                          │
│  Dengan 95% kepercayaan, proporsi populasi yang puas adalah            │
│  antara 55.2% dan 64.8%                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Interpretasi Confidence Interval

```
INTERPRETASI CI YANG BENAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  95% CONFIDENCE INTERVAL:                                               │
│                                                                         │
│  INTERPRETASI BENAR ✓:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  "Jika kita mengambil banyak sampel dan menghitung CI untuk    │   │
│  │   setiap sampel, 95% dari interval tersebut akan mengandung    │   │
│  │   parameter populasi yang sebenarnya"                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI SALAH ✗:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  "Ada 95% probabilitas parameter berada dalam interval ini"    │   │
│  │                                                                  │   │
│  │  (Parameter adalah KONSTANTA, bukan variabel acak!)            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│  μ (fixed parameter)                                                   │
│  ↓                                                                       │
│  ────────────────────────────────────────────                          │
│       ├────────────┤    Sampel 1: mengandung μ ✓                       │
│    ├────────────┤       Sampel 2: mengandung μ ✓                       │
│         ├────────────┤  Sampel 3: mengandung μ ✓                       │
│  ├────────────┤         Sampel 4: TIDAK mengandung μ ✗               │
│       ├────────────┤    Sampel 5: mengandung μ ✓                       │
│  ────────────────────────────────────────────                          │
│                                                                         │
│  Dari 100 sampel, sekitar 95 CI akan mengandung μ                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Ukuran Sampel

```
MENENTUKAN UKURAN SAMPEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS UKURAN SAMPEL UNTUK ESTIMASI MEAN:                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          ⎛ z_{α/2} × σ ⎞²                                       │   │
│  │     n = ⎜ ────────────⎟                                         │   │
│  │          ⎝      E      ⎠                                        │   │
│  │                                                                  │   │
│  │  E = margin of error yang diinginkan                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RUMUS UKURAN SAMPEL UNTUK ESTIMASI PROPORSI:                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          z²_{α/2} × p(1-p)                                       │   │
│  │     n = ─────────────────────                                    │   │
│  │                E²                                                │   │
│  │                                                                  │   │
│  │  Jika p tidak diketahui, gunakan p = 0.5 (paling konservatif)  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  Berapa ukuran sampel untuk estimasi mean dengan:                      │
│  σ = 15, E = 3, 95% confidence                                         │
│                                                                         │
│  n = (1.96 × 15 / 3)² = (9.8)² = 96.04 → n = 97                       │
│                                                                         │
│  (Selalu bulatkan KE ATAS)                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SAMPLING                                                            │
│     • Probabilistik: SRS, systematic, stratified, cluster             │
│     • Non-probabilistik: convenience, purposive, quota, snowball      │
│                                                                         │
│  2. DISTRIBUSI SAMPLING                                                 │
│     • Distribusi statistik dari semua kemungkinan sampel               │
│     • E(x̄) = μ, SE(x̄) = σ/√n                                          │
│                                                                         │
│  3. CENTRAL LIMIT THEOREM                                               │
│     • Untuk n ≥ 30: x̄ ~ N(μ, σ²/n)                                     │
│     • Berlaku untuk populasi distribusi APAPUN                         │
│                                                                         │
│  4. STANDARD ERROR                                                      │
│     • Standar deviasi distribusi sampling                              │
│     • Mengukur keakuratan estimator                                    │
│                                                                         │
│  5. ESTIMASI                                                            │
│     • Titik: satu nilai (x̄, s², p̂)                                     │
│     • Interval: rentang nilai dengan confidence level                  │
│                                                                         │
│  6. CONFIDENCE INTERVAL                                                 │
│     • CI = estimator ± z × SE                                          │
│     • 90%: z=1.645, 95%: z=1.96, 99%: z=2.576                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Populasi mahasiswa memiliki μ = 68 dan σ = 8 (nilai ujian).
   Jika diambil sampel 49 mahasiswa:
   a. Berapa SE(x̄)?
   b. P(x̄ > 70)?
   c. P(66 < x̄ < 70)?

2. Dari 200 konsumen yang disurvei, 120 menyatakan puas.
   a. Hitung estimasi titik proporsi puas
   b. Tentukan 95% CI untuk proporsi populasi
   c. Tentukan 99% CI untuk proporsi populasi

3. Berapa ukuran sampel yang diperlukan untuk:
   a. Estimasi mean dengan E = 5, σ = 20, 95% confidence
   b. Estimasi proporsi dengan E = 0.03, p = 0.5, 95% confidence

4. Sampel 64 pengukuran menghasilkan x̄ = 25.3 dan s = 4.
   Tentukan 90% CI untuk mean populasi.

5. Jelaskan interpretasi yang benar dari "95% confidence interval"
```

---

## 12. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Devore, J. L. (2015). *Probability and Statistics*. Cengage Learning.
3. Montgomery, D. C. (2017). *Applied Statistics*. Wiley.

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengujian Hipotesis**
- Konsep hipotesis nol dan alternatif
- Error Tipe I dan Tipe II
- Uji z dan uji t
- P-value dan tingkat signifikansi
