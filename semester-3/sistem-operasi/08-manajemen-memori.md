# Manajemen Memori
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** memory management, paging, segmentation, fragmentation, contiguous allocation, address translation, MMU

---

## 1. Konsep Manajemen Memori

```
MEMORY MANAGEMENT OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Memory Management adalah pengelolaan memori utama (RAM) oleh OS.      │
│  Tujuan: efisiensi, protection, dan sharing.                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MEMORY HIERARCHY:                                                     │
│                                                                         │
│       ▲  Speed                                                         │
│       │  ┌──────────────┐                                              │
│       │  │   Registers  │  ← Fastest, smallest, most expensive        │
│       │  │   (bytes)    │                                              │
│       │  ├──────────────┤                                              │
│       │  │    Cache     │  ← Very fast (L1, L2, L3)                   │
│       │  │   (KB-MB)    │                                              │
│       │  ├──────────────┤                                              │
│       │  │  Main Memory │  ← Fast, volatile (RAM)                     │
│       │  │    (GB)      │  ← FOKUS MANAJEMEN MEMORI                   │
│       │  ├──────────────┤                                              │
│       │  │    Disk      │  ← Slow, non-volatile (SSD/HDD)             │
│       │  │   (TB)       │                                              │
│       │  └──────────────┘                                              │
│       │                                                  Size ──────►  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN MEMORY MANAGEMENT:                                             │
│                                                                         │
│  1. ALLOCATION    - Berikan memori ke proses yang membutuhkan         │
│  2. DEALLOCATION  - Ambil kembali memori dari proses yang selesai     │
│  3. PROTECTION    - Cegah proses mengakses memori proses lain         │
│  4. SHARING       - Allow sharing memori antar proses (jika perlu)    │
│  5. RELOCATION    - Proses bisa dipindah di memori                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Address Binding

```
ADDRESS BINDING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Address binding = proses menentukan alamat memori untuk instruksi     │
│  dan data dalam program.                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STAGES OF ADDRESS BINDING:                                            │
│                                                                         │
│  ┌────────────────┐     ┌────────────────┐     ┌────────────────┐      │
│  │  Source Code   │────►│  Object Code   │────►│  Load Module   │      │
│  │   (program.c)  │     │   (program.o)  │     │  (executable)  │      │
│  └────────────────┘     └────────────────┘     └────────────────┘      │
│         │                      │                      │                 │
│      COMPILE               LINK                    LOAD                 │
│         │                      │                      │                 │
│         ▼                      ▼                      ▼                 │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                        EXECUTION                                │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KAPAN BINDING TERJADI?                                                │
│                                                                         │
│  1. COMPILE TIME                                                       │
│     • Alamat ABSOLUT ditentukan saat compile                          │
│     • Program harus dimuat di lokasi yang sama                        │
│     • Tidak fleksibel                                                  │
│     • Contoh: MS-DOS .COM files                                       │
│                                                                         │
│  2. LOAD TIME                                                          │
│     • Alamat RELOCATABLE ditentukan saat program dimuat               │
│     • Compiler generates relocatable code                             │
│     • Lebih fleksibel, tapi tidak bisa pindah setelah load           │
│                                                                         │
│  3. EXECUTION TIME (Most common today)                                 │
│     • Alamat ditentukan saat RUNTIME                                  │
│     • Proses bisa dipindah di memori saat running                    │
│     • Membutuhkan hardware support (MMU)                              │
│     • Digunakan di modern OS                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Logical vs Physical Address

```
LOGICAL vs PHYSICAL ADDRESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOGICAL ADDRESS (Virtual Address):                                    │
│  • Alamat yang di-generate oleh CPU                                   │
│  • Dilihat oleh program (proses)                                      │
│  • Dimulai dari 0 untuk setiap proses                                 │
│                                                                         │
│  PHYSICAL ADDRESS:                                                     │
│  • Alamat sebenarnya di RAM                                           │
│  • Dilihat oleh memory unit                                           │
│  • Lokasi aktual di hardware                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADDRESS TRANSLATION:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │   CPU                  MMU                   Physical Memory   │   │
│  │  ┌─────┐            ┌───────────┐            ┌─────────────┐  │   │
│  │  │     │  Logical   │           │  Physical  │             │  │   │
│  │  │     │───────────►│ Translate │───────────►│   RAM       │  │   │
│  │  │     │  Address   │           │  Address   │             │  │   │
│  │  └─────┘   346      └───────────┘   14346    └─────────────┘  │   │
│  │                           │                                    │   │
│  │                     ┌─────┴─────┐                              │   │
│  │                     │Relocation │                              │   │
│  │                     │ Register  │                              │   │
│  │                     │  14000    │                              │   │
│  │                     └───────────┘                              │   │
│  │                                                                 │   │
│  │  Physical = Logical + Relocation Register                     │   │
│  │  14346    = 346     + 14000                                    │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MMU (Memory Management Unit):                                         │
│  • Hardware device                                                     │
│  • Maps virtual address to physical address                           │
│  • Setiap proses punya mapping sendiri                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Contiguous Memory Allocation

```
CONTIGUOUS MEMORY ALLOCATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Setiap proses dialokasikan SATU BLOK KONTINU di memori.               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MEMORY LAYOUT:                                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     OPERATING SYSTEM                            │   │
│  │                   (Resident in memory)                          │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │                       PROCESS P1                                │   │
│  │                     (contiguous)                                │   │
│  │                                                                 │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │                       PROCESS P2                                │   │
│  │                     (contiguous)                                │   │
│  │                                                                 │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │                         HOLE                                    │   │
│  │                       (free)                                    │   │
│  │                                                                 │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │                       PROCESS P3                                │   │
│  │                     (contiguous)                                │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MEMORY PROTECTION:                                                    │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  CPU generates logical address                                    │ │
│  │         │                                                          │ │
│  │         ▼                                                          │ │
│  │  ┌─────────────┐     ┌──────────────┐                             │ │
│  │  │   Limit     │ NO  │   Trap:      │                             │ │
│  │  │  Register   │────►│ Addressing   │                             │ │
│  │  │   (size)    │ <   │   Error!     │                             │ │
│  │  └─────────────┘     └──────────────┘                             │ │
│  │         │ YES (address < limit)                                   │ │
│  │         ▼                                                          │ │
│  │  ┌─────────────┐                                                  │ │
│  │  │ Relocation  │                                                  │ │
│  │  │  Register   │────► Physical Address = Logical + Relocation    │ │
│  │  │   (base)    │                                                  │ │
│  │  └─────────────┘                                                  │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.1 Allocation Strategies

```
MEMORY ALLOCATION STRATEGIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Bagaimana memilih HOLE untuk proses baru?                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. FIRST-FIT                                                          │
│     • Alokasi ke hole PERTAMA yang cukup besar                        │
│     • Searching dari awal memori                                      │
│     • Fast                                                             │
│                                                                         │
│     Memory: [OS][  Free 20KB  ][P1][  Free 15KB  ][P2][  Free 30KB  ] │
│     Request: 12KB                                                      │
│     Result: Allocate in FIRST 20KB hole                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. BEST-FIT                                                           │
│     • Alokasi ke hole TERKECIL yang cukup besar                       │
│     • Search entire list (or ordered list)                            │
│     • Menghasilkan leftover hole terkecil                             │
│                                                                         │
│     Memory: [OS][  Free 20KB  ][P1][  Free 15KB  ][P2][  Free 30KB  ] │
│     Request: 12KB                                                      │
│     Result: Allocate in 15KB hole (best fit, leaves 3KB)              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. WORST-FIT                                                          │
│     • Alokasi ke hole TERBESAR                                        │
│     • Meninggalkan hole besar yang masih usable                       │
│                                                                         │
│     Memory: [OS][  Free 20KB  ][P1][  Free 15KB  ][P2][  Free 30KB  ] │
│     Request: 12KB                                                      │
│     Result: Allocate in 30KB hole (leaves 18KB)                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMPARISON:                                                           │
│                                                                         │
│  ┌──────────────┬───────────────────────────────────────────────────┐  │
│  │ Strategy     │ Pros / Cons                                       │  │
│  ├──────────────┼───────────────────────────────────────────────────┤  │
│  │ First-Fit    │ (+) Fast, (-) May leave small holes at start     │  │
│  │ Best-Fit     │ (+) Minimal waste, (-) Slow, tiny leftover holes │  │
│  │ Worst-Fit    │ (+) Large leftover, (-) Slow, poor utilization   │  │
│  └──────────────┴───────────────────────────────────────────────────┘  │
│                                                                         │
│  Studies: First-Fit and Best-Fit better than Worst-Fit               │
│  First-Fit is generally fastest                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Fragmentation

```
MEMORY FRAGMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EXTERNAL FRAGMENTATION:                                               │
│  ────────────────────────                                              │
│  Total free memory cukup, tapi tidak KONTINU.                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  [OS][P1][  5KB  ][P2][  8KB  ][P3][  7KB  ][P4][  10KB  ]     │   │
│  │                                                                 │   │
│  │  Total free: 5 + 8 + 7 + 10 = 30KB                              │   │
│  │  Request: 20KB → CANNOT SATISFY (no contiguous 20KB block)     │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUTION: COMPACTION                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  BEFORE:                                                        │   │
│  │  [OS][P1][  ][P2][    ][P3][   ][P4][      ]                   │   │
│  │                                                                 │   │
│  │  AFTER COMPACTION:                                              │   │
│  │  [OS][P1][P2][P3][P4][          30KB          ]                │   │
│  │                                                                 │   │
│  │  Now 20KB can be allocated!                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Compaction expensive! Need to move processes and update addresses.   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERNAL FRAGMENTATION:                                               │
│  ────────────────────────                                              │
│  Memory dialokasi lebih besar dari yang dibutuhkan.                   │
│  Sisa space di dalam allocated block tidak terpakai.                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Allocation unit: 1KB blocks                                   │   │
│  │  Process needs: 1.2KB                                          │   │
│  │  Allocated: 2KB (2 blocks)                                     │   │
│  │  Internal fragmentation: 0.8KB (wasted inside allocation)      │   │
│  │                                                                 │   │
│  │  ┌────────────────────┬────────────────────┐                   │   │
│  │  │    Used (1.2KB)    │   Unused (0.8KB)   │ ← Internal frag  │   │
│  │  └────────────────────┴────────────────────┘                   │   │
│  │          Allocated 2KB block                                   │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │            EXTERNAL           │          INTERNAL              │   │
│  ├───────────────────────────────┼────────────────────────────────┤   │
│  │ Between allocated blocks      │ Inside allocated block         │   │
│  │ Total free sufficient but     │ Allocated more than needed    │   │
│  │ not contiguous                │                                │   │
│  │ Solution: compaction, paging  │ Solution: smaller blocks       │   │
│  └───────────────────────────────┴────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Paging

```
PAGING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Paging membagi memori menjadi blok-blok berukuran tetap:              │
│  • FRAME: blok di physical memory                                      │
│  • PAGE: blok di logical memory                                        │
│                                                                         │
│  Proses tidak perlu KONTINU di physical memory!                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGING CONCEPT:                                                       │
│                                                                         │
│     LOGICAL MEMORY                    PHYSICAL MEMORY                  │
│     (Process View)                    (Actual RAM)                     │
│                                                                         │
│  ┌─────────────────┐              ┌─────────────────┐                 │
│  │    Page 0       │──────────────►────Frame 1      │                 │
│  ├─────────────────┤              ├─────────────────┤                 │
│  │    Page 1       │───────┐      │    Frame 0      │                 │
│  ├─────────────────┤       │      ├─────────────────┤                 │
│  │    Page 2       │───┐   │      │    Frame 2      │◄──────┐        │
│  ├─────────────────┤   │   │      ├─────────────────┤       │        │
│  │    Page 3       │─┐ │   └─────►│    Frame 3      │       │        │
│  └─────────────────┘ │ │          ├─────────────────┤       │        │
│                      │ └─────────►│    Frame 4      │       │        │
│                      │            ├─────────────────┤       │        │
│                      └───────────►│    Frame 5      │       │        │
│                                   ├─────────────────┤       │        │
│                                   │    Frame 6      │───────┘        │
│                                   └─────────────────┘                 │
│                                                                         │
│  Pages dapat di-map ke frame manapun (tidak harus berurutan)!         │
│  NO EXTERNAL FRAGMENTATION!                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.1 Address Translation in Paging

```
ADDRESS TRANSLATION DENGAN PAGING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Logical address dibagi menjadi:                                       │
│  • PAGE NUMBER (p): index ke page table                               │
│  • PAGE OFFSET (d): offset dalam page                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LOGICAL ADDRESS FORMAT (32-bit example, page size = 4KB):             │
│                                                                         │
│  ┌──────────────────────────────┬────────────────────┐                 │
│  │      Page Number (p)         │   Page Offset (d)  │                 │
│  │         20 bits              │      12 bits       │                 │
│  └──────────────────────────────┴────────────────────┘                 │
│                                                                         │
│  Page size = 4KB = 4096 = 2^12 → 12 bits for offset                   │
│  Remaining bits for page number = 32 - 12 = 20 bits                   │
│  Max pages per process = 2^20 = ~1 million pages                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADDRESS TRANSLATION PROCESS:                                          │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  Logical Address                                                  │ │
│  │  ┌────────────┬─────────────┐                                     │ │
│  │  │  p = 2     │  d = 100    │                                     │ │
│  │  └──────┬─────┴─────────────┘                                     │ │
│  │         │                                                          │ │
│  │         │  PAGE TABLE                                              │ │
│  │         │  ┌───────┬─────────┐                                    │ │
│  │         │  │ Page  │ Frame   │                                    │ │
│  │         │  ├───────┼─────────┤                                    │ │
│  │         │  │   0   │    1    │                                    │ │
│  │         │  │   1   │    4    │                                    │ │
│  │         └─►│   2   │    3    │────► Frame 3                       │ │
│  │            │   3   │    7    │                                    │ │
│  │            └───────┴─────────┘                                    │ │
│  │                                                                    │ │
│  │  Physical Address = Frame * PageSize + Offset                     │ │
│  │                   = 3 * 4096 + 100                                │ │
│  │                   = 12288 + 100                                   │ │
│  │                   = 12388                                         │ │
│  │                                                                    │ │
│  │  Physical Address                                                 │ │
│  │  ┌────────────┬─────────────┐                                     │ │
│  │  │  f = 3     │  d = 100    │                                     │ │
│  │  └────────────┴─────────────┘                                     │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Page Table Structure

```
PAGE TABLE IMPLEMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Page table disimpan di MAIN MEMORY.                                   │
│  Setiap proses memiliki page table sendiri.                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGE TABLE BASE REGISTER (PTBR):                                      │
│  • Menunjuk ke lokasi page table di memory                            │
│  • Di-load saat context switch                                        │
│                                                                         │
│  PAGE TABLE LENGTH REGISTER (PTLR):                                    │
│  • Ukuran page table                                                  │
│  • Untuk protection (prevent illegal access)                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROBLEM: TWO MEMORY ACCESSES                                          │
│                                                                         │
│  1. Access page table (in memory)                                     │
│  2. Access actual data (in memory)                                    │
│                                                                         │
│  → Memperlambat 2x!                                                   │
│                                                                         │
│  SOLUTION: TRANSLATION LOOK-ASIDE BUFFER (TLB)                        │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  CPU ─── Logical Address ─── p ─┬─► TLB (cache)                   │ │
│  │                                  │                                 │ │
│  │                                  │   ┌───────┬─────────┐          │ │
│  │                                  │   │ Page  │ Frame   │          │ │
│  │                     TLB HIT      │   ├───────┼─────────┤          │ │
│  │                    (fast!)  ◄────┼───│   2   │    3    │───►      │ │
│  │                                  │   │   5   │    9    │          │ │
│  │                                  │   └───────┴─────────┘          │ │
│  │                                  │                                 │ │
│  │                     TLB MISS     │                                 │ │
│  │                    (slow)   ◄────┴───► Page Table (memory)        │ │
│  │                                         (then update TLB)         │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  TLB hit ratio > 99% yang baik                                        │
│                                                                         │
│  EFFECTIVE ACCESS TIME:                                                │
│  EAT = (TLB hit ratio × TLB access time) +                            │
│        (1 - TLB hit ratio) × (TLB access + 2 × memory access)         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Multi-Level Page Table

```
HIERARCHICAL PAGING (Multi-Level Page Table)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Problem: Page table bisa sangat BESAR!                                │
│                                                                         │
│  Example: 32-bit address, 4KB page                                     │
│  Pages = 2^32 / 2^12 = 2^20 = 1 million entries                       │
│  Entry size = 4 bytes → Page table = 4MB per process!                 │
│                                                                         │
│  SOLUTION: Multi-level paging                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TWO-LEVEL PAGING (32-bit, 4KB page):                                  │
│                                                                         │
│  ┌────────────┬────────────┬────────────────┐                          │
│  │    p1      │    p2      │     d          │                          │
│  │  10 bits   │  10 bits   │   12 bits      │                          │
│  └────────────┴────────────┴────────────────┘                          │
│       │             │              │                                    │
│       │             │              └─► Page offset                     │
│       │             │                                                   │
│       │             └─► 2nd level page table index                     │
│       │                                                                 │
│       └─► 1st level (outer) page table index                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUCTURE:                                                            │
│                                                                         │
│    ┌──────────────────┐                                                │
│    │   Outer Page     │                                                │
│    │     Table        │                                                │
│    │  ┌───────────┐   │                                                │
│    │  │     ─────────────► ┌───────────┐                              │
│    │  ├───────────┤   │    │ Inner PT  │                              │
│    │  │     ─────────┐│    │┌─────────┐│                              │
│    │  ├───────────┤  ││    ││  frame  ││───► Physical                 │
│  p1│  │     ────────┐││    │├─────────┤│     Memory                   │
│    │  ├───────────┤ │││    ││  frame  ││                              │
│    │  │   NULL    │ │││    │└─────────┘│                              │
│    │  ├───────────┤ │││    └───────────┘                              │
│    │  │   NULL    │ ││└──► ┌───────────┐                              │
│    │  └───────────┘ ││     │ Inner PT  │                              │
│    └────────────────┘│     └───────────┘                              │
│                      └───► ┌───────────┐                              │
│                            │ Inner PT  │                              │
│                            └───────────┘                              │
│                                                                         │
│  Only allocate inner tables for pages that are USED!                   │
│  Saves memory for sparse address spaces.                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Segmentation

```
SEGMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Segmentation membagi memori berdasarkan LOGICAL UNITS:                │
│  • Code segment                                                        │
│  • Data segment                                                        │
│  • Stack segment                                                       │
│  • Heap segment                                                        │
│                                                                         │
│  Berbeda dengan paging yang fixed-size!                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USER VIEW:                                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │   │
│  │  │    Code      │  │    Data      │  │       Stack          │ │   │
│  │  │  Segment 0   │  │  Segment 1   │  │     Segment 2        │ │   │
│  │  │              │  │              │  │                      │ │   │
│  │  └──────────────┘  └──────────────┘  └──────────────────────┘ │   │
│  │                                                                 │   │
│  │  ┌────────────────────────────┐                                │   │
│  │  │          Heap              │                                │   │
│  │  │        Segment 3           │                                │   │
│  │  └────────────────────────────┘                                │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LOGICAL ADDRESS:                                                      │
│                                                                         │
│  ┌────────────────────┬────────────────────────────┐                   │
│  │  Segment Number    │      Offset                │                   │
│  │        s           │        d                   │                   │
│  └────────────────────┴────────────────────────────┘                   │
│                                                                         │
│  SEGMENT TABLE:                                                        │
│                                                                         │
│  ┌──────────┬────────────────┬────────────────┐                        │
│  │ Segment  │     Base       │     Limit      │                        │
│  ├──────────┼────────────────┼────────────────┤                        │
│  │    0     │     1400       │      1000      │                        │
│  │    1     │     6300       │       400      │                        │
│  │    2     │     4300       │       400      │                        │
│  │    3     │     3200       │      1100      │                        │
│  └──────────┴────────────────┴────────────────┘                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADDRESS TRANSLATION:                                                  │
│                                                                         │
│  1. Check: offset < limit? (if not, trap!)                            │
│  2. Physical address = base + offset                                  │
│                                                                         │
│  Example: Logical (2, 100)                                             │
│  Segment 2: base=4300, limit=400                                       │
│  Check: 100 < 400? YES                                                 │
│  Physical = 4300 + 100 = 4400                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.1 Segmentation with Paging

```
SEGMENTED PAGING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Kombinasi segmentation dan paging untuk mendapatkan keuntungan        │
│  keduanya.                                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTEL x86 (32-bit) Architecture:                                      │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  Logical Address                                                  │ │
│  │  ┌────────────────┬────────────────────────────────────┐          │ │
│  │  │   Selector     │            Offset                  │          │ │
│  │  │   (segment)    │                                    │          │ │
│  │  └───────┬────────┴────────────────────────────────────┘          │ │
│  │          │                                                         │ │
│  │          ▼                                                         │ │
│  │   SEGMENTATION UNIT                                                │ │
│  │   (Segment Table)                                                  │ │
│  │          │                                                         │ │
│  │          ▼                                                         │ │
│  │  Linear Address                                                   │ │
│  │  ┌──────────────┬──────────────┬──────────────────┐               │ │
│  │  │   Directory  │    Page      │     Offset       │               │ │
│  │  │   (10 bits)  │  (10 bits)   │    (12 bits)     │               │ │
│  │  └───────┬──────┴──────┬───────┴──────────────────┘               │ │
│  │          │             │                                           │ │
│  │          ▼             ▼                                           │ │
│  │      PAGING UNIT                                                   │ │
│  │    (Page Directory + Page Table)                                   │ │
│  │          │                                                         │ │
│  │          ▼                                                         │ │
│  │  Physical Address                                                  │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Modern x86-64: segmentation mostly disabled, focus on paging         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Perbandingan

```
COMPARISON: PAGING vs SEGMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────┬─────────────────────┬─────────────────────────┐    │
│  │    Aspect      │       Paging        │      Segmentation       │    │
│  ├────────────────┼─────────────────────┼─────────────────────────┤    │
│  │ Block size     │ Fixed (pages)       │ Variable (segments)     │    │
│  ├────────────────┼─────────────────────┼─────────────────────────┤    │
│  │ User visible?  │ No (transparent)    │ Yes (logical division)  │    │
│  ├────────────────┼─────────────────────┼─────────────────────────┤    │
│  │ External frag  │ No                  │ Yes                     │    │
│  ├────────────────┼─────────────────────┼─────────────────────────┤    │
│  │ Internal frag  │ Yes (last page)     │ No                      │    │
│  ├────────────────┼─────────────────────┼─────────────────────────┤    │
│  │ Sharing        │ At page level       │ At segment level        │    │
│  │                │ (less natural)      │ (more natural)          │    │
│  ├────────────────┼─────────────────────┼─────────────────────────┤    │
│  │ Protection     │ Per page            │ Per segment             │    │
│  │                │                     │ (e.g., code read-only)  │    │
│  ├────────────────┼─────────────────────┼─────────────────────────┤    │
│  │ Address space  │ One-dimensional     │ Two-dimensional         │    │
│  │                │                     │ (segment, offset)       │    │
│  └────────────────┴─────────────────────┴─────────────────────────┘    │
│                                                                         │
│  Modern OS typically use PAGING (no external fragmentation)            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Paging Calculation

```
SOAL:

Given:
- Logical address space: 16 pages
- Physical memory: 32 frames
- Page/Frame size: 1KB

Questions:
1. How many bits for logical address?
2. How many bits for physical address?
3. How many bits for page number and offset?
4. If page table entry is 4 bytes, what is page table size?

Given page table:
Page 0 → Frame 5
Page 1 → Frame 9
Page 2 → Frame 1
Page 3 → Frame 4

Translate logical addresses:
a) 0, b) 1025, c) 2050, d) 3500
```

### Latihan 2: Address Translation

```
SOAL:

System specifications:
- 32-bit logical address
- 4KB page size
- 4 bytes per page table entry

1. Calculate:
   a) Number of bits for page offset
   b) Number of bits for page number
   c) Maximum number of pages per process

2. Using two-level paging:
   - Outer page table: 10 bits
   - Inner page table: 10 bits
   - Offset: 12 bits
   
   Calculate size of each table level.
```

---

## 10. Rangkuman

```
RINGKASAN MANAJEMEN MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ADDRESS BINDING                                                    │
│     • Compile time, load time, execution time                         │
│     • Modern OS uses execution time (dynamic)                         │
│                                                                         │
│  2. LOGICAL vs PHYSICAL                                                │
│     • MMU melakukan translation                                       │
│     • Process melihat logical, hardware melihat physical              │
│                                                                         │
│  3. CONTIGUOUS ALLOCATION                                              │
│     • First-fit, Best-fit, Worst-fit                                  │
│     • External fragmentation problem                                  │
│                                                                         │
│  4. FRAGMENTATION                                                      │
│     • External: free tapi tidak kontinu                               │
│     • Internal: allocated lebih dari needed                           │
│                                                                         │
│  5. PAGING                                                             │
│     • Fixed-size pages and frames                                     │
│     • NO external fragmentation                                       │
│     • Address: page number + offset                                   │
│     • TLB untuk speed up                                              │
│     • Multi-level untuk large address space                          │
│                                                                         │
│  6. SEGMENTATION                                                       │
│     • Variable-size logical units                                     │
│     • User-visible, natural sharing                                   │
│     • External fragmentation possible                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 9.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Intel 64 and IA-32 Architectures Software Developer Manuals.

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Virtual Memory**
- Demand paging
- Page fault handling
- Page replacement algorithms
- Thrashing
- Working set model
