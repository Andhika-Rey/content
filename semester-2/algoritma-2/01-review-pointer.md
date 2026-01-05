# Review Pointer dan Memori
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Fundamental
**Keywords:** pointer, memori, address, dereference, dynamic allocation, heap

---

## 1. Pendahuluan

```
POINTER DAN MANAJEMEN MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA POINTER PENTING?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Algoritma dan Struktur Data 2 membahas struktur data yang     │   │
│  │  memerlukan ALOKASI DINAMIS dan REFERENSI antar node:          │   │
│  │                                                                  │   │
│  │  • Linked List   → node terhubung via pointer                  │   │
│  │  • Tree          → parent-child via pointer                    │   │
│  │  • Graph         → adjacency via pointer                       │   │
│  │  • Stack/Queue   → implementasi dinamis                        │   │
│  │                                                                  │   │
│  │  TANPA POINTER, struktur data ini TIDAK BISA diimplementasi!   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REVIEW SEMESTER 1 → FONDASI SEMESTER 2                                │
│                                                                         │
│  Semester 1:              Semester 2:                                  │
│  ┌──────────────┐         ┌──────────────┐                             │
│  │ Array        │    →    │ Linked List  │                             │
│  │ (statis)     │         │ (dinamis)    │                             │
│  └──────────────┘         └──────────────┘                             │
│  ┌──────────────┐         ┌──────────────┐                             │
│  │ Rekursi      │    →    │ Tree/Graph   │                             │
│  │ (fungsi)     │         │ (traversal)  │                             │
│  └──────────────┘         └──────────────┘                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Memori Komputer

```
ORGANISASI MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MEMORI = array besar dari BYTE, setiap byte punya ALAMAT              │
│                                                                         │
│  Alamat          Konten                                                │
│  ─────────────────────────                                             │
│  0x00000000      [byte 0]                                              │
│  0x00000001      [byte 1]                                              │
│  0x00000002      [byte 2]                                              │
│  ...              ...                                                   │
│  0xFFFFFFFF      [byte n]   (untuk 32-bit)                            │
│                                                                         │
│  SEGMEN MEMORI PROGRAM:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    HIGH MEMORY                                                  │   │
│  │   ┌─────────────────────┐                                       │   │
│  │   │       STACK         │  ← variabel lokal, parameter fungsi  │   │
│  │   │         ↓           │    (tumbuh ke bawah)                 │   │
│  │   │                     │                                       │   │
│  │   │         ↑           │                                       │   │
│  │   │        HEAP         │  ← alokasi dinamis (malloc, new)     │   │
│  │   │                     │    (tumbuh ke atas)                  │   │
│  │   ├─────────────────────┤                                       │   │
│  │   │   BSS (uninitialized)│  ← variabel global tidak terinisialisasi│
│  │   ├─────────────────────┤                                       │   │
│  │   │   DATA (initialized)│  ← variabel global terinisialisasi    │   │
│  │   ├─────────────────────┤                                       │   │
│  │   │       TEXT          │  ← kode program                       │   │
│  │   └─────────────────────┘                                       │   │
│  │    LOW MEMORY                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pointer Dasar

```
POINTER - VARIABEL YANG MENYIMPAN ALAMAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEKLARASI POINTER:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int *ptr;        // pointer ke int                             │   │
│  │  char *str;       // pointer ke char                            │   │
│  │  float *fp;       // pointer ke float                           │   │
│  │  void *vp;        // pointer generik                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERATOR POINTER:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  &  → Address-of operator (mengambil alamat)                    │   │
│  │  *  → Dereference operator (mengakses nilai di alamat)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  int x = 42;                                                           │
│  int *ptr = &x;    // ptr menyimpan alamat x                          │
│                                                                         │
│  MEMORI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Variabel    Alamat       Nilai                                 │   │
│  │  ─────────────────────────────                                  │   │
│  │  x           0x1000       42                                    │   │
│  │  ptr         0x2000       0x1000  ──────────────┐               │   │
│  │                                                 │               │   │
│  │                           ┌─────────────────────┘               │   │
│  │                           │                                      │   │
│  │                           ▼                                      │   │
│  │                    x = 42                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI:                                                               │
│  printf("%d", x);       // Output: 42                                  │
│  printf("%p", ptr);     // Output: 0x1000                              │
│  printf("%d", *ptr);    // Output: 42 (dereference)                    │
│  *ptr = 100;            // x sekarang = 100                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Pointer dan Array

```
POINTER DAN ARRAY - HUBUNGAN ERAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARRAY ADALAH POINTER KE ELEMEN PERTAMA:                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int arr[5] = {10, 20, 30, 40, 50};                             │   │
│  │                                                                  │   │
│  │  arr == &arr[0]     // nama array = alamat elemen pertama      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  Index:     [0]     [1]     [2]     [3]     [4]                       │
│            ┌─────┬─────┬─────┬─────┬─────┐                            │
│  arr:      │ 10  │ 20  │ 30  │ 40  │ 50  │                            │
│            └─────┴─────┴─────┴─────┴─────┘                            │
│  Alamat:   0x100  0x104  0x108  0x10C  0x110                          │
│              ↑                                                         │
│             arr                                                        │
│                                                                         │
│  POINTER ARITHMETIC:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  arr + 0  → 0x100  → arr[0] = 10                               │   │
│  │  arr + 1  → 0x104  → arr[1] = 20                               │   │
│  │  arr + 2  → 0x108  → arr[2] = 30                               │   │
│  │  arr + i  → 0x100 + i*sizeof(int)  → arr[i]                    │   │
│  │                                                                  │   │
│  │  *(arr + i) == arr[i]    // ekuivalen!                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRAVERSAL DENGAN POINTER:                                              │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  int *ptr = arr;                                                       │
│  for (int i = 0; i < 5; i++) {                                         │
│      printf("%d ", *ptr);    // 10 20 30 40 50                        │
│      ptr++;                  // pindah ke elemen berikutnya           │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Alokasi Memori Dinamis

```
DYNAMIC MEMORY ALLOCATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI ALOKASI (C):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  malloc(size)    : alokasi size byte, tidak diinisialisasi     │   │
│  │  calloc(n, size) : alokasi n × size byte, diinisialisasi 0     │   │
│  │  realloc(ptr, size): resize alokasi yang sudah ada             │   │
│  │  free(ptr)       : dealokasi memori                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH MALLOC:                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  // Alokasi array 5 integer di HEAP                                   │
│  int *arr = (int*) malloc(5 * sizeof(int));                           │
│                                                                         │
│  if (arr == NULL) {                                                    │
│      printf("Alokasi gagal!\n");                                      │
│      exit(1);                                                          │
│  }                                                                     │
│                                                                         │
│  // Gunakan array                                                      │
│  for (int i = 0; i < 5; i++) {                                         │
│      arr[i] = i * 10;                                                  │
│  }                                                                     │
│                                                                         │
│  // WAJIB free setelah selesai!                                        │
│  free(arr);                                                            │
│  arr = NULL;    // best practice                                       │
│                                                                         │
│  HEAP VS STACK:                                                         │
│  ┌───────────────────────────┬───────────────────────────┐             │
│  │         STACK             │          HEAP             │             │
│  ├───────────────────────────┼───────────────────────────┤             │
│  │ Otomatis (variabel lokal) │ Manual (malloc/free)      │             │
│  │ Ukuran terbatas           │ Ukuran besar              │             │
│  │ LIFO                      │ Scattered                 │             │
│  │ Cepat                     │ Lebih lambat              │             │
│  │ Auto cleanup              │ HARUS di-free             │             │
│  └───────────────────────────┴───────────────────────────┘             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Pointer ke Struct

```
POINTER KE STRUCT - FONDASI LINKED STRUCTURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUCT NODE (preview Linked List):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int data;                                                  │   │
│  │      struct Node *next;    // pointer ke node berikutnya       │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAKSES MEMBER:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node n;                                                        │   │
│  │  n.data = 10;         // akses via dot (.)                     │   │
│  │                                                                  │   │
│  │  Node *ptr = &n;                                                │   │
│  │  (*ptr).data = 10;    // dereference + dot                     │   │
│  │  ptr->data = 10;      // ARROW OPERATOR (lebih simpel)         │   │
│  │                                                                  │   │
│  │  ptr->member  ==  (*ptr).member                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMBUAT NODE DINAMIS:                                                  │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  // Alokasi node baru                                                  │
│  Node *newNode = (Node*) malloc(sizeof(Node));                        │
│                                                                         │
│  if (newNode != NULL) {                                                │
│      newNode->data = 42;                                               │
│      newNode->next = NULL;                                             │
│  }                                                                     │
│                                                                         │
│  VISUALISASI:                                                           │
│  ┌──────────────────────────┐                                          │
│  │ newNode                  │                                          │
│  │ ┌────────┬─────────────┐ │                                          │
│  │ │ data   │ next        │ │                                          │
│  │ │  42    │  NULL       │ │                                          │
│  │ └────────┴─────────────┘ │                                          │
│  └──────────────────────────┘                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Pointer to Pointer

```
DOUBLE POINTER (POINTER KE POINTER)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEKLARASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int x = 5;                                                     │   │
│  │  int *ptr = &x;       // pointer ke int                        │   │
│  │  int **pptr = &ptr;   // pointer ke pointer ke int             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  ┌────────┐      ┌────────┐      ┌────────┐                           │
│  │  pptr  │ ──→  │  ptr   │ ──→  │   x    │                           │
│  │ 0x3000 │      │ 0x2000 │      │ 0x1000 │                           │
│  └────────┘      └────────┘      └────────┘                           │
│     ||              ||              ||                                 │
│   0x2000          0x1000            5                                  │
│                                                                        │
│  DEREFERENCING:                                                         │
│  *pptr   == ptr    == 0x1000  (alamat x)                              │
│  **pptr  == *ptr   == 5       (nilai x)                               │
│                                                                         │
│  KEGUNAAN:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Modifikasi pointer dari dalam fungsi                       │   │
│  │                                                                  │   │
│  │     void insertHead(Node **head, int data) {                   │   │
│  │         Node *newNode = malloc(sizeof(Node));                  │   │
│  │         newNode->data = data;                                   │   │
│  │         newNode->next = *head;                                  │   │
│  │         *head = newNode;    // modifikasi pointer head         │   │
│  │     }                                                           │   │
│  │                                                                  │   │
│  │  2. Array of pointers                                           │   │
│  │                                                                  │   │
│  │     int *arrPtr[3];    // array of 3 pointers to int           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Common Pointer Errors

```
KESALAHAN UMUM POINTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DANGLING POINTER                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int *ptr = malloc(sizeof(int));                                │   │
│  │  *ptr = 10;                                                     │   │
│  │  free(ptr);           // memori di-dealokasi                   │   │
│  │  printf("%d", *ptr);  // BAHAYA! ptr masih menunjuk ke alamat │   │
│  │                       // yang sudah di-free                    │   │
│  │                                                                  │   │
│  │  SOLUSI: ptr = NULL; setelah free                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. MEMORY LEAK                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void leak() {                                                  │   │
│  │      int *ptr = malloc(100);                                   │   │
│  │      // tidak ada free(ptr)!                                    │   │
│  │  }   // ptr hilang, tapi memori masih ter-alokasi              │   │
│  │                                                                  │   │
│  │  SOLUSI: Selalu free() sebelum keluar scope                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. NULL POINTER DEREFERENCE                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int *ptr = NULL;                                               │   │
│  │  *ptr = 5;            // SEGFAULT!                              │   │
│  │                                                                  │   │
│  │  SOLUSI: Selalu cek NULL sebelum dereference                   │   │
│  │                                                                  │   │
│  │  if (ptr != NULL) {                                            │   │
│  │      *ptr = 5;                                                  │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. WILD POINTER (tidak diinisialisasi)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int *ptr;            // tidak diinisialisasi, nilai random    │   │
│  │  *ptr = 10;           // menulis ke alamat random!             │   │
│  │                                                                  │   │
│  │  SOLUSI: Selalu inisialisasi pointer                           │   │
│  │                                                                  │   │
│  │  int *ptr = NULL;     // atau langsung assign alamat valid     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. POINTER                                                             │
│     • Variabel yang menyimpan alamat memori                            │
│     • & = address-of, * = dereference                                  │
│                                                                         │
│  2. MEMORI                                                              │
│     • Stack: otomatis, variabel lokal                                  │
│     • Heap: manual, malloc/free                                        │
│                                                                         │
│  3. POINTER ARITHMETIC                                                  │
│     • ptr + i maju sebanyak i × sizeof(*ptr)                          │
│     • *(arr + i) == arr[i]                                             │
│                                                                         │
│  4. DYNAMIC ALLOCATION                                                  │
│     • malloc(): alokasi                                                 │
│     • free(): dealokasi                                                 │
│     • WAJIB free untuk mencegah memory leak                            │
│                                                                         │
│  5. POINTER KE STRUCT                                                   │
│     • ptr->member untuk akses                                          │
│     • Fondasi untuk Linked List, Tree, Graph                           │
│                                                                         │
│  6. DOUBLE POINTER                                                      │
│     • int **pptr                                                       │
│     • Untuk modifikasi pointer dari fungsi                             │
│                                                                         │
│  7. HINDARI                                                             │
│     • Dangling pointer                                                  │
│     • Memory leak                                                       │
│     • NULL dereference                                                  │
│     • Wild pointer                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Apa output dari kode berikut?
   int a = 10, b = 20;
   int *p = &a, *q = &b;
   *p = *q;
   printf("%d %d", a, b);

2. Gambarkan diagram memori untuk:
   int arr[3] = {1, 2, 3};
   int *ptr = arr;
   ptr++;
   *ptr = 10;

3. Apa yang salah dengan kode ini?
   int* getNum() {
       int x = 5;
       return &x;
   }

4. Implementasikan fungsi swap menggunakan pointer:
   void swap(int *a, int *b);

5. Alokasikan array 10 integer di heap, isi dengan 0-9,
   lalu free dengan benar.

6. Diberikan struct:
   typedef struct {
       char nama[50];
       int nilai;
   } Mahasiswa;
   
   Alokasikan satu Mahasiswa di heap, isi datanya,
   akses menggunakan arrow operator, lalu free.

7. Jelaskan perbedaan antara:
   int *ptr = arr;
   dan
   int *ptr = &arr[0];
```

---

## 11. Referensi

1. Kernighan, B. & Ritchie, D. (1988). *The C Programming Language*. Prentice Hall.
2. Reek, K. (1997). *Pointers on C*. Addison-Wesley.
3. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Linked List (Single, Double, Circular)**
- Konsep dan struktur Linked List
- Operasi dasar (insert, delete, search)
- Perbandingan dengan Array
- Implementasi berbagai variasi Linked List
