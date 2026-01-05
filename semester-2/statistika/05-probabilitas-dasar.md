# Probabilitas Dasar
**Persona:** Dr. Kania Evita Dewi, S.Pd., M.Si.
**Mata Kuliah:** Statistika dan Probabilitas
**Code:** 01091
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** probabilitas, peluang, ruang sampel, kejadian, aturan penjumlahan, aturan perkalian

---

## 1. Pendahuluan

```
PROBABILITAS DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Probabilitas (Peluang) adalah ukuran KEMUNGKINAN terjadinya suatu    │
│  kejadian. Nilai probabilitas berada antara 0 dan 1.                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SKALA PROBABILITAS:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  0         0.25        0.5        0.75         1                │   │
│  │  │──────────│───────────│───────────│───────────│               │   │
│  │  │          │           │           │           │               │   │
│  │  MUSTAHIL   TIDAK      50-50      MUNGKIN    PASTI              │   │
│  │             MUNGKIN     (equal)    TERJADI   TERJADI            │   │
│  │                                                                  │   │
│  │  P = 0: Tidak mungkin terjadi                                   │   │
│  │  P = 1: Pasti terjadi                                           │   │
│  │  0 < P < 1: Mungkin terjadi                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGHITUNG       │  │  MENERAPKAN       │  │
│  │  KONSEP           │  │  PROBABILITAS     │  │  ATURAN           │  │
│  │  PROBABILITAS     │  │                   │  │  PROBABILITAS     │  │
│  │                   │  │                   │  │                   │  │
│  │  Ruang sampel,    │  │  Klasik,          │  │  Penjumlahan,     │  │
│  │  kejadian,        │  │  frekuensi        │  │  perkalian,       │  │
│  │  komplemen        │  │  relatif          │  │  bersyarat        │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Probabilitas

### 2.1 Percobaan dan Ruang Sampel

```
PERCOBAAN DAN RUANG SAMPEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERCOBAAN (Experiment)                                                │
│  Suatu proses yang menghasilkan OUTCOME (hasil) yang tidak pasti.     │
│                                                                         │
│  RUANG SAMPEL (Sample Space) - Notasi: S atau Ω                        │
│  Himpunan SEMUA outcome yang mungkin dari suatu percobaan.            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH:                                                               │
│                                                                         │
│  ┌──────────────────────┬─────────────────────────────────────────┐   │
│  │     PERCOBAAN        │        RUANG SAMPEL (S)                 │   │
│  ├──────────────────────┼─────────────────────────────────────────┤   │
│  │ Lempar koin 1x       │ S = {Angka, Gambar}                     │   │
│  │                      │ atau S = {A, G}                         │   │
│  ├──────────────────────┼─────────────────────────────────────────┤   │
│  │ Lempar dadu 1x       │ S = {1, 2, 3, 4, 5, 6}                  │   │
│  ├──────────────────────┼─────────────────────────────────────────┤   │
│  │ Lempar koin 2x       │ S = {AA, AG, GA, GG}                    │   │
│  ├──────────────────────┼─────────────────────────────────────────┤   │
│  │ Ambil kartu bridge   │ S = {A♠, 2♠, ..., K♠, A♥, ..., K♣}     │   │
│  │ (52 kartu)           │ n(S) = 52                               │   │
│  └──────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│  n(S) = jumlah anggota ruang sampel                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Kejadian (Event)

```
KEJADIAN (EVENT)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Kejadian adalah HIMPUNAN BAGIAN dari ruang sampel.                   │
│  Notasi: A, B, C, E, ...                                               │
│                                                                         │
│  JENIS KEJADIAN:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. KEJADIAN SEDERHANA (Simple Event)                          │   │
│  │     • Hanya 1 outcome                                           │   │
│  │     • Contoh: Dadu keluar angka 5 → E = {5}                    │   │
│  │                                                                  │   │
│  │  2. KEJADIAN MAJEMUK (Compound Event)                          │   │
│  │     • Lebih dari 1 outcome                                      │   │
│  │     • Contoh: Dadu keluar angka genap → E = {2, 4, 6}          │   │
│  │                                                                  │   │
│  │  3. KEJADIAN PASTI (Certain Event)                             │   │
│  │     • Sama dengan ruang sampel → E = S                         │   │
│  │     • P(S) = 1                                                  │   │
│  │                                                                  │   │
│  │  4. KEJADIAN MUSTAHIL (Impossible Event)                       │   │
│  │     • Himpunan kosong → E = ∅                                  │   │
│  │     • P(∅) = 0                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH (Lempar Dadu, S = {1,2,3,4,5,6}):                             │
│                                                                         │
│  A = kejadian muncul angka genap = {2, 4, 6}                          │
│  B = kejadian muncul angka prima = {2, 3, 5}                          │
│  C = kejadian muncul angka > 4 = {5, 6}                               │
│  D = kejadian muncul angka 7 = ∅ (mustahil)                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Komplemen, Gabungan, Irisan

```
OPERASI HIMPUNAN PADA KEJADIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Misalkan S = {1, 2, 3, 4, 5, 6}, A = {2, 4, 6}, B = {2, 3, 5}        │
│                                                                         │
│  1. KOMPLEMEN (A')                                                     │
│     Kejadian yang BUKAN A                                              │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │           ┌─────────────────────────┐                       │   │
│     │           │    S                    │                       │   │
│     │           │  ┌───────┐              │                       │   │
│     │           │  │   A   │   A'         │                       │   │
│     │           │  │       │              │                       │   │
│     │           │  └───────┘              │                       │   │
│     │           └─────────────────────────┘                       │   │
│     │                                                              │   │
│     │  A' = {1, 3, 5}                                             │   │
│     └─────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. GABUNGAN (A ∪ B) - OR                                             │
│     Kejadian A ATAU B (atau keduanya)                                  │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │       ┌───────────────────────┐                             │   │
│     │       │        A ∪ B          │  ← Area yang diarsir       │   │
│     │       │  ┌────┬────┐          │                             │   │
│     │       │  │ A  │  B │          │                             │   │
│     │       │  └────┴────┘          │                             │   │
│     │       └───────────────────────┘                             │   │
│     │                                                              │   │
│     │  A ∪ B = {2, 3, 4, 5, 6}                                    │   │
│     └─────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. IRISAN (A ∩ B) - AND                                              │
│     Kejadian A DAN B (keduanya terjadi)                               │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │       ┌───────────────────────┐                             │   │
│     │       │      A ∩ B            │                             │   │
│     │       │  ┌────┬────┐          │                             │   │
│     │       │  │ A  │■■│B │          │  ■ = irisan                │   │
│     │       │  └────┴────┘          │                             │   │
│     │       └───────────────────────┘                             │   │
│     │                                                              │   │
│     │  A ∩ B = {2}                                                │   │
│     └─────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Menghitung Probabilitas

### 3.1 Pendekatan Klasik

```
PROBABILITAS KLASIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Jika semua outcome memiliki kemungkinan SAMA (equally likely),       │
│  maka probabilitas kejadian A adalah:                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              n(A)      jumlah outcome dalam A                   │   │
│  │     P(A) = ────── = ────────────────────────────                │   │
│  │              n(S)      jumlah outcome dalam S                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: Lempar dadu sekali                                          │
│  ───────────────────────────────                                        │
│  S = {1, 2, 3, 4, 5, 6}, n(S) = 6                                      │
│                                                                         │
│  A = kejadian muncul angka genap = {2, 4, 6}, n(A) = 3                │
│  P(A) = 3/6 = 1/2 = 0.5                                                │
│                                                                         │
│  B = kejadian muncul angka prima = {2, 3, 5}, n(B) = 3                │
│  P(B) = 3/6 = 1/2 = 0.5                                                │
│                                                                         │
│  C = kejadian muncul angka 5 = {5}, n(C) = 1                          │
│  P(C) = 1/6 ≈ 0.167                                                    │
│                                                                         │
│  CONTOH 2: Ambil 1 kartu dari 52 kartu                                 │
│  ────────────────────────────────────                                   │
│  S = 52 kartu, n(S) = 52                                               │
│                                                                         │
│  A = kartu As = {A♠, A♥, A♦, A♣}, n(A) = 4                           │
│  P(A) = 4/52 = 1/13 ≈ 0.077                                           │
│                                                                         │
│  B = kartu hati (♥) = 13 kartu                                        │
│  P(B) = 13/52 = 1/4 = 0.25                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Pendekatan Frekuensi Relatif

```
PROBABILITAS FREKUENSI RELATIF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Probabilitas diestimasi dari PROPORSI kejadian yang muncul           │
│  dalam banyak percobaan.                                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              frekuensi A terjadi                                │   │
│  │     P(A) ≈ ─────────────────────────                            │   │
│  │              jumlah total percobaan                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  Dari 1000 kali lempar koin, muncul Gambar 512 kali.                  │
│                                                                         │
│  P(Gambar) ≈ 512/1000 = 0.512                                         │
│                                                                         │
│  HUKUM BILANGAN BESAR (Law of Large Numbers):                          │
│  Semakin banyak percobaan → Frekuensi relatif mendekati               │
│  probabilitas teoritis.                                                 │
│                                                                         │
│    n = 10     →  P ≈ 0.6 (bisa jauh dari 0.5)                         │
│    n = 100    →  P ≈ 0.52                                              │
│    n = 1000   →  P ≈ 0.512                                             │
│    n = 10000  →  P ≈ 0.503                                             │
│    n → ∞      →  P → 0.5 (mendekati teoritis)                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Pendekatan Subjektif

```
PROBABILITAS SUBJEKTIF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Probabilitas berdasarkan PENILAIAN PRIBADI (judgement) dari          │
│  seseorang yang memiliki pengetahuan atau intuisi.                    │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • "Saya yakin 80% tim Indonesia akan menang"                  │   │
│  │  • "Ada peluang 20% ekonomi akan resesi tahun depan"           │   │
│  │  • "Kemungkinan sukses proyek ini sekitar 60%"                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENGGUNAAN:                                                           │
│  • Kejadian yang tidak bisa diulang (unique events)                   │
│  • Keputusan bisnis, investasi                                        │
│  • Prediksi cuaca, pemilihan umum                                     │
│                                                                         │
│  KELEMAHAN:                                                            │
│  • Berbeda antar individu (subjektif)                                 │
│  • Bisa bias karena pengalaman personal                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Aturan Probabilitas Dasar

### 4.1 Aksioma Probabilitas

```
AKSIOMA PROBABILITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tiga aksioma dasar probabilitas (Kolmogorov):                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  AKSIOMA 1:                                                     │   │
│  │  0 ≤ P(A) ≤ 1   untuk setiap kejadian A                       │   │
│  │                                                                  │   │
│  │  AKSIOMA 2:                                                     │   │
│  │  P(S) = 1       probabilitas ruang sampel = 1                   │   │
│  │                                                                  │   │
│  │  AKSIOMA 3:                                                     │   │
│  │  Jika A dan B saling lepas (mutually exclusive):               │   │
│  │  P(A ∪ B) = P(A) + P(B)                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONSEKUENSI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • P(∅) = 0          (kejadian mustahil)                       │   │
│  │  • P(A') = 1 - P(A)  (aturan komplemen)                        │   │
│  │  • P(A) ≤ P(B) jika A ⊆ B                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Aturan Komplemen

```
ATURAN KOMPLEMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     P(A') = 1 - P(A)                                            │   │
│  │                                                                  │   │
│  │     atau                                                         │   │
│  │                                                                  │   │
│  │     P(A) = 1 - P(A')                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │           ┌─────────────────────────────┐                       │   │
│  │           │    S (total = 1)            │                       │   │
│  │           │  ┌───────┐                  │                       │   │
│  │           │  │   A   │     A'           │                       │   │
│  │           │  │ P(A)  │   P(A')          │                       │   │
│  │           │  └───────┘                  │                       │   │
│  │           │                             │                       │   │
│  │           │  P(A) + P(A') = 1           │                       │   │
│  │           └─────────────────────────────┘                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  P(lulus ujian) = 0.85                                                 │
│  P(tidak lulus) = P(lulus') = 1 - 0.85 = 0.15                         │
│                                                                         │
│  PENGGUNAAN:                                                           │
│  Berguna ketika lebih mudah menghitung "bukan A" daripada "A"         │
│                                                                         │
│  Contoh: P(minimal 1 Gambar dari 3 kali lempar koin)                  │
│  Lebih mudah: 1 - P(tidak ada Gambar) = 1 - P(AAA) = 1 - 1/8 = 7/8    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Aturan Penjumlahan

### 5.1 Kejadian Saling Lepas

```
KEJADIAN SALING LEPAS (MUTUALLY EXCLUSIVE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Dua kejadian dikatakan SALING LEPAS jika TIDAK BISA terjadi          │
│  bersamaan. A ∩ B = ∅ (irisan kosong)                                 │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       SALING LEPAS              TIDAK SALING LEPAS              │   │
│  │                                                                  │   │
│  │     ┌───────┐ ┌───────┐        ┌───────────────┐                │   │
│  │     │   A   │ │   B   │        │   A  ┌───┐ B  │                │   │
│  │     │       │ │       │        │      │ ∩ │    │                │   │
│  │     └───────┘ └───────┘        │      └───┘    │                │   │
│  │                                 └───────────────┘                │   │
│  │                                                                  │   │
│  │     A ∩ B = ∅                   A ∩ B ≠ ∅                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH SALING LEPAS:                                                  │
│  • Muncul angka 1 DAN muncul angka 6 (dari 1 dadu)                   │
│  • Lulus DAN tidak lulus ujian                                        │
│  • Hujan DAN tidak hujan hari ini                                     │
│                                                                         │
│  CONTOH TIDAK SALING LEPAS:                                            │
│  • Muncul angka genap DAN muncul angka < 5 (bisa 2, 4)               │
│  • Mahasiswa perempuan DAN mahasiswa jurusan TI                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Aturan Penjumlahan

```
ATURAN PENJUMLAHAN (ADDITION RULE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNTUK KEJADIAN SALING LEPAS:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     P(A ∪ B) = P(A) + P(B)                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNTUK KEJADIAN UMUM (General Addition Rule):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     P(A ∪ B) = P(A) + P(B) - P(A ∩ B)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA DIKURANGI P(A ∩ B)?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        ┌──────────────────────┐                                 │   │
│  │        │    A   ┌────┐   B   │                                  │   │
│  │        │        │A∩B │       │                                  │   │
│  │        │        └────┘       │                                  │   │
│  │        └──────────────────────┘                                 │   │
│  │                                                                  │   │
│  │  Jika P(A) + P(B), irisan dihitung DUA KALI!                   │   │
│  │  Maka harus dikurangi P(A ∩ B) sekali                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Contoh Aturan Penjumlahan

```
CONTOH: ATURAN PENJUMLAHAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Saling Lepas                                                │
│  ──────────────────────                                                 │
│  Dari sekotak kartu (52 kartu), diambil 1 kartu.                      │
│  A = kartu As, B = kartu King                                          │
│                                                                         │
│  P(A) = 4/52, P(B) = 4/52                                              │
│  A dan B saling lepas (tidak ada kartu yang As sekaligus King)        │
│                                                                         │
│  P(As atau King) = P(A ∪ B) = P(A) + P(B)                             │
│                  = 4/52 + 4/52 = 8/52 = 2/13 ≈ 0.154                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 2: Tidak Saling Lepas                                          │
│  ────────────────────────────                                           │
│  Dari 52 kartu, diambil 1 kartu.                                       │
│  A = kartu As, B = kartu Hati (♥)                                     │
│                                                                         │
│  P(A) = 4/52, P(B) = 13/52                                             │
│  A ∩ B = {As Hati}, P(A ∩ B) = 1/52                                   │
│                                                                         │
│  P(As atau Hati) = P(A ∪ B) = P(A) + P(B) - P(A ∩ B)                  │
│                  = 4/52 + 13/52 - 1/52 = 16/52 = 4/13 ≈ 0.308          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 3: Dari Data                                                   │
│  ───────────────────                                                    │
│  ┌────────────┬─────────┬─────────┬────────┐                          │
│  │            │ Setuju  │ Tidak   │ Total  │                          │
│  ├────────────┼─────────┼─────────┼────────┤                          │
│  │ Pria       │   40    │   20    │   60   │                          │
│  │ Wanita     │   30    │   10    │   40   │                          │
│  ├────────────┼─────────┼─────────┼────────┤                          │
│  │ Total      │   70    │   30    │  100   │                          │
│  └────────────┴─────────┴─────────┴────────┘                          │
│                                                                         │
│  P(Pria atau Setuju) = ?                                               │
│  P(Pria) = 60/100, P(Setuju) = 70/100                                 │
│  P(Pria ∩ Setuju) = 40/100                                            │
│                                                                         │
│  P(Pria ∪ Setuju) = 60/100 + 70/100 - 40/100 = 90/100 = 0.9           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Aturan Perkalian

### 6.1 Kejadian Independen

```
KEJADIAN INDEPENDEN (INDEPENDENT EVENTS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Dua kejadian INDEPENDEN jika terjadinya satu kejadian TIDAK          │
│  MEMPENGARUHI probabilitas kejadian lain.                              │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A dan B independen jika:                                       │   │
│  │                                                                  │   │
│  │     P(A ∩ B) = P(A) × P(B)                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH INDEPENDEN:                                                    │
│  • Lempar 2 koin → hasil koin 1 tidak pengaruhi koin 2               │
│  • Lempar dadu lalu lempar koin → hasil dadu tidak pengaruhi koin    │
│  • Pilih 2 orang dengan pengembalian → pilihan 1 tidak pengaruhi 2   │
│                                                                         │
│  CONTOH TIDAK INDEPENDEN (Dependen):                                   │
│  • Ambil 2 kartu TANPA pengembalian                                   │
│  • Pilih 2 mahasiswa untuk kelompok yang sama                         │
│  • Cuaca hari ini dan hujan besok                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Aturan Perkalian untuk Independen

```
CONTOH: ATURAN PERKALIAN (INDEPENDEN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Lempar Koin dan Dadu                                        │
│  ──────────────────────────────                                         │
│  Lempar 1 koin dan 1 dadu.                                             │
│  P(Gambar DAN angka 6) = ?                                             │
│                                                                         │
│  P(Gambar) = 1/2                                                        │
│  P(angka 6) = 1/6                                                       │
│  Kedua kejadian INDEPENDEN                                              │
│                                                                         │
│  P(Gambar ∩ 6) = P(Gambar) × P(6) = 1/2 × 1/6 = 1/12                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 2: Lempar Koin 3 Kali                                          │
│  ────────────────────────────                                           │
│  P(muncul 3 Gambar berturut-turut) = ?                                 │
│                                                                         │
│  P(G) = 1/2 untuk setiap lemparan                                      │
│  Setiap lemparan INDEPENDEN                                            │
│                                                                         │
│  P(GGG) = P(G) × P(G) × P(G) = 1/2 × 1/2 × 1/2 = 1/8                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 3: Kelulusan Ujian                                             │
│  ────────────────────────                                               │
│  P(lulus Matematika) = 0.8                                              │
│  P(lulus Fisika) = 0.7                                                  │
│  Kedua ujian independen.                                                │
│                                                                         │
│  P(lulus keduanya) = 0.8 × 0.7 = 0.56                                  │
│                                                                         │
│  P(lulus minimal satu) = 1 - P(tidak lulus keduanya)                   │
│                        = 1 - (0.2 × 0.3) = 1 - 0.06 = 0.94             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Probabilitas Bersyarat

### 7.1 Definisi

```
PROBABILITAS BERSYARAT (CONDITIONAL PROBABILITY)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  P(A|B) adalah probabilitas A terjadi JIKA DIKETAHUI B sudah terjadi. │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              P(A ∩ B)                                           │   │
│  │     P(A|B) = ────────── ,  P(B) > 0                             │   │
│  │               P(B)                                              │   │
│  │                                                                  │   │
│  │  Dibaca: "Probabilitas A given B"                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jika B sudah terjadi, ruang sampel "menyusut" menjadi B:      │   │
│  │                                                                  │   │
│  │     ┌───────────────────────────┐                               │   │
│  │     │    S                      │                               │   │
│  │     │  ┌─────────────────────┐  │                               │   │
│  │     │  │  B                  │  │ ◄── Ini jadi ruang sampel    │   │
│  │     │  │       ┌─────┐       │  │     baru                      │   │
│  │     │  │       │ A∩B │       │  │ ◄── Yang diinginkan: A∩B     │   │
│  │     │  │       └─────┘       │  │                               │   │
│  │     │  └─────────────────────┘  │                               │   │
│  │     └───────────────────────────┘                               │   │
│  │                                                                  │   │
│  │     P(A|B) = Luas(A∩B) / Luas(B)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Contoh Probabilitas Bersyarat

```
CONTOH: PROBABILITAS BERSYARAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Dari Tabel                                                  │
│  ────────────────────                                                   │
│  ┌────────────┬─────────┬─────────┬────────┐                          │
│  │            │ Lulus   │ Tidak   │ Total  │                          │
│  ├────────────┼─────────┼─────────┼────────┤                          │
│  │ Belajar    │   45    │    5    │   50   │                          │
│  │ Tidak      │   15    │   35    │   50   │                          │
│  ├────────────┼─────────┼─────────┼────────┤                          │
│  │ Total      │   60    │   40    │  100   │                          │
│  └────────────┴─────────┴─────────┴────────┘                          │
│                                                                         │
│  P(Lulus | Belajar) = P(Lulus ∩ Belajar) / P(Belajar)                 │
│                     = (45/100) / (50/100)                              │
│                     = 45/50 = 0.9 = 90%                                │
│                                                                         │
│  P(Lulus | Tidak Belajar) = (15/100) / (50/100)                       │
│                           = 15/50 = 0.3 = 30%                          │
│                                                                         │
│  INTERPRETASI: Jika belajar, peluang lulus 90%.                       │
│                Jika tidak belajar, peluang lulus hanya 30%.           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  CONTOH 2: Kartu                                                       │
│  ───────────────                                                        │
│  Diambil 2 kartu berturut-turut TANPA pengembalian.                   │
│  P(kartu ke-2 As | kartu ke-1 As) = ?                                 │
│                                                                         │
│  Setelah kartu 1 adalah As (sudah terjadi):                           │
│  • Tersisa 51 kartu                                                    │
│  • Tersisa 3 As                                                        │
│                                                                         │
│  P(As₂ | As₁) = 3/51 = 1/17 ≈ 0.059                                   │
│                                                                         │
│  Bandingkan dengan P(As₁ ∩ As₂):                                      │
│  P(As₁ ∩ As₂) = P(As₁) × P(As₂|As₁) = 4/52 × 3/51 = 12/2652         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.3 Aturan Perkalian Umum

```
ATURAN PERKALIAN UMUM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dari rumus probabilitas bersyarat, dapat diturunkan:                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     P(A ∩ B) = P(B) × P(A|B)                                    │   │
│  │                                                                  │   │
│  │     atau                                                         │   │
│  │                                                                  │   │
│  │     P(A ∩ B) = P(A) × P(B|A)                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Untuk KEJADIAN INDEPENDEN:                                            │
│  P(A|B) = P(A) (B tidak mempengaruhi A)                               │
│  Sehingga: P(A ∩ B) = P(A) × P(B) ← rumus khusus independen           │
│                                                                         │
│  CONTOH:                                                               │
│  P(kedua kartu As tanpa pengembalian) = ?                             │
│                                                                         │
│  P(As₁ ∩ As₂) = P(As₁) × P(As₂|As₁)                                  │
│               = 4/52 × 3/51                                            │
│               = 12/2652 ≈ 0.0045                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. KONSEP DASAR                                                       │
│     • Ruang sampel (S): semua outcome mungkin                         │
│     • Kejadian (A): himpunan bagian dari S                            │
│     • 0 ≤ P(A) ≤ 1                                                    │
│                                                                         │
│  2. MENGHITUNG PROBABILITAS                                            │
│     • Klasik: P(A) = n(A)/n(S)                                        │
│     • Frekuensi relatif: dari data percobaan                          │
│     • Subjektif: penilaian ahli                                       │
│                                                                         │
│  3. ATURAN KOMPLEMEN                                                   │
│     • P(A') = 1 - P(A)                                                │
│                                                                         │
│  4. ATURAN PENJUMLAHAN                                                 │
│     • Saling lepas: P(A ∪ B) = P(A) + P(B)                            │
│     • Umum: P(A ∪ B) = P(A) + P(B) - P(A ∩ B)                         │
│                                                                         │
│  5. ATURAN PERKALIAN                                                   │
│     • Independen: P(A ∩ B) = P(A) × P(B)                              │
│     • Umum: P(A ∩ B) = P(A) × P(B|A)                                  │
│                                                                         │
│  6. PROBABILITAS BERSYARAT                                             │
│     • P(A|B) = P(A ∩ B) / P(B)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

1. Dari lempar dadu sekali:
   a. P(muncul angka genap)
   b. P(muncul angka > 2)
   c. P(muncul angka genap ATAU > 2)

2. Dari 52 kartu diambil 1:
   a. P(Queen atau King)
   b. P(kartu merah atau As)

3. Koin dilempar 4 kali. Tentukan:
   a. P(semua Gambar)
   b. P(minimal 1 Angka)

4. Dari tabel berikut:
   ┌─────────┬─────────┬─────────┬────────┐
   │         │ Perokok │ Bukan   │ Total  │
   ├─────────┼─────────┼─────────┼────────┤
   │ Sakit   │   28    │   12    │   40   │
   │ Sehat   │   22    │   38    │   60   │
   ├─────────┼─────────┼─────────┼────────┤
   │ Total   │   50    │   50    │  100   │
   └─────────┴─────────┴─────────┴────────┘
   
   a. P(Sakit | Perokok)
   b. P(Perokok | Sakit)
```

---

## 10. Referensi

1. Walpole, R. E., et al. (2016). *Probability and Statistics*. Pearson.
2. Ross, S. (2014). *A First Course in Probability*. Pearson.
3. Bluman, A. G. (2018). *Elementary Statistics*. McGraw-Hill.

---

## 11. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Distribusi Diskrit**
- Distribusi Binomial
- Distribusi Poisson
- Nilai harapan dan varians
