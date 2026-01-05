# Metode Pembuktian Matematis
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** pembuktian, direct proof, contrapositive, contradiction, cases, induction

---

## 1. Pendahuluan

```
METODE PEMBUKTIAN MATEMATIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PEMBUKTIAN adalah argumen logis yang menunjukkan bahwa                │
│  suatu pernyataan matematika PASTI BENAR.                              │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami struktur pembuktian formal                           │   │
│  │ • Menguasai pembuktian langsung (direct proof)                  │   │
│  │ • Menerapkan pembuktian kontrapositif                           │   │
│  │ • Menggunakan pembuktian dengan kontradiksi                     │   │
│  │ • Memahami pembuktian dengan kasus                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS-JENIS PEMBUKTIAN:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Pembuktian Langsung (Direct Proof)                          │   │
│  │  2. Pembuktian Kontrapositif (Contrapositive)                   │   │
│  │  3. Pembuktian dengan Kontradiksi (Contradiction)               │   │
│  │  4. Pembuktian dengan Kasus (Proof by Cases)                    │   │
│  │  5. Pembuktian dengan Induksi (Mathematical Induction)          │   │
│  │  6. Pembuktian Eksistensi (Existence Proof)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Pembuktian Langsung (Direct Proof)

```
DIRECT PROOF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p → q:                                       │   │
│  │  1. ASUMSIKAN p benar                                           │   │
│  │  2. Gunakan definisi, teorema, dan aturan logika               │   │
│  │  3. TUNJUKKAN bahwa q juga benar                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: Buktikan "Jika n genap, maka n² genap"                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BUKTI:                                                          │   │
│  │                                                                  │   │
│  │  Asumsikan n genap.                                             │   │
│  │                                                                  │   │
│  │  Berdasarkan definisi, n genap berarti:                         │   │
│  │  n = 2k untuk suatu integer k                                   │   │
│  │                                                                  │   │
│  │  Maka:                                                           │   │
│  │  n² = (2k)²                                                     │   │
│  │     = 4k²                                                       │   │
│  │     = 2(2k²)                                                    │   │
│  │                                                                  │   │
│  │  Karena 2k² adalah integer, maka n² = 2(integer).              │   │
│  │  Berdasarkan definisi, n² adalah GENAP. ∎                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Buktikan "Jumlah dua bilangan ganjil adalah genap"          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BUKTI:                                                          │   │
│  │                                                                  │   │
│  │  Misalkan a dan b adalah bilangan ganjil.                       │   │
│  │                                                                  │   │
│  │  Berdasarkan definisi:                                          │   │
│  │  a = 2m + 1 untuk suatu integer m                               │   │
│  │  b = 2n + 1 untuk suatu integer n                               │   │
│  │                                                                  │   │
│  │  Maka:                                                           │   │
│  │  a + b = (2m + 1) + (2n + 1)                                    │   │
│  │        = 2m + 2n + 2                                            │   │
│  │        = 2(m + n + 1)                                           │   │
│  │                                                                  │   │
│  │  Karena (m + n + 1) adalah integer, maka a + b = 2(integer).   │   │
│  │  Jadi a + b adalah GENAP. ∎                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pembuktian Kontrapositif

```
CONTRAPOSITIVE PROOF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p → q:                                       │   │
│  │  Buktikan yang SETARA: ¬q → ¬p                                  │   │
│  │                                                                  │   │
│  │  1. ASUMSIKAN ¬q (q salah)                                      │   │
│  │  2. TUNJUKKAN bahwa ¬p (p juga salah)                           │   │
│  │                                                                  │   │
│  │  Karena p → q ≡ ¬q → ¬p, pembuktian selesai.                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN DIGUNAKAN?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Gunakan kontrapositif ketika:                                  │   │
│  │  • Lebih mudah bekerja dengan ¬q daripada p                     │   │
│  │  • Hipotesis p terlalu umum                                     │   │
│  │  • Kesimpulan q sulit ditunjukkan langsung                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: Buktikan "Jika n² ganjil, maka n ganjil"                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kontrapositif: "Jika n genap, maka n² genap"                   │   │
│  │                                                                  │   │
│  │  BUKTI:                                                          │   │
│  │                                                                  │   │
│  │  Asumsikan n genap, maka n = 2k untuk suatu integer k.         │   │
│  │                                                                  │   │
│  │  n² = (2k)² = 4k² = 2(2k²)                                      │   │
│  │                                                                  │   │
│  │  Karena 2k² adalah integer, n² genap. ∎                         │   │
│  │                                                                  │   │
│  │  Karena kontrapositifnya benar, maka pernyataan asal benar.    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Buktikan "Jika 3n + 2 ganjil, maka n ganjil"                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kontrapositif: "Jika n genap, maka 3n + 2 genap"               │   │
│  │                                                                  │   │
│  │  BUKTI:                                                          │   │
│  │                                                                  │   │
│  │  Asumsikan n genap, maka n = 2k untuk suatu integer k.         │   │
│  │                                                                  │   │
│  │  3n + 2 = 3(2k) + 2                                             │   │
│  │         = 6k + 2                                                │   │
│  │         = 2(3k + 1)                                             │   │
│  │                                                                  │   │
│  │  Karena 3k + 1 adalah integer, 3n + 2 genap. ∎                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Pembuktian dengan Kontradiksi

```
PROOF BY CONTRADICTION (REDUCTIO AD ABSURDUM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p:                                           │   │
│  │  1. ASUMSIKAN ¬p (negasi dari p)                                │   │
│  │  2. Turunkan KONTRADIKSI (sesuatu yang mustahil)                │   │
│  │  3. Karena kontradiksi mustahil, maka ¬p salah                  │   │
│  │  4. Jadi p BENAR                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: Buktikan √2 adalah irrasional                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BUKTI:                                                          │   │
│  │                                                                  │   │
│  │  Asumsikan √2 rasional.                                         │   │
│  │  Maka √2 = a/b dimana a, b integer, b ≠ 0,                     │   │
│  │  dan a/b dalam bentuk tersederhana (GCD(a,b) = 1).             │   │
│  │                                                                  │   │
│  │  √2 = a/b                                                       │   │
│  │  2 = a²/b²                                                      │   │
│  │  2b² = a²                                                       │   │
│  │                                                                  │   │
│  │  Jadi a² genap, yang berarti a genap.                          │   │
│  │  Maka a = 2k untuk suatu integer k.                            │   │
│  │                                                                  │   │
│  │  2b² = (2k)² = 4k²                                              │   │
│  │  b² = 2k²                                                       │   │
│  │                                                                  │   │
│  │  Jadi b² genap, yang berarti b genap.                          │   │
│  │                                                                  │   │
│  │  KONTRADIKSI: a dan b keduanya genap,                          │   │
│  │  tapi kita asumsikan a/b tersederhana!                         │   │
│  │                                                                  │   │
│  │  Jadi asumsi salah, √2 IRRASIONAL. ∎                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Buktikan "Ada tak hingga banyak bilangan prima"             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BUKTI (Euclid):                                                 │   │
│  │                                                                  │   │
│  │  Asumsikan hanya ada TERBATAS banyak bilangan prima:           │   │
│  │  p₁, p₂, p₃, ..., pₙ                                           │   │
│  │                                                                  │   │
│  │  Bentuk bilangan:                                               │   │
│  │  Q = p₁ × p₂ × p₃ × ... × pₙ + 1                               │   │
│  │                                                                  │   │
│  │  Q tidak habis dibagi p₁, p₂, ..., pₙ                          │   │
│  │  (selalu sisa 1)                                                │   │
│  │                                                                  │   │
│  │  Jadi Q prima ATAU memiliki faktor prima yang bukan            │   │
│  │  dalam daftar.                                                  │   │
│  │                                                                  │   │
│  │  KONTRADIKSI: Ada prima yang tidak dalam daftar!               │   │
│  │                                                                  │   │
│  │  Jadi asumsi salah. Ada TAK HINGGA banyak prima. ∎             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Pembuktian dengan Kasus

```
PROOF BY CASES (EXHAUSTIVE PROOF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p → q:                                       │   │
│  │  1. Bagi p menjadi kasus-kasus: p₁ ∨ p₂ ∨ ... ∨ pₙ            │   │
│  │  2. Buktikan q untuk SETIAP kasus                               │   │
│  │                                                                  │   │
│  │  Dasar: (p₁ → q) ∧ (p₂ → q) ∧ ... ≡ (p₁ ∨ p₂ ∨ ...) → q       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: Buktikan "Untuk setiap integer n, n² + n adalah genap"      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BUKTI:                                                          │   │
│  │                                                                  │   │
│  │  Setiap integer n adalah genap ATAU ganjil.                     │   │
│  │                                                                  │   │
│  │  KASUS 1: n genap                                               │   │
│  │  n = 2k untuk suatu integer k                                   │   │
│  │  n² + n = (2k)² + 2k = 4k² + 2k = 2(2k² + k)                   │   │
│  │  Ini genap. ✓                                                   │   │
│  │                                                                  │   │
│  │  KASUS 2: n ganjil                                              │   │
│  │  n = 2k + 1 untuk suatu integer k                               │   │
│  │  n² + n = (2k+1)² + (2k+1)                                      │   │
│  │         = 4k² + 4k + 1 + 2k + 1                                 │   │
│  │         = 4k² + 6k + 2                                          │   │
│  │         = 2(2k² + 3k + 1)                                       │   │
│  │  Ini genap. ✓                                                   │   │
│  │                                                                  │   │
│  │  Karena kedua kasus terbukti, n² + n selalu genap. ∎           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Buktikan "|xy| = |x||y|" untuk semua real x, y              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BUKTI dengan 4 kasus:                                          │   │
│  │                                                                  │   │
│  │  Kasus 1: x ≥ 0 dan y ≥ 0                                      │   │
│  │  |xy| = xy = |x||y| ✓                                          │   │
│  │                                                                  │   │
│  │  Kasus 2: x < 0 dan y < 0                                       │   │
│  │  |xy| = xy = (-|x|)(-|y|) = |x||y| ✓                           │   │
│  │                                                                  │   │
│  │  Kasus 3: x ≥ 0 dan y < 0                                      │   │
│  │  |xy| = |x(-|y|)| = |-x|y|| = |x||y| ✓                         │   │
│  │                                                                  │   │
│  │  Kasus 4: x < 0 dan y ≥ 0 (serupa kasus 3) ✓                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Pembuktian Eksistensi

```
EXISTENCE PROOFS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DUA JENIS:                                                            │
│                                                                         │
│  1. CONSTRUCTIVE (memberikan contoh):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan ∃x P(x):                                     │   │
│  │  TUNJUKKAN nilai konkret c sehingga P(c) benar                  │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "Ada bilangan prima genap"                    │   │
│  │                                                                  │   │
│  │  BUKTI: 2 adalah prima dan genap. ∎                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. NON-CONSTRUCTIVE (tanpa contoh eksplisit):                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Buktikan keberadaan tanpa menunjukkan objeknya                 │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "Ada bilangan real x sehingga x³ = 2"         │   │
│  │                                                                  │   │
│  │  BUKTI:                                                          │   │
│  │  f(x) = x³ - 2 adalah kontinu                                   │   │
│  │  f(1) = -1 < 0                                                  │   │
│  │  f(2) = 6 > 0                                                   │   │
│  │  Berdasarkan Intermediate Value Theorem,                        │   │
│  │  ada c ∈ (1,2) sehingga f(c) = 0, yaitu c³ = 2. ∎              │   │
│  │                                                                  │   │
│  │  (Kita tahu ada, tapi tidak tunjukkan nilainya)                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PEMBUKTIAN KETAKBERADAAN:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan ¬∃x P(x):                                    │   │
│  │  Buktikan ∀x ¬P(x)                                              │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "Tidak ada integer positif terkecil"          │   │
│  │                                                                  │   │
│  │  BUKTI: Misal n adalah integer positif terkecil.               │   │
│  │  Maka n - 1 juga integer dan n - 1 ≥ 0.                        │   │
│  │  Jika n = 1, maka n - 1 = 0, bukan positif.                    │   │
│  │  Jadi n = 1 adalah yang terkecil. ∎                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Teknik Pembuktian Tambahan

```
TEKNIK LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WITHOUT LOSS OF GENERALITY (WLOG):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Digunakan ketika kasus-kasus simetris                          │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "Jika x dan y tidak keduanya positif,        │   │
│  │          maka xy ≤ 0"                                          │   │
│  │                                                                  │   │
│  │  WLOG, asumsikan x ≤ 0 (kasus y ≤ 0 simetris)                  │   │
│  │  Jika y ≤ 0: xy ≥ 0 ... (lanjutkan)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COUNTEREXAMPLE (untuk menyangkal):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk menyangkal ∀x P(x):                                      │   │
│  │  Tunjukkan SATU contoh c dimana P(c) salah                      │   │
│  │                                                                  │   │
│  │  CONTOH: Sangkal "Semua bilangan prima ganjil"                  │   │
│  │                                                                  │   │
│  │  Counterexample: 2 adalah prima tapi genap. ∎                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PEMBUKTIAN BIIMPLIKASI (p ↔ q):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Buktikan DUA arah:                                             │   │
│  │  1. p → q (arah "jika")                                         │   │
│  │  2. q → p (arah "hanya jika")                                   │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "n genap ↔ n² genap"                         │   │
│  │                                                                  │   │
│  │  (→) Jika n genap, maka n² genap [sudah dibuktikan]            │   │
│  │  (←) Jika n² genap, maka n genap [kontrapositif] ∎             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Strategi Pembuktian

```
TIPS MEMILIH METODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PANDUAN PEMILIHAN METODE:                                             │
│                                                                         │
│  ┌──────────────────────────┬──────────────────────────────────────┐   │
│  │      Tipe Pernyataan     │          Metode yang Cocok           │   │
│  ├──────────────────────────┼──────────────────────────────────────┤   │
│  │  p → q (mudah)           │  Direct proof                        │   │
│  │  p → q (sulit)           │  Contrapositive                      │   │
│  │  p (tunggal)             │  Contradiction                       │   │
│  │  ∃x P(x)                 │  Constructive existence              │   │
│  │  ¬∃x P(x)                │  Buktikan ∀x ¬P(x)                  │   │
│  │  p ↔ q                   │  Dua arah terpisah                   │   │
│  │  Kasus diskrit           │  Proof by cases                      │   │
│  └──────────────────────────┴──────────────────────────────────────┘   │
│                                                                         │
│  KESALAHAN UMUM:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✗ Mengasumsikan yang akan dibuktikan (circular reasoning)     │   │
│  │  ✗ Menggunakan contoh untuk membuktikan ∀                      │   │
│  │  ✗ Tidak mencakup semua kasus                                  │   │
│  │  ✗ Loncatan logika tanpa justifikasi                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 9

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE PEMBUKTIAN:                                                    │
│                                                                         │
│  ┌────────────────────┬─────────────────────────────────────────────┐  │
│  │  DIRECT            │  Asumsikan p, tunjukkan q                   │  │
│  │  CONTRAPOSITIVE    │  Asumsikan ¬q, tunjukkan ¬p                 │  │
│  │  CONTRADICTION     │  Asumsikan ¬p, turunkan kontradiksi        │  │
│  │  BY CASES          │  Buktikan untuk semua kasus yang mungkin   │  │
│  │  EXISTENCE         │  Tunjukkan contoh atau argumen keberadaan  │  │
│  └────────────────────┴─────────────────────────────────────────────┘  │
│                                                                         │
│  TIPS:                                                                 │
│  • Pilih metode yang paling alami untuk masalah                        │
│  • Hindari circular reasoning                                          │
│  • Pastikan setiap langkah terjustifikasi                              │
│  • Counterexample cukup untuk menyangkal ∀                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Direct Proof
Buktikan secara langsung:
a) Jika n ganjil, maka 3n + 1 genap
b) Hasil kali dua bilangan genap adalah genap

### Latihan 2: Contrapositive
Buktikan menggunakan kontrapositif:
a) Jika n² genap, maka n genap
b) Jika a + b > 100, maka a > 50 atau b > 50

### Latihan 3: Contradiction
Buktikan dengan kontradiksi: √3 adalah irrasional

### Latihan 4: Counterexample
Berikan counterexample:
a) Semua bilangan prima ganjil
b) Untuk semua real x, x² > x

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Velleman, Daniel J. "How to Prove It."
3. Hammack, Richard. "Book of Proof."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Aplikasi Logika dalam Ilmu Komputer**
- Boolean algebra dalam digital design
- Logika dalam database (SQL)
- Logika dalam AI dan machine learning
- Formal verification
