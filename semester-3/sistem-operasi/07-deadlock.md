# Deadlock
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Advanced
**Keywords:** deadlock, circular wait, resource allocation graph, banker's algorithm, prevention, avoidance, detection, recovery

---

## 1. Konsep Deadlock

```
DEFINISI DEADLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEADLOCK adalah situasi di mana setiap proses dalam sekumpulan       │
│  proses MENUNGGU event yang hanya bisa di-trigger oleh proses         │
│  lain dalam kumpulan tersebut.                                         │
│                                                                         │
│  Semua proses BLOCKED - tidak ada yang bisa progress.                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH SEDERHANA:                                                     │
│                                                                         │
│  ┌─────────────┐                          ┌─────────────┐              │
│  │  Process A  │                          │  Process B  │              │
│  │             │   "I need Resource 2"    │             │              │
│  │  HOLDS:     │ ────────────────────────►│  HOLDS:     │              │
│  │  Resource 1 │                          │  Resource 2 │              │
│  │             │◄──────────────────────── │             │              │
│  │  WANTS:     │   "I need Resource 1"    │  WANTS:     │              │
│  │  Resource 2 │                          │  Resource 1 │              │
│  └─────────────┘                          └─────────────┘              │
│                                                                         │
│  HASIL: Kedua proses BLOCKED selamanya!                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REAL-WORLD ANALOGY:                                                   │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                    TRAFFIC DEADLOCK                             │   │
│  │                                                                 │   │
│  │                         ▲                                       │   │
│  │                    ┌────┴────┐                                  │   │
│  │               ◄────│ CAR A   │────►                             │   │
│  │                    └────┬────┘                                  │   │
│  │      ┌────────┐         │         ┌────────┐                   │   │
│  │ ◄────│ CAR B  │◄────────┼────────►│ CAR D  │────►              │   │
│  │      └────────┘         │         └────────┘                   │   │
│  │                    ┌────┴────┐                                  │   │
│  │               ◄────│ CAR C   │────►                             │   │
│  │                    └─────────┘                                  │   │
│  │                         ▼                                       │   │
│  │                                                                 │   │
│  │  Each car waiting for the car ahead to move!                   │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Necessary Conditions (Kondisi Perlu)

```
EMPAT KONDISI PERLU UNTUK DEADLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Deadlock HANYA DAPAT TERJADI jika SEMUA 4 kondisi ini terpenuhi      │
│  secara BERSAMAAN:                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. MUTUAL EXCLUSION                                                   │
│     ─────────────────────                                              │
│     • Resource hanya bisa digunakan oleh satu proses pada satu waktu  │
│     • Contoh: printer, file dengan write lock                        │
│                                                                         │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  Resource R  ◄─── Only ONE process can use                  │    │
│     │      │                                                      │    │
│     │      ▼                                                      │    │
│     │  [Process P1]  → using                                      │    │
│     │  [Process P2]  → waiting                                    │    │
│     │  [Process P3]  → waiting                                    │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. HOLD AND WAIT                                                      │
│     ─────────────────                                                  │
│     • Proses memegang resource sambil menunggu resource lain          │
│                                                                         │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  Process P1                                                 │    │
│     │      │                                                      │    │
│     │      ├── HOLDS: Resource R1                                 │    │
│     │      │                                                      │    │
│     │      └── WAITING FOR: Resource R2                           │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. NO PREEMPTION                                                      │
│     ───────────────                                                    │
│     • Resource tidak bisa diambil paksa dari proses yang memegangnya  │
│     • Hanya proses pemilik yang bisa release                          │
│                                                                         │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  Process P1 holding Resource R                              │    │
│     │      │                                                      │    │
│     │      └── Cannot be FORCED to release                        │    │
│     │          Must voluntarily release when done                 │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. CIRCULAR WAIT                                                      │
│     ─────────────────                                                  │
│     • Ada rantai proses P0, P1, ..., Pn dimana:                       │
│       - P0 menunggu resource dari P1                                  │
│       - P1 menunggu resource dari P2                                  │
│       - ...                                                            │
│       - Pn menunggu resource dari P0                                  │
│                                                                         │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │                                                             │    │
│     │        [P0]────wants────►[R1]◄────holds────[P1]            │    │
│     │          ▲                                    │             │    │
│     │          │                                    │             │    │
│     │        holds                                wants           │    │
│     │          │                                    │             │    │
│     │          │                                    ▼             │    │
│     │        [R0]◄────────wants────────────────[P2]              │    │
│     │          ▲                                    │             │    │
│     │          │                                  holds           │    │
│     │        holds                                  │             │    │
│     │          │                                    ▼             │    │
│     │        [Pn]◄─────────wants─────────────────[R2]            │    │
│     │                                                             │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Resource Allocation Graph (RAG)

```
RESOURCE ALLOCATION GRAPH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI:                                                               │
│                                                                         │
│  ○ = Process                                                           │
│  □ = Resource type                                                     │
│  • = Resource instance (di dalam □)                                    │
│                                                                         │
│  ○ ──────► □  =  Request edge (process wants resource)                │
│  □ ──────► ○  =  Assignment edge (resource assigned to process)       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 1: NO DEADLOCK                                                 │
│                                                                         │
│        R1                R2                                            │
│      ┌────┐            ┌────┐                                          │
│      │ •  │            │ • •│                                          │
│      └──┬─┘            └─┬──┘                                          │
│         │                │                                              │
│    assigned          assigned                                          │
│         │                │                                              │
│         ▼                ▼                                              │
│        (P1)            (P2)                                            │
│         │                                                               │
│      request                                                           │
│         │                                                               │
│         ▼                                                               │
│        R2 (has more instances available)                               │
│                                                                         │
│  P1 requesting R2, but R2 has 2 instances and only 1 assigned          │
│  → P1 can get R2 → NO DEADLOCK                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 2: DEADLOCK                                                    │
│                                                                         │
│        R1                R2                                            │
│      ┌────┐            ┌────┐                                          │
│      │ •  │            │ •  │     (single instance each)               │
│      └────┘            └────┘                                          │
│       │ ▲               │ ▲                                            │
│       │ │               │ │                                            │
│  assign request    assign request                                      │
│       │ │               │ │                                            │
│       ▼ │               ▼ │                                            │
│       (P1)────────────►(P2)                                           │
│        ▲                 │                                              │
│        │                 │                                              │
│        └─────────────────┘                                             │
│                                                                         │
│  P1 holds R1, wants R2                                                 │
│  P2 holds R2, wants R1                                                 │
│  CYCLE detected → DEADLOCK!                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RULE:                                                                 │
│  • Single instance per resource type: cycle = deadlock                │
│  • Multiple instances: cycle = possible deadlock (not certain)        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Methods for Handling Deadlock

```
STRATEGI MENANGANI DEADLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PREVENTION   - Pastikan minimal satu kondisi perlu tidak terpenuhi │
│  2. AVOIDANCE    - Jangan alokasi resource jika bisa menyebabkan deadlock│
│  3. DETECTION    - Biarkan deadlock terjadi, lalu deteksi dan recover  │
│  4. IGNORE       - Abaikan (Ostrich Algorithm) - used by most OS       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                        PREVENTION                                      │
│                          │ ▲                                           │
│                          │ │                                           │
│  Before deadlock ◄───────┘ │                                           │
│  can occur               │ │                                           │
│                          │ │                                           │
│                        AVOIDANCE                                       │
│                          │ ▲                                           │
│                          │ │                                           │
│  During resource ◄───────┘ │                                           │
│  allocation              │ │                                           │
│                          │ │                                           │
│                        DETECTION &                                     │
│                        RECOVERY                                        │
│                          │                                             │
│                          ▼                                             │
│  After deadlock ◄─────────                                            │
│  has occurred                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Deadlock Prevention

```
DEADLOCK PREVENTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Cegah salah satu dari 4 kondisi perlu:                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. PREVENT MUTUAL EXCLUSION                                           │
│     ─────────────────────────                                          │
│     • Tidak selalu mungkin - beberapa resource memang exclusive       │
│     • Solusi: gunakan sharable resources jika memungkinkan            │
│     • Contoh: read-only files bisa di-share                           │
│                                                                         │
│     Praktis: SULIT untuk dicegah                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. PREVENT HOLD AND WAIT                                              │
│     ────────────────────────                                           │
│                                                                         │
│     Opsi A: Request semua resources sekaligus di awal                 │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  // Request ALL resources at start                          │    │
│     │  acquire(R1, R2, R3);  // All or nothing                    │    │
│     │  // Do work                                                  │    │
│     │  release(R1, R2, R3);                                        │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│     Opsi B: Release semua sebelum request baru                        │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  // Release before requesting more                          │    │
│     │  acquire(R1);                                                │    │
│     │  // Work with R1                                             │    │
│     │  release(R1);                                                │    │
│     │  acquire(R2);  // Can now request R2                         │    │
│     │  // Work with R2                                             │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│     (-) Low resource utilization                                      │
│     (-) Starvation possible                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. ALLOW PREEMPTION                                                   │
│     ──────────────────                                                 │
│     • Jika proses request resource yang tidak available,              │
│       ambil paksa resources yang dipegang proses lain                 │
│                                                                         │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  P1 holds R1, wants R2                                       │    │
│     │  R2 held by P2                                               │    │
│     │                                                              │    │
│     │  Option 1: P1 releases R1, waits for both R1 and R2         │    │
│     │  Option 2: Preempt R2 from P2, give to P1                   │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│     • Praktis untuk resources dengan state yang bisa disimpan         │
│       (CPU registers, memory)                                         │
│     • Tidak praktis untuk printer, tape drive                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. PREVENT CIRCULAR WAIT                                              │
│     ───────────────────────                                            │
│     • Beri ordering/numbering pada resources                          │
│     • Proses harus request resources dalam urutan menaik              │
│                                                                         │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  Resources ordering: R1=1, R2=2, R3=3, R4=4                 │    │
│     │                                                              │    │
│     │  ALLOWED: acquire(R1), then acquire(R3)  // 1 < 3           │    │
│     │  NOT ALLOWED: acquire(R3), then acquire(R1)  // 3 > 1      │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│     WHY IT WORKS:                                                     │
│     ┌────────────────────────────────────────────────────────────┐    │
│     │  If P1 holds Ri and wants Rj, then i < j                    │    │
│     │  If P2 holds Rj and wants Rk, then j < k                    │    │
│     │  ...                                                         │    │
│     │  For circular wait: Pn holds Rz and wants Ri                │    │
│     │  But z < ... < k < j < i, so z < i                          │    │
│     │  Pn cannot want Ri if it holds Rz where z > i               │    │
│     │  CONTRADICTION → No circular wait possible!                 │    │
│     └────────────────────────────────────────────────────────────┘    │
│                                                                         │
│     Ini adalah metode PALING PRAKTIS untuk prevention                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Deadlock Avoidance

```
DEADLOCK AVOIDANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Sistem memiliki informasi tentang maximum resource needs.             │
│  Hanya grant request jika sistem tetap dalam SAFE STATE.               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SAFE STATE:                                                           │
│  • Ada urutan eksekusi semua proses (safe sequence) sehingga          │
│    setiap proses bisa mendapat resources yang dibutuhkan              │
│  • Jika safe state → NO DEADLOCK (guaranteed)                         │
│  • Jika unsafe state → MIGHT lead to deadlock                         │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                     ALL STATES                          │   │   │
│  │  │    ┌────────────────────────────────────────────────┐  │   │   │
│  │  │    │              SAFE STATES                       │  │   │   │
│  │  │    │                                                │  │   │   │
│  │  │    │      (Deadlock free guaranteed)               │  │   │   │
│  │  │    │                                                │  │   │   │
│  │  │    └────────────────────────────────────────────────┘  │   │   │
│  │  │                                                         │   │   │
│  │  │    ┌────────────────────────────────────────────────┐  │   │   │
│  │  │    │            UNSAFE STATES                       │  │   │   │
│  │  │    │    ┌──────────────────────────────────────┐   │  │   │   │
│  │  │    │    │         DEADLOCK                     │   │  │   │   │
│  │  │    │    └──────────────────────────────────────┘   │  │   │   │
│  │  │    └────────────────────────────────────────────────┘  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNSAFE ≠ DEADLOCK, tapi UNSAFE bisa menyebabkan DEADLOCK             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.1 Banker's Algorithm

```
BANKER'S ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Algoritma untuk menentukan apakah grant request akan aman.            │
│  Membutuhkan informasi: Max, Allocation, Need, Available.              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA STRUCTURES:                                                      │
│                                                                         │
│  n = number of processes                                               │
│  m = number of resource types                                          │
│                                                                         │
│  Available[m]        - Jumlah resource tersedia untuk setiap tipe     │
│  Max[n][m]          - Maximum resource yang bisa diminta tiap proses  │
│  Allocation[n][m]   - Resource yang sedang dialokasikan ke proses     │
│  Need[n][m]         - Sisa resource yang dibutuhkan                   │
│                       Need[i][j] = Max[i][j] - Allocation[i][j]        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                               │
│                                                                         │
│  5 Processes: P0, P1, P2, P3, P4                                       │
│  3 Resource types: A (10), B (5), C (7)                                │
│                                                                         │
│           Allocation     Max         Available                         │
│              A B C      A B C          A B C                           │
│         ┌─────────┐  ┌─────────┐    ┌─────────┐                       │
│     P0  │ 0 1 0   │  │ 7 5 3   │    │ 3 3 2   │                       │
│     P1  │ 2 0 0   │  │ 3 2 2   │    └─────────┘                       │
│     P2  │ 3 0 2   │  │ 9 0 2   │                                       │
│     P3  │ 2 1 1   │  │ 2 2 2   │                                       │
│     P4  │ 0 0 2   │  │ 4 3 3   │                                       │
│         └─────────┘  └─────────┘                                       │
│                                                                         │
│  Need = Max - Allocation:                                              │
│                                                                         │
│              Need                                                      │
│              A B C                                                     │
│         ┌─────────┐                                                    │
│     P0  │ 7 4 3   │                                                    │
│     P1  │ 1 2 2   │                                                    │
│     P2  │ 6 0 0   │                                                    │
│     P3  │ 0 1 1   │                                                    │
│     P4  │ 4 3 1   │                                                    │
│         └─────────┘                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SAFETY ALGORITHM:                                                     │
│                                                                         │
│  1. Let Work = Available, Finish[i] = false for all i                 │
│                                                                         │
│  2. Find process i such that:                                          │
│     • Finish[i] = false                                                │
│     • Need[i] ≤ Work                                                   │
│     If no such i exists, go to step 4                                  │
│                                                                         │
│  3. Work = Work + Allocation[i]                                        │
│     Finish[i] = true                                                   │
│     Go to step 2                                                       │
│                                                                         │
│  4. If Finish[i] = true for all i, system is in SAFE STATE            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RUNNING THE EXAMPLE:                                                  │
│                                                                         │
│  Work = [3, 3, 2]                                                      │
│                                                                         │
│  Step 1: Find process where Need ≤ Work                                │
│          P1: Need[1,2,2] ≤ Work[3,3,2]? YES                           │
│          Execute P1, Work = [3,3,2] + [2,0,0] = [5,3,2]               │
│                                                                         │
│  Step 2: P3: Need[0,1,1] ≤ Work[5,3,2]? YES                           │
│          Execute P3, Work = [5,3,2] + [2,1,1] = [7,4,3]               │
│                                                                         │
│  Step 3: P4: Need[4,3,1] ≤ Work[7,4,3]? YES                           │
│          Execute P4, Work = [7,4,3] + [0,0,2] = [7,4,5]               │
│                                                                         │
│  Step 4: P2: Need[6,0,0] ≤ Work[7,4,5]? YES                           │
│          Execute P2, Work = [7,4,5] + [3,0,2] = [10,4,7]              │
│                                                                         │
│  Step 5: P0: Need[7,4,3] ≤ Work[10,4,7]? YES                          │
│          Execute P0, Work = [10,4,7] + [0,1,0] = [10,5,7]             │
│                                                                         │
│  SAFE SEQUENCE: <P1, P3, P4, P2, P0>                                  │
│  System is in SAFE STATE                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Resource-Request Algorithm

```
RESOURCE-REQUEST ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ketika proses Pi meminta resources Request[i]:                        │
│                                                                         │
│  1. If Request[i] > Need[i], ERROR (exceeds maximum claim)            │
│                                                                         │
│  2. If Request[i] > Available, Pi must WAIT                           │
│                                                                         │
│  3. PRETEND to allocate:                                               │
│     Available = Available - Request[i]                                 │
│     Allocation[i] = Allocation[i] + Request[i]                        │
│     Need[i] = Need[i] - Request[i]                                    │
│                                                                         │
│  4. Run SAFETY ALGORITHM:                                              │
│     • If SAFE: grant request (keep changes)                           │
│     • If UNSAFE: deny request (rollback changes), Pi must wait        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                               │
│                                                                         │
│  P1 requests (1, 0, 2)                                                 │
│                                                                         │
│  Check: Request[1,0,2] ≤ Need[1,2,2]? YES (for P1)                    │
│  Check: Request[1,0,2] ≤ Available[3,3,2]? YES                        │
│                                                                         │
│  Pretend to allocate:                                                  │
│  Available = [3,3,2] - [1,0,2] = [2,3,0]                              │
│  Allocation[P1] = [2,0,0] + [1,0,2] = [3,0,2]                         │
│  Need[P1] = [1,2,2] - [1,0,2] = [0,2,0]                               │
│                                                                         │
│  Run Safety Algorithm with new state...                               │
│  → Still SAFE → GRANT REQUEST                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Deadlock Detection

```
DEADLOCK DETECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Biarkan deadlock terjadi, lalu deteksi dan recover.                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DETECTION ALGORITHM (Similar to Safety Algorithm):                    │
│                                                                         │
│  1. Let Work = Available                                               │
│     For each process i:                                                │
│       If Allocation[i] ≠ 0, then Finish[i] = false                    │
│       Else Finish[i] = true                                            │
│                                                                         │
│  2. Find process i such that:                                          │
│     • Finish[i] = false                                                │
│     • Request[i] ≤ Work                                                │
│     If no such i, go to step 4                                         │
│                                                                         │
│  3. Work = Work + Allocation[i]                                        │
│     Finish[i] = true                                                   │
│     Go to step 2                                                       │
│                                                                         │
│  4. If Finish[i] = false for some i, system is DEADLOCKED            │
│     Those processes with Finish[i] = false are in deadlock            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHEN TO RUN DETECTION?                                                │
│                                                                         │
│  • Every resource request (expensive!)                                 │
│  • Periodically (every N minutes)                                      │
│  • When CPU utilization drops below threshold                         │
│                                                                         │
│  Trade-off: Detection frequency vs Detection cost                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Deadlock Recovery

```
DEADLOCK RECOVERY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Setelah deadlock terdeteksi, bagaimana recover?                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. PROCESS TERMINATION                                                │
│     ─────────────────────                                              │
│                                                                         │
│     a) Abort ALL deadlocked processes                                 │
│        (+) Simple, guaranteed to break deadlock                       │
│        (-) Expensive (lose all work)                                  │
│                                                                         │
│     b) Abort ONE process at a time until deadlock broken              │
│        (+) More conservative                                          │
│        (-) Need to run detection after each abort                     │
│                                                                         │
│     Mana yang di-abort duluan? (VICTIM SELECTION):                    │
│     • Priority (lowest priority first)                                │
│     • Progress (least work done)                                      │
│     • Resources held (most resources → release more)                  │
│     • Resources needed (most needed → harder to complete)             │
│     • Starvation (how many times aborted)                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. RESOURCE PREEMPTION                                                │
│     ───────────────────────                                            │
│                                                                         │
│     Ambil resource dari proses untuk diberikan ke proses lain.        │
│                                                                         │
│     Issues:                                                            │
│     a) VICTIM SELECTION                                                │
│        Which process and which resource to preempt?                   │
│                                                                         │
│     b) ROLLBACK                                                        │
│        Proses harus di-rollback ke safe state                         │
│        Total rollback (restart) paling simple tapi expensive          │
│                                                                         │
│     c) STARVATION                                                      │
│        Proses yang sama mungkin selalu jadi victim                    │
│        Solusi: limit how many times a process can be victim           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RECOVERY COMPARISON:                                                  │
│                                                                         │
│  ┌─────────────────┬───────────────────────────────────────────────┐  │
│  │ Method          │ Pros / Cons                                   │  │
│  ├─────────────────┼───────────────────────────────────────────────┤  │
│  │ Abort all       │ Simple, but expensive                        │  │
│  │ Abort one-by-one│ Less costly, but overhead                    │  │
│  │ Preemption      │ No kill, but complex rollback                │  │
│  └─────────────────┴───────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Comparison of Methods

```
PERBANDINGAN METODE HANDLING DEADLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────┬────────────┬────────────┬────────────┬────────────┐   │
│  │  Aspect    │ Prevention │ Avoidance  │ Detection  │   Ignore   │   │
│  ├────────────┼────────────┼────────────┼────────────┼────────────┤   │
│  │ When       │ Design     │ Runtime    │ After      │ Never      │   │
│  │            │ time       │ (before    │ deadlock   │            │   │
│  │            │            │ allocate)  │            │            │   │
│  ├────────────┼────────────┼────────────┼────────────┼────────────┤   │
│  │ Info       │ Resource   │ Max needs  │ Current    │ None       │   │
│  │ needed     │ properties │            │ state      │            │   │
│  ├────────────┼────────────┼────────────┼────────────┼────────────┤   │
│  │ Overhead   │ Low        │ High       │ Medium     │ None       │   │
│  │            │ (design)   │ (each req) │ (periodic) │            │   │
│  ├────────────┼────────────┼────────────┼────────────┼────────────┤   │
│  │ Resource   │ Low        │ Conservative│ High      │ High       │   │
│  │ utilization│            │            │            │            │   │
│  ├────────────┼────────────┼────────────┼────────────┼────────────┤   │
│  │ Used in    │ Some       │ Safety-    │ Database   │ Most       │   │
│  │            │ embedded   │ critical   │ systems    │ general    │   │
│  │            │ systems    │ systems    │            │ purpose OS │   │
│  └────────────┴────────────┴────────────┴────────────┴────────────┘   │
│                                                                         │
│  MOST OPERATING SYSTEMS USE "IGNORE" (Ostrich Algorithm):             │
│  • Deadlock occurrence is rare                                        │
│  • Cost of prevention/avoidance/detection outweighs deadlock cost    │
│  • User reboot if stuck                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Konsep

```
SOAL:

1. Sebutkan dan jelaskan 4 kondisi perlu untuk deadlock!

2. Gambarkan Resource Allocation Graph untuk skenario berikut:
   - P1 holds R1 and requests R2
   - P2 holds R2 and requests R3
   - P3 holds R3 and requests R1
   Apakah terjadi deadlock? Mengapa?

3. Bagaimana resource ordering mencegah circular wait?

4. Apa perbedaan safe state dan unsafe state?
```

### Latihan 2: Banker's Algorithm

```
SOAL:

Given:
5 processes (P0-P4), 3 resource types (A, B, C)
Total resources: A=10, B=5, C=7

         Allocation    Max
            A B C     A B C
    P0      0 1 0     7 5 3
    P1      3 0 2     3 2 2
    P2      3 0 2     9 0 2
    P3      2 1 1     4 2 2
    P4      0 0 2     5 3 3

Available: A=2, B=3, C=0

Questions:
a) Calculate Need matrix
b) Is the system in safe state? Find safe sequence.
c) If P1 requests (1, 0, 2), can it be granted?
```

---

## 11. Rangkuman

```
RINGKASAN DEADLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEADLOCK = Semua proses blocked, menunggu satu sama lain          │
│                                                                         │
│  2. 4 KONDISI PERLU:                                                   │
│     • Mutual Exclusion                                                 │
│     • Hold and Wait                                                    │
│     • No Preemption                                                    │
│     • Circular Wait                                                    │
│                                                                         │
│  3. RESOURCE ALLOCATION GRAPH                                          │
│     • Cycle dengan single instance = deadlock                         │
│     • Cycle dengan multiple instances = possible deadlock             │
│                                                                         │
│  4. PREVENTION                                                         │
│     • Negate one of 4 conditions                                      │
│     • Resource ordering paling praktis                                │
│                                                                         │
│  5. AVOIDANCE (Banker's Algorithm)                                     │
│     • Require max claims                                               │
│     • Only allocate if stays in safe state                            │
│                                                                         │
│  6. DETECTION                                                          │
│     • Find cycles in wait-for graph                                   │
│     • Run periodically or on low CPU                                  │
│                                                                         │
│  7. RECOVERY                                                           │
│     • Process termination (abort)                                     │
│     • Resource preemption (rollback)                                  │
│                                                                         │
│  8. MOST OS: IGNORE (deadlock rare, handle manually)                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 8.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Coffman, E.G., Elphick, M., Shoshani, A. (1971). System Deadlocks. *ACM Computing Surveys*.

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Manajemen Memori**
- Memory allocation strategies
- Contiguous allocation
- Paging
- Segmentation
- Fragmentation
