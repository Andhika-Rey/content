# Tautologi, Kontradiksi, dan Kontingensi
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** tautologi, kontradiksi, kontingensi, hukum logika, De Morgan, equivalence

---

## 1. Pendahuluan

```
KLASIFIKASI PROPOSISI MAJEMUK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proposisi majemuk dapat diklasifikasikan berdasarkan nilai            │
│  kebenaran pada SEMUA kemungkinan input.                               │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami definisi tautologi, kontradiksi, kontingensi         │   │
│  │ • Mengenali tautologi-tautologi penting                         │   │
│  │ • Menguasai hukum-hukum logika                                  │   │
│  │ • Menerapkan simplifikasi ekspresi logika                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KLASIFIKASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────┬─────────────────────────────────────────┐  │   │
│  │  │    Jenis        │    Ciri Khas                            │  │   │
│  │  ├─────────────────┼─────────────────────────────────────────┤  │   │
│  │  │  TAUTOLOGI      │  Selalu TRUE untuk semua input          │  │   │
│  │  │  KONTRADIKSI    │  Selalu FALSE untuk semua input         │  │   │
│  │  │  KONTINGENSI    │  Kadang TRUE, kadang FALSE              │  │   │
│  │  └─────────────────┴─────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Tautologi

```
DEFINISI DAN CONTOH TAUTOLOGI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TAUTOLOGI adalah proposisi majemuk yang SELALU BENAR           │   │
│  │  untuk semua kemungkinan nilai input.                           │   │
│  │                                                                  │   │
│  │  Simbol: ⊤ (verum) atau T                                       │   │
│  │  Notasi: ⊨ φ (φ adalah tautologi)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: p ∨ ¬p (Law of Excluded Middle)                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬──────────┐                                       │   │
│  │  │  p  │ ¬p  │  p ∨ ¬p  │                                       │   │
│  │  ├─────┼─────┼──────────┤                                       │   │
│  │  │  T  │  F  │    T     │  ← Semua TRUE                        │   │
│  │  │  F  │  T  │    T     │  ← TAUTOLOGI ✓                       │   │
│  │  └─────┴─────┴──────────┘                                       │   │
│  │                                                                  │   │
│  │  "Sesuatu itu benar ATAU tidak benar" - selalu benar.           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: p → p (Law of Identity)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬───────┐                                                │   │
│  │  │  p  │ p → p │                                                │   │
│  │  ├─────┼───────┤                                                │   │
│  │  │  T  │   T   │  T → T = T                                    │   │
│  │  │  F  │   T   │  F → F = T                                    │   │
│  │  └─────┴───────┘                                                │   │
│  │                                                                  │   │
│  │  "Jika p, maka p" - tentu saja selalu benar.                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: ((p → q) ∧ p) → q (Modus Ponens)                            │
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
│  │  Semua TRUE → TAUTOLOGI ✓                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Kontradiksi

```
DEFINISI DAN CONTOH KONTRADIKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KONTRADIKSI adalah proposisi majemuk yang SELALU SALAH         │   │
│  │  untuk semua kemungkinan nilai input.                           │   │
│  │                                                                  │   │
│  │  Simbol: ⊥ (falsum) atau F                                      │   │
│  │  Nama lain: Absurdity, Contradiction                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: p ∧ ¬p (Law of Non-Contradiction)                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬──────────┐                                       │   │
│  │  │  p  │ ¬p  │  p ∧ ¬p  │                                       │   │
│  │  ├─────┼─────┼──────────┤                                       │   │
│  │  │  T  │  F  │    F     │  ← Semua FALSE                       │   │
│  │  │  F  │  T  │    F     │  ← KONTRADIKSI ✓                     │   │
│  │  └─────┴─────┴──────────┘                                       │   │
│  │                                                                  │   │
│  │  "Sesuatu itu benar DAN tidak benar" - tidak mungkin.           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: (p → q) ∧ p ∧ ¬q                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬─────┬────┬─────────────────┐                         │   │
│  │  │ p │ q │ p→q │ ¬q │ (p→q) ∧ p ∧ ¬q  │                         │   │
│  │  ├───┼───┼─────┼────┼─────────────────┤                         │   │
│  │  │ T │ T │  T  │ F  │       F         │                         │   │
│  │  │ T │ F │  F  │ T  │       F         │                         │   │
│  │  │ F │ T │  T  │ F  │       F         │                         │   │
│  │  │ F │ F │  T  │ T  │       F         │                         │   │
│  │  └───┴───┴─────┴────┴─────────────────┘                         │   │
│  │                                                                  │   │
│  │  Semua FALSE → KONTRADIKSI ✓                                    │   │
│  │  (Tidak mungkin: p→q benar, p benar, tapi q salah)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN TAUTOLOGI & KONTRADIKSI:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Negasi dari tautologi adalah kontradiksi                     │   │
│  │    ¬(p ∨ ¬p) ≡ p ∧ ¬p (kontradiksi)                            │   │
│  │                                                                  │   │
│  │  • Negasi dari kontradiksi adalah tautologi                     │   │
│  │    ¬(p ∧ ¬p) ≡ p ∨ ¬p (tautologi)                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Kontingensi

```
DEFINISI DAN CONTOH KONTINGENSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KONTINGENSI adalah proposisi majemuk yang BISA BENAR atau      │   │
│  │  BISA SALAH tergantung nilai input.                             │   │
│  │                                                                  │   │
│  │  Tabel kebenaran memiliki campuran T dan F.                     │   │
│  │  Nama lain: Contingent proposition, Satisfiable but not valid   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1: p ∧ q                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬───────┐                                          │   │
│  │  │  p  │  q  │ p ∧ q │                                          │   │
│  │  ├─────┼─────┼───────┤                                          │   │
│  │  │  T  │  T  │   T   │  ← Ada TRUE                             │   │
│  │  │  T  │  F  │   F   │                                          │   │
│  │  │  F  │  T  │   F   │  ← Ada FALSE                            │   │
│  │  │  F  │  F  │   F   │  ← KONTINGENSI ✓                        │   │
│  │  └─────┴─────┴───────┘                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: p → q                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬───────┐                                          │   │
│  │  │  p  │  q  │ p → q │                                          │   │
│  │  ├─────┼─────┼───────┤                                          │   │
│  │  │  T  │  T  │   T   │                                          │   │
│  │  │  T  │  F  │   F   │  ← Ada FALSE                            │   │
│  │  │  F  │  T  │   T   │  ← Ada TRUE                             │   │
│  │  │  F  │  F  │   T   │  ← KONTINGENSI ✓                        │   │
│  │  └─────┴─────┴───────┘                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RINGKASAN PERBANDINGAN:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────┬───────────────────────────────────────┐    │   │
│  │  │     Jenis       │  Kolom Output Tabel Kebenaran         │    │   │
│  │  ├─────────────────┼───────────────────────────────────────┤    │   │
│  │  │   TAUTOLOGI     │  Semua T                               │    │   │
│  │  │   KONTRADIKSI   │  Semua F                               │    │   │
│  │  │   KONTINGENSI   │  Campuran T dan F                      │    │   │
│  │  └─────────────────┴───────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Hukum-Hukum Logika

```
LAWS OF LOGIC (TAUTOLOGI PENTING)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HUKUM IDENTITAS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p ∧ T ≡ p                                                      │   │
│  │  p ∨ F ≡ p                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM DOMINASI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p ∨ T ≡ T                                                      │   │
│  │  p ∧ F ≡ F                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM IDEMPOTEN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p ∨ p ≡ p                                                      │   │
│  │  p ∧ p ≡ p                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM NEGASI GANDA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ¬(¬p) ≡ p                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM KOMPLEMEN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p ∨ ¬p ≡ T                (Law of Excluded Middle)             │   │
│  │  p ∧ ¬p ≡ F                (Law of Non-Contradiction)           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM KOMUTATIF:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p ∨ q ≡ q ∨ p                                                  │   │
│  │  p ∧ q ≡ q ∧ p                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM ASOSIATIF:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  (p ∨ q) ∨ r ≡ p ∨ (q ∨ r)                                     │   │
│  │  (p ∧ q) ∧ r ≡ p ∧ (q ∧ r)                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM DISTRIBUTIF:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p ∨ (q ∧ r) ≡ (p ∨ q) ∧ (p ∨ r)                               │   │
│  │  p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r)                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUKUM ABSORPSI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p ∨ (p ∧ q) ≡ p                                                │   │
│  │  p ∧ (p ∨ q) ≡ p                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Hukum De Morgan

```
HUKUM DE MORGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HUKUM DE MORGAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ¬(p ∧ q) ≡ ¬p ∨ ¬q                                             │   │
│  │  ¬(p ∨ q) ≡ ¬p ∧ ¬q                                             │   │
│  │                                                                  │   │
│  │  INGAT: Negasi membalik operator DAN menukar ∧ dengan ∨        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERIFIKASI HUKUM 1: ¬(p ∧ q) ≡ ¬p ∨ ¬q                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬─────┬────────┬────┬────┬─────────┐                   │   │
│  │  │ p │ q │ p∧q │ ¬(p∧q) │ ¬p │ ¬q │ ¬p ∨ ¬q│                   │   │
│  │  ├───┼───┼─────┼────────┼────┼────┼─────────┤                   │   │
│  │  │ T │ T │  T  │   F    │ F  │ F  │    F    │ ← Sama           │   │
│  │  │ T │ F │  F  │   T    │ F  │ T  │    T    │ ← Sama           │   │
│  │  │ F │ T │  F  │   T    │ T  │ F  │    T    │ ← Sama           │   │
│  │  │ F │ F │  F  │   T    │ T  │ T  │    T    │ ← Sama           │   │
│  │  └───┴───┴─────┴────────┴────┴────┴─────────┘                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI DALAM PEMROGRAMAN:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Original:                                                    │   │
│  │  if (!(a && b)) { ... }                                         │   │
│  │                                                                  │   │
│  │  // Dengan De Morgan:                                            │   │
│  │  if (!a || !b) { ... }    // Lebih mudah dibaca                 │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  // Original:                                                    │   │
│  │  if (!(x > 0 || y > 0)) { ... }                                 │   │
│  │                                                                  │   │
│  │  // Dengan De Morgan:                                            │   │
│  │  if (x <= 0 && y <= 0) { ... }                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Simplifikasi Ekspresi

```
TEKNIK SIMPLIFIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Sederhanakan (p ∧ q) ∨ (p ∧ ¬q)                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  (p ∧ q) ∨ (p ∧ ¬q)                                             │   │
│  │  = p ∧ (q ∨ ¬q)         [Distributif]                           │   │
│  │  = p ∧ T                [Komplemen: q ∨ ¬q ≡ T]                 │   │
│  │  = p                    [Identitas: p ∧ T ≡ p]                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Sederhanakan ¬(p → q)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ¬(p → q)                                                       │   │
│  │  = ¬(¬p ∨ q)            [Definisi implikasi: p→q ≡ ¬p∨q]        │   │
│  │  = ¬(¬p) ∧ ¬q           [De Morgan]                              │   │
│  │  = p ∧ ¬q               [Negasi ganda]                           │   │
│  │                                                                  │   │
│  │  Artinya: "p benar tapi q salah"                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Sederhanakan p ∨ (¬p ∧ q)                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p ∨ (¬p ∧ q)                                                   │   │
│  │  = (p ∨ ¬p) ∧ (p ∨ q)   [Distributif]                           │   │
│  │  = T ∧ (p ∨ q)          [Komplemen]                              │   │
│  │  = p ∨ q                [Identitas]                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 4: Sederhanakan (p → q) ∧ (p → r)                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  (p → q) ∧ (p → r)                                              │   │
│  │  = (¬p ∨ q) ∧ (¬p ∨ r)  [Definisi implikasi]                    │   │
│  │  = ¬p ∨ (q ∧ r)         [Distributif terbalik]                  │   │
│  │  = p → (q ∧ r)          [Definisi implikasi]                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aplikasi dalam Pembuktian

```
PROOF BY CONTRADICTION (REDUCTIO AD ABSURDUM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p:                                           │   │
│  │  1. Asumsikan ¬p                                                │   │
│  │  2. Turunkan kontradiksi (q ∧ ¬q)                               │   │
│  │  3. Karena kontradiksi mustahil, maka ¬p salah                  │   │
│  │  4. Jadi p benar                                                │   │
│  │                                                                  │   │
│  │  Dasar: (¬p → F) → p adalah tautologi                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Buktikan √2 adalah irrasional                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Asumsikan √2 rasional (yakni √2 = a/b, a,b integer, b≠0,      │   │
│  │  a/b dalam bentuk tersederhana)                                 │   │
│  │                                                                  │   │
│  │  Langkah:                                                        │   │
│  │  1. √2 = a/b → 2 = a²/b² → a² = 2b²                            │   │
│  │  2. Jadi a² genap → a genap → a = 2k                           │   │
│  │  3. (2k)² = 2b² → 4k² = 2b² → b² = 2k²                         │   │
│  │  4. Jadi b² genap → b genap                                     │   │
│  │  5. KONTRADIKSI: a dan b keduanya genap, tapi a/b              │   │
│  │     seharusnya tersederhana!                                    │   │
│  │                                                                  │   │
│  │  Kesimpulan: Asumsi salah, jadi √2 irrasional ∎                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 6

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KLASIFIKASI PROPOSISI:                                                │
│  ┌────────────────┬───────────────────────────────────────────────┐    │
│  │   TAUTOLOGI    │  Selalu TRUE, contoh: p ∨ ¬p                  │    │
│  │  KONTRADIKSI   │  Selalu FALSE, contoh: p ∧ ¬p                 │    │
│  │  KONTINGENSI   │  Campuran T/F, contoh: p ∧ q                  │    │
│  └────────────────┴───────────────────────────────────────────────┘    │
│                                                                         │
│  HUKUM-HUKUM PENTING:                                                  │
│  • Identitas: p ∧ T ≡ p, p ∨ F ≡ p                                     │
│  • Dominasi: p ∨ T ≡ T, p ∧ F ≡ F                                      │
│  • Komplemen: p ∨ ¬p ≡ T, p ∧ ¬p ≡ F                                   │
│  • De Morgan: ¬(p∧q) ≡ ¬p∨¬q, ¬(p∨q) ≡ ¬p∧¬q                          │
│  • Distributif: p∧(q∨r) ≡ (p∧q)∨(p∧r)                                  │
│                                                                         │
│  APLIKASI:                                                             │
│  • Simplifikasi ekspresi logika                                        │
│  • Optimasi kondisi pemrograman                                        │
│  • Pembuktian dengan kontradiksi                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Identifikasi
Tentukan apakah ekspresi berikut tautologi, kontradiksi, atau kontingensi:
a) (p → q) ∨ (q → p)
b) (p ∧ q) ∧ (¬p ∨ ¬q)
c) p → (q → p)

### Latihan 2: Simplifikasi
Sederhanakan menggunakan hukum logika:
a) (p ∨ q) ∧ (p ∨ ¬q)
b) ¬(¬p ∧ q)
c) (p → q) ∨ (p → ¬q)

### Latihan 3: Pembuktian
Buktikan dengan kontradiksi: "Jika n² ganjil, maka n ganjil"

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Susanna S. Epp. "Discrete Mathematics with Applications."
3. Grimaldi, Ralph P. "Discrete and Combinatorial Mathematics."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Aturan Inferensi**
- Modus Ponens dan Modus Tollens
- Silogisme
- Resolusi
- Pembuktian formal
