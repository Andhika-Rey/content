# Thread dan Multithreading
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** thread, multithreading, concurrency, parallelism, pthread, user thread, kernel thread, thread pool

---

## 1. Konsep Thread

```
DEFINISI THREAD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  THREAD adalah unit terkecil dari eksekusi dalam sebuah proses.        │
│  Disebut juga sebagai LIGHTWEIGHT PROCESS (LWP).                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SINGLE-THREADED vs MULTI-THREADED PROCESS:                            │
│                                                                         │
│  SINGLE-THREADED:                     MULTI-THREADED:                  │
│                                                                         │
│  ┌─────────────────────────┐         ┌─────────────────────────┐       │
│  │        PROCESS          │         │        PROCESS          │       │
│  │  ┌───────────────────┐  │         │  ┌───────────────────┐  │       │
│  │  │       CODE        │  │         │  │       CODE        │  │       │
│  │  ├───────────────────┤  │         │  ├───────────────────┤  │       │
│  │  │       DATA        │  │         │  │       DATA        │  │       │
│  │  ├───────────────────┤  │         │  ├───────────────────┤  │       │
│  │  │       FILES       │  │         │  │       FILES       │  │       │
│  │  ├───────────────────┤  │         │  └───────────────────┘  │       │
│  │  │                   │  │         │           │              │       │
│  │  │    ┌─────────┐    │  │         │  ┌────────┴────────┐    │       │
│  │  │    │ Thread  │    │  │         │  │     SHARED      │    │       │
│  │  │    │ ──────  │    │  │         │  └────────┬────────┘    │       │
│  │  │    │registers│    │  │         │           │              │       │
│  │  │    │  stack  │    │  │         │  ┌────────┼────────┐    │       │
│  │  │    │   PC    │    │  │         │  ▼        ▼        ▼    │       │
│  │  │    └─────────┘    │  │         │┌──────┐┌──────┐┌──────┐│       │
│  │  │                   │  │         ││Thread││Thread││Thread││       │
│  │  └───────────────────┘  │         ││  1   ││  2   ││  3   ││       │
│  └─────────────────────────┘         ││──────││──────││──────││       │
│                                      ││reg   ││reg   ││reg   ││       │
│                                      ││stack ││stack ││stack ││       │
│                                      ││PC    ││PC    ││PC    ││       │
│                                      │└──────┘└──────┘└──────┘│       │
│                                      └─────────────────────────┘       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SETIAP THREAD MEMILIKI SENDIRI:          THREAD BERBAGI:              │
│  • Thread ID                              • Code section               │
│  • Program Counter (PC)                   • Data section               │
│  • Register set                           • Open files                 │
│  • Stack                                  • Signals                    │
│                                           • Heap                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.1 Thread vs Process

```
THREAD vs PROCESS COMPARISON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬───────────────────┬───────────────────────┐   │
│  │      ASPEK          │      PROCESS      │        THREAD         │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Definition          │ Program execution │ Execution unit in     │   │
│  │                     │ instance          │ process               │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Memory Space        │ Separate          │ Shared                │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Creation Overhead   │ High              │ Low                   │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Context Switch      │ Expensive         │ Cheaper               │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Communication       │ IPC (complex)     │ Shared memory (easy)  │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Isolation           │ Strong            │ Weak (same address    │   │
│  │                     │                   │ space)                │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ One crashes         │ Other processes   │ Entire process        │   │
│  │                     │ unaffected        │ crashes               │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Resource Sharing    │ Explicit (IPC)    │ Implicit (automatic)  │   │
│  └─────────────────────┴───────────────────┴───────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CREATION TIME COMPARISON:                                             │
│                                                                         │
│  Process creation  │████████████████████████████████│  ~10ms           │
│  Thread creation   │████│                            ~0.1ms            │
│                                                                         │
│  CONTEXT SWITCH TIME:                                                  │
│                                                                         │
│  Process switch    │████████████████████████████████│  ~1000 μs        │
│  Thread switch     │████████│                         ~100 μs          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Keuntungan Multithreading

```
BENEFITS OF MULTITHREADING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. RESPONSIVENESS                                                     │
│  ─────────────────                                                     │
│  • Aplikasi tetap responsif meskipun ada operasi yang lama            │
│  • Contoh: UI thread vs background processing thread                   │
│                                                                         │
│  ┌──────────────────────────────────────────────────────┐              │
│  │  Without Thread:              With Thread:           │              │
│  │                                                       │              │
│  │  User clicks ───► ████████████ ───► Response         │              │
│  │  (frozen UI)      (long task)                        │              │
│  │                                                       │              │
│  │  User clicks ───► Response immediately               │              │
│  │       │                │                             │              │
│  │       └────────────────┘                             │              │
│  │       UI Thread    Worker Thread                     │              │
│  │         ✓            ████████████                    │              │
│  │     (responsive)     (long task)                     │              │
│  └──────────────────────────────────────────────────────┘              │
│                                                                         │
│  2. RESOURCE SHARING                                                   │
│  ───────────────────                                                   │
│  • Thread share memory dan resources secara default                    │
│  • Tidak perlu IPC yang kompleks                                       │
│  • Komunikasi lebih cepat dan efisien                                  │
│                                                                         │
│  3. ECONOMY                                                            │
│  ─────────                                                             │
│  • Thread creation lebih murah dari process creation                   │
│  • Context switch thread lebih murah                                   │
│  • Menghemat memory (shared code dan data)                             │
│                                                                         │
│  4. SCALABILITY (Utilization of Multiprocessor Architecture)           │
│  ─────────────────────────────────────────────────────────             │
│  • Thread dapat berjalan PARALLEL di multiple CPU cores               │
│  • Memanfaatkan multi-core processor secara optimal                   │
│                                                                         │
│  ┌────────────────────────────────────────────────────────┐            │
│  │                                                        │            │
│  │  Single-threaded on 4-core CPU:                        │            │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │            │
│  │  │  Core 1  │ │  Core 2  │ │  Core 3  │ │  Core 4  │  │            │
│  │  │ ████████ │ │   idle   │ │   idle   │ │   idle   │  │            │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘  │            │
│  │  Utilization: 25%                                      │            │
│  │                                                        │            │
│  │  Multi-threaded (4 threads) on 4-core CPU:            │            │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐  │            │
│  │  │  Core 1  │ │  Core 2  │ │  Core 3  │ │  Core 4  │  │            │
│  │  │ ████████ │ │ ████████ │ │ ████████ │ │ ████████ │  │            │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘  │            │
│  │  Utilization: 100%                                     │            │
│  │                                                        │            │
│  └────────────────────────────────────────────────────────┘            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Concurrency vs Parallelism

```
CONCURRENCY vs PARALLELISM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONCURRENCY (Konkurensi):                                             │
│  • Mengelola banyak task dalam periode waktu yang sama                 │
│  • Task TERLIHAT berjalan bersamaan (interleaved)                      │
│  • Bisa di single-core CPU                                             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  SINGLE CORE - CONCURRENCY (Time Slicing)                         │ │
│  │                                                                    │ │
│  │  Time ───────────────────────────────────────────────────────────►│ │
│  │                                                                    │ │
│  │  Core: │T1│T2│T3│T1│T2│T3│T1│T2│T3│T1│T2│T3│                     │ │
│  │                                                                    │ │
│  │  T1, T2, T3 bergantian menggunakan CPU (context switch)           │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  PARALLELISM (Paralelisme):                                            │
│  • Task BENAR-BENAR berjalan bersamaan                                 │
│  • Membutuhkan multiple CPU cores                                      │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  MULTI CORE - PARALLELISM (True Simultaneous)                     │ │
│  │                                                                    │ │
│  │  Time ───────────────────────────────────────────────────────────►│ │
│  │                                                                    │ │
│  │  Core 1: │████████████████████████████████████│ T1                │ │
│  │  Core 2: │████████████████████████████████████│ T2                │ │
│  │  Core 3: │████████████████████████████████████│ T3                │ │
│  │  Core 4: │████████████████████████████████████│ T4                │ │
│  │                                                                    │ │
│  │  Semua core bekerja bersamaan                                     │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF PARALLELISM:                                                 │
│                                                                         │
│  1. DATA PARALLELISM                                                   │
│     • Data dibagi, operasi SAMA pada setiap bagian                    │
│     • Contoh: Matrix multiplication, image processing                 │
│                                                                         │
│     ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                                   │
│     │ A1  │ │ A2  │ │ A3  │ │ A4  │  ← Data array dibagi              │
│     └──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘                                   │
│        │       │       │       │                                       │
│        ▼       ▼       ▼       ▼                                       │
│     f(A1)   f(A2)   f(A3)   f(A4)    ← Operasi sama                   │
│                                                                         │
│  2. TASK PARALLELISM                                                   │
│     • Task BERBEDA berjalan parallel                                   │
│     • Contoh: Web server handling requests                             │
│                                                                         │
│     ┌─────────┐  ┌─────────┐  ┌─────────┐                              │
│     │ Task A  │  │ Task B  │  │ Task C  │  ← Tugas berbeda            │
│     │ (Read)  │  │(Process)│  │ (Write) │                              │
│     └─────────┘  └─────────┘  └─────────┘                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. User Threads vs Kernel Threads

```
USER THREADS vs KERNEL THREADS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  USER-LEVEL THREADS (ULT):                                             │
│  ─────────────────────────                                             │
│  • Dikelola oleh library di user space                                 │
│  • Kernel tidak tahu tentang user threads                              │
│  • Thread switching tanpa kernel intervention                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                       USER SPACE                                │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                   THREAD LIBRARY                           │ │   │
│  │  │           (e.g., POSIX Pthreads, Green Threads)           │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                 │   │
│  │      ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                   │   │
│  │      │ ULT1 │  │ ULT2 │  │ ULT3 │  │ ULT4 │  User Threads    │   │
│  │      └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘                   │   │
│  │         └─────────┴─────────┴─────────┘                        │   │
│  │                        │                                        │   │
│  │                        ▼                                        │   │
│  │                 ┌─────────────┐                                │   │
│  │                 │   Process   │  ← Kernel sees ONE process    │   │
│  │                 └─────────────┘                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│  ═══════════════════════════════════════════════════════════════════   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      KERNEL SPACE                               │   │
│  │                 (Kernel Thread = 1)                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  (+) Fast context switch (no kernel mode switch)                       │
│  (+) Can have custom scheduling                                        │
│  (-) Jika satu ULT blocking I/O, SEMUA thread blocked                 │
│  (-) Tidak bisa parallel di multi-core                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KERNEL-LEVEL THREADS (KLT):                                           │
│  ───────────────────────────                                           │
│  • Dikelola langsung oleh kernel                                       │
│  • Kernel scheduling untuk threads                                     │
│  • Kernel melakukan thread creation dan management                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                       USER SPACE                                │   │
│  │      ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                   │   │
│  │      │  T1  │  │  T2  │  │  T3  │  │  T4  │                   │   │
│  │      └──┬───┘  └──┬───┘  └──┬───┘  └──┬───┘                   │   │
│  │         │         │         │         │                        │   │
│  └─────────┼─────────┼─────────┼─────────┼────────────────────────┘   │
│  ═══════════════════════════════════════════════════════════════════   │
│  ┌─────────┼─────────┼─────────┼─────────┼────────────────────────┐   │
│  │         ▼         ▼         ▼         ▼                        │   │
│  │      ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                   │   │
│  │      │ KLT1 │  │ KLT2 │  │ KLT3 │  │ KLT4 │  Kernel Threads  │   │
│  │      └──────┘  └──────┘  └──────┘  └──────┘                   │   │
│  │                      KERNEL SPACE                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  (+) Jika satu KLT blocking, yang lain tetap jalan                    │
│  (+) Dapat berjalan parallel di multi-core                            │
│  (-) Slower context switch (kernel mode switch)                       │
│  (-) Less flexible, heavier thread creation                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Multithreading Models

```
MULTITHREADING MODELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MANY-TO-ONE MODEL                                                  │
│  ─────────────────────                                                 │
│  Banyak user threads → satu kernel thread                              │
│                                                                         │
│      User        ┌───┐ ┌───┐ ┌───┐ ┌───┐                              │
│      Threads     │ U │ │ U │ │ U │ │ U │                              │
│                  └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘                              │
│                    └─────┴─────┴─────┘                                 │
│                            │                                           │
│                            ▼                                           │
│      Kernel      ┌─────────────────┐                                  │
│      Thread      │       K         │                                  │
│                  └─────────────────┘                                  │
│                                                                         │
│  (+) Thread management in user space (fast)                            │
│  (-) Blocking one blocks all                                          │
│  (-) No parallelism (one kernel thread)                               │
│  Contoh: Green Threads (Solaris), GNU Portable Threads                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. ONE-TO-ONE MODEL                                                   │
│  ────────────────────                                                  │
│  Satu user thread → satu kernel thread                                 │
│                                                                         │
│      User        ┌───┐ ┌───┐ ┌───┐ ┌───┐                              │
│      Threads     │ U │ │ U │ │ U │ │ U │                              │
│                  └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘                              │
│                    │     │     │     │                                 │
│                    ▼     ▼     ▼     ▼                                 │
│      Kernel      ┌───┐ ┌───┐ ┌───┐ ┌───┐                              │
│      Threads     │ K │ │ K │ │ K │ │ K │                              │
│                  └───┘ └───┘ └───┘ └───┘                              │
│                                                                         │
│  (+) True parallelism                                                  │
│  (+) One blocking doesn't affect others                               │
│  (-) Creating user thread = creating kernel thread (overhead)         │
│  (-) Limited by kernel resources                                      │
│  Contoh: Linux, Windows, macOS                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. MANY-TO-MANY MODEL                                                 │
│  ──────────────────────                                                │
│  Banyak user threads → banyak kernel threads (M:N)                    │
│                                                                         │
│      User        ┌───┐ ┌───┐ ┌───┐ ┌───┐ ┌───┐                        │
│      Threads     │ U │ │ U │ │ U │ │ U │ │ U │                        │
│                  └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘ └─┬─┘                        │
│                    └─────┴─────┴─────┴─────┘                           │
│                            │                                           │
│              ┌─────────────┼─────────────┐                             │
│              ▼             ▼             ▼                             │
│      Kernel ┌───┐       ┌───┐       ┌───┐                             │
│      Threads│ K │       │ K │       │ K │                             │
│             └───┘       └───┘       └───┘                             │
│                                                                         │
│  (+) Best of both worlds                                               │
│  (+) Can create many user threads, kernel limits fewer                │
│  (+) Blocking one doesn't block all                                   │
│  (-) Complex to implement                                              │
│  Contoh: IRIX, HP-UX, Tru64 UNIX                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. TWO-LEVEL MODEL                                                    │
│  ──────────────────                                                    │
│  Kombinasi Many-to-Many + One-to-One                                  │
│                                                                         │
│  • Allows many-to-many mapping                                         │
│  • Also allows specific threads to be bound 1:1                       │
│  Contoh: IRIX, HP-UX, Tru64 UNIX                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Thread Libraries

### 6.1 POSIX Threads (Pthreads)

```c
/* POSIX Threads (Pthreads) - Basic Example */

#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>
#include <unistd.h>

#define NUM_THREADS 5

/* Thread function */
void* thread_function(void* arg) {
    int thread_id = *((int*)arg);
    
    printf("Thread %d: Starting\n", thread_id);
    
    /* Simulate work */
    sleep(1);
    
    printf("Thread %d: Finishing\n", thread_id);
    
    /* Return value (optional) */
    int* result = malloc(sizeof(int));
    *result = thread_id * 10;
    return (void*)result;
}

int main() {
    pthread_t threads[NUM_THREADS];
    int thread_ids[NUM_THREADS];
    int* return_values[NUM_THREADS];
    
    printf("Main: Creating %d threads\n", NUM_THREADS);
    
    /* Create threads */
    for (int i = 0; i < NUM_THREADS; i++) {
        thread_ids[i] = i;
        
        int rc = pthread_create(&threads[i],    /* thread handle */
                                NULL,            /* attributes (default) */
                                thread_function, /* function to run */
                                &thread_ids[i]); /* argument to function */
        
        if (rc != 0) {
            fprintf(stderr, "Error creating thread %d\n", i);
            exit(1);
        }
    }
    
    printf("Main: Waiting for threads to finish\n");
    
    /* Wait for threads to complete (join) */
    for (int i = 0; i < NUM_THREADS; i++) {
        pthread_join(threads[i], (void**)&return_values[i]);
        printf("Main: Thread %d returned %d\n", i, *return_values[i]);
        free(return_values[i]);
    }
    
    printf("Main: All threads completed\n");
    
    return 0;
}

/*
COMPILE: gcc -pthread thread_example.c -o thread_example
RUN: ./thread_example

OUTPUT (order may vary):
Main: Creating 5 threads
Thread 0: Starting
Thread 1: Starting
Thread 2: Starting
Thread 3: Starting
Thread 4: Starting
Main: Waiting for threads to finish
Thread 0: Finishing
Thread 1: Finishing
Thread 2: Finishing
Thread 3: Finishing
Thread 4: Finishing
Main: Thread 0 returned 0
Main: Thread 1 returned 10
Main: Thread 2 returned 20
Main: Thread 3 returned 30
Main: Thread 4 returned 40
Main: All threads completed
*/
```

### 6.2 Pthread API Functions

```
PTHREAD API OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  THREAD MANAGEMENT:                                                    │
│  ──────────────────                                                    │
│  ┌──────────────────────┬────────────────────────────────────────────┐ │
│  │ pthread_create()     │ Create a new thread                        │ │
│  │ pthread_exit()       │ Terminate calling thread                   │ │
│  │ pthread_join()       │ Wait for thread to terminate              │ │
│  │ pthread_detach()     │ Detach thread (no join needed)            │ │
│  │ pthread_self()       │ Get calling thread's ID                   │ │
│  │ pthread_equal()      │ Compare two thread IDs                    │ │
│  │ pthread_cancel()     │ Cancel another thread                     │ │
│  └──────────────────────┴────────────────────────────────────────────┘ │
│                                                                         │
│  THREAD ATTRIBUTES:                                                    │
│  ──────────────────                                                    │
│  ┌──────────────────────┬────────────────────────────────────────────┐ │
│  │ pthread_attr_init()  │ Initialize attributes object              │ │
│  │ pthread_attr_destroy()│ Destroy attributes object                │ │
│  │ pthread_attr_setstacksize() │ Set stack size                    │ │
│  │ pthread_attr_setdetachstate() │ Set detach state                │ │
│  └──────────────────────┴────────────────────────────────────────────┘ │
│                                                                         │
│  SYNCHRONIZATION (will cover in sync chapter):                         │
│  ─────────────────────────────────────────────                         │
│  ┌──────────────────────┬────────────────────────────────────────────┐ │
│  │ pthread_mutex_*      │ Mutex operations                          │ │
│  │ pthread_cond_*       │ Condition variable operations             │ │
│  │ pthread_rwlock_*     │ Read-write lock operations                │ │
│  │ pthread_barrier_*    │ Barrier operations                        │ │
│  └──────────────────────┴────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Windows Threads

```c
/* Windows Threads Example */

#include <windows.h>
#include <stdio.h>

#define NUM_THREADS 5

DWORD WINAPI ThreadFunction(LPVOID lpParam) {
    int thread_id = *((int*)lpParam);
    
    printf("Thread %d: Starting\n", thread_id);
    Sleep(1000);  /* Sleep 1 second */
    printf("Thread %d: Finishing\n", thread_id);
    
    return thread_id * 10;
}

int main() {
    HANDLE threads[NUM_THREADS];
    int thread_ids[NUM_THREADS];
    DWORD return_values[NUM_THREADS];
    
    /* Create threads */
    for (int i = 0; i < NUM_THREADS; i++) {
        thread_ids[i] = i;
        threads[i] = CreateThread(
            NULL,           /* Default security attributes */
            0,              /* Default stack size */
            ThreadFunction, /* Thread function */
            &thread_ids[i], /* Argument to thread function */
            0,              /* Default creation flags */
            NULL            /* Thread ID (not needed) */
        );
        
        if (threads[i] == NULL) {
            fprintf(stderr, "Error creating thread %d\n", i);
            return 1;
        }
    }
    
    /* Wait for all threads */
    WaitForMultipleObjects(NUM_THREADS, threads, TRUE, INFINITE);
    
    /* Get return values and close handles */
    for (int i = 0; i < NUM_THREADS; i++) {
        GetExitCodeThread(threads[i], &return_values[i]);
        printf("Thread %d returned %lu\n", i, return_values[i]);
        CloseHandle(threads[i]);
    }
    
    return 0;
}
```

---

## 7. Thread Pool

```
THREAD POOL CONCEPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Thread Pool adalah kumpulan thread yang sudah dibuat sebelumnya       │
│  dan menunggu untuk mengeksekusi task.                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WITHOUT THREAD POOL:                                                  │
│                                                                         │
│  Request 1 ───► Create Thread 1 ───► Execute ───► Destroy Thread      │
│  Request 2 ───► Create Thread 2 ───► Execute ───► Destroy Thread      │
│  Request 3 ───► Create Thread 3 ───► Execute ───► Destroy Thread      │
│                                                                         │
│  Problem: Thread creation/destruction overhead for each request        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WITH THREAD POOL:                                                     │
│                                                                         │
│                ┌───────────────────────────────────────────────────┐   │
│                │                 THREAD POOL                        │   │
│                │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐     │   │
│                │  │Thread 1│ │Thread 2│ │Thread 3│ │Thread 4│     │   │
│                │  │ (idle) │ │ (busy) │ │ (idle) │ │ (busy) │     │   │
│                │  └────────┘ └────────┘ └────────┘ └────────┘     │   │
│                └───────────────────────────────────────────────────┘   │
│                        ▲         │         ▲         │                 │
│                        │         │         │         │                 │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                        TASK QUEUE                                 │  │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                   │  │
│  │  │Task 5│ │Task 6│ │Task 7│ │Task 8│ │Task 9│ ◄── New tasks    │  │
│  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘                   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  KEUNTUNGAN THREAD POOL:                                               │
│  • No thread creation overhead per request                             │
│  • Limited number of threads (resource control)                        │
│  • Thread reuse (efficient)                                            │
│  • Task queuing when all threads busy                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  THREAD POOL SIZING:                                                   │
│                                                                         │
│  CPU-bound tasks:  num_threads = num_cores                             │
│  I/O-bound tasks:  num_threads = num_cores * (1 + wait_time/compute)  │
│                                                                         │
│  Contoh: 4 cores, ratio wait:compute = 9:1                             │
│  threads = 4 * (1 + 9/1) = 4 * 10 = 40 threads                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Threading Issues

```
THREADING ISSUES DAN CHALLENGES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FORK() SEMANTICS                                                   │
│  ───────────────────                                                   │
│  Jika thread memanggil fork(), apakah child memiliki:                  │
│  a) Semua threads dari parent?                                         │
│  b) Hanya thread yang memanggil fork?                                  │
│                                                                         │
│  Umumnya: hanya thread yang memanggil fork() yang di-copy.             │
│                                                                         │
│  2. EXEC() AFTER FORK()                                                │
│  ─────────────────────                                                 │
│  exec() mengganti seluruh proses, termasuk semua threads.              │
│                                                                         │
│  3. SIGNAL HANDLING                                                    │
│  ──────────────────                                                    │
│  Signal dikirim ke mana dalam multithreaded process?                  │
│  • Thread yang menyebabkan signal (e.g., SIGSEGV)                     │
│  • Semua threads                                                       │
│  • Thread tertentu                                                     │
│  • Thread yang ditunjuk untuk handle signals                          │
│                                                                         │
│  4. THREAD CANCELLATION                                                │
│  ──────────────────────                                                │
│  Bagaimana menghentikan thread sebelum selesai?                        │
│                                                                         │
│  a) Asynchronous cancellation: langsung terminate                      │
│     (berbahaya - resource leak)                                        │
│                                                                         │
│  b) Deferred cancellation: thread check cancellation points           │
│     (lebih aman - cleanup possible)                                    │
│                                                                         │
│  5. THREAD-LOCAL STORAGE (TLS)                                         │
│  ─────────────────────────────                                         │
│  Data yang unik untuk setiap thread.                                   │
│                                                                         │
│  ┌─────────────────────────────────────────┐                           │
│  │  Thread 1        Thread 2        Thread 3                           │
│  │  ┌──────┐        ┌──────┐        ┌──────┐                          │
│  │  │TLS: A│        │TLS: B│        │TLS: C│  ← Different values      │
│  │  └──────┘        └──────┘        └──────┘                          │
│  └─────────────────────────────────────────┘                           │
│                                                                         │
│  Deklarasi di C: __thread int tls_var;  atau  thread_local int var;   │
│                                                                         │
│  6. SCHEDULER ACTIVATIONS                                              │
│  ─────────────────────────                                             │
│  • Komunikasi kernel-user untuk scheduling                            │
│  • Kernel notifikasi user library tentang blocking                    │
│  • Lightweight Process (LWP) sebagai perantara                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Contoh Aplikasi Multithreading

```
CONTOH PENGGUNAAN MULTITHREADING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. WEB SERVER (e.g., Apache, Nginx)                                   │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │  Main Thread (Listener)                                     │   │
│     │         │                                                    │   │
│     │    ┌────┴────┬────────────┬────────────┐                    │   │
│     │    ▼         ▼            ▼            ▼                    │   │
│     │ ┌──────┐ ┌──────┐    ┌──────┐    ┌──────┐                  │   │
│     │ │Worker│ │Worker│    │Worker│    │Worker│                  │   │
│     │ │Thread│ │Thread│    │Thread│    │Thread│                  │   │
│     │ │(Req1)│ │(Req2)│    │(Req3)│    │(Req4)│                  │   │
│     │ └──────┘ └──────┘    └──────┘    └──────┘                  │   │
│     └─────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. Web Browser                                                        │
│     • Main UI thread                                                   │
│     • Rendering thread                                                 │
│     • JavaScript thread                                                │
│     • Network I/O threads                                              │
│     • Plugin threads                                                   │
│                                                                         │
│  3. Database Server                                                    │
│     • Connection handler threads                                       │
│     • Query execution threads                                          │
│     • Background maintenance threads                                   │
│                                                                         │
│  4. Video Player                                                       │
│     • Video decoding thread                                            │
│     • Audio decoding thread                                            │
│     • Rendering/display thread                                         │
│     • UI thread                                                        │
│                                                                         │
│  5. Word Processor                                                     │
│     • UI thread                                                        │
│     • Spell-checking thread                                            │
│     • Auto-save thread                                                 │
│     • Printing thread                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Konsep

```
SOAL:

1. Jelaskan perbedaan thread dan process!
   Apa yang di-share dan apa yang tidak?

2. Apa keuntungan multithreading dibanding multiprocessing?

3. Jelaskan perbedaan:
   a) Concurrency vs Parallelism
   b) User threads vs Kernel threads

4. Bandingkan 3 model multithreading:
   Many-to-One, One-to-One, Many-to-Many

5. Apa itu Thread Pool dan mengapa digunakan?
```

### Latihan 2: Praktikum Pthread

```c
/* Praktikum: Buat program yang menghitung
   sum of array secara parallel */

/*
Input: Array dengan 1.000.000 elemen
Output: Sum dari semua elemen

Requirements:
1. Gunakan 4 threads
2. Setiap thread menghitung sum dari 250.000 elemen
3. Gabungkan hasil dari semua threads

Hint: Gunakan pthread_create dan pthread_join
*/
```

---

## 11. Rangkuman

```
RINGKASAN THREAD DAN MULTITHREADING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. THREAD = lightweight process, unit eksekusi dalam proses           │
│     • Share: code, data, files, heap                                   │
│     • Tidak share: stack, registers, PC                                │
│                                                                         │
│  2. KEUNTUNGAN MULTITHREADING                                          │
│     • Responsiveness                                                   │
│     • Resource sharing                                                 │
│     • Economy                                                          │
│     • Scalability (multicore)                                          │
│                                                                         │
│  3. USER vs KERNEL THREADS                                             │
│     • User: cepat, tidak parallel                                      │
│     • Kernel: parallel, lebih lambat                                   │
│                                                                         │
│  4. MULTITHREADING MODELS                                              │
│     • Many-to-One: tidak parallel                                      │
│     • One-to-One: true parallel (Linux, Windows)                       │
│     • Many-to-Many: flexible, complex                                  │
│                                                                         │
│  5. PTHREAD API                                                        │
│     • pthread_create(), pthread_join(), pthread_exit()                │
│                                                                         │
│  6. THREAD POOL                                                        │
│     • Pre-created threads waiting for tasks                           │
│     • Menghindari overhead thread creation                             │
│                                                                         │
│  7. THREADING ISSUES                                                   │
│     • fork() semantics, signal handling, cancellation, TLS           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 4.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Stevens, W.R., & Rago, S.A. (2013). *Advanced Programming in the UNIX Environment* (3rd ed.). Addison-Wesley.
4. POSIX Threads Programming Guide. https://computing.llnl.gov/tutorials/pthreads/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Penjadwalan CPU (CPU Scheduling)**
- Konsep scheduling
- Scheduling criteria
- Scheduling algorithms (FCFS, SJF, RR, Priority)
- Multi-level queue scheduling
- Real-time scheduling
