# Arsitektur Modern
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** multicore, GPU, SIMD, heterogeneous, ARM, x86, RISC-V

---

## 1. Pendahuluan

```
EVOLUSI ARSITEKTUR PROSESOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA ARSITEKTUR BEREVOLUSI?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Moore's Law: Transistor 2x setiap ~2 tahun                 │   │
│  │  2. Power Wall: Tidak bisa terus naikkan clock speed           │   │
│  │  3. ILP Wall: Instruction Level Parallelism terbatas           │   │
│  │  4. Memory Wall: CPU vs Memory speed gap                       │   │
│  │                                                                  │   │
│  │  SOLUSI: Paralelisme! (lebih banyak core, bukan lebih cepat)  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIMELINE:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1970s: Single-core, simple                                    │   │
│  │  1980s: Pipelining, cache                                      │   │
│  │  1990s: Superscalar, out-of-order                             │   │
│  │  2000s: Multicore processors                                   │   │
│  │  2010s: Heterogeneous (CPU + GPU)                              │   │
│  │  2020s: AI accelerators, chiplets                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Multicore Processors

```
PROSESOR MULTICORE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Beberapa core CPU dalam satu chip                                   │
│  • Setiap core bisa eksekusi thread secara independen                 │
│  • Share resources (L3 cache, memory controller)                      │
│                                                                         │
│  STRUKTUR MULTICORE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                   Processor Chip                          │ │   │
│  │  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐         │ │   │
│  │  │  │  Core 0 │ │  Core 1 │ │  Core 2 │ │  Core 3 │         │ │   │
│  │  │  │ ┌─────┐ │ │ ┌─────┐ │ │ ┌─────┐ │ │ ┌─────┐ │         │ │   │
│  │  │  │ │L1 I │ │ │ │L1 I │ │ │ │L1 I │ │ │ │L1 I │ │         │ │   │
│  │  │  │ │L1 D │ │ │ │L1 D │ │ │ │L1 D │ │ │ │L1 D │ │         │ │   │
│  │  │  │ └─────┘ │ │ └─────┘ │ │ └─────┘ │ │ └─────┘ │         │ │   │
│  │  │  │  L2    │ │  L2    │ │  L2    │ │  L2    │         │ │   │
│  │  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘         │ │   │
│  │  │       └───────────┴──────┬────┴───────────┘              │ │   │
│  │  │                          │                               │ │   │
│  │  │              ┌───────────┴───────────┐                   │ │   │
│  │  │              │      L3 Cache         │  (Shared)         │ │   │
│  │  │              └───────────────────────┘                   │ │   │
│  │  │                          │                               │ │   │
│  │  │              ┌───────────┴───────────┐                   │ │   │
│  │  │              │   Memory Controller   │                   │ │   │
│  │  │              └───────────────────────┘                   │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  • Intel Core i7: 4-8 cores                                           │
│  • AMD Ryzen 9: 12-16 cores                                           │
│  • Apple M1 Pro: 8-10 cores                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. GPU Architecture

```
GPU - GRAPHICS PROCESSING UNIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CPU vs GPU:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CPU:                        GPU:                              │   │
│  │  ┌───────────────────┐      ┌───────────────────────────────┐ │   │
│  │  │ ┌───┐ ┌───┐       │      │ ┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐     │ │   │
│  │  │ │ALU│ │ALU│       │      │ │ ││ ││ ││ ││ ││ ││ ││ │     │ │   │
│  │  │ └───┘ └───┘       │      │ └─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘     │ │   │
│  │  │                   │      │ ┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐     │ │   │
│  │  │ ┌─────────────┐   │      │ │ ││ ││ ││ ││ ││ ││ ││ │     │ │   │
│  │  │ │   Control   │   │      │ └─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘     │ │   │
│  │  │ └─────────────┘   │      │ ┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐     │ │   │
│  │  │ ┌─────────────┐   │      │ │ ││ ││ ││ ││ ││ ││ ││ │     │ │   │
│  │  │ │    Cache    │   │      │ └─┘└─┘└─┘└─┘└─┘└─┘└─┘└─┘     │ │   │
│  │  │ └─────────────┘   │      │ ... (thousands of cores)     │ │   │
│  │  └───────────────────┘      └───────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  • Few powerful cores       • Many simple cores                │   │
│  │  • Low latency              • High throughput                  │   │
│  │  • Complex control          • Simple control                   │   │
│  │  • General purpose          • Parallel workloads              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GPGPU (General-Purpose GPU):                                          │
│  • CUDA (NVIDIA)                                                       │
│  • OpenCL (Cross-platform)                                             │
│  • Machine Learning, Scientific computing                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. SIMD dan SIMT

```
SIMD DAN SIMT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FLYNN'S TAXONOMY:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SISD: Single Instruction, Single Data                         │   │
│  │        → Traditional uniprocessor                              │   │
│  │                                                                  │   │
│  │  SIMD: Single Instruction, Multiple Data                       │   │
│  │        → Vector processors, GPU                                │   │
│  │                                                                  │   │
│  │  MISD: Multiple Instruction, Single Data                       │   │
│  │        → Rare, fault tolerance                                 │   │
│  │                                                                  │   │
│  │  MIMD: Multiple Instruction, Multiple Data                     │   │
│  │        → Multicore, clusters                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIMD (Single Instruction, Multiple Data):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Satu instruksi, proses banyak data sekaligus:                │   │
│  │                                                                  │   │
│  │  ADD  [A1, A2, A3, A4] + [B1, B2, B3, B4]                     │   │
│  │                    ↓                                            │   │
│  │       [A1+B1, A2+B2, A3+B3, A4+B4]                             │   │
│  │                                                                  │   │
│  │  Contoh: SSE, AVX (Intel), NEON (ARM)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIMT (Single Instruction, Multiple Threads):                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Ekstensi SIMD untuk GPU                                     │   │
│  │  • Ribuan threads menjalankan instruksi yang sama             │   │
│  │  • Setiap thread punya ID unik                                │   │
│  │  • NVIDIA CUDA: warps (32 threads)                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Heterogeneous Computing

```
HETEROGENEOUS COMPUTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Kombinasi berbagai jenis prosesor dalam satu sistem                │
│  • Setiap prosesor optimal untuk task tertentu                        │
│                                                                         │
│  CONTOH SISTEM HETEROGEN:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │                     System on Chip (SoC)                 │  │   │
│  │  │                                                          │  │   │
│  │  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │  │   │
│  │  │  │   CPU   │  │   GPU   │  │   NPU   │  │   DSP   │    │  │   │
│  │  │  │ (4-8    │  │ (100s   │  │  (AI    │  │ (Signal │    │  │   │
│  │  │  │  cores) │  │  cores) │  │ Accel)  │  │  Proc)  │    │  │   │
│  │  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │  │   │
│  │  │                                                          │  │   │
│  │  │  ┌─────────────────────────────────────────────────┐    │  │   │
│  │  │  │              Shared Memory / Cache              │    │  │   │
│  │  │  └─────────────────────────────────────────────────┘    │  │   │
│  │  │                                                          │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH NYATA:                                                          │
│  • Apple M-series: CPU + GPU + Neural Engine                          │
│  • Qualcomm Snapdragon: CPU + GPU + DSP + NPU                        │
│  • AMD APU: CPU + GPU integrated                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Arsitektur Modern: x86 vs ARM vs RISC-V

```
PERBANDINGAN ARSITEKTUR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  x86 (Intel/AMD):                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • CISC architecture                                            │   │
│  │  • Backward compatible sejak 1978                              │   │
│  │  • Dominan di desktop/server                                    │   │
│  │  • Power hungry                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ARM (Arm Holdings):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • RISC architecture                                            │   │
│  │  • Power efficient                                              │   │
│  │  • Dominan di mobile/embedded                                  │   │
│  │  • Sekarang juga di laptop (Apple M-series)                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RISC-V (Open Standard):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Open-source ISA                                              │   │
│  │  • Free to implement                                            │   │
│  │  • Modular design                                               │   │
│  │  • Growing ecosystem                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek       │   x86        │   ARM        │   RISC-V        │    │
│  │  ────────────┼──────────────┼──────────────┼─────────────────│    │
│  │  Type        │   CISC       │   RISC       │   RISC          │    │
│  │  Power       │   High       │   Low        │   Low           │    │
│  │  License     │   Proprietary│   Licensed   │   Open          │    │
│  │  Desktop     │   Dominant   │   Growing    │   Emerging      │    │
│  │  Mobile      │   Rare       │   Dominant   │   Emerging      │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. AI Accelerators

```
AI/ML ACCELERATORS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA BUTUH AI ACCELERATOR?                                          │
│  • Deep Learning = Matrix multiplication intensive                     │
│  • GPU bagus, tapi bisa lebih optimal                                 │
│  • Power efficiency penting untuk edge devices                        │
│                                                                         │
│  JENIS AI ACCELERATORS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. TPU (Tensor Processing Unit) - Google                      │   │
│  │     • Designed for TensorFlow                                  │   │
│  │     • Systolic array architecture                              │   │
│  │     • INT8 and bfloat16 optimized                             │   │
│  │                                                                  │   │
│  │  2. NPU (Neural Processing Unit)                               │   │
│  │     • Integrated dalam SoC                                     │   │
│  │     • Apple Neural Engine, Qualcomm Hexagon                   │   │
│  │     • Power efficient                                          │   │
│  │                                                                  │   │
│  │  3. FPGA (Field-Programmable Gate Array)                       │   │
│  │     • Reconfigurable hardware                                  │   │
│  │     • Customizable untuk workload spesifik                    │   │
│  │                                                                  │   │
│  │  4. ASIC (Application-Specific Integrated Circuit)             │   │
│  │     • Custom chip untuk task spesifik                         │   │
│  │     • Highest performance, tapi tidak fleksibel               │   │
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
│  EVOLUSI ARSITEKTUR:                                                    │
│  • Dari single-core ke multicore                                      │
│  • Dari CPU saja ke heterogeneous computing                           │
│                                                                         │
│  MULTICORE:                                                             │
│  • Multiple cores dalam satu chip                                     │
│  • Shared L3 cache dan memory controller                              │
│                                                                         │
│  GPU:                                                                   │
│  • Ribuan simple cores untuk parallel workload                        │
│  • GPGPU untuk ML dan scientific computing                            │
│                                                                         │
│  SIMD/SIMT:                                                             │
│  • Single instruction proses multiple data                            │
│  • Vectorization untuk performance                                    │
│                                                                         │
│  ARSITEKTUR:                                                            │
│  • x86: desktop/server, power hungry                                  │
│  • ARM: mobile/embedded, power efficient                              │
│  • RISC-V: open-source, emerging                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

1. Jelaskan mengapa arsitektur berevolusi ke multicore!

2. Bandingkan arsitektur CPU dan GPU!

3. Jelaskan Flynn's Taxonomy (SISD, SIMD, MISD, MIMD)!

4. Apa itu heterogeneous computing? Berikan contoh!

5. Bandingkan x86, ARM, dan RISC-V!
```

---

## 10. Referensi

1. Hennessy & Patterson - Computer Architecture
2. NVIDIA CUDA Programming Guide

---

## 11. Topik Selanjutnya

**Pipelining dan Parallel Processing**
- Instruction pipelining
- Hazards (data, control, structural)
- Superscalar dan out-of-order execution
