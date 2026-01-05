# Virtual Memory
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Advanced
**Keywords:** virtual memory, demand paging, page fault, page replacement, FIFO, LRU, optimal, thrashing, working set

---

## 1. Konsep Virtual Memory

```
VIRTUAL MEMORY CONCEPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Virtual Memory adalah teknik yang memungkinkan eksekusi proses        │
│  tanpa harus memuat SELURUH proses ke memori.                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TANPA VIRTUAL MEMORY:                                                 │
│                                                                         │
│  ┌────────────────────┐          ┌────────────────────┐                │
│  │   Process (10GB)   │    ✗     │  Physical Memory   │                │
│  │                    │──────────│     (4GB RAM)      │                │
│  │  TIDAK MUAT!       │          │                    │                │
│  └────────────────────┘          └────────────────────┘                │
│                                                                         │
│  DENGAN VIRTUAL MEMORY:                                                │
│                                                                         │
│  ┌────────────────────┐                                                │
│  │   Process (10GB)   │                                                │
│  │  ┌──────────────┐  │          ┌────────────────────┐                │
│  │  │ Active pages │──┼─────────►│  Physical Memory   │                │
│  │  │   (100MB)    │  │          │     (4GB RAM)      │                │
│  │  └──────────────┘  │          └────────────────────┘                │
│  │  ┌──────────────┐  │                    ▲                           │
│  │  │ Inactive     │──┼───────┐            │                           │
│  │  │   pages      │  │       │            │  Swap                     │
│  │  └──────────────┘  │       │            │  in/out                   │
│  └────────────────────┘       │            │                           │
│                               ▼            │                           │
│                        ┌─────────────────────┐                         │
│                        │    DISK (SWAP)      │                         │
│                        │    (Large Storage)  │                         │
│                        └─────────────────────┘                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNTUNGAN VIRTUAL MEMORY:                                            │
│                                                                         │
│  1. Program dapat lebih besar dari physical memory                    │
│  2. Lebih banyak proses di memori (better multiprogramming)           │
│  3. Isolasi memori antar proses (protection)                          │
│  4. Sharing pages antar proses (libraries)                            │
│  5. Less I/O untuk loading program                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Demand Paging

```
DEMAND PAGING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Demand Paging = Load page HANYA KETIKA DIBUTUHKAN.                    │
│  "Lazy loader" - jangan load sampai benar-benar perlu.                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGE TABLE WITH VALID-INVALID BIT:                                    │
│                                                                         │
│     Logical                    Page Table                Physical      │
│     Memory                                                Memory       │
│                                                                         │
│  ┌──────────┐              ┌───────┬────────┬─────┐   ┌──────────┐    │
│  │  Page 0  │              │ Page  │ Frame  │ V/I │   │          │    │
│  ├──────────┤              ├───────┼────────┼─────┤   │  Frame   │    │
│  │  Page 1  │──────────────│   0   │   4    │  V  │──►│    4     │    │
│  ├──────────┤              │   1   │   -    │  I  │   ├──────────┤    │
│  │  Page 2  │              │   2   │   6    │  V  │──►│  Frame   │    │
│  ├──────────┤              │   3   │   -    │  I  │   │    6     │    │
│  │  Page 3  │              │   4   │   9    │  V  │──►├──────────┤    │
│  ├──────────┤              └───────┴────────┴─────┘   │  Frame   │    │
│  │  Page 4  │                                         │    9     │    │
│  └──────────┘              V = Valid (in memory)      └──────────┘    │
│                            I = Invalid (not in mem)                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGE FAULT:                                                           │
│                                                                         │
│  Terjadi ketika proses mengakses page dengan valid bit = I (invalid)  │
│                                                                         │
│  ACCESS PAGE 1 (invalid):                                              │
│                                                                         │
│  1. CPU generates address for page 1                                  │
│  2. Check page table → invalid bit!                                   │
│  3. TRAP to OS (page fault)                                           │
│  4. OS finds page 1 on disk                                           │
│  5. OS allocates free frame                                           │
│  6. OS reads page from disk to frame                                  │
│  7. OS updates page table (frame #, valid=V)                          │
│  8. Restart instruction                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Page Fault Handling

```
PAGE FAULT HANDLING STEPS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  1. Reference ────────────────────────────────────────────────┐   │ │
│  │     │                                                         │   │ │
│  │     ▼                                                         │   │ │
│  │  2. ┌─────────────┐                                           │   │ │
│  │     │ Page Table  │─── invalid ───► 3. Trap (Page Fault)     │   │ │
│  │     └─────────────┘                         │                 │   │ │
│  │           │ valid                           │                 │   │ │
│  │           ▼                                 │                 │   │ │
│  │     Access Memory                           ▼                 │   │ │
│  │                                    4. Find page on disk      │   │ │
│  │                                             │                 │   │ │
│  │                                             ▼                 │   │ │
│  │  6. Reset page table    ◄──────── 5. Bring page into        │   │ │
│  │     (valid bit = V)                  free frame              │   │ │
│  │           │                               ▲                   │   │ │
│  │           ▼                               │                   │   │ │
│  │  7. Restart instruction ─────────────────┘                   │   │ │
│  │                                                               │   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGE FAULT SERVICE TIME:                                              │
│                                                                         │
│  1. Trap to OS: ~1-10 μs                                               │
│  2. Save process state: ~1-10 μs                                       │
│  3. Find page on disk: ~10 μs                                          │
│  4. Issue read from disk: ~10-20 ms (SLOWEST!)                         │
│  5. Wait for disk I/O: included in #4                                  │
│  6. Update page table: ~1-10 μs                                        │
│  7. Restart process: ~1-10 μs                                          │
│                                                                         │
│  TOTAL: ~10-20 ms (mostly disk I/O)                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EFFECTIVE ACCESS TIME (EAT):                                          │
│                                                                         │
│  p = page fault rate (0 ≤ p ≤ 1)                                       │
│  ma = memory access time (e.g., 200 ns)                                │
│  pf = page fault service time (e.g., 8 ms)                             │
│                                                                         │
│  EAT = (1 - p) × ma + p × pf                                           │
│      = (1 - p) × 200ns + p × 8ms                                       │
│                                                                         │
│  Example: p = 0.001 (1 fault per 1000 accesses)                        │
│  EAT = 0.999 × 200 + 0.001 × 8,000,000                                 │
│      = 199.8 + 8000 = 8199.8 ns                                        │
│      = 8.2 μs (40x slower than 200ns!)                                 │
│                                                                         │
│  For acceptable performance (< 10% slowdown):                          │
│  220 > (1-p) × 200 + p × 8,000,000                                     │
│  p < 0.0000025 (less than 1 fault per 400,000 accesses!)              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Page Replacement

```
PAGE REPLACEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Apa yang terjadi jika TIDAK ADA FREE FRAME saat page fault?           │
│                                                                         │
│  Solusi: PAGE REPLACEMENT                                              │
│  Pilih satu page di memory, swap out ke disk, gunakan frame-nya.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGE REPLACEMENT ALGORITHM STEPS:                                     │
│                                                                         │
│  1. Find location of desired page on disk                             │
│  2. Find a FREE frame:                                                 │
│     a) If free frame exists, use it                                   │
│     b) Else, use PAGE REPLACEMENT to select VICTIM                    │
│        - Write victim to disk (if modified)                           │
│        - Update victim's page table (invalid)                         │
│  3. Read desired page into freed frame                                │
│  4. Update page table (frame number, valid)                           │
│  5. Restart the instruction                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MODIFY (DIRTY) BIT:                                                   │
│                                                                         │
│  • Set when page is WRITTEN to                                        │
│  • If dirty bit = 0, page unchanged → no need to write to disk       │
│  • If dirty bit = 1, page modified → must write to disk              │
│                                                                         │
│  Page Table Entry:                                                     │
│  ┌───────────┬───────────┬───────────┬───────────────────────┐        │
│  │  Frame #  │  Valid    │  Dirty    │  Other bits           │        │
│  │           │  (V/I)    │  (0/1)    │  (R, protection...)   │        │
│  └───────────┴───────────┴───────────┴───────────────────────┘        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Page Replacement Algorithms

### 4.1 FIFO (First-In-First-Out)

```
FIFO PAGE REPLACEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Replace page yang PALING LAMA di memory.                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE: 3 frames, reference string: 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 7│
│                                                                         │
│  Ref:  7   0   1   2   0   3   0   4   2   3   0   3   2   1   2   0   7│
│       ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ───│
│  F1: │ 7 │ 7 │ 7 │ 2 │ 2 │ 2 │ 2 │ 4 │ 4 │ 4 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 7│
│  F2: │   │ 0 │ 0 │ 0 │ 0 │ 3 │ 3 │ 3 │ 2 │ 2 │ 2 │ 2 │ 2 │ 1 │ 1 │ 1 │ 1│
│  F3: │   │   │ 1 │ 1 │ 1 │ 1 │ 0 │ 0 │ 0 │ 3 │ 3 │ 3 │ 3 │ 3 │ 2 │ 2 │ 2│
│       ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ───│
│  PF:   *   *   *   *       *   *   *   *   *   *           *   *       *│
│                                                                         │
│  Total Page Faults: 15                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BELADY'S ANOMALY:                                                     │
│                                                                         │
│  Fenomena aneh: lebih banyak frames → lebih banyak page faults!       │
│                                                                         │
│  Reference string: 1 2 3 4 1 2 5 1 2 3 4 5                            │
│                                                                         │
│  3 frames: 9 page faults                                               │
│  4 frames: 10 page faults  ← MORE page faults!                        │
│                                                                         │
│  FIFO is not a stack algorithm, so Belady's anomaly can occur.        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FIFO:                                                                 │
│  (+) Simple to implement (queue)                                      │
│  (-) Belady's anomaly                                                  │
│  (-) Page yang sering digunakan bisa di-replace                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Optimal Algorithm

```
OPTIMAL PAGE REPLACEMENT (OPT / MIN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Replace page yang TIDAK AKAN DIGUNAKAN paling lama ke depan.          │
│  OPTIMAL - menghasilkan page faults paling sedikit.                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE: 3 frames, reference string: 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 7│
│                                                                         │
│  Ref:  7   0   1   2   0   3   0   4   2   3   0   3   2   1   2   0   7│
│       ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ───│
│  F1: │ 7 │ 7 │ 7 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 7│
│  F2: │   │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 4 │ 4 │ 4 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0│
│  F3: │   │   │ 1 │ 1 │ 1 │ 3 │ 3 │ 3 │ 3 │ 3 │ 3 │ 3 │ 3 │ 1 │ 1 │ 1 │ 1│
│       ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ───│
│  PF:   *   *   *   *       *       *           *           *           *│
│                                                                         │
│  At 2: Replace 7 (7 not used until position 16)                       │
│  At 3: Replace 1 (1 not used until position 13)                       │
│  At 4: Replace 0 (0 used at pos 10, 3 at pos 9, 2 at pos 8)           │
│                                                                         │
│  Total Page Faults: 9  (vs 15 for FIFO)                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTIMAL:                                                              │
│  (+) Guaranteed minimum page faults                                   │
│  (+) No Belady's anomaly                                              │
│  (-) IMPOSSIBLE to implement! (need future knowledge)                 │
│                                                                         │
│  Used as BENCHMARK to compare other algorithms.                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 LRU (Least Recently Used)

```
LRU PAGE REPLACEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Replace page yang PALING LAMA TIDAK DIGUNAKAN.                        │
│  Menggunakan past behavior untuk predict future.                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE: 3 frames, reference string: 7 0 1 2 0 3 0 4 2 3 0 3 2 1 2 0 7│
│                                                                         │
│  Ref:  7   0   1   2   0   3   0   4   2   3   0   3   2   1   2   0   7│
│       ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ───│
│  F1: │ 7 │ 7 │ 7 │ 2 │ 2 │ 2 │ 2 │ 4 │ 4 │ 4 │ 0 │ 0 │ 0 │ 1 │ 1 │ 1 │ 1│
│  F2: │   │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 0 │ 3 │ 3 │ 3 │ 3 │ 3 │ 3 │ 0 │ 0│
│  F3: │   │   │ 1 │ 1 │ 1 │ 3 │ 3 │ 3 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 2 │ 7│
│       ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ─── ───│
│  PF:   *   *   *   *       *       *   *   *   *           *       *   *│
│                                                                         │
│  At 2: 7 is LRU (used at pos 0), 0 at pos 1, 1 at pos 2               │
│  At 3: Replace 1 (used at pos 2, older than 2 at pos 3, 0 at pos 4)   │
│                                                                         │
│  Total Page Faults: 12                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LRU IMPLEMENTATION:                                                   │
│                                                                         │
│  1. COUNTER Implementation:                                            │
│     • Setiap page entry punya counter                                 │
│     • CPU clock increment setiap memory reference                     │
│     • Copy clock ke counter saat page accessed                        │
│     • Replace page dengan counter terkecil                            │
│     (-) Perlu search semua entries                                    │
│                                                                         │
│  2. STACK Implementation:                                              │
│     • Stack of page numbers                                           │
│     • Saat page accessed, pindah ke top of stack                      │
│     • Bottom of stack = LRU                                           │
│     (-) Expensive update (doubly linked list)                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LRU:                                                                  │
│  (+) Good approximation of optimal                                    │
│  (+) No Belady's anomaly (stack algorithm)                            │
│  (-) Expensive to implement precisely                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.4 LRU Approximation Algorithms

```
LRU APPROXIMATION ALGORITHMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Implementasi LRU murni mahal. Gunakan approximation dengan           │
│  REFERENCE BIT dari hardware.                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. REFERENCE BIT ALGORITHM:                                           │
│                                                                         │
│     • Setiap page punya reference bit (R)                             │
│     • Hardware sets R = 1 when page accessed                          │
│     • Replace page with R = 0                                         │
│                                                                         │
│     Pros: Simple                                                       │
│     Cons: Hanya tahu "recently used" vs "not recently used"           │
│           Tidak tahu ordering                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. SECOND-CHANCE (Clock) ALGORITHM:                                   │
│                                                                         │
│     FIFO + reference bit                                               │
│                                                                         │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │                                                              │   │
│     │  Circular queue of pages (like clock hand):                 │   │
│     │                                                              │   │
│     │              ┌───┐                                          │   │
│     │          ┌───│R=0│◄── Clock hand points here               │   │
│     │          │   └───┘                                          │   │
│     │      ┌───┘        └───┐                                     │   │
│     │      │ R=1        R=1 │                                     │   │
│     │      └───┐        ┌───┘                                     │   │
│     │          │   ┌───┘                                          │   │
│     │          └───│R=0│                                          │   │
│     │              └───┘                                          │   │
│     │                                                              │   │
│     │  Algorithm:                                                  │   │
│     │  1. If R = 0: replace this page                             │   │
│     │  2. If R = 1: set R = 0, advance clock, repeat              │   │
│     │                                                              │   │
│     └─────────────────────────────────────────────────────────────┘   │
│                                                                         │
│     "Second chance" - jika page digunakan, dapat kesempatan kedua     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. ENHANCED SECOND-CHANCE:                                            │
│                                                                         │
│     Gunakan REFERENCE bit (R) dan MODIFY bit (M):                      │
│                                                                         │
│     ┌───────┬───────┬──────────────────────────────────────────────┐  │
│     │   R   │   M   │  Description                                 │  │
│     ├───────┼───────┼──────────────────────────────────────────────┤  │
│     │   0   │   0   │  Not recent, not modified (BEST victim)     │  │
│     │   0   │   1   │  Not recent, modified                       │  │
│     │   1   │   0   │  Recent, not modified                       │  │
│     │   1   │   1   │  Recent, modified (WORST victim)            │  │
│     └───────┴───────┴──────────────────────────────────────────────┘  │
│                                                                         │
│     Prefer (0,0) karena tidak perlu write ke disk                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Comparison of Algorithms

```
ALGORITHM COMPARISON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────┬──────────────────┬──────────────────┬────────────────┐ │
│  │ Algorithm  │ Page Faults      │ Belady's Anomaly │ Implementation │ │
│  ├────────────┼──────────────────┼──────────────────┼────────────────┤ │
│  │ FIFO       │ High             │ Yes              │ Simple (queue) │ │
│  │ OPT        │ Lowest (optimal) │ No               │ Impossible     │ │
│  │ LRU        │ Good             │ No               │ Expensive      │ │
│  │ Clock      │ Good (≈ LRU)     │ No               │ Moderate       │ │
│  └────────────┴──────────────────┴──────────────────┴────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGE FAULT vs FRAMES (typical behavior):                              │
│                                                                         │
│  Page                                                                  │
│  Faults                                                                │
│    ▲                                                                   │
│    │                                                                   │
│    │ ◄── FIFO (may have anomalies)                                    │
│    │ ◄── LRU                                                          │
│    │ ◄── OPT (best)                                                   │
│    │ \                                                                 │
│    │  \                                                                │
│    │   \  \                                                            │
│    │    \  \                                                           │
│    │     \  \                                                          │
│    │      \  \_____                                                    │
│    │       \______\_______                                             │
│    │                                                                   │
│    └──────────────────────────────────────────────────────► Frames    │
│                                                                         │
│  As frames increase, page faults generally decrease                   │
│  (except Belady's anomaly in FIFO)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Frame Allocation

```
FRAME ALLOCATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Bagaimana membagi frames ke multiple processes?                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. EQUAL ALLOCATION:                                                  │
│                                                                         │
│     m = total frames, n = processes                                    │
│     Each process gets m/n frames                                       │
│                                                                         │
│     Example: 100 frames, 5 processes → 20 frames each                 │
│                                                                         │
│     (+) Simple, fair                                                   │
│     (-) Ignores process size differences                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. PROPORTIONAL ALLOCATION:                                           │
│                                                                         │
│     Allocate based on process size                                    │
│                                                                         │
│     si = size of process i                                             │
│     S = Σ si (total size)                                              │
│     m = total frames                                                   │
│                                                                         │
│     Frames for process i = (si / S) × m                               │
│                                                                         │
│     Example: m = 64 frames                                             │
│     P1 size = 10KB, P2 size = 127KB                                   │
│     P1 frames = (10/137) × 64 ≈ 5                                     │
│     P2 frames = (127/137) × 64 ≈ 59                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GLOBAL vs LOCAL REPLACEMENT:                                          │
│                                                                         │
│  GLOBAL:                                                               │
│  • Process can replace frames from ANY process                        │
│  • Better throughput                                                  │
│  • Process has less control over page fault rate                     │
│                                                                         │
│  LOCAL:                                                                │
│  • Process can only replace its OWN frames                            │
│  • More predictable behavior                                          │
│  • May underutilize memory                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Thrashing

```
THRASHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Thrashing = process menghabiskan lebih banyak waktu untuk PAGING     │
│  daripada untuk EKSEKUSI.                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  THRASHING SCENARIO:                                                   │
│                                                                         │
│  1. CPU scheduler sees low CPU utilization                            │
│  2. Increases degree of multiprogramming (more processes)             │
│  3. More processes → more page faults                                 │
│  4. Processes wait for paging → CPU utilization drops                 │
│  5. Scheduler adds MORE processes...                                  │
│  6. VICIOUS CYCLE → THRASHING                                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  CPU                                                               │ │
│  │  Utilization                                                       │ │
│  │     ▲                                                              │ │
│  │     │              ______                                          │ │
│  │     │             /      \                                         │ │
│  │     │            /        \                                        │ │
│  │     │           /          \                                       │ │
│  │     │          /            \__ Thrashing                         │ │
│  │     │         /                \                                   │ │
│  │     │        /                  \__________                        │ │
│  │     │       /                                                      │ │
│  │     │______/                                                       │ │
│  │     └────────────────────────────────────────────────► Degree of  │ │
│  │                                                    Multiprogramming│ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAUSE: Process tidak memiliki cukup frames untuk "locality"          │
│                                                                         │
│  SOLUTION:                                                             │
│  • Reduce degree of multiprogramming                                  │
│  • Use LOCAL replacement (limit damage)                               │
│  • Working Set Model                                                  │
│  • Page Fault Frequency (PFF)                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Working Set Model

```
WORKING SET MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Working Set = set of pages yang digunakan dalam Δ time units.         │
│  Berdasarkan LOCALITY of reference.                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LOCALITY OF REFERENCE:                                                │
│                                                                         │
│  Temporal Locality: Jika page diakses, kemungkinan diakses lagi       │
│  Spatial Locality: Jika page diakses, pages di sekitarnya juga        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WORKING SET DEFINITION:                                               │
│                                                                         │
│  WS(t, Δ) = set of pages referenced in time interval (t-Δ, t]         │
│                                                                         │
│  Example: Δ = 10 references, at time t:                               │
│  Reference string: ... 1 2 3 4 2 1 3 4 5 6 | (current time t)         │
│                         └─────── Δ = 10 ───┘                           │
│                                                                         │
│  WS(t, 10) = {1, 2, 3, 4, 5, 6}                                        │
│  Working Set Size (WSS) = 6                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WORKING SET MODEL STRATEGY:                                           │
│                                                                         │
│  D = Σ WSSi (total demand for all processes)                          │
│  m = total available frames                                           │
│                                                                         │
│  If D > m → THRASHING will occur!                                     │
│                                                                         │
│  Solution:                                                             │
│  • Allocate WSSi frames to each process                               │
│  • If D > m, suspend some processes                                   │
│  • Each process has "enough" frames for its working set              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGE FAULT FREQUENCY (PFF):                                           │
│                                                                         │
│  Simpler approach - monitor page fault rate                           │
│                                                                         │
│  Page                                                                  │
│  Fault                                                                 │
│  Rate     ▲                                                            │
│           │───── Upper bound (too high, needs more frames)             │
│           │                                                            │
│           │         \  acceptable                                      │
│           │          \ range                                           │
│           │           \                                                │
│           │───── Lower bound (too low, can give away frames)          │
│           │                                                            │
│           └───────────────────────────────────────────► Frames        │
│                                                                         │
│  If rate > upper: allocate more frames                                 │
│  If rate < lower: deallocate frames                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Page Replacement

```
SOAL:

Reference string: 1 2 3 4 1 2 5 1 2 3 4 5

For 3 frames and 4 frames, calculate page faults for:
a) FIFO
b) OPT
c) LRU

Show Belady's anomaly if present.
```

### Latihan 2: EAT Calculation

```
SOAL:

Given:
- Memory access time: 100 ns
- Page fault service time: 10 ms
- Page fault rate: 1 per 1000 accesses

1. Calculate Effective Access Time (EAT)
2. What should page fault rate be for EAT < 110 ns?
3. If TLB hit takes 10 ns and TLB hit ratio = 98%,
   calculate new EAT (assume no page faults).
```

---

## 10. Rangkuman

```
RINGKASAN VIRTUAL MEMORY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VIRTUAL MEMORY                                                     │
│     • Eksekusi tanpa load seluruh program                             │
│     • Program bisa lebih besar dari RAM                               │
│                                                                         │
│  2. DEMAND PAGING                                                      │
│     • Load page hanya saat dibutuhkan                                 │
│     • Page fault → load dari disk                                     │
│                                                                         │
│  3. PAGE REPLACEMENT ALGORITHMS                                        │
│     • FIFO: simple, Belady's anomaly                                  │
│     • OPT: optimal, tapi impossible                                   │
│     • LRU: good, tapi expensive                                       │
│     • Clock: practical LRU approximation                              │
│                                                                         │
│  4. FRAME ALLOCATION                                                   │
│     • Equal vs Proportional                                           │
│     • Global vs Local replacement                                     │
│                                                                         │
│  5. THRASHING                                                          │
│     • Paging > executing                                              │
│     • Caused by too little frames                                     │
│     • Solution: Working Set, PFF                                      │
│                                                                         │
│  6. WORKING SET MODEL                                                  │
│     • Based on locality of reference                                  │
│     • Allocate enough frames per process                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 10.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Denning, P.J. (1968). The working set model for program behavior. *Communications of the ACM*.

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**File System**
- File concept and attributes
- File operations
- Directory structure
- File system implementation
- Disk scheduling
