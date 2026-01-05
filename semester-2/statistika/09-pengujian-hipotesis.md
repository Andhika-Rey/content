# Pengujian Hipotesis
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** hipotesis, uji z, uji t, p-value, signifikansi, error tipe I, error tipe II

---

## 1. Pendahuluan

```
KONSEP PENGUJIAN HIPOTESIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Prosedur statistik untuk membuat KEPUTUSAN tentang parameter          │
│  populasi berdasarkan data sampel                                       │
│                                                                         │
│  ANALOGI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PENGADILAN                    STATISTIK                        │   │
│  │  ───────────────────────────────────────────────────────────    │   │
│  │  Terdakwa dianggap tidak       H₀ dianggap benar sampai        │   │
│  │  bersalah sampai terbukti      ada bukti cukup untuk menolak   │   │
│  │                                                                  │   │
│  │  Jaksa harus membuktikan       Data harus memberikan bukti     │   │
│  │  kesalahan                     untuk menolak H₀                 │   │
│  │                                                                  │   │
│  │  "Tidak bersalah" bukan        "Tidak menolak H₀" bukan        │   │
│  │  berarti "tidak bersalah"      berarti "H₀ benar"              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH PENGUJIAN HIPOTESIS:                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ 1. Nyatakan H₀ dan H₁                                         │    │
│  │ 2. Tentukan α (tingkat signifikansi)                          │    │
│  │ 3. Pilih uji statistik yang sesuai                            │    │
│  │ 4. Tentukan daerah kritis/nilai kritis                        │    │
│  │ 5. Hitung nilai statistik uji dari data                       │    │
│  │ 6. Buat keputusan: tolak atau tidak tolak H₀                  │    │
│  │ 7. Nyatakan kesimpulan dalam konteks masalah                  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Hipotesis Nol dan Alternatif

### 2.1 Definisi H₀ dan H₁

```
HIPOTESIS NOL (H₀) DAN ALTERNATIF (H₁)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HIPOTESIS NOL (H₀):                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Pernyataan "status quo" atau "tidak ada perbedaan"          │   │
│  │  • Selalu mengandung tanda "=" (=, ≤, atau ≥)                  │   │
│  │  • Diasumsikan BENAR sampai ada bukti sebaliknya               │   │
│  │  • Contoh: μ = 100, p ≤ 0.5, μ₁ = μ₂                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HIPOTESIS ALTERNATIF (H₁ atau Hₐ):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Pernyataan yang ingin dibuktikan/didukung                   │   │
│  │  • Mengandung tanda ketidaksamaan (≠, <, atau >)              │   │
│  │  • Disimpulkan jika H₀ DITOLAK                                 │   │
│  │  • Contoh: μ ≠ 100, p > 0.5, μ₁ < μ₂                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PERUMUSAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Klaim: "Rata-rata waktu tunggu adalah 5 menit"               │   │
│  │                                                                  │   │
│  │  Jika ingin menguji apakah BERBEDA:                            │   │
│  │  H₀: μ = 5     H₁: μ ≠ 5  (two-tailed)                        │   │
│  │                                                                  │   │
│  │  Jika ingin menguji apakah LEBIH PANJANG:                      │   │
│  │  H₀: μ ≤ 5     H₁: μ > 5  (right-tailed)                      │   │
│  │                                                                  │   │
│  │  Jika ingin menguji apakah LEBIH PENDEK:                       │   │
│  │  H₀: μ ≥ 5     H₁: μ < 5  (left-tailed)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Jenis Pengujian

```
JENIS PENGUJIAN HIPOTESIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. UJI DUA SISI (TWO-TAILED TEST)                                     │
│     H₀: μ = μ₀     H₁: μ ≠ μ₀                                         │
│                                                                         │
│     Daerah Kritis:                                                      │
│           α/2                              α/2                          │
│         ┌──┐                              ┌──┐                         │
│         │▓▓│      ╱╲                     │▓▓│                          │
│         │▓▓│     ╱  ╲                    │▓▓│                          │
│     ────┴──┴────╱────╲───────────────────┴──┴────                      │
│              -z_{α/2}  0              z_{α/2}                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  2. UJI SATU SISI KANAN (RIGHT-TAILED TEST)                            │
│     H₀: μ ≤ μ₀     H₁: μ > μ₀                                         │
│                                                                         │
│     Daerah Kritis:                                                      │
│                                               α                         │
│                  ╱╲                        ┌────┐                       │
│                 ╱  ╲                       │▓▓▓▓│                       │
│     ───────────╱────╲──────────────────────┴────┴──                    │
│                0                         z_α                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  3. UJI SATU SISI KIRI (LEFT-TAILED TEST)                              │
│     H₀: μ ≥ μ₀     H₁: μ < μ₀                                         │
│                                                                         │
│     Daerah Kritis:                                                      │
│         α                                                               │
│     ┌────┐               ╱╲                                            │
│     │▓▓▓▓│              ╱  ╲                                           │
│     ┴────┴─────────────╱────╲─────────────                             │
│          -z_α          0                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Error dalam Pengujian Hipotesis

```
ERROR TIPE I DAN TIPE II

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TABEL KEPUTUSAN:                                                       │
│  ┌────────────────────┬─────────────────┬─────────────────┐            │
│  │                    │  H₀ BENAR       │  H₀ SALAH       │            │
│  │    KEPUTUSAN       │  (sebenarnya)   │  (sebenarnya)   │            │
│  ├────────────────────┼─────────────────┼─────────────────┤            │
│  │ Tidak Tolak H₀     │  BENAR ✓        │  ERROR TIPE II  │            │
│  │                    │  (1 - α)        │  (β)            │            │
│  ├────────────────────┼─────────────────┼─────────────────┤            │
│  │ Tolak H₀           │  ERROR TIPE I   │  BENAR ✓        │            │
│  │                    │  (α)            │  (1 - β = Power)│            │
│  └────────────────────┴─────────────────┴─────────────────┘            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  ERROR TIPE I (α - Alpha):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Menolak H₀ padahal H₀ BENAR                                 │   │
│  │  • "False Positive" / "False Alarm"                            │   │
│  │  • Probabilitas = α (tingkat signifikansi)                     │   │
│  │  • Contoh: Mendiagnosis penyakit padahal sehat                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ERROR TIPE II (β - Beta):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Tidak menolak H₀ padahal H₀ SALAH                           │   │
│  │  • "False Negative" / "Missed Detection"                       │   │
│  │  • Probabilitas = β                                            │   │
│  │  • Contoh: Tidak mendiagnosis penyakit padahal sakit           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POWER OF TEST = 1 - β                                                 │
│  Kemampuan uji mendeteksi H₀ salah (menolak saat memang salah)        │
│                                                                         │
│  HUBUNGAN α DAN β:                                                     │
│  • α ↓ → β ↑ (trade-off)                                              │
│  • Untuk menurunkan keduanya: PERBESAR n                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Tingkat Signifikansi (α) dan P-Value

### 4.1 Tingkat Signifikansi

```
TINGKAT SIGNIFIKANSI (α)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Probabilitas maksimal Error Tipe I yang dapat ditoleransi             │
│                                                                         │
│  NILAI α YANG UMUM:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     α = 0.10   (10%)  → kurang ketat                           │   │
│  │     α = 0.05   (5%)   → standar umum                           │   │
│  │     α = 0.01   (1%)   → ketat                                  │   │
│  │     α = 0.001  (0.1%) → sangat ketat (medis, farmasi)          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PEMILIHAN α TERGANTUNG PADA:                                          │
│  • Konsekuensi Error Tipe I                                            │
│  • Standar di bidang ilmu tersebut                                     │
│  • Pertimbangan praktis (ukuran sampel, biaya)                         │
│                                                                         │
│  NILAI KRITIS UNTUK BERBAGAI α:                                        │
│  ┌─────────┬──────────────┬──────────────┬──────────────┐              │
│  │    α    │  Two-tailed  │  Right-tail  │  Left-tail   │              │
│  │         │   z_{α/2}    │    z_α       │   -z_α       │              │
│  ├─────────┼──────────────┼──────────────┼──────────────┤              │
│  │  0.10   │   ±1.645     │    1.28      │    -1.28     │              │
│  │  0.05   │   ±1.96      │    1.645     │    -1.645    │              │
│  │  0.01   │   ±2.576     │    2.33      │    -2.33     │              │
│  └─────────┴──────────────┴──────────────┴──────────────┘              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 P-Value

```
P-VALUE (NILAI-P)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Probabilitas memperoleh statistik uji SEEXTREM atau LEBIH     │   │
│  │  ekstrem dari yang diamati, dengan ASUMSI H₀ BENAR             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • P-value KECIL → bukti KUAT melawan H₀                              │
│  • P-value BESAR → bukti LEMAH melawan H₀                             │
│                                                                         │
│  ATURAN KEPUTUSAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Jika p-value ≤ α  →  TOLAK H₀                               │   │
│  │     Jika p-value > α  →  TIDAK TOLAK H₀                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI P-VALUE (Right-tailed):                                   │
│                                                                         │
│                   ╱╲                                                    │
│                  ╱  ╲                                                   │
│                 ╱    ╲ ▓▓▓▓▓  ← area = p-value                        │
│     ───────────╱──────╲▓▓▓▓▓──                                         │
│                        │                                               │
│                   z_observed                                            │
│                                                                         │
│  PEDOMAN INTERPRETASI P-VALUE:                                         │
│  ┌────────────────────┬────────────────────────────────────┐           │
│  │     p-value        │     Interpretasi                   │           │
│  ├────────────────────┼────────────────────────────────────┤           │
│  │     > 0.10         │     Tidak ada bukti melawan H₀    │           │
│  │     0.05 - 0.10    │     Bukti lemah melawan H₀        │           │
│  │     0.01 - 0.05    │     Bukti moderat melawan H₀      │           │
│  │     0.001 - 0.01   │     Bukti kuat melawan H₀         │           │
│  │     < 0.001        │     Bukti sangat kuat melawan H₀  │           │
│  └────────────────────┴────────────────────────────────────┘           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Uji Z untuk Mean

### 5.1 Rumus dan Prosedur

```
UJI Z UNTUK MEAN (σ DIKETAHUI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYARAT PENGGUNAAN UJI Z:                                               │
│  • σ populasi DIKETAHUI                                                 │
│  • n ≥ 30 (CLT berlaku) ATAU populasi normal                           │
│                                                                         │
│  STATISTIK UJI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           x̄ - μ₀                                                 │   │
│  │     z = ──────────                                               │   │
│  │           σ / √n                                                 │   │
│  │                                                                  │   │
│  │  dimana:                                                         │   │
│  │  x̄ = mean sampel                                                │   │
│  │  μ₀ = nilai mean di H₀                                          │   │
│  │  σ = standar deviasi populasi                                   │   │
│  │  n = ukuran sampel                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATURAN KEPUTUSAN (dengan nilai kritis):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Two-tailed (H₁: μ ≠ μ₀):                                      │   │
│  │     Tolak H₀ jika |z| > z_{α/2}                                 │   │
│  │                                                                  │   │
│  │  Right-tailed (H₁: μ > μ₀):                                     │   │
│  │     Tolak H₀ jika z > z_α                                       │   │
│  │                                                                  │   │
│  │  Left-tailed (H₁: μ < μ₀):                                      │   │
│  │     Tolak H₀ jika z < -z_α                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Uji Z

```
CONTOH: UJI Z UNTUK MEAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                  │
│  Produsen baterai klaim umur baterai rata-rata 300 jam dengan          │
│  σ = 20 jam. Sampel 36 baterai menunjukkan rata-rata 292 jam.          │
│  Dengan α = 0.05, apakah klaim produsen terlalu tinggi?               │
│                                                                         │
│  LANGKAH PENYELESAIAN:                                                  │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  1. HIPOTESIS:                                                          │
│     H₀: μ ≥ 300 (klaim produsen benar)                                 │
│     H₁: μ < 300 (klaim terlalu tinggi) → LEFT-TAILED                   │
│                                                                         │
│  2. TINGKAT SIGNIFIKANSI:                                               │
│     α = 0.05                                                            │
│     Nilai kritis: -z_{0.05} = -1.645                                    │
│                                                                         │
│  3. STATISTIK UJI:                                                      │
│           x̄ - μ₀        292 - 300       -8                             │
│     z = ────────── = ──────────── = ─────── = -2.4                     │
│          σ / √n        20 / √36       3.33                              │
│                                                                         │
│  4. KEPUTUSAN:                                                          │
│     z = -2.4 < -1.645 = -z_α                                           │
│     z berada di DAERAH KRITIS                                          │
│     → TOLAK H₀                                                          │
│                                                                         │
│  5. P-VALUE:                                                            │
│     p-value = P(Z < -2.4) = 0.0082                                     │
│     0.0082 < 0.05 → Tolak H₀                                           │
│                                                                         │
│  6. KESIMPULAN:                                                         │
│     Ada bukti signifikan bahwa rata-rata umur baterai kurang          │
│     dari 300 jam. Klaim produsen terlalu tinggi.                       │
│                                                                         │
│  VISUALISASI:                                                           │
│         α=0.05                                                          │
│     ┌────┐           ╱╲                                                │
│     │▓▓▓▓│          ╱  ╲                                               │
│     ┴────┴─────────╱────╲─────                                         │
│     -2.4  -1.645   0                                                   │
│      ↑                                                                  │
│    z_obs                                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Uji T untuk Mean

### 6.1 Distribusi t dan Rumus

```
UJI T UNTUK MEAN (σ TIDAK DIKETAHUI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN MENGGUNAKAN UJI T:                                               │
│  • σ populasi TIDAK DIKETAHUI (menggunakan s)                          │
│  • n < 30 dan/atau populasi mendekati normal                           │
│                                                                         │
│  DISTRIBUSI T:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Mirip normal tapi EKOR LEBIH TEBAL                          │   │
│  │  • Parameter: df = n - 1 (degrees of freedom)                  │   │
│  │  • Semakin besar df, semakin mendekati normal                  │   │
│  │  • df > 30: t ≈ z                                               │   │
│  │                                                                  │   │
│  │        │    Normal (z)                                          │   │
│  │        │      ╱╲                                                │   │
│  │        │     ╱  ╲   t (df kecil)                                │   │
│  │        │    ╱ ╱╲ ╲                                              │   │
│  │        │   ╱ ╱  ╲ ╲                                             │   │
│  │        └──╱─╱────╲─╲──                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STATISTIK UJI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           x̄ - μ₀                                                 │   │
│  │     t = ──────────     df = n - 1                                │   │
│  │           s / √n                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NILAI KRITIS t (sebagian):                                            │
│  ┌────────┬───────────────────────────────────────┐                    │
│  │   df   │  α=0.10  │  α=0.05  │  α=0.01        │                    │
│  │        │  (1-tail)│  (1-tail)│  (1-tail)      │                    │
│  ├────────┼──────────┼──────────┼────────────────┤                    │
│  │    5   │   1.476  │   2.015  │   3.365        │                    │
│  │   10   │   1.372  │   1.812  │   2.764        │                    │
│  │   20   │   1.325  │   1.725  │   2.528        │                    │
│  │   30   │   1.310  │   1.697  │   2.457        │                    │
│  │   ∞    │   1.282  │   1.645  │   2.326        │                    │
│  └────────┴──────────┴──────────┴────────────────┘                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Uji T

```
CONTOH: UJI T UNTUK MEAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOAL:                                                                  │
│  Sampel 16 siswa memiliki rata-rata nilai 78 dengan s = 8.             │
│  Apakah rata-rata populasi berbeda dari 75? (α = 0.05)                 │
│                                                                         │
│  LANGKAH PENYELESAIAN:                                                  │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  1. HIPOTESIS:                                                          │
│     H₀: μ = 75                                                          │
│     H₁: μ ≠ 75  → TWO-TAILED                                           │
│                                                                         │
│  2. TINGKAT SIGNIFIKANSI:                                               │
│     α = 0.05, df = 16 - 1 = 15                                          │
│     Nilai kritis: t_{0.025, 15} = ±2.131                                │
│                                                                         │
│  3. STATISTIK UJI:                                                      │
│           x̄ - μ₀       78 - 75       3                                 │
│     t = ────────── = ────────── = ───── = 1.5                          │
│          s / √n        8 / √16      2                                   │
│                                                                         │
│  4. KEPUTUSAN:                                                          │
│     |t| = 1.5 < 2.131 = t_{0.025, 15}                                   │
│     t TIDAK berada di daerah kritis                                    │
│     → TIDAK TOLAK H₀                                                    │
│                                                                         │
│  5. P-VALUE (dari tabel/kalkulator):                                    │
│     p-value ≈ 0.154                                                     │
│     0.154 > 0.05 → Tidak Tolak H₀                                      │
│                                                                         │
│  6. KESIMPULAN:                                                         │
│     Tidak ada bukti cukup bahwa rata-rata nilai populasi               │
│     berbeda dari 75.                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Uji Z untuk Proporsi

```
UJI Z UNTUK PROPORSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYARAT:                                                                │
│  • np₀ ≥ 5 dan n(1-p₀) ≥ 5 (aproksimasi normal valid)                 │
│                                                                         │
│  STATISTIK UJI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           p̂ - p₀                                                 │   │
│  │     z = ─────────────────                                        │   │
│  │          _____________                                           │   │
│  │         ╱ p₀(1-p₀)                                               │   │
│  │        ╱  ──────────                                             │   │
│  │      ╲╱       n                                                  │   │
│  │                                                                  │   │
│  │  dimana:                                                         │   │
│  │  p̂ = proporsi sampel = x/n                                       │   │
│  │  p₀ = proporsi di H₀                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ─────────────────────────────────────────────────────────────────     │
│  Dari 200 konsumen, 130 (65%) menyukai produk baru.                    │
│  Apakah proporsi > 60%? (α = 0.05)                                     │
│                                                                         │
│  H₀: p ≤ 0.60     H₁: p > 0.60 (Right-tailed)                         │
│                                                                         │
│         0.65 - 0.60           0.05                                      │
│  z = ───────────────── = ─────────── = 1.44                            │
│       √(0.6×0.4/200)       0.0346                                       │
│                                                                         │
│  Nilai kritis: z_{0.05} = 1.645                                         │
│  z = 1.44 < 1.645                                                       │
│  → TIDAK TOLAK H₀                                                       │
│                                                                         │
│  Tidak ada bukti cukup bahwa proporsi > 60%                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Panduan Memilih Uji Statistik

```
PANDUAN PEMILIHAN UJI STATISTIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          ┌──────────────────┐                          │
│                          │   Jenis Data?    │                          │
│                          └────────┬─────────┘                          │
│                     ┌─────────────┴─────────────┐                      │
│                     ▼                           ▼                      │
│              ┌──────────┐                ┌──────────┐                  │
│              │  Mean    │                │ Proporsi │                  │
│              └────┬─────┘                └────┬─────┘                  │
│                   │                           │                        │
│           ┌───────┴───────┐                   │                        │
│           ▼               ▼                   ▼                        │
│     ┌───────────┐   ┌───────────┐      ┌───────────┐                  │
│     │ σ known?  │   │ σ unknown │      │   UJI Z   │                  │
│     │    YES    │   │   (use s) │      │  PROPORSI │                  │
│     └─────┬─────┘   └─────┬─────┘      └───────────┘                  │
│           ▼               ▼                                            │
│     ┌───────────┐   ┌───────────┐                                     │
│     │   UJI Z   │   │   UJI T   │                                     │
│     │   MEAN    │   │   MEAN    │                                     │
│     └───────────┘   └───────────┘                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  RINGKASAN:                                                             │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │     Situasi     │              Gunakan                          │   │
│  ├─────────────────┼───────────────────────────────────────────────┤   │
│  │  Mean, σ known  │  Uji Z: z = (x̄ - μ₀) / (σ/√n)                │   │
│  │  Mean, σ unknown│  Uji t: t = (x̄ - μ₀) / (s/√n), df = n-1     │   │
│  │  Proporsi       │  Uji Z: z = (p̂ - p₀) / √(p₀q₀/n)             │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN PENGUJIAN HIPOTESIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. HIPOTESIS                                                           │
│     • H₀: status quo (mengandung =)                                    │
│     • H₁: yang ingin dibuktikan (mengandung ≠, <, atau >)             │
│                                                                         │
│  2. JENIS UJI                                                           │
│     • Two-tailed: H₁ mengandung ≠                                      │
│     • One-tailed: H₁ mengandung < atau >                               │
│                                                                         │
│  3. ERROR                                                               │
│     • Tipe I (α): tolak H₀ padahal benar                               │
│     • Tipe II (β): tidak tolak H₀ padahal salah                        │
│     • Power = 1 - β                                                     │
│                                                                         │
│  4. KEPUTUSAN                                                           │
│     • Metode nilai kritis: bandingkan statistik vs nilai kritis       │
│     • Metode p-value: tolak H₀ jika p-value ≤ α                       │
│                                                                         │
│  5. UJI Z vs UJI T                                                      │
│     • Uji Z: σ diketahui atau n besar                                  │
│     • Uji t: σ tidak diketahui, gunakan s, df = n-1                   │
│                                                                         │
│  6. KESIMPULAN                                                          │
│     • "Tolak H₀": ada bukti signifikan mendukung H₁                   │
│     • "Tidak tolak H₀": tidak cukup bukti untuk H₁                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Rata-rata nilai ujian nasional diharapkan 65. Sampel 49 siswa
   menghasilkan rata-rata 67 dengan σ = 14. Dengan α = 0.05,
   apakah rata-rata lebih tinggi dari 65?
   
2. Produsen klaim rata-rata umur produk 2 tahun. Sampel 25 produk
   menunjukkan rata-rata 1.8 tahun dengan s = 0.4 tahun.
   Dengan α = 0.01, uji apakah klaim terlalu tinggi.

3. Dari 500 responden survei, 275 setuju dengan kebijakan.
   Dengan α = 0.05, uji apakah proporsi setuju berbeda dari 50%.

4. Jelaskan perbedaan Error Tipe I dan Error Tipe II.
   Berikan contoh masing-masing dalam konteks medis.

5. Kapan menggunakan uji Z dan kapan menggunakan uji t untuk
   pengujian mean? Jelaskan.
```

---

## 11. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Devore, J. L. (2015). *Probability and Statistics*. Cengage Learning.
3. Montgomery, D. C. (2017). *Applied Statistics*. Wiley.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Korelasi dan Regresi**
- Korelasi Pearson
- Regresi linear sederhana
- Interpretasi koefisien determinasi (R²)
- Analisis residual
