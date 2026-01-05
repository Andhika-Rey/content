# Instruksi Mesin
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** instruction, opcode, operand, addressing mode, RISC, CISC, assembly

---

## 1. Pendahuluan

```
INSTRUKSI MESIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU INSTRUKSI MESIN?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Perintah dasar yang dipahami CPU                            │   │
│  │  • Dalam bentuk biner (0 dan 1)                                │   │
│  │  • Setiap CPU memiliki instruction set sendiri                 │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  Assembly:  ADD R1, R2, R3   (R1 = R2 + R3)                   │   │
│  │  Machine:   0001 0001 0010 0011  (dalam biner)                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TINGKATAN BAHASA:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  High-Level:    x = a + b;                                     │   │
│  │       ↓ (Compiler)                                              │   │
│  │  Assembly:      LOAD R1, a                                     │   │
│  │                 LOAD R2, b                                     │   │
│  │                 ADD R3, R1, R2                                 │   │
│  │                 STORE R3, x                                    │   │
│  │       ↓ (Assembler)                                             │   │
│  │  Machine Code:  0010 0001 ...                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Format Instruksi

```
FORMAT INSTRUKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN INSTRUKSI:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────┬──────────────────────────────────────────┐   │   │
│  │  │    OPCODE    │            OPERAND(S)                    │   │   │
│  │  └──────────────┴──────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  OPCODE (Operation Code):                                      │   │
│  │  • Menentukan operasi yang dilakukan                          │   │
│  │  • ADD, SUB, LOAD, STORE, JUMP, dll                          │   │
│  │                                                                  │   │
│  │  OPERAND:                                                       │   │
│  │  • Data atau alamat yang dioperasikan                         │   │
│  │  • Bisa 0, 1, 2, atau 3 operand                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS FORMAT BERDASARKAN JUMLAH OPERAND:                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  3-ADDRESS:  ADD R1, R2, R3    ; R1 = R2 + R3                 │   │
│  │              ┌────────┬────┬────┬────┐                         │   │
│  │              │ OPCODE │ R1 │ R2 │ R3 │                         │   │
│  │              └────────┴────┴────┴────┘                         │   │
│  │                                                                  │   │
│  │  2-ADDRESS:  ADD R1, R2        ; R1 = R1 + R2                 │   │
│  │              ┌────────┬────┬────┐                              │   │
│  │              │ OPCODE │ R1 │ R2 │                              │   │
│  │              └────────┴────┴────┘                              │   │
│  │                                                                  │   │
│  │  1-ADDRESS:  ADD R1            ; ACC = ACC + R1               │   │
│  │              ┌────────┬────┐                                   │   │
│  │              │ OPCODE │ R1 │                                   │   │
│  │              └────────┴────┘                                   │   │
│  │                                                                  │   │
│  │  0-ADDRESS:  ADD               ; Stack based                  │   │
│  │              ┌────────┐                                        │   │
│  │              │ OPCODE │                                        │   │
│  │              └────────┘                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis Instruksi

```
KLASIFIKASI INSTRUKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DATA TRANSFER                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LOAD   : Memori → Register                                    │   │
│  │  STORE  : Register → Memori                                    │   │
│  │  MOVE   : Register → Register                                  │   │
│  │  PUSH   : Register → Stack                                     │   │
│  │  POP    : Stack → Register                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. ARITHMETIC                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ADD    : Penjumlahan                                          │   │
│  │  SUB    : Pengurangan                                          │   │
│  │  MUL    : Perkalian                                            │   │
│  │  DIV    : Pembagian                                            │   │
│  │  INC    : Increment (+1)                                       │   │
│  │  DEC    : Decrement (-1)                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. LOGICAL                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  AND    : Logical AND                                          │   │
│  │  OR     : Logical OR                                           │   │
│  │  XOR    : Exclusive OR                                         │   │
│  │  NOT    : Complement                                           │   │
│  │  SHL    : Shift Left                                           │   │
│  │  SHR    : Shift Right                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. CONTROL TRANSFER                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  JMP    : Jump (unconditional)                                 │   │
│  │  JZ/JE  : Jump if Zero/Equal                                   │   │
│  │  JNZ/JNE: Jump if Not Zero/Not Equal                          │   │
│  │  JG/JL  : Jump if Greater/Less                                │   │
│  │  CALL   : Call subroutine                                      │   │
│  │  RET    : Return from subroutine                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. INPUT/OUTPUT                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  IN     : Input dari port                                      │   │
│  │  OUT    : Output ke port                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Addressing Modes

```
MODE PENGALAMATAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. IMMEDIATE ADDRESSING                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Data langsung dalam instruksi                                 │   │
│  │  MOV R1, #5      ; R1 = 5                                     │   │
│  │  ┌────────┬────┬─────┐                                         │   │
│  │  │ OPCODE │ R1 │  5  │                                         │   │
│  │  └────────┴────┴─────┘                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. REGISTER ADDRESSING                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Operand dalam register                                        │   │
│  │  ADD R1, R2      ; R1 = R1 + R2                               │   │
│  │  ┌────────┬────┬────┐                                          │   │
│  │  │ OPCODE │ R1 │ R2 │                                          │   │
│  │  └────────┴────┴────┘                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DIRECT ADDRESSING                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Alamat memori langsung dalam instruksi                        │   │
│  │  LOAD R1, [1000] ; R1 = Memory[1000]                          │   │
│  │  ┌────────┬────┬──────┐                                        │   │
│  │  │ OPCODE │ R1 │ 1000 │                                        │   │
│  │  └────────┴────┴──────┘                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. INDIRECT ADDRESSING                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Register berisi alamat memori                                 │   │
│  │  LOAD R1, [R2]   ; R1 = Memory[R2]                            │   │
│  │  Contoh: R2=1000 → R1 = Memory[1000]                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. INDEXED ADDRESSING                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Base + Offset                                                  │   │
│  │  LOAD R1, [R2+10] ; R1 = Memory[R2 + 10]                      │   │
│  │  Berguna untuk array                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  6. BASE-INDEXED ADDRESSING                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Base + Index + Offset                                         │   │
│  │  LOAD R1, [R2+R3+5]  ; R1 = Memory[R2 + R3 + 5]               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. RISC vs CISC

```
ARSITEKTUR INSTRUCTION SET

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CISC (Complex Instruction Set Computer)                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Banyak instruksi (ratusan)                                  │   │
│  │  • Instruksi kompleks, multi-cycle                             │   │
│  │  • Panjang instruksi bervariasi                                │   │
│  │  • Banyak addressing modes                                     │   │
│  │  • Microprogrammed control                                     │   │
│  │                                                                  │   │
│  │  Contoh: Intel x86, AMD x86-64                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RISC (Reduced Instruction Set Computer)                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Sedikit instruksi (sekitar 100)                            │   │
│  │  • Instruksi sederhana, single cycle                          │   │
│  │  • Panjang instruksi tetap                                    │   │
│  │  • Sedikit addressing modes                                    │   │
│  │  • Hardwired control                                           │   │
│  │  • Load/Store architecture                                     │   │
│  │                                                                  │   │
│  │  Contoh: ARM, MIPS, RISC-V                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek           │   CISC          │   RISC                   │    │
│  │  ────────────────┼─────────────────┼──────────────────────────│    │
│  │  Jumlah instruksi│   Banyak        │   Sedikit                │    │
│  │  Kompleksitas    │   Tinggi        │   Rendah                 │    │
│  │  Cycles/instruksi│   Multiple      │   Single (idealnya)      │    │
│  │  Panjang instruksi│  Bervariasi    │   Tetap                  │    │
│  │  Register        │   Sedikit       │   Banyak                 │    │
│  │  Memory access   │   Semua instr   │   Load/Store only        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh Assembly

```
CONTOH PROGRAM ASSEMBLY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Penjumlahan sederhana (C = A + B)                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ; Bahasa C: c = a + b;                                        │   │
│  │                                                                  │   │
│  │  LOAD  R1, [A]     ; R1 = Memory[A]                           │   │
│  │  LOAD  R2, [B]     ; R2 = Memory[B]                           │   │
│  │  ADD   R3, R1, R2  ; R3 = R1 + R2                             │   │
│  │  STORE R3, [C]     ; Memory[C] = R3                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Kondisional (if-else)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ; Bahasa C: if (a > b) max = a; else max = b;                 │   │
│  │                                                                  │   │
│  │  LOAD  R1, [A]                                                 │   │
│  │  LOAD  R2, [B]                                                 │   │
│  │  CMP   R1, R2      ; Compare R1 and R2                        │   │
│  │  JLE   ELSE        ; Jump if R1 <= R2                         │   │
│  │  STORE R1, [MAX]   ; max = a                                  │   │
│  │  JMP   END                                                     │   │
│  │  ELSE:                                                          │   │
│  │  STORE R2, [MAX]   ; max = b                                  │   │
│  │  END:                                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Loop (for)                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ; Bahasa C: for(i=0; i<10; i++) sum += arr[i];               │   │
│  │                                                                  │   │
│  │  MOV   R1, #0      ; i = 0                                    │   │
│  │  MOV   R2, #0      ; sum = 0                                  │   │
│  │  MOV   R3, #ARR    ; R3 = base address of arr                 │   │
│  │  LOOP:                                                          │   │
│  │  CMP   R1, #10     ; compare i with 10                        │   │
│  │  JGE   END         ; if i >= 10, exit loop                    │   │
│  │  LOAD  R4, [R3+R1] ; R4 = arr[i]                              │   │
│  │  ADD   R2, R2, R4  ; sum += arr[i]                            │   │
│  │  INC   R1          ; i++                                       │   │
│  │  JMP   LOOP                                                    │   │
│  │  END:                                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Subroutine dan Stack

```
SUBROUTINE DAN STACK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STACK - LIFO (Last In First Out)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     ┌──────────┐                                                │   │
│  │     │          │  ← TOP (SP points here)                       │   │
│  │     ├──────────┤                                                │   │
│  │     │   Data   │                                                │   │
│  │     ├──────────┤                                                │   │
│  │     │   Data   │                                                │   │
│  │     ├──────────┤                                                │   │
│  │     │   ...    │                                                │   │
│  │     └──────────┘                                                │   │
│  │                                                                  │   │
│  │  PUSH: SP = SP - 1; Memory[SP] = data                         │   │
│  │  POP:  data = Memory[SP]; SP = SP + 1                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMANGGIL SUBROUTINE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ; Main program                                                 │   │
│  │  ...                                                            │   │
│  │  CALL MULTIPLY    ; Push return address, jump to MULTIPLY     │   │
│  │  ...              ; Return here after RET                      │   │
│  │                                                                  │   │
│  │  ; Subroutine                                                   │   │
│  │  MULTIPLY:                                                      │   │
│  │  PUSH R1          ; Save registers                             │   │
│  │  PUSH R2                                                        │   │
│  │  ...              ; Do multiplication                          │   │
│  │  POP  R2          ; Restore registers                          │   │
│  │  POP  R1                                                        │   │
│  │  RET              ; Pop return address, jump back             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT INSTRUKSI:                                                      │
│  • OPCODE + OPERAND(s)                                                 │
│  • 0, 1, 2, atau 3 address format                                      │
│                                                                         │
│  JENIS INSTRUKSI:                                                       │
│  • Data Transfer: LOAD, STORE, MOVE, PUSH, POP                        │
│  • Arithmetic: ADD, SUB, MUL, DIV, INC, DEC                           │
│  • Logical: AND, OR, XOR, NOT, SHIFT                                  │
│  • Control: JMP, Jcc, CALL, RET                                       │
│                                                                         │
│  ADDRESSING MODES:                                                      │
│  • Immediate, Register, Direct, Indirect, Indexed                     │
│                                                                         │
│  RISC vs CISC:                                                          │
│  • RISC: simple, fixed length, load/store                             │
│  • CISC: complex, variable length, memory-to-memory                   │
│                                                                         │
│  STACK:                                                                 │
│  • LIFO untuk subroutine calls dan local variables                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

1. Jelaskan perbedaan addressing mode: immediate, direct, indirect!

2. Tulis assembly untuk: d = (a + b) * c

3. Bandingkan RISC dan CISC dalam 5 aspek!

4. Tulis assembly untuk loop yang menjumlahkan 1 sampai N!

5. Jelaskan mekanisme CALL dan RET dengan stack!
```

---

## 10. Referensi

1. Stallings - Computer Organization and Architecture
2. Patterson & Hennessy - Computer Organization and Design

---

## 11. Topik Selanjutnya

**Sistem Memori**
- Hierarki memori
- ROM dan RAM
- Memory timing
- Memory organization
