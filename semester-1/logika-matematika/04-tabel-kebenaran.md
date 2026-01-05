# Tabel Kebenaran
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-17
**Level:** Fundamental
**Keywords:** tabel kebenaran, truth table, evaluasi, ekspresi logika, konstruksi

---

## 1. Pendahuluan

```
TABEL KEBENARAN (TRUTH TABLE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TABEL KEBENARAN adalah alat sistematis untuk menentukan SEMUA         │
│  kemungkinan nilai kebenaran dari proposisi majemuk.                   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami struktur dan konstruksi tabel kebenaran              │   │
│  │ • Menghitung jumlah baris yang diperlukan                       │   │
│  │ • Mengevaluasi ekspresi logika secara sistematis                │   │
│  │ • Mengidentifikasi tautologi, kontradiksi, kontingensi          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA TABEL KEBENARAN?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Menentukan nilai kebenaran SEMUA kemungkinan input            │   │
│  │ • Membuktikan kesetaraan dua ekspresi logika                    │   │
│  │ • Menguji validitas argumen                                     │   │
│  │ • Dasar untuk desain sirkuit digital                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Struktur Tabel Kebenaran

```
ANATOMI TABEL KEBENARAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN TABEL:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     ┌─────────────────┬────────────────────────────────────┐    │   │
│  │     │  KOLOM INPUT    │         KOLOM OUTPUT               │    │   │
│  │     │  (Proposisi)    │    (Ekspresi/Sub-ekspresi)         │    │   │
│  │     ├─────┬─────┬─────┼─────┬─────────┬───────────────────┤    │   │
│  │     │  p  │  q  │  r  │ ¬p  │  p ∧ q  │  (p ∧ q) ∨ r     │    │   │
│  │     ├─────┼─────┼─────┼─────┼─────────┼───────────────────┤    │   │
│  │     │  T  │  T  │  T  │  F  │    T    │         T         │←BARIS│   │
│  │     │  T  │  T  │  F  │  F  │    T    │         T         │    │   │
│  │     │ ... │ ... │ ... │ ... │   ...   │        ...        │    │   │
│  │     └─────┴─────┴─────┴─────┴─────────┴───────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JUMLAH BARIS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jumlah baris = 2ⁿ, dimana n = jumlah proposisi berbeda        │   │
│  │                                                                  │   │
│  │  ┌─────────────────┬────────────────┐                           │   │
│  │  │    Proposisi    │  Jumlah Baris  │                           │   │
│  │  ├─────────────────┼────────────────┤                           │   │
│  │  │   1 (p)         │   2¹ = 2       │                           │   │
│  │  │   2 (p, q)      │   2² = 4       │                           │   │
│  │  │   3 (p, q, r)   │   2³ = 8       │                           │   │
│  │  │   4 (p,q,r,s)   │   2⁴ = 16      │                           │   │
│  │  │   n proposisi   │   2ⁿ           │                           │   │
│  │  └─────────────────┴────────────────┘                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Konstruksi Tabel Kebenaran

```
LANGKAH KONSTRUKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH-LANGKAH:                                                      │
│                                                                         │
│  1. IDENTIFIKASI proposisi berbeda dalam ekspresi                      │
│  2. HITUNG jumlah baris (2ⁿ)                                           │
│  3. BUAT kolom untuk setiap proposisi (input)                          │
│  4. ISI nilai T/F secara SISTEMATIS                                    │
│  5. TAMBAH kolom untuk sub-ekspresi (intermediate)                     │
│  6. EVALUASI kolom terakhir (output)                                   │
│                                                                         │
│  POLA PENGISIAN KOLOM INPUT:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk n proposisi (p₁, p₂, ..., pₙ):                           │   │
│  │                                                                  │   │
│  │  • Kolom p₁ (paling kiri): berganti setiap 2ⁿ⁻¹ baris          │   │
│  │  • Kolom p₂: berganti setiap 2ⁿ⁻² baris                        │   │
│  │  • ...                                                          │   │
│  │  • Kolom pₙ (paling kanan): berganti setiap baris               │   │
│  │                                                                  │   │
│  │  CONTOH 2 proposisi (p, q):                                     │   │
│  │  ┌─────┬─────┐                                                  │   │
│  │  │  p  │  q  │                                                  │   │
│  │  ├─────┼─────┤                                                  │   │
│  │  │  T  │  T  │  ← p: ganti tiap 2 baris                        │   │
│  │  │  T  │  F  │  ← q: ganti tiap 1 baris                        │   │
│  │  │  F  │  T  │                                                  │   │
│  │  │  F  │  F  │                                                  │   │
│  │  └─────┴─────┘                                                  │   │
│  │                                                                  │   │
│  │  CONTOH 3 proposisi (p, q, r):                                  │   │
│  │  ┌─────┬─────┬─────┐                                            │   │
│  │  │  p  │  q  │  r  │                                            │   │
│  │  ├─────┼─────┼─────┤                                            │   │
│  │  │  T  │  T  │  T  │  ← p: ganti tiap 4 baris                  │   │
│  │  │  T  │  T  │  F  │  ← q: ganti tiap 2 baris                  │   │
│  │  │  T  │  F  │  T  │  ← r: ganti tiap 1 baris                  │   │
│  │  │  T  │  F  │  F  │                                            │   │
│  │  │  F  │  T  │  T  │                                            │   │
│  │  │  F  │  T  │  F  │                                            │   │
│  │  │  F  │  F  │  T  │                                            │   │
│  │  │  F  │  F  │  F  │                                            │   │
│  │  └─────┴─────┴─────┘                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Tabel Kebenaran Operator Dasar

```
TABEL OPERATOR DASAR (REVIEW)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NEGASI (¬p):           KONJUNGSI (p ∧ q):                             │
│  ┌─────┬─────┐          ┌─────┬─────┬───────┐                          │
│  │  p  │ ¬p  │          │  p  │  q  │ p ∧ q │                          │
│  ├─────┼─────┤          ├─────┼─────┼───────┤                          │
│  │  T  │  F  │          │  T  │  T  │   T   │                          │
│  │  F  │  T  │          │  T  │  F  │   F   │                          │
│  └─────┴─────┘          │  F  │  T  │   F   │                          │
│                         │  F  │  F  │   F   │                          │
│                         └─────┴─────┴───────┘                          │
│                                                                         │
│  DISJUNGSI (p ∨ q):     XOR (p ⊕ q):                                   │
│  ┌─────┬─────┬───────┐  ┌─────┬─────┬───────┐                          │
│  │  p  │  q  │ p ∨ q │  │  p  │  q  │ p ⊕ q │                          │
│  ├─────┼─────┼───────┤  ├─────┼─────┼───────┤                          │
│  │  T  │  T  │   T   │  │  T  │  T  │   F   │                          │
│  │  T  │  F  │   T   │  │  T  │  F  │   T   │                          │
│  │  F  │  T  │   T   │  │  F  │  T  │   T   │                          │
│  │  F  │  F  │   F   │  │  F  │  F  │   F   │                          │
│  └─────┴─────┴───────┘  └─────┴─────┴───────┘                          │
│                                                                         │
│  IMPLIKASI (p → q):     BIIMPLIKASI (p ↔ q):                           │
│  ┌─────┬─────┬───────┐  ┌─────┬─────┬───────┐                          │
│  │  p  │  q  │ p → q │  │  p  │  q  │ p ↔ q │                          │
│  ├─────┼─────┼───────┤  ├─────┼─────┼───────┤                          │
│  │  T  │  T  │   T   │  │  T  │  T  │   T   │                          │
│  │  T  │  F  │   F   │  │  T  │  F  │   F   │                          │
│  │  F  │  T  │   T   │  │  F  │  T  │   F   │                          │
│  │  F  │  F  │   T   │  │  F  │  F  │   T   │                          │
│  └─────┴─────┴───────┘  └─────┴─────┴───────┘                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Evaluasi Ekspresi Kompleks

```
CONTOH EVALUASI STEP-BY-STEP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: ¬p ∧ q                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Langkah: ¬p dulu (prioritas tinggi), lalu ∧                    │   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬─────┬──────────┐                                 │   │
│  │  │  p  │  q  │ ¬p  │  ¬p ∧ q  │                                 │   │
│  │  ├─────┼─────┼─────┼──────────┤                                 │   │
│  │  │  T  │  T  │  F  │    F     │  F ∧ T = F                     │   │
│  │  │  T  │  F  │  F  │    F     │  F ∧ F = F                     │   │
│  │  │  F  │  T  │  T  │    T     │  T ∧ T = T                     │   │
│  │  │  F  │  F  │  T  │    F     │  T ∧ F = F                     │   │
│  │  └─────┴─────┴─────┴──────────┘                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: (p ∨ q) ∧ ¬r                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬───┬───────┬────┬───────────────┐                     │   │
│  │  │ p │ q │ r │ p ∨ q │ ¬r │ (p∨q) ∧ ¬r   │                     │   │
│  │  ├───┼───┼───┼───────┼────┼───────────────┤                     │   │
│  │  │ T │ T │ T │   T   │ F  │      F        │                     │   │
│  │  │ T │ T │ F │   T   │ T  │      T        │                     │   │
│  │  │ T │ F │ T │   T   │ F  │      F        │                     │   │
│  │  │ T │ F │ F │   T   │ T  │      T        │                     │   │
│  │  │ F │ T │ T │   T   │ F  │      F        │                     │   │
│  │  │ F │ T │ F │   T   │ T  │      T        │                     │   │
│  │  │ F │ F │ T │   F   │ F  │      F        │                     │   │
│  │  │ F │ F │ F │   F   │ T  │      F        │                     │   │
│  │  └───┴───┴───┴───────┴────┴───────────────┘                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: p → (q ∧ r)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬───┬───────┬─────────────┐                            │   │
│  │  │ p │ q │ r │ q ∧ r │ p → (q∧r)  │                            │   │
│  │  ├───┼───┼───┼───────┼─────────────┤                            │   │
│  │  │ T │ T │ T │   T   │     T       │  T → T = T                │   │
│  │  │ T │ T │ F │   F   │     F       │  T → F = F                │   │
│  │  │ T │ F │ T │   F   │     F       │  T → F = F                │   │
│  │  │ T │ F │ F │   F   │     F       │  T → F = F                │   │
│  │  │ F │ T │ T │   T   │     T       │  F → T = T                │   │
│  │  │ F │ T │ F │   F   │     T       │  F → F = T                │   │
│  │  │ F │ F │ T │   F   │     T       │  F → F = T                │   │
│  │  │ F │ F │ F │   F   │     T       │  F → F = T                │   │
│  │  └───┴───┴───┴───────┴─────────────┘                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Tautologi, Kontradiksi, Kontingensi

```
KLASIFIKASI PROPOSISI BERDASARKAN TABEL KEBENARAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TAUTOLOGI (⊤):                                                  │   │
│  │  Proposisi majemuk yang SELALU BENAR untuk semua kemungkinan    │   │
│  │  nilai input. Semua baris di kolom output = T.                  │   │
│  │                                                                  │   │
│  │  KONTRADIKSI (⊥):                                                │   │
│  │  Proposisi majemuk yang SELALU SALAH untuk semua kemungkinan    │   │
│  │  nilai input. Semua baris di kolom output = F.                  │   │
│  │                                                                  │   │
│  │  KONTINGENSI:                                                    │   │
│  │  Proposisi majemuk yang bisa BENAR atau SALAH tergantung        │   │
│  │  nilai input. Kolom output memiliki campuran T dan F.           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH TAUTOLOGI: p ∨ ¬p (Law of Excluded Middle)                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬──────────┐                                       │   │
│  │  │  p  │ ¬p  │  p ∨ ¬p  │                                       │   │
│  │  ├─────┼─────┼──────────┤                                       │   │
│  │  │  T  │  F  │    T     │  ← Semua T                           │   │
│  │  │  F  │  T  │    T     │  ← TAUTOLOGI ✓                       │   │
│  │  └─────┴─────┴──────────┘                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KONTRADIKSI: p ∧ ¬p                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬──────────┐                                       │   │
│  │  │  p  │ ¬p  │  p ∧ ¬p  │                                       │   │
│  │  ├─────┼─────┼──────────┤                                       │   │
│  │  │  T  │  F  │    F     │  ← Semua F                           │   │
│  │  │  F  │  T  │    F     │  ← KONTRADIKSI ✓                     │   │
│  │  └─────┴─────┴──────────┘                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KONTINGENSI: p ∧ q                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬───────┐                                          │   │
│  │  │  p  │  q  │ p ∧ q │                                          │   │
│  │  ├─────┼─────┼───────┤                                          │   │
│  │  │  T  │  T  │   T   │  ← Ada T                                │   │
│  │  │  T  │  F  │   F   │                                          │   │
│  │  │  F  │  T  │   F   │  ← Ada F                                │   │
│  │  │  F  │  F  │   F   │  ← KONTINGENSI ✓                        │   │
│  │  └─────┴─────┴───────┘                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH TAUTOLOGI TERKENAL:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. p ∨ ¬p                (Law of Excluded Middle)              │   │
│  │  2. ¬(p ∧ ¬p)             (Law of Non-Contradiction)            │   │
│  │  3. p → p                 (Identity)                             │   │
│  │  4. (p → q) ↔ (¬q → ¬p)   (Contraposition)                      │   │
│  │  5. ((p → q) ∧ p) → q     (Modus Ponens)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Kesetaraan Logis

```
KESETARAAN LOGIS (LOGICAL EQUIVALENCE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dua ekspresi logika A dan B dikatakan SETARA LOGIS             │   │
│  │  (A ≡ B) jika tabel kebenarannya IDENTIK.                       │   │
│  │                                                                  │   │
│  │  Atau: A ↔ B adalah TAUTOLOGI                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Buktikan ¬(p ∧ q) ≡ ¬p ∨ ¬q (Hukum De Morgan)                 │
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
│  │  Kolom ¬(p∧q) = Kolom (¬p ∨ ¬q) → SETARA! ✓                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KESETARAAN PENTING:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DE MORGAN:                                                      │   │
│  │  • ¬(p ∧ q) ≡ ¬p ∨ ¬q                                           │   │
│  │  • ¬(p ∨ q) ≡ ¬p ∧ ¬q                                           │   │
│  │                                                                  │   │
│  │  IMPLIKASI:                                                      │   │
│  │  • p → q ≡ ¬p ∨ q                                               │   │
│  │  • p → q ≡ ¬q → ¬p   (contrapositive)                           │   │
│  │                                                                  │   │
│  │  BIIMPLIKASI:                                                    │   │
│  │  • p ↔ q ≡ (p → q) ∧ (q → p)                                    │   │
│  │  • p ↔ q ≡ (p ∧ q) ∨ (¬p ∧ ¬q)                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aplikasi Praktis

```
APLIKASI TABEL KEBENARAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VALIDASI ARGUMEN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Argumen valid jika: (P₁ ∧ P₂ ∧ ... ∧ Pn) → C adalah tautologi │   │
│  │                                                                  │   │
│  │  Contoh Modus Ponens:                                            │   │
│  │  P₁: p → q                                                       │   │
│  │  P₂: p                                                           │   │
│  │  ─────────                                                       │   │
│  │  C: q                                                            │   │
│  │                                                                  │   │
│  │  Uji: ((p → q) ∧ p) → q adalah tautologi?                       │   │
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
│  │  Semua T → TAUTOLOGI → Argumen VALID ✓                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DESAIN SIRKUIT DIGITAL:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tabel kebenaran menentukan fungsi sirkuit                      │   │
│  │                                                                  │   │
│  │  Contoh: Lampu menyala jika switch A ATAU B ditekan             │   │
│  │                                                                  │   │
│  │  ┌─────┬─────┬───────┐                                          │   │
│  │  │  A  │  B  │ Lampu │                                          │   │
│  │  ├─────┼─────┼───────┤                                          │   │
│  │  │  0  │  0  │   0   │                                          │   │
│  │  │  0  │  1  │   1   │                                          │   │
│  │  │  1  │  0  │   1   │                                          │   │
│  │  │  1  │  1  │   1   │                                          │   │
│  │  └─────┴─────┴───────┘                                          │   │
│  │                                                                  │   │
│  │  Fungsi: Lampu = A ∨ B (gunakan OR gate)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DEBUGGING LOGIKA PEMROGRAMAN:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kondisi: if (x > 0 && y > 0 || z > 0)                         │   │
│  │                                                                  │   │
│  │  Buat tabel kebenaran untuk memahami kapan kondisi terpenuhi   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 4

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP UTAMA:                                                         │
│                                                                         │
│  1. STRUKTUR TABEL KEBENARAN                                           │
│     • Kolom input (proposisi) + kolom output (ekspresi)                │
│     • Jumlah baris = 2ⁿ (n proposisi)                                  │
│                                                                         │
│  2. KLASIFIKASI PROPOSISI                                              │
│     ┌────────────────┬───────────────────────────────────────────┐     │
│     │   TAUTOLOGI    │  Selalu TRUE (semua baris T)              │     │
│     │  KONTRADIKSI   │  Selalu FALSE (semua baris F)             │     │
│     │  KONTINGENSI   │  Campuran T dan F                         │     │
│     └────────────────┴───────────────────────────────────────────┘     │
│                                                                         │
│  3. KESETARAAN LOGIS                                                   │
│     • A ≡ B jika tabel kebenaran identik                               │
│     • Berguna untuk simplifikasi ekspresi                              │
│                                                                         │
│  4. APLIKASI                                                           │
│     • Validasi argumen logis                                           │
│     • Desain sirkuit digital                                           │
│     • Debugging logika pemrograman                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Konstruksi Tabel Kebenaran
Buat tabel kebenaran lengkap untuk:
a) p → (q ∨ r)
b) (p ∧ q) → r
c) ¬(p ∨ q) ∧ r

### Latihan 2: Identifikasi Jenis
Tentukan apakah ekspresi berikut adalah tautologi, kontradiksi, atau kontingensi:
a) p → (p ∨ q)
b) (p ∧ q) ∧ ¬(p ∧ q)
c) p ↔ ¬¬p

### Latihan 3: Buktikan Kesetaraan
Gunakan tabel kebenaran untuk membuktikan:
a) p → q ≡ ¬p ∨ q
b) ¬(p ∨ q) ≡ ¬p ∧ ¬q

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Susanna S. Epp. "Discrete Mathematics with Applications."
3. Mano, M. Morris. "Digital Design."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Implikasi dan Biimplikasi**
- Definisi formal implikasi (p → q)
- Converse, inverse, contrapositive
- Biimplikasi (p ↔ q)
- Kondisi perlu dan cukup
