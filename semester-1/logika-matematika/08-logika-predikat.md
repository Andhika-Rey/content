# Logika Predikat
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** logika predikat, kuantor, universal, eksistensial, predikat, fungsi proposisional

---

## 1. Pendahuluan

```
LOGIKA PREDIKAT (FIRST-ORDER LOGIC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOGIKA PREDIKAT adalah perluasan logika proposisional yang            │
│  memungkinkan kita menyatakan properti objek dan relasi antar objek.   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami predikat dan fungsi proposisional                    │   │
│  │ • Menguasai kuantor universal (∀) dan eksistensial (∃)         │   │
│  │ • Menerjemahkan kalimat ke logika predikat                      │   │
│  │ • Menerapkan aturan inferensi untuk kuantor                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA PERLU LOGIKA PREDIKAT?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Logika proposisional TIDAK CUKUP untuk menyatakan:             │   │
│  │                                                                  │   │
│  │  • "SEMUA mahasiswa rajin belajar"                              │   │
│  │  • "ADA bilangan prima yang genap"                              │   │
│  │  • "x adalah lebih besar dari y"                                │   │
│  │                                                                  │   │
│  │  Kita butuh cara untuk membicarakan OBJEK dan PROPERTINYA.      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Predikat dan Fungsi Proposisional

```
DEFINISI PREDIKAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PREDIKAT (atau Fungsi Proposisional) adalah pernyataan         │   │
│  │  yang mengandung VARIABEL dan menjadi proposisi jika            │   │
│  │  variabel tersebut diberi NILAI KONKRET.                        │   │
│  │                                                                  │   │
│  │  Notasi: P(x), Q(x, y), R(x, y, z), dll.                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  P(x): "x adalah bilangan prima"                                │   │
│  │                                                                  │   │
│  │  • P(2) = "2 adalah bilangan prima" → TRUE                      │   │
│  │  • P(4) = "4 adalah bilangan prima" → FALSE                     │   │
│  │  • P(7) = "7 adalah bilangan prima" → TRUE                      │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  G(x): "x > 5"                                                  │   │
│  │                                                                  │   │
│  │  • G(3) = "3 > 5" → FALSE                                       │   │
│  │  • G(10) = "10 > 5" → TRUE                                      │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  L(x, y): "x lebih kecil dari y"                                │   │
│  │                                                                  │   │
│  │  • L(2, 5) = "2 < 5" → TRUE                                     │   │
│  │  • L(5, 2) = "5 < 2" → FALSE                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DOMAIN (UNIVERSE OF DISCOURSE):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DOMAIN adalah himpunan semua nilai yang mungkin untuk          │   │
│  │  variabel dalam predikat.                                       │   │
│  │                                                                  │   │
│  │  Contoh:                                                         │   │
│  │  • Domain = ℤ (bilangan bulat)                                  │   │
│  │  • Domain = ℝ (bilangan real)                                   │   │
│  │  • Domain = {mahasiswa di universitas X}                        │   │
│  │  • Domain = {1, 2, 3, 4, 5}                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Kuantor Universal (∀)

```
KUANTOR UNIVERSAL (FOR ALL)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KUANTOR UNIVERSAL (∀) menyatakan bahwa predikat BENAR          │   │
│  │  untuk SEMUA elemen dalam domain.                               │   │
│  │                                                                  │   │
│  │  Notasi: ∀x P(x)                                                │   │
│  │  Dibaca: "Untuk semua x, P(x)"                                  │   │
│  │          "Untuk setiap x, P(x)"                                 │   │
│  │          "Semua x memenuhi P(x)"                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NILAI KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ∀x P(x) BENAR jika P(x) benar untuk SETIAP x dalam domain     │   │
│  │  ∀x P(x) SALAH jika ADA setidaknya satu x dimana P(x) salah    │   │
│  │                                                                  │   │
│  │  Jika domain = {a₁, a₂, ..., aₙ}, maka:                        │   │
│  │  ∀x P(x) ≡ P(a₁) ∧ P(a₂) ∧ ... ∧ P(aₙ)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Domain = {1, 2, 3}                                             │   │
│  │  P(x): "x > 0"                                                  │   │
│  │                                                                  │   │
│  │  ∀x P(x) = P(1) ∧ P(2) ∧ P(3)                                  │   │
│  │         = (1>0) ∧ (2>0) ∧ (3>0)                                │   │
│  │         = T ∧ T ∧ T                                             │   │
│  │         = TRUE ✓                                                │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  Domain = ℤ (bilangan bulat)                                    │   │
│  │  Q(x): "x² ≥ 0"                                                 │   │
│  │                                                                  │   │
│  │  ∀x Q(x) = TRUE (kuadrat selalu non-negatif)                   │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  Domain = ℤ                                                      │   │
│  │  E(x): "x adalah genap"                                         │   │
│  │                                                                  │   │
│  │  ∀x E(x) = FALSE (ada bilangan ganjil, misal 3)                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Kuantor Eksistensial (∃)

```
KUANTOR EKSISTENSIAL (THERE EXISTS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KUANTOR EKSISTENSIAL (∃) menyatakan bahwa predikat BENAR      │   │
│  │  untuk SETIDAKNYA SATU elemen dalam domain.                     │   │
│  │                                                                  │   │
│  │  Notasi: ∃x P(x)                                                │   │
│  │  Dibaca: "Ada x sehingga P(x)"                                  │   │
│  │          "Untuk suatu x, P(x)"                                  │   │
│  │          "Terdapat x yang memenuhi P(x)"                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NILAI KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ∃x P(x) BENAR jika ADA setidaknya satu x dimana P(x) benar    │   │
│  │  ∃x P(x) SALAH jika P(x) salah untuk SEMUA x dalam domain      │   │
│  │                                                                  │   │
│  │  Jika domain = {a₁, a₂, ..., aₙ}, maka:                        │   │
│  │  ∃x P(x) ≡ P(a₁) ∨ P(a₂) ∨ ... ∨ P(aₙ)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Domain = {1, 2, 3, 4}                                          │   │
│  │  E(x): "x adalah genap"                                         │   │
│  │                                                                  │   │
│  │  ∃x E(x) = E(1) ∨ E(2) ∨ E(3) ∨ E(4)                          │   │
│  │         = F ∨ T ∨ F ∨ T                                        │   │
│  │         = TRUE ✓ (karena 2 dan 4 genap)                        │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  Domain = bilangan prima                                        │   │
│  │  E(x): "x adalah genap"                                         │   │
│  │                                                                  │   │
│  │  ∃x E(x) = TRUE (karena 2 adalah prima yang genap)             │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  Domain = ℕ (bilangan asli positif)                             │   │
│  │  N(x): "x < 0"                                                  │   │
│  │                                                                  │   │
│  │  ∃x N(x) = FALSE (tidak ada bilangan asli negatif)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KUANTOR EKSISTENSIAL UNIK (∃!):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ∃!x P(x) - "Ada tepat satu x sehingga P(x)"                   │   │
│  │                                                                  │   │
│  │  ∃!x P(x) ≡ ∃x (P(x) ∧ ∀y (P(y) → y = x))                     │   │
│  │                                                                  │   │
│  │  Contoh: ∃!x (x + 3 = 5) dimana domain = ℤ                     │   │
│  │          Hanya x = 2 yang memenuhi, jadi TRUE                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Negasi Kuantor

```
NEGASI KUANTOR (DE MORGAN UNTUK KUANTOR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN NEGASI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ¬(∀x P(x)) ≡ ∃x ¬P(x)                                         │   │
│  │  ¬(∃x P(x)) ≡ ∀x ¬P(x)                                         │   │
│  │                                                                  │   │
│  │  "Tidak semua" = "Ada yang tidak"                               │   │
│  │  "Tidak ada" = "Semua tidak"                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Tidak semua mahasiswa lulus"                                  │   │
│  │  ¬(∀x Lulus(x)) ≡ ∃x ¬Lulus(x)                                 │   │
│  │  = "Ada mahasiswa yang tidak lulus"                             │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  "Tidak ada bilangan prima genap > 2"                           │   │
│  │  ¬(∃x (Prima(x) ∧ Genap(x) ∧ x > 2))                           │   │
│  │  ≡ ∀x ¬(Prima(x) ∧ Genap(x) ∧ x > 2)                           │   │
│  │  = "Semua bilangan prima genap tidak > 2"                       │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  CONTOH LEBIH KOMPLEKS:                                         │   │
│  │  ¬(∀x ∃y L(x,y))                                                │   │
│  │  ≡ ∃x ¬(∃y L(x,y))                                             │   │
│  │  ≡ ∃x ∀y ¬L(x,y)                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Kuantor Bersarang

```
NESTED QUANTIFIERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  URUTAN KUANTOR PENTING:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ∀x ∀y P(x,y) ≡ ∀y ∀x P(x,y)    (komutatif)                    │   │
│  │  ∃x ∃y P(x,y) ≡ ∃y ∃x P(x,y)    (komutatif)                    │   │
│  │                                                                  │   │
│  │  TETAPI:                                                         │   │
│  │  ∀x ∃y P(x,y) ≢ ∃y ∀x P(x,y)    (TIDAK komutatif!)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PERBEDAAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  L(x, y): "x loves y"                                           │   │
│  │                                                                  │   │
│  │  ∀x ∃y L(x,y): "Setiap orang mencintai seseorang"              │   │
│  │                 (tiap orang punya orang yang dicintai)          │   │
│  │                                                                  │   │
│  │  ∃y ∀x L(x,y): "Ada seseorang yang dicintai semua orang"       │   │
│  │                 (satu orang dicintai oleh semua)                │   │
│  │                                                                  │   │
│  │  Kedua pernyataan ini BERBEDA maknanya!                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POLA UMUM:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────┬───────────────────────────────────┐    │   │
│  │  │      Ekspresi       │           Dibaca                  │    │   │
│  │  ├─────────────────────┼───────────────────────────────────┤    │   │
│  │  │  ∀x ∀y P(x,y)       │  Untuk semua x dan y, P(x,y)     │    │   │
│  │  │  ∀x ∃y P(x,y)       │  Untuk setiap x, ada y yang...   │    │   │
│  │  │  ∃x ∀y P(x,y)       │  Ada x tertentu sehingga semua y │    │   │
│  │  │  ∃x ∃y P(x,y)       │  Ada x dan y sehingga P(x,y)     │    │   │
│  │  └─────────────────────┴───────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Translasi ke Logika Predikat

```
MENERJEMAHKAN KALIMAT KE LOGIKA PREDIKAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH TRANSLASI:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Identifikasi DOMAIN                                         │   │
│  │  2. Definisikan PREDIKAT yang diperlukan                        │   │
│  │  3. Tentukan KUANTOR yang tepat                                 │   │
│  │  4. Tulis dalam notasi simbolik                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Semua manusia adalah fana"                                    │   │
│  │                                                                  │   │
│  │  Domain: Semua makhluk                                          │   │
│  │  M(x): "x adalah manusia"                                       │   │
│  │  F(x): "x adalah fana"                                          │   │
│  │                                                                  │   │
│  │  Translasi: ∀x (M(x) → F(x))                                   │   │
│  │                                                                  │   │
│  │  Dibaca: "Untuk semua x, jika x manusia maka x fana"           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Ada mahasiswa yang lulus dengan cum laude"                   │   │
│  │                                                                  │   │
│  │  Domain: Semua orang                                            │   │
│  │  M(x): "x adalah mahasiswa"                                     │   │
│  │  L(x): "x lulus cum laude"                                      │   │
│  │                                                                  │   │
│  │  Translasi: ∃x (M(x) ∧ L(x))                                   │   │
│  │                                                                  │   │
│  │  Dibaca: "Ada x sehingga x mahasiswa DAN x lulus cum laude"    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Tidak ada singa yang vegetarian"                              │   │
│  │                                                                  │   │
│  │  S(x): "x adalah singa"                                         │   │
│  │  V(x): "x vegetarian"                                           │   │
│  │                                                                  │   │
│  │  Translasi: ¬∃x (S(x) ∧ V(x))                                  │   │
│  │           ≡ ∀x (S(x) → ¬V(x))                                  │   │
│  │                                                                  │   │
│  │  "Semua singa bukan vegetarian"                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POLA PENTING:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Semua A adalah B"  →  ∀x (A(x) → B(x))                       │   │
│  │  "Ada A yang B"      →  ∃x (A(x) ∧ B(x))                       │   │
│  │  "Tidak ada A yang B"→  ¬∃x (A(x) ∧ B(x))                      │   │
│  │                       ≡  ∀x (A(x) → ¬B(x))                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aturan Inferensi Kuantor

```
INFERENCE RULES FOR QUANTIFIERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNIVERSAL INSTANTIATION (UI):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     ∀x P(x)                                                     │   │
│  │     ────────                                                    │   │
│  │     ∴ P(c)      (untuk sembarang c di domain)                  │   │
│  │                                                                  │   │
│  │  Contoh: ∀x (Manusia(x) → Fana(x)), Socrates ∈ domain         │   │
│  │          → Manusia(Socrates) → Fana(Socrates)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNIVERSAL GENERALIZATION (UG):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     P(c)  untuk SEMBARANG c                                     │   │
│  │     ────────                                                    │   │
│  │     ∴ ∀x P(x)                                                   │   │
│  │                                                                  │   │
│  │  Catatan: c harus ARBITRARY (tidak spesifik)                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXISTENTIAL INSTANTIATION (EI):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     ∃x P(x)                                                     │   │
│  │     ────────                                                    │   │
│  │     ∴ P(c)      (untuk konstanta c yang BARU)                  │   │
│  │                                                                  │   │
│  │  Catatan: c harus nama BARU yang belum digunakan               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXISTENTIAL GENERALIZATION (EG):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     P(c)        (untuk konstanta c tertentu)                   │   │
│  │     ────────                                                    │   │
│  │     ∴ ∃x P(x)                                                   │   │
│  │                                                                  │   │
│  │  Contoh: Prima(2) → ∃x Prima(x)                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 8

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PREDIKAT: Fungsi proposisional P(x), Q(x,y), dll.                     │
│                                                                         │
│  KUANTOR:                                                              │
│  ┌────────────────┬───────────────────────────────────────────────┐    │
│  │  ∀x P(x)       │  Untuk SEMUA x, P(x) benar                    │    │
│  │  ∃x P(x)       │  Ada SETIDAKNYA SATU x, P(x) benar            │    │
│  │  ∃!x P(x)      │  Ada TEPAT SATU x, P(x) benar                 │    │
│  └────────────────┴───────────────────────────────────────────────┘    │
│                                                                         │
│  NEGASI KUANTOR (De Morgan):                                           │
│  • ¬(∀x P(x)) ≡ ∃x ¬P(x)                                              │
│  • ¬(∃x P(x)) ≡ ∀x ¬P(x)                                              │
│                                                                         │
│  TRANSLASI:                                                            │
│  • "Semua A adalah B" → ∀x (A(x) → B(x))                              │
│  • "Ada A yang B" → ∃x (A(x) ∧ B(x))                                  │
│                                                                         │
│  ATURAN INFERENSI:                                                     │
│  • UI: ∀x P(x) → P(c)                                                 │
│  • EG: P(c) → ∃x P(x)                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Translasi
Terjemahkan ke logika predikat:
a) "Semua programmer paham logika"
b) "Ada bilangan prima yang genap"
c) "Tidak semua burung bisa terbang"

### Latihan 2: Negasi
Tentukan negasi dari:
a) ∀x (Mahasiswa(x) → Rajin(x))
b) ∃x (Prima(x) ∧ Genap(x))
c) ∀x ∃y Cinta(x, y)

### Latihan 3: Nilai Kebenaran
Tentukan nilai kebenaran (domain = ℤ):
a) ∀x (x² ≥ 0)
b) ∃x (x + x = x)
c) ∀x ∃y (x + y = 0)

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Susanna S. Epp. "Discrete Mathematics with Applications."
3. Enderton, Herbert. "A Mathematical Introduction to Logic."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Metode Pembuktian Matematis**
- Pembuktian langsung
- Pembuktian kontrapositif
- Pembuktian dengan kontradiksi
- Pembuktian dengan kasus
