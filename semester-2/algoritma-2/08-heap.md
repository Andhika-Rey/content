# Heap dan Priority Queue
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** heap, min-heap, max-heap, priority queue, heapify, heap sort

---

## 1. Pendahuluan

```
HEAP - COMPLETE BINARY TREE DENGAN PROPERTI KHUSUS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Heap adalah COMPLETE BINARY TREE yang memenuhi HEAP PROPERTY          │
│                                                                         │
│  DUA JENIS HEAP:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MAX-HEAP:                           MIN-HEAP:                   │   │
│  │  Parent >= Children                  Parent <= Children         │   │
│  │                                                                  │   │
│  │        [90]                               [10]                  │   │
│  │       /    \                             /    \                 │   │
│  │     [80]  [70]                        [20]  [30]                │   │
│  │     /  \  /                           /  \  /                   │   │
│  │   [50][60][40]                      [40][50][60]                │   │
│  │                                                                  │   │
│  │  Root = MAX                          Root = MIN                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENTING:                                                               │
│  • Heap BUKAN BST! (tidak ada urutan left-right)                      │
│  • Heap adalah COMPLETE binary tree                                    │
│  • Akses min/max: O(1)                                                 │
│                                                                         │
│  KEGUNAAN UTAMA:                                                        │
│  • Priority Queue (operasi O(log n))                                   │
│  • Heap Sort (O(n log n))                                              │
│  • Find k largest/smallest elements                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Representasi Array

```
HEAP DENGAN ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Karena Heap adalah COMPLETE binary tree,                              │
│  kita bisa merepresentasikannya dengan ARRAY secara efisien            │
│                                                                         │
│  TREE:                                                                  │
│           [90]          index 0                                        │
│          /    \                                                        │
│       [80]   [70]       index 1, 2                                     │
│       /  \   /                                                         │
│     [50][60][40]        index 3, 4, 5                                  │
│                                                                         │
│  ARRAY:                                                                 │
│   Index:  [0]   [1]   [2]   [3]   [4]   [5]                           │
│          ┌─────┬─────┬─────┬─────┬─────┬─────┐                        │
│   data:  │ 90  │ 80  │ 70  │ 50  │ 60  │ 40  │                        │
│          └─────┴─────┴─────┴─────┴─────┴─────┘                        │
│                                                                         │
│  FORMULA (0-indexed):                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Parent(i)      = (i - 1) / 2                                   │   │
│  │  Left Child(i)  = 2*i + 1                                       │   │
│  │  Right Child(i) = 2*i + 2                                       │   │
│  │                                                                  │   │
│  │  Contoh untuk index 1 (value 80):                               │   │
│  │  • Parent = (1-1)/2 = 0  → arr[0] = 90 ✓                       │   │
│  │  • Left  = 2*1+1 = 3     → arr[3] = 50 ✓                       │   │
│  │  • Right = 2*1+2 = 4     → arr[4] = 60 ✓                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR DATA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  #define MAX_SIZE 100                                           │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      int data[MAX_SIZE];                                        │   │
│  │      int size;                                                  │   │
│  │  } MaxHeap;                                                     │   │
│  │                                                                  │   │
│  │  void initHeap(MaxHeap *h) {                                    │   │
│  │      h->size = 0;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Operasi Insert (Heap Up)

```
INSERT - HEAPIFY UP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA (Max-Heap):                                                  │
│  1. Insert di posisi terakhir (maintain complete tree)                 │
│  2. Bandingkan dengan parent                                           │
│  3. Jika > parent → tukar                                              │
│  4. Ulangi sampai properti heap terpenuhi atau sampai root            │
│                                                                         │
│  CONTOH: Insert 85 ke heap                                             │
│                                                                         │
│       [90]                [90]                [90]                     │
│      /    \              /    \              /    \                    │
│    [80]  [70]   →     [80]  [70]    →     [85]  [70]                  │
│    /  \  /            /  \  /  \          /  \  /  \                   │
│  [50][60][40]      [50][60][40][85]    [50][60][40][80]               │
│                          ↑                    ↑                        │
│                     insert here           swap dengan 80               │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void insert(MaxHeap *h, int value) {                           │   │
│  │      if (h->size >= MAX_SIZE) {                                 │   │
│  │          printf("Heap full!\n");                                │   │
│  │          return;                                                 │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Insert di akhir                                         │   │
│  │      h->data[h->size] = value;                                  │   │
│  │      int i = h->size;                                           │   │
│  │      h->size++;                                                 │   │
│  │                                                                  │   │
│  │      // Heapify up                                              │   │
│  │      while (i > 0 && h->data[i] > h->data[(i-1)/2]) {          │   │
│  │          swap(&h->data[i], &h->data[(i-1)/2]);                 │   │
│  │          i = (i - 1) / 2;                                       │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(log n) - maksimum height tree                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Operasi Extract (Heap Down)

```
EXTRACT MAX/MIN - HEAPIFY DOWN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA (Max-Heap):                                                  │
│  1. Simpan root (maximum)                                              │
│  2. Ganti root dengan elemen terakhir                                  │
│  3. Kurangi size                                                        │
│  4. Heapify down: bandingkan dengan children, tukar dengan yang lebih besar│
│  5. Ulangi sampai properti heap terpenuhi                              │
│                                                                         │
│  CONTOH: Extract Max                                                    │
│                                                                         │
│       [90]                [40]                [80]                     │
│      /    \              /    \              /    \                    │
│    [80]  [70]   →     [80]  [70]    →     [60]  [70]                  │
│    /  \  /            /  \                /  \                         │
│  [50][60][40]      [50][60]            [50][40]                       │
│        ↑                                                               │
│    ganti ke root    heapify down                                       │
│                                                                         │
│  Return: 90                                                             │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int extractMax(MaxHeap *h) {                                   │   │
│  │      if (h->size == 0) {                                        │   │
│  │          printf("Heap empty!\n");                               │   │
│  │          return -1;                                             │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      int max = h->data[0];                                      │   │
│  │      h->data[0] = h->data[h->size - 1];                        │   │
│  │      h->size--;                                                 │   │
│  │                                                                  │   │
│  │      heapifyDown(h, 0);                                         │   │
│  │                                                                  │   │
│  │      return max;                                                │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(log n)                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Heapify Down

```
HEAPIFY DOWN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  void heapifyDown(MaxHeap *h, int i) {                                 │
│      int largest = i;                                                   │
│      int left = 2*i + 1;                                               │
│      int right = 2*i + 2;                                              │
│                                                                         │
│      // Cek left child                                                 │
│      if (left < h->size && h->data[left] > h->data[largest]) {        │
│          largest = left;                                               │
│      }                                                                 │
│                                                                         │
│      // Cek right child                                                │
│      if (right < h->size && h->data[right] > h->data[largest]) {      │
│          largest = right;                                              │
│      }                                                                 │
│                                                                         │
│      // Jika perlu swap                                                │
│      if (largest != i) {                                               │
│          swap(&h->data[i], &h->data[largest]);                        │
│          heapifyDown(h, largest);   // rekursif                       │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
│  TRACE: heapifyDown pada index 0, value 40                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       [40]         i=0, left=1(80), right=2(70)                 │   │
│  │      /    \        largest = 1 (80 > 40)                        │   │
│  │    [80]  [70]      swap(40, 80)                                 │   │
│  │    /  \                                                         │   │
│  │  [50][60]          [80]                                         │   │
│  │                   /    \                                        │   │
│  │                 [40]  [70]    i=1, left=3(50), right=4(60)     │   │
│  │                 /  \          largest = 4 (60 > 40)             │   │
│  │               [50][60]        swap(40, 60)                      │   │
│  │                                                                  │   │
│  │                 [80]          DONE!                             │   │
│  │                /    \         (40 > keduanya atau leaf)        │   │
│  │              [60]  [70]                                         │   │
│  │              /  \                                               │   │
│  │            [50][40]                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Build Heap

```
BUILD HEAP DARI ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DUA CARA:                                                              │
│                                                                         │
│  1. INSERT SATU-SATU: O(n log n)                                       │
│     for each element: insert(heap, element)                            │
│                                                                         │
│  2. HEAPIFY DARI BAWAH: O(n) - LEBIH EFISIEN!                         │
│     Mulai dari parent terakhir, heapify down ke atas                   │
│                                                                         │
│  CONTOH: Build heap dari [40, 50, 60, 10, 30, 70, 20]                  │
│                                                                         │
│  INITIAL TREE (representasi array):                                     │
│           [40]                                                          │
│          /    \                                                         │
│       [50]    [60]                                                      │
│       /  \    /  \                                                      │
│     [10][30][70][20]                                                    │
│                                                                         │
│  Parent terakhir = (n/2) - 1 = 2                                       │
│                                                                         │
│  STEP 1: heapifyDown(2) → index 2 = 60                                 │
│           [40]                70 > 60, 20                              │
│          /    \               swap 60 dan 70                           │
│       [50]    [70] ← heapified                                         │
│       /  \    /  \                                                      │
│     [10][30][60][20]                                                    │
│                                                                         │
│  STEP 2: heapifyDown(1) → index 1 = 50                                 │
│           [40]                50 > 10, 30                              │
│          /    \               no swap needed                           │
│       [50]    [70]                                                      │
│       /  \    /  \                                                      │
│     [10][30][60][20]                                                    │
│                                                                         │
│  STEP 3: heapifyDown(0) → index 0 = 40                                 │
│           [70]                70 > 40 (swap with 70)                   │
│          /    \               lalu 60 > 40 (swap with 60)              │
│       [50]    [60]                                                      │
│       /  \    /  \                                                      │
│     [10][30][40][20]           DONE! Max-Heap valid                    │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void buildHeap(MaxHeap *h, int arr[], int n) {                 │   │
│  │      for (int i = 0; i < n; i++) {                              │   │
│  │          h->data[i] = arr[i];                                   │   │
│  │      }                                                          │   │
│  │      h->size = n;                                               │   │
│  │                                                                  │   │
│  │      // Heapify dari parent terakhir ke root                   │   │
│  │      for (int i = n/2 - 1; i >= 0; i--) {                      │   │
│  │          heapifyDown(h, i);                                     │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Heap Sort

```
HEAP SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA:                                                             │
│  1. Build Max-Heap dari array                                          │
│  2. Tukar root (max) dengan elemen terakhir                           │
│  3. Kurangi range heap (exclude elemen terakhir)                       │
│  4. Heapify down pada root                                             │
│  5. Ulangi sampai heap size = 1                                        │
│                                                                         │
│  CONTOH: Sort [40, 10, 30, 20]                                         │
│                                                                         │
│  STEP 0: Build Max-Heap                                                 │
│           [40]          [40]                                           │
│          /    \   →    /    \                                          │
│       [10]  [30]     [20]  [30]                                        │
│       /              /                                                  │
│     [20]           [10]                                                │
│                                                                         │
│  STEP 1: Swap 40 ↔ 10, heapify                                         │
│           [30]     heap size = 3                                       │
│          /    \    Array: [30,20,10 | 40]                              │
│       [20]  [10]          sorted ─────┘                                │
│                                                                         │
│  STEP 2: Swap 30 ↔ 10, heapify                                         │
│           [20]     heap size = 2                                       │
│          /         Array: [20,10 | 30,40]                              │
│       [10]                sorted ────────┘                             │
│                                                                         │
│  STEP 3: Swap 20 ↔ 10                                                  │
│           [10]     heap size = 1                                       │
│                    Array: [10 | 20,30,40]                              │
│                           sorted ─────────┘                            │
│                                                                         │
│  HASIL: [10, 20, 30, 40] SORTED!                                       │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void heapSort(int arr[], int n) {                              │   │
│  │      MaxHeap h;                                                 │   │
│  │      buildHeap(&h, arr, n);                                     │   │
│  │                                                                  │   │
│  │      for (int i = n - 1; i > 0; i--) {                          │   │
│  │          swap(&h.data[0], &h.data[i]);                         │   │
│  │          h.size--;                                              │   │
│  │          heapifyDown(&h, 0);                                    │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Copy back                                               │   │
│  │      for (int i = 0; i < n; i++) {                              │   │
│  │          arr[i] = h.data[i];                                    │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(n log n) - build O(n) + n × heapify O(log n)         │
│  SPACE: O(1) in-place                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Priority Queue dengan Heap

```
PRIORITY QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Queue dimana elemen dengan prioritas tertinggi diproses duluan       │
│                                                                         │
│  IMPLEMENTASI DENGAN HEAP:                                              │
│  • Max-Heap → Max Priority Queue                                       │
│  • Min-Heap → Min Priority Queue                                       │
│                                                                         │
│  OPERASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  insert(priority)  → heap insert     O(log n)                  │   │
│  │  extractMax()      → heap extract    O(log n)                  │   │
│  │  getMax()          → return root     O(1)                      │   │
│  │  isEmpty()         → check size      O(1)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PENGGUNAAN: Task Scheduler                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      int taskId;                                                │   │
│  │      int priority;                                              │   │
│  │  } Task;                                                        │   │
│  │                                                                  │   │
│  │  MaxHeap pq;                                                    │   │
│  │  initHeap(&pq);                                                 │   │
│  │                                                                  │   │
│  │  insert(&pq, (Task){1, 5});   // Task 1, priority 5            │   │
│  │  insert(&pq, (Task){2, 10});  // Task 2, priority 10           │   │
│  │  insert(&pq, (Task){3, 1});   // Task 3, priority 1            │   │
│  │                                                                  │   │
│  │  Task next = extractMax(&pq);                                   │   │
│  │  // next = Task 2 (priority 10) - highest priority             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN IMPLEMENTASI:                                             │
│  ┌───────────────────────┬──────────┬──────────┬──────────┐           │
│  │   IMPLEMENTASI        │  INSERT  │ EXTRACT  │   GET    │           │
│  ├───────────────────────┼──────────┼──────────┼──────────┤           │
│  │ Unsorted Array        │   O(1)   │   O(n)   │   O(n)   │           │
│  │ Sorted Array          │   O(n)   │   O(1)   │   O(1)   │           │
│  │ Binary Heap (BEST)    │ O(log n) │ O(log n) │   O(1)   │           │
│  └───────────────────────┴──────────┴──────────┴──────────┘           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Min-Heap

```
MIN-HEAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROPERTI: Parent <= Children                                          │
│                                                                         │
│              [10]         Root = MINIMUM                               │
│             /    \                                                      │
│          [20]   [30]                                                    │
│          /  \   /                                                       │
│        [50][40][60]                                                    │
│                                                                         │
│  PERBEDAAN DENGAN MAX-HEAP:                                             │
│  • heapifyUp: swap jika child < parent                                 │
│  • heapifyDown: swap dengan child yang LEBIH KECIL                    │
│                                                                         │
│  IMPLEMENTASI heapifyDown (Min-Heap):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void heapifyDownMin(MinHeap *h, int i) {                       │   │
│  │      int smallest = i;                                          │   │
│  │      int left = 2*i + 1;                                        │   │
│  │      int right = 2*i + 2;                                       │   │
│  │                                                                  │   │
│  │      if (left < h->size && h->data[left] < h->data[smallest])  │   │
│  │          smallest = left;                                       │   │
│  │                                                                  │   │
│  │      if (right < h->size && h->data[right] < h->data[smallest])│   │
│  │          smallest = right;                                      │   │
│  │                                                                  │   │
│  │      if (smallest != i) {                                       │   │
│  │          swap(&h->data[i], &h->data[smallest]);                │   │
│  │          heapifyDownMin(h, smallest);                           │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN MIN-HEAP:                                                     │
│  • Dijkstra's Shortest Path                                            │
│  • Prim's Minimum Spanning Tree                                        │
│  • Find k smallest elements                                            │
│  • Huffman Coding                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Aplikasi Heap

```
APLIKASI HEAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FIND K LARGEST ELEMENTS                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Gunakan Min-Heap ukuran k                                   │   │
│  │  void kLargest(int arr[], int n, int k) {                       │   │
│  │      MinHeap h; initHeap(&h);                                   │   │
│  │                                                                  │   │
│  │      for (int i = 0; i < n; i++) {                              │   │
│  │          insert(&h, arr[i]);                                    │   │
│  │          if (h.size > k) {                                      │   │
│  │              extractMin(&h);  // buang terkecil                │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │      // Heap sekarang berisi k largest                         │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Time: O(n log k)  - lebih baik dari O(n log n) jika k << n   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. MERGE K SORTED ARRAYS                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Array 1: [1, 4, 7]                                             │   │
│  │  Array 2: [2, 5, 8]                                             │   │
│  │  Array 3: [3, 6, 9]                                             │   │
│  │                                                                  │   │
│  │  Min-Heap: insert kepala dari setiap array                     │   │
│  │  Extract min, insert next element dari array yang sama         │   │
│  │                                                                  │   │
│  │  Result: [1, 2, 3, 4, 5, 6, 7, 8, 9]                           │   │
│  │                                                                  │   │
│  │  Time: O(n log k) dimana n = total elements, k = jumlah array  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. RUNNING MEDIAN                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Gunakan 2 heap:                                                │   │
│  │  • Max-Heap untuk setengah kecil                               │   │
│  │  • Min-Heap untuk setengah besar                               │   │
│  │                                                                  │   │
│  │  Median = root dari heap yang lebih besar                      │   │
│  │         atau average dari kedua root                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Kompleksitas Heap

```
KOMPLEKSITAS OPERASI HEAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────┬───────────────┐                           │
│  │      OPERASI            │  KOMPLEKSITAS │                           │
│  ├─────────────────────────┼───────────────┤                           │
│  │ Insert                  │   O(log n)    │                           │
│  │ Extract Max/Min         │   O(log n)    │                           │
│  │ Get Max/Min             │   O(1)        │                           │
│  │ Build Heap              │   O(n)        │                           │
│  │ Heap Sort               │   O(n log n)  │                           │
│  │ Delete arbitary         │   O(log n)    │                           │
│  │ Decrease/Increase key   │   O(log n)    │                           │
│  └─────────────────────────┴───────────────┘                           │
│                                                                         │
│  SPACE: O(n) untuk menyimpan n elemen                                  │
│                                                                         │
│  MENGAPA BUILD HEAP O(n)?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Level terakhir: n/2 nodes   × 0 swaps = 0                     │   │
│  │  Level kedua terakhir: n/4  × 1 swap  = n/4                    │   │
│  │  Level ketiga terakhir: n/8 × 2 swaps = n/4                    │   │
│  │  ...                                                            │   │
│  │                                                                  │   │
│  │  Total = n/4 + n/4 + n/4 + ... ≈ O(n)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. HEAP                                                                │
│     • Complete binary tree + heap property                             │
│     • Max-Heap: parent >= children                                     │
│     • Min-Heap: parent <= children                                     │
│                                                                         │
│  2. REPRESENTASI ARRAY                                                  │
│     • Parent(i) = (i-1)/2                                              │
│     • Left(i) = 2i+1, Right(i) = 2i+2                                 │
│                                                                         │
│  3. OPERASI                                                             │
│     • Insert: add last + heapify up (O(log n))                        │
│     • Extract: swap root + heapify down (O(log n))                    │
│     • Build: heapify dari bawah (O(n))                                │
│                                                                         │
│  4. HEAP SORT                                                           │
│     • Build heap + extract satu-satu                                   │
│     • O(n log n), in-place                                             │
│                                                                         │
│  5. PRIORITY QUEUE                                                      │
│     • Implementasi terbaik dengan heap                                 │
│     • Insert & extract: O(log n)                                       │
│                                                                         │
│  6. APLIKASI                                                            │
│     • Priority scheduling, k-largest/smallest                         │
│     • Merge sorted arrays, running median                             │
│     • Dijkstra, Prim, Huffman coding                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Latihan

```
LATIHAN

1. Build Max-Heap dari array: [3, 1, 6, 5, 2, 4]
   Gambarkan proses step by step.

2. Dari heap hasil soal 1, lakukan extractMax() 3 kali.
   Gambarkan proses heapify down setiap kali.

3. Implementasikan Min-Heap dengan operasi:
   - insert, extractMin, getMin, isEmpty

4. Implementasikan Heap Sort dan bandingkan dengan Quick Sort
   untuk array random size 10000.

5. Temukan k=3 elemen terbesar dari array [5,1,9,3,7,2,8,4,6]
   menggunakan Min-Heap.

6. Implementasikan Priority Queue untuk Task Scheduler:
   - Task memiliki id, priority, dan nama
   - Extract task dengan priority tertinggi

7. Implementasikan fungsi untuk mengecek apakah array
   merepresentasikan valid Max-Heap.

8. Merge 3 sorted arrays menggunakan Min-Heap:
   A = [1, 5, 9]
   B = [2, 6, 10]
   C = [3, 7, 11]
```

---

## 14. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 15. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Graph dan Representasinya**
- Konsep Graph (vertex, edge)
- Jenis: Directed, Undirected, Weighted
- Representasi: Adjacency Matrix, Adjacency List
- Traversal: BFS, DFS
