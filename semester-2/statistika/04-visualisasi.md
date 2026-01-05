# Visualisasi Data Statistik
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** histogram, box plot, scatter plot, pie chart, bar chart, visualisasi data

---

## 1. Pendahuluan

```
VISUALISASI DATA STATISTIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Visualisasi data adalah penyajian data dalam bentuk GRAFIS atau      │
│  DIAGRAM untuk memudahkan pemahaman pola, tren, dan insight.          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA VISUALISASI PENTING?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   TABEL ANGKA                     GRAFIK                        │   │
│  │  ┌──────────────┐           ┌─────────────────┐                 │   │
│  │  │ A: 25%       │           │       ╭─╮       │                 │   │
│  │  │ B: 35%       │    ───►   │     ╭─┤B├─╮     │                 │   │
│  │  │ C: 20%       │           │   ╭─┤ ├─┤A├─╮   │                 │   │
│  │  │ D: 20%       │           │   │C│ │ │ │D│   │                 │   │
│  │  └──────────────┘           └─────────────────┘                 │   │
│  │                                                                  │   │
│  │  Sulit melihat              Langsung terlihat                   │   │
│  │  perbandingan               proporsinya                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JENIS VISUALISASI YANG AKAN DIPELAJARI:                               │
│                                                                         │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐          │
│  │ HISTOGRAM  │ │  BOX PLOT  │ │  SCATTER   │ │ PIE/BAR    │          │
│  │            │ │            │ │   PLOT     │ │  CHART     │          │
│  │ Distribusi │ │ 5-Number   │ │ Hubungan   │ │ Kategori   │          │
│  │ frekuensi  │ │ Summary    │ │ 2 variabel │ │ & proporsi │          │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Tabel Frekuensi

### 2.1 Membuat Tabel Frekuensi

```
TABEL FREKUENSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tabel frekuensi adalah langkah awal untuk visualisasi data numerik.  │
│                                                                         │
│  LANGKAH MEMBUAT TABEL FREKUENSI BERKELOMPOK:                          │
│                                                                         │
│  1. Tentukan RANGE: R = Max - Min                                      │
│  2. Tentukan JUMLAH KELAS: k ≈ 1 + 3.322 log(n) [Sturges Rule]        │
│  3. Tentukan LEBAR KELAS: c = R / k (bulatkan ke atas)                │
│  4. Tentukan BATAS KELAS mulai dari nilai minimum                     │
│  5. Hitung FREKUENSI setiap kelas                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH:                                                               │
│  Data nilai 30 mahasiswa:                                              │
│  45, 52, 55, 58, 60, 62, 65, 67, 68, 70,                              │
│  72, 73, 75, 76, 78, 78, 80, 81, 82, 83,                              │
│  85, 86, 87, 88, 90, 91, 93, 95, 97, 100                              │
│                                                                         │
│  n = 30, Min = 45, Max = 100                                           │
│  R = 100 - 45 = 55                                                     │
│  k ≈ 1 + 3.322 × log(30) ≈ 6                                          │
│  c = 55 / 6 ≈ 10                                                       │
│                                                                         │
│  ┌─────────────┬───────────┬───────────┬───────────────┐               │
│  │   Kelas     │ Frekuensi │ Frek.Rel  │ Frek.Kum      │               │
│  │  Interval   │    (f)    │   (%)     │    (F)        │               │
│  ├─────────────┼───────────┼───────────┼───────────────┤               │
│  │   45 - 54   │     2     │    6.7%   │      2        │               │
│  │   55 - 64   │     4     │   13.3%   │      6        │               │
│  │   65 - 74   │     6     │   20.0%   │     12        │               │
│  │   75 - 84   │     8     │   26.7%   │     20        │               │
│  │   85 - 94   │     7     │   23.3%   │     27        │               │
│  │  95 - 104   │     3     │   10.0%   │     30        │               │
│  ├─────────────┼───────────┼───────────┼───────────────┤               │
│  │   Total     │    30     │  100.0%   │       -       │               │
│  └─────────────┴───────────┴───────────┴───────────────┘               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Histogram

### 3.1 Definisi Histogram

```
HISTOGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Histogram adalah grafik batang untuk data KONTINU yang menunjukkan   │
│  DISTRIBUSI FREKUENSI. Batang saling BERSENTUHAN (tanpa celah).       │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Sumbu X: interval kelas (data kontinu)                      │   │
│  │  • Sumbu Y: frekuensi atau frekuensi relatif                   │   │
│  │  • Batang bersentuhan (data kontinu)                           │   │
│  │  • Tinggi batang = frekuensi                                   │   │
│  │  • Luas batang = proporsi                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI (dari tabel frekuensi di atas):                          │
│                                                                         │
│        Frekuensi                                                        │
│           │                                                             │
│        8  │                    ┌───┐                                   │
│           │              ┌───┐ │   │ ┌───┐                             │
│        6  │        ┌───┐ │   │ │   │ │   │                             │
│           │        │   │ │   │ │   │ │   │                             │
│        4  │  ┌───┐ │   │ │   │ │   │ │   │ ┌───┐                       │
│           │  │   │ │   │ │   │ │   │ │   │ │   │                       │
│        2  │  │   │ │   │ │   │ │   │ │   │ │   │                       │
│           └──┴───┴─┴───┴─┴───┴─┴───┴─┴───┴─┴───┴──────                 │
│             45-54 55-64 65-74 75-84 85-94 95-104                       │
│                          Nilai Ujian                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Interpretasi Bentuk Histogram

```
BENTUK-BENTUK HISTOGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DISTRIBUSI SIMETRIS (Normal)                                       │
│     ┌───┐                                                               │
│   ┌─┤   ├─┐      Bentuk lonceng (bell curve)                           │
│   │ │   │ │      Mean ≈ Median ≈ Mode                                  │
│  ─┴─┴───┴─┴─                                                           │
│                                                                         │
│  2. MIRING KANAN (Positively Skewed)                                   │
│  ┌───┐                                                                  │
│  │   ├─┐         Ekor panjang ke kanan                                 │
│  │   │ ├──       Mode < Median < Mean                                  │
│  ┴───┴─┴────                                                           │
│                                                                         │
│  3. MIRING KIRI (Negatively Skewed)                                    │
│          ┌───┐                                                          │
│        ┌─┤   │   Ekor panjang ke kiri                                  │
│      ──┤ │   │   Mean < Median < Mode                                  │
│  ─────┴─┴───┴                                                          │
│                                                                         │
│  4. BIMODAL                                                             │
│  ┌───┐   ┌───┐   Dua puncak                                            │
│  │   ├─┬─┤   │   Mungkin ada 2 subpopulasi                            │
│  ┴───┴─┴─┴───┴                                                         │
│                                                                         │
│  5. UNIFORM                                                             │
│  ┌───┬───┬───┐   Semua kelas frekuensi sama                            │
│  │   │   │   │   Distribusi seragam                                    │
│  ┴───┴───┴───┴                                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Box Plot (Diagram Kotak Garis)

### 4.1 Definisi Box Plot

```
BOX PLOT (DIAGRAM KOTAK GARIS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Box Plot adalah visualisasi yang menampilkan FIVE-NUMBER SUMMARY:    │
│  Minimum, Q1, Median, Q3, Maximum                                       │
│                                                                         │
│  STRUKTUR BOX PLOT:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Whisker           Box              Whisker                  │   │
│  │      ◄───►   ◄────────────────────►   ◄───►                     │   │
│  │                                                                  │   │
│  │                  ┌─────────┬─────────┐                          │   │
│  │    ├─────────────┤         │         ├─────────────┤            │   │
│  │                  └─────────┴─────────┘                          │   │
│  │    │             │         │         │             │            │   │
│  │   Min           Q1       Q2/Md      Q3           Max            │   │
│  │                                                                  │   │
│  │    └──────────────────────┬──────────────────────┘              │   │
│  │                           │                                      │   │
│  │                     IQR = Q3 - Q1                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN:                                                             │
│  • BOX (Kotak): dari Q1 sampai Q3 (berisi 50% data tengah)            │
│  • GARIS dalam box: Median (Q2)                                        │
│  • WHISKER: garis dari box ke Min/Max (atau 1.5×IQR)                  │
│  • OUTLIER: titik di luar whisker (opsional)                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Membuat Box Plot

```
CONTOH: MEMBUAT BOX PLOT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data: 12, 15, 18, 22, 25, 28, 30, 32, 35, 40, 45                      │
│  n = 11                                                                 │
│                                                                         │
│  LANGKAH:                                                              │
│  1. Urutkan data (sudah terurut)                                       │
│  2. Hitung five-number summary:                                        │
│                                                                         │
│     Min = 12                                                           │
│     Q1 = nilai ke-3 = 18                                               │
│     Median = nilai ke-6 = 28                                           │
│     Q3 = nilai ke-9 = 35                                               │
│     Max = 45                                                            │
│                                                                         │
│  3. Hitung IQR = Q3 - Q1 = 35 - 18 = 17                               │
│                                                                         │
│  4. Batas outlier (opsional):                                          │
│     Lower fence = Q1 - 1.5×IQR = 18 - 25.5 = -7.5                     │
│     Upper fence = Q3 + 1.5×IQR = 35 + 25.5 = 60.5                     │
│     Tidak ada outlier (semua data dalam -7.5 s/d 60.5)                │
│                                                                         │
│  BOX PLOT:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   10    15    20    25    30    35    40    45    50            │   │
│  │    │     │     │     │     │     │     │     │     │            │   │
│  │                                                                  │   │
│  │              ┌───────────────┬───────────────┐                  │   │
│  │    ├─────────┤               │               ├─────────┤        │   │
│  │              └───────────────┴───────────────┘                  │   │
│  │    │         │               │               │         │        │   │
│  │   12        18              28              35        45        │   │
│  │   Min       Q1             Med              Q3       Max        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Interpretasi Box Plot

```
INTERPRETASI BOX PLOT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INFORMASI YANG DAPAT DIBACA:                                          │
│                                                                         │
│  1. PEMUSATAN: Posisi median dalam box                                 │
│  2. PENYEBARAN: Panjang box (IQR) dan whisker                         │
│  3. SIMETRI: Posisi median di tengah atau tidak                       │
│  4. OUTLIER: Titik di luar whisker                                    │
│                                                                         │
│  PERBANDINGAN BOX PLOT:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         Kelas A     Kelas B     Kelas C                         │   │
│  │                                                                  │   │
│  │           ┌───┬───┐                                              │   │
│  │       ├───┤   │   ├───┤                                          │   │
│  │           └───┴───┘                                              │   │
│  │                                                                  │   │
│  │               ┌─────┬─────┐                                      │   │
│  │           ├───┤     │     ├─────┤                                │   │
│  │               └─────┴─────┘                                      │   │
│  │                                                                  │   │
│  │                   ┌───┬───┐   ○                                 │   │
│  │             ├─────┤   │   ├───┤                                  │   │
│  │                   └───┴───┘                                      │   │
│  │                             outlier                              │   │
│  │     │     │     │     │     │     │     │     │                 │   │
│  │    50    60    70    80    90   100                              │   │
│  │                                                                  │   │
│  │  Kelas A: Nilai tertinggi, variasi sedang                       │   │
│  │  Kelas B: Nilai dan variasi paling besar                        │   │
│  │  Kelas C: Ada outlier, median lebih rendah                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Scatter Plot (Diagram Pencar)

### 5.1 Definisi Scatter Plot

```
SCATTER PLOT (DIAGRAM PENCAR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Scatter Plot menampilkan hubungan antara DUA VARIABEL NUMERIK.       │
│  Setiap titik mewakili satu observasi dengan koordinat (x, y).        │
│                                                                         │
│  KEGUNAAN:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Melihat ada/tidaknya HUBUNGAN antara 2 variabel             │   │
│  │  • Melihat ARAH hubungan (positif/negatif)                     │   │
│  │  • Melihat KEKUATAN hubungan (kuat/lemah)                      │   │
│  │  • Mendeteksi OUTLIER                                          │   │
│  │  • Mendeteksi POLA non-linear                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  Hubungan jam belajar (X) dan nilai ujian (Y)                         │
│                                                                         │
│  ┌───────────┬───────┬───────┬───────┬───────┬───────┬───────┐        │
│  │ Jam (X)   │   2   │   3   │   4   │   5   │   6   │   7   │        │
│  │ Nilai (Y) │  55   │  60   │  68   │  75   │  82   │  88   │        │
│  └───────────┴───────┴───────┴───────┴───────┴───────┴───────┘        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Jenis Hubungan dalam Scatter Plot

```
JENIS HUBUNGAN DALAM SCATTER PLOT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. KORELASI POSITIF KUAT         2. KORELASI NEGATIF KUAT            │
│                                                                         │
│     Y                                 Y                                 │
│     │                 ●              │  ●                              │
│     │              ●                 │    ●                            │
│     │           ●                    │       ●                         │
│     │        ●                       │          ●                      │
│     │     ●                          │             ●                   │
│     │  ●                             │                ●                │
│     └────────────────► X             └────────────────► X              │
│                                                                         │
│     X naik → Y naik                  X naik → Y turun                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  3. KORELASI LEMAH                4. TIDAK ADA KORELASI               │
│                                                                         │
│     Y                                 Y                                 │
│     │    ●      ●                    │  ●     ●    ●                   │
│     │       ●                        │    ●         ●                  │
│     │  ●      ●                      │  ●  ●     ●                     │
│     │     ●      ●                   │       ●  ●                      │
│     │  ●    ●                        │    ●      ●                     │
│     └────────────────► X             └────────────────► X              │
│                                                                         │
│     Titik menyebar                   Titik acak, tidak                 │
│     tapi ada pola                    ada pola                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  5. HUBUNGAN NON-LINEAR                                                │
│                                                                         │
│     Y                                                                   │
│     │      ●   ●                     Hubungan KUADRATIK               │
│     │    ●       ●                   atau KURVILINEAR                  │
│     │   ●         ●                                                    │
│     │  ●           ●                 Tidak bisa                        │
│     │ ●             ●                dijelaskan dengan                 │
│     └────────────────► X             korelasi linear                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Bar Chart (Diagram Batang)

### 6.1 Definisi Bar Chart

```
BAR CHART (DIAGRAM BATANG)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Bar Chart menampilkan data KATEGORIKAL dengan batang yang TERPISAH.  │
│                                                                         │
│  PERBEDAAN DENGAN HISTOGRAM:                                           │
│  ┌───────────────────────────┬───────────────────────────────────────┐ │
│  │       BAR CHART           │          HISTOGRAM                    │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Data KATEGORIKAL          │ Data NUMERIK (kontinu)               │ │
│  │ Batang TERPISAH           │ Batang BERSENTUHAN                   │ │
│  │ Urutan bisa diubah        │ Urutan berdasarkan nilai             │ │
│  │ Contoh: jenis produk      │ Contoh: distribusi nilai             │ │
│  └───────────────────────────┴───────────────────────────────────────┘ │
│                                                                         │
│  CONTOH: Penjualan per Kategori Produk                                 │
│                                                                         │
│      Penjualan (Juta)                                                  │
│            │                                                            │
│         80 │                 ┌───┐                                      │
│            │                 │   │                                      │
│         60 │  ┌───┐          │   │                                      │
│            │  │   │    ┌───┐ │   │                                      │
│         40 │  │   │    │   │ │   │ ┌───┐                               │
│            │  │   │    │   │ │   │ │   │                               │
│         20 │  │   │    │   │ │   │ │   │ ┌───┐                         │
│            └──┴───┴────┴───┴─┴───┴─┴───┴─┴───┴───                      │
│              Elektronik Pakaian Makanan Olahraga Buku                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Jenis Bar Chart

```
JENIS-JENIS BAR CHART

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VERTICAL BAR CHART               2. HORIZONTAL BAR CHART           │
│                                                                         │
│       │                                                                 │
│       │ ▓▓                            Produk E  ████████████           │
│       │ ▓▓  ▓▓                        Produk D  █████████              │
│       │ ▓▓  ▓▓  ▓▓                    Produk C  ██████████████         │
│       │ ▓▓  ▓▓  ▓▓  ▓▓                Produk B  ███████                │
│       └─┴───┴───┴───┴───              Produk A  ████████████████       │
│          A   B   C   D                          ├───────────────►      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  3. GROUPED BAR CHART                4. STACKED BAR CHART              │
│     (Perbandingan antar grup)           (Komposisi total)              │
│                                                                         │
│       │                                   │                             │
│       │ ▓▓▒▒  ▓▓▒▒                       │ ▓▓▓▓▓▓▒▒▒▒░░                │
│       │ ▓▓▒▒  ▓▓▒▒  ▓▓▒▒                 │ ▓▓▓▓▒▒▒▒▒░░░░               │
│       │ ▓▓▒▒  ▓▓▒▒  ▓▓▒▒  ▓▓▒▒           │ ▓▓▓▓▓▒▒▒▒░░░                │
│       └─┴─────┴─────┴─────┴───           │ ▓▓▓▒▒▒▒░░░░                 │
│          Q1    Q2    Q3    Q4            └──┴────┴────┴───             │
│                                              A    B    C               │
│        ▓▓ 2023  ▒▒ 2024                  ▓▓ X  ▒▒ Y  ░░ Z             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Pie Chart (Diagram Lingkaran)

### 7.1 Definisi Pie Chart

```
PIE CHART (DIAGRAM LINGKARAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Pie Chart menunjukkan PROPORSI atau KOMPOSISI bagian terhadap        │
│  keseluruhan, disajikan dalam bentuk lingkaran.                        │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Total HARUS 100%                                            │   │
│  │  • Baik untuk ≤ 5-6 kategori                                   │   │
│  │  • Setiap slice = persentase dari total                        │   │
│  │  • Sudut slice = (proporsi × 360°)                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Distribusi Pengeluaran Bulanan                                │
│                                                                         │
│                    ╱───────╲                                           │
│                 ╱     ╱╲     ╲                                         │
│               ╱      ╱  ╲     ╲    Makanan: 35%                        │
│              │      ╱ 35%╲     │   Transportasi: 20%                   │
│              │   ──┼──────┼─   │   Hiburan: 15%                        │
│              │     │      │    │   Tabungan: 15%                       │
│               ╲ 20%│ 15%  ╱        Lainnya: 15%                        │
│                 ╲  │  15%╱                                              │
│                   ╲├───╱                                               │
│                     15%                                                 │
│                                                                         │
│  KAPAN TIDAK MENGGUNAKAN PIE CHART?                                    │
│  • Terlalu banyak kategori (>6)                                       │
│  • Proporsi hampir sama (sulit dibedakan)                             │
│  • Perbandingan antar waktu (gunakan bar chart)                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Line Chart (Diagram Garis)

### 8.1 Definisi Line Chart

```
LINE CHART (DIAGRAM GARIS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Line Chart menunjukkan TREN atau PERUBAHAN data sepanjang WAKTU.     │
│                                                                         │
│  KEGUNAAN:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Menampilkan tren waktu (time series)                        │   │
│  │  • Membandingkan tren beberapa variabel                        │   │
│  │  • Melihat pola musiman (seasonal)                             │   │
│  │  • Prediksi/forecasting                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Penjualan Bulanan 2024                                        │
│                                                                         │
│      Penjualan                                                          │
│         (Juta)                                                          │
│            │                              ●                             │
│        100 │                         ●───╱                              │
│            │                    ●───╱                                   │
│         80 │               ●───╱                                        │
│            │          ●───╱                                             │
│         60 │     ●───╱                                                  │
│            │●───╱                                                       │
│         40 │                                                            │
│            └──┬────┬────┬────┬────┬────┬───                            │
│              Jan  Feb  Mar  Apr  Mei  Jun                               │
│                                                                         │
│  TREN: Penjualan terus meningkat dari Januari ke Juni                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Memilih Visualisasi yang Tepat

```
PANDUAN MEMILIH VISUALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────────────┬────────────────────────────────────────────┐ │
│  │     TUJUAN           │   JENIS VISUALISASI                        │ │
│  ├──────────────────────┼────────────────────────────────────────────┤ │
│  │ Distribusi data      │ Histogram, Box Plot                        │ │
│  │ numerik              │                                            │ │
│  ├──────────────────────┼────────────────────────────────────────────┤ │
│  │ Perbandingan         │ Bar Chart (vertikal/horizontal)            │ │
│  │ kategori             │                                            │ │
│  ├──────────────────────┼────────────────────────────────────────────┤ │
│  │ Proporsi/komposisi   │ Pie Chart, Stacked Bar                     │ │
│  │ (part-to-whole)      │                                            │ │
│  ├──────────────────────┼────────────────────────────────────────────┤ │
│  │ Tren waktu           │ Line Chart                                 │ │
│  ├──────────────────────┼────────────────────────────────────────────┤ │
│  │ Hubungan 2 variabel  │ Scatter Plot                               │ │
│  │ numerik              │                                            │ │
│  ├──────────────────────┼────────────────────────────────────────────┤ │
│  │ Ringkasan 5 angka    │ Box Plot                                   │ │
│  │ & outlier            │                                            │ │
│  ├──────────────────────┼────────────────────────────────────────────┤ │
│  │ Perbandingan antar   │ Side-by-side Box Plot                      │ │
│  │ grup                 │ Grouped Bar Chart                          │ │
│  └──────────────────────┴────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TABEL FREKUENSI                                                    │
│     • Langkah awal visualisasi                                        │
│     • Frekuensi, frekuensi relatif, frekuensi kumulatif               │
│                                                                         │
│  2. HISTOGRAM                                                          │
│     • Data numerik kontinu                                             │
│     • Batang bersentuhan                                               │
│     • Menunjukkan distribusi                                           │
│                                                                         │
│  3. BOX PLOT                                                           │
│     • Five-number summary visual                                       │
│     • Mendeteksi outlier                                               │
│     • Perbandingan antar grup                                          │
│                                                                         │
│  4. SCATTER PLOT                                                        │
│     • Hubungan 2 variabel numerik                                      │
│     • Korelasi positif/negatif/tidak ada                              │
│                                                                         │
│  5. BAR CHART                                                          │
│     • Data kategorikal                                                 │
│     • Batang terpisah                                                  │
│                                                                         │
│  6. PIE CHART                                                          │
│     • Proporsi terhadap keseluruhan                                   │
│     • Maksimal 5-6 kategori                                           │
│                                                                         │
│  7. LINE CHART                                                          │
│     • Tren sepanjang waktu                                             │
│     • Time series data                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Dari data berikut, buat tabel frekuensi berkelompok:
   45, 52, 58, 60, 62, 65, 68, 70, 72, 75,
   78, 80, 82, 85, 87, 88, 90, 92, 95, 98

2. Jelaskan apa yang bisa Anda simpulkan dari box plot berikut:
   
   Kelompok A: Min=50, Q1=60, Med=70, Q3=80, Max=90
   Kelompok B: Min=40, Q1=55, Med=75, Q3=85, Max=100 (ada outlier di 20)

3. Dari data berikut, visualisasi apa yang paling tepat?
   a. Penjualan bulanan selama setahun
   b. Distribusi nilai ujian 100 mahasiswa
   c. Market share 5 perusahaan
   d. Hubungan tinggi dan berat badan

4. Kapan sebaiknya TIDAK menggunakan pie chart?
```

---

## 12. Referensi

1. Few, S. (2012). *Show Me the Numbers*. Analytics Press.
2. Tufte, E. R. (2001). *The Visual Display of Quantitative Information*. Graphics Press.
3. Knaflic, C. N. (2015). *Storytelling with Data*. Wiley.

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Probabilitas Dasar**
- Konsep peluang
- Ruang sampel dan kejadian
- Aturan penjumlahan dan perkalian
- Probabilitas bersyarat
