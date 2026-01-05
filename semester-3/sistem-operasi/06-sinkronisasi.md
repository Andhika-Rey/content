# Sinkronisasi Proses
**Persona:** Dr. Andika Surya, S.Kom., M.Cs.
**Mata Kuliah:** Sistem Operasi
**Kode:** 01047
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Advanced
**Keywords:** synchronization, critical section, mutex, semaphore, monitor, race condition, deadlock, producer-consumer

---

## 1. Masalah Sinkronisasi

```
PROBLEM SINKRONISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ketika multiple processes/threads mengakses SHARED DATA secara        │
│  concurrent, hasilnya bergantung pada URUTAN EKSEKUSI.                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RACE CONDITION:                                                       │
│  Situasi di mana hasil bergantung pada timing/order                   │
│  dari concurrent operations.                                           │
│                                                                         │
│  CONTOH - Bank Account:                                                │
│                                                                         │
│  int balance = 1000;                                                   │
│                                                                         │
│  Thread 1 (Withdraw 500):      Thread 2 (Withdraw 300):               │
│  ─────────────────────────     ──────────────────────────             │
│  1. Read balance (1000)        1. Read balance (1000)                 │
│  2. Calculate (1000-500=500)   2. Calculate (1000-300=700)            │
│  3. Write balance (500)        3. Write balance (700)                 │
│                                                                         │
│  EXPECTED RESULT: 1000 - 500 - 300 = 200                               │
│                                                                         │
│  POSSIBLE RESULTS (depends on interleaving):                           │
│  • balance = 200 (correct - sequential)                                │
│  • balance = 500 (T2 overwrites T1)                                   │
│  • balance = 700 (T1 overwrites T2)                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RACE CONDITION TIMELINE:                                              │
│                                                                         │
│  Thread 1          Thread 2            balance                         │
│  ─────────────────────────────────────────────────────────────────────  │
│  Read: 1000                             1000                           │
│                     Read: 1000          1000                           │
│  Calculate: 500                         1000                           │
│                     Calculate: 700      1000                           │
│  Write: 500                              500  ← T1 writes              │
│                     Write: 700           700  ← T2 overwrites!        │
│                                                                         │
│  LOST UPDATE: T1's withdrawal is lost!                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Critical Section Problem

```
CRITICAL SECTION PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CRITICAL SECTION: Bagian kode yang mengakses shared resource.         │
│  Hanya SATU proses boleh berada di critical section pada satu waktu.   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR CRITICAL SECTION:                                            │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  do {                                                              │ │
│  │      ┌─────────────────────────────────────┐                      │ │
│  │      │       ENTRY SECTION                 │  ← Request entry      │ │
│  │      │  (acquire lock, wait if needed)     │                      │ │
│  │      └─────────────────────────────────────┘                      │ │
│  │                                                                    │ │
│  │      ┌─────────────────────────────────────┐                      │ │
│  │      │       CRITICAL SECTION              │  ← Access shared     │ │
│  │      │  (modify shared data)               │    resource          │ │
│  │      └─────────────────────────────────────┘                      │ │
│  │                                                                    │ │
│  │      ┌─────────────────────────────────────┐                      │ │
│  │      │       EXIT SECTION                  │  ← Release lock      │ │
│  │      │  (release lock)                     │                      │ │
│  │      └─────────────────────────────────────┘                      │ │
│  │                                                                    │ │
│  │      ┌─────────────────────────────────────┐                      │ │
│  │      │       REMAINDER SECTION             │  ← Other code        │ │
│  │      │  (non-critical code)                │                      │ │
│  │      └─────────────────────────────────────┘                      │ │
│  │                                                                    │ │
│  │  } while (true);                                                   │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REQUIREMENTS FOR SOLUTION:                                            │
│                                                                         │
│  1. MUTUAL EXCLUSION                                                   │
│     Jika P1 di CS, tidak ada proses lain di CS                        │
│                                                                         │
│  2. PROGRESS                                                           │
│     Jika CS kosong dan ada proses ingin masuk,                        │
│     maka harus ada yang bisa masuk (no deadlock)                      │
│                                                                         │
│  3. BOUNDED WAITING                                                    │
│     Ada batas berapa kali proses lain bisa masuk CS                   │
│     sebelum request dikabulkan (no starvation)                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Peterson's Solution

```
PETERSON'S SOLUTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Solusi software untuk 2 proses.                                       │
│  Menggunakan 2 variabel: flag[] dan turn.                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  int turn;                    // Whose turn is it?                     │
│  boolean flag[2];             // Which process wants to enter?         │
│                                                                         │
│  // Process Pi (i = 0 or 1, j = 1 - i)                                 │
│                                                                         │
│  do {                                                                   │
│      flag[i] = true;          // I want to enter                       │
│      turn = j;                // But let the other go first           │
│                                                                         │
│      while (flag[j] && turn == j)                                      │
│          ;                    // Busy wait                             │
│                                                                         │
│      // CRITICAL SECTION                                               │
│                                                                         │
│      flag[i] = false;         // Exit section                         │
│                                                                         │
│      // REMAINDER SECTION                                              │
│                                                                         │
│  } while (true);                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROOF OF CORRECTNESS:                                                 │
│                                                                         │
│  1. MUTUAL EXCLUSION:                                                  │
│     If both in CS, both flag[i]=true and flag[j]=true.                │
│     But turn can only be 0 OR 1, so one must wait.                    │
│                                                                         │
│  2. PROGRESS:                                                          │
│     If P1 wants to enter and P0 doesn't (flag[0]=false),              │
│     P1's while loop exits immediately.                                │
│                                                                         │
│  3. BOUNDED WAITING:                                                   │
│     After P0 exits, it sets turn=1, giving P1 priority.               │
│     P0 can enter at most once before P1.                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LIMITATIONS:                                                          │
│  • Only works for 2 processes                                          │
│  • Busy waiting (wastes CPU)                                          │
│  • Modern CPUs may reorder instructions (need memory barriers)        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Hardware Support

```
HARDWARE SUPPORT FOR SYNCHRONIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Modern CPUs provide ATOMIC INSTRUCTIONS untuk synchronization.        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. TEST-AND-SET (TAS):                                                │
│                                                                         │
│  boolean test_and_set(boolean *target) {                               │
│      boolean rv = *target;     // Save current value                  │
│      *target = true;           // Set to true                         │
│      return rv;                // Return original value               │
│  }                                                                      │
│                                                                         │
│  // EXECUTED ATOMICALLY (cannot be interrupted)                        │
│                                                                         │
│  Usage:                                                                │
│  boolean lock = false;                                                 │
│                                                                         │
│  do {                                                                   │
│      while (test_and_set(&lock))                                       │
│          ;  // spin until lock released                               │
│                                                                         │
│      // CRITICAL SECTION                                               │
│                                                                         │
│      lock = false;             // Release lock                        │
│                                                                         │
│      // REMAINDER SECTION                                              │
│  } while (true);                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. COMPARE-AND-SWAP (CAS):                                            │
│                                                                         │
│  int compare_and_swap(int *value, int expected, int new_value) {       │
│      int temp = *value;        // Save current value                  │
│      if (*value == expected)                                           │
│          *value = new_value;   // Swap only if expected               │
│      return temp;              // Return original value               │
│  }                                                                      │
│                                                                         │
│  // EXECUTED ATOMICALLY                                                │
│                                                                         │
│  Usage:                                                                │
│  int lock = 0;                                                         │
│                                                                         │
│  do {                                                                   │
│      while (compare_and_swap(&lock, 0, 1) != 0)                        │
│          ;  // spin until lock is 0 and we set it to 1               │
│                                                                         │
│      // CRITICAL SECTION                                               │
│                                                                         │
│      lock = 0;                 // Release lock                        │
│                                                                         │
│      // REMAINDER SECTION                                              │
│  } while (true);                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ATOMIC VARIABLE OPERATIONS:                                           │
│  Modern languages provide atomic types:                                │
│  • C++: std::atomic<int>                                               │
│  • Java: AtomicInteger                                                 │
│  • Python: threading.Lock()                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Mutex Locks

```
MUTEX (MUTUAL EXCLUSION) LOCKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Mutex adalah LOCK yang hanya bisa di-acquire oleh satu thread.        │
│  Solusi paling sederhana untuk critical section.                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPERASI MUTEX:                                                        │
│                                                                         │
│  acquire() {                                                            │
│      while (!available)        // Busy wait (spinlock)                 │
│          ;                     // or block (sleep)                     │
│      available = false;                                                │
│  }                                                                      │
│                                                                         │
│  release() {                                                            │
│      available = true;                                                 │
│  }                                                                      │
│                                                                         │
│  Usage:                                                                │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Mutex mutex;                                                      │ │
│  │                                                                    │ │
│  │  do {                                                              │ │
│  │      mutex.acquire();       // Entry section                       │ │
│  │                                                                    │ │
│  │      // CRITICAL SECTION                                           │ │
│  │                                                                    │ │
│  │      mutex.release();       // Exit section                        │ │
│  │                                                                    │ │
│  │      // REMAINDER SECTION                                          │ │
│  │  } while (true);                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SPINLOCK vs BLOCKING MUTEX:                                           │
│                                                                         │
│  SPINLOCK:                                                             │
│  • Busy waiting (CPU cycles wasted)                                   │
│  • Good for short critical sections                                   │
│  • No context switch overhead                                         │
│  • Used in multiprocessor systems                                     │
│                                                                         │
│  BLOCKING MUTEX:                                                       │
│  • Thread sleeps if lock not available                                │
│  • Woken up when lock released                                        │
│  • Better for long critical sections                                  │
│  • Context switch overhead                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PTHREAD MUTEX EXAMPLE:                                                │
│                                                                         │
│  pthread_mutex_t mutex = PTHREAD_MUTEX_INITIALIZER;                    │
│                                                                         │
│  void* thread_function(void* arg) {                                    │
│      pthread_mutex_lock(&mutex);                                       │
│      // CRITICAL SECTION                                               │
│      shared_counter++;                                                 │
│      pthread_mutex_unlock(&mutex);                                     │
│      return NULL;                                                       │
│  }                                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Semaphores

```
SEMAPHORES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Semaphore adalah variabel integer dengan dua operasi atomik:          │
│  wait() (P) dan signal() (V).                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPERASI SEMAPHORE:                                                    │
│                                                                         │
│  wait(S) {             // P() atau down()                              │
│      while (S <= 0)                                                     │
│          ;             // Busy wait or block                           │
│      S--;                                                               │
│  }                                                                      │
│                                                                         │
│  signal(S) {           // V() atau up()                                │
│      S++;                                                               │
│  }                                                                      │
│                                                                         │
│  // Semua operasi ATOMIK                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF SEMAPHORES:                                                  │
│                                                                         │
│  1. BINARY SEMAPHORE (0 or 1)                                          │
│     • Sama seperti mutex                                               │
│     • Untuk mutual exclusion                                          │
│                                                                         │
│  2. COUNTING SEMAPHORE (0 to N)                                        │
│     • Untuk mengontrol akses ke resource pool                         │
│     • Contoh: connection pool dengan 10 koneksi                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SEMAPHORE USAGE:                                                      │
│                                                                         │
│  1. MUTUAL EXCLUSION (Binary, initial value = 1):                      │
│                                                                         │
│     semaphore S = 1;                                                   │
│                                                                         │
│     do {                                                                │
│         wait(S);           // Enter CS                                │
│         // CRITICAL SECTION                                            │
│         signal(S);         // Exit CS                                 │
│         // REMAINDER                                                   │
│     } while (true);                                                     │
│                                                                         │
│  2. RESOURCE COUNTING (Counting, initial value = N):                   │
│                                                                         │
│     semaphore pool = 10;   // 10 database connections                  │
│                                                                         │
│     void use_connection() {                                            │
│         wait(pool);        // Get connection (decrement)              │
│         // Use connection                                              │
│         signal(pool);      // Release connection (increment)          │
│     }                                                                   │
│                                                                         │
│  3. SYNCHRONIZATION/ORDERING:                                          │
│                                                                         │
│     semaphore S = 0;       // P1 must complete before P2              │
│                                                                         │
│     // Process P1:         // Process P2:                              │
│     statement_A;           wait(S);                                    │
│     signal(S);             statement_B;                                │
│                                                                         │
│     // statement_A always executes before statement_B                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SEMAPHORE VISUALIZATION (value = 2):                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  S = 2                                                          │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                    RESOURCE POOL                           │ │   │
│  │  │        ┌────┐         ┌────┐                              │ │   │
│  │  │        │ R1 │         │ R2 │                              │ │   │
│  │  │        └────┘         └────┘                              │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                 │   │
│  │  P1: wait(S) → S=1, P1 gets R1                                 │   │
│  │  P2: wait(S) → S=0, P2 gets R2                                 │   │
│  │  P3: wait(S) → S=0, P3 BLOCKED (waiting queue)                 │   │
│  │  P1: signal(S) → S=1, P3 unblocked, gets R1                   │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Classic Synchronization Problems

### 7.1 Producer-Consumer Problem

```
PRODUCER-CONSUMER PROBLEM (Bounded Buffer)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Producer menghasilkan data, Consumer mengkonsumsi data.               │
│  Shared buffer dengan kapasitas terbatas.                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────┐     ┌─────────────────────────┐     ┌─────────────┐   │
│  │  PRODUCER   │────►│    BOUNDED BUFFER       │────►│  CONSUMER   │   │
│  │             │     │ [■][■][□][□][□]         │     │             │   │
│  │  Produce    │     │  full=2, empty=3        │     │  Consume    │   │
│  └─────────────┘     └─────────────────────────┘     └─────────────┘   │
│                                                                         │
│  PROBLEM:                                                              │
│  • Producer tidak boleh produce ke buffer penuh                        │
│  • Consumer tidak boleh consume dari buffer kosong                    │
│  • Mutual exclusion untuk akses buffer                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SOLUTION WITH SEMAPHORES:                                             │
│                                                                         │
│  #define BUFFER_SIZE 5                                                 │
│                                                                         │
│  semaphore mutex = 1;              // Mutual exclusion                 │
│  semaphore empty = BUFFER_SIZE;    // Count of empty slots             │
│  semaphore full = 0;               // Count of full slots              │
│                                                                         │
│  // PRODUCER:                      // CONSUMER:                        │
│  do {                              do {                                 │
│      // produce item               wait(full);      // Wait for item   │
│                                                                         │
│      wait(empty);  // Wait slot    wait(mutex);     // Lock buffer     │
│      wait(mutex);  // Lock buffer                                      │
│                                    // remove item from buffer          │
│      // add item to buffer                                             │
│                                    signal(mutex);   // Unlock          │
│      signal(mutex); // Unlock      signal(empty);   // Signal slot     │
│      signal(full);  // Signal item                                     │
│                                   // consume item                      │
│  } while (true);                   } while (true);                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ORDER MATTERS!                                                        │
│  wait(empty) before wait(mutex) → avoid deadlock                      │
│  signal(mutex) before signal(full) → efficiency                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Readers-Writers Problem

```
READERS-WRITERS PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Multiple readers dapat read bersamaan.                                │
│  Writer butuh exclusive access.                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      SHARED DATABASE                            │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                     DATA                                │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                         │                                       │   │
│  │       ┌─────────────────┼─────────────────┐                    │   │
│  │       │                 │                 │                    │   │
│  │       ▼                 ▼                 ▼                    │   │
│  │   ┌────────┐       ┌────────┐       ┌────────┐                │   │
│  │   │Reader 1│       │Reader 2│       │ Writer │                │   │
│  │   │  (R)   │       │  (R)   │       │  (W)   │                │   │
│  │   └────────┘       └────────┘       └────────┘                │   │
│  │                                                                 │   │
│  │   Multiple readers OK    Writer needs exclusive access         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RULES:                                                                │
│  • Multiple readers can read simultaneously                           │
│  • Writer needs exclusive access (no readers, no other writers)       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FIRST READERS-WRITERS (Readers Priority):                            │
│                                                                         │
│  semaphore rw_mutex = 1;   // For writers                              │
│  semaphore mutex = 1;      // For read_count                           │
│  int read_count = 0;       // Number of readers                        │
│                                                                         │
│  // WRITER:                                                            │
│  do {                                                                   │
│      wait(rw_mutex);                                                    │
│      // WRITE                                                          │
│      signal(rw_mutex);                                                  │
│  } while (true);                                                        │
│                                                                         │
│  // READER:                                                            │
│  do {                                                                   │
│      wait(mutex);                                                       │
│      read_count++;                                                      │
│      if (read_count == 1)      // First reader                        │
│          wait(rw_mutex);       // Block writers                       │
│      signal(mutex);                                                     │
│                                                                         │
│      // READ                                                           │
│                                                                         │
│      wait(mutex);                                                       │
│      read_count--;                                                      │
│      if (read_count == 0)      // Last reader                         │
│          signal(rw_mutex);     // Allow writers                       │
│      signal(mutex);                                                     │
│  } while (true);                                                        │
│                                                                         │
│  PROBLEM: Writer starvation (continuous readers block writer)          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.3 Dining Philosophers Problem

```
DINING PHILOSOPHERS PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  5 philosophers, 5 chopsticks. Need 2 chopsticks to eat.               │
│  Classic problem untuk deadlock dan starvation.                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                          [P0]                                          │
│                      ●         ●                                       │
│                    C0           C4                                     │
│                                                                         │
│             [P1]                        [P4]                           │
│                ●                        ●                              │
│              C1                          C3                            │
│                                                                         │
│                  ●        ●        ●                                   │
│                 C2      [P2]       [P3]                                │
│                                                                         │
│  P = Philosopher, C = Chopstick                                        │
│  Philosopher i needs chopstick i and (i+1) % 5                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NAIVE SOLUTION (DEADLOCK PRONE):                                      │
│                                                                         │
│  semaphore chopstick[5] = {1, 1, 1, 1, 1};                             │
│                                                                         │
│  void philosopher(int i) {                                             │
│      do {                                                               │
│          // THINK                                                       │
│          wait(chopstick[i]);         // Pick left                     │
│          wait(chopstick[(i+1) % 5]); // Pick right                    │
│          // EAT                                                        │
│          signal(chopstick[(i+1) % 5]);                                 │
│          signal(chopstick[i]);                                         │
│      } while (true);                                                    │
│  }                                                                      │
│                                                                         │
│  DEADLOCK: All pick left chopstick → all wait for right → DEADLOCK   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SOLUTIONS:                                                            │
│                                                                         │
│  1. LIMIT PHILOSOPHERS                                                 │
│     Only 4 philosophers at table at once                              │
│     semaphore table = 4;                                               │
│                                                                         │
│  2. ASYMMETRIC SOLUTION                                                │
│     Odd philosophers: pick left first                                 │
│     Even philosophers: pick right first                               │
│                                                                         │
│  3. RESOURCE ORDERING                                                  │
│     Always pick lower-numbered chopstick first                        │
│     (prevents circular wait)                                          │
│                                                                         │
│  4. USE MUTEX FOR BOTH                                                 │
│     Pick both chopsticks atomically                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ASYMMETRIC SOLUTION:                                                  │
│                                                                         │
│  void philosopher(int i) {                                             │
│      do {                                                               │
│          // THINK                                                       │
│          if (i % 2 == 0) {           // Even: right first             │
│              wait(chopstick[(i+1) % 5]);                               │
│              wait(chopstick[i]);                                       │
│          } else {                    // Odd: left first               │
│              wait(chopstick[i]);                                       │
│              wait(chopstick[(i+1) % 5]);                               │
│          }                                                              │
│          // EAT                                                        │
│          signal(chopstick[i]);                                         │
│          signal(chopstick[(i+1) % 5]);                                 │
│      } while (true);                                                    │
│  }                                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Monitors

```
MONITORS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Monitor adalah high-level synchronization construct.                  │
│  Encapsulates shared data dan procedures dalam satu module.            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MONITOR STRUCTURE:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                        MONITOR                                  │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                   SHARED DATA                              │ │   │
│  │  │            (only accessible within monitor)               │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                 │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                 CONDITION VARIABLES                        │ │   │
│  │  │               condition x, y;                              │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                 │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │              PROCEDURES (Methods)                          │ │   │
│  │  │  procedure P1 { ... x.wait() ... }                        │ │   │
│  │  │  procedure P2 { ... y.signal() ... }                      │ │   │
│  │  │  procedure P3 { ... }                                      │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                 │   │
│  │           ONLY ONE PROCESS ACTIVE INSIDE MONITOR              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONDITION VARIABLES:                                                  │
│                                                                         │
│  x.wait()   - Process yang memanggil suspended dan                    │
│               dimasukkan ke queue untuk x                              │
│                                                                         │
│  x.signal() - Resume exactly one suspended process.                   │
│               Jika tidak ada yang waiting, tidak ada efek.            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MONITOR EXAMPLE - Bounded Buffer:                                     │
│                                                                         │
│  monitor BoundedBuffer {                                               │
│      int buffer[N];                                                    │
│      int count = 0;                                                    │
│      condition notFull, notEmpty;                                      │
│                                                                         │
│      void produce(int item) {                                          │
│          if (count == N)                                               │
│              notFull.wait();      // Wait if full                     │
│          buffer[in] = item;                                            │
│          count++;                                                      │
│          notEmpty.signal();       // Wake consumer                    │
│      }                                                                  │
│                                                                         │
│      int consume() {                                                   │
│          if (count == 0)                                               │
│              notEmpty.wait();     // Wait if empty                    │
│          int item = buffer[out];                                       │
│          count--;                                                      │
│          notFull.signal();        // Wake producer                    │
│          return item;                                                  │
│      }                                                                  │
│  }                                                                      │
│                                                                         │
│  // Mutual exclusion automatic - only one thread in monitor           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Konsep

```
SOAL:

1. Apa itu race condition? Berikan contoh!

2. Jelaskan 3 kriteria solusi critical section:
   a) Mutual Exclusion
   b) Progress
   c) Bounded Waiting

3. Bandingkan mutex dan semaphore!

4. Bagaimana semaphore counting digunakan untuk
   resource management?

5. Jelaskan masalah yang bisa terjadi di
   Dining Philosophers dan solusinya!
```

### Latihan 2: Praktikum

```c
/* Praktikum: Implementasi Producer-Consumer dengan Pthreads */

/*
Requirements:
1. Buffer size = 10
2. 3 producer threads
3. 2 consumer threads
4. Use mutex and condition variables
5. Each producer produces 20 items
6. Program terminates when all items consumed
*/
```

---

## 10. Rangkuman

```
RINGKASAN SINKRONISASI PROSES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. RACE CONDITION                                                     │
│     • Hasil bergantung pada timing                                     │
│     • Solusi: synchronization                                          │
│                                                                         │
│  2. CRITICAL SECTION                                                   │
│     • Kode yang akses shared resource                                  │
│     • 3 kriteria: mutual exclusion, progress, bounded waiting         │
│                                                                         │
│  3. HARDWARE SUPPORT                                                   │
│     • Test-and-Set, Compare-and-Swap                                  │
│     • Atomic operations                                                │
│                                                                         │
│  4. MUTEX                                                              │
│     • Binary lock (locked/unlocked)                                   │
│     • acquire() dan release()                                          │
│                                                                         │
│  5. SEMAPHORE                                                          │
│     • wait() (P) dan signal() (V)                                     │
│     • Binary (mutex) atau Counting (resource pool)                    │
│                                                                         │
│  6. CLASSIC PROBLEMS                                                   │
│     • Producer-Consumer: bounded buffer                               │
│     • Readers-Writers: concurrent reads, exclusive writes             │
│     • Dining Philosophers: deadlock example                           │
│                                                                         │
│  7. MONITOR                                                            │
│     • High-level construct                                             │
│     • Encapsulation + automatic mutual exclusion                      │
│     • Condition variables untuk waiting                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Silberschatz, A., Galvin, P.B., & Gagne, G. (2018). *Operating System Concepts* (10th ed.). Wiley. Chapter 6-7.
2. Tanenbaum, A.S., & Bos, H. (2014). *Modern Operating Systems* (4th ed.). Pearson.
3. Downey, A.B. (2016). *The Little Book of Semaphores*. Green Tea Press.

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Deadlock**
- Deadlock characterization
- Deadlock prevention
- Deadlock avoidance (Banker's algorithm)
- Deadlock detection and recovery
