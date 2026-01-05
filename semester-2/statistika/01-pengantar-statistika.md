# Pengantar Statistika dan Jenis Data
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** statistika, data, populasi, sampel, variabel, skala pengukuran

---

## 1. Pendahuluan

```
PENGANTAR STATISTIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Statistika adalah ilmu yang berkaitan dengan pengumpulan, analisis,  │
│  interpretasi, dan penyajian DATA untuk mendukung pengambilan         │
│  keputusan yang tepat.                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA STATISTIKA PENTING?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    DATA MENTAH          STATISTIKA           INFORMASI          │   │
│  │  ┌─────────────┐      ┌───────────┐       ┌─────────────┐       │   │
│  │  │ 85, 72, 91, │      │ Analisis  │       │ Rata-rata:  │       │   │
│  │  │ 78, 88, 65, │ ───► │ Statistik │ ───►  │ 80.5        │       │   │
│  │  │ 92, 70, 83, │      │           │       │ Tertinggi:  │       │   │
│  │  │ 81, 77, 89  │      └───────────┘       │ 92          │       │   │
│  │  └─────────────┘                          └─────────────┘       │   │
│  │                                                                  │   │
│  │  Data tanpa               Proses            Informasi yang      │   │
│  │  analisis tidak          analisis           berguna untuk       │   │
│  │  memberikan makna                           keputusan           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGENAL         │  │  MEMBEDAKAN       │  │
│  │  DASAR            │  │  JENIS            │  │  SKALA            │  │
│  │  STATISTIKA       │  │  DATA             │  │  PENGUKURAN       │  │
│  │                   │  │                   │  │                   │  │
│  │  Definisi,        │  │  Kualitatif vs    │  │  Nominal,         │  │
│  │  populasi,        │  │  kuantitatif,     │  │  ordinal,         │  │
│  │  sampel           │  │  diskrit vs       │  │  interval,        │  │
│  │                   │  │  kontinu          │  │  rasio            │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Sejarah Singkat Statistika

### 2.1 Perkembangan Statistika

```
SEJARAH STATISTIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIMELINE:                                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  3000 SM          1600-an          1800-an          1900-an     │   │
│  │     │                │                │                │         │   │
│  │     ▼                ▼                ▼                ▼         │   │
│  │  ┌──────┐        ┌──────┐        ┌──────┐        ┌──────┐       │   │
│  │  │Sensus│        │Teori │        │Metode│        │Statistik    │   │
│  │  │Mesir │        │Proba-│        │Least │        │Modern       │   │
│  │  │Kuno  │        │bilitas│       │Squares│       │(Fisher,     │   │
│  │  │      │        │(Pascal│        │(Gauss)│       │Pearson)    │   │
│  │  └──────┘        │Fermat)│        └──────┘        └──────┘       │   │
│  │                  └──────┘                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ASAL KATA:                                                            │
│  "Statistik" berasal dari bahasa Latin "status" = negara              │
│  Awalnya digunakan untuk mencatat data kependudukan dan pajak.        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Definisi dan Konsep Dasar

### 3.1 Statistika vs Statistik

```
STATISTIKA VS STATISTIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────┬───────────────────────────────────────┐ │
│  │       STATISTIKA          │          STATISTIK                    │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ ILMU (science)            │ DATA atau HASIL perhitungan          │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Metode pengumpulan,       │ Nilai numerik dari sampel            │ │
│  │ analisis, interpretasi    │ (rata-rata, varians, dll)            │ │
│  │ data                      │                                       │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Contoh:                   │ Contoh:                               │ │
│  │ "Saya belajar statistika" │ "Statistik penjualan bulan ini       │ │
│  │                           │  naik 15%"                            │ │
│  └───────────────────────────┴───────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Cabang Statistika

```
CABANG STATISTIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         STATISTIKA                                      │
│                            │                                            │
│              ┌─────────────┴─────────────┐                             │
│              │                           │                             │
│              ▼                           ▼                             │
│    ┌─────────────────────┐    ┌─────────────────────┐                  │
│    │     DESKRIPTIF      │    │     INFERENSIAL     │                  │
│    │   (Descriptive)     │    │    (Inferential)    │                  │
│    └──────────┬──────────┘    └──────────┬──────────┘                  │
│               │                          │                             │
│    ┌──────────┴──────────┐   ┌───────────┴───────────┐                │
│    │                     │   │                       │                │
│    ▼                     ▼   ▼                       ▼                │
│  Meringkas,           Menyajikan  Menarik kesimpulan  Menguji        │
│  menggambarkan        data dalam  tentang POPULASI   hipotesis       │
│  data                 tabel/grafik dari SAMPEL                        │
│                                                                         │
│  CONTOH:                         CONTOH:                               │
│  • Rata-rata nilai               • Estimasi parameter                 │
│  • Tabel frekuensi               • Uji hipotesis                      │
│  • Grafik batang                 • Interval kepercayaan               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Populasi dan Sampel

### 4.1 Definisi

```
POPULASI DAN SAMPEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POPULASI (Population)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Keseluruhan objek atau individu yang menjadi fokus penelitian │   │
│  │                                                                  │   │
│  │  Notasi: N (jumlah populasi)                                    │   │
│  │  Parameter: μ (rata-rata), σ (standar deviasi)                 │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Semua mahasiswa Universitas X                               │   │
│  │  • Semua produk di pabrik                                      │   │
│  │  • Seluruh penduduk Indonesia                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SAMPEL (Sample)                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Sebagian dari populasi yang dipilih untuk diteliti            │   │
│  │                                                                  │   │
│  │  Notasi: n (jumlah sampel)                                      │   │
│  │  Statistik: x̄ (rata-rata), s (standar deviasi)                │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • 500 mahasiswa yang disurvei                                 │   │
│  │  • 100 produk yang diuji kualitasnya                          │   │
│  │  • 1000 orang responden survei                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Visualisasi Populasi dan Sampel

```
HUBUNGAN POPULASI DAN SAMPEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│         ┌───────────────────────────────────────────────────┐          │
│         │                    POPULASI                        │          │
│         │                      (N)                           │          │
│         │    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │          │
│         │    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │          │
│         │    ○ ○ ○ ┌─────────────────────────┐ ○ ○ ○ ○ ○   │          │
│         │    ○ ○ ○ │    SAMPEL (n)           │ ○ ○ ○ ○ ○   │          │
│         │    ○ ○ ○ │   ● ● ● ● ● ● ●        │ ○ ○ ○ ○ ○   │          │
│         │    ○ ○ ○ │   ● ● ● ● ● ● ●        │ ○ ○ ○ ○ ○   │          │
│         │    ○ ○ ○ └─────────────────────────┘ ○ ○ ○ ○ ○   │          │
│         │    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │          │
│         │    ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○ ○      │          │
│         └───────────────────────────────────────────────────┘          │
│                                                                         │
│              ○ = Anggota populasi (tidak tersampling)                  │
│              ● = Anggota sampel                                         │
│                                                                         │
│  MENGAPA MENGGUNAKAN SAMPEL?                                           │
│  • Populasi terlalu besar                                              │
│  • Biaya dan waktu terbatas                                            │
│  • Pengukuran destruktif (contoh: uji kualitas makanan)               │
│  • Tidak mungkin menjangkau seluruh populasi                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Parameter vs Statistik

```
PARAMETER VS STATISTIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────┬─────────────────────────────────────────┐ │
│  │      PARAMETER          │           STATISTIK                     │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Nilai dari POPULASI     │ Nilai dari SAMPEL                       │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Biasanya tidak diketahui│ Dapat dihitung dari data               │ │
│  │ (diestimasi)            │                                         │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Notasi huruf Yunani:    │ Notasi huruf Latin:                     │ │
│  │ • μ (mu) = rata-rata    │ • x̄ (x-bar) = rata-rata               │ │
│  │ • σ (sigma) = std dev   │ • s = standar deviasi                  │ │
│  │ • σ² = varians          │ • s² = varians                         │ │
│  │ • π = proporsi          │ • p = proporsi                         │ │
│  └─────────────────────────┴─────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Jenis-Jenis Data

### 5.1 Klasifikasi Data

```
KLASIFIKASI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                              DATA                                       │
│                               │                                         │
│               ┌───────────────┴───────────────┐                        │
│               │                               │                        │
│               ▼                               ▼                        │
│    ┌────────────────────┐          ┌────────────────────┐              │
│    │     KUALITATIF     │          │    KUANTITATIF     │              │
│    │    (Categorical)   │          │     (Numerical)    │              │
│    └─────────┬──────────┘          └─────────┬──────────┘              │
│              │                               │                         │
│    ┌─────────┴─────────┐          ┌─────────┴─────────┐               │
│    │                   │          │                   │               │
│    ▼                   ▼          ▼                   ▼               │
│ ┌──────────┐     ┌──────────┐  ┌──────────┐    ┌──────────┐          │
│ │ NOMINAL  │     │ ORDINAL  │  │ DISKRIT  │    │ KONTINU  │          │
│ └──────────┘     └──────────┘  │(Discrete)│    │(Continuous)│         │
│                                 └──────────┘    └──────────┘          │
│                                                                         │
│  Contoh:            Contoh:      Contoh:         Contoh:               │
│  • Jenis kelamin    • Rating     • Jumlah anak   • Tinggi badan       │
│  • Warna            • Pendidikan • Jumlah mobil  • Berat badan        │
│  • Agama            • SES        • Skor ujian    • Suhu               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Data Kualitatif vs Kuantitatif

```
KUALITATIF VS KUANTITATIF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA KUALITATIF (Categorical)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dinyatakan dalam bentuk KATEGORI atau LABEL                 │   │
│  │  • Tidak bisa dilakukan operasi matematika                     │   │
│  │  • Contoh: jenis kelamin (L/P), status (menikah/single)        │   │
│  │                                                                  │   │
│  │  Jenis:                                                         │   │
│  │  1. NOMINAL: Tidak ada urutan (warna, agama)                   │   │
│  │  2. ORDINAL: Ada urutan (rating 1-5, tingkat pendidikan)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA KUANTITATIF (Numerical)                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dinyatakan dalam bentuk ANGKA                               │   │
│  │  • Bisa dilakukan operasi matematika                           │   │
│  │  • Contoh: tinggi badan, nilai ujian, pendapatan               │   │
│  │                                                                  │   │
│  │  Jenis:                                                         │   │
│  │  1. DISKRIT: Nilai terpisah/countable (1, 2, 3...)            │   │
│  │  2. KONTINU: Nilai dalam rentang (bisa desimal)               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Data Diskrit vs Kontinu

```
DISKRIT VS KONTINU

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────┬───────────────────────────────────────┐ │
│  │       DATA DISKRIT        │        DATA KONTINU                   │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Nilai terpisah-pisah      │ Nilai dalam rentang kontinu          │ │
│  │ (bisa dihitung/countable) │ (bisa mengambil nilai apapun)        │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Biasanya bilangan bulat   │ Bisa pecahan/desimal                 │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Contoh:                   │ Contoh:                               │ │
│  │ • Jumlah mahasiswa: 30    │ • Tinggi badan: 170.5 cm             │ │
│  │ • Jumlah mobil: 2         │ • Berat badan: 65.3 kg               │ │
│  │ • Jumlah anak: 3          │ • Suhu: 36.7°C                       │ │
│  │ • Jumlah cacat produk: 5  │ • Waktu tempuh: 2.5 jam              │ │
│  └───────────────────────────┴───────────────────────────────────────┘ │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│  DISKRIT                        KONTINU                                 │
│    •   •   •   •   •             ─────────────────────────             │
│    0   1   2   3   4             0         50        100               │
│                                                                         │
│  Titik-titik terpisah           Garis kontinyu                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Skala Pengukuran

### 6.1 Empat Skala Pengukuran

```
SKALA PENGUKURAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│          TINGKAT INFORMASI MENINGKAT ──────────────────────►           │
│                                                                         │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐            │
│  │ NOMINAL  │ → │ ORDINAL  │ → │ INTERVAL │ → │  RASIO   │            │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘            │
│       │              │              │              │                    │
│       ▼              ▼              ▼              ▼                    │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐            │
│  │Kategori  │   │Kategori  │   │Kategori  │   │Kategori  │            │
│  │          │   │+ Urutan  │   │+ Urutan  │   │+ Urutan  │            │
│  │          │   │          │   │+ Jarak   │   │+ Jarak   │            │
│  │          │   │          │   │  sama    │   │+ Nol     │            │
│  │          │   │          │   │          │   │  mutlak  │            │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘            │
│                                                                         │
│  KUALITATIF ◄────────────────► KUANTITATIF                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Detail Setiap Skala

```
DETAIL SKALA PENGUKURAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SKALA NOMINAL                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Hanya untuk PENAMAAN atau KLASIFIKASI                       │   │
│  │  • TIDAK ada urutan                                             │   │
│  │  • TIDAK bisa dilakukan operasi matematika                     │   │
│  │                                                                  │   │
│  │  Contoh: Jenis kelamin (1=L, 2=P), Warna (1=Merah, 2=Biru)    │   │
│  │  Operasi: = atau ≠ (sama atau berbeda)                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SKALA ORDINAL                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Ada URUTAN / peringkat                                       │   │
│  │  • TIDAK ada jarak yang sama antar kategori                    │   │
│  │  • TIDAK bisa dijumlah/dikurangi                               │   │
│  │                                                                  │   │
│  │  Contoh: Rating (1=Buruk, 2=Cukup, 3=Baik)                     │   │
│  │          Pendidikan (SD < SMP < SMA < S1)                       │   │
│  │  Operasi: <, >, =                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. SKALA INTERVAL                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Ada urutan DAN jarak yang SAMA                              │   │
│  │  • TIDAK ada titik nol mutlak                                  │   │
│  │  • Bisa dijumlah dan dikurangi                                 │   │
│  │                                                                  │   │
│  │  Contoh: Suhu dalam Celcius (0°C bukan berarti tidak ada suhu)│   │
│  │          Tahun kalender (tahun 0 bukan awal waktu)             │   │
│  │  Operasi: +, -, <, >, =                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. SKALA RASIO                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Ada urutan, jarak sama, DAN titik NOL MUTLAK               │   │
│  │  • Bisa dilakukan SEMUA operasi matematika                    │   │
│  │  • Perbandingan rasio bermakna                                 │   │
│  │                                                                  │   │
│  │  Contoh: Tinggi badan, Berat, Pendapatan, Jarak               │   │
│  │          (0 kg berarti tidak ada berat)                        │   │
│  │  Operasi: +, -, ×, ÷, <, >, =                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Tabel Perbandingan

```
TABEL PERBANDINGAN SKALA

┌──────────┬────────────┬────────┬────────┬────────┬─────────────────────┐
│  Skala   │ Kategoris  │ Urutan │ Jarak  │ Nol    │ Contoh              │
│          │            │        │ Sama   │ Mutlak │                     │
├──────────┼────────────┼────────┼────────┼────────┼─────────────────────┤
│ Nominal  │     ✓      │   ✗    │   ✗    │   ✗    │ Jenis kelamin       │
├──────────┼────────────┼────────┼────────┼────────┼─────────────────────┤
│ Ordinal  │     ✓      │   ✓    │   ✗    │   ✗    │ Rating kepuasan     │
├──────────┼────────────┼────────┼────────┼────────┼─────────────────────┤
│ Interval │     ✓      │   ✓    │   ✓    │   ✗    │ Suhu (°C)           │
├──────────┼────────────┼────────┼────────┼────────┼─────────────────────┤
│ Rasio    │     ✓      │   ✓    │   ✓    │   ✓    │ Berat badan         │
└──────────┴────────────┴────────┴────────┴────────┴─────────────────────┘
```

---

## 7. Variabel dalam Statistika

### 7.1 Jenis Variabel

```
JENIS VARIABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN HUBUNGAN:                                                 │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  VARIABEL INDEPENDEN          VARIABEL DEPENDEN                   │ │
│  │  (Bebas / Prediktor)          (Terikat / Respon)                 │ │
│  │                                                                   │ │
│  │      ┌─────────┐                  ┌─────────┐                    │ │
│  │      │    X    │ ───────────────► │    Y    │                    │ │
│  │      └─────────┘    Pengaruh      └─────────┘                    │ │
│  │                                                                   │ │
│  │  Contoh:                                                         │ │
│  │  • X = Jam belajar ───► Y = Nilai ujian                         │ │
│  │  • X = Dosis obat  ───► Y = Tekanan darah                       │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  VARIABEL KONTROL / CONFOUNDING:                                       │
│  Variable lain yang mungkin mempengaruhi hubungan X dan Y             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Metode Pengumpulan Data

### 8.1 Sumber Data

```
SUMBER DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          SUMBER DATA                                    │
│                              │                                          │
│              ┌───────────────┴───────────────┐                         │
│              │                               │                         │
│              ▼                               ▼                         │
│    ┌─────────────────────┐        ┌─────────────────────┐              │
│    │    DATA PRIMER      │        │    DATA SEKUNDER    │              │
│    │  (Primary Data)     │        │  (Secondary Data)   │              │
│    └──────────┬──────────┘        └──────────┬──────────┘              │
│               │                              │                         │
│  Dikumpulkan langsung           Sudah tersedia dari                    │
│  oleh peneliti                  sumber lain                            │
│                                                                         │
│  Metode:                        Sumber:                                │
│  • Survei/Kuesioner             • BPS (Badan Pusat Statistik)         │
│  • Wawancara                    • Laporan perusahaan                  │
│  • Observasi                    • Jurnal penelitian                   │
│  • Eksperimen                   • Database publik                     │
│                                                                         │
│  Kelebihan:                     Kelebihan:                             │
│  + Sesuai kebutuhan             + Hemat waktu & biaya                 │
│  + Data terkini                 + Mudah diakses                       │
│                                                                         │
│  Kekurangan:                    Kekurangan:                            │
│  - Mahal dan lama               - Mungkin tidak sesuai kebutuhan      │
│  - Perlu keahlian               - Mungkin sudah usang                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. STATISTIKA                                                         │
│     • Ilmu pengumpulan, analisis, interpretasi data                   │
│     • Deskriptif (meringkas) vs Inferensial (menyimpulkan)            │
│                                                                         │
│  2. POPULASI DAN SAMPEL                                                │
│     • Populasi: keseluruhan objek penelitian (N)                      │
│     • Sampel: sebagian dari populasi (n)                              │
│     • Parameter (populasi) vs Statistik (sampel)                      │
│                                                                         │
│  3. JENIS DATA                                                         │
│     • Kualitatif: kategori (nominal, ordinal)                         │
│     • Kuantitatif: numerik (diskrit, kontinu)                         │
│                                                                         │
│  4. SKALA PENGUKURAN                                                   │
│     • Nominal: kategori saja                                          │
│     • Ordinal: + urutan                                               │
│     • Interval: + jarak sama                                          │
│     • Rasio: + nol mutlak                                             │
│                                                                         │
│  5. VARIABEL                                                           │
│     • Independen (bebas): mempengaruhi                                │
│     • Dependen (terikat): dipengaruhi                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

Jawab pertanyaan berikut:

1. Klasifikasikan data berikut (kualitatif/kuantitatif, diskrit/kontinu):
   a. Jumlah mahasiswa dalam kelas
   b. Temperatur udara
   c. Golongan darah
   d. IPK mahasiswa
   e. Nomor punggung pemain bola

2. Tentukan skala pengukuran:
   a. Status ekonomi (rendah, sedang, tinggi)
   b. Berat badan dalam kg
   c. Nomor KTP
   d. Nilai ujian (0-100)
   e. Ranking mahasiswa

3. Identifikasi populasi dan sampel:
   "Peneliti ingin mengetahui tingkat kepuasan pelanggan 
    restoran X. Dari 10.000 pelanggan, diambil 500 orang 
    untuk disurvei."
```

---

## 11. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Triola, M. F. (2018). *Elementary Statistics*. Pearson.
3. Sudjana. (2005). *Metoda Statistika*. Tarsito.
4. Sugiyono. (2017). *Statistika untuk Penelitian*. Alfabeta.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Statistik Deskriptif**
- Ukuran pemusatan (Mean, Median, Modus)
- Perhitungan dan interpretasi
- Penggunaan dalam analisis data
