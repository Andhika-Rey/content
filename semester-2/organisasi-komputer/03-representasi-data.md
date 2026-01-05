# Representasi Data
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Beginner
**Keywords:** data representation, signed number, two's complement, floating point, IEEE 754, ASCII, Unicode

---

## 1. Pendahuluan

```
JENIS DATA DALAM KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEMUA DATA = BILANGAN BINER                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Teks "Hello"  →  01001000 01100101 01101100 01101100 01101111 │   │
│  │  Angka 42      →  00101010                                     │   │
│  │  Warna Merah   →  11111111 00000000 00000000                   │   │
│  │  Suara         →  Sampel digital dalam biner                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  YANG AKAN DIPELAJARI:                                                  │
│  1. Bilangan bulat positif (unsigned)                                  │
│  2. Bilangan bulat negatif (signed)                                    │
│  3. Bilangan pecahan (floating point)                                  │
│  4. Karakter dan teks (ASCII, Unicode)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Unsigned Integer

```
BILANGAN BULAT POSITIF (UNSIGNED)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Hanya positif (tidak ada tanda)                                     │
│  • Range: 0 sampai (2ⁿ - 1)                                            │
│                                                                         │
│  RANGE BERDASARKAN UKURAN:                                              │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Ukuran   │  Range                                            │    │
│  │  ─────────┼────────────────────────────────────────────────── │    │
│  │  8-bit    │  0 to 255 (2⁸ - 1)                                │    │
│  │  16-bit   │  0 to 65,535 (2¹⁶ - 1)                            │    │
│  │  32-bit   │  0 to 4,294,967,295 (2³² - 1)                     │    │
│  │  64-bit   │  0 to 18,446,744,073,709,551,615                  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  CONTOH 8-BIT:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  00000000 = 0                                                  │   │
│  │  00000001 = 1                                                  │   │
│  │  01111111 = 127                                                │   │
│  │  10000000 = 128                                                │   │
│  │  11111111 = 255                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Signed Integer - Sign-Magnitude

```
METODE 1: SIGN-MAGNITUDE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Bit paling kiri (MSB) = tanda                                       │
│  • 0 = positif, 1 = negatif                                            │
│  • Sisa bit = magnitude (nilai absolut)                                │
│                                                                         │
│  FORMAT (8-bit):                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬───┬───┬───┬───┬───┬───┐                             │   │
│  │  │ S │ M │ M │ M │ M │ M │ M │ M │                             │   │
│  │  └───┴───┴───┴───┴───┴───┴───┴───┘                             │   │
│  │    ↑   └───────────┬───────────┘                                │   │
│  │  Sign          Magnitude                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  +5 = 0 0000101                                                │   │
│  │  -5 = 1 0000101                                                │   │
│  │  +0 = 0 0000000                                                │   │
│  │  -0 = 1 0000000  ← Masalah: 2 representasi untuk 0!           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANGE (n-bit): -(2ⁿ⁻¹ - 1) to +(2ⁿ⁻¹ - 1)                            │
│  8-bit: -127 to +127                                                   │
│                                                                         │
│  KELEMAHAN:                                                             │
│  • Dua representasi untuk 0                                            │
│  • Operasi aritmatika kompleks                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Signed Integer - One's Complement

```
METODE 2: ONE'S COMPLEMENT (KOMPLEMEN 1)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Positif: sama seperti unsigned                                      │
│  • Negatif: balik semua bit (0→1, 1→0)                                │
│                                                                         │
│  CONTOH (8-bit):                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  +5 = 00000101                                                  │   │
│  │  -5 = 11111010  (balik semua bit dari +5)                      │   │
│  │                                                                  │   │
│  │  +0 = 00000000                                                  │   │
│  │  -0 = 11111111  ← Masih ada 2 representasi untuk 0!           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARA MENGHITUNG:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -X = NOT(X) = X XOR 11111111                                  │   │
│  │                                                                  │   │
│  │  Contoh: -25                                                    │   │
│  │  +25 = 00011001                                                 │   │
│  │  -25 = 11100110  (flip semua bit)                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANGE (n-bit): -(2ⁿ⁻¹ - 1) to +(2ⁿ⁻¹ - 1)                            │
│  8-bit: -127 to +127                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Signed Integer - Two's Complement

```
METODE 3: TWO'S COMPLEMENT (KOMPLEMEN 2) - PALING UMUM!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Positif: sama seperti unsigned                                      │
│  • Negatif: One's Complement + 1                                       │
│                                                                         │
│  RUMUS: -X = NOT(X) + 1                                                │
│                                                                         │
│  CONTOH (8-bit):                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Mencari -5:                                                    │   │
│  │  +5       = 00000101                                            │   │
│  │  NOT(+5)  = 11111010  (one's complement)                       │   │
│  │  +1       = 11111011  (two's complement = -5)                  │   │
│  │                                                                  │   │
│  │  Verifikasi: 5 + (-5) = ?                                      │   │
│  │    00000101                                                     │   │
│  │  + 11111011                                                     │   │
│  │  ──────────                                                     │   │
│  │   100000000  (9 bit, abaikan carry) = 00000000 = 0 ✓           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANGE (n-bit): -2ⁿ⁻¹ to +(2ⁿ⁻¹ - 1)                                  │
│  8-bit: -128 to +127                                                   │
│                                                                         │
│  TABEL 4-BIT TWO'S COMPLEMENT:                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Biner  │ Unsigned │ Two's Comp │  Biner  │ Unsigned │ Two's  │    │
│  │  ───────┼──────────┼────────────┼─────────┼──────────┼─────── │    │
│  │  0000   │    0     │     0      │  1000   │    8     │   -8   │    │
│  │  0001   │    1     │    +1      │  1001   │    9     │   -7   │    │
│  │  0010   │    2     │    +2      │  1010   │   10     │   -6   │    │
│  │  0011   │    3     │    +3      │  1011   │   11     │   -5   │    │
│  │  0100   │    4     │    +4      │  1100   │   12     │   -4   │    │
│  │  0101   │    5     │    +5      │  1101   │   13     │   -3   │    │
│  │  0110   │    6     │    +6      │  1110   │   14     │   -2   │    │
│  │  0111   │    7     │    +7      │  1111   │   15     │   -1   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  KEUNGGULAN TWO'S COMPLEMENT:                                           │
│  ✓ Hanya satu representasi untuk 0                                    │
│  ✓ Operasi + dan - sama                                               │
│  ✓ Hardware lebih sederhana                                           │
│  ✓ Digunakan oleh hampir semua komputer modern                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Floating Point

```
BILANGAN PECAHAN (FLOATING POINT)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP: Notasi Ilmiah dalam Biner                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Decimal: 123.45 = 1.2345 × 10²                                │   │
│  │  Binary:  101.11 = 1.0111 × 2²                                 │   │
│  │                                                                  │   │
│  │  Format: (-1)^S × M × 2^E                                      │   │
│  │                                                                  │   │
│  │  S = Sign (tanda)                                              │   │
│  │  M = Mantissa/Significand (nilai)                              │   │
│  │  E = Exponent (pangkat)                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IEEE 754 SINGLE PRECISION (32-bit):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───────────────────┬─────────────────────────────────┐   │   │
│  │  │ S │     Exponent      │           Mantissa              │   │   │
│  │  │ 1 │      8 bits       │           23 bits               │   │   │
│  │  └───┴───────────────────┴─────────────────────────────────┘   │   │
│  │   31   30            23   22                             0     │   │
│  │                                                                  │   │
│  │  • Sign: 0 = positif, 1 = negatif                             │   │
│  │  • Exponent: bias 127 (E_actual = E_stored - 127)             │   │
│  │  • Mantissa: implicit leading 1 (1.xxxxx)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IEEE 754 DOUBLE PRECISION (64-bit):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ┌───┬───────────────────────┬────────────────────────────┐    │   │
│  │  │ S │      Exponent         │         Mantissa           │    │   │
│  │  │ 1 │       11 bits         │         52 bits            │    │   │
│  │  └───┴───────────────────────┴────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  • Exponent bias: 1023                                         │   │
│  │  • Lebih presisi daripada single                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Konversi Floating Point

```
CONTOH: KONVERSI -6.75 KE IEEE 754 (32-bit)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH-LANGKAH:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Tentukan Sign                                              │   │
│  │     -6.75 → negatif → S = 1                                    │   │
│  │                                                                  │   │
│  │  2. Konversi ke biner                                          │   │
│  │     6 = 110₂                                                    │   │
│  │     0.75 = 0.11₂ (0.75 × 2 = 1.5; 0.5 × 2 = 1.0)              │   │
│  │     6.75 = 110.11₂                                             │   │
│  │                                                                  │   │
│  │  3. Normalisasi (bentuk 1.xxx × 2^n)                           │   │
│  │     110.11 = 1.1011 × 2²                                       │   │
│  │                                                                  │   │
│  │  4. Tentukan Exponent (dengan bias 127)                        │   │
│  │     E_actual = 2                                                │   │
│  │     E_stored = 2 + 127 = 129 = 10000001₂                       │   │
│  │                                                                  │   │
│  │  5. Tentukan Mantissa (buang leading 1)                        │   │
│  │     1.1011 → 10110000000000000000000 (23 bit)                  │   │
│  │                                                                  │   │
│  │  6. Gabungkan                                                   │   │
│  │     S = 1                                                       │   │
│  │     E = 10000001                                                │   │
│  │     M = 10110000000000000000000                                 │   │
│  │                                                                  │   │
│  │     Hasil: 1 10000001 10110000000000000000000                  │   │
│  │           = C0D80000₁₆                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Nilai Khusus IEEE 754

```
NILAI KHUSUS FLOATING POINT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Exponent   │  Mantissa  │  Nilai                             │    │
│  │  ───────────┼────────────┼───────────────────────────────────  │    │
│  │  00000000   │  0         │  Zero (±0)                         │    │
│  │  00000000   │  ≠ 0       │  Denormalized numbers              │    │
│  │  00000001   │  any       │  Normalized numbers                │    │
│  │  to         │            │  (nilai normal)                    │    │
│  │  11111110   │            │                                    │    │
│  │  11111111   │  0         │  Infinity (±∞)                     │    │
│  │  11111111   │  ≠ 0       │  NaN (Not a Number)                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  CONTOH:                                                                │
│  • +0 = 0 00000000 00000000000000000000000                             │
│  • -0 = 1 00000000 00000000000000000000000                             │
│  • +∞ = 0 11111111 00000000000000000000000                             │
│  • -∞ = 1 11111111 00000000000000000000000                             │
│  • NaN = x 11111111 non-zero                                           │
│                                                                         │
│  KAPAN NaN MUNCUL?                                                      │
│  • 0 / 0                                                               │
│  • ∞ - ∞                                                               │
│  • ∞ × 0                                                               │
│  • √(-1)                                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Representasi Karakter

```
ASCII DAN UNICODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ASCII (American Standard Code for Information Interchange)            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • 7-bit encoding (128 karakter)                               │   │
│  │  • 0-31: Control characters                                    │   │
│  │  • 32-126: Printable characters                                │   │
│  │  • 127: DEL                                                    │   │
│  │                                                                  │   │
│  │  TABEL ASCII (sebagian):                                       │   │
│  │  ┌───────┬─────┬─────┬───────┬─────┬─────┐                    │   │
│  │  │ Char  │ Dec │ Hex │ Char  │ Dec │ Hex │                    │   │
│  │  │ ──────┼─────┼─────┼───────┼─────┼──── │                    │   │
│  │  │ Space │  32 │  20 │   @   │  64 │  40 │                    │   │
│  │  │   0   │  48 │  30 │   A   │  65 │  41 │                    │   │
│  │  │   9   │  57 │  39 │   Z   │  90 │  5A │                    │   │
│  │  │   a   │  97 │  61 │   z   │ 122 │  7A │                    │   │
│  │  └───────┴─────┴─────┴───────┴─────┴─────┘                    │   │
│  │                                                                  │   │
│  │  Tips: 'a' - 'A' = 32 (perbedaan huruf besar-kecil)           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNICODE                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mendukung hampir semua bahasa di dunia                      │   │
│  │  • Code points: U+0000 sampai U+10FFFF                        │   │
│  │  • Lebih dari 140,000 karakter                                 │   │
│  │                                                                  │   │
│  │  ENCODING:                                                      │   │
│  │  • UTF-8: Variable length (1-4 bytes), backward compatible    │   │
│  │  • UTF-16: 2 atau 4 bytes                                     │   │
│  │  • UTF-32: Fixed 4 bytes                                      │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • € (Euro)  = U+20AC                                         │   │
│  │  • 中 (China) = U+4E2D                                         │   │
│  │  • 😀        = U+1F600                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNSIGNED INTEGER:                                                      │
│  • Range: 0 to 2ⁿ - 1                                                  │
│                                                                         │
│  SIGNED INTEGER:                                                        │
│  • Sign-Magnitude: MSB = tanda, masalah: 2 representasi 0             │
│  • One's Complement: flip bits, masalah: 2 representasi 0             │
│  • Two's Complement: flip bits + 1, PALING UMUM DIGUNAKAN             │
│    Range: -2ⁿ⁻¹ to 2ⁿ⁻¹ - 1                                           │
│                                                                         │
│  FLOATING POINT (IEEE 754):                                             │
│  • Single (32-bit): 1 sign, 8 exp, 23 mantissa                        │
│  • Double (64-bit): 1 sign, 11 exp, 52 mantissa                       │
│  • Nilai khusus: 0, ∞, NaN                                             │
│                                                                         │
│  KARAKTER:                                                              │
│  • ASCII: 7-bit, 128 karakter (bahasa Inggris)                        │
│  • Unicode: mendukung semua bahasa                                     │
│  • UTF-8: encoding paling umum                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Konversi ke two's complement 8-bit:
   a) -45    b) -100    c) -1

2. Konversi two's complement ke desimal:
   a) 10110101    b) 11111111    c) 10000000

3. Konversi ke IEEE 754 single precision:
   a) 12.5    b) -0.125

4. Apa hasil operasi berikut dalam 8-bit two's complement?
   a) 01010101 + 10101011
   b) 00110011 - 01010101

5. Konversi "Hello" ke ASCII (desimal dan heksadesimal)
```

---

## 12. Referensi

1. Stallings - Computer Organization and Architecture
2. IEEE 754 Standard - https://ieeexplore.ieee.org/

---

## 13. Topik Selanjutnya

**CPU dan ALU**
- Arsitektur CPU detail
- Operasi ALU
- Register dan flag
- Desain adder dan subtractor
