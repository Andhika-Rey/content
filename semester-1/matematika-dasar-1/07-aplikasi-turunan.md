# Aplikasi Turunan
**Persona:** Dr. Ir. Slamet Widodo, M.T.
**Mata Kuliah:** Matematika Dasar 1
**Kode:** 01195
**SKS:** 3
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** optimisasi, maksimum, minimum, titik kritis, laju perubahan, titik belok, kurva

---

## 1. Pendahuluan

```
APLIKASI TURUNAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Turunan memiliki banyak APLIKASI PRAKTIS dalam berbagai bidang.       │
│                                                                         │
│  APLIKASI UTAMA:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. OPTIMISASI                                                  │   │
│  │     ├── Mencari nilai maksimum/minimum                         │   │
│  │     ├── Memaksimalkan laba, meminimalkan biaya                 │   │
│  │     └── Desain optimal (luas, volume)                          │   │
│  │                                                                  │   │
│  │  2. LAJU PERUBAHAN TERKAIT                                      │   │
│  │     ├── Kecepatan, percepatan                                  │   │
│  │     └── Laju pertumbuhan/peluruhan                             │   │
│  │                                                                  │   │
│  │  3. SKETSA KURVA                                                │   │
│  │     ├── Naik/turun                                             │   │
│  │     ├── Cekung ke atas/bawah                                   │   │
│  │     └── Titik belok                                            │   │
│  │                                                                  │   │
│  │  4. APROKSIMASI LINEAR                                          │   │
│  │     └── Estimasi nilai fungsi                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Menentukan titik kritis dan nilai ekstrem                    │   │
│  │ • Menerapkan uji turunan pertama dan kedua                     │   │
│  │ • Menyelesaikan masalah optimisasi                             │   │
│  │ • Menganalisis kecekungan dan titik belok                      │   │
│  │ • Mensketsa grafik fungsi                                      │   │
│  │ • Menghitung laju perubahan terkait                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Titik Kritis dan Nilai Ekstrem

```
TITIK KRITIS DAN NILAI EKSTREM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI TITIK KRITIS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Titik x = c adalah TITIK KRITIS dari f jika:                  │   │
│  │                                                                  │   │
│  │  1. f'(c) = 0   (garis singgung horizontal)                    │   │
│  │     atau                                                        │   │
│  │  2. f'(c) tidak ada                                             │   │
│  │                                                                  │   │
│  │  dan c ada dalam domain f.                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS NILAI EKSTREM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MAKSIMUM LOKAL:             MINIMUM LOKAL:                     │   │
│  │       y                           y                             │   │
│  │       │    ●───                   │                             │   │
│  │       │   ╱ ╲                     │───●                         │   │
│  │       │  ╱   ╲                    │  ╱ ╲                        │   │
│  │       │ ╱     ╲                   │ ╱   ╲                       │   │
│  │  ─────┼─────────── x         ─────┼─────────── x                │   │
│  │  f(c) ≥ f(x) di sekitar c    f(c) ≤ f(x) di sekitar c          │   │
│  │                                                                  │   │
│  │  MAKSIMUM GLOBAL:            MINIMUM GLOBAL:                    │   │
│  │  Nilai f terbesar            Nilai f terkecil                   │   │
│  │  di SELURUH domain           di SELURUH domain                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEOREMA NILAI EKSTREM:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Jika f kontinu pada interval TERTUTUP [a, b],                 │   │
│  │  maka f memiliki maksimum dan minimum global di [a, b].        │   │
│  │                                                                  │   │
│  │  Nilai ekstrem terjadi di:                                      │   │
│  │  1. Titik kritis di dalam (a, b), atau                         │   │
│  │  2. Titik ujung a dan b                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f(x) = x³ - 3x² - 9x + 5 pada [-2, 4]                         │   │
│  │                                                                  │   │
│  │  f'(x) = 3x² - 6x - 9 = 3(x² - 2x - 3) = 3(x-3)(x+1)          │   │
│  │                                                                  │   │
│  │  Titik kritis: f'(x) = 0                                        │   │
│  │  x = 3 atau x = -1                                              │   │
│  │                                                                  │   │
│  │  Evaluasi di titik kritis dan ujung:                           │   │
│  │  f(-2) = -8 - 12 + 18 + 5 = 3                                  │   │
│  │  f(-1) = -1 - 3 + 9 + 5 = 10   ← MAKSIMUM GLOBAL               │   │
│  │  f(3) = 27 - 27 - 27 + 5 = -22 ← MINIMUM GLOBAL                │   │
│  │  f(4) = 64 - 48 - 36 + 5 = -15                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Uji Turunan Pertama

```
UJI TURUNAN PERTAMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • f'(x) > 0 : f NAIK (increasing)                             │   │
│  │  • f'(x) < 0 : f TURUN (decreasing)                            │   │
│  │  • f'(x) = 0 : Kandidat titik stasioner                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KRITERIA:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Di sekitar titik kritis c:                                    │   │
│  │                                                                  │   │
│  │  1. MAKSIMUM LOKAL:                                             │   │
│  │     f'(x) berubah dari (+) ke (-)                              │   │
│  │                                                                  │   │
│  │         f'(x) > 0 │ f'(x) < 0                                  │   │
│  │            ↗    │    ↘                                         │   │
│  │     ─────────────●─────────────                                 │   │
│  │                  c                                              │   │
│  │                                                                  │   │
│  │  2. MINIMUM LOKAL:                                              │   │
│  │     f'(x) berubah dari (-) ke (+)                              │   │
│  │                                                                  │   │
│  │         f'(x) < 0 │ f'(x) > 0                                  │   │
│  │            ↘    │    ↗                                         │   │
│  │     ─────────────●─────────────                                 │   │
│  │                  c                                              │   │
│  │                                                                  │   │
│  │  3. BUKAN EKSTREM:                                              │   │
│  │     f'(x) tidak berubah tanda                                  │   │
│  │                                                                  │   │
│  │         f'(x) > 0 │ f'(x) > 0    (titik belok horizontal)      │   │
│  │            ↗    │    ↗                                         │   │
│  │     ─────────────●─────────────                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f(x) = x³ - 3x + 2                                             │   │
│  │  f'(x) = 3x² - 3 = 3(x² - 1) = 3(x-1)(x+1)                    │   │
│  │                                                                  │   │
│  │  Titik kritis: x = -1, x = 1                                   │   │
│  │                                                                  │   │
│  │  Tanda f'(x):                                                   │   │
│  │  ┌────────────┬────────────┬────────────┐                       │   │
│  │  │  x < -1    │  -1 < x < 1│    x > 1   │                       │   │
│  │  ├────────────┼────────────┼────────────┤                       │   │
│  │  │  f' > 0 ↗  │  f' < 0 ↘  │  f' > 0 ↗  │                       │   │
│  │  └────────────┴────────────┴────────────┘                       │   │
│  │                                                                  │   │
│  │  x = -1: + → -  → MAKSIMUM LOKAL, f(-1) = 4                    │   │
│  │  x = 1:  - → +  → MINIMUM LOKAL, f(1) = 0                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Uji Turunan Kedua

```
UJI TURUNAN KEDUA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f''(x) menentukan KECEKUNGAN (concavity) kurva:               │   │
│  │                                                                  │   │
│  │  • f''(x) > 0 : Cekung ke ATAS (concave up) ∪                  │   │
│  │  • f''(x) < 0 : Cekung ke BAWAH (concave down) ∩               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UJI UNTUK TITIK KRITIS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Jika f'(c) = 0, maka:                                          │   │
│  │                                                                  │   │
│  │  1. f''(c) > 0 : MINIMUM LOKAL di c                            │   │
│  │     (cekung ke atas, seperti mangkuk ∪)                        │   │
│  │                                                                  │   │
│  │         y                                                       │   │
│  │         │       ∪                                               │   │
│  │         │      ╱ ╲                                              │   │
│  │         │     ╱   ╲                                             │   │
│  │         │    ●─────                                             │   │
│  │    ─────┼───────────── x                                        │   │
│  │         │    c                                                  │   │
│  │                                                                  │   │
│  │  2. f''(c) < 0 : MAKSIMUM LOKAL di c                           │   │
│  │     (cekung ke bawah, seperti gunung ∩)                        │   │
│  │                                                                  │   │
│  │         y                                                       │   │
│  │         │    ●─────                                             │   │
│  │         │   ╱ ╲                                                 │   │
│  │         │  ╱   ╲ ∩                                              │   │
│  │         │ ╱     ╲                                               │   │
│  │    ─────┼───────────── x                                        │   │
│  │         │  c                                                    │   │
│  │                                                                  │   │
│  │  3. f''(c) = 0 : UJI TIDAK KONKLUSIF                           │   │
│  │     Gunakan uji turunan pertama                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f(x) = x⁴ - 4x³                                                │   │
│  │  f'(x) = 4x³ - 12x² = 4x²(x - 3)                               │   │
│  │  f''(x) = 12x² - 24x = 12x(x - 2)                              │   │
│  │                                                                  │   │
│  │  Titik kritis: f'(x) = 0                                        │   │
│  │  x = 0 atau x = 3                                               │   │
│  │                                                                  │   │
│  │  Uji turunan kedua:                                             │   │
│  │  f''(0) = 0    → tidak konklusif                               │   │
│  │  f''(3) = 12(3)(1) = 36 > 0 → MINIMUM LOKAL di x = 3           │   │
│  │                                                                  │   │
│  │  Untuk x = 0, gunakan uji turunan pertama:                     │   │
│  │  x < 0: f'(-1) = 4(1)(-4) = -16 < 0                           │   │
│  │  x > 0: f'(1) = 4(1)(-2) = -8 < 0                             │   │
│  │  Tidak ada perubahan tanda → x = 0 bukan ekstrem               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Titik Belok (Inflection Point)

```
TITIK BELOK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Titik x = c adalah TITIK BELOK jika f''(x) berubah tanda      │   │
│  │  di sekitar c (kecekungan berubah).                            │   │
│  │                                                                  │   │
│  │  Kandidat titik belok:                                          │   │
│  │  • f''(c) = 0, atau                                             │   │
│  │  • f''(c) tidak ada                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         y        titik belok                                    │   │
│  │         │           │                                           │   │
│  │         │    ∩     ●      ∪                                    │   │
│  │         │   ╱ ╲   │      ╱ ╲                                   │   │
│  │         │  ╱   ╲  │     ╱   ╲                                  │   │
│  │         │ ╱     ╲─┼────╱                                        │   │
│  │    ─────┼─────────┼───────────── x                              │   │
│  │         │         c                                             │   │
│  │                                                                  │   │
│  │  f'' < 0 (cekung bawah) berubah ke f'' > 0 (cekung atas)       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f(x) = x³ - 6x² + 9x + 1                                      │   │
│  │  f'(x) = 3x² - 12x + 9                                          │   │
│  │  f''(x) = 6x - 12 = 6(x - 2)                                   │   │
│  │                                                                  │   │
│  │  f''(x) = 0  →  x = 2                                          │   │
│  │                                                                  │   │
│  │  Uji perubahan tanda:                                           │   │
│  │  x < 2: f''(1) = 6(1-2) = -6 < 0 (cekung bawah ∩)             │   │
│  │  x > 2: f''(3) = 6(3-2) = 6 > 0  (cekung atas ∪)              │   │
│  │                                                                  │   │
│  │  Perubahan tanda: (-) → (+)                                    │   │
│  │  → x = 2 adalah TITIK BELOK                                    │   │
│  │                                                                  │   │
│  │  f(2) = 8 - 24 + 18 + 1 = 3                                    │   │
│  │  Titik belok: (2, 3)                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Masalah Optimisasi

```
MASALAH OPTIMISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH-LANGKAH:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Gambar dan pahami masalah                                   │   │
│  │  2. Tentukan variabel dan fungsi objektif                      │   │
│  │  3. Tentukan kendala (constraints)                              │   │
│  │  4. Nyatakan dalam satu variabel                               │   │
│  │  5. Tentukan domain yang masuk akal                            │   │
│  │  6. Hitung turunan dan titik kritis                            │   │
│  │  7. Uji untuk maksimum/minimum                                  │   │
│  │  8. Jawab pertanyaan                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: LUAS MAKSIMUM                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Petani memiliki 200 m kawat untuk membuat pagar persegi       │   │
│  │  panjang yang salah satu sisinya dibatasi sungai.              │   │
│  │  Berapa dimensi untuk luas maksimum?                           │   │
│  │                                                                  │   │
│  │         ═══════════════════ (sungai)                           │   │
│  │         │                 │                                     │   │
│  │       y │                 │ y                                   │   │
│  │         │                 │                                     │   │
│  │         └────────x────────┘                                     │   │
│  │                                                                  │   │
│  │  Kendala: x + 2y = 200  →  x = 200 - 2y                        │   │
│  │  Objektif: A = xy = (200 - 2y)y = 200y - 2y²                   │   │
│  │                                                                  │   │
│  │  A'(y) = 200 - 4y = 0                                           │   │
│  │  y = 50 m                                                       │   │
│  │  x = 200 - 2(50) = 100 m                                       │   │
│  │                                                                  │   │
│  │  A''(y) = -4 < 0 → MAKSIMUM                                    │   │
│  │  Luas max = 100 × 50 = 5000 m²                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: KOTAK VOLUME MAKSIMUM                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Dari karton 30×20 cm, dipotong persegi di tiap sudut untuk    │   │
│  │  membuat kotak tanpa tutup. Berapa ukuran potongan untuk       │   │
│  │  volume maksimum?                                               │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────┐                             │   │
│  │  │ x │                        │ x │                             │   │
│  │  ├───┼────────────────────────┼───┤                             │   │
│  │  │   │                        │   │                             │   │
│  │  │   │        30-2x           │   │  20                         │   │
│  │  │   │                        │   │                             │   │
│  │  ├───┼────────────────────────┼───┤                             │   │
│  │  │ x │                        │ x │                             │   │
│  │  └────────────────────────────────┘                             │   │
│  │                30                                               │   │
│  │                                                                  │   │
│  │  V = x(30-2x)(20-2x)                                            │   │
│  │    = x(600 - 60x - 40x + 4x²)                                  │   │
│  │    = x(600 - 100x + 4x²)                                        │   │
│  │    = 4x³ - 100x² + 600x                                         │   │
│  │                                                                  │   │
│  │  V' = 12x² - 200x + 600 = 4(3x² - 50x + 150)                   │   │
│  │                                                                  │   │
│  │  x = (50 ± √(2500-1800))/6 = (50 ± √700)/6                     │   │
│  │  x ≈ 3.92 cm atau x ≈ 12.75 cm (tidak valid, > 10)             │   │
│  │                                                                  │   │
│  │  x ≈ 3.92 cm → Volume max ≈ 1056.3 cm³                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Laju Perubahan Terkait

```
LAJU PERUBAHAN TERKAIT (RELATED RATES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Jika dua atau lebih kuantitas terkait melalui persamaan dan   │   │
│  │  berubah terhadap waktu, laju perubahannya juga terkait.       │   │
│  │                                                                  │   │
│  │  Turunkan persamaan terhadap t menggunakan chain rule.         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH-LANGKAH:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Identifikasi variabel dan laju yang diketahui/dicari       │   │
│  │  2. Tulis persamaan yang menghubungkan variabel                │   │
│  │  3. Diferensiasikan terhadap t                                 │   │
│  │  4. Substitusi nilai yang diketahui                            │   │
│  │  5. Selesaikan untuk laju yang dicari                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: BALON MENGEMBANG                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Balon berbentuk bola ditiup dengan laju 50 cm³/s.             │   │
│  │  Berapa laju pertambahan jari-jari saat r = 10 cm?             │   │
│  │                                                                  │   │
│  │  Diketahui: dV/dt = 50 cm³/s,  r = 10 cm                       │   │
│  │  Dicari: dr/dt = ?                                              │   │
│  │                                                                  │   │
│  │  Persamaan: V = (4/3)πr³                                        │   │
│  │                                                                  │   │
│  │  Diferensiasikan terhadap t:                                    │   │
│  │  dV/dt = (4/3)π · 3r² · dr/dt = 4πr² · dr/dt                   │   │
│  │                                                                  │   │
│  │  50 = 4π(10)² · dr/dt                                          │   │
│  │  50 = 400π · dr/dt                                              │   │
│  │  dr/dt = 50/(400π) = 1/(8π) ≈ 0.0398 cm/s                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: TANGGA MELUNCUR                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Tangga 10 m bersandar di dinding. Kaki tangga bergerak        │   │
│  │  menjauhi dinding dengan laju 2 m/s. Berapa laju ujung         │   │
│  │  atas turun saat kaki tangga 6 m dari dinding?                 │   │
│  │                                                                  │   │
│  │         │╲                                                      │   │
│  │         │ ╲                                                     │   │
│  │       y │  ╲ 10 m                                               │   │
│  │         │   ╲                                                   │   │
│  │         │    ╲                                                  │   │
│  │    ─────┴──x──┘                                                 │   │
│  │                                                                  │   │
│  │  Diketahui: dx/dt = 2 m/s,  x = 6 m                            │   │
│  │  Dicari: dy/dt = ?                                              │   │
│  │                                                                  │   │
│  │  Persamaan: x² + y² = 100                                       │   │
│  │  Saat x = 6: y² = 100 - 36 = 64 → y = 8                        │   │
│  │                                                                  │   │
│  │  Diferensiasikan:                                               │   │
│  │  2x · dx/dt + 2y · dy/dt = 0                                   │   │
│  │  2(6)(2) + 2(8) · dy/dt = 0                                    │   │
│  │  24 + 16 · dy/dt = 0                                            │   │
│  │  dy/dt = -24/16 = -1.5 m/s                                      │   │
│  │                                                                  │   │
│  │  (Negatif berarti y berkurang = turun)                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Sketsa Kurva

```
SKETSA KURVA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH SISTEMATIS:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. DOMAIN: Di mana fungsi terdefinisi?                        │   │
│  │  2. INTERCEPTS:                                                 │   │
│  │     - y-intercept: f(0)                                        │   │
│  │     - x-intercept: f(x) = 0                                    │   │
│  │  3. SIMETRI: Genap f(-x)=f(x)? Ganjil f(-x)=-f(x)?            │   │
│  │  4. ASIMTOT: Horizontal, vertikal, miring                      │   │
│  │  5. INTERVAL NAIK/TURUN: Tanda f'(x)                           │   │
│  │  6. EKSTREM LOKAL: f'(x) = 0                                   │   │
│  │  7. KECEKUNGAN: Tanda f''(x)                                   │   │
│  │  8. TITIK BELOK: f''(x) = 0 (dengan perubahan tanda)           │   │
│  │  9. GAMBARAN GRAFIK                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: f(x) = x³ - 3x                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Domain: ℝ (semua bilangan real)                            │   │
│  │                                                                  │   │
│  │  2. Intercepts:                                                 │   │
│  │     y: f(0) = 0 → (0, 0)                                       │   │
│  │     x: x³ - 3x = x(x²-3) = 0 → x = 0, ±√3                     │   │
│  │                                                                  │   │
│  │  3. Simetri: f(-x) = -x³ + 3x = -(x³-3x) = -f(x)              │   │
│  │     → Fungsi GANJIL (simetri terhadap origin)                  │   │
│  │                                                                  │   │
│  │  4. Asimtot: Tidak ada                                          │   │
│  │                                                                  │   │
│  │  5. f'(x) = 3x² - 3 = 3(x² - 1) = 3(x-1)(x+1)                 │   │
│  │     f'(x) = 0 → x = ±1                                         │   │
│  │     ┌──────────┬────────────┬──────────┐                        │   │
│  │     │  x < -1  │ -1 < x < 1 │  x > 1   │                        │   │
│  │     ├──────────┼────────────┼──────────┤                        │   │
│  │     │ f' > 0 ↗ │  f' < 0 ↘  │ f' > 0 ↗ │                        │   │
│  │     └──────────┴────────────┴──────────┘                        │   │
│  │                                                                  │   │
│  │  6. Ekstrem:                                                    │   │
│  │     x = -1: maksimum lokal, f(-1) = -1 + 3 = 2                 │   │
│  │     x = 1:  minimum lokal, f(1) = 1 - 3 = -2                   │   │
│  │                                                                  │   │
│  │  7. f''(x) = 6x                                                 │   │
│  │     f''(x) = 0 → x = 0                                         │   │
│  │     x < 0: f'' < 0 (cekung bawah)                              │   │
│  │     x > 0: f'' > 0 (cekung atas)                               │   │
│  │                                                                  │   │
│  │  8. Titik belok: (0, 0)                                         │   │
│  │                                                                  │   │
│  │  9. Grafik:                                                     │   │
│  │         y                                                       │   │
│  │       2 ┼─────●                                                 │   │
│  │         │    ╱│╲                                                │   │
│  │         │   ╱ │ ╲                                               │   │
│  │    ─────┼──●──┼──●──●── x                                       │   │
│  │     -√3 │  -1 │  1  √3                                          │   │
│  │         │     │╱                                                │   │
│  │      -2 ┼─────┼──●                                              │   │
│  │         │                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Aproksimasi Linear

```
APROKSIMASI LINEAR (LINEARISASI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Di dekat titik a, kurva f(x) dapat DIAPROKSIMASI oleh         │   │
│  │  garis singgungnya.                                             │   │
│  │                                                                  │   │
│  │  L(x) = f(a) + f'(a)(x - a)                                    │   │
│  │                                                                  │   │
│  │  Untuk x dekat a: f(x) ≈ L(x)                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       y                                                         │   │
│  │       │         ╱ garis singgung (linearisasi)                 │   │
│  │       │    ___╱                                                 │   │
│  │       │   ╱   ╲___kurva                                        │   │
│  │       │  ●                                                      │   │
│  │       │ (a, f(a))                                               │   │
│  │  ─────┼───────────────── x                                      │   │
│  │       │    a                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: Estimasi √4.02                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f(x) = √x,  a = 4 (titik terdekat yang mudah dihitung)        │   │
│  │                                                                  │   │
│  │  f(4) = 2                                                       │   │
│  │  f'(x) = 1/(2√x)                                                │   │
│  │  f'(4) = 1/(2×2) = 1/4                                          │   │
│  │                                                                  │   │
│  │  L(x) = 2 + (1/4)(x - 4)                                        │   │
│  │                                                                  │   │
│  │  √4.02 ≈ L(4.02) = 2 + (1/4)(4.02 - 4)                         │   │
│  │        = 2 + (1/4)(0.02)                                        │   │
│  │        = 2 + 0.005                                              │   │
│  │        = 2.005                                                  │   │
│  │                                                                  │   │
│  │  (Nilai sebenarnya: √4.02 ≈ 2.00499...)                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIFERENSIAL:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  dy = f'(x) dx                                                  │   │
│  │                                                                  │   │
│  │  "Perubahan kecil di y" ≈ turunan × "Perubahan kecil di x"     │   │
│  │                                                                  │   │
│  │  Δy ≈ dy = f'(x) Δx                                            │   │
│  │                                                                  │   │
│  │  Contoh: y = x³, x = 2, Δx = 0.1                               │   │
│  │  dy = 3x² dx = 3(4)(0.1) = 1.2                                 │   │
│  │  Δy sebenarnya = (2.1)³ - 2³ = 9.261 - 8 = 1.261              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 7

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TITIK KRITIS:                                                         │
│  • f'(c) = 0 atau f'(c) tidak ada                                     │
│  • Kandidat untuk ekstrem                                             │
│                                                                         │
│  UJI TURUNAN PERTAMA:                                                  │
│  • f' berubah (+)→(-): maksimum lokal                                 │
│  • f' berubah (-)→(+): minimum lokal                                  │
│                                                                         │
│  UJI TURUNAN KEDUA:                                                    │
│  • f''(c) > 0: minimum lokal (cekung atas)                            │
│  • f''(c) < 0: maksimum lokal (cekung bawah)                          │
│                                                                         │
│  TITIK BELOK:                                                          │
│  • f''(c) = 0 dengan perubahan tanda                                  │
│  • Kecekungan berubah                                                 │
│                                                                         │
│  OPTIMISASI:                                                           │
│  • Tentukan fungsi objektif dan kendala                               │
│  • Nyatakan dalam satu variabel                                       │
│  • Gunakan turunan untuk cari ekstrem                                 │
│                                                                         │
│  LAJU PERUBAHAN TERKAIT:                                               │
│  • Diferensiasikan persamaan terhadap t                               │
│  • Gunakan chain rule                                                 │
│                                                                         │
│  APROKSIMASI LINEAR:                                                   │
│  • f(x) ≈ f(a) + f'(a)(x - a)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Ekstrem
Tentukan nilai maksimum dan minimum f(x) = x³ - 6x² + 9x + 2 pada [0, 4].

### Latihan 2: Optimisasi
Kotak tanpa tutup dengan volume 32 cm³. Jika alasnya persegi, tentukan dimensi agar luas permukaan minimum.

### Latihan 3: Laju Terkait
Kerucut diisi air dengan laju 5 cm³/s. Jari-jari = tinggi. Berapa laju kenaikan tinggi saat h = 4 cm?

---

## 12. Referensi

1. Stewart, James. "Calculus: Early Transcendentals."
2. Thomas, George B. "Thomas' Calculus."
3. Purcell, Edwin J. "Kalkulus dan Geometri Analitis."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Integral (Anti-Turunan)**
- Pengertian integral sebagai kebalikan turunan
- Integral tak tentu
- Rumus-rumus dasar integral
- Teknik integrasi
