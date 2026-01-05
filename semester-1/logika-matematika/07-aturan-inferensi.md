# Aturan Inferensi
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** aturan inferensi, modus ponens, modus tollens, silogisme, resolusi, pembuktian formal

---

## 1. Pendahuluan

```
ATURAN INFERENSI (RULES OF INFERENCE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN INFERENSI adalah pola penalaran valid yang memungkinkan        │
│  kita menarik KESIMPULAN dari premis-premis yang diketahui.            │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami aturan inferensi dasar                               │   │
│  │ • Menerapkan Modus Ponens dan Modus Tollens                     │   │
│  │ • Menguasai silogisme hipotetis dan disjungtif                  │   │
│  │ • Membangun pembuktian formal                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR ATURAN INFERENSI:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     Premis 1                                                     │   │
│  │     Premis 2                                                     │   │
│  │     ...                                                          │   │
│  │     ─────────────   (garis inferensi)                           │   │
│  │     ∴ Kesimpulan    (∴ = "therefore" = "maka")                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Modus Ponens

```
MODUS PONENS (AFFIRMING THE ANTECEDENT)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     p → q       (Jika p, maka q)                                │   │
│  │     p           (p benar)                                       │   │
│  │     ────────                                                    │   │
│  │     ∴ q         (Maka q benar)                                  │   │
│  │                                                                  │   │
│  │     RUMUS: ((p → q) ∧ p) → q                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERIFIKASI (Tautologi):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬─────┬───────────┬─────────────────────┐              │   │
│  │  │ p │ q │ p→q │ (p→q) ∧ p │ ((p→q) ∧ p) → q    │              │   │
│  │  ├───┼───┼─────┼───────────┼─────────────────────┤              │   │
│  │  │ T │ T │  T  │     T     │         T           │              │   │
│  │  │ T │ F │  F  │     F     │         T           │              │   │
│  │  │ F │ T │  T  │     F     │         T           │              │   │
│  │  │ F │ F │  T  │     F     │         T           │              │   │
│  │  └───┴───┴─────┴───────────┴─────────────────────┘              │   │
│  │                                                                  │   │
│  │  Semua T → TAUTOLOGI → VALID ✓                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jika hujan, maka jalan basah"     (p → q)                     │   │
│  │  "Hari ini hujan"                   (p)                         │   │
│  │  ────────────────────────────────                               │   │
│  │  "Maka jalan basah"                 (∴ q) ✓                     │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  "Jika x > 5, maka x > 3"           (p → q)                     │   │
│  │  "x = 7, jadi x > 5"                (p)                         │   │
│  │  ────────────────────────────────                               │   │
│  │  "Maka x > 3"                       (∴ q) ✓                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Modus Tollens

```
MODUS TOLLENS (DENYING THE CONSEQUENT)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     p → q       (Jika p, maka q)                                │   │
│  │     ¬q          (q tidak benar)                                 │   │
│  │     ────────                                                    │   │
│  │     ∴ ¬p        (Maka p tidak benar)                            │   │
│  │                                                                  │   │
│  │     RUMUS: ((p → q) ∧ ¬q) → ¬p                                  │   │
│  │                                                                  │   │
│  │     Basis: Contrapositive (p → q ≡ ¬q → ¬p)                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERIFIKASI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬─────┬────┬────────────┬──────────────────────┐       │   │
│  │  │ p │ q │ p→q │ ¬q │(p→q) ∧ ¬q │ ((p→q)∧¬q) → ¬p     │       │   │
│  │  ├───┼───┼─────┼────┼────────────┼──────────────────────┤       │   │
│  │  │ T │ T │  T  │ F  │     F      │         T            │       │   │
│  │  │ T │ F │  F  │ T  │     F      │         T            │       │   │
│  │  │ F │ T │  T  │ F  │     F      │         T            │       │   │
│  │  │ F │ F │  T  │ T  │     T      │         T            │       │   │
│  │  └───┴───┴─────┴────┴────────────┴──────────────────────┘       │   │
│  │                                                                  │   │
│  │  Semua T → TAUTOLOGI → VALID ✓                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jika hujan, maka jalan basah"     (p → q)                     │   │
│  │  "Jalan tidak basah"                (¬q)                        │   │
│  │  ────────────────────────────────                               │   │
│  │  "Maka tidak hujan"                 (∴ ¬p) ✓                    │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  "Jika lulus, maka IPK ≥ 2.0"       (p → q)                     │   │
│  │  "IPK < 2.0"                        (¬q)                        │   │
│  │  ────────────────────────────────                               │   │
│  │  "Maka tidak lulus"                 (∴ ¬p) ✓                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Fallacy (Kesalahan Penalaran)

```
KESALAHAN PENALARAN YANG MIRIP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FALLACY OF AFFIRMING THE CONSEQUENT:                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     p → q                                                        │   │
│  │     q           ← SALAH! Mengafirmasi konsekuen                 │   │
│  │     ────────                                                    │   │
│  │     ∴ p         ← TIDAK VALID!                                  │   │
│  │                                                                  │   │
│  │  CONTOH SALAH:                                                   │   │
│  │  "Jika hujan, maka jalan basah"                                 │   │
│  │  "Jalan basah"                                                  │   │
│  │  ────────────                                                   │   │
│  │  "Maka hujan" ← SALAH! (bisa disiram air)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FALLACY OF DENYING THE ANTECEDENT:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     p → q                                                        │   │
│  │     ¬p          ← SALAH! Menegasikan anteseden                  │   │
│  │     ────────                                                    │   │
│  │     ∴ ¬q        ← TIDAK VALID!                                  │   │
│  │                                                                  │   │
│  │  CONTOH SALAH:                                                   │   │
│  │  "Jika hujan, maka jalan basah"                                 │   │
│  │  "Tidak hujan"                                                  │   │
│  │  ────────────                                                   │   │
│  │  "Maka jalan tidak basah" ← SALAH! (bisa disiram)               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RINGKASAN:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────┬────────────────────────┐   │   │
│  │  │          Aturan                 │        Status          │   │   │
│  │  ├─────────────────────────────────┼────────────────────────┤   │   │
│  │  │  p→q, p ├── q  (Modus Ponens)   │        VALID ✓        │   │   │
│  │  │  p→q, ¬q ├── ¬p (Modus Tollens) │        VALID ✓        │   │   │
│  │  │  p→q, q ├── p                   │        INVALID ✗      │   │   │
│  │  │  p→q, ¬p ├── ¬q                 │        INVALID ✗      │   │   │
│  │  └─────────────────────────────────┴────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Silogisme Hipotetis

```
SILOGISME HIPOTETIS (HYPOTHETICAL SYLLOGISM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     p → q       (Jika p, maka q)                                │   │
│  │     q → r       (Jika q, maka r)                                │   │
│  │     ────────                                                    │   │
│  │     ∴ p → r     (Maka jika p, maka r)                           │   │
│  │                                                                  │   │
│  │     RUMUS: ((p → q) ∧ (q → r)) → (p → r)                        │   │
│  │                                                                  │   │
│  │     Disebut juga: Transitivitas Implikasi                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jika rajin belajar, maka nilai bagus"       (p → q)           │   │
│  │  "Jika nilai bagus, maka lulus dengan baik"   (q → r)           │   │
│  │  ──────────────────────────────────────────                     │   │
│  │  "Jika rajin belajar, maka lulus dengan baik" (∴ p → r) ✓       │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  "Jika A subset B, maka elemen A ada di B"    (p → q)           │   │
│  │  "Jika elemen A ada di B, maka #A ≤ #B"       (q → r)           │   │
│  │  ──────────────────────────────────────────                     │   │
│  │  "Jika A subset B, maka #A ≤ #B"              (∴ p → r) ✓       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANTAI (CHAIN):                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p → q                                                          │   │
│  │  q → r                                                          │   │
│  │  r → s                                                          │   │
│  │  ────────                                                       │   │
│  │  ∴ p → s                                                        │   │
│  │                                                                  │   │
│  │  Dapat diterapkan berulang kali!                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Silogisme Disjungtif

```
SILOGISME DISJUNGTIF (DISJUNCTIVE SYLLOGISM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     p ∨ q       (p atau q)                                      │   │
│  │     ¬p          (p tidak benar)                                 │   │
│  │     ────────                                                    │   │
│  │     ∴ q         (Maka q benar)                                  │   │
│  │                                                                  │   │
│  │     RUMUS: ((p ∨ q) ∧ ¬p) → q                                   │   │
│  │                                                                  │   │
│  │     Juga valid:                                                  │   │
│  │     p ∨ q, ¬q ├── p                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Hari ini Senin atau Selasa"    (p ∨ q)                        │   │
│  │  "Hari ini bukan Senin"          (¬p)                           │   │
│  │  ──────────────────────────                                     │   │
│  │  "Maka hari ini Selasa"          (∴ q) ✓                        │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  "x = 1 atau x = 2"              (p ∨ q)                        │   │
│  │  "x ≠ 1"                         (¬p)                           │   │
│  │  ──────────────────────────                                     │   │
│  │  "Maka x = 2"                    (∴ q) ✓                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Aturan Inferensi Lainnya

```
ATURAN INFERENSI TAMBAHAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ADDITION (Penambahan):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     p                                                            │   │
│  │     ────────                                                    │   │
│  │     ∴ p ∨ q     (untuk sembarang q)                             │   │
│  │                                                                  │   │
│  │  Contoh: "Hujan" → "Hujan atau salju"                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIMPLIFICATION (Penyederhanaan):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     p ∧ q                                                        │   │
│  │     ────────                                                    │   │
│  │     ∴ p         (atau ∴ q)                                      │   │
│  │                                                                  │   │
│  │  Contoh: "Hujan dan dingin" → "Hujan"                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONJUNCTION (Konjungsi):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     p                                                            │   │
│  │     q                                                            │   │
│  │     ────────                                                    │   │
│  │     ∴ p ∧ q                                                     │   │
│  │                                                                  │   │
│  │  Contoh: "Hujan", "Dingin" → "Hujan dan dingin"                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RESOLUTION (Resolusi):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     p ∨ q                                                        │   │
│  │     ¬p ∨ r                                                      │   │
│  │     ────────                                                    │   │
│  │     ∴ q ∨ r                                                     │   │
│  │                                                                  │   │
│  │  Sangat penting dalam AI dan automated theorem proving!         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONSTRUCTIVE DILEMMA:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     (p → q) ∧ (r → s)                                           │   │
│  │     p ∨ r                                                       │   │
│  │     ────────                                                    │   │
│  │     ∴ q ∨ s                                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Tabel Ringkasan

```
RINGKASAN ATURAN INFERENSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────────────┬─────────────────────────────────────────┐    │
│  │       Nama           │           Pola                          │    │
│  ├──────────────────────┼─────────────────────────────────────────┤    │
│  │  Modus Ponens        │  p→q, p ├── q                           │    │
│  │  Modus Tollens       │  p→q, ¬q ├── ¬p                         │    │
│  │  Silogisme Hipotetis │  p→q, q→r ├── p→r                       │    │
│  │  Silogisme Disjungtif│  p∨q, ¬p ├── q                          │    │
│  │  Addition            │  p ├── p∨q                               │    │
│  │  Simplification      │  p∧q ├── p                               │    │
│  │  Conjunction         │  p, q ├── p∧q                            │    │
│  │  Resolution          │  p∨q, ¬p∨r ├── q∨r                      │    │
│  │  Constructive Dilemma│  (p→q)∧(r→s), p∨r ├── q∨s              │    │
│  └──────────────────────┴─────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Pembuktian Formal

```
CONTOH PEMBUKTIAN FORMAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Buktikan r dari premis-premis berikut:                       │
│  1. p → (q → r)                                                        │
│  2. p                                                                   │
│  3. q                                                                   │
│                                                                         │
│  BUKTI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬──────────────────────┬───────────────────────────────┐ │   │
│  │  │ No. │      Pernyataan      │          Alasan               │ │   │
│  │  ├─────┼──────────────────────┼───────────────────────────────┤ │   │
│  │  │  1  │  p → (q → r)         │  Premis                       │ │   │
│  │  │  2  │  p                   │  Premis                       │ │   │
│  │  │  3  │  q                   │  Premis                       │ │   │
│  │  │  4  │  q → r               │  Modus Ponens (1, 2)          │ │   │
│  │  │  5  │  r                   │  Modus Ponens (4, 3) ∎        │ │   │
│  │  └─────┴──────────────────────┴───────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MASALAH 2: Buktikan ¬q dari:                                          │
│  1. p → q                                                               │
│  2. ¬p → r                                                             │
│  3. ¬r                                                                  │
│                                                                         │
│  BUKTI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬──────────────────────┬───────────────────────────────┐ │   │
│  │  │ No. │      Pernyataan      │          Alasan               │ │   │
│  │  ├─────┼──────────────────────┼───────────────────────────────┤ │   │
│  │  │  1  │  p → q               │  Premis                       │ │   │
│  │  │  2  │  ¬p → r              │  Premis                       │ │   │
│  │  │  3  │  ¬r                  │  Premis                       │ │   │
│  │  │  4  │  ¬(¬p)  ≡ p          │  Modus Tollens (2, 3)         │ │   │
│  │  │  5  │  q                   │  Modus Ponens (1, 4) ∎        │ │   │
│  │  └─────┴──────────────────────┴───────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  Catatan: Hasil sebenarnya q, bukan ¬q.                         │   │
│  │  (Kesimpulan tergantung premis yang diberikan)                  │   │
│  │                                                                  │   │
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
│  ATURAN INFERENSI UTAMA:                                               │
│                                                                         │
│  • MODUS PONENS: p→q, p ├── q                                          │
│    "Jika A maka B, A → B"                                              │
│                                                                         │
│  • MODUS TOLLENS: p→q, ¬q ├── ¬p                                       │
│    "Jika A maka B, bukan B → bukan A"                                  │
│                                                                         │
│  • SILOGISME HIPOTETIS: p→q, q→r ├── p→r                               │
│    Transitivitas implikasi                                             │
│                                                                         │
│  • SILOGISME DISJUNGTIF: p∨q, ¬p ├── q                                 │
│    Eliminasi pilihan                                                   │
│                                                                         │
│  FALLACY (KESALAHAN):                                                  │
│  • Affirming the consequent: p→q, q ├── p (SALAH!)                     │
│  • Denying the antecedent: p→q, ¬p ├── ¬q (SALAH!)                     │
│                                                                         │
│  PEMBUKTIAN FORMAL: Gunakan aturan inferensi secara sistematis        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Identifikasi Aturan
Tentukan aturan inferensi yang digunakan:
a) Dari "Jika A maka B" dan "A", simpulkan "B"
b) Dari "A atau B" dan "bukan A", simpulkan "B"
c) Dari "Jika A maka B" dan "Jika B maka C", simpulkan "Jika A maka C"

### Latihan 2: Pembuktian Formal
Buktikan s dari premis:
1. p → r
2. q → s  
3. p ∨ q

### Latihan 3: Identifikasi Fallacy
Jelaskan mengapa penalaran berikut salah:
"Jika programmer, maka paham logika. Dia paham logika. Jadi dia programmer."

---

## 12. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Susanna S. Epp. "Discrete Mathematics with Applications."
3. Hurley, Patrick J. "A Concise Introduction to Logic."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Logika Predikat**
- Kuantor universal (∀) dan eksistensial (∃)
- Predikat dan fungsi proposisional
- Aturan inferensi untuk kuantor
