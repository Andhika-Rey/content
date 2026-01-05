# Ukuran Penyebaran (Dispersi)
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** range, varians, standar deviasi, kuartil, persentil, koefisien variasi, dispersi

---

## 1. Pendahuluan

```
UKURAN PENYEBARAN (DISPERSI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ukuran Penyebaran menunjukkan seberapa TERSEBAR atau BERVARIASI      │
│  nilai-nilai data dari ukuran pusatnya.                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA PENTING?                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dataset A: 48, 49, 50, 51, 52    Mean = 50                     │   │
│  │  Dataset B: 10, 30, 50, 70, 90    Mean = 50                     │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │  Keduanya punya MEAN SAMA, tapi BERBEDA sekali!        │    │   │
│  │  │  A: data sangat TERPUSAT                                │    │   │
│  │  │  B: data sangat TERSEBAR                                │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │        A: ──│●●●●●│──            B: ──●────●────●────●────●──   │   │
│  │            48 ↔ 52                    10        50        90    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UKURAN PENYEBARAN YANG AKAN DIPELAJARI:                               │
│                                                                         │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐              │
│  │    RANGE      │  │   KUARTIL &   │  │   VARIANS &   │              │
│  │  (Jangkauan)  │  │  PERSENTIL    │  │  STD DEVIASI  │              │
│  │               │  │               │  │               │              │
│  │  Range, IQR   │  │  Q1, Q2, Q3   │  │  σ², σ, s², s │              │
│  └───────────────┘  └───────────────┘  └───────────────┘              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Range (Jangkauan)

### 2.1 Definisi Range

```
RANGE (JANGKAUAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Range adalah selisih antara nilai MAKSIMUM dan nilai MINIMUM.         │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     R = X_max - X_min                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  Data: 65, 70, 72, 78, 81, 83, 85, 88, 91, 92                         │
│                                                                         │
│  X_max = 92                                                            │
│  X_min = 65                                                            │
│  Range = 92 - 65 = 27                                                  │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Mudah dihitung                                              │   │
│  │  ✓ Mudah dipahami                                              │   │
│  │  ✗ SANGAT sensitif terhadap outlier                           │   │
│  │  ✗ Hanya menggunakan 2 nilai (tidak informatif)               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Kuartil dan Persentil

### 3.1 Definisi Kuartil

```
KUARTIL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Kuartil membagi data terurut menjadi EMPAT BAGIAN SAMA.              │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           Q1          Q2          Q3                            │   │
│  │            │           │           │                            │   │
│  │            ▼           ▼           ▼                            │   │
│  │  ┌─────────┬─────────┬─────────┬─────────┐                      │   │
│  │  │   25%   │   25%   │   25%   │   25%   │                      │   │
│  │  └─────────┴─────────┴─────────┴─────────┘                      │   │
│  │  Min      Q1        Q2/Md      Q3       Max                     │   │
│  │                                                                  │   │
│  │  Q1 = Kuartil 1 (25% data di bawahnya)                         │   │
│  │  Q2 = Kuartil 2 = MEDIAN (50% data di bawahnya)                │   │
│  │  Q3 = Kuartil 3 (75% data di bawahnya)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Cara Menghitung Kuartil

```
MENGHITUNG KUARTIL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE (untuk data tak berkelompok):                                  │
│                                                                         │
│  1. Urutkan data dari kecil ke besar                                   │
│  2. Hitung posisi kuartil:                                             │
│                                                                         │
│     Posisi Q1 = (n + 1) × 1/4                                          │
│     Posisi Q2 = (n + 1) × 2/4 = (n + 1) × 1/2                         │
│     Posisi Q3 = (n + 1) × 3/4                                          │
│                                                                         │
│  3. Jika posisi tidak bulat, interpolasi linear                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH:                                                               │
│  Data: 2, 4, 7, 9, 10, 12, 15, 18, 22, 25, 30                         │
│  n = 11                                                                 │
│                                                                         │
│  Posisi Q1 = (11 + 1) × 1/4 = 3                                        │
│  Q1 = nilai ke-3 = 7                                                   │
│                                                                         │
│  Posisi Q2 = (11 + 1) × 1/2 = 6                                        │
│  Q2 = nilai ke-6 = 12 (ini juga median)                                │
│                                                                         │
│  Posisi Q3 = (11 + 1) × 3/4 = 9                                        │
│  Q3 = nilai ke-9 = 22                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Interquartile Range (IQR)

```
INTERQUARTILE RANGE (IQR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  IQR adalah selisih antara Q3 dan Q1, menunjukkan rentang             │
│  50% data di tengah.                                                   │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     IQR = Q3 - Q1                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       ◄───────────── IQR ─────────────►                         │   │
│  │                                                                  │   │
│  │  Min        Q1                  Q3        Max                   │   │
│  │   │         │                   │         │                     │   │
│  │   ●─────────┼═══════════════════┼─────────●                     │   │
│  │             │                   │                               │   │
│  │           ┌─┴───────────────────┴─┐                             │   │
│  │           │     50% data tengah   │                             │   │
│  │           └───────────────────────┘                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH dari data sebelumnya:                                          │
│  Q1 = 7, Q3 = 22                                                       │
│  IQR = 22 - 7 = 15                                                     │
│                                                                         │
│  KEGUNAAN:                                                             │
│  • Mendeteksi OUTLIER (nilai ekstrem)                                 │
│  • Outlier = nilai < Q1 - 1.5×IQR  atau  > Q3 + 1.5×IQR              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Persentil

```
PERSENTIL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Persentil membagi data menjadi 100 bagian sama.                      │
│  P_k = nilai di mana k% data berada di bawahnya.                      │
│                                                                         │
│  HUBUNGAN DENGAN KUARTIL:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Q1 = P_25   (persentil ke-25)                                 │   │
│  │  Q2 = P_50   (persentil ke-50 = median)                        │   │
│  │  Q3 = P_75   (persentil ke-75)                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RUMUS POSISI PERSENTIL:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    k                                            │   │
│  │  Posisi P_k = ─────── × (n + 1)                                │   │
│  │                  100                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  P_90 = Persentil ke-90                                                │
│  Artinya: 90% data berada di bawah nilai ini                          │
│                                                                         │
│  PENGGUNAAN UMUM:                                                      │
│  • Percentile tinggi badan anak (growth chart)                        │
│  • Percentile skor tes (SAT, GRE)                                     │
│  • Analisis performa (top 10%, bottom 10%)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Varians

### 4.1 Definisi Varians

```
VARIANS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Varians adalah rata-rata dari KUADRAT DEVIASI setiap nilai           │
│  terhadap mean.                                                         │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Varians POPULASI:          Varians SAMPEL:                     │   │
│  │                                                                  │   │
│  │       Σ(xᵢ - μ)²                 Σ(xᵢ - x̄)²                    │   │
│  │  σ² = ──────────             s² = ──────────                    │   │
│  │           N                         n - 1                       │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  xᵢ = nilai data ke-i                                          │   │
│  │  μ  = mean populasi                                             │   │
│  │  x̄  = mean sampel                                              │   │
│  │  N  = ukuran populasi                                           │   │
│  │  n  = ukuran sampel                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA SAMPEL DIBAGI (n-1)?                                          │
│  • Disebut "Bessel's Correction"                                      │
│  • Membuat estimasi varians menjadi UNBIASED                          │
│  • (n-1) disebut "degrees of freedom"                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Perhitungan Varians

```
CONTOH: MENGHITUNG VARIANS SAMPEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data nilai ujian: 72, 78, 80, 85, 90                                  │
│  n = 5                                                                  │
│                                                                         │
│  LANGKAH 1: Hitung Mean                                                │
│             72 + 78 + 80 + 85 + 90     405                             │
│       x̄ = ─────────────────────────── = ───── = 81                    │
│                      5                    5                             │
│                                                                         │
│  LANGKAH 2: Hitung Deviasi dan Kuadrat Deviasi                         │
│                                                                         │
│  ┌────────┬──────────────┬───────────────────┐                         │
│  │   xᵢ   │  xᵢ - x̄     │  (xᵢ - x̄)²       │                         │
│  ├────────┼──────────────┼───────────────────┤                         │
│  │   72   │  72-81 = -9  │  (-9)² = 81       │                         │
│  │   78   │  78-81 = -3  │  (-3)² = 9        │                         │
│  │   80   │  80-81 = -1  │  (-1)² = 1        │                         │
│  │   85   │  85-81 = 4   │  (4)² = 16        │                         │
│  │   90   │  90-81 = 9   │  (9)² = 81        │                         │
│  ├────────┼──────────────┼───────────────────┤                         │
│  │  Total │      0       │      188          │                         │
│  └────────┴──────────────┴───────────────────┘                         │
│                                                                         │
│  LANGKAH 3: Hitung Varians                                             │
│         Σ(xᵢ - x̄)²     188                                            │
│   s² = ───────────── = ───── = 47                                      │
│           n - 1         4                                               │
│                                                                         │
│  Varians sampel = 47                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Rumus Alternatif Varians

```
RUMUS ALTERNATIF (Computational Formula)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk mempermudah perhitungan:                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │            Σxᵢ² - (Σxᵢ)²/n                                     │   │
│  │     s² = ─────────────────────                                  │   │
│  │                n - 1                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH dengan data yang sama:                                         │
│  Data: 72, 78, 80, 85, 90                                              │
│                                                                         │
│  Σxᵢ = 405                                                             │
│  Σxᵢ² = 72² + 78² + 80² + 85² + 90²                                   │
│       = 5184 + 6084 + 6400 + 7225 + 8100 = 32993                      │
│                                                                         │
│        32993 - (405)²/5     32993 - 32805     188                      │
│  s² = ────────────────── = ────────────── = ───── = 47                │
│             5 - 1                4            4                         │
│                                                                         │
│  SAMA dengan hasil sebelumnya!                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Standar Deviasi

### 5.1 Definisi Standar Deviasi

```
STANDAR DEVIASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Standar Deviasi adalah AKAR KUADRAT dari varians.                    │
│  Satuan sama dengan satuan data asli.                                  │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Populasi:                   Sampel:                            │   │
│  │                                                                  │   │
│  │  σ = √σ² = √[Σ(xᵢ-μ)²/N]    s = √s² = √[Σ(xᵢ-x̄)²/(n-1)]       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH (lanjutan):                                                    │
│  s² = 47                                                               │
│  s  = √47 ≈ 6.86                                                       │
│                                                                         │
│  INTERPRETASI:                                                         │
│  "Nilai ujian memiliki standar deviasi 6.86 poin"                     │
│  Artinya: rata-rata penyimpangan dari mean adalah sekitar 6.86 poin  │
│                                                                         │
│  MENGAPA STANDAR DEVIASI LEBIH SERING DIGUNAKAN?                       │
│  • Satuannya SAMA dengan data asli                                    │
│  • Lebih mudah diinterpretasikan                                      │
│  • Varians dalam satuan kuadrat (sulit diinterpretasi)               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Aturan Empiris (68-95-99.7 Rule)

```
ATURAN EMPIRIS (UNTUK DISTRIBUSI NORMAL)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk data yang berdistribusi NORMAL:                                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                        ╱╲                                        │   │
│  │                       ╱  ╲                                       │   │
│  │                      ╱    ╲                                      │   │
│  │                     ╱      ╲                                     │   │
│  │                    ╱        ╲                                    │   │
│  │                   ╱          ╲                                   │   │
│  │        ─────────╱────────────╲────────                          │   │
│  │        ◄────────── 68% ──────────►                              │   │
│  │    ◄─────────────── 95% ───────────────►                        │   │
│  │ ◄──────────────────── 99.7% ────────────────────►               │   │
│  │                                                                  │   │
│  │        μ-3σ   μ-2σ   μ-σ    μ    μ+σ   μ+2σ   μ+3σ             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  • ~68% data berada dalam 1 standar deviasi dari mean (μ ± σ)         │
│  • ~95% data berada dalam 2 standar deviasi dari mean (μ ± 2σ)        │
│  • ~99.7% data berada dalam 3 standar deviasi dari mean (μ ± 3σ)      │
│                                                                         │
│  CONTOH:                                                               │
│  Jika mean = 81, std dev = 6.86                                        │
│  • 68% nilai berada antara 74.14 - 87.86                              │
│  • 95% nilai berada antara 67.28 - 94.72                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Koefisien Variasi

### 6.1 Definisi dan Rumus

```
KOEFISIEN VARIASI (CV)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Koefisien Variasi adalah ukuran penyebaran RELATIF yang              │
│  dinyatakan dalam PERSEN dari mean.                                    │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                s                                                │   │
│  │     CV = ─────── × 100%                                         │   │
│  │               x̄                                                 │   │
│  │                                                                  │   │
│  │  atau untuk populasi:                                           │   │
│  │                σ                                                │   │
│  │     CV = ─────── × 100%                                         │   │
│  │               μ                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN UTAMA:                                                       │
│  • Membandingkan variabilitas data dengan SATUAN BERBEDA              │
│  • Membandingkan variabilitas data dengan SKALA BERBEDA               │
│                                                                         │
│  INTERPRETASI:                                                         │
│  • CV kecil → data relatif HOMOGEN                                    │
│  • CV besar → data relatif HETEROGEN                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Penggunaan CV

```
CONTOH: MEMBANDINGKAN VARIABILITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Masalah: Manakah yang lebih bervariasi, tinggi badan atau berat      │
│           badan mahasiswa?                                              │
│                                                                         │
│  ┌──────────────────┬───────────────┬───────────────┬────────────────┐ │
│  │     Variabel     │  Mean (x̄)    │  Std Dev (s)  │    CV          │ │
│  ├──────────────────┼───────────────┼───────────────┼────────────────┤ │
│  │ Tinggi Badan     │   170 cm      │    6 cm       │ 6/170 = 3.5%   │ │
│  │ Berat Badan      │   65 kg       │    8 kg       │ 8/65 = 12.3%   │ │
│  └──────────────────┴───────────────┴───────────────┴────────────────┘ │
│                                                                         │
│  ANALISIS:                                                             │
│  Meskipun standar deviasi berat badan (8 kg) lebih besar dari         │
│  tinggi badan (6 cm), CV menunjukkan bahwa BERAT BADAN                │
│  relatif LEBIH BERVARIASI (12.3%) dibanding tinggi badan (3.5%)       │
│                                                                         │
│  Mengapa hal ini penting?                                              │
│  • Tinggi dan berat memiliki satuan berbeda (cm vs kg)                │
│  • CV memungkinkan perbandingan yang FAIR                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Ukuran Penyebaran untuk Data Berkelompok

### 7.1 Varians Data Berkelompok

```
VARIANS DATA BERKELOMPOK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        Σfᵢ(xᵢ - x̄)²              Σfᵢxᵢ² - (Σfᵢxᵢ)²/n           │   │
│  │  s² = ──────────────    atau    ─────────────────────           │   │
│  │           n - 1                        n - 1                    │   │
│  │                                                                  │   │
│  │  dimana:                                                        │   │
│  │  fᵢ = frekuensi kelas ke-i                                     │   │
│  │  xᵢ = nilai tengah kelas ke-i                                  │   │
│  │  n  = Σfᵢ = total frekuensi                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Contoh Perhitungan

```
CONTOH: VARIANS DATA BERKELOMPOK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────┬────────┬──────┬────────┬──────────┬─────────────────────┐ │
│  │ Interval│  xᵢ    │  fᵢ  │ fᵢxᵢ   │  fᵢxᵢ²   │ fᵢ(xᵢ-x̄)²          │ │
│  ├─────────┼────────┼──────┼────────┼──────────┼─────────────────────┤ │
│  │  60-69  │  64.5  │   4  │  258   │  16641   │ 4(64.5-78)²=729     │ │
│  │  70-79  │  74.5  │   8  │  596   │  44402   │ 8(74.5-78)²=98      │ │
│  │  80-89  │  84.5  │  12  │ 1014   │  85683   │ 12(84.5-78)²=507    │ │
│  │  90-99  │  94.5  │   6  │  567   │  53582   │ 6(94.5-78)²=1634    │ │
│  ├─────────┼────────┼──────┼────────┼──────────┼─────────────────────┤ │
│  │ Total   │   -    │  30  │ 2435   │ 200308   │      2968           │ │
│  └─────────┴────────┴──────┴────────┴──────────┴─────────────────────┘ │
│                                                                         │
│  Mean: x̄ = 2435/30 ≈ 81.17                                            │
│                                                                         │
│  Varians (metode langsung):                                            │
│         Σfᵢ(xᵢ - x̄)²     2968                                         │
│   s² = ────────────── = ────── ≈ 102.34                                │
│            n - 1          29                                            │
│                                                                         │
│  Standar Deviasi:                                                      │
│   s = √102.34 ≈ 10.12                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Tabel Ringkasan Ukuran Penyebaran

```
RINGKASAN UKURAN PENYEBARAN

┌──────────────────┬────────────────────────────────────────────────────┐
│   Ukuran         │  Karakteristik                                     │
├──────────────────┼────────────────────────────────────────────────────┤
│ Range            │ • Paling sederhana                                 │
│ (R = Max - Min)  │ • Sangat sensitif outlier                         │
│                  │ • Hanya gunakan 2 nilai                           │
├──────────────────┼────────────────────────────────────────────────────┤
│ IQR              │ • Robust terhadap outlier                         │
│ (IQR = Q3 - Q1)  │ • Menggambarkan 50% tengah data                   │
│                  │ • Digunakan untuk deteksi outlier                 │
├──────────────────┼────────────────────────────────────────────────────┤
│ Varians          │ • Menggunakan semua data                          │
│ (s², σ²)         │ • Satuan dalam kuadrat                            │
│                  │ • Basis untuk banyak analisis                     │
├──────────────────┼────────────────────────────────────────────────────┤
│ Standar Deviasi  │ • Akar dari varians                               │
│ (s, σ)           │ • Satuan sama dengan data                         │
│                  │ • Paling umum digunakan                           │
├──────────────────┼────────────────────────────────────────────────────┤
│ Koefisien Variasi│ • Ukuran relatif (persen)                         │
│ (CV)             │ • Untuk perbandingan antar variabel               │
│                  │ • Tidak tergantung satuan                         │
└──────────────────┴────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. RANGE                                                               │
│     • R = Max - Min                                                    │
│     • Sederhana tapi sensitif outlier                                 │
│                                                                         │
│  2. KUARTIL & IQR                                                       │
│     • Q1, Q2, Q3 membagi data jadi 4 bagian                           │
│     • IQR = Q3 - Q1 (robust terhadap outlier)                         │
│     • Deteksi outlier: < Q1-1.5×IQR atau > Q3+1.5×IQR                │
│                                                                         │
│  3. VARIANS                                                            │
│     • Populasi: σ² = Σ(xᵢ-μ)²/N                                       │
│     • Sampel: s² = Σ(xᵢ-x̄)²/(n-1)                                    │
│     • Satuan dalam kuadrat                                             │
│                                                                         │
│  4. STANDAR DEVIASI                                                     │
│     • σ = √σ² untuk populasi                                          │
│     • s = √s² untuk sampel                                            │
│     • Satuan sama dengan data asli                                    │
│                                                                         │
│  5. KOEFISIEN VARIASI                                                   │
│     • CV = (s/x̄) × 100%                                               │
│     • Untuk membandingkan variabilitas antar variabel                 │
│                                                                         │
│  6. ATURAN EMPIRIS (Data Normal)                                       │
│     • 68% data dalam μ ± σ                                            │
│     • 95% data dalam μ ± 2σ                                           │
│     • 99.7% data dalam μ ± 3σ                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Data waktu (menit) pengerjaan tugas: 15, 20, 22, 25, 28, 30, 35, 40
   Hitung: Range, Q1, Q2, Q3, IQR

2. Data nilai: 65, 70, 75, 80, 85, 90
   Hitung: Varians sampel dan standar deviasi

3. Dua kelompok mahasiswa dengan data nilai:
   Kelompok A: Mean = 75, Std Dev = 8
   Kelompok B: Mean = 82, Std Dev = 10
   
   Kelompok mana yang nilainya lebih bervariasi secara relatif?

4. Data berkelompok:
   ┌─────────┬──────────┐
   │Interval │ Frekuensi│
   ├─────────┼──────────┤
   │ 40-49   │     3    │
   │ 50-59   │     7    │
   │ 60-69   │    12    │
   │ 70-79   │     8    │
   └─────────┴──────────┘
   
   Hitung standar deviasi!
```

---

## 11. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Triola, M. F. (2018). *Elementary Statistics*. Pearson.
3. Sudjana. (2005). *Metoda Statistika*. Tarsito.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Visualisasi Data Statistik**
- Histogram
- Box Plot (Diagram Kotak Garis)
- Scatter Plot
- Pie Chart dan Bar Chart
