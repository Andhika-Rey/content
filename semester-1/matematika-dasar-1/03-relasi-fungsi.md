# Relasi dan Fungsi
**Persona:** Dr. Ir. Slamet Widodo, M.T.
**Mata Kuliah:** Matematika Dasar 1
**Kode:** 01195
**SKS:** 3
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** relasi, fungsi, domain, kodomain, range, injektif, surjektif, bijektif, komposisi, invers

---

## 1. Pendahuluan

```
RELASI DAN FUNGSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Relasi dan fungsi adalah konsep fundamental dalam matematika yang     │
│  menghubungkan elemen-elemen dari satu himpunan ke himpunan lain.     │
│                                                                         │
│  HUBUNGAN KONSEP:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           RELASI                                                │   │
│  │              │                                                  │   │
│  │              ▼                                                  │   │
│  │    ┌─────────────────────┐                                      │   │
│  │    │       FUNGSI        │ ← Relasi khusus                     │   │
│  │    │    ┌───────────┐    │                                      │   │
│  │    │    │  Injektif │    │                                      │   │
│  │    │    └───────────┘    │                                      │   │
│  │    │    ┌───────────┐    │                                      │   │
│  │    │    │  Surjektif│    │                                      │   │
│  │    │    └───────────┘    │                                      │   │
│  │    │    ┌───────────┐    │                                      │   │
│  │    │    │  Bijektif │ ← Injektif + Surjektif                   │   │
│  │    │    └───────────┘    │                                      │   │
│  │    └─────────────────────┘                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep relasi dan representasinya                   │   │
│  │ • Mengenal sifat-sifat relasi                                  │   │
│  │ • Memahami definisi dan notasi fungsi                          │   │
│  │ • Menentukan domain, kodomain, dan range                       │   │
│  │ • Mengidentifikasi jenis-jenis fungsi                          │   │
│  │ • Melakukan komposisi dan invers fungsi                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Relasi

```
RELASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Relasi dari himpunan A ke himpunan B adalah HIMPUNAN BAGIAN    │   │
│  │  dari hasil kali kartesian A × B.                               │   │
│  │                                                                  │   │
│  │  R ⊆ A × B                                                      │   │
│  │                                                                  │   │
│  │  Jika (a, b) ∈ R, ditulis aRb (a berelasi dengan b)            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HASIL KALI KARTESIAN (A × B):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  A × B = {(a, b) | a ∈ A dan b ∈ B}                             │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  A = {1, 2}                                                     │   │
│  │  B = {a, b, c}                                                  │   │
│  │                                                                  │   │
│  │  A × B = {(1,a), (1,b), (1,c), (2,a), (2,b), (2,c)}            │   │
│  │                                                                  │   │
│  │  |A × B| = |A| × |B| = 2 × 3 = 6                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH RELASI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  A = {1, 2, 3, 4}                                               │   │
│  │  R = "kurang dari" pada A                                       │   │
│  │                                                                  │   │
│  │  R = {(1,2), (1,3), (1,4), (2,3), (2,4), (3,4)}                │   │
│  │                                                                  │   │
│  │  1R2 benar (1 < 2)                                              │   │
│  │  2R1 salah (2 tidak < 1)                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REPRESENTASI RELASI:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DIAGRAM PANAH:                                              │   │
│  │                                                                  │   │
│  │      A           B                                              │   │
│  │    ┌───┐       ┌───┐                                            │   │
│  │    │ 1 │──────→│ a │                                            │   │
│  │    │ 2 │──────→│ b │                                            │   │
│  │    │ 3 │──────→│ c │                                            │   │
│  │    └───┘       └───┘                                            │   │
│  │                                                                  │   │
│  │  2. MATRIKS:                                                    │   │
│  │            a   b   c                                            │   │
│  │        ┌               ┐                                        │   │
│  │      1 │   1   0   0   │       1 = ada relasi                  │   │
│  │      2 │   0   1   0   │       0 = tidak ada                   │   │
│  │      3 │   0   0   1   │                                        │   │
│  │        └               ┘                                        │   │
│  │                                                                  │   │
│  │  3. GRAFIK (pada bidang koordinat)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Sifat-Sifat Relasi

```
SIFAT-SIFAT RELASI (pada himpunan A)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. REFLEKSIF:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ∀a ∈ A, aRa                                                    │   │
│  │  "Setiap elemen berelasi dengan dirinya sendiri"               │   │
│  │                                                                  │   │
│  │  ✅ "sama dengan" (=): a = a untuk semua a                     │   │
│  │  ✅ "≤": a ≤ a untuk semua a                                   │   │
│  │  ❌ "kurang dari" (<): a < a salah                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SIMETRIS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ∀a,b ∈ A, jika aRb maka bRa                                    │   │
│  │  "Jika a berelasi dengan b, maka b berelasi dengan a"          │   │
│  │                                                                  │   │
│  │  ✅ "sama dengan": jika a = b, maka b = a                      │   │
│  │  ✅ "saudara": jika a saudara b, maka b saudara a              │   │
│  │  ❌ "kurang dari": jika a < b, tidak berarti b < a             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. ANTISIMETRIS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ∀a,b ∈ A, jika aRb dan bRa maka a = b                          │   │
│  │                                                                  │   │
│  │  ✅ "≤": jika a ≤ b dan b ≤ a, maka a = b                      │   │
│  │  ✅ "subset" (⊆): jika A ⊆ B dan B ⊆ A, maka A = B             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. TRANSITIF:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ∀a,b,c ∈ A, jika aRb dan bRc maka aRc                          │   │
│  │                                                                  │   │
│  │  ✅ "kurang dari": jika a < b dan b < c, maka a < c            │   │
│  │  ✅ "sama dengan": jika a = b dan b = c, maka a = c            │   │
│  │  ❌ "bukan teman": a bukan teman b, b bukan teman c,          │   │
│  │                    tidak berarti a bukan teman c               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RELASI EKUIVALENSI:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Relasi yang REFLEKSIF, SIMETRIS, dan TRANSITIF                │   │
│  │                                                                  │   │
│  │  Contoh: "sama dengan" (=)                                      │   │
│  │  - Refleksif: a = a ✅                                         │   │
│  │  - Simetris: jika a = b, maka b = a ✅                         │   │
│  │  - Transitif: jika a = b dan b = c, maka a = c ✅              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RELASI URUTAN PARSIAL:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Relasi yang REFLEKSIF, ANTISIMETRIS, dan TRANSITIF            │   │
│  │                                                                  │   │
│  │  Contoh: "≤" pada bilangan real                                │   │
│  │  - Refleksif: a ≤ a ✅                                         │   │
│  │  - Antisimetris: jika a ≤ b dan b ≤ a, maka a = b ✅           │   │
│  │  - Transitif: jika a ≤ b dan b ≤ c, maka a ≤ c ✅              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Definisi Fungsi

```
FUNGSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Fungsi f dari A ke B (ditulis f: A → B) adalah RELASI KHUSUS   │   │
│  │  dimana setiap elemen A berelasi dengan TEPAT SATU elemen B.   │   │
│  │                                                                  │   │
│  │  Syarat fungsi:                                                 │   │
│  │  1. Setiap elemen domain HARUS punya pasangan                  │   │
│  │  2. Setiap elemen domain punya TEPAT SATU pasangan             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f: A → B                                                       │   │
│  │  y = f(x)  atau  f: x ↦ y                                      │   │
│  │                                                                  │   │
│  │  f(x) = "nilai fungsi f pada x" atau "image dari x oleh f"     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI vs BUKAN FUNGSI:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNGSI ✅                     BUKAN FUNGSI ❌                  │   │
│  │                                                                  │   │
│  │    A         B                   A         B                    │   │
│  │  ┌───┐     ┌───┐               ┌───┐     ┌───┐                  │   │
│  │  │ 1 │────→│ a │               │ 1 │──┬─→│ a │                  │   │
│  │  │ 2 │────→│ b │               │   │──┘                        │   │
│  │  │ 3 │────→│   │               │ 2 │────→│ b │  (1 punya 2     │   │
│  │  └───┘     └───┘               │ 3 │     │   │   pasangan!)    │   │
│  │  (setiap elemen                └───┘     └───┘                  │   │
│  │   punya 1 pasangan)                                             │   │
│  │                                                                  │   │
│  │  BUKAN FUNGSI ❌                                                │   │
│  │                                                                  │   │
│  │    A         B                                                  │   │
│  │  ┌───┐     ┌───┐                                                │   │
│  │  │ 1 │────→│ a │               (2 tidak punya pasangan!)       │   │
│  │  │ 2 │     │ b │                                                │   │
│  │  │ 3 │────→│ c │                                                │   │
│  │  └───┘     └───┘                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Domain, Kodomain, dan Range

```
DOMAIN, KODOMAIN, RANGE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f: A → B                                                       │   │
│  │                                                                  │   │
│  │  • DOMAIN (Daerah Asal) = A                                    │   │
│  │    Himpunan semua nilai input yang mungkin                     │   │
│  │                                                                  │   │
│  │  • KODOMAIN (Daerah Kawan) = B                                 │   │
│  │    Himpunan yang memuat semua output                           │   │
│  │                                                                  │   │
│  │  • RANGE (Daerah Hasil) = {f(x) | x ∈ A}                       │   │
│  │    Himpunan semua output yang BENAR-BENAR dihasilkan           │   │
│  │    Range ⊆ Kodomain                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     DOMAIN (A)      f       KODOMAIN (B)                        │   │
│  │    ┌─────────┐    ───→    ┌─────────────┐                       │   │
│  │    │    1    │───────────→│      a      │                       │   │
│  │    │    2    │───────────→│      b      │ ← RANGE               │   │
│  │    │    3    │───────────→│      c      │                       │   │
│  │    └─────────┘            │      d      │ ← tidak di-range      │   │
│  │                           └─────────────┘                       │   │
│  │                                                                  │   │
│  │    Domain = {1, 2, 3}                                           │   │
│  │    Kodomain = {a, b, c, d}                                      │   │
│  │    Range = {a, b, c}                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f: ℝ → ℝ, f(x) = x²                                           │   │
│  │                                                                  │   │
│  │  Domain = ℝ (semua bilangan real)                              │   │
│  │  Kodomain = ℝ                                                   │   │
│  │  Range = [0, ∞) atau ℝ⁺ ∪ {0}                                  │   │
│  │  (karena x² selalu ≥ 0)                                        │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────                      │   │
│  │                                                                  │   │
│  │  g: ℝ → ℝ, g(x) = 1/x                                          │   │
│  │                                                                  │   │
│  │  Domain = ℝ - {0} (karena tidak bisa bagi 0)                   │   │
│  │  Kodomain = ℝ                                                   │   │
│  │  Range = ℝ - {0}                                               │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────                      │   │
│  │                                                                  │   │
│  │  h: ℝ → ℝ, h(x) = √x                                           │   │
│  │                                                                  │   │
│  │  Domain = [0, ∞) (tidak bisa akar negatif)                     │   │
│  │  Kodomain = ℝ                                                   │   │
│  │  Range = [0, ∞)                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Jenis-Jenis Fungsi

```
JENIS-JENIS FUNGSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FUNGSI INJEKTIF (Satu-Satu / One-to-One):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Jika f(a) = f(b), maka a = b                                   │   │
│  │  "Input berbeda → Output berbeda"                               │   │
│  │  "Tidak ada 2 input yang menghasilkan output sama"             │   │
│  │                                                                  │   │
│  │  INJEKTIF ✅               TIDAK INJEKTIF ❌                    │   │
│  │    A         B               A         B                        │   │
│  │  ┌───┐     ┌───┐           ┌───┐     ┌───┐                      │   │
│  │  │ 1 │────→│ a │           │ 1 │────→│ a │                      │   │
│  │  │ 2 │────→│ b │           │ 2 │────→│   │  (1 dan 2           │   │
│  │  │ 3 │────→│ c │           │ 3 │────→│ b │   ke tempat sama!)  │   │
│  │  └───┘     │ d │           └───┘     └───┘                      │   │
│  │            └───┘                                                │   │
│  │                                                                  │   │
│  │  Contoh: f(x) = 2x + 1 ✅ injektif                             │   │
│  │          f(x) = x² ❌ tidak injektif (f(2) = f(-2) = 4)        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. FUNGSI SURJEKTIF (Onto):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Setiap elemen kodomain punya preimage                         │   │
│  │  "Semua output dipakai" atau Range = Kodomain                  │   │
│  │                                                                  │   │
│  │  SURJEKTIF ✅              TIDAK SURJEKTIF ❌                   │   │
│  │    A         B               A         B                        │   │
│  │  ┌───┐     ┌───┐           ┌───┐     ┌───┐                      │   │
│  │  │ 1 │────→│ a │           │ 1 │────→│ a │                      │   │
│  │  │ 2 │──┬─→│ b │           │ 2 │────→│ b │                      │   │
│  │  │ 3 │──┘  └───┘           │ 3 │────→│ c │                      │   │
│  │  └───┘                     └───┘     │ d │ ← tidak ada          │   │
│  │  (semua B terpakai)                  └───┘   yang menuju d      │   │
│  │                                                                  │   │
│  │  Contoh (f: ℝ → ℝ):                                            │   │
│  │  f(x) = 2x + 1 ✅ surjektif                                    │   │
│  │  f(x) = x² ❌ tidak surjektif (tidak ada x² = -1)              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. FUNGSI BIJEKTIF (Korespondensi Satu-Satu):                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Fungsi yang INJEKTIF dan SURJEKTIF sekaligus                  │   │
│  │  "Setiap elemen domain berpasangan tepat satu dengan elemen    │   │
│  │   kodomain, dan sebaliknya"                                    │   │
│  │                                                                  │   │
│  │  BIJEKTIF ✅                                                    │   │
│  │    A         B                                                  │   │
│  │  ┌───┐     ┌───┐                                                │   │
│  │  │ 1 │────→│ a │                                                │   │
│  │  │ 2 │────→│ b │       |A| = |B|                               │   │
│  │  │ 3 │────→│ c │       (perfect matching)                      │   │
│  │  └───┘     └───┘                                                │   │
│  │                                                                  │   │
│  │  Contoh (f: ℝ → ℝ):                                            │   │
│  │  f(x) = 2x + 1 ✅ bijektif                                     │   │
│  │  f(x) = x³ ✅ bijektif                                         │   │
│  │                                                                  │   │
│  │  Fungsi bijektif memiliki FUNGSI INVERS!                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Komposisi Fungsi

```
KOMPOSISI FUNGSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Jika f: A → B dan g: B → C,                                    │   │
│  │  maka komposisi g ∘ f: A → C                                    │   │
│  │                                                                  │   │
│  │  (g ∘ f)(x) = g(f(x))                                           │   │
│  │                                                                  │   │
│  │  Dibaca: "g komposisi f" atau "g setelah f"                    │   │
│  │  Urutan penerapan: f dulu, baru g                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      A         f         B         g         C                  │   │
│  │    ┌───┐     ────→     ┌───┐     ────→     ┌───┐                │   │
│  │    │ x │               │f(x)│              │g(f(x))│            │   │
│  │    └───┘               └───┘               └───┘                │   │
│  │                                                                  │   │
│  │         ────────────── g ∘ f ──────────────→                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f(x) = x + 2                                                   │   │
│  │  g(x) = 3x                                                      │   │
│  │                                                                  │   │
│  │  (g ∘ f)(x) = g(f(x))                                          │   │
│  │             = g(x + 2)                                          │   │
│  │             = 3(x + 2)                                          │   │
│  │             = 3x + 6                                            │   │
│  │                                                                  │   │
│  │  (f ∘ g)(x) = f(g(x))                                          │   │
│  │             = f(3x)                                             │   │
│  │             = 3x + 2                                            │   │
│  │                                                                  │   │
│  │  Perhatikan: g ∘ f ≠ f ∘ g (tidak komutatif!)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT KOMPOSISI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. TIDAK KOMUTATIF: g ∘ f ≠ f ∘ g (umumnya)                   │   │
│  │                                                                  │   │
│  │  2. ASOSIATIF: (h ∘ g) ∘ f = h ∘ (g ∘ f)                       │   │
│  │                                                                  │   │
│  │  3. IDENTITAS: f ∘ I = I ∘ f = f                               │   │
│  │     dimana I(x) = x (fungsi identitas)                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LANJUTAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  f(x) = x²                                                      │   │
│  │  g(x) = x + 1                                                   │   │
│  │  h(x) = √x                                                      │   │
│  │                                                                  │   │
│  │  (g ∘ f)(x) = g(x²) = x² + 1                                   │   │
│  │  (f ∘ g)(x) = f(x + 1) = (x + 1)²                              │   │
│  │  (h ∘ f)(x) = h(x²) = √(x²) = |x|                              │   │
│  │  (f ∘ h)(x) = f(√x) = (√x)² = x (untuk x ≥ 0)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Fungsi Invers

```
FUNGSI INVERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Jika f: A → B bijektif, maka ada f⁻¹: B → A                   │   │
│  │  sedemikian sehingga:                                           │   │
│  │                                                                  │   │
│  │  f⁻¹(f(x)) = x  untuk semua x ∈ A                              │   │
│  │  f(f⁻¹(y)) = y  untuk semua y ∈ B                              │   │
│  │                                                                  │   │
│  │  Atau: f⁻¹ ∘ f = I dan f ∘ f⁻¹ = I                             │   │
│  │                                                                  │   │
│  │  SYARAT: f harus BIJEKTIF!                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      A         f         B                                      │   │
│  │    ┌───┐     ────→     ┌───┐                                    │   │
│  │    │ x │               │ y │                                    │   │
│  │    └───┘     ←────     └───┘                                    │   │
│  │               f⁻¹                                               │   │
│  │                                                                  │   │
│  │    y = f(x)  ⟺  x = f⁻¹(y)                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARA MENCARI INVERS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Tulis y = f(x)                                              │   │
│  │  2. Selesaikan persamaan untuk mendapatkan x dalam y           │   │
│  │  3. Tukar x dan y, hasil adalah f⁻¹(x)                         │   │
│  │                                                                  │   │
│  │  CONTOH 1: f(x) = 2x + 3                                        │   │
│  │  Langkah 1: y = 2x + 3                                          │   │
│  │  Langkah 2: y - 3 = 2x                                          │   │
│  │             x = (y - 3)/2                                       │   │
│  │  Langkah 3: f⁻¹(x) = (x - 3)/2                                 │   │
│  │                                                                  │   │
│  │  Verifikasi:                                                    │   │
│  │  f(f⁻¹(x)) = f((x-3)/2) = 2((x-3)/2) + 3 = x - 3 + 3 = x ✅    │   │
│  │                                                                  │   │
│  │  CONTOH 2: f(x) = x³                                            │   │
│  │  y = x³                                                         │   │
│  │  x = ∛y                                                         │   │
│  │  f⁻¹(x) = ∛x = x^(1/3)                                         │   │
│  │                                                                  │   │
│  │  CONTOH 3: f(x) = (x + 1)/(x - 2), x ≠ 2                       │   │
│  │  y = (x + 1)/(x - 2)                                            │   │
│  │  y(x - 2) = x + 1                                               │   │
│  │  xy - 2y = x + 1                                                │   │
│  │  xy - x = 2y + 1                                                │   │
│  │  x(y - 1) = 2y + 1                                              │   │
│  │  x = (2y + 1)/(y - 1)                                           │   │
│  │  f⁻¹(x) = (2x + 1)/(x - 1), x ≠ 1                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GRAFIK INVERS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Grafik f⁻¹ adalah REFLEKSI grafik f terhadap garis y = x      │   │
│  │                                                                  │   │
│  │        y                                                        │   │
│  │        │      y = x                                             │   │
│  │        │    /                                                   │   │
│  │        │   /  f                                                 │   │
│  │        │  /  /                                                  │   │
│  │        │ /  /                                                   │   │
│  │        │/  /                                                    │   │
│  │   ─────┼──/────────── x                                         │   │
│  │       /│ /                                                      │   │
│  │      / │/                                                       │   │
│  │     /  │                                                        │   │
│  │    f⁻¹ │                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Fungsi dalam Pemrograman

```
FUNGSI DALAM PEMROGRAMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Konsep fungsi matematika diterapkan langsung dalam pemrograman.       │
│                                                                         │
│  FUNGSI MURNI (Pure Function):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  # Input sama → Output sama (seperti fungsi matematika)        │   │
│  │                                                                  │   │
│  │  def f(x):                                                      │   │
│  │      return 2 * x + 1                                           │   │
│  │                                                                  │   │
│  │  f(3)  # selalu 7                                               │   │
│  │  f(3)  # tetap 7                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPOSISI:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  def f(x):                                                      │   │
│  │      return x + 2                                               │   │
│  │                                                                  │   │
│  │  def g(x):                                                      │   │
│  │      return x * 3                                               │   │
│  │                                                                  │   │
│  │  # g ∘ f                                                        │   │
│  │  def compose_gf(x):                                             │   │
│  │      return g(f(x))                                             │   │
│  │                                                                  │   │
│  │  compose_gf(5)  # g(f(5)) = g(7) = 21                          │   │
│  │                                                                  │   │
│  │  # Atau dengan lambda                                           │   │
│  │  gf = lambda x: g(f(x))                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DOMAIN & RANGE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  # Type hints menunjukkan domain dan kodomain                  │   │
│  │  def sqrt(x: float) -> float:                                   │   │
│  │      if x < 0:                                                  │   │
│  │          raise ValueError("Domain: x >= 0")                     │   │
│  │      return x ** 0.5                                            │   │
│  │                                                                  │   │
│  │  # TypeScript                                                   │   │
│  │  function divide(a: number, b: number): number {                │   │
│  │      if (b === 0) throw new Error("Cannot divide by 0");        │   │
│  │      return a / b;                                              │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MAP = FUNGSI PADA HIMPUNAN:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  # Python                                                       │   │
│  │  f = lambda x: x ** 2                                           │   │
│  │  A = [1, 2, 3, 4, 5]                                            │   │
│  │  B = list(map(f, A))  # [1, 4, 9, 16, 25]                      │   │
│  │                                                                  │   │
│  │  # JavaScript                                                   │   │
│  │  const f = x => x ** 2;                                         │   │
│  │  const A = [1, 2, 3, 4, 5];                                     │   │
│  │  const B = A.map(f);  // [1, 4, 9, 16, 25]                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 3

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RELASI:                                                               │
│  • R ⊆ A × B (subset dari hasil kali kartesian)                       │
│  • Sifat: refleksif, simetris, antisimetris, transitif                │
│  • Relasi ekuivalensi: refleksif + simetris + transitif               │
│                                                                         │
│  FUNGSI:                                                               │
│  • Relasi khusus: setiap input punya tepat 1 output                   │
│  • Domain: himpunan input                                             │
│  • Kodomain: himpunan yang memuat output                              │
│  • Range: himpunan output aktual (Range ⊆ Kodomain)                   │
│                                                                         │
│  JENIS FUNGSI:                                                         │
│  • Injektif: input berbeda → output berbeda                           │
│  • Surjektif: Range = Kodomain                                        │
│  • Bijektif: injektif + surjektif (punya invers)                     │
│                                                                         │
│  KOMPOSISI:                                                            │
│  • (g ∘ f)(x) = g(f(x))                                               │
│  • Tidak komutatif: g ∘ f ≠ f ∘ g                                     │
│                                                                         │
│  INVERS:                                                               │
│  • Syarat: fungsi harus bijektif                                      │
│  • f⁻¹ ∘ f = f ∘ f⁻¹ = I                                              │
│  • Cara: y = f(x) → selesaikan x → tukar                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Jenis Fungsi
Tentukan apakah fungsi berikut injektif, surjektif, bijektif:
a) f: ℝ → ℝ, f(x) = 3x - 2
b) f: ℝ → ℝ, f(x) = x² + 1
c) f: ℝ⁺ → ℝ⁺, f(x) = x²

### Latihan 2: Komposisi
Jika f(x) = x² dan g(x) = x - 3, tentukan:
a) (f ∘ g)(x)
b) (g ∘ f)(x)
c) (f ∘ g)(5)

### Latihan 3: Invers
Tentukan f⁻¹(x) jika:
a) f(x) = 5x + 2
b) f(x) = (x - 1)/3
c) f(x) = x³ + 1

---

## 12. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Stewart, James. "Calculus: Early Transcendentals."
3. Munkres, James R. "Topology."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Fungsi Linear dan Kuadrat**
- Fungsi linear (y = mx + c)
- Grafik dan kemiringan
- Fungsi kuadrat (y = ax² + bx + c)
- Titik puncak dan sumbu simetri
