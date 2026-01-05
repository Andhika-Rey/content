# Operator Logika (AND, OR, NOT, XOR)
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-17
**Level:** Fundamental
**Keywords:** operator logika, konjungsi, disjungsi, negasi, AND, OR, NOT, XOR, connectives

---

## 1. Pendahuluan

```
OPERATOR LOGIKA (LOGICAL CONNECTIVES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPERATOR LOGIKA (connectives) digunakan untuk menggabungkan           │
│  proposisi sederhana menjadi proposisi majemuk.                        │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami definisi dan simbol operator logika                  │   │
│  │ • Menguasai tabel kebenaran setiap operator                     │   │
│  │ • Mengidentifikasi penggunaan dalam bahasa sehari-hari          │   │
│  │ • Menerapkan operator dalam pemrograman                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DAFTAR OPERATOR:                                                      │
│  ┌────────────┬──────────┬─────────────────┬───────────────────────┐   │
│  │  Operator  │  Simbol  │  Nama Indonesia │  Tipe                 │   │
│  ├────────────┼──────────┼─────────────────┼───────────────────────┤   │
│  │    NOT     │  ¬, ~    │  Negasi         │  Unary (1 operand)    │   │
│  │    AND     │    ∧     │  Konjungsi      │  Binary (2 operand)   │   │
│  │    OR      │    ∨     │  Disjungsi      │  Binary (2 operand)   │   │
│  │    XOR     │    ⊕     │  Disjungsi Eksk │  Binary (2 operand)   │   │
│  └────────────┴──────────┴─────────────────┴───────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Negasi (NOT, ¬)

```
OPERATOR NEGASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  NEGASI (¬p) adalah kebalikan nilai kebenaran dari p.           │   │
│  │  Jika p benar, maka ¬p salah. Jika p salah, maka ¬p benar.     │   │
│  │                                                                  │   │
│  │  Simbol: ¬ atau ~ atau '                                        │   │
│  │  Dibaca: "tidak p" atau "bukan p"                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────┬─────┐                                           │   │
│  │         │  p  │ ¬p  │                                           │   │
│  │         ├─────┼─────┤                                           │   │
│  │         │  T  │  F  │                                           │   │
│  │         │  F  │  T  │                                           │   │
│  │         └─────┴─────┘                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p: "Hari ini cerah"                 → bisa T atau F           │   │
│  │  ¬p: "Hari ini TIDAK cerah"          → kebalikan p              │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  p: "5 adalah bilangan prima"        → T                        │   │
│  │  ¬p: "5 BUKAN bilangan prima"        → F                        │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  p: "Jakarta ibu kota Jepang"        → F                        │   │
│  │  ¬p: "Jakarta BUKAN ibu kota Jepang" → T                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DOUBLE NEGATION:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ¬(¬p) ≡ p                                                      │   │
│  │                                                                  │   │
│  │  Negasi dari negasi = proposisi asli                            │   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬───────┐                                          │   │
│  │  │  p  │ ¬p  │ ¬(¬p) │                                          │   │
│  │  ├─────┼─────┼───────┤                                          │   │
│  │  │  T  │  F  │   T   │                                          │   │
│  │  │  F  │  T  │   F   │                                          │   │
│  │  └─────┴─────┴───────┘                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Konjungsi (AND, ∧)

```
OPERATOR KONJUNGSI (AND)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KONJUNGSI (p ∧ q) benar HANYA JIKA kedua proposisi benar.     │   │
│  │  Jika salah satu atau keduanya salah, maka konjungsi salah.    │   │
│  │                                                                  │   │
│  │  Simbol: ∧ atau · atau &                                        │   │
│  │  Dibaca: "p dan q"                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────┬─────┬───────┐                                   │   │
│  │         │  p  │  q  │ p ∧ q │                                   │   │
│  │         ├─────┼─────┼───────┤                                   │   │
│  │         │  T  │  T  │   T   │  ← Hanya ini yang TRUE           │   │
│  │         │  T  │  F  │   F   │                                   │   │
│  │         │  F  │  T  │   F   │                                   │   │
│  │         │  F  │  F  │   F   │                                   │   │
│  │         └─────┴─────┴───────┘                                   │   │
│  │                                                                  │   │
│  │  INGAT: AND = "Kedua-duanya harus benar"                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p: "2 adalah genap"           → T                              │   │
│  │  q: "3 adalah ganjil"          → T                              │   │
│  │  p ∧ q: "2 genap DAN 3 ganjil" → T ∧ T = T                     │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  p: "5 > 3"                    → T                              │   │
│  │  q: "2 > 4"                    → F                              │   │
│  │  p ∧ q: "5 > 3 DAN 2 > 4"      → T ∧ F = F                     │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  BAHASA SEHARI-HARI:                                            │   │
│  │  "Saya makan nasi DAN minum teh"                                │   │
│  │  → Benar jika makan nasi = T DAN minum teh = T                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT-SIFAT KONJUNGSI:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. KOMUTATIF:    p ∧ q ≡ q ∧ p                                 │   │
│  │  2. ASOSIATIF:    (p ∧ q) ∧ r ≡ p ∧ (q ∧ r)                    │   │
│  │  3. IDEMPOTEN:    p ∧ p ≡ p                                     │   │
│  │  4. IDENTITAS:    p ∧ T ≡ p                                     │   │
│  │  5. DOMINASI:     p ∧ F ≡ F                                     │   │
│  │  6. KOMPLEMEN:    p ∧ ¬p ≡ F (kontradiksi)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Disjungsi (OR, ∨)

```
OPERATOR DISJUNGSI (OR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DISJUNGSI (p ∨ q) benar jika SETIDAKNYA SATU proposisi benar. │   │
│  │  Hanya salah jika kedua-duanya salah.                          │   │
│  │                                                                  │   │
│  │  Simbol: ∨                                                      │   │
│  │  Dibaca: "p atau q" (inclusive or)                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────┬─────┬───────┐                                   │   │
│  │         │  p  │  q  │ p ∨ q │                                   │   │
│  │         ├─────┼─────┼───────┤                                   │   │
│  │         │  T  │  T  │   T   │                                   │   │
│  │         │  T  │  F  │   T   │                                   │   │
│  │         │  F  │  T  │   T   │                                   │   │
│  │         │  F  │  F  │   F   │  ← Hanya ini yang FALSE          │   │
│  │         └─────┴─────┴───────┘                                   │   │
│  │                                                                  │   │
│  │  INGAT: OR = "Minimal satu benar"                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INCLUSIVE OR vs EXCLUSIVE OR:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INCLUSIVE OR (∨):                                               │   │
│  │  "Kamu boleh makan kue ATAU es krim"                            │   │
│  │  → Boleh makan keduanya (T ∨ T = T)                             │   │
│  │                                                                  │   │
│  │  EXCLUSIVE OR (⊕):                                               │   │
│  │  "Menu: nasi ATAU mie (pilih satu)"                             │   │
│  │  → Tidak boleh pilih keduanya (T ⊕ T = F)                       │   │
│  │                                                                  │   │
│  │  Dalam logika, OR default = INCLUSIVE                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p: "2 adalah genap"           → T                              │   │
│  │  q: "2 adalah ganjil"          → F                              │   │
│  │  p ∨ q: "2 genap ATAU ganjil"  → T ∨ F = T                     │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  p: "1 < 0"                    → F                              │   │
│  │  q: "2 < 0"                    → F                              │   │
│  │  p ∨ q: "1 < 0 ATAU 2 < 0"     → F ∨ F = F                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT-SIFAT DISJUNGSI:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. KOMUTATIF:    p ∨ q ≡ q ∨ p                                 │   │
│  │  2. ASOSIATIF:    (p ∨ q) ∨ r ≡ p ∨ (q ∨ r)                    │   │
│  │  3. IDEMPOTEN:    p ∨ p ≡ p                                     │   │
│  │  4. IDENTITAS:    p ∨ F ≡ p                                     │   │
│  │  5. DOMINASI:     p ∨ T ≡ T                                     │   │
│  │  6. KOMPLEMEN:    p ∨ ¬p ≡ T (tautologi)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Exclusive OR (XOR, ⊕)

```
OPERATOR EXCLUSIVE OR (XOR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  XOR (p ⊕ q) benar jika TEPAT SATU proposisi benar.            │   │
│  │  Salah jika keduanya benar atau keduanya salah.                │   │
│  │                                                                  │   │
│  │  Simbol: ⊕ atau ⊻                                               │   │
│  │  Dibaca: "p atau q, tetapi tidak keduanya"                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────┬─────┬───────┐                                   │   │
│  │         │  p  │  q  │ p ⊕ q │                                   │   │
│  │         ├─────┼─────┼───────┤                                   │   │
│  │         │  T  │  T  │   F   │  ← Beda dari OR!                 │   │
│  │         │  T  │  F  │   T   │                                   │   │
│  │         │  F  │  T  │   T   │                                   │   │
│  │         │  F  │  F  │   F   │                                   │   │
│  │         └─────┴─────┴───────┘                                   │   │
│  │                                                                  │   │
│  │  INGAT: XOR = "Tepat satu yang benar" = "nilai berbeda"         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN OR vs XOR:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────┬─────┬───────┬───────┐                           │   │
│  │         │  p  │  q  │ p ∨ q │ p ⊕ q │                           │   │
│  │         ├─────┼─────┼───────┼───────┤                           │   │
│  │         │  T  │  T  │   T   │   F   │  ← BEDA di sini          │   │
│  │         │  T  │  F  │   T   │   T   │                           │   │
│  │         │  F  │  T  │   T   │   T   │                           │   │
│  │         │  F  │  F  │   F   │   F   │                           │   │
│  │         └─────┴─────┴───────┴───────┘                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RELASI DENGAN OPERATOR LAIN:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p ⊕ q ≡ (p ∨ q) ∧ ¬(p ∧ q)                                    │   │
│  │                                                                  │   │
│  │  Artinya: "p atau q, tapi bukan keduanya"                       │   │
│  │                                                                  │   │
│  │  Atau:                                                           │   │
│  │  p ⊕ q ≡ (p ∧ ¬q) ∨ (¬p ∧ q)                                   │   │
│  │                                                                  │   │
│  │  Artinya: "p dan bukan q, atau bukan p dan q"                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI XOR:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ENKRIPSI: One-time pad encryption                          │   │
│  │     plaintext ⊕ key = ciphertext                               │   │
│  │     ciphertext ⊕ key = plaintext                               │   │
│  │                                                                  │   │
│  │  2. SWAP tanpa temp:                                            │   │
│  │     a = a ⊕ b                                                   │   │
│  │     b = a ⊕ b                                                   │   │
│  │     a = a ⊕ b                                                   │   │
│  │                                                                  │   │
│  │  3. TOGGLE/FLIP: bit ⊕ 1 = flip bit                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Prioritas Operator (Precedence)

```
PRIORITAS OPERATOR LOGIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  URUTAN PRIORITAS (dari tinggi ke rendah):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┬───────────┬────────────────────────────────────┐  │   │
│  │  │ Prioritas│  Operator │  Keterangan                        │  │   │
│  │  ├──────────┼───────────┼────────────────────────────────────┤  │   │
│  │  │    1     │    ( )    │  Tanda kurung                      │  │   │
│  │  │    2     │    ¬      │  Negasi                            │  │   │
│  │  │    3     │    ∧      │  Konjungsi (AND)                   │  │   │
│  │  │    4     │    ∨      │  Disjungsi (OR)                    │  │   │
│  │  │    5     │    →      │  Implikasi                         │  │   │
│  │  │    6     │    ↔      │  Biimplikasi                       │  │   │
│  │  └──────────┴───────────┴────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PENGGUNAAN:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ¬p ∧ q                                                         │   │
│  │  = (¬p) ∧ q        ← ¬ dikerjakan dulu                         │   │
│  │                                                                  │   │
│  │  p ∨ q ∧ r                                                      │   │
│  │  = p ∨ (q ∧ r)     ← ∧ dikerjakan duluan dari ∨               │   │
│  │                                                                  │   │
│  │  ¬p ∧ q ∨ r                                                     │   │
│  │  = ((¬p) ∧ q) ∨ r  ← ¬ → ∧ → ∨                                 │   │
│  │                                                                  │   │
│  │  p ∨ ¬q ∧ r                                                     │   │
│  │  = p ∨ ((¬q) ∧ r)                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIPS: Gunakan tanda kurung untuk kejelasan!                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Gerbang Logika (Logic Gates)

```
GERBANG LOGIKA DALAM HARDWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Operator logika diimplementasikan sebagai GERBANG LOGIKA              │
│  dalam sirkuit digital.                                                │
│                                                                         │
│  SIMBOL GERBANG:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  NOT Gate:                      AND Gate:                       │   │
│  │    A ───>o─── ¬A                  A ──┐                         │   │
│  │                                       ├─D─── A ∧ B              │   │
│  │                                   B ──┘                         │   │
│  │                                                                  │   │
│  │  OR Gate:                       XOR Gate:                       │   │
│  │    A ──┐                          A ──┐                         │   │
│  │        ├─>─── A ∨ B                   ├─=)─── A ⊕ B             │   │
│  │    B ──┘                          B ──┘                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH RANGKAIAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Half Adder (penjumlah biner 1-bit):                            │   │
│  │                                                                  │   │
│  │    A ──┬──┐                                                     │   │
│  │        │  ├─=)─── Sum (A ⊕ B)                                   │   │
│  │    B ──┼──┘                                                     │   │
│  │        │                                                         │   │
│  │        ├──┐                                                     │   │
│  │        │  ├─D─── Carry (A ∧ B)                                  │   │
│  │        └──┘                                                     │   │
│  │                                                                  │   │
│  │  Sum   = A ⊕ B                                                  │   │
│  │  Carry = A ∧ B                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Implementasi dalam Pemrograman

```
OPERATOR LOGIKA DALAM KODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MAPPING OPERATOR:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┬─────────┬─────────┬─────────┬─────────┐           │   │
│  │  │  Logika  │  Java   │ Python  │    C    │   SQL   │           │   │
│  │  ├──────────┼─────────┼─────────┼─────────┼─────────┤           │   │
│  │  │    ¬     │    !    │   not   │    !    │   NOT   │           │   │
│  │  │    ∧     │   &&    │   and   │   &&    │   AND   │           │   │
│  │  │    ∨     │   ||    │   or    │   ||    │   OR    │           │   │
│  │  │    ⊕     │    ^    │    ^    │    ^    │   XOR   │           │   │
│  │  └──────────┴─────────┴─────────┴─────────┴─────────┘           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH JAVA:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  boolean p = true;                                              │   │
│  │  boolean q = false;                                             │   │
│  │                                                                  │   │
│  │  boolean notP = !p;           // false (¬p)                     │   │
│  │  boolean pAndQ = p && q;      // false (p ∧ q)                  │   │
│  │  boolean pOrQ = p || q;       // true  (p ∨ q)                  │   │
│  │  boolean pXorQ = p ^ q;       // true  (p ⊕ q)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PYTHON:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p = True                                                       │   │
│  │  q = False                                                      │   │
│  │                                                                  │   │
│  │  not_p = not p        # False (¬p)                              │   │
│  │  p_and_q = p and q    # False (p ∧ q)                           │   │
│  │  p_or_q = p or q      # True  (p ∨ q)                           │   │
│  │  p_xor_q = p ^ q      # True  (p ⊕ q)                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH SQL:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SELECT * FROM users                                            │   │
│  │  WHERE (age >= 18 AND is_active = true)                        │   │
│  │     OR is_admin = true;                                         │   │
│  │                                                                  │   │
│  │  -- Sama dengan: (age >= 18 ∧ is_active) ∨ is_admin            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 3

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPERATOR LOGIKA DASAR:                                                │
│                                                                         │
│  ┌────────────┬──────────┬────────────────────────────────────────┐    │
│  │  Operator  │  Simbol  │  Kapan TRUE?                           │    │
│  ├────────────┼──────────┼────────────────────────────────────────┤    │
│  │    NOT     │    ¬     │  p salah                               │    │
│  │    AND     │    ∧     │  Keduanya benar                        │    │
│  │    OR      │    ∨     │  Minimal satu benar                    │    │
│  │    XOR     │    ⊕     │  Tepat satu benar                      │    │
│  └────────────┴──────────┴────────────────────────────────────────┘    │
│                                                                         │
│  PRIORITAS: ( ) → ¬ → ∧ → ∨ → → → ↔                                   │
│                                                                         │
│  SIFAT PENTING:                                                        │
│  • p ∧ ¬p ≡ F (kontradiksi)                                           │
│  • p ∨ ¬p ≡ T (tautologi)                                             │
│  • ¬(¬p) ≡ p (double negation)                                        │
│                                                                         │
│  APLIKASI: Pemrograman, Database SQL, Sirkuit Digital, Kriptografi    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Evaluasi Ekspresi
Evaluasi nilai kebenaran dari ekspresi berikut, dengan p = T, q = F, r = T:

a) ¬p ∨ q
b) p ∧ (q ∨ r)
c) ¬(p ∧ q)
d) (p ⊕ q) ∧ r
e) ¬p ∨ ¬q

### Latihan 2: Tabel Kebenaran
Buat tabel kebenaran untuk:
a) p ∧ ¬q
b) ¬p ∨ ¬q
c) p ⊕ (q ∧ r)

### Latihan 3: Konversi
Nyatakan dalam simbol logika:
a) "Hari ini hujan dan tidak berangin"
b) "Saya membawa laptop atau tablet, tapi tidak keduanya"
c) "Budi tidak datang atau Ali tidak datang"

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Mano, M. Morris. "Digital Design."
3. Susanna S. Epp. "Discrete Mathematics with Applications."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Tabel Kebenaran**
- Konstruksi tabel kebenaran sistematis
- Evaluasi ekspresi kompleks
- Menentukan tautologi, kontradiksi, kontingensi
