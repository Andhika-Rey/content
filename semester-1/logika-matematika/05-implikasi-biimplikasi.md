# Implikasi dan Biimplikasi
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** implikasi, kondisional, biimplikasi, bikondisional, converse, inverse, contrapositive

---

## 1. Pendahuluan

```
IMPLIKASI DAN BIIMPLIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IMPLIKASI (→) dan BIIMPLIKASI (↔) adalah operator logika yang         │
│  menyatakan hubungan KONDISIONAL antara proposisi.                     │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami definisi implikasi (p → q)                           │   │
│  │ • Menguasai converse, inverse, dan contrapositive               │   │
│  │ • Memahami biimplikasi (p ↔ q)                                  │   │
│  │ • Mengaplikasikan kondisi perlu dan cukup                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA INI PENTING?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Dasar pembuktian matematika                                   │   │
│  │ • Logika dalam if-then programming                              │   │
│  │ • Merumuskan aturan dan definisi                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Implikasi (Kondisional)

```
DEFINISI IMPLIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  IMPLIKASI (p → q) adalah proposisi majemuk yang menyatakan:   │   │
│  │  "JIKA p, MAKA q"                                               │   │
│  │                                                                  │   │
│  │  • p disebut ANTESEDEN (hipotesis/premis)                       │   │
│  │  • q disebut KONSEKUEN (kesimpulan)                             │   │
│  │                                                                  │   │
│  │  Simbol: → atau ⇒ atau ⊃                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────┬─────┬───────┐                                   │   │
│  │         │  p  │  q  │ p → q │                                   │   │
│  │         ├─────┼─────┼───────┤                                   │   │
│  │         │  T  │  T  │   T   │  Janji ditepati                  │   │
│  │         │  T  │  F  │   F   │  ← SATU-SATUNYA FALSE           │   │
│  │         │  F  │  T  │   T   │  Janji masih valid               │   │
│  │         │  F  │  F  │   T   │  Janji tidak dilanggar           │   │
│  │         └─────┴─────┴───────┘                                   │   │
│  │                                                                  │   │
│  │  ATURAN: p → q SALAH hanya jika p BENAR tapi q SALAH            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI "JANJI":                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "JIKA hujan, MAKA saya bawa payung"                            │   │
│  │                                                                  │   │
│  │  • Hujan + Bawa payung = janji ditepati (T)                     │   │
│  │  • Hujan + Tidak bawa = janji dilanggar (F) ← SALAH            │   │
│  │  • Tidak hujan + Bawa = janji tidak dilanggar (T)               │   │
│  │  • Tidak hujan + Tidak bawa = janji tidak dilanggar (T)         │   │
│  │                                                                  │   │
│  │  Janji hanya dilanggar jika kondisi terpenuhi tapi              │   │
│  │  akibat tidak dilakukan.                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Cara Membaca Implikasi

```
VARIASI CARA MEMBACA p → q

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEMUA EKSPRESI BERIKUT SETARA DENGAN p → q:                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. "Jika p, maka q"                                            │   │
│  │  2. "p mengimplikasikan q"                                      │   │
│  │  3. "p hanya jika q"                                            │   │
│  │  4. "p cukup untuk q"                                           │   │
│  │  5. "q diperlukan untuk p"                                      │   │
│  │  6. "q jika p"                                                  │   │
│  │  7. "q apabila p"                                               │   │
│  │  8. "q setiap kali p"                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p: "Nilai ≥ 60"                                                │   │
│  │  q: "Lulus ujian"                                               │   │
│  │                                                                  │   │
│  │  p → q dapat dibaca:                                            │   │
│  │  • "Jika nilai ≥ 60, maka lulus ujian"                         │   │
│  │  • "Nilai ≥ 60 cukup untuk lulus"                              │   │
│  │  • "Lulus hanya jika nilai ≥ 60"                               │   │
│  │  • "Nilai ≥ 60 mengimplikasikan lulus"                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KESETARAAN IMPLIKASI:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p → q ≡ ¬p ∨ q                                                 │   │
│  │                                                                  │   │
│  │  Verifikasi:                                                     │   │
│  │  ┌───┬───┬─────┬────┬───────┐                                   │   │
│  │  │ p │ q │ p→q │ ¬p │ ¬p∨q  │                                   │   │
│  │  ├───┼───┼─────┼────┼───────┤                                   │   │
│  │  │ T │ T │  T  │ F  │   T   │ ← Sama                           │   │
│  │  │ T │ F │  F  │ F  │   F   │ ← Sama                           │   │
│  │  │ F │ T │  T  │ T  │   T   │ ← Sama                           │   │
│  │  │ F │ F │  T  │ T  │   T   │ ← Sama                           │   │
│  │  └───┴───┴─────┴────┴───────┘                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Converse, Inverse, Contrapositive

```
VARIASI IMPLIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DARI IMPLIKASI p → q, DAPAT DIBENTUK:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────┬─────────────┬─────────────────────────┐    │   │
│  │  │     Nama        │   Simbol    │       Arti              │    │   │
│  │  ├─────────────────┼─────────────┼─────────────────────────┤    │   │
│  │  │ Original        │   p → q     │ Jika p, maka q          │    │   │
│  │  │ Converse        │   q → p     │ Jika q, maka p          │    │   │
│  │  │ Inverse         │  ¬p → ¬q    │ Jika tidak p, maka      │    │   │
│  │  │                 │             │ tidak q                  │    │   │
│  │  │ Contrapositive  │  ¬q → ¬p    │ Jika tidak q, maka      │    │   │
│  │  │                 │             │ tidak p                  │    │   │
│  │  └─────────────────┴─────────────┴─────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN LENGKAP:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬─────┬─────┬────────┬──────────────┐                  │   │
│  │  │ p │ q │ p→q │ q→p │ ¬p→¬q  │   ¬q→¬p      │                  │   │
│  │  ├───┼───┼─────┼─────┼────────┼──────────────┤                  │   │
│  │  │ T │ T │  T  │  T  │   T    │      T       │                  │   │
│  │  │ T │ F │  F  │  T  │   T    │      F       │                  │   │
│  │  │ F │ T │  T  │  F  │   F    │      T       │                  │   │
│  │  │ F │ F │  T  │  T  │   T    │      T       │                  │   │
│  │  └───┴───┴─────┴─────┴────────┴──────────────┘                  │   │
│  │         │         │      │              │                        │   │
│  │         └────┬────┘      └──────┬───────┘                        │   │
│  │              │                  │                                 │   │
│  │         SETARA (≡)         SETARA (≡)                            │   │
│  │                                                                  │   │
│  │  KESIMPULAN:                                                     │   │
│  │  • p → q ≡ ¬q → ¬p  (Original ≡ Contrapositive)                │   │
│  │  • q → p ≡ ¬p → ¬q  (Converse ≡ Inverse)                       │   │
│  │  • p → q ≢ q → p    (Original ≢ Converse)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KONKRET:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Original: "Jika hujan, maka jalan basah"                       │   │
│  │                                                                  │   │
│  │  Converse: "Jika jalan basah, maka hujan"                       │   │
│  │            → TIDAK SELALU BENAR! (mungkin disiram)              │   │
│  │                                                                  │   │
│  │  Inverse: "Jika tidak hujan, maka jalan tidak basah"            │   │
│  │           → TIDAK SELALU BENAR! (bisa disiram)                  │   │
│  │                                                                  │   │
│  │  Contrapositive: "Jika jalan tidak basah, maka tidak hujan"     │   │
│  │                  → SELALU BENAR! (setara original)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Biimplikasi (Bikondisional)

```
DEFINISI BIIMPLIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BIIMPLIKASI (p ↔ q) adalah proposisi majemuk yang menyatakan: │   │
│  │  "p JIKA DAN HANYA JIKA q"                                      │   │
│  │                                                                  │   │
│  │  Simbol: ↔ atau ⇔ atau ≡                                        │   │
│  │                                                                  │   │
│  │  Artinya: (p → q) ∧ (q → p)                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────┬─────┬───────┐                                   │   │
│  │         │  p  │  q  │ p ↔ q │                                   │   │
│  │         ├─────┼─────┼───────┤                                   │   │
│  │         │  T  │  T  │   T   │  Keduanya benar                  │   │
│  │         │  T  │  F  │   F   │  Nilai berbeda                   │   │
│  │         │  F  │  T  │   F   │  Nilai berbeda                   │   │
│  │         │  F  │  F  │   T   │  Keduanya salah                  │   │
│  │         └─────┴─────┴───────┘                                   │   │
│  │                                                                  │   │
│  │  ATURAN: p ↔ q BENAR jika p dan q memiliki NILAI SAMA          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KESETARAAN:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  p ↔ q ≡ (p → q) ∧ (q → p)                                     │   │
│  │  p ↔ q ≡ (p ∧ q) ∨ (¬p ∧ ¬q)                                   │   │
│  │  p ↔ q ≡ ¬(p ⊕ q)           (kebalikan XOR)                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARA MEMBACA p ↔ q:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. "p jika dan hanya jika q"    (if and only if / iff)         │   │
│  │  2. "p ekuivalen dengan q"                                      │   │
│  │  3. "p perlu dan cukup untuk q"                                 │   │
│  │  4. "p setara dengan q"                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Kondisi Perlu dan Cukup

```
NECESSARY AND SUFFICIENT CONDITIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dalam p → q:                                                   │   │
│  │                                                                  │   │
│  │  • p adalah KONDISI CUKUP (sufficient) untuk q                  │   │
│  │    → Jika p benar, q pasti benar                                │   │
│  │                                                                  │   │
│  │  • q adalah KONDISI PERLU (necessary) untuk p                   │   │
│  │    → Agar p benar, q harus benar                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     p → q                                                        │   │
│  │                                                                  │   │
│  │     ┌───────────────────────────────────────────┐               │   │
│  │     │                    q                      │               │   │
│  │     │     ┌────────────────────┐                │               │   │
│  │     │     │         p          │                │               │   │
│  │     │     │  (cukup untuk q)   │                │               │   │
│  │     │     └────────────────────┘                │               │   │
│  │     │           (perlu untuk p)                 │               │   │
│  │     └───────────────────────────────────────────┘               │   │
│  │                                                                  │   │
│  │     Jika p, pasti q. Tapi jika q, belum tentu p.                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jika lulusan S2, maka lulusan S1"                             │   │
│  │                                                                  │   │
│  │  • Lulusan S2 CUKUP untuk lulusan S1 (otomatis punya S1)        │   │
│  │  • Lulusan S1 PERLU untuk S2 (tidak bisa S2 tanpa S1)           │   │
│  │                                                                  │   │
│  │  ──────────────────────────────────────────────────────────     │   │
│  │                                                                  │   │
│  │  p ↔ q berarti p adalah PERLU DAN CUKUP untuk q:                │   │
│  │                                                                  │   │
│  │  "x = 2 jika dan hanya jika x² = 4 dan x > 0"                   │   │
│  │                                                                  │   │
│  │  • x = 2 cukup untuk (x² = 4 ∧ x > 0) ← p → q                  │   │
│  │  • x = 2 perlu untuk (x² = 4 ∧ x > 0)  ← q → p                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Aplikasi dalam Pemrograman

```
IMPLIKASI DALAM KODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IF-THEN STATEMENT:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  if (p) {                                                        │   │
│  │      q;   // ← Ini memodelkan p → q                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  CONTOH:                                                         │   │
│  │  if (age >= 18) {                                               │   │
│  │      canVote = true;                                            │   │
│  │  }                                                               │   │
│  │  // "Jika usia ≥ 18, maka bisa vote"                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUARD CLAUSE (Contrapositive):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Original: if (isValid) { process(); }                       │   │
│  │                                                                  │   │
│  │  // Contrapositive (lebih bersih):                              │   │
│  │  if (!isValid) {                                                │   │
│  │      return;  // Exit early                                      │   │
│  │  }                                                               │   │
│  │  process();                                                      │   │
│  │                                                                  │   │
│  │  // ¬q → ¬p setara dengan p → q                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONVERSI p → q ke ¬p ∨ q:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Daripada:                                                    │   │
│  │  if (condition) {                                               │   │
│  │      result = value;                                            │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Bisa ditulis:                                                │   │
│  │  result = !condition || value;  //  ¬p ∨ q                      │   │
│  │                                                                  │   │
│  │  // Atau dengan ternary:                                         │   │
│  │  result = condition ? value : true;                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aplikasi dalam Pembuktian

```
TEKNIK PEMBUKTIAN DENGAN IMPLIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE PEMBUKTIAN:                                                    │
│                                                                         │
│  1. PEMBUKTIAN LANGSUNG (Direct Proof):                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p → q:                                       │   │
│  │  - Asumsikan p benar                                            │   │
│  │  - Tunjukkan bahwa q juga benar                                 │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "Jika n genap, maka n² genap"                 │   │
│  │                                                                  │   │
│  │  Bukti:                                                          │   │
│  │  - Asumsikan n genap, maka n = 2k untuk suatu integer k        │   │
│  │  - n² = (2k)² = 4k² = 2(2k²)                                    │   │
│  │  - 2k² adalah integer, jadi n² = 2(integer) = genap ∎          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. PEMBUKTIAN CONTRAPOSITIVE:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p → q, buktikan ¬q → ¬p                     │   │
│  │  (Karena keduanya setara)                                       │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "Jika n² ganjil, maka n ganjil"               │   │
│  │                                                                  │   │
│  │  Contrapositive: "Jika n genap, maka n² genap"                  │   │
│  │  (Sudah dibuktikan di atas) ∎                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PEMBUKTIAN BIIMPLIKASI:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk membuktikan p ↔ q:                                       │   │
│  │  - Buktikan p → q (arah →)                                      │   │
│  │  - Buktikan q → p (arah ←)                                      │   │
│  │                                                                  │   │
│  │  CONTOH: Buktikan "n² genap ↔ n genap"                          │   │
│  │                                                                  │   │
│  │  Arah →: Jika n² genap, maka n genap                            │   │
│  │  Arah ←: Jika n genap, maka n² genap                            │   │
│  │  ∎                                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 5

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IMPLIKASI (p → q):                                                    │
│  • Dibaca: "Jika p, maka q"                                            │
│  • FALSE hanya jika p TRUE dan q FALSE                                 │
│  • p → q ≡ ¬p ∨ q                                                      │
│                                                                         │
│  VARIASI IMPLIKASI:                                                    │
│  ┌────────────────┬─────────────┬─────────────────────────────────┐    │
│  │ Converse       │   q → p     │ Tidak setara dengan original    │    │
│  │ Inverse        │  ¬p → ¬q    │ Setara dengan converse          │    │
│  │ Contrapositive │  ¬q → ¬p    │ SETARA dengan original          │    │
│  └────────────────┴─────────────┴─────────────────────────────────┘    │
│                                                                         │
│  BIIMPLIKASI (p ↔ q):                                                  │
│  • Dibaca: "p jika dan hanya jika q"                                   │
│  • TRUE jika p dan q memiliki nilai sama                               │
│  • p ↔ q ≡ (p → q) ∧ (q → p)                                          │
│                                                                         │
│  KONDISI:                                                              │
│  • p → q: p CUKUP untuk q, q PERLU untuk p                             │
│  • p ↔ q: p PERLU DAN CUKUP untuk q                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Tabel Kebenaran
Buat tabel kebenaran untuk:
a) (p → q) ∧ (q → r)
b) p ↔ (q ∨ r)
c) (p → q) ↔ (¬p ∨ q)

### Latihan 2: Converse, Inverse, Contrapositive
Tentukan converse, inverse, dan contrapositive dari:
a) "Jika mahasiswa rajin, maka lulus"
b) "Jika bilangan habis dibagi 4, maka genap"

### Latihan 3: Kondisi Perlu dan Cukup
Nyatakan kondisi yang perlu dan cukup:
a) "Jika lulus sarjana, maka pernah kuliah"
b) "x = 0 jika dan hanya jika x² = 0"

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Susanna S. Epp. "Discrete Mathematics with Applications."
3. Grimaldi, Ralph P. "Discrete and Combinatorial Mathematics."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Tautologi, Kontradiksi, Kontingensi**
- Analisis mendalam tautologi terkenal
- Hukum-hukum logika
- Simplifikasi ekspresi logika
