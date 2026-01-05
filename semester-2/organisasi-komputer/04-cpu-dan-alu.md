# CPU dan ALU
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** CPU, ALU, register, instruction cycle, fetch, decode, execute, adder, flags

---

## 1. Pendahuluan

```
CPU - CENTRAL PROCESSING UNIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CPU = "OTAK" KOMPUTER                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Fungsi Utama:                                                  │   │
│  │  1. Fetch: Mengambil instruksi dari memori                     │   │
│  │  2. Decode: Menginterpretasi instruksi                         │   │
│  │  3. Execute: Menjalankan operasi                               │   │
│  │  4. Store: Menyimpan hasil                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN UTAMA CPU:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                         CPU                             │   │   │
│  │  │  ┌───────────────┐     ┌───────────────┐               │   │   │
│  │  │  │  Control Unit │     │      ALU      │               │   │   │
│  │  │  │   (CU)        │     │  Arithmetic   │               │   │   │
│  │  │  │               │     │  Logic Unit   │               │   │   │
│  │  │  └───────────────┘     └───────────────┘               │   │   │
│  │  │                                                         │   │   │
│  │  │  ┌─────────────────────────────────────────────────┐   │   │   │
│  │  │  │              REGISTERS                          │   │   │   │
│  │  │  │  PC  IR  MAR  MDR  ACC  GPR1  GPR2  FLAGS      │   │   │   │
│  │  │  └─────────────────────────────────────────────────┘   │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Register

```
REGISTER - PENYIMPANAN TERCEPAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS REGISTER:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  REGISTER KHUSUS:                                              │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  PC  (Program Counter)                                 │    │   │
│  │  │  • Alamat instruksi BERIKUTNYA                        │    │   │
│  │  │  • Auto-increment setelah fetch                       │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  IR  (Instruction Register)                            │    │   │
│  │  │  • Menyimpan instruksi yang SEDANG dieksekusi         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  MAR (Memory Address Register)                         │    │   │
│  │  │  • Alamat memori yang akan diakses                    │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  MDR/MBR (Memory Data/Buffer Register)                 │    │   │
│  │  │  • Data yang dibaca dari/ditulis ke memori            │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  ACC (Accumulator)                                     │    │   │
│  │  │  • Menyimpan hasil operasi ALU                        │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  SP  (Stack Pointer)                                   │    │   │
│  │  │  • Menunjuk top of stack                              │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  FLAGS/PSW (Program Status Word)                       │    │   │
│  │  │  • Status hasil operasi (Zero, Carry, Sign, Overflow) │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  GENERAL PURPOSE REGISTER (GPR):                               │   │
│  │  • R0, R1, R2, ... atau EAX, EBX, ECX, EDX (x86)              │   │
│  │  • Menyimpan data sementara untuk operasi                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Instruction Cycle

```
SIKLUS INSTRUKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SIKLUS DASAR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       ┌──────────┐                                              │   │
│  │       │  FETCH   │ ← Ambil instruksi dari memori               │   │
│  │       └────┬─────┘                                              │   │
│  │            │                                                     │   │
│  │            ▼                                                     │   │
│  │       ┌──────────┐                                              │   │
│  │       │  DECODE  │ ← Interpretasi instruksi                    │   │
│  │       └────┬─────┘                                              │   │
│  │            │                                                     │   │
│  │            ▼                                                     │   │
│  │       ┌──────────┐                                              │   │
│  │       │ EXECUTE  │ ← Jalankan operasi                          │   │
│  │       └────┬─────┘                                              │   │
│  │            │                                                     │   │
│  │            ▼                                                     │   │
│  │       ┌──────────┐                                              │   │
│  │       │  STORE   │ ← Simpan hasil (jika perlu)                 │   │
│  │       └────┬─────┘                                              │   │
│  │            │                                                     │   │
│  │            └───────────────────┐                                │   │
│  │                                │                                │   │
│  │       ┌────────────────────────┘                                │   │
│  │       │ (repeat)                                                │   │
│  │       ▼                                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DETAIL LANGKAH:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FETCH:                                                      │   │
│  │     MAR ← PC                                                    │   │
│  │     MDR ← Memory[MAR]                                          │   │
│  │     IR  ← MDR                                                   │   │
│  │     PC  ← PC + 1                                               │   │
│  │                                                                  │   │
│  │  2. DECODE:                                                     │   │
│  │     Control Unit menganalisis IR                               │   │
│  │     Tentukan operasi dan operand                               │   │
│  │                                                                  │   │
│  │  3. EXECUTE:                                                    │   │
│  │     ALU melakukan operasi                                      │   │
│  │     Contoh: ACC ← ACC + MDR                                    │   │
│  │                                                                  │   │
│  │  4. STORE (Write Back):                                        │   │
│  │     Simpan hasil ke register atau memori                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Control Unit

```
CONTROL UNIT - PENGATUR ALUR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI:                                                                │
│  • Mengatur urutan operasi dalam CPU                                   │
│  • Menghasilkan sinyal kontrol                                         │
│  • Koordinasi antar komponen                                           │
│                                                                         │
│  JENIS IMPLEMENTASI:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. HARDWIRED CONTROL                                          │   │
│  │     • Implementasi dengan logic gates                          │   │
│  │     • Cepat, tapi sulit dimodifikasi                           │   │
│  │     • Digunakan di RISC processors                             │   │
│  │                                                                  │   │
│  │  2. MICROPROGRAMMED CONTROL                                    │   │
│  │     • Instruksi disimpan dalam control memory                  │   │
│  │     • Fleksibel, mudah dimodifikasi                            │   │
│  │     • Lebih lambat dari hardwired                              │   │
│  │     • Digunakan di CISC processors                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SINYAL KONTROL:                                                        │
│  • Read/Write memory                                                   │
│  • Register select                                                     │
│  • ALU operation select                                                │
│  • Data path control                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. ALU - Arithmetic Logic Unit

```
ALU - UNIT ARITMATIKA DAN LOGIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DIAGRAM ALU:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      Input A        Input B                                     │   │
│  │         │              │                                        │   │
│  │         ▼              ▼                                        │   │
│  │    ┌────────────────────────────┐                              │   │
│  │    │                            │                              │   │
│  │    │           ALU              │◄─── Operation Select         │   │
│  │    │                            │     (ADD, SUB, AND, OR...)   │   │
│  │    └────────────────────────────┘                              │   │
│  │         │              │                                        │   │
│  │         ▼              ▼                                        │   │
│  │      Output         Flags                                       │   │
│  │      (Result)       (Z, C, S, O)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI ALU:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ARITMATIKA:           LOGIKA:            SHIFT:               │   │
│  │  • ADD (A + B)         • AND (A ∧ B)      • SHL (shift left)   │   │
│  │  • SUB (A - B)         • OR  (A ∨ B)      • SHR (shift right)  │   │
│  │  • MUL (A × B)         • XOR (A ⊕ B)      • ROL (rotate left)  │   │
│  │  • DIV (A ÷ B)         • NOT (¬A)         • ROR (rotate right) │   │
│  │  • INC (A + 1)                                                  │   │
│  │  • DEC (A - 1)         PERBANDINGAN:                           │   │
│  │  • NEG (-A)            • CMP (compare)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Flags Register

```
FLAGS - STATUS HASIL OPERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FLAGS REGISTER (8-bit example):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬───┬───┬───┬───┬───┬───┐                             │   │
│  │  │ S │ Z │ - │ A │ - │ P │ - │ C │                             │   │
│  │  └───┴───┴───┴───┴───┴───┴───┴───┘                             │   │
│  │   7   6   5   4   3   2   1   0                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLAG UTAMA:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Z (Zero Flag)                                                  │   │
│  │  • Z = 1 jika hasil = 0                                        │   │
│  │  • Contoh: 5 - 5 = 0 → Z = 1                                   │   │
│  │                                                                  │   │
│  │  C (Carry Flag)                                                 │   │
│  │  • C = 1 jika ada carry/borrow dari bit tertinggi             │   │
│  │  • Untuk operasi unsigned                                      │   │
│  │  • Contoh: 255 + 1 = 256 (overflow) → C = 1                   │   │
│  │                                                                  │   │
│  │  S (Sign Flag)                                                  │   │
│  │  • S = 1 jika hasil negatif (MSB = 1)                         │   │
│  │  • Contoh: 3 - 5 = -2 → S = 1                                 │   │
│  │                                                                  │   │
│  │  O/V (Overflow Flag)                                            │   │
│  │  • O = 1 jika signed overflow                                  │   │
│  │  • Contoh: 127 + 1 = -128 (in signed) → O = 1                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENGGUNAAN FLAGS:                                                      │
│  • Conditional jump: JZ (jump if zero), JC (jump if carry)            │
│  • Implementasi IF-ELSE dalam assembly                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Half Adder dan Full Adder

```
RANGKAIAN PENJUMLAH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HALF ADDER (2 input, tidak ada carry-in):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tabel Kebenaran:         Rangkaian:                           │   │
│  │  ┌───┬───┬─────┬───────┐                                       │   │
│  │  │ A │ B │ Sum │ Carry │     A ──┬───► XOR ──► Sum            │   │
│  │  ├───┼───┼─────┼───────┤         │                             │   │
│  │  │ 0 │ 0 │  0  │   0   │     B ──┼───►                         │   │
│  │  │ 0 │ 1 │  1  │   0   │         │                             │   │
│  │  │ 1 │ 0 │  1  │   0   │     A ──┼───► AND ──► Carry          │   │
│  │  │ 1 │ 1 │  0  │   1   │         │                             │   │
│  │  └───┴───┴─────┴───────┘     B ──┘                             │   │
│  │                                                                  │   │
│  │  Rumus: Sum = A XOR B                                          │   │
│  │         Carry = A AND B                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FULL ADDER (3 input, ada carry-in):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tabel Kebenaran:                                              │   │
│  │  ┌───┬───┬────┬─────┬───────┐                                  │   │
│  │  │ A │ B │ Cin│ Sum │ Cout  │                                  │   │
│  │  ├───┼───┼────┼─────┼───────┤                                  │   │
│  │  │ 0 │ 0 │ 0  │  0  │   0   │                                  │   │
│  │  │ 0 │ 0 │ 1  │  1  │   0   │                                  │   │
│  │  │ 0 │ 1 │ 0  │  1  │   0   │                                  │   │
│  │  │ 0 │ 1 │ 1  │  0  │   1   │                                  │   │
│  │  │ 1 │ 0 │ 0  │  1  │   0   │                                  │   │
│  │  │ 1 │ 0 │ 1  │  0  │   1   │                                  │   │
│  │  │ 1 │ 1 │ 0  │  0  │   1   │                                  │   │
│  │  │ 1 │ 1 │ 1  │  1  │   1   │                                  │   │
│  │  └───┴───┴────┴─────┴───────┘                                  │   │
│  │                                                                  │   │
│  │  Rumus: Sum  = A XOR B XOR Cin                                 │   │
│  │         Cout = (A AND B) OR (Cin AND (A XOR B))                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Ripple Carry Adder

```
RIPPLE CARRY ADDER - PENJUMLAH N-BIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  4-BIT RIPPLE CARRY ADDER:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A3  B3    A2  B2    A1  B1    A0  B0                          │   │
│  │   │   │     │   │     │   │     │   │                          │   │
│  │   ▼   ▼     ▼   ▼     ▼   ▼     ▼   ▼                          │   │
│  │  ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐                         │   │
│  │  │ FA  │◄──│ FA  │◄──│ FA  │◄──│ FA  │◄── Cin (0)             │   │
│  │  └──┬──┘   └──┬──┘   └──┬──┘   └──┬──┘                         │   │
│  │     │         │         │         │                             │   │
│  │    Cout      S3        S2        S1        S0                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  • Carry mengalir dari kanan ke kiri (ripple)                         │
│  • Delay = n × delay_full_adder                                       │
│  • Sederhana tapi lambat untuk n besar                                │
│                                                                         │
│  CONTOH: A = 0101 (5), B = 0011 (3), Cin = 0                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Bit 0: 1 + 1 + 0 = 10 → S0=0, C1=1                            │   │
│  │  Bit 1: 0 + 1 + 1 = 10 → S1=0, C2=1                            │   │
│  │  Bit 2: 1 + 0 + 1 = 10 → S2=0, C3=1                            │   │
│  │  Bit 3: 0 + 0 + 1 = 01 → S3=1, Cout=0                          │   │
│  │                                                                  │   │
│  │  Hasil: 1000 (8) = 5 + 3 ✓                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Subtractor

```
PENGURANGAN DENGAN ADDER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP: A - B = A + (-B) = A + (NOT B + 1)                            │
│                                                                         │
│  ADDER/SUBTRACTOR:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        A       B                                                │   │
│  │        │       │                                                │   │
│  │        │       ├──► XOR ◄─── SUB (0=add, 1=sub)                │   │
│  │        │       │                                                │   │
│  │        ▼       ▼                                                │   │
│  │    ┌───────────────┐                                            │   │
│  │    │    ADDER      │◄─── SUB (sebagai Cin)                     │   │
│  │    └───────────────┘                                            │   │
│  │           │                                                     │   │
│  │           ▼                                                     │   │
│  │        RESULT                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODE OPERASI:                                                          │
│  • SUB = 0: A + B (penjumlahan normal)                                │
│  • SUB = 1: A + (B XOR 1111) + 1 = A + NOT(B) + 1 = A - B             │
│                                                                         │
│  CONTOH: 7 - 3 (4-bit)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  A = 0111 (7)                                                   │   │
│  │  B = 0011 (3)                                                   │   │
│  │  NOT(B) = 1100                                                  │   │
│  │  NOT(B) + 1 = 1101 (-3 in two's complement)                    │   │
│  │                                                                  │   │
│  │  0111 + 1101 = 10100 → abaikan carry → 0100 (4) ✓              │   │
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
│  CPU COMPONENTS:                                                        │
│  • Control Unit: mengatur alur eksekusi                               │
│  • ALU: operasi aritmatika dan logika                                 │
│  • Registers: penyimpanan tercepat                                     │
│                                                                         │
│  REGISTER PENTING:                                                      │
│  • PC: alamat instruksi berikutnya                                    │
│  • IR: instruksi yang sedang dieksekusi                               │
│  • MAR/MDR: interface ke memori                                       │
│  • FLAGS: status operasi                                               │
│                                                                         │
│  INSTRUCTION CYCLE:                                                     │
│  • Fetch → Decode → Execute → Store                                   │
│                                                                         │
│  ALU OPERATIONS:                                                        │
│  • Aritmatika: ADD, SUB, MUL, DIV                                     │
│  • Logika: AND, OR, XOR, NOT                                          │
│  • Shift/Rotate                                                        │
│                                                                         │
│  FLAGS:                                                                 │
│  • Z (Zero), C (Carry), S (Sign), O (Overflow)                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan fungsi dari register PC, IR, MAR, MDR!

2. Gambarkan dan jelaskan siklus instruksi!

3. Rancang half adder dan full adder, lengkapi dengan 
   tabel kebenaran!

4. Hitung 5 + 3 menggunakan 4-bit ripple carry adder!

5. Bagaimana cara melakukan pengurangan menggunakan adder?
   Hitung 12 - 7 menggunakan metode ini!
```

---

## 12. Referensi

1. Stallings - Computer Organization and Architecture
2. Mano - Digital Design

---

## 13. Topik Selanjutnya

**Instruksi Mesin**
- Format instruksi
- Addressing modes
- Instruction set (RISC vs CISC)
- Assembly language
