# Pengantar Logika Matematika
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-17
**Level:** Fundamental
**Keywords:** logika, matematika, penalaran, argumen, premis, kesimpulan, valid, sound, deduktif, induktif

---

## 1. Pendahuluan

```
PENGANTAR LOGIKA MATEMATIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOGIKA adalah studi tentang PENALARAN yang VALID dan BENAR.           │
│  Logika matematika memberikan fondasi untuk pemrograman, pembuktian,   │
│  dan pengambilan keputusan dalam ilmu komputer.                        │
│                                                                         │
│  MENGAPA MEMPELAJARI LOGIKA?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FONDASI MATEMATIKA                                          │   │
│  │     └── Semua pembuktian matematis berbasis logika              │   │
│  │                                                                  │   │
│  │  2. DASAR PEMROGRAMAN                                           │   │
│  │     └── If-else, loop, kondisi → logika                         │   │
│  │                                                                  │   │
│  │  3. PROBLEM SOLVING                                             │   │
│  │     └── Analisis sistematis dan berpikir kritis                 │   │
│  │                                                                  │   │
│  │  4. ARTIFICIAL INTELLIGENCE                                     │   │
│  │     └── Sistem pakar, logika fuzzy, reasoning                   │   │
│  │                                                                  │   │
│  │  5. DATABASE & QUERY                                            │   │
│  │     └── SQL WHERE clause menggunakan logika                     │   │
│  │                                                                  │   │
│  │  6. CIRCUIT DESIGN                                              │   │
│  │     └── Gerbang logika (AND, OR, NOT, XOR)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami definisi dan sejarah logika matematika               │   │
│  │ • Mengenal jenis-jenis penalaran (deduktif vs induktif)         │   │
│  │ • Memahami konsep argumen, premis, dan kesimpulan               │   │
│  │ • Mengenal validitas dan soundness                              │   │
│  │ • Memahami hubungan logika dengan ilmu komputer                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Sejarah Singkat Logika

```
SEJARAH PERKEMBANGAN LOGIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GARIS WAKTU PERKEMBANGAN LOGIKA:                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ~350 SM     Aristoteles - "Bapak Logika"                       │   │
│  │      │       └── Silogisme, logika formal pertama               │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  ~300 SM     Stoic (Chrysippus)                                 │   │
│  │      │       └── Logika proposisional awal                      │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  Abad 19     George Boole (1854)                                │   │
│  │      │       └── "The Laws of Thought" - Aljabar Boolean        │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  1879        Gottlob Frege                                      │   │
│  │      │       └── "Begriffsschrift" - Logika predikat            │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  1910-1913   Russell & Whitehead                                │   │
│  │      │       └── "Principia Mathematica"                        │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  1931        Kurt Gödel                                         │   │
│  │      │       └── Teorema Ketidaklengkapan                       │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  1936        Alan Turing                                        │   │
│  │      │       └── Mesin Turing, fondasi komputasi                │   │
│  │      │                                                          │   │
│  │      ▼                                                          │   │
│  │  1937        Claude Shannon                                     │   │
│  │              └── Aljabar Boolean untuk sirkuit listrik          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOKOH PENTING:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ARISTOTELES (384-322 SM)                                       │   │
│  │  ┌───────────────────────────────────────────────────────────┐  │   │
│  │  │ • Filsuf Yunani, murid Plato                             │  │   │
│  │  │ • Menciptakan SILOGISME                                   │  │   │
│  │  │ • Contoh terkenal:                                        │  │   │
│  │  │                                                           │  │   │
│  │  │   Premis 1: Semua manusia fana (mortal)                  │  │   │
│  │  │   Premis 2: Socrates adalah manusia                      │  │   │
│  │  │   ─────────────────────────────────                       │  │   │
│  │  │   Kesimpulan: Socrates fana                              │  │   │
│  │  └───────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  GEORGE BOOLE (1815-1864)                                       │   │
│  │  ┌───────────────────────────────────────────────────────────┐  │   │
│  │  │ • Matematikawan Inggris                                   │  │   │
│  │  │ • Menciptakan ALJABAR BOOLEAN                             │  │   │
│  │  │ • Menggunakan simbol 0 dan 1 untuk FALSE dan TRUE        │  │   │
│  │  │ • Dasar dari semua sistem digital modern                  │  │   │
│  │  └───────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Definisi dan Konsep Dasar

```
DEFINISI LOGIKA MATEMATIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  LOGIKA adalah ilmu yang mempelajari metode dan prinsip        │   │
│  │  untuk membedakan PENALARAN yang BENAR dari yang SALAH.        │   │
│  │                                                                  │   │
│  │  LOGIKA MATEMATIKA adalah cabang matematika yang menggunakan   │   │
│  │  simbol dan aturan formal untuk menganalisis argumen.          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ISTILAH PENTING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PERNYATAAN (Statement/Proposition)                             │   │
│  │  ├── Kalimat deklaratif yang bernilai BENAR atau SALAH         │   │
│  │  ├── Tidak bisa keduanya sekaligus                             │   │
│  │  └── Contoh:                                                    │   │
│  │      ✓ "Jakarta adalah ibu kota Indonesia" → BENAR             │   │
│  │      ✓ "2 + 2 = 5" → SALAH                                     │   │
│  │      ✓ "7 adalah bilangan prima" → BENAR                       │   │
│  │                                                                  │   │
│  │  BUKAN PERNYATAAN:                                              │   │
│  │  ├── Pertanyaan: "Jam berapa sekarang?"                        │   │
│  │  ├── Perintah: "Tutup pintu itu!"                              │   │
│  │  ├── Seruan: "Hore!"                                           │   │
│  │  └── Paradoks: "Pernyataan ini salah"                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NILAI KEBENARAN (Truth Value):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Setiap pernyataan memiliki tepat SATU nilai kebenaran:        │   │
│  │                                                                  │   │
│  │  ┌─────────────┬─────────────┐                                  │   │
│  │  │   BENAR     │    SALAH    │                                  │   │
│  │  ├─────────────┼─────────────┤                                  │   │
│  │  │    TRUE     │    FALSE    │                                  │   │
│  │  │      T      │      F      │                                  │   │
│  │  │      1      │      0      │                                  │   │
│  │  │     ⊤       │      ⊥      │                                  │   │
│  │  └─────────────┴─────────────┘                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH IDENTIFIKASI PERNYATAAN:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. "Bumi mengelilingi Matahari"                                │   │
│  │     → Pernyataan, nilai = BENAR                                 │   │
│  │                                                                  │   │
│  │  2. "x + 5 = 10"                                                │   │
│  │     → Kalimat terbuka (open sentence), bukan pernyataan         │   │
│  │     → Menjadi pernyataan jika x diberi nilai                    │   │
│  │                                                                  │   │
│  │  3. "Apakah hujan hari ini?"                                    │   │
│  │     → Bukan pernyataan (pertanyaan)                             │   │
│  │                                                                  │   │
│  │  4. "Setiap bilangan genap > 2 adalah jumlah dua prima"         │   │
│  │     → Pernyataan (Konjektur Goldbach, tidak diketahui T/F)     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Jenis Penalaran

```
JENIS-JENIS PENALARAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PENALARAN adalah proses berpikir untuk mencapai kesimpulan.           │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │                        PENALARAN                                  │  │
│  │                           │                                       │  │
│  │           ┌───────────────┴───────────────┐                      │  │
│  │           │                               │                       │  │
│  │      DEDUKTIF                        INDUKTIF                    │  │
│  │    (Umum → Khusus)                 (Khusus → Umum)               │  │
│  │                                                                   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  PENALARAN DEDUKTIF:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DEFINISI:                                                       │   │
│  │  Proses penalaran dari UMUM ke KHUSUS.                          │   │
│  │  Jika premis benar, kesimpulan PASTI benar.                     │   │
│  │                                                                  │   │
│  │  KARAKTERISTIK:                                                  │   │
│  │  • Kesimpulan tidak melampaui informasi dalam premis            │   │
│  │  • Jika valid dan premis benar → kesimpulan pasti benar         │   │
│  │  • Fokus pada VALIDITAS struktur argumen                        │   │
│  │                                                                  │   │
│  │  CONTOH 1:                                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  Premis 1: Semua mamalia berdarah panas                    │ │   │
│  │  │  Premis 2: Paus adalah mamalia                             │ │   │
│  │  │  ─────────────────────────────────────────────────────     │ │   │
│  │  │  Kesimpulan: Paus berdarah panas                           │ │   │
│  │  │                                                            │ │   │
│  │  │  ✓ Argumen VALID - struktur benar                         │ │   │
│  │  │  ✓ Argumen SOUND - premis dan kesimpulan benar            │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  CONTOH 2:                                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  Premis 1: Semua burung bisa terbang                       │ │   │
│  │  │  Premis 2: Penguin adalah burung                           │ │   │
│  │  │  ─────────────────────────────────────────────────────     │ │   │
│  │  │  Kesimpulan: Penguin bisa terbang                          │ │   │
│  │  │                                                            │ │   │
│  │  │  ✓ Argumen VALID - struktur benar                         │ │   │
│  │  │  ✗ Argumen NOT SOUND - premis 1 salah!                    │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENALARAN INDUKTIF:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DEFINISI:                                                       │   │
│  │  Proses penalaran dari KHUSUS ke UMUM.                          │   │
│  │  Kesimpulan bersifat PROBABILISTIK, tidak pasti 100%.           │   │
│  │                                                                  │   │
│  │  KARAKTERISTIK:                                                  │   │
│  │  • Kesimpulan melampaui informasi dalam premis                  │   │
│  │  • Semakin banyak bukti → kesimpulan semakin kuat               │   │
│  │  • Digunakan dalam sains untuk membuat hipotesis                │   │
│  │                                                                  │   │
│  │  CONTOH 1:                                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  Observasi 1: Angsa #1 berwarna putih                      │ │   │
│  │  │  Observasi 2: Angsa #2 berwarna putih                      │ │   │
│  │  │  Observasi 3: Angsa #3 berwarna putih                      │ │   │
│  │  │  ...                                                       │ │   │
│  │  │  Observasi n: Angsa #n berwarna putih                      │ │   │
│  │  │  ─────────────────────────────────────────────────────     │ │   │
│  │  │  Kesimpulan: SEMUA angsa berwarna putih                    │ │   │
│  │  │                                                            │ │   │
│  │  │  ⚠ Kesimpulan bisa SALAH! (ada angsa hitam di Australia)  │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  CONTOH 2 (Sains):                                               │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  Observasi: Matahari terbit dari timur selama 1000 hari    │ │   │
│  │  │  ─────────────────────────────────────────────────────     │ │   │
│  │  │  Kesimpulan: Matahari SELALU terbit dari timur             │ │   │
│  │  │                                                            │ │   │
│  │  │  ✓ Kesimpulan sangat kuat (banyak bukti)                  │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Aspek         │  Deduktif           │  Induktif               │   │
│  │  ──────────────┼─────────────────────┼─────────────────────────│   │
│  │  Arah          │  Umum → Khusus      │  Khusus → Umum          │   │
│  │  Kepastian     │  Pasti (jika valid) │  Probabilistik          │   │
│  │  Kesimpulan    │  ⊆ Premis           │  ⊇ Premis               │   │
│  │  Kekuatan      │  Validitas          │  Banyaknya bukti        │   │
│  │  Penggunaan    │  Matematika, Logika │  Sains, Statistik       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Argumen, Premis, dan Kesimpulan

```
STRUKTUR ARGUMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ARGUMEN adalah kumpulan pernyataan dimana satu atau lebih      │   │
│  │  pernyataan (PREMIS) digunakan untuk mendukung pernyataan       │   │
│  │  lain (KESIMPULAN).                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN ARGUMEN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                      ARGUMEN                                     │   │
│  │                         │                                        │   │
│  │          ┌──────────────┴──────────────┐                        │   │
│  │          │                             │                         │   │
│  │       PREMIS                      KESIMPULAN                    │   │
│  │    (P₁, P₂, ... Pn)                  (C)                        │   │
│  │          │                             │                         │   │
│  │    Mengandung                    Apa yang ingin                 │   │
│  │    bukti/alasan                  dibuktikan                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI FORMAL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  P₁, P₂, P₃, ..., Pn ⊢ C                                       │   │
│  │        atau                                                      │   │
│  │  P₁, P₂, P₃, ..., Pn ∴ C                                       │   │
│  │                                                                  │   │
│  │  Simbol ⊢ atau ∴ dibaca "maka" atau "oleh karena itu"          │   │
│  │                                                                  │   │
│  │  CONTOH:                                                         │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  P₁: Jika hujan, maka jalan basah                          │ │   │
│  │  │  P₂: Hujan turun                                           │ │   │
│  │  │  ──────────────────────────                                │ │   │
│  │  │  C: Jalan basah                                            │ │   │
│  │  │                                                            │ │   │
│  │  │  Notasi: P₁, P₂ ∴ C                                       │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INDIKATOR KATA:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INDIKATOR PREMIS:          INDIKATOR KESIMPULAN:               │   │
│  │  • Karena...                • Oleh karena itu...                │   │
│  │  • Sebab...                 • Jadi...                           │   │
│  │  • Mengingat...             • Maka...                           │   │
│  │  • Diberikan bahwa...       • Dapat disimpulkan...              │   │
│  │  • Dengan alasan...         • Dengan demikian...                │   │
│  │  • Faktanya...              • Terbukti bahwa...                 │   │
│  │                                                                  │   │
│  │  CONTOH:                                                         │   │
│  │  "KARENA semua mahasiswa harus UAS, dan MENGINGAT Budi adalah  │   │
│  │   mahasiswa, MAKA Budi harus UAS."                              │   │
│  │                                                                  │   │
│  │  ├── Premis 1: Semua mahasiswa harus UAS                        │   │
│  │  ├── Premis 2: Budi adalah mahasiswa                            │   │
│  │  └── Kesimpulan: Budi harus UAS                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH ANALISIS ARGUMEN:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ARGUMEN 1:                                                      │   │
│  │  "Semua programmer menguasai logika. Andi adalah programmer.    │   │
│  │   Jadi, Andi menguasai logika."                                 │   │
│  │                                                                  │   │
│  │  Analisis:                                                       │   │
│  │  ├── P₁: Semua programmer menguasai logika                      │   │
│  │  ├── P₂: Andi adalah programmer                                 │   │
│  │  └── C: Andi menguasai logika                                   │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  ARGUMEN 2:                                                      │   │
│  │  "Karena hari ini mendung dan biasanya mendung berarti hujan,   │   │
│  │   maka kemungkinan besar akan hujan."                           │   │
│  │                                                                  │   │
│  │  Analisis:                                                       │   │
│  │  ├── P₁: Hari ini mendung                                       │   │
│  │  ├── P₂: Biasanya mendung berarti hujan                         │   │
│  │  └── C: Kemungkinan besar akan hujan                            │   │
│  │                                                                  │   │
│  │  Catatan: Ini penalaran INDUKTIF (tidak pasti 100%)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Validitas dan Soundness

```
VALIDITAS DAN SOUNDNESS (KEKUATAN) ARGUMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DUA KRITERIA PENTING UNTUK MENILAI ARGUMEN:                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ARGUMEN BAIK                                  │   │
│  │                         │                                        │   │
│  │           ┌─────────────┴─────────────┐                         │   │
│  │           │                           │                          │   │
│  │       VALID                        SOUND                        │   │
│  │    (Struktur OK)              (Valid + Premis Benar)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VALIDITAS (VALIDITY):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DEFINISI:                                                       │   │
│  │  Argumen VALID jika STRUKTUR penalarannya benar.                │   │
│  │  JIKA premis benar, maka kesimpulan PASTI benar.                │   │
│  │                                                                  │   │
│  │  ⚠ PENTING: Validitas TIDAK menjamin kebenaran premis!         │   │
│  │                                                                  │   │
│  │  VALID + PREMIS BENAR → KESIMPULAN BENAR (pasti)                │   │
│  │  VALID + PREMIS SALAH → KESIMPULAN ? (tidak tentu)              │   │
│  │                                                                  │   │
│  │  CONTOH ARGUMEN VALID:                                           │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  P₁: Semua hewan memiliki sayap                            │ │   │
│  │  │  P₂: Gajah adalah hewan                                    │ │   │
│  │  │  ──────────────────────────                                │ │   │
│  │  │  C: Gajah memiliki sayap                                   │ │   │
│  │  │                                                            │ │   │
│  │  │  ✓ VALID (struktur benar)                                 │ │   │
│  │  │  ✗ NOT SOUND (premis 1 salah)                             │ │   │
│  │  │  ✗ Kesimpulan SALAH                                       │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOUNDNESS (KEKUATAN):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DEFINISI:                                                       │   │
│  │  Argumen SOUND jika:                                            │   │
│  │  1. Argumen VALID, DAN                                          │   │
│  │  2. SEMUA premis BENAR                                          │   │
│  │                                                                  │   │
│  │  SOUND → KESIMPULAN PASTI BENAR!                                │   │
│  │                                                                  │   │
│  │  CONTOH ARGUMEN SOUND:                                           │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  P₁: Semua ikan bernafas dengan insang                     │ │   │
│  │  │  P₂: Salmon adalah ikan                                    │ │   │
│  │  │  ──────────────────────────                                │ │   │
│  │  │  C: Salmon bernafas dengan insang                          │ │   │
│  │  │                                                            │ │   │
│  │  │  ✓ VALID (struktur benar)                                 │ │   │
│  │  │  ✓ SOUND (premis benar)                                   │ │   │
│  │  │  ✓ Kesimpulan BENAR                                       │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEMUNGKINAN:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┬──────────────┬──────────────┬───────────────────┐  │   │
│  │  │  Valid? │ Premis Benar?│    Sound?    │  Kesimpulan?       │  │   │
│  │  ├─────────┼──────────────┼──────────────┼───────────────────┤  │   │
│  │  │   Ya    │     Ya       │     Ya       │  PASTI BENAR      │  │   │
│  │  │   Ya    │    Tidak     │    Tidak     │  Tidak tentu      │  │   │
│  │  │  Tidak  │     Ya       │    Tidak     │  Tidak tentu      │  │   │
│  │  │  Tidak  │    Tidak     │    Tidak     │  Tidak tentu      │  │   │
│  │  └─────────┴──────────────┴──────────────┴───────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ARGUMEN INVALID (FALLACY):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CONTOH ARGUMEN TIDAK VALID:                                     │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  P₁: Jika hujan, maka jalan basah                          │ │   │
│  │  │  P₂: Jalan basah                                           │ │   │
│  │  │  ──────────────────────────                                │ │   │
│  │  │  C: Hujan                                                  │ │   │
│  │  │                                                            │ │   │
│  │  │  ✗ TIDAK VALID!                                           │ │   │
│  │  │  → Jalan bisa basah karena alasan lain (siram air, dll)   │ │   │
│  │  │  → Ini disebut "Affirming the Consequent" (Fallacy)       │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Hubungan Logika dengan Ilmu Komputer

```
LOGIKA DALAM ILMU KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Logika adalah FONDASI dari seluruh ilmu komputer.                     │
│                                                                         │
│  APLIKASI LOGIKA:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PEMROGRAMAN                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │                                                            │ │   │
│  │  │  IF-ELSE Statement:                                        │ │   │
│  │  │  ┌──────────────────────────────────────────────────────┐ │ │   │
│  │  │  │  if (kondisi AND kondisi2) {                        │ │ │   │
│  │  │  │      // lakukan sesuatu                             │ │ │   │
│  │  │  │  } else if (kondisi3 OR kondisi4) {                 │ │ │   │
│  │  │  │      // lakukan yang lain                           │ │ │   │
│  │  │  │  } else {                                           │ │ │   │
│  │  │  │      // default                                      │ │ │   │
│  │  │  │  }                                                   │ │ │   │
│  │  │  └──────────────────────────────────────────────────────┘ │ │   │
│  │  │                                                            │ │   │
│  │  │  Boolean Expression:                                       │ │   │
│  │  │  • (age >= 18 AND hasID) → canVote = true                │ │   │
│  │  │  • (score >= 60 OR hasBonus) → passed = true             │ │   │
│  │  │  • NOT(isEmpty) → hasData = true                         │ │   │
│  │  │                                                            │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. DATABASE & SQL                                               │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │                                                            │ │   │
│  │  │  SELECT * FROM mahasiswa                                   │ │   │
│  │  │  WHERE (semester >= 3 AND ipk > 3.0)                      │ │   │
│  │  │     OR (semester >= 5 AND jurusan = 'Informatika');       │ │   │
│  │  │                                                            │ │   │
│  │  │  → Menggunakan AND, OR, NOT untuk filter data             │ │   │
│  │  │                                                            │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. DIGITAL CIRCUIT                                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │                                                            │ │   │
│  │  │  Gerbang Logika (Logic Gates):                            │ │   │
│  │  │                                                            │ │   │
│  │  │  AND Gate:    A ──┐                                       │ │   │
│  │  │                   ├─D──── A AND B                         │ │   │
│  │  │               B ──┘                                       │ │   │
│  │  │                                                            │ │   │
│  │  │  OR Gate:     A ──┐                                       │ │   │
│  │  │                   ├─>──── A OR B                          │ │   │
│  │  │               B ──┘                                       │ │   │
│  │  │                                                            │ │   │
│  │  │  NOT Gate:    A ───>o──── NOT A                           │ │   │
│  │  │                                                            │ │   │
│  │  │  XOR Gate:    A ──┐                                       │ │   │
│  │  │                   ├─=)──── A XOR B                        │ │   │
│  │  │               B ──┘                                       │ │   │
│  │  │                                                            │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. ARTIFICIAL INTELLIGENCE                                      │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │                                                            │ │   │
│  │  │  Expert Systems (Sistem Pakar):                           │ │   │
│  │  │  ┌──────────────────────────────────────────────────────┐ │ │   │
│  │  │  │  IF demam AND batuk AND pilek THEN                  │ │ │   │
│  │  │  │      diagnosis = "Kemungkinan flu"                   │ │ │   │
│  │  │  │  IF demam AND nyeri_sendi AND lemas THEN            │ │ │   │
│  │  │  │      diagnosis = "Kemungkinan demam berdarah"        │ │ │   │
│  │  │  └──────────────────────────────────────────────────────┘ │ │   │
│  │  │                                                            │ │   │
│  │  │  Prolog (Logic Programming Language):                     │ │   │
│  │  │  ┌──────────────────────────────────────────────────────┐ │ │   │
│  │  │  │  parent(tom, mary).                                  │ │ │   │
│  │  │  │  parent(tom, john).                                  │ │ │   │
│  │  │  │  grandparent(X, Z) :- parent(X, Y), parent(Y, Z).   │ │ │   │
│  │  │  └──────────────────────────────────────────────────────┘ │ │   │
│  │  │                                                            │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. FORMAL VERIFICATION                                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │                                                            │ │   │
│  │  │  • Membuktikan kebenaran software secara matematis        │ │   │
│  │  │  • Digunakan untuk sistem kritis (pesawat, medis)         │ │   │
│  │  │  • Model checking, theorem proving                        │ │   │
│  │  │                                                            │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Cabang-cabang Logika

```
CABANG-CABANG LOGIKA MATEMATIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KLASIFIKASI LOGIKA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                      LOGIKA MATEMATIKA                           │   │
│  │                             │                                    │   │
│  │     ┌───────────────────────┼───────────────────────┐           │   │
│  │     │                       │                       │            │   │
│  │  LOGIKA              LOGIKA                  LOGIKA             │   │
│  │  PROPOSISIONAL       PREDIKAT               MODAL               │   │
│  │  (Propositional)     (Predicate/            (Modal Logic)       │   │
│  │                       First-Order)                               │   │
│  │     │                       │                       │            │   │
│  │  ┌──┴──┐             ┌──────┴──────┐         ┌──────┴──────┐    │   │
│  │  │     │             │             │         │             │     │   │
│  │ Klasik Non-klasik   Universal  Eksistensial  Necessity  Possibility│   │
│  │                       ∀           ∃            □           ◇     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. LOGIKA PROPOSISIONAL (akan dipelajari di pertemuan 2-7):           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mempelajari hubungan antar PROPOSISI                         │   │
│  │  • Menggunakan operator logika: AND, OR, NOT, →, ↔             │   │
│  │  • Proposisi adalah unit terkecil                               │   │
│  │                                                                  │   │
│  │  Contoh:                                                         │   │
│  │  p: "Hari ini hujan"                                            │   │
│  │  q: "Saya bawa payung"                                          │   │
│  │  p → q: "Jika hari ini hujan, maka saya bawa payung"           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. LOGIKA PREDIKAT (akan dipelajari di pertemuan 8):                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mempelajari struktur INTERNAL proposisi                      │   │
│  │  • Menggunakan predikat, variabel, dan kuantor                  │   │
│  │  • Lebih ekspresif dari logika proposisional                    │   │
│  │                                                                  │   │
│  │  Contoh:                                                         │   │
│  │  ∀x (Manusia(x) → Fana(x))                                      │   │
│  │  "Untuk semua x, jika x adalah manusia, maka x fana"            │   │
│  │                                                                  │   │
│  │  ∃x (Mahasiswa(x) ∧ IPK(x) > 3.5)                               │   │
│  │  "Ada mahasiswa x yang IPK-nya lebih dari 3.5"                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. LOGIKA MODAL (topik lanjut):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mempelajari konsep "keharusan" dan "kemungkinan"             │   │
│  │  • Simbol: □ (necessarily), ◇ (possibly)                        │   │
│  │                                                                  │   │
│  │  Contoh:                                                         │   │
│  │  □p: "Pasti p" (p benar di semua kemungkinan dunia)            │   │
│  │  ◇p: "Mungkin p" (p benar di setidaknya satu dunia)            │   │
│  │                                                                  │   │
│  │  Aplikasi: AI planning, knowledge representation               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. LOGIKA NON-KLASIK LAINNYA:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Fuzzy Logic: nilai kebenaran antara 0 dan 1                  │   │
│  │    Contoh: "Hari ini panas" = 0.7 (cukup panas)                 │   │
│  │                                                                  │   │
│  │  • Temporal Logic: logika dengan waktu                          │   │
│  │    Contoh: "Lampu AKAN menyala" (sometime in future)            │   │
│  │                                                                  │   │
│  │  • Intuitionistic Logic: menolak law of excluded middle        │   │
│  │                                                                  │   │
│  │  • Paraconsistent Logic: memungkinkan kontradiksi               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POIN-POIN PENTING:                                                    │
│                                                                         │
│  1. DEFINISI LOGIKA                                                    │
│     • Ilmu tentang penalaran yang valid dan benar                      │
│     • Fondasi matematika dan ilmu komputer                             │
│                                                                         │
│  2. PERNYATAAN (PROPOSISI)                                             │
│     • Kalimat deklaratif bernilai BENAR atau SALAH                     │
│     • Tidak bisa keduanya sekaligus                                    │
│                                                                         │
│  3. JENIS PENALARAN                                                    │
│     ┌────────────────┬───────────────────────────────────────────┐     │
│     │   DEDUKTIF     │  Umum → Khusus, kesimpulan pasti          │     │
│     │   INDUKTIF     │  Khusus → Umum, kesimpulan probabilistik  │     │
│     └────────────────┴───────────────────────────────────────────┘     │
│                                                                         │
│  4. STRUKTUR ARGUMEN                                                   │
│     • Premis: pernyataan pendukung                                     │
│     • Kesimpulan: pernyataan yang ingin dibuktikan                     │
│     • Notasi: P₁, P₂, ..., Pn ∴ C                                      │
│                                                                         │
│  5. VALIDITAS vs SOUNDNESS                                             │
│     ┌────────────────┬───────────────────────────────────────────┐     │
│     │   VALID        │  Struktur argumen benar                   │     │
│     │   SOUND        │  Valid + semua premis benar               │     │
│     └────────────────┴───────────────────────────────────────────┘     │
│                                                                         │
│  6. APLIKASI DALAM KOMPUTER                                            │
│     • Pemrograman: if-else, boolean expression                        │
│     • Database: SQL WHERE clause                                       │
│     • Hardware: logic gates                                            │
│     • AI: expert systems, reasoning                                    │
│                                                                         │
│  7. CABANG LOGIKA                                                      │
│     • Logika Proposisional: hubungan antar proposisi                   │
│     • Logika Predikat: struktur internal proposisi                     │
│     • Logika Modal: keharusan dan kemungkinan                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Identifikasi Pernyataan
Tentukan apakah berikut ini adalah PERNYATAAN atau BUKAN. Jika pernyataan, tentukan nilai kebenarannya (T/F/tidak diketahui).

a) "2 + 3 = 5"
b) "Apakah kamu sudah makan?"
c) "x > 10"
d) "Indonesia merdeka tahun 1945"
e) "Tutup jendela itu!"
f) "Semua bilangan prima adalah ganjil"

### Latihan 2: Analisis Argumen
Identifikasi PREMIS dan KESIMPULAN dari argumen berikut:

a) "Karena semua mahasiswa informatika belajar logika, dan Budi adalah mahasiswa informatika, maka Budi belajar logika."

b) "Jika aplikasi crash, maka ada bug. Aplikasi crash. Jadi, ada bug."

c) "Dosen menguasai materi kuliah. Dr. Made adalah dosen. Dengan demikian, Dr. Made menguasai materi kuliah."

### Latihan 3: Validitas dan Soundness
Tentukan apakah argumen berikut VALID dan SOUND:

a) Premis 1: Semua kucing berkaki empat
   Premis 2: Garfield adalah kucing
   Kesimpulan: Garfield berkaki empat

b) Premis 1: Semua burung bisa berenang
   Premis 2: Elang adalah burung
   Kesimpulan: Elang bisa berenang

c) Premis 1: Jika hujan, saya bawa payung
   Premis 2: Saya bawa payung
   Kesimpulan: Hujan

### Latihan 4: Jenis Penalaran
Tentukan apakah penalaran berikut DEDUKTIF atau INDUKTIF:

a) "Matahari terbit dari timur selama 100 tahun terakhir. Jadi, besok matahari juga akan terbit dari timur."

b) "Semua siswa yang lulus harus memiliki nilai >= 60. Ani lulus. Maka, nilai Ani >= 60."

c) "Semua smartphone yang saya uji coba memiliki bug. Jadi, semua smartphone memiliki bug."

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Hurley, Patrick J. "A Concise Introduction to Logic."
3. Copi, Irving M. "Introduction to Logic."
4. Mendelson, Elliott. "Introduction to Mathematical Logic."
5. Enderton, Herbert B. "A Mathematical Introduction to Logic."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Proposisi dan Nilai Kebenaran**
- Proposisi sederhana dan majemuk
- Simbol logika (p, q, r, ...)
- Operator logika dasar
- Pengenalan tabel kebenaran
