# Binary Search Tree (BST)
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** BST, binary search tree, insert, delete, search, successor, predecessor

---

## 1. Pendahuluan

```
BINARY SEARCH TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Binary Search Tree adalah Binary Tree dengan PROPERTI KHUSUS:         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk SETIAP node:                                             │   │
│  │  • Semua node di LEFT subtree < node                           │   │
│  │  • Semua node di RIGHT subtree > node                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH BST:                                                            │
│                                                                         │
│              [50]                                                       │
│             /    \                                                      │
│          [30]    [70]         Cek node 50:                             │
│          /  \    /  \         Left: 30,20,40 < 50 ✓                    │
│       [20] [40][60] [80]      Right: 70,60,80 > 50 ✓                   │
│                                                                         │
│  BUKAN BST:                                                             │
│                                                                         │
│              [50]                                                       │
│             /    \                                                      │
│          [30]    [70]         60 ada di kiri 50,                       │
│          /  \      \          tapi 60 > 50  ✗                          │
│       [20] [60]    [80]                                                │
│                                                                         │
│  KEUNTUNGAN BST:                                                        │
│  • Search, Insert, Delete: O(log n) average                           │
│  • Inorder traversal → urutan SORTED                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Struktur Data BST

```
STRUKTUR NODE BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int data;                                                  │   │
│  │      struct Node *left;                                         │   │
│  │      struct Node *right;                                        │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  │  // Root pointer                                                │   │
│  │  Node *root = NULL;                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMBUAT NODE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* createNode(int data) {                                   │   │
│  │      Node *newNode = (Node*) malloc(sizeof(Node));             │   │
│  │      newNode->data = data;                                      │   │
│  │      newNode->left = NULL;                                      │   │
│  │      newNode->right = NULL;                                     │   │
│  │      return newNode;                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Strukturnya SAMA dengan Binary Tree biasa,                            │
│  yang berbeda adalah ATURAN penempatan data                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Operasi Search

```
SEARCH DI BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA:                                                             │
│  1. Mulai dari root                                                    │
│  2. Jika key == current.data → DITEMUKAN                              │
│  3. Jika key < current.data → ke LEFT subtree                         │
│  4. Jika key > current.data → ke RIGHT subtree                        │
│  5. Jika current == NULL → TIDAK DITEMUKAN                            │
│                                                                         │
│  CONTOH: Search 40                                                      │
│                                                                         │
│              [50]                                                       │
│             /    \          40 < 50 → ke kiri                          │
│          [30]    [70]       40 > 30 → ke kanan                         │
│          /  \    /  \       40 == 40 → DITEMUKAN!                      │
│       [20] [40][60] [80]                                               │
│             ↑                                                           │
│           found                                                        │
│                                                                         │
│  IMPLEMENTASI REKURSIF:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* search(Node *root, int key) {                            │   │
│  │      if (root == NULL || root->data == key)                     │   │
│  │          return root;                                           │   │
│  │                                                                  │   │
│  │      if (key < root->data)                                      │   │
│  │          return search(root->left, key);                        │   │
│  │      else                                                       │   │
│  │          return search(root->right, key);                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI ITERATIF:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* search(Node *root, int key) {                            │   │
│  │      Node *current = root;                                      │   │
│  │      while (current != NULL && current->data != key) {          │   │
│  │          if (key < current->data)                               │   │
│  │              current = current->left;                           │   │
│  │          else                                                   │   │
│  │              current = current->right;                          │   │
│  │      }                                                          │   │
│  │      return current;                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(h) dimana h = height tree                             │
│  Best: O(log n) untuk balanced tree                                    │
│  Worst: O(n) untuk skewed tree                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Operasi Insert

```
INSERT DI BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA:                                                             │
│  1. Mulai dari root                                                    │
│  2. Jika tree kosong → buat node baru sebagai root                    │
│  3. Jika key < current → ke left subtree                              │
│  4. Jika key > current → ke right subtree                             │
│  5. Ketika sampai di NULL → insert disini                             │
│                                                                         │
│  CONTOH: Insert 25                                                      │
│                                                                         │
│              [50]              25 < 50 → kiri                          │
│             /    \             25 < 30 → kiri                          │
│          [30]    [70]          25 > 20 → kanan                         │
│          /  \    /  \          NULL → INSERT!                          │
│       [20] [40][60] [80]                                               │
│          \                                                              │
│          [25] ← NEW                                                    │
│                                                                         │
│  IMPLEMENTASI REKURSIF:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* insert(Node *root, int data) {                           │   │
│  │      if (root == NULL) {                                        │   │
│  │          return createNode(data);                               │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      if (data < root->data) {                                   │   │
│  │          root->left = insert(root->left, data);                │   │
│  │      } else if (data > root->data) {                            │   │
│  │          root->right = insert(root->right, data);              │   │
│  │      }                                                          │   │
│  │      // jika sama, tidak insert (no duplicates)                │   │
│  │                                                                  │   │
│  │      return root;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Penggunaan:                                                 │   │
│  │  root = insert(root, 25);                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMBANGUN BST DARI ARRAY:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int arr[] = {50, 30, 70, 20, 40, 60, 80};                     │   │
│  │  Node *root = NULL;                                             │   │
│  │                                                                  │   │
│  │  for (int i = 0; i < 7; i++) {                                  │   │
│  │      root = insert(root, arr[i]);                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Minimum dan Maximum

```
MINIMUM DAN MAXIMUM DI BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MINIMUM = node paling KIRI                                             │
│  MAXIMUM = node paling KANAN                                            │
│                                                                         │
│              [50]                                                       │
│             /    \                                                      │
│          [30]    [70]                                                   │
│          /  \    /  \                                                   │
│       [20] [40][60] [80]                                               │
│        ↑              ↑                                                 │
│       MIN            MAX                                                │
│                                                                         │
│  FIND MINIMUM:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* findMin(Node *root) {                                    │   │
│  │      if (root == NULL) return NULL;                             │   │
│  │                                                                  │   │
│  │      while (root->left != NULL) {                               │   │
│  │          root = root->left;                                     │   │
│  │      }                                                          │   │
│  │      return root;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FIND MAXIMUM:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* findMax(Node *root) {                                    │   │
│  │      if (root == NULL) return NULL;                             │   │
│  │                                                                  │   │
│  │      while (root->right != NULL) {                              │   │
│  │          root = root->right;                                    │   │
│  │      }                                                          │   │
│  │      return root;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(h)                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Successor dan Predecessor

```
SUCCESSOR DAN PREDECESSOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INORDER SUCCESSOR = node dengan nilai TERKECIL yang LEBIH BESAR      │
│  INORDER PREDECESSOR = node dengan nilai TERBESAR yang LEBIH KECIL    │
│                                                                         │
│  Inorder: 20, 30, 40, 50, 60, 70, 80                                   │
│                                                                         │
│              [50]         Successor dari 40 = 50                       │
│             /    \        Predecessor dari 50 = 40                     │
│          [30]    [70]                                                   │
│          /  \    /  \                                                   │
│       [20] [40][60] [80]                                               │
│                                                                         │
│  MENEMUKAN INORDER SUCCESSOR:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KASUS 1: Node punya right subtree                              │   │
│  │           → Successor = minimum di right subtree               │   │
│  │                                                                  │   │
│  │  KASUS 2: Node tidak punya right subtree                        │   │
│  │           → Naik ke ancestor sampai menemukan node              │   │
│  │             yang merupakan left child dari parentnya           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI (dengan parent pointer):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* inorderSuccessor(Node *node) {                           │   │
│  │      // Kasus 1: ada right subtree                              │   │
│  │      if (node->right != NULL) {                                 │   │
│  │          return findMin(node->right);                           │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Kasus 2: naik ke ancestor                               │   │
│  │      Node *parent = node->parent;                               │   │
│  │      while (parent != NULL && node == parent->right) {          │   │
│  │          node = parent;                                         │   │
│  │          parent = parent->parent;                               │   │
│  │      }                                                          │   │
│  │      return parent;                                             │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  Successor dari 40:                                                     │
│  - 40 tidak punya right subtree                                        │
│  - Naik: 40 adalah right child dari 30 → lanjut                       │
│  - Naik: 30 adalah left child dari 50 → STOP                          │
│  - Successor = 50 ✓                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Operasi Delete

```
DELETE DI BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  3 KASUS DELETE:                                                        │
│                                                                         │
│  KASUS 1: Node adalah LEAF (tidak punya child)                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Delete 20:                                                     │   │
│  │       [30]            [30]                                      │   │
│  │       /  \     →     /  \                                       │   │
│  │    [20] [40]       NULL [40]                                    │   │
│  │                                                                  │   │
│  │  Solusi: Langsung hapus node                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KASUS 2: Node punya 1 child                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Delete 30:                                                     │   │
│  │       [50]            [50]                                      │   │
│  │       /  \     →     /  \                                       │   │
│  │    [30] [70]       [20] [70]                                    │   │
│  │    /                                                            │   │
│  │  [20]                                                           │   │
│  │                                                                  │   │
│  │  Solusi: Ganti node dengan child-nya                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KASUS 3: Node punya 2 children                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Delete 50:                                                     │   │
│  │       [50]            [60]    ← inorder successor              │   │
│  │       /  \     →     /  \                                       │   │
│  │    [30] [70]       [30] [70]                                    │   │
│  │         /               /                                       │   │
│  │       [60]            NULL                                      │   │
│  │                                                                  │   │
│  │  Solusi:                                                        │   │
│  │  1. Cari inorder successor (atau predecessor)                  │   │
│  │  2. Copy data successor ke node                                │   │
│  │  3. Delete successor (pasti kasus 1 atau 2)                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Implementasi Delete

```
IMPLEMENTASI DELETE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Node* deleteNode(Node *root, int key) {                               │
│      // Base case                                                       │
│      if (root == NULL) return root;                                    │
│                                                                         │
│      // Cari node yang akan dihapus                                    │
│      if (key < root->data) {                                           │
│          root->left = deleteNode(root->left, key);                    │
│      }                                                                 │
│      else if (key > root->data) {                                      │
│          root->right = deleteNode(root->right, key);                  │
│      }                                                                 │
│      else {                                                            │
│          // Node ditemukan                                             │
│                                                                         │
│          // KASUS 1 & 2: 0 atau 1 child                                │
│          if (root->left == NULL) {                                     │
│              Node *temp = root->right;                                 │
│              free(root);                                               │
│              return temp;                                              │
│          }                                                             │
│          else if (root->right == NULL) {                               │
│              Node *temp = root->left;                                  │
│              free(root);                                               │
│              return temp;                                              │
│          }                                                             │
│                                                                         │
│          // KASUS 3: 2 children                                        │
│          // Cari inorder successor (min di right subtree)             │
│          Node *successor = findMin(root->right);                      │
│                                                                         │
│          // Copy data successor ke node ini                           │
│          root->data = successor->data;                                 │
│                                                                         │
│          // Delete successor                                           │
│          root->right = deleteNode(root->right, successor->data);      │
│      }                                                                 │
│                                                                         │
│      return root;                                                      │
│  }                                                                     │
│                                                                         │
│  // Penggunaan:                                                        │
│  root = deleteNode(root, 50);                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Inorder = Sorted

```
INORDER TRAVERSAL = SORTED ORDER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROPERTI PENTING:                                                      │
│  Inorder traversal BST menghasilkan urutan SORTED                      │
│                                                                         │
│              [50]                                                       │
│             /    \                                                      │
│          [30]    [70]                                                   │
│          /  \    /  \                                                   │
│       [20] [40][60] [80]                                               │
│                                                                         │
│  Inorder: 20 → 30 → 40 → 50 → 60 → 70 → 80  ✓ SORTED!                 │
│                                                                         │
│  MENGAPA?                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Inorder: Left → Root → Right                                   │   │
│  │                                                                  │   │
│  │  Karena properti BST:                                           │   │
│  │  • Left < Root → Left dikunjungi dulu, nilai lebih kecil       │   │
│  │  • Root > Left, Root < Right → Root di tengah                  │   │
│  │  • Right > Root → Right dikunjungi terakhir, nilai lebih besar │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI:                                                              │
│  • Sorting data: insert semua ke BST, lalu inorder traversal          │
│  • Mencari elemen ke-k terkecil                                        │
│  • Validasi apakah tree adalah BST                                     │
│                                                                         │
│  VALIDASI BST:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int prev = INT_MIN;                                            │   │
│  │                                                                  │   │
│  │  int isBST(Node *root) {                                        │   │
│  │      if (root == NULL) return 1;                                │   │
│  │                                                                  │   │
│  │      if (!isBST(root->left)) return 0;                          │   │
│  │                                                                  │   │
│  │      if (root->data <= prev) return 0;                          │   │
│  │      prev = root->data;                                         │   │
│  │                                                                  │   │
│  │      return isBST(root->right);                                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Kompleksitas & Permasalahan BST

```
KOMPLEKSITAS OPERASI BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────┬───────────────┬───────────────┐                   │
│  │    OPERASI      │  AVERAGE      │    WORST      │                   │
│  ├─────────────────┼───────────────┼───────────────┤                   │
│  │ Search          │   O(log n)    │     O(n)      │                   │
│  │ Insert          │   O(log n)    │     O(n)      │                   │
│  │ Delete          │   O(log n)    │     O(n)      │                   │
│  │ Min/Max         │   O(log n)    │     O(n)      │                   │
│  │ Successor       │   O(log n)    │     O(n)      │                   │
│  └─────────────────┴───────────────┴───────────────┘                   │
│                                                                         │
│  MASALAH: SKEWED TREE                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Insert: 10, 20, 30, 40, 50 (sorted order)                      │   │
│  │                                                                  │   │
│  │      [10]                                                       │   │
│  │        \         Height = n - 1 = 4                             │   │
│  │        [20]      Operasi = O(n)                                 │   │
│  │          \       Seperti LINKED LIST!                           │   │
│  │          [30]                                                   │   │
│  │            \                                                    │   │
│  │            [40]                                                 │   │
│  │              \                                                  │   │
│  │              [50]                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI: BALANCED BST                                                   │
│  • AVL Tree (next chapter)                                             │
│  • Red-Black Tree                                                       │
│  • Splay Tree                                                           │
│                                                                         │
│  Balanced tree menjamin height = O(log n)                              │
│  sehingga semua operasi tetap O(log n)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BST PROPERTY                                                        │
│     • Left subtree < Root < Right subtree                             │
│     • Berlaku untuk SEMUA node                                         │
│                                                                         │
│  2. OPERASI                                                             │
│     ┌─────────────────────────────────────────────────────────┐       │
│     │ Search  : Bandingkan & ke kiri/kanan                    │       │
│     │ Insert  : Cari posisi NULL yang tepat                   │       │
│     │ Delete  : 3 kasus (leaf, 1 child, 2 children)          │       │
│     │ Min/Max : Node paling kiri/kanan                       │       │
│     └─────────────────────────────────────────────────────────┘       │
│                                                                         │
│  3. DELETE 2 CHILDREN                                                   │
│     • Cari inorder successor (min di right subtree)                   │
│     • Copy data successor ke node                                      │
│     • Delete successor                                                  │
│                                                                         │
│  4. INORDER = SORTED                                                    │
│     • Berguna untuk sorting, validasi BST                             │
│                                                                         │
│  5. KOMPLEKSITAS                                                        │
│     • Average: O(log n) untuk balanced tree                           │
│     • Worst: O(n) untuk skewed tree                                    │
│                                                                         │
│  6. MASALAH & SOLUSI                                                    │
│     • Skewed tree → Balanced BST (AVL, Red-Black)                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Buat BST dengan insert: 50, 30, 70, 20, 40, 60, 80, 25, 35
   Gambarkan hasilnya.

2. Dari BST di atas, lakukan inorder traversal.
   Verifikasi bahwa hasilnya sorted.

3. Pada BST di atas:
   a. Search 35 - tuliskan path pencarian
   b. Search 45 - apakah ditemukan?

4. Delete node 30 dari BST.
   Node 30 punya 2 children, jelaskan langkah-langkahnya.

5. Implementasikan fungsi untuk mencari elemen ke-k terkecil
   di BST (kthSmallest).

6. Tulis fungsi untuk menghitung jumlah node yang nilainya
   berada dalam range [low, high].

7. Implementasikan fungsi untuk mengecek apakah binary tree
   yang diberikan adalah valid BST.

8. Buat BST dari array sorted [1,2,3,4,5,6,7].
   Bagaimana cara membuatnya balanced?
```

---

## 13. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 14. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**AVL Tree dan Balancing**
- Properti AVL Tree
- Balance Factor
- Rotasi: Single dan Double
- Insert dan Delete dengan balancing
