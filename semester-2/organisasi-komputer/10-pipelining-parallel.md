# Pipelining dan Parallel Processing
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** pipelining, hazard, superscalar, out-of-order, parallel, speedup

---

## 1. Pendahuluan

```
PIPELINING - KONSEP DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ANALOGI: Laundry Pipeline                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TANPA PIPELINE (Sequential):                                   │   │
│  │  Beban 1: [Cuci]→[Kering]→[Lipat]→[Simpan]                     │   │
│  │  Beban 2:                         [Cuci]→[Kering]→[Lipat]→...  │   │
│  │  Total: 8 jam untuk 2 beban                                     │   │
│  │                                                                  │   │
│  │  DENGAN PIPELINE (Overlapped):                                  │   │
│  │  Beban 1: [Cuci]→[Kering]→[Lipat]→[Simpan]                     │   │
│  │  Beban 2:       [Cuci]→[Kering]→[Lipat]→[Simpan]               │   │
│  │  Beban 3:             [Cuci]→[Kering]→[Lipat]→[Simpan]         │   │
│  │  Total: 6 jam untuk 3 beban!                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PIPELINING:                                                     │
│  • Meningkatkan throughput (instruksi per detik)                      │
│  • Bukan mengurangi latency per instruksi                             │
│  • Overlap eksekusi beberapa instruksi                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Instruction Pipeline

```
CLASSIC 5-STAGE PIPELINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  5 STAGES:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  IF    │ Instruction Fetch  │ Ambil instruksi dari memory      │   │
│  │  ID    │ Instruction Decode │ Decode dan baca register         │   │
│  │  EX    │ Execute            │ ALU operation                    │   │
│  │  MEM   │ Memory Access      │ Load/Store dari/ke memory       │   │
│  │  WB    │ Write Back         │ Tulis hasil ke register         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PIPELINE DIAGRAM:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Clock:    1     2     3     4     5     6     7     8         │   │
│  │  ──────────────────────────────────────────────────────         │   │
│  │  Instr 1: IF    ID    EX   MEM   WB                            │   │
│  │  Instr 2:       IF    ID    EX   MEM   WB                      │   │
│  │  Instr 3:             IF    ID    EX   MEM   WB                │   │
│  │  Instr 4:                   IF    ID    EX   MEM   WB          │   │
│  │                                                                  │   │
│  │  Tanpa pipeline: 4 instr × 5 cycles = 20 cycles                │   │
│  │  Dengan pipeline: 5 + 3 = 8 cycles                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SPEEDUP IDEAL = Jumlah stages = 5x                                    │
│  (dalam praktik lebih rendah karena hazards)                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pipeline Hazards

```
PIPELINE HAZARDS - HAMBATAN PIPELINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  3 JENIS HAZARDS:                                                       │
│                                                                         │
│  1. STRUCTURAL HAZARD                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Konflik penggunaan resource                                 │   │
│  │  • Contoh: 2 instruksi butuh memory di cycle yang sama        │   │
│  │  • Solusi: Duplicate resources, separate I-cache dan D-cache  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DATA HAZARD                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dependensi data antar instruksi                             │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  ADD R1, R2, R3    ; R1 = R2 + R3                              │   │
│  │  SUB R4, R1, R5    ; butuh R1, tapi belum selesai!            │   │
│  │                                                                  │   │
│  │  Jenis:                                                         │   │
│  │  • RAW (Read After Write) - paling umum                       │   │
│  │  • WAR (Write After Read)                                      │   │
│  │  • WAW (Write After Write)                                     │   │
│  │                                                                  │   │
│  │  Solusi:                                                        │   │
│  │  • Stall (bubble) - insert NOP                                │   │
│  │  • Forwarding/Bypassing - langsung teruskan hasil             │   │
│  │  • Reordering - compiler reorder instruksi                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. CONTROL HAZARD (Branch Hazard)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Karena branch instruction                                   │   │
│  │  • Tidak tahu instruksi mana yang dieksekusi selanjutnya      │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  BEQ R1, R2, LABEL ; jika R1=R2, jump ke LABEL                │   │
│  │  ADD R3, R4, R5    ; eksekusi ini atau tidak?                 │   │
│  │                                                                  │   │
│  │  Solusi:                                                        │   │
│  │  • Stall - tunggu branch resolved                             │   │
│  │  • Branch prediction - tebak arah branch                      │   │
│  │  • Delayed branch - eksekusi instruksi setelah branch         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Data Forwarding

```
FORWARDING (BYPASSING)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ADD R1, R2, R3    ; R1 tersedia setelah WB (cycle 5)         │   │
│  │  SUB R4, R1, R5    ; butuh R1 di ID (cycle 3)                 │   │
│  │                                                                  │   │
│  │  Clock:  1     2     3     4     5                              │   │
│  │  ADD:   IF    ID    EX   MEM   WB  ← R1 ready                  │   │
│  │  SUB:         IF    ID↯  ← butuh R1, belum ada!               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI FORWARDING:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hasil dari EX stage langsung diteruskan ke input EX           │   │
│  │  tanpa menunggu WB                                              │   │
│  │                                                                  │   │
│  │  Clock:  1     2     3     4     5                              │   │
│  │  ADD:   IF    ID    EX   MEM   WB                              │   │
│  │                     ↓                                           │   │
│  │  SUB:         IF    ID    EX   MEM   WB                        │   │
│  │                     (forward R1)                                │   │
│  │                                                                  │   │
│  │  Tidak perlu stall!                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Branch Prediction

```
BRANCH PREDICTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STATIC PREDICTION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Always predict taken                                        │   │
│  │  • Always predict not-taken                                    │   │
│  │  • Backward taken, forward not-taken (loops)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DYNAMIC PREDICTION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1-BIT PREDICTOR:                                              │   │
│  │  • Remember last outcome                                       │   │
│  │  • Predict same as last time                                  │   │
│  │                                                                  │   │
│  │  2-BIT PREDICTOR (Saturating Counter):                        │   │
│  │  ┌────────────────────────────────────────────────────────┐   │   │
│  │  │                                                         │   │   │
│  │  │  ┌────────┐  taken  ┌────────┐                        │   │   │
│  │  │  │ Strong │ ───────►│ Strong │                        │   │   │
│  │  │  │ Not-T  │◄─────── │ Taken  │                        │   │   │
│  │  │  └───┬────┘ not-T   └────┬───┘                        │   │   │
│  │  │      │                   │                             │   │   │
│  │  │  not │ taken        not │ taken                       │   │   │
│  │  │      ▼                   ▼                             │   │   │
│  │  │  ┌────────┐  taken  ┌────────┐                        │   │   │
│  │  │  │  Weak  │ ───────►│  Weak  │                        │   │   │
│  │  │  │ Not-T  │◄─────── │ Taken  │                        │   │   │
│  │  │  └────────┘ not-T   └────────┘                        │   │   │
│  │  │                                                         │   │   │
│  │  └────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  Modern CPUs: 90-99% accuracy                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Superscalar Execution

```
SUPERSCALAR - MULTIPLE ISSUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Issue lebih dari 1 instruksi per cycle                             │
│  • Multiple pipelines                                                  │
│  • Parallel execution                                                  │
│                                                                         │
│  STRUKTUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              Instruction Fetch (2+ instr)               │   │   │
│  │  └───────────────────────┬─────────────────────────────────┘   │   │
│  │                          │                                     │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              Instruction Decode + Issue                 │   │   │
│  │  └───────────────────────┬─────────────────────────────────┘   │   │
│  │            ┌─────────────┼─────────────┐                       │   │
│  │            ▼             ▼             ▼                       │   │
│  │       ┌────────┐   ┌────────┐   ┌────────┐                    │   │
│  │       │  ALU1  │   │  ALU2  │   │  FPU   │                    │   │
│  │       └────────┘   └────────┘   └────────┘                    │   │
│  │            │             │             │                       │   │
│  │            └─────────────┼─────────────┘                       │   │
│  │                          ▼                                     │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    Write Back                           │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IPC (Instructions Per Cycle) > 1                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Out-of-Order Execution

```
OUT-OF-ORDER EXECUTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Eksekusi instruksi tidak sesuai urutan program                     │
│  • Manfaatkan idle functional units                                   │
│  • Hasil tetap commit in-order                                        │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Program Order:           Execution Order:                     │   │
│  │  1. LOAD R1, [A]         1. LOAD R1, [A]   (cache miss, slow) │   │
│  │  2. ADD R2, R1, #1       3. MUL R4, R5, R6 (tidak depend R1)  │   │
│  │  3. MUL R4, R5, R6       4. SUB R7, R8, R9 (tidak depend R1)  │   │
│  │  4. SUB R7, R8, R9       2. ADD R2, R1, #1 (setelah R1 ready) │   │
│  │                                                                  │   │
│  │  → Tidak idle saat menunggu LOAD selesai!                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN:                                                              │
│  • Reservation Stations: queue untuk instruksi                        │
│  • Reorder Buffer (ROB): menjaga urutan commit                       │
│  • Register Renaming: menghilangkan false dependencies               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Parallel Processing

```
PARALLEL PROCESSING LEVELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LEVEL PARALELISME:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BIT-LEVEL:                                                 │   │
│  │     • 8-bit → 16-bit → 32-bit → 64-bit                        │   │
│  │     • Proses lebih banyak bit sekaligus                       │   │
│  │                                                                  │   │
│  │  2. INSTRUCTION-LEVEL (ILP):                                   │   │
│  │     • Pipelining, superscalar                                 │   │
│  │     • Eksekusi beberapa instruksi sekaligus                   │   │
│  │                                                                  │   │
│  │  3. DATA-LEVEL (DLP):                                          │   │
│  │     • SIMD, vector processing                                 │   │
│  │     • Proses banyak data dengan satu instruksi               │   │
│  │                                                                  │   │
│  │  4. THREAD-LEVEL (TLP):                                        │   │
│  │     • Multicore, multithreading                               │   │
│  │     • Eksekusi beberapa threads sekaligus                     │   │
│  │                                                                  │   │
│  │  5. REQUEST-LEVEL:                                              │   │
│  │     • Server clusters                                         │   │
│  │     • Proses banyak request independen                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AMDAHL'S LAW:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Speedup = 1 / ((1-P) + P/N)                                   │   │
│  │                                                                  │   │
│  │  P = fraction parallelizable                                   │   │
│  │  N = number of processors                                      │   │
│  │                                                                  │   │
│  │  Contoh: P = 0.9, N = 10                                       │   │
│  │  Speedup = 1 / (0.1 + 0.09) = 5.26x (bukan 10x!)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PIPELINING:                                                            │
│  • Overlap execution of multiple instructions                         │
│  • Meningkatkan throughput, bukan latency                             │
│  • Classic 5-stage: IF, ID, EX, MEM, WB                               │
│                                                                         │
│  HAZARDS:                                                               │
│  • Structural: resource conflict                                      │
│  • Data: RAW, WAR, WAW dependencies                                   │
│  • Control: branch instructions                                       │
│                                                                         │
│  SOLUSI:                                                                │
│  • Forwarding: bypass hasil langsung                                  │
│  • Branch Prediction: tebak arah branch                               │
│  • Stalling: insert bubbles (last resort)                            │
│                                                                         │
│  ADVANCED:                                                              │
│  • Superscalar: multiple issue per cycle                              │
│  • Out-of-Order: eksekusi tidak berurutan                             │
│                                                                         │
│  PARALLEL LEVELS:                                                       │
│  • Bit → Instruction → Data → Thread → Request                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Gambarkan pipeline diagram untuk 5 instruksi dengan 
   5-stage pipeline!

2. Jelaskan 3 jenis hazards dan solusinya!

3. Apa itu forwarding? Berikan contoh!

4. Jelaskan cara kerja 2-bit branch predictor!

5. Hitung speedup menggunakan Amdahl's Law jika 
   P = 0.8 dan N = 4!

6. Bandingkan in-order vs out-of-order execution!
```

---

## 11. Referensi

1. Hennessy & Patterson - Computer Architecture
2. Stallings - Computer Organization and Architecture

---

## 12. Penutup

```
SELAMAT!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Anda telah menyelesaikan mata kuliah                                  │
│  ORGANISASI DAN ARSITEKTUR KOMPUTER!                                   │
│                                                                         │
│  TOPIK YANG TELAH DIPELAJARI:                                          │
│  ✓ Pengantar Organisasi Komputer                                      │
│  ✓ Sistem Bilangan dan Konversi                                       │
│  ✓ Representasi Data                                                  │
│  ✓ CPU dan ALU                                                        │
│  ✓ Instruksi Mesin                                                    │
│  ✓ Sistem Memori                                                      │
│  ✓ Cache Memory                                                       │
│  ✓ Input/Output System                                                │
│  ✓ Arsitektur Modern                                                  │
│  ✓ Pipelining dan Parallel Processing                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
