# Queue (Antrian) dan Deque
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Fundamental
**Keywords:** queue, FIFO, enqueue, dequeue, circular queue, deque, priority queue

---

## 1. Pendahuluan

```
QUEUE - STRUKTUR DATA FIFO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Queue adalah struktur data linear yang mengikuti prinsip              │
│  FIFO (First In First Out)                                             │
│                                                                         │
│  ANALOGI DUNIA NYATA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Antrian Bank       Antrian Printer       Antrian Checkout     │   │
│  │                                                                  │   │
│  │   ●→ ●→ ●→ ●→ ■      [Doc1][Doc2][Doc3]    ●→ ●→ ●→ [Kasir]    │   │
│  │                               ↓                                 │   │
│  │   MASUK      KELUAR        PRINT                                │   │
│  │   (REAR)     (FRONT)                                            │   │
│  │                                                                  │   │
│  │   Yang pertama datang = yang pertama dilayani                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI UTAMA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  enqueue(x) : Memasukkan elemen x ke REAR (belakang)           │   │
│  │  dequeue()  : Menghapus dan mengembalikan elemen FRONT         │   │
│  │  front()    : Melihat elemen FRONT tanpa menghapus             │   │
│  │  rear()     : Melihat elemen REAR                               │   │
│  │  isEmpty()  : Cek apakah queue kosong                          │   │
│  │  isFull()   : Cek apakah queue penuh                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI OPERASI:                                                   │
│                                                                         │
│   Initial:   FRONT ──────────────────────── REAR                       │
│              │                               │                          │
│              └──[10]──[20]──[30]─────────────┘                         │
│                                                                         │
│   enqueue(40):                                                         │
│              FRONT ──────────────────────────────── REAR               │
│              │                                       │                  │
│              └──[10]──[20]──[30]──[40]───────────────┘                 │
│                                                                         │
│   dequeue():  return 10                                                 │
│              FRONT ────────────────────── REAR                         │
│              │                             │                            │
│              └──[20]──[30]──[40]───────────┘                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Implementasi dengan Array (Linear)

```
QUEUE MENGGUNAKAN ARRAY LINEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR DATA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  #define MAX_SIZE 100                                           │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      int data[MAX_SIZE];                                        │   │
│  │      int front;    // index elemen depan                       │   │
│  │      int rear;     // index elemen belakang                    │   │
│  │  } Queue;                                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│   Index:  [0]    [1]    [2]    [3]    [4]   ...   [99]                │
│          ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┐                  │
│   data:  │     │ 10  │ 20  │ 30  │     │ ... │     │                  │
│          └─────┴─────┴─────┴─────┴─────┴─────┴─────┘                  │
│                  ↑                 ↑                                   │
│               front=1           rear=3                                 │
│                                                                         │
│  MASALAH ARRAY LINEAR:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Setelah beberapa dequeue, front bergerak ke kanan              │   │
│  │  Space di depan "terbuang" → FALSE OVERFLOW                    │   │
│  │                                                                  │   │
│  │  [  ][  ][  ][50][60][70][80][90] ←─ rear = MAX-1               │   │
│  │              ↑                                                   │   │
│  │           front=3                                                │   │
│  │                                                                  │   │
│  │  Queue "penuh" padahal ada ruang kosong di depan!              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI: CIRCULAR QUEUE                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Circular Queue

```
CIRCULAR QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Array dianggap "melingkar" - setelah index terakhir, kembali ke 0    │
│                                                                         │
│  VISUALISASI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ┌─────────────────────┐                            │   │
│  │              │                     │                            │   │
│  │       [6]────┴───[7]     Array:   │                            │   │
│  │      /               \            [0][1][2][3][4][5][6][7]     │   │
│  │    [5]                [0]         │70│  │  │30│40│50│60│  │     │   │
│  │    │                    │              ↑      ↑                 │   │
│  │    [4]──────────────[1]         front=3   rear=6               │   │
│  │      \               /                                          │   │
│  │       [3]────────[2]             Next rear: (6+1)%8 = 7        │   │
│  │                                   Next front: (3+1)%8 = 4       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULA KUNCI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  nextIndex = (currentIndex + 1) % MAX_SIZE                      │   │
│  │                                                                  │   │
│  │  Contoh: MAX_SIZE = 8                                           │   │
│  │  (7 + 1) % 8 = 0   ← wrap around!                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONDISI KOSONG vs PENUH:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KOSONG: front == -1 (atau count == 0)                         │   │
│  │  PENUH:  (rear + 1) % MAX_SIZE == front                        │   │
│  │                                                                  │   │
│  │  Alternatif: simpan variabel 'count' atau 'size'               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Operasi Circular Queue

```
OPERASI CIRCULAR QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INISIALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      int data[MAX_SIZE];                                        │   │
│  │      int front, rear;                                           │   │
│  │      int count;    // jumlah elemen                            │   │
│  │  } Queue;                                                       │   │
│  │                                                                  │   │
│  │  void initQueue(Queue *q) {                                     │   │
│  │      q->front = 0;                                              │   │
│  │      q->rear = -1;                                              │   │
│  │      q->count = 0;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  int isEmpty(Queue *q) { return q->count == 0; }               │   │
│  │  int isFull(Queue *q) { return q->count == MAX_SIZE; }         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ENQUEUE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void enqueue(Queue *q, int value) {                            │   │
│  │      if (isFull(q)) {                                           │   │
│  │          printf("Queue Overflow!\n");                           │   │
│  │          return;                                                 │   │
│  │      }                                                          │   │
│  │      q->rear = (q->rear + 1) % MAX_SIZE;   // circular         │   │
│  │      q->data[q->rear] = value;                                  │   │
│  │      q->count++;                                                │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEQUEUE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int dequeue(Queue *q) {                                        │   │
│  │      if (isEmpty(q)) {                                          │   │
│  │          printf("Queue Underflow!\n");                          │   │
│  │          return -1;                                             │   │
│  │      }                                                          │   │
│  │      int value = q->data[q->front];                             │   │
│  │      q->front = (q->front + 1) % MAX_SIZE;  // circular        │   │
│  │      q->count--;                                                │   │
│  │      return value;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FRONT & REAR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int front(Queue *q) {                                          │   │
│  │      if (isEmpty(q)) return -1;                                 │   │
│  │      return q->data[q->front];                                  │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  int rear(Queue *q) {                                           │   │
│  │      if (isEmpty(q)) return -1;                                 │   │
│  │      return q->data[q->rear];                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Implementasi dengan Linked List

```
QUEUE MENGGUNAKAN LINKED LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR DATA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int data;                                                  │   │
│  │      struct Node *next;                                         │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      Node *front;     // untuk dequeue (O(1))                  │   │
│  │      Node *rear;      // untuk enqueue (O(1))                  │   │
│  │  } Queue;                                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│   front                                              rear              │
│     │                                                 │                │
│     ▼                                                 ▼                │
│   ┌────┬────┐   ┌────┬────┐   ┌────┬────┐   ┌────┬────┐              │
│   │ 10 │  ●─┼──→│ 20 │  ●─┼──→│ 30 │  ●─┼──→│ 40 │NULL│              │
│   └────┴────┘   └────┴────┘   └────┴────┘   └────┴────┘              │
│                                                                         │
│   ENQUEUE: Insert di rear (O(1))                                       │
│   DEQUEUE: Delete di front (O(1))                                      │
│                                                                         │
│  KEUNTUNGAN:                                                            │
│  • Ukuran dinamis                                                       │
│  • Tidak ada overflow (selama ada memori)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Operasi Queue (Linked List)

```
OPERASI QUEUE - LINKED LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INISIALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void initQueue(Queue *q) {                                     │   │
│  │      q->front = NULL;                                           │   │
│  │      q->rear = NULL;                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  int isEmpty(Queue *q) {                                        │   │
│  │      return q->front == NULL;                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ENQUEUE (Insert at Rear):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void enqueue(Queue *q, int value) {                            │   │
│  │      Node *newNode = (Node*) malloc(sizeof(Node));             │   │
│  │      newNode->data = value;                                     │   │
│  │      newNode->next = NULL;                                      │   │
│  │                                                                  │   │
│  │      if (isEmpty(q)) {                                          │   │
│  │          q->front = newNode;                                    │   │
│  │          q->rear = newNode;                                     │   │
│  │      } else {                                                   │   │
│  │          q->rear->next = newNode;   // link ke node baru       │   │
│  │          q->rear = newNode;         // update rear             │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEQUEUE (Delete from Front):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int dequeue(Queue *q) {                                        │   │
│  │      if (isEmpty(q)) {                                          │   │
│  │          printf("Queue Underflow!\n");                          │   │
│  │          return -1;                                             │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      Node *temp = q->front;                                     │   │
│  │      int value = temp->data;                                    │   │
│  │      q->front = q->front->next;                                 │   │
│  │                                                                  │   │
│  │      if (q->front == NULL) {   // queue jadi kosong            │   │
│  │          q->rear = NULL;                                        │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      free(temp);                                                │   │
│  │      return value;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Deque (Double-Ended Queue)

```
DEQUE - DOUBLE ENDED QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Deque = Queue yang bisa insert/delete dari KEDUA ujung                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   insertFront ──→  ┌────┬────┬────┬────┐  ←── insertRear        │   │
│  │                    │ 10 │ 20 │ 30 │ 40 │                        │   │
│  │   deleteFront ←──  └────┴────┴────┴────┘  ──→ deleteRear        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  insertFront(x) : Insert di depan                               │   │
│  │  insertRear(x)  : Insert di belakang                            │   │
│  │  deleteFront()  : Delete dari depan                             │   │
│  │  deleteRear()   : Delete dari belakang                          │   │
│  │  getFront()     : Lihat elemen depan                            │   │
│  │  getRear()      : Lihat elemen belakang                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI (Circular Array):                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  void insertFront(Deque *d, int value) {                               │
│      if (isFull(d)) return;                                            │
│                                                                         │
│      // Geser front ke KIRI (dengan wrap)                              │
│      d->front = (d->front - 1 + MAX_SIZE) % MAX_SIZE;                  │
│      d->data[d->front] = value;                                        │
│      d->count++;                                                       │
│  }                                                                     │
│                                                                         │
│  void insertRear(Deque *d, int value) {                                │
│      if (isFull(d)) return;                                            │
│                                                                         │
│      d->rear = (d->rear + 1) % MAX_SIZE;                               │
│      d->data[d->rear] = value;                                         │
│      d->count++;                                                       │
│  }                                                                     │
│                                                                         │
│  KEGUNAAN:                                                              │
│  • Sliding window maximum/minimum                                       │
│  • Palindrome checking                                                  │
│  • Work stealing (parallel computing)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Priority Queue

```
PRIORITY QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Queue dimana elemen dengan PRIORITAS TERTINGGI diproses duluan       │
│  (bukan berdasarkan urutan masuk)                                      │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Emergency Room:                                                 │   │
│  │  • Pasien kritis (prioritas 10) → langsung ditangani           │   │
│  │  • Pasien flu (prioritas 2) → antri lebih lama                 │   │
│  │                                                                  │   │
│  │  Task Scheduler:                                                │   │
│  │  • High priority process dijalankan dulu                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  insert(x, priority) : Insert dengan prioritas tertentu        │   │
│  │  deleteMax()         : Hapus & return elemen prioritas maks    │   │
│  │  getMax()            : Lihat elemen prioritas maks             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI & KOMPLEKSITAS:                                           │
│  ┌───────────────────────────┬──────────┬──────────┬──────────┐        │
│  │      STRUKTUR             │  INSERT  │ DELETE   │  GET     │        │
│  ├───────────────────────────┼──────────┼──────────┼──────────┤        │
│  │ Unsorted Array            │   O(1)   │   O(n)   │   O(n)   │        │
│  │ Sorted Array              │   O(n)   │   O(1)   │   O(1)   │        │
│  │ Unsorted Linked List      │   O(1)   │   O(n)   │   O(n)   │        │
│  │ Sorted Linked List        │   O(n)   │   O(1)   │   O(1)   │        │
│  │ Binary Heap (BEST)        │ O(log n) │ O(log n) │   O(1)   │        │
│  └───────────────────────────┴──────────┴──────────┴──────────┘        │
│                                                                         │
│  → Binary Heap akan dibahas di chapter HEAP                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Aplikasi Queue

```
APLIKASI QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BFS (Breadth First Search)                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void BFS(Graph *g, int start) {                                │   │
│  │      Queue q; initQueue(&q);                                    │   │
│  │      int visited[MAX] = {0};                                    │   │
│  │                                                                  │   │
│  │      visited[start] = 1;                                        │   │
│  │      enqueue(&q, start);                                        │   │
│  │                                                                  │   │
│  │      while (!isEmpty(&q)) {                                     │   │
│  │          int v = dequeue(&q);                                   │   │
│  │          printf("%d ", v);                                      │   │
│  │                                                                  │   │
│  │          for each neighbor u of v:                              │   │
│  │              if (!visited[u]) {                                 │   │
│  │                  visited[u] = 1;                                │   │
│  │                  enqueue(&q, u);                                │   │
│  │              }                                                  │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. CPU SCHEDULING (Round Robin)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Process Queue: [P1] [P2] [P3]                                  │   │
│  │                                                                  │   │
│  │  1. Dequeue P1, jalankan untuk time quantum (misal 3ms)        │   │
│  │  2. Jika P1 belum selesai, enqueue kembali ke belakang         │   │
│  │  3. Dequeue P2, jalankan...                                     │   │
│  │  4. Repeat                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PRINT QUEUE                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dokumen masuk antrian → dicetak sesuai urutan masuk           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. BUFFER (Keyboard, I/O)                                              │
│  5. MESSAGE QUEUE (async communication)                                 │
│  6. LEVEL ORDER TRAVERSAL (Tree)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Perbandingan Stack vs Queue

```
STACK vs QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────┬───────────────────────┐                     │
│  │        STACK          │        QUEUE          │                     │
│  ├───────────────────────┼───────────────────────┤                     │
│  │ LIFO                  │ FIFO                  │                     │
│  │ (Last In First Out)   │ (First In First Out)  │                     │
│  ├───────────────────────┼───────────────────────┤                     │
│  │ Insert/Delete di TOP  │ Insert REAR,          │                     │
│  │                       │ Delete FRONT          │                     │
│  ├───────────────────────┼───────────────────────┤                     │
│  │ push, pop, peek       │ enqueue, dequeue,     │                     │
│  │                       │ front                 │                     │
│  ├───────────────────────┼───────────────────────┤                     │
│  │ DFS, Recursion,       │ BFS, Scheduling,      │                     │
│  │ Undo, Expression      │ Buffer, Level Order   │                     │
│  ├───────────────────────┼───────────────────────┤                     │
│  │ Satu ujung            │ Dua ujung             │                     │
│  │                       │ (masuk-keluar beda)   │                     │
│  └───────────────────────┴───────────────────────┘                     │
│                                                                         │
│  VARIASI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DEQUE:  Insert/Delete di KEDUA ujung                          │   │
│  │          → Bisa jadi Stack ATAU Queue                          │   │
│  │                                                                  │   │
│  │  PRIORITY QUEUE:  Tidak berdasarkan urutan masuk               │   │
│  │                   → Berdasarkan PRIORITAS                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. QUEUE                                                               │
│     • Struktur FIFO (First In First Out)                              │
│     • Operasi: enqueue, dequeue, front, isEmpty                       │
│                                                                         │
│  2. IMPLEMENTASI                                                        │
│     • Array Linear: masalah false overflow                             │
│     • Circular Array: (index + 1) % MAX_SIZE                          │
│     • Linked List: front & rear pointer                               │
│                                                                         │
│  3. DEQUE                                                               │
│     • Insert/Delete di kedua ujung                                     │
│     • Bisa berfungsi sebagai Stack atau Queue                         │
│                                                                         │
│  4. PRIORITY QUEUE                                                      │
│     • Elemen prioritas tinggi keluar duluan                           │
│     • Best implementation: Binary Heap O(log n)                       │
│                                                                         │
│  5. KOMPLEKSITAS (semua O(1) untuk queue biasa)                        │
│                                                                         │
│  6. APLIKASI                                                            │
│     • BFS, CPU Scheduling, Print Queue                                 │
│     • Buffer, Message Queue, Level Order                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Implementasikan circular queue dengan array:
   - enqueue, dequeue, front, rear, isEmpty, isFull, display

2. Implementasikan queue dengan linked list.

3. Implementasikan Deque dengan double linked list.

4. Simulasikan Round Robin CPU Scheduling:
   Input: Process P1(4ms), P2(3ms), P3(5ms), quantum = 2ms
   Output: Urutan eksekusi dan waktu selesai tiap process

5. Implementasikan level order traversal binary tree
   menggunakan queue (akan dipelajari di chapter Tree).

6. Reverse queue menggunakan stack.
   Input: [1, 2, 3, 4, 5]
   Output: [5, 4, 3, 2, 1]

7. Generate bilangan biner 1 sampai n menggunakan queue.
   Input: n = 5
   Output: 1, 10, 11, 100, 101

8. Implementasikan priority queue sederhana dengan sorted array.
```

---

## 13. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 14. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Tree dan Binary Tree**
- Konsep dan terminologi Tree
- Binary Tree: struktur dan properties
- Traversal: Inorder, Preorder, Postorder, Level Order
- Implementasi dan aplikasi
