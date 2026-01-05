# Pengantar Organisasi Komputer
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Beginner
**Keywords:** computer organization, architecture, CPU, memory, I/O, bus, Von Neumann

---

## 1. Pendahuluan

```
APA ITU KOMPUTER?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Komputer adalah perangkat elektronik yang dapat menerima input,        │
│  memproses data sesuai instruksi, menyimpan data, dan menghasilkan     │
│  output.                                                                │
│                                                                         │
│  KARAKTERISTIK KOMPUTER:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Speed (Kecepatan)                                          │   │
│  │     • Jutaan operasi per detik                                 │   │
│  │     • Diukur dalam Hz, MIPS, FLOPS                            │   │
│  │                                                                  │   │
│  │  2. Accuracy (Akurasi)                                         │   │
│  │     • Hasil konsisten dan presisi                              │   │
│  │     • Error biasanya dari input manusia                       │   │
│  │                                                                  │   │
│  │  3. Storage (Penyimpanan)                                      │   │
│  │     • Kapasitas besar (GB, TB, PB)                            │   │
│  │     • Akses cepat                                              │   │
│  │                                                                  │   │
│  │  4. Versatility (Serbaguna)                                    │   │
│  │     • Bisa melakukan berbagai tugas                           │   │
│  │     • Bergantung pada program/software                        │   │
│  │                                                                  │   │
│  │  5. Automation (Otomatis)                                      │   │
│  │     • Bekerja tanpa intervensi manusia                        │   │
│  │     • Mengikuti instruksi program                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Organisasi vs Arsitektur

```
PERBEDAAN ORGANISASI DAN ARSITEKTUR KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARSITEKTUR KOMPUTER (Computer Architecture)                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Atribut yang TERLIHAT oleh programmer                       │   │
│  │  • Interface antara hardware dan software                      │   │
│  │  • "APA yang dilakukan komputer"                               │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  - Set instruksi (instruction set)                             │   │
│  │  - Tipe data yang didukung                                     │   │
│  │  - Mode pengalamatan (addressing modes)                        │   │
│  │  - Mekanisme I/O                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ORGANISASI KOMPUTER (Computer Organization)                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Detail implementasi hardware                                │   │
│  │  • TIDAK terlihat langsung oleh programmer                     │   │
│  │  • "BAGAIMANA komputer bekerja"                                │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  - Sinyal kontrol                                              │   │
│  │  - Teknologi memori                                            │   │
│  │  - Kecepatan clock                                             │   │
│  │  - Teknik cache                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Arsitektur = Blueprint rumah (desain, ruangan, layout)        │   │
│  │  Organisasi = Konstruksi (material, teknik pembangunan)        │   │
│  │                                                                  │   │
│  │  Contoh Nyata:                                                  │   │
│  │  Intel Core i5 dan i7 → Arsitektur sama (x86-64)              │   │
│  │                       → Organisasi berbeda (cache, frekuensi)  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Sejarah Komputer

```
EVOLUSI KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GENERASI 1 (1940-1956): VACUUM TUBES                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Komponen: Tabung vakum                                      │   │
│  │  • Ukuran: Sangat besar (seruangan)                           │   │
│  │  • Contoh: ENIAC, UNIVAC                                       │   │
│  │  • Masalah: Panas, boros listrik, tidak reliable              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GENERASI 2 (1956-1963): TRANSISTOR                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Komponen: Transistor                                        │   │
│  │  • Lebih kecil, cepat, hemat energi                           │   │
│  │  • Muncul: Assembly language, Fortran, COBOL                   │   │
│  │  • Contoh: IBM 7094, CDC 1604                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GENERASI 3 (1964-1971): INTEGRATED CIRCUITS (IC)                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Komponen: IC (banyak transistor dalam satu chip)           │   │
│  │  • Lebih kecil, cepat, murah                                   │   │
│  │  • Muncul: OS, multiprogramming                                │   │
│  │  • Contoh: IBM System/360                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GENERASI 4 (1971-sekarang): MICROPROCESSOR                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Komponen: VLSI (Very Large Scale Integration)              │   │
│  │  • Jutaan transistor dalam satu chip                          │   │
│  │  • Personal Computer (PC) muncul                               │   │
│  │  • Contoh: Intel 4004, Intel Core, AMD Ryzen                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GENERASI 5 (sekarang-masa depan): AI & QUANTUM                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Artificial Intelligence                                     │   │
│  │  • Quantum Computing                                           │   │
│  │  • Neural Networks                                             │   │
│  │  • Contoh: IBM Watson, Google Quantum Computer                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Arsitektur Von Neumann

```
MODEL VON NEUMANN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Dikembangkan oleh John von Neumann (1945)                          │
│  • Program dan data disimpan dalam memori yang sama                   │
│  • Stored-program concept                                              │
│                                                                         │
│  STRUKTUR VON NEUMANN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    INPUT DEVICES                        │   │   │
│  │  │              (Keyboard, Mouse, dll)                     │   │   │
│  │  └───────────────────────┬─────────────────────────────────┘   │   │
│  │                          │                                      │   │
│  │                          ▼                                      │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    MEMORY UNIT                          │   │   │
│  │  │              (Data & Instructions)                      │   │   │
│  │  └───────────────────────┬─────────────────────────────────┘   │   │
│  │                          │                                      │   │
│  │            ┌─────────────┴─────────────┐                       │   │
│  │            │                           │                       │   │
│  │            ▼                           ▼                       │   │
│  │  ┌─────────────────┐         ┌─────────────────┐              │   │
│  │  │  CONTROL UNIT   │◄───────►│    ALU          │              │   │
│  │  │  (mengatur alur)│         │(perhitungan)    │              │   │
│  │  └─────────────────┘         └─────────────────┘              │   │
│  │            │                           │                       │   │
│  │            └─────────────┬─────────────┘                       │   │
│  │                          │                                      │   │
│  │                          ▼                                      │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                   OUTPUT DEVICES                        │   │   │
│  │  │              (Monitor, Printer, dll)                    │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Single memory untuk data dan program                               │
│  • Eksekusi instruksi secara sekuensial                               │
│  • Von Neumann Bottleneck: bandwidth memori terbatas                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Komponen Utama Komputer

```
STRUKTUR DASAR KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌───────────────────────┐                    │   │
│  │                    │         CPU           │                    │   │
│  │                    │  ┌─────┐   ┌─────┐   │                    │   │
│  │                    │  │ CU  │   │ ALU │   │                    │   │
│  │                    │  └─────┘   └─────┘   │                    │   │
│  │                    │      ┌─────────┐     │                    │   │
│  │                    │      │Registers│     │                    │   │
│  │                    │      └─────────┘     │                    │   │
│  │                    └──────────┬────────────┘                    │   │
│  │                               │                                  │   │
│  │                    ───────────┼───────────                      │   │
│  │                          SYSTEM BUS                             │   │
│  │                    ───────────┼───────────                      │   │
│  │                               │                                  │   │
│  │           ┌───────────────────┼───────────────────┐             │   │
│  │           │                   │                   │             │   │
│  │    ┌──────┴──────┐    ┌──────┴──────┐    ┌──────┴──────┐       │   │
│  │    │   MEMORY    │    │     I/O     │    │   STORAGE   │       │   │
│  │    │ (RAM, ROM)  │    │ (Keyboard,  │    │ (HDD, SSD)  │       │   │
│  │    └─────────────┘    │  Monitor)   │    └─────────────┘       │   │
│  │                       └─────────────┘                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENJELASAN KOMPONEN:                                                   │
│                                                                         │
│  1. CPU (Central Processing Unit)                                      │
│     • CU (Control Unit): Mengatur alur eksekusi                       │
│     • ALU (Arithmetic Logic Unit): Operasi aritmatika & logika        │
│     • Registers: Penyimpanan sementara di CPU                         │
│                                                                         │
│  2. MEMORY                                                              │
│     • RAM: Volatile, akses cepat, menyimpan program aktif             │
│     • ROM: Non-volatile, menyimpan firmware/BIOS                      │
│                                                                         │
│  3. I/O DEVICES                                                         │
│     • Input: Keyboard, mouse, scanner                                 │
│     • Output: Monitor, printer, speaker                               │
│                                                                         │
│  4. STORAGE                                                             │
│     • HDD/SSD: Penyimpanan permanen                                   │
│     • Optical: CD, DVD, Blu-ray                                       │
│                                                                         │
│  5. BUS                                                                 │
│     • Jalur komunikasi antar komponen                                 │
│     • Address Bus, Data Bus, Control Bus                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. CPU (Central Processing Unit)

```
CPU - OTAK KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN CPU:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CONTROL UNIT (CU)                                          │   │
│  │     • Mengambil instruksi dari memori (fetch)                  │   │
│  │     • Decode instruksi                                         │   │
│  │     • Mengatur urutan eksekusi                                 │   │
│  │     • Mengkoordinasikan komponen lain                          │   │
│  │                                                                  │   │
│  │  2. ARITHMETIC LOGIC UNIT (ALU)                                │   │
│  │     • Operasi aritmatika: +, -, *, /                          │   │
│  │     • Operasi logika: AND, OR, NOT, XOR                       │   │
│  │     • Operasi perbandingan: <, >, ==                          │   │
│  │                                                                  │   │
│  │  3. REGISTERS                                                   │   │
│  │     • Penyimpanan kecil, sangat cepat                         │   │
│  │     • Menyimpan data sementara                                 │   │
│  │     • Jenis: PC, IR, MAR, MDR, ACC                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REGISTER PENTING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PC  (Program Counter)    : Alamat instruksi berikutnya        │   │
│  │  IR  (Instruction Register): Instruksi yang sedang dieksekusi  │   │
│  │  MAR (Memory Address Reg) : Alamat memori yang akan diakses    │   │
│  │  MDR (Memory Data Reg)    : Data dari/ke memori                │   │
│  │  ACC (Accumulator)        : Hasil operasi ALU                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIKLUS INSTRUKSI (Instruction Cycle):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      FETCH ──► DECODE ──► EXECUTE ──► STORE                   │   │
│  │        │                               │                       │   │
│  │        └──────────────────────────────┘                        │   │
│  │                   (repeat)                                      │   │
│  │                                                                  │   │
│  │  1. Fetch: Ambil instruksi dari memori                        │   │
│  │  2. Decode: Interpretasi instruksi                            │   │
│  │  3. Execute: Jalankan operasi                                  │   │
│  │  4. Store: Simpan hasil                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Memory

```
HIERARKI MEMORY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MEMORY PYRAMID:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                     ▲ Kecepatan                                 │   │
│  │                     │                                           │   │
│  │                  Registers  ← Tercepat, termahal, terkecil     │   │
│  │                 ───────────                                     │   │
│  │                  L1 Cache                                       │   │
│  │                ─────────────                                    │   │
│  │                  L2 Cache                                       │   │
│  │              ───────────────                                    │   │
│  │                  L3 Cache                                       │   │
│  │            ─────────────────                                    │   │
│  │                    RAM                                          │   │
│  │          ───────────────────                                    │   │
│  │                   SSD                                           │   │
│  │        ─────────────────────                                    │   │
│  │                   HDD                                           │   │
│  │      ───────────────────────                                    │   │
│  │               Tape/Cloud    ← Terlambat, termurah, terbesar   │   │
│  │                     │                                           │   │
│  │                     ▼ Kapasitas                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS MEMORY:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  RAM (Random Access Memory) - VOLATILE                         │   │
│  │  • DRAM: Dynamic, perlu refresh, murah                        │   │
│  │  • SRAM: Static, tidak perlu refresh, mahal (untuk cache)     │   │
│  │                                                                  │   │
│  │  ROM (Read Only Memory) - NON-VOLATILE                         │   │
│  │  • PROM: Programmable once                                    │   │
│  │  • EPROM: Erasable (UV light)                                  │   │
│  │  • EEPROM: Electrically erasable                               │   │
│  │  • Flash: Bentuk modern EEPROM                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Bus System

```
BUS - JALUR KOMUNIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS BUS:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ADDRESS BUS (Unidirectional)                               │   │
│  │     • Membawa alamat memori                                    │   │
│  │     • CPU → Memory/I/O                                         │   │
│  │     • Lebar bus = jumlah alamat yang bisa diakses             │   │
│  │     • 32-bit = 4GB addressable memory                         │   │
│  │                                                                  │   │
│  │  2. DATA BUS (Bidirectional)                                   │   │
│  │     • Membawa data                                             │   │
│  │     • CPU ↔ Memory/I/O                                         │   │
│  │     • Lebar bus = data yang bisa ditransfer sekaligus         │   │
│  │     • 64-bit = 8 bytes per transfer                           │   │
│  │                                                                  │   │
│  │  3. CONTROL BUS (Bidirectional)                                │   │
│  │     • Sinyal kontrol                                           │   │
│  │     • Read/Write, Clock, Interrupt                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM BUS:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    CPU          Memory        I/O Device                       │   │
│  │     │             │               │                            │   │
│  │     ├─────────────┴───────────────┤  ← Address Bus            │   │
│  │     ├═════════════╤═══════════════┤  ← Data Bus               │   │
│  │     ├─────────────┼───────────────┤  ← Control Bus            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Sistem Input/Output

```
I/O SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERANGKAT I/O:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INPUT:                        OUTPUT:                          │   │
│  │  • Keyboard                    • Monitor                       │   │
│  │  • Mouse                       • Printer                       │   │
│  │  • Scanner                     • Speaker                       │   │
│  │  • Microphone                  • Projector                     │   │
│  │  • Camera                                                       │   │
│  │                                                                  │   │
│  │  STORAGE (I/O):                                                 │   │
│  │  • HDD, SSD                                                    │   │
│  │  • USB Flash Drive                                             │   │
│  │  • CD/DVD Drive                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK I/O:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Programmed I/O                                             │   │
│  │     • CPU terus cek status device                              │   │
│  │     • CPU tidak bisa kerja lain (busy waiting)                │   │
│  │                                                                  │   │
│  │  2. Interrupt-Driven I/O                                       │   │
│  │     • Device memberi sinyal interrupt                          │   │
│  │     • CPU bisa kerja lain sambil menunggu                     │   │
│  │                                                                  │   │
│  │  3. DMA (Direct Memory Access)                                 │   │
│  │     • Transfer data langsung ke memori                         │   │
│  │     • CPU tidak terlibat dalam transfer                       │   │
│  │     • Paling efisien untuk data besar                         │   │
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
│  1. DEFINISI                                                            │
│     • Arsitektur: Apa yang dilakukan (visible to programmer)          │
│     • Organisasi: Bagaimana bekerja (implementation)                  │
│                                                                         │
│  2. ARSITEKTUR VON NEUMANN                                              │
│     • CPU, Memory, I/O, Bus                                           │
│     • Program dan data dalam memori yang sama                         │
│     • Eksekusi sekuensial                                             │
│                                                                         │
│  3. KOMPONEN UTAMA                                                      │
│     • CPU: CU + ALU + Registers                                       │
│     • Memory: RAM, ROM, Cache                                         │
│     • I/O: Input dan Output devices                                   │
│     • Bus: Address, Data, Control                                     │
│                                                                         │
│  4. SIKLUS INSTRUKSI                                                    │
│     • Fetch → Decode → Execute → Store                               │
│                                                                         │
│  5. HIERARKI MEMORI                                                     │
│     • Registers → Cache → RAM → Storage                              │
│     • Trade-off: kecepatan vs kapasitas vs biaya                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan antara arsitektur dan organisasi komputer!

2. Gambarkan diagram arsitektur Von Neumann dan jelaskan
   masing-masing komponen!

3. Sebutkan dan jelaskan 3 jenis bus dalam komputer!

4. Apa yang dimaksud dengan instruction cycle?
   Jelaskan tahapannya!

5. Mengapa hierarki memori diperlukan?
   Apa trade-off yang terlibat?

6. Bandingkan 3 teknik I/O:
   - Programmed I/O
   - Interrupt-Driven I/O
   - DMA
```

---

## 12. Referensi

1. Stallings, W. - Computer Organization and Architecture
2. Patterson & Hennessy - Computer Organization and Design
3. Tanenbaum - Structured Computer Organization

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Sistem Bilangan dan Representasi Data**
- Sistem bilangan (biner, oktal, desimal, heksadesimal)
- Konversi antar sistem bilangan
- Representasi bilangan negatif
- Representasi floating point
