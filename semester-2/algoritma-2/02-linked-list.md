# Linked List (Single, Double, Circular)
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Kode:** 2025-12-18
**Level:** Fundamental
**Keywords:** linked list, single, double, circular, node, pointer, dynamic

---

## 1. Pendahuluan

```
LINKED LIST - STRUKTUR DATA DINAMIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Linked List adalah struktur data yang terdiri dari NODE-NODE         │
│  yang terhubung melalui POINTER                                        │
│                                                                         │
│  STRUKTUR NODE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────────────────┐                                   │   │
│  │  │  DATA  │     NEXT       │                                   │   │
│  │  │  (isi) │  (pointer ke   │                                   │   │
│  │  │        │   node lain)   │                                   │   │
│  │  └──────────────────────────┘                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI LINKED LIST:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  head                                                           │   │
│  │   │                                                             │   │
│  │   ▼                                                             │   │
│  │  ┌────┬────┐   ┌────┬────┐   ┌────┬────┐   ┌────┬────┐        │   │
│  │  │ 10 │  ●─┼──→│ 20 │  ●─┼──→│ 30 │  ●─┼──→│ 40 │NULL│        │   │
│  │  └────┴────┘   └────┴────┘   └────┴────┘   └────┴────┘        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN DENGAN ARRAY:                                             │
│  ┌─────────────────────────┬────────────────────────────┐              │
│  │        ARRAY            │       LINKED LIST          │              │
│  ├─────────────────────────┼────────────────────────────┤              │
│  │ Ukuran tetap            │ Ukuran dinamis            │              │
│  │ Akses O(1) by index     │ Akses O(n) by traversal   │              │
│  │ Insert/Delete O(n)      │ Insert/Delete O(1)*       │              │
│  │ Memori kontinu          │ Memori scattered          │              │
│  │ Cache friendly          │ Not cache friendly        │              │
│  └─────────────────────────┴────────────────────────────┘              │
│  * jika posisi sudah diketahui                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Single Linked List - Struktur

```
SINGLE LINKED LIST - STRUKTUR DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI STRUCT:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int data;                                                  │   │
│  │      struct Node *next;                                         │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  │  // Pointer ke head                                             │   │
│  │  Node *head = NULL;                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMBUAT NODE BARU:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* createNode(int data) {                                   │   │
│  │      Node *newNode = (Node*) malloc(sizeof(Node));             │   │
│  │      if (newNode == NULL) {                                     │   │
│  │          printf("Memory allocation failed!\n");                │   │
│  │          exit(1);                                               │   │
│  │      }                                                          │   │
│  │      newNode->data = data;                                      │   │
│  │      newNode->next = NULL;                                      │   │
│  │      return newNode;                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Single Linked List - Operasi Insert

```
OPERASI INSERT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. INSERT AT HEAD (O(1))                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SEBELUM:  head → [10] → [20] → [30] → NULL                    │   │
│  │                                                                  │   │
│  │  INSERT 5 at head:                                              │   │
│  │                                                                  │   │
│  │  SESUDAH:  head → [5] → [10] → [20] → [30] → NULL              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  void insertHead(Node **head, int data) {                              │
│      Node *newNode = createNode(data);                                 │
│      newNode->next = *head;     // point ke head lama                  │
│      *head = newNode;           // update head                         │
│  }                                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  2. INSERT AT TAIL (O(n))                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SEBELUM:  head → [10] → [20] → [30] → NULL                    │   │
│  │                                                                  │   │
│  │  INSERT 40 at tail:                                             │   │
│  │                                                                  │   │
│  │  SESUDAH:  head → [10] → [20] → [30] → [40] → NULL             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  void insertTail(Node **head, int data) {                              │
│      Node *newNode = createNode(data);                                 │
│                                                                         │
│      if (*head == NULL) {                                              │
│          *head = newNode;                                              │
│          return;                                                        │
│      }                                                                 │
│                                                                         │
│      Node *temp = *head;                                               │
│      while (temp->next != NULL) {   // traversal ke akhir             │
│          temp = temp->next;                                            │
│      }                                                                 │
│      temp->next = newNode;                                             │
│  }                                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  3. INSERT AT POSITION (O(n))                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SEBELUM:  [10] → [20] → [30] → NULL                           │   │
│  │                    ↑                                            │   │
│  │                 pos=1                                           │   │
│  │                                                                  │   │
│  │  INSERT 15 at position 1:                                       │   │
│  │                                                                  │   │
│  │  SESUDAH:  [10] → [15] → [20] → [30] → NULL                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  void insertAt(Node **head, int data, int pos) {                       │
│      if (pos == 0) {                                                   │
│          insertHead(head, data);                                       │
│          return;                                                        │
│      }                                                                 │
│                                                                         │
│      Node *temp = *head;                                               │
│      for (int i = 0; i < pos - 1 && temp != NULL; i++) {              │
│          temp = temp->next;                                            │
│      }                                                                 │
│                                                                         │
│      if (temp == NULL) return;  // posisi invalid                      │
│                                                                         │
│      Node *newNode = createNode(data);                                 │
│      newNode->next = temp->next;                                       │
│      temp->next = newNode;                                             │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Single Linked List - Operasi Delete

```
OPERASI DELETE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DELETE AT HEAD (O(1))                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SEBELUM:  head → [10] → [20] → [30] → NULL                    │   │
│  │                                                                  │   │
│  │  SESUDAH:  head → [20] → [30] → NULL                           │   │
│  │                   (10 di-free)                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  void deleteHead(Node **head) {                                        │
│      if (*head == NULL) return;                                        │
│                                                                         │
│      Node *temp = *head;                                               │
│      *head = (*head)->next;                                            │
│      free(temp);                                                       │
│  }                                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  2. DELETE AT TAIL (O(n))                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SEBELUM:  head → [10] → [20] → [30] → NULL                    │   │
│  │                                                                  │   │
│  │  SESUDAH:  head → [10] → [20] → NULL                           │   │
│  │                          (30 di-free)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  void deleteTail(Node **head) {                                        │
│      if (*head == NULL) return;                                        │
│                                                                         │
│      if ((*head)->next == NULL) {  // hanya 1 node                    │
│          free(*head);                                                  │
│          *head = NULL;                                                 │
│          return;                                                        │
│      }                                                                 │
│                                                                         │
│      Node *temp = *head;                                               │
│      while (temp->next->next != NULL) {  // berhenti di node ke-2     │
│          temp = temp->next;               // dari terakhir             │
│      }                                                                 │
│      free(temp->next);                                                 │
│      temp->next = NULL;                                                │
│  }                                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  3. DELETE BY VALUE (O(n))                                              │
│                                                                         │
│  void deleteValue(Node **head, int value) {                            │
│      if (*head == NULL) return;                                        │
│                                                                         │
│      if ((*head)->data == value) {                                     │
│          deleteHead(head);                                             │
│          return;                                                        │
│      }                                                                 │
│                                                                         │
│      Node *temp = *head;                                               │
│      while (temp->next != NULL && temp->next->data != value) {        │
│          temp = temp->next;                                            │
│      }                                                                 │
│                                                                         │
│      if (temp->next != NULL) {                                         │
│          Node *toDelete = temp->next;                                  │
│          temp->next = temp->next->next;                                │
│          free(toDelete);                                               │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Single Linked List - Operasi Lain

```
OPERASI SEARCH, DISPLAY, COUNT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SEARCH (O(n))                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* search(Node *head, int value) {                          │   │
│  │      Node *temp = head;                                         │   │
│  │      while (temp != NULL) {                                     │   │
│  │          if (temp->data == value) {                             │   │
│  │              return temp;      // ditemukan                     │   │
│  │          }                                                      │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │      return NULL;              // tidak ditemukan               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DISPLAY (O(n))                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void display(Node *head) {                                     │   │
│  │      Node *temp = head;                                         │   │
│  │      while (temp != NULL) {                                     │   │
│  │          printf("%d -> ", temp->data);                          │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │      printf("NULL\n");                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Output: 10 -> 20 -> 30 -> NULL                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. COUNT (O(n))                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int count(Node *head) {                                        │   │
│  │      int count = 0;                                             │   │
│  │      Node *temp = head;                                         │   │
│  │      while (temp != NULL) {                                     │   │
│  │          count++;                                               │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │      return count;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. REVERSE (O(n))                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void reverse(Node **head) {                                    │   │
│  │      Node *prev = NULL;                                         │   │
│  │      Node *current = *head;                                     │   │
│  │      Node *next = NULL;                                         │   │
│  │                                                                  │   │
│  │      while (current != NULL) {                                  │   │
│  │          next = current->next;      // simpan next             │   │
│  │          current->next = prev;      // balik arah              │   │
│  │          prev = current;            // maju prev               │   │
│  │          current = next;            // maju current            │   │
│  │      }                                                          │   │
│  │      *head = prev;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  SEBELUM: [10] → [20] → [30] → NULL                            │   │
│  │  SESUDAH: [30] → [20] → [10] → NULL                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Double Linked List

```
DOUBLE LINKED LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR NODE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct DNode {                                         │   │
│  │      int data;                                                  │   │
│  │      struct DNode *prev;     // pointer ke node sebelumnya     │   │
│  │      struct DNode *next;     // pointer ke node berikutnya     │   │
│  │  } DNode;                                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  head                                              tail         │   │
│  │   │                                                 │           │   │
│  │   ▼                                                 ▼           │   │
│  │  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐           │   │
│  │  │NULL│10│ ●──┼──→│ ●──│20│ ●──┼──→│ ●──│30│NULL│           │   │
│  │  └────┴──┴────┘   └────┴──┴────┘   └────┴──┴────┘           │   │
│  │              ←───●│           ←───●│                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEUNTUNGAN:                                                            │
│  • Traversal 2 arah (maju & mundur)                                   │
│  • Delete node tanpa perlu pointer ke node sebelumnya                 │
│  • Insert sebelum node tertentu lebih mudah                           │
│                                                                         │
│  KEKURANGAN:                                                            │
│  • Memori lebih besar (2 pointer per node)                            │
│  • Operasi lebih kompleks                                              │
│                                                                         │
│  INSERT AT HEAD:                                                        │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  void insertHeadDouble(DNode **head, int data) {                       │
│      DNode *newNode = (DNode*) malloc(sizeof(DNode));                  │
│      newNode->data = data;                                             │
│      newNode->prev = NULL;                                             │
│      newNode->next = *head;                                            │
│                                                                         │
│      if (*head != NULL) {                                              │
│          (*head)->prev = newNode;                                      │
│      }                                                                 │
│      *head = newNode;                                                  │
│  }                                                                     │
│                                                                         │
│  DELETE NODE (dengan pointer ke node):                                  │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  void deleteNode(DNode **head, DNode *del) {                           │
│      if (*head == NULL || del == NULL) return;                         │
│                                                                         │
│      if (*head == del) {                                               │
│          *head = del->next;                                            │
│      }                                                                 │
│                                                                         │
│      if (del->next != NULL) {                                          │
│          del->next->prev = del->prev;                                  │
│      }                                                                 │
│                                                                         │
│      if (del->prev != NULL) {                                          │
│          del->prev->next = del->next;                                  │
│      }                                                                 │
│                                                                         │
│      free(del);                                                        │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Circular Linked List

```
CIRCULAR LINKED LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SINGLE CIRCULAR:                                                       │
│  Node terakhir menunjuk KEMBALI ke head                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     ┌──────────────────────────────────────────┐                │   │
│  │     │                                          │                │   │
│  │     │   ┌────┬────┐   ┌────┬────┐   ┌────┬────┐                │   │
│  │     └──→│ 10 │  ●─┼──→│ 20 │  ●─┼──→│ 30 │  ●─┼──┘             │   │
│  │         └────┴────┘   └────┴────┘   └────┴────┘                │   │
│  │          ↑                                                      │   │
│  │         head                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DOUBLE CIRCULAR:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐     │   │
│  │  │                                                        │     │   │
│  │  │   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐ │     │   │
│  │  └──→│ ●──│10│ ●──┼──→│ ●──│20│ ●──┼──→│ ●──│30│ ●──┼─┘     │   │
│  │      └────┴──┴────┘ ← └────┴──┴────┘ ← └────┴──┴────┘       │   │
│  │      │                                                │       │   │
│  │      └────────────────────────────────────────────────┘       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN:                                                              │
│  • Round-robin scheduling                                              │
│  • Musik playlist (loop)                                               │
│  • Multiplayer game turns                                              │
│  • Buffer circular                                                      │
│                                                                         │
│  INSERT AT TAIL (Circular):                                             │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  void insertTailCircular(Node **head, int data) {                      │
│      Node *newNode = createNode(data);                                 │
│                                                                         │
│      if (*head == NULL) {                                              │
│          newNode->next = newNode;   // point ke diri sendiri          │
│          *head = newNode;                                              │
│          return;                                                        │
│      }                                                                 │
│                                                                         │
│      Node *temp = *head;                                               │
│      while (temp->next != *head) {    // sampai kembali ke head       │
│          temp = temp->next;                                            │
│      }                                                                 │
│      temp->next = newNode;                                             │
│      newNode->next = *head;                                            │
│  }                                                                     │
│                                                                         │
│  TRAVERSAL (Circular):                                                  │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  void displayCircular(Node *head) {                                    │
│      if (head == NULL) return;                                         │
│                                                                         │
│      Node *temp = head;                                                │
│      do {                                                              │
│          printf("%d -> ", temp->data);                                 │
│          temp = temp->next;                                            │
│      } while (temp != head);    // sampai kembali ke head             │
│      printf("(back to head)\n");                                       │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Kompleksitas Operasi

```
KOMPLEKSITAS WAKTU

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────┬──────────┬──────────┬──────────┐                  │
│  │    OPERASI      │  SINGLE  │  DOUBLE  │ CIRCULAR │                  │
│  ├─────────────────┼──────────┼──────────┼──────────┤                  │
│  │ Insert Head     │   O(1)   │   O(1)   │   O(1)   │                  │
│  │ Insert Tail     │   O(n)   │   O(1)*  │   O(n)   │                  │
│  │ Insert Middle   │   O(n)   │   O(n)   │   O(n)   │                  │
│  │ Delete Head     │   O(1)   │   O(1)   │   O(1)   │                  │
│  │ Delete Tail     │   O(n)   │   O(1)*  │   O(n)   │                  │
│  │ Delete Middle   │   O(n)   │   O(1)** │   O(n)   │                  │
│  │ Search          │   O(n)   │   O(n)   │   O(n)   │                  │
│  │ Access by Index │   O(n)   │   O(n)   │   O(n)   │                  │
│  └─────────────────┴──────────┴──────────┴──────────┘                  │
│                                                                         │
│  * jika ada pointer tail                                               │
│  ** jika sudah punya pointer ke node yang akan dihapus                │
│                                                                         │
│  KOMPLEKSITAS RUANG:                                                    │
│  ┌─────────────────┬───────────────────────────────────┐               │
│  │    STRUKTUR     │           SPACE                   │               │
│  ├─────────────────┼───────────────────────────────────┤               │
│  │ Single LL       │ O(n) - 1 pointer per node        │               │
│  │ Double LL       │ O(n) - 2 pointer per node        │               │
│  │ Circular LL     │ O(n) - same as single/double     │               │
│  └─────────────────┴───────────────────────────────────┘               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SINGLE LINKED LIST                                                  │
│     • Satu pointer (next)                                              │
│     • Traversal satu arah                                              │
│     • Hemat memori                                                      │
│                                                                         │
│  2. DOUBLE LINKED LIST                                                  │
│     • Dua pointer (prev, next)                                         │
│     • Traversal dua arah                                               │
│     • Delete lebih mudah                                                │
│                                                                         │
│  3. CIRCULAR LINKED LIST                                                │
│     • Tail menunjuk ke Head                                            │
│     • Tidak ada NULL di akhir                                          │
│     • Cocok untuk round-robin                                          │
│                                                                         │
│  4. OPERASI DASAR                                                       │
│     • Insert: head O(1), tail O(n), middle O(n)                        │
│     • Delete: head O(1), tail O(n), middle O(n)                        │
│     • Search: O(n)                                                      │
│                                                                         │
│  5. KAPAN GUNAKAN LINKED LIST                                           │
│     ✓ Ukuran dinamis (tidak diketahui sebelumnya)                     │
│     ✓ Sering insert/delete di awal/tengah                             │
│     ✓ Tidak perlu akses random by index                               │
│     ✗ Jangan jika butuh akses cepat by index                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Implementasikan fungsi untuk menghitung jumlah node dalam
   single linked list secara REKURSIF.

2. Tulis fungsi untuk mencari node tengah dari linked list
   dalam satu kali traversal (petunjuk: gunakan 2 pointer).

3. Implementasikan fungsi untuk mendeteksi apakah linked list
   memiliki CYCLE (loop).

4. Buatlah fungsi untuk merge dua sorted linked list menjadi
   satu sorted linked list.

5. Implementasikan double linked list dengan operasi:
   - insertHead, insertTail
   - deleteHead, deleteTail
   - displayForward, displayBackward

6. Buatlah circular linked list untuk simulasi:
   - Josephus Problem: n orang berdiri melingkar, setiap
     orang ke-k dieliminasi. Siapa yang tersisa terakhir?

7. Tulis fungsi untuk menghapus duplikat dari sorted linked list.
```

---

## 11. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Stack (Tumpukan)**
- Konsep LIFO (Last In First Out)
- Implementasi dengan array dan linked list
- Operasi: push, pop, peek
- Aplikasi: expression evaluation, undo, recursion
