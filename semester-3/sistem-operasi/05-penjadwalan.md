# Penjadwalan CPU (CPU Scheduling)
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** CPU scheduling, FCFS, SJF, RR, priority, preemptive, non-preemptive, dispatcher, turnaround time, waiting time

---

## 1. Konsep Penjadwalan CPU

```
KONSEP DASAR CPU SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CPU Scheduling adalah pemilihan proses mana yang akan dieksekusi      │
│  oleh CPU dari ready queue.                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN CPU SCHEDULING:                                                │
│                                                                         │
│  1. Memaksimalkan CPU utilization                                      │
│  2. Memaksimalkan throughput                                           │
│  3. Meminimalkan turnaround time                                       │
│  4. Meminimalkan waiting time                                          │
│  5. Meminimalkan response time                                         │
│  6. Fairness (setiap proses mendapat giliran)                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CPU-I/O BURST CYCLE:                                                  │
│                                                                         │
│  Proses berulang-ulang antara CPU burst dan I/O burst:                 │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  │ CPU │ I/O │ CPU │ I/O │ CPU │ I/O │ CPU │ I/O │ CPU │      │   │
│  │  │burst│wait │burst│wait │burst│wait │burst│wait │burst│      │   │
│  │  └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘      │   │
│  │                                                                 │   │
│  │  CPU-bound: more CPU bursts, less I/O                          │   │
│  │  I/O-bound: more I/O waits, short CPU bursts                   │   │
│  │                                                                 │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KAPAN SCHEDULING TERJADI:                                             │
│                                                                         │
│  1. Proses switch dari Running → Waiting (I/O request)                │
│  2. Proses switch dari Running → Ready (interrupt/preemption)         │
│  3. Proses switch dari Waiting → Ready (I/O completion)               │
│  4. Proses terminates                                                  │
│                                                                         │
│  Case 1 & 4: Non-preemptive (cooperative)                              │
│  Case 2 & 3: Preemptive                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Dispatcher

```
DISPATCHER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dispatcher adalah modul yang memberikan kontrol CPU ke proses         │
│  yang dipilih oleh short-term scheduler.                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FUNGSI DISPATCHER:                                                    │
│                                                                         │
│  1. Context switch (save/restore state)                                │
│  2. Switch ke user mode                                                │
│  3. Jump ke lokasi yang tepat di program untuk melanjutkan eksekusi   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DISPATCH LATENCY:                                                     │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Process P0        DISPATCHER         Process P1               │   │
│  │  ┌─────────┐                          ┌─────────┐              │   │
│  │  │ Running │──┐                   ┌──►│ Running │              │   │
│  │  └─────────┘  │                   │   └─────────┘              │   │
│  │               │   ┌───────────┐   │                            │   │
│  │               └──►│   Save    │───┤                            │   │
│  │                   │ P0 state  │   │                            │   │
│  │                   ├───────────┤   │  Dispatch                 │   │
│  │                   │  Restore  │───┘  Latency                  │   │
│  │                   │ P1 state  │                                │   │
│  │                   └───────────┘                                │   │
│  │                                                                 │   │
│  │  Dispatch latency = time to stop P0 and start P1               │   │
│  │                                                                 │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Dispatch latency harus seminimal mungkin!                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Scheduling Criteria

```
SCHEDULING CRITERIA (KRITERIA PENJADWALAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────┬──────────────────────────────────────────────┐  │
│  │ CRITERIA          │ DESCRIPTION                                  │  │
│  ├───────────────────┼──────────────────────────────────────────────┤  │
│  │ CPU Utilization   │ Persentase waktu CPU sibuk                   │  │
│  │                   │ Target: 40% (light) - 90% (heavy)           │  │
│  ├───────────────────┼──────────────────────────────────────────────┤  │
│  │ Throughput        │ Jumlah proses yang selesai per satuan waktu │  │
│  │                   │ Maximize!                                    │  │
│  ├───────────────────┼──────────────────────────────────────────────┤  │
│  │ Turnaround Time   │ Waktu dari submit sampai completion         │  │
│  │                   │ = Waiting + Execution + I/O                 │  │
│  │                   │ Minimize!                                    │  │
│  ├───────────────────┼──────────────────────────────────────────────┤  │
│  │ Waiting Time      │ Total waktu proses menunggu di ready queue  │  │
│  │                   │ Minimize!                                    │  │
│  ├───────────────────┼──────────────────────────────────────────────┤  │
│  │ Response Time     │ Waktu dari submit sampai first response     │  │
│  │                   │ Penting untuk interactive systems           │  │
│  │                   │ Minimize!                                    │  │
│  └───────────────────┴──────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Timeline Visualization:                                               │
│                                                                         │
│     Submit              First            Last              Complete    │
│        │                Response         Response             │        │
│        ▼                  ▼                 ▼                  ▼        │
│  ──────┼──────────────────┼─────────────────┼──────────────────┼───►   │
│        │                  │                 │                  │   Time│
│        │◄────────────────►│                 │                  │        │
│        │   Response Time   │◄───────────────►│                 │        │
│        │                       Execution                       │        │
│        │◄──────────────────────────────────────────────────────►│       │
│                            Turnaround Time                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Preemptive vs Non-Preemptive

```
PREEMPTIVE vs NON-PREEMPTIVE SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NON-PREEMPTIVE (Cooperative):                                         │
│  ─────────────────────────────                                         │
│  • Proses berjalan sampai selesai atau voluntarily release CPU         │
│  • CPU tidak diambil paksa                                             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  P1: │████████████████████████████████████│ (runs until done)     │ │
│  │  P2: │ waiting....              │██████████│                      │ │
│  │  P3: │ waiting...................│ waiting │███│                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  (+) Simple, no race conditions                                        │
│  (-) Poor response time, one process can hog CPU                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PREEMPTIVE:                                                           │
│  ───────────                                                           │
│  • OS dapat mengambil CPU dari proses kapan saja                       │
│  • Time slicing, priority-based preemption                            │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  P1: │████│    │████│    │████│    │████│    │████│              │ │
│  │  P2: │    │████│    │████│    │████│    │████│                    │ │
│  │  P3: │             │████│    │████│    │████│                     │ │
│  │      └────┴────┴────┴────┴────┴────┴────┴────┴────►  Time        │ │
│  │           Time slices                                              │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  (+) Better response time, fairer                                      │
│  (-) Context switch overhead, potential race conditions               │
│  (-) More complex (need synchronization)                              │
│                                                                         │
│  Modern OS (Linux, Windows, macOS) menggunakan PREEMPTIVE scheduling. │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Algoritma Scheduling

### 5.1 First-Come, First-Served (FCFS)

```
FIRST-COME, FIRST-SERVED (FCFS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses dieksekusi sesuai urutan kedatangan.                           │
│  Non-preemptive.                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 1:                                                             │
│                                                                         │
│  ┌─────────┬──────────────┬────────────┐                               │
│  │ Process │ Arrival Time │ Burst Time │                               │
│  ├─────────┼──────────────┼────────────┤                               │
│  │   P1    │      0       │     24     │                               │
│  │   P2    │      0       │      3     │                               │
│  │   P3    │      0       │      3     │                               │
│  └─────────┴──────────────┴────────────┘                               │
│                                                                         │
│  Order: P1 → P2 → P3                                                   │
│                                                                         │
│  Gantt Chart:                                                          │
│  ┌────────────────────────────────────┬─────────┬─────────┐            │
│  │               P1                   │   P2    │   P3    │            │
│  └────────────────────────────────────┴─────────┴─────────┘            │
│  0                                    24        27        30           │
│                                                                         │
│  Waiting Time:                                                         │
│  P1 = 0,  P2 = 24,  P3 = 27                                            │
│  Average Waiting Time = (0 + 24 + 27) / 3 = 17 ms                      │
│                                                                         │
│  Turnaround Time:                                                      │
│  P1 = 24,  P2 = 27,  P3 = 30                                           │
│  Average Turnaround = (24 + 27 + 30) / 3 = 27 ms                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONVOY EFFECT:                                                        │
│  Jika P2, P3 datang duluan (order: P2 → P3 → P1):                      │
│                                                                         │
│  ┌─────────┬─────────┬────────────────────────────────────┐            │
│  │   P2    │   P3    │               P1                   │            │
│  └─────────┴─────────┴────────────────────────────────────┘            │
│  0         3         6                                    30           │
│                                                                         │
│  Waiting Time:                                                         │
│  P2 = 0,  P3 = 3,  P1 = 6                                              │
│  Average Waiting Time = (0 + 3 + 6) / 3 = 3 ms  ← MUCH BETTER!        │
│                                                                         │
│  CONVOY EFFECT: Short processes wait behind long process              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KELEBIHAN:          KEKURANGAN:                                       │
│  ✓ Simple            ✗ Convoy effect                                   │
│  ✓ Fair (FIFO)       ✗ Average waiting time tinggi                    │
│  ✓ No starvation     ✗ Tidak optimal                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Shortest Job First (SJF)

```
SHORTEST JOB FIRST (SJF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses dengan CPU burst terpendek dieksekusi duluan.                  │
│  Optimal untuk minimizing average waiting time.                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH (Non-Preemptive SJF):                                          │
│                                                                         │
│  ┌─────────┬──────────────┬────────────┐                               │
│  │ Process │ Arrival Time │ Burst Time │                               │
│  ├─────────┼──────────────┼────────────┤                               │
│  │   P1    │      0       │      7     │                               │
│  │   P2    │      2       │      4     │                               │
│  │   P3    │      4       │      1     │                               │
│  │   P4    │      5       │      4     │                               │
│  └─────────┴──────────────┴────────────┘                               │
│                                                                         │
│  t=0: Only P1 available → P1 starts                                    │
│  t=7: P1 done, P2,P3,P4 available → P3 (shortest=1)                   │
│  t=8: P3 done → P2 or P4 (both=4), take P2                            │
│  t=12: P2 done → P4                                                    │
│                                                                         │
│  Gantt Chart:                                                          │
│  ┌───────────────┬───┬─────────────┬─────────────┐                     │
│  │      P1       │P3 │     P2      │     P4      │                     │
│  └───────────────┴───┴─────────────┴─────────────┘                     │
│  0               7   8             12            16                    │
│                                                                         │
│  Waiting Time:                                                         │
│  P1 = 0                                                                │
│  P2 = 8 - 2 = 6                                                        │
│  P3 = 7 - 4 = 3                                                        │
│  P4 = 12 - 5 = 7                                                       │
│  Average = (0 + 6 + 3 + 7) / 4 = 4 ms                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SHORTEST REMAINING TIME FIRST (SRTF) - Preemptive SJF:                │
│                                                                         │
│  Sama seperti SJF, tapi preemptive:                                    │
│  Jika proses baru datang dengan burst time lebih pendek dari          │
│  remaining time proses current, preempt!                               │
│                                                                         │
│  Using same example:                                                   │
│  ┌───┬───┬───┬───────────────┬───────────────┐                         │
│  │P1 │P2 │P3 │      P2       │      P1       │+P4                      │
│  └───┴───┴───┴───────────────┴───────────────┘                         │
│  0   2   4   5               8               11   16                   │
│                                                                         │
│  (Detailed: At t=2, P2(4) < P1_remaining(5), preempt)                 │
│  (At t=4, P3(1) < P2_remaining(2), preempt)                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KELEBIHAN:                      KEKURANGAN:                           │
│  ✓ Optimal avg waiting time      ✗ Perlu prediksi burst time          │
│  ✓ Good throughput               ✗ Starvation (long jobs wait)        │
│                                  ✗ Tidak practical (prediction)        │
│                                                                         │
│  PREDIKSI BURST TIME:                                                  │
│  τ(n+1) = α × t(n) + (1 - α) × τ(n)                                   │
│  • t(n) = actual CPU burst of nth process                              │
│  • τ(n) = predicted value for nth burst                                │
│  • α = weight (0 ≤ α ≤ 1)                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Round Robin (RR)

```
ROUND ROBIN (RR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Setiap proses mendapat TIME QUANTUM (time slice) untuk eksekusi.      │
│  Setelah quantum habis, proses preempted dan masuk ke belakang queue.  │
│  Preemptive.                                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH (Time Quantum = 4):                                            │
│                                                                         │
│  ┌─────────┬──────────────┬────────────┐                               │
│  │ Process │ Arrival Time │ Burst Time │                               │
│  ├─────────┼──────────────┼────────────┤                               │
│  │   P1    │      0       │     24     │                               │
│  │   P2    │      0       │      3     │                               │
│  │   P3    │      0       │      3     │                               │
│  └─────────┴──────────────┴────────────┘                               │
│                                                                         │
│  Ready Queue: [P1, P2, P3]                                             │
│                                                                         │
│  Gantt Chart:                                                          │
│  ┌────┬────┬────┬────┬────┬────┬────┬────┬────┐                        │
│  │ P1 │ P2 │ P3 │ P1 │ P1 │ P1 │ P1 │ P1 │ P1 │                        │
│  └────┴────┴────┴────┴────┴────┴────┴────┴────┘                        │
│  0    4    7   10   14   18   22   26   30                             │
│                                                                         │
│  Step by step:                                                         │
│  t=0-4:   P1 runs (remaining: 20), queue: [P2, P3, P1]                │
│  t=4-7:   P2 runs 3ms and DONE, queue: [P3, P1]                       │
│  t=7-10:  P3 runs 3ms and DONE, queue: [P1]                           │
│  t=10-30: P1 runs remaining 20ms                                       │
│                                                                         │
│  Waiting Time:                                                         │
│  P1 = 10 - 4 = 6 (waited from t=4 to t=10)                            │
│  P2 = 4 - 0 = 4                                                        │
│  P3 = 7 - 0 = 7                                                        │
│  Average = (6 + 4 + 7) / 3 = 5.67 ms                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIME QUANTUM SELECTION:                                               │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Too SMALL quantum:                                             │   │
│  │  • Many context switches                                        │   │
│  │  • High overhead                                                │   │
│  │  • Poor throughput                                              │   │
│  │                                                                 │   │
│  │  Too LARGE quantum:                                             │   │
│  │  • Behaves like FCFS                                            │   │
│  │  • Poor response time                                           │   │
│  │                                                                 │   │
│  │  Rule of thumb:                                                 │   │
│  │  - Quantum = 10-100 ms                                          │   │
│  │  - 80% of CPU bursts should be < quantum                        │   │
│  │  - Context switch < 10% of quantum                              │   │
│  │                                                                 │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                      KEKURANGAN:                           │
│  ✓ Fair (semua dapat giliran)    ✗ Context switch overhead            │
│  ✓ Good response time            ✗ Average waiting time tinggi        │
│  ✓ No starvation                 ✗ Quantum selection tricky           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.4 Priority Scheduling

```
PRIORITY SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CPU dialokasikan ke proses dengan PRIORITY tertinggi.                 │
│  Bisa preemptive atau non-preemptive.                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH (Lower number = Higher priority, Non-preemptive):              │
│                                                                         │
│  ┌─────────┬──────────┬────────────┐                                   │
│  │ Process │ Burst    │ Priority   │                                   │
│  ├─────────┼──────────┼────────────┤                                   │
│  │   P1    │    10    │     3      │                                   │
│  │   P2    │     1    │     1      │ ← Highest                         │
│  │   P3    │     2    │     4      │                                   │
│  │   P4    │     1    │     5      │                                   │
│  │   P5    │     5    │     2      │                                   │
│  └─────────┴──────────┴────────────┘                                   │
│                                                                         │
│  Order by priority: P2 → P5 → P1 → P3 → P4                             │
│                                                                         │
│  Gantt Chart:                                                          │
│  ┌───┬───────┬──────────────┬────┬───┐                                 │
│  │P2 │  P5   │      P1      │ P3 │P4 │                                 │
│  └───┴───────┴──────────────┴────┴───┘                                 │
│  0   1       6              16   18  19                                │
│                                                                         │
│  Waiting Time:                                                         │
│  P1=6, P2=0, P3=16, P4=18, P5=1                                        │
│  Average = (6+0+16+18+1)/5 = 8.2 ms                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STARVATION PROBLEM:                                                   │
│                                                                         │
│  Low priority processes may NEVER execute if high priority             │
│  processes keep coming.                                                 │
│                                                                         │
│  SOLUTION: AGING                                                       │
│  • Gradually increase priority of waiting processes                   │
│  • Eventually, low priority becomes high priority                     │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │  P1 (priority 5) arrives at t=0                                 │   │
│  │  P2 (priority 1) arrives at t=0                                 │   │
│  │                                                                 │   │
│  │  Without aging: P1 might wait forever                           │   │
│  │                                                                 │   │
│  │  With aging (increase priority every 1 minute):                 │   │
│  │  t=0: P1 priority=5                                             │   │
│  │  t=1: P1 priority=4                                             │   │
│  │  t=2: P1 priority=3                                             │   │
│  │  ...                                                            │   │
│  │  t=4: P1 priority=1 → now equal to P2                          │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRIORITY TYPES:                                                       │
│  • Static priority: assigned and never changes                        │
│  • Dynamic priority: changes based on behavior/aging                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Multi-Level Queue Scheduling

```
MULTI-LEVEL QUEUE SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ready queue dibagi menjadi beberapa queue terpisah.                   │
│  Setiap queue memiliki algoritma scheduling sendiri.                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │     SYSTEM PROCESSES (Highest Priority)                  │   │   │
│  │  │           (Priority scheduling)                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                         │                                       │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │     INTERACTIVE PROCESSES                                │   │   │
│  │  │         (Round Robin, small quantum)                     │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                         │                                       │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │     INTERACTIVE EDITING PROCESSES                        │   │   │
│  │  │         (Round Robin)                                    │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                         │                                       │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │     BATCH PROCESSES                                      │   │   │
│  │  │         (FCFS)                                           │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                         │                                       │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │     STUDENT PROCESSES (Lowest Priority)                  │   │   │
│  │  │         (FCFS)                                           │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SCHEDULING ANTAR QUEUE:                                               │
│  • Fixed priority: lower queue only runs if higher queue empty        │
│  • Time slice: each queue gets percentage of CPU time                 │
│    Example: 80% foreground RR, 20% background FCFS                    │
│                                                                         │
│  PROBLEM: Proses tidak bisa pindah queue (inflexible)                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.1 Multi-Level Feedback Queue

```
MULTI-LEVEL FEEDBACK QUEUE (MLFQ)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proses dapat PINDAH antar queue berdasarkan behavior.                 │
│  CPU-bound turun, I/O-bound naik.                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Queue 0 (Highest Priority)                                    │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │   RR with quantum = 8ms                                   │ │   │
│  │  │   New processes enter here                                │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                    │ uses full quantum                          │   │
│  │                    ▼                                            │   │
│  │  Queue 1 (Medium Priority)                                     │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │   RR with quantum = 16ms                                  │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                    │ uses full quantum                          │   │
│  │                    ▼                                            │   │
│  │  Queue 2 (Lowest Priority)                                     │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │   FCFS                                                    │ │   │
│  │  │   CPU-bound processes end up here                         │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RULES:                                                                │
│  1. New process → Queue 0                                              │
│  2. Process uses full quantum → move to lower queue                   │
│  3. Process releases CPU early (I/O) → stay or move up               │
│  4. Aging: process waiting too long → move up                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH BEHAVIOR:                                                      │
│                                                                         │
│  I/O-bound process (web browser):                                      │
│  - Enters Queue 0                                                      │
│  - Uses 2ms, does I/O → stays in Queue 0                              │
│  - Gets quick response                                                 │
│                                                                         │
│  CPU-bound process (video encoding):                                   │
│  - Enters Queue 0                                                      │
│  - Uses full 8ms → moves to Queue 1                                   │
│  - Uses full 16ms → moves to Queue 2                                  │
│  - Runs in Queue 2 (FCFS, longer bursts)                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MLFQ PARAMETERS:                                                      │
│  • Number of queues                                                    │
│  • Scheduling algorithm for each queue                                │
│  • Method to demote process                                           │
│  • Method to promote process (aging)                                  │
│  • Which queue new process enters                                     │
│                                                                         │
│  MLFQ digunakan di: Windows, Linux (CFS modified), Solaris            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Real-Time Scheduling

```
REAL-TIME SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Real-time systems memiliki DEADLINE yang harus dipenuhi.              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF REAL-TIME SYSTEMS:                                           │
│                                                                         │
│  HARD REAL-TIME:                                                       │
│  • Missing deadline = FAILURE                                          │
│  • Contoh: aircraft control, medical devices, nuclear plant           │
│                                                                         │
│  SOFT REAL-TIME:                                                       │
│  • Missing deadline = degraded performance                            │
│  • Contoh: video streaming, gaming                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RATE MONOTONIC SCHEDULING (RMS):                                      │
│                                                                         │
│  • Static priority based on period                                     │
│  • Shorter period = Higher priority                                   │
│  • Preemptive                                                         │
│                                                                         │
│  Example:                                                              │
│  P1: period=50ms, CPU burst=20ms  → priority 1 (highest)              │
│  P2: period=100ms, CPU burst=35ms → priority 2                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EARLIEST DEADLINE FIRST (EDF):                                        │
│                                                                         │
│  • Dynamic priority based on deadline                                  │
│  • Closest deadline = Highest priority                                │
│  • Preemptive                                                         │
│  • Theoretically optimal (can use 100% CPU)                          │
│                                                                         │
│  Example:                                                              │
│  t=0:  P1(deadline=30), P2(deadline=50) → P1 runs                     │
│  t=30: P1 done, P2 runs                                               │
│  t=40: P3(deadline=60) arrives, P2 continues (P2 deadline=50)         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Perbandingan Algoritma

```
COMPARISON OF SCHEDULING ALGORITHMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────┬───────────┬───────────┬───────────┬───────────┬────────┐ │
│  │Algorithm │ Selection │ Preemptive│ Advantage │Disadvantage│Starve? │ │
│  ├──────────┼───────────┼───────────┼───────────┼───────────┼────────┤ │
│  │ FCFS     │ Arrival   │    No     │ Simple    │Convoy effect│  No   │ │
│  │          │ order     │           │ Fair      │ High avg WT│       │ │
│  ├──────────┼───────────┼───────────┼───────────┼───────────┼────────┤ │
│  │ SJF      │ Shortest  │    No     │ Optimal   │Need predict│  Yes  │ │
│  │          │ burst     │           │ avg WT    │ Starvation│       │ │
│  ├──────────┼───────────┼───────────┼───────────┼───────────┼────────┤ │
│  │ SRTF     │ Shortest  │   Yes     │ Better    │ Overhead  │  Yes  │ │
│  │          │ remaining │           │ than SJF  │ Starvation│       │ │
│  ├──────────┼───────────┼───────────┼───────────┼───────────┼────────┤ │
│  │ RR       │ Time      │   Yes     │ Fair      │Context sw. │  No   │ │
│  │          │ quantum   │           │ Response  │ overhead  │       │ │
│  ├──────────┼───────────┼───────────┼───────────┼───────────┼────────┤ │
│  │ Priority │ Priority  │   Both    │Prioritize │Starvation │  Yes  │ │
│  │          │ value     │           │ important │(use aging)│       │ │
│  ├──────────┼───────────┼───────────┼───────────┼───────────┼────────┤ │
│  │ MLFQ     │ Dynamic   │   Yes     │ Adaptive  │ Complex   │ With  │ │
│  │          │ priority  │           │ Flexible  │           │ aging │ │
│  └──────────┴───────────┴───────────┴───────────┴───────────┴────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Kalkulasi

```
SOAL:

Given processes with arrival time and burst time:

┌─────────┬──────────────┬────────────┐
│ Process │ Arrival Time │ Burst Time │
├─────────┼──────────────┼────────────┤
│   P1    │      0       │      8     │
│   P2    │      1       │      4     │
│   P3    │      2       │      9     │
│   P4    │      3       │      5     │
└─────────┴──────────────┴────────────┘

Calculate for each algorithm:
1. FCFS
2. SJF (Non-preemptive)
3. SRTF (Preemptive SJF)
4. Round Robin (quantum = 3)

For each algorithm, provide:
a) Gantt chart
b) Waiting time for each process
c) Average waiting time
d) Average turnaround time
```

### Latihan 2: Analisis

```
SOAL:

1. Kapan sebaiknya menggunakan:
   a) FCFS?
   b) SJF?
   c) RR?
   d) Priority?

2. Jelaskan convoy effect dan bagaimana mengatasinya!

3. Bagaimana aging mencegah starvation?

4. Apa parameter yang perlu dipertimbangkan dalam memilih
   time quantum untuk Round Robin?
```

---

## 10. Rangkuman

```
RINGKASAN CPU SCHEDULING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. KRITERIA SCHEDULING                                                │
│     • CPU utilization, throughput → maximize                          │
│     • Turnaround, waiting, response time → minimize                   │
│                                                                         │
│  2. FCFS (First-Come, First-Served)                                    │
│     • Simple, fair, but convoy effect                                  │
│     • Non-preemptive                                                   │
│                                                                         │
│  3. SJF (Shortest Job First)                                           │
│     • Optimal average waiting time                                     │
│     • Perlu prediksi burst time, starvation risk                      │
│                                                                         │
│  4. RR (Round Robin)                                                   │
│     • Fair, good response time                                         │
│     • Quantum selection penting                                        │
│                                                                         │
│  5. PRIORITY SCHEDULING                                                │
│     • Prioritas menentukan eksekusi                                   │
│     • Starvation → solusi: aging                                      │
│                                                                         │
│  6. MULTI-LEVEL (FEEDBACK) QUEUE                                       │
│     • Multiple queues, different algorithms                           │
│     • MLFQ: proses bisa pindah queue                                  │
│     • Adaptive, modern OS use this                                    │
│                                                                         │
│  7. REAL-TIME SCHEDULING                                               │
│     • Deadline-based                                                   │
│     • RMS (static), EDF (dynamic)                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 5.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Linux CFS Scheduler Documentation. https://www.kernel.org/doc/Documentation/scheduler/

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Sinkronisasi Proses**
- Critical section problem
- Peterson's solution
- Mutex locks
- Semaphores
- Monitors
- Classic synchronization problems
