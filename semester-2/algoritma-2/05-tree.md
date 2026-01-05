# Tree dan Binary Tree
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** tree, binary tree, traversal, inorder, preorder, postorder, level order

---

## 1. Pendahuluan

```
TREE - STRUKTUR DATA HIERARKIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Tree adalah struktur data NON-LINEAR yang terdiri dari NODE          │
│  yang terhubung secara HIERARKIS                                       │
│                                                                         │
│  ANALOGI DUNIA NYATA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Silsilah Keluarga       Struktur Folder       Org Chart        │   │
│  │                                                                  │   │
│  │       Kakek                   /root              CEO            │   │
│  │      /     \                 /     \            /   \           │   │
│  │   Ayah    Paman           docs    src        CTO   CFO         │   │
│  │   /  \      |             / \       |         |      |          │   │
│  │ Saya Adik  Sepupu     a.txt b.txt main.c    Dev   Finance      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBEDAAN DENGAN LINEAR:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  LINEAR (Array, Linked List):                                   │   │
│  │  [A] → [B] → [C] → [D] → [E]    (satu jalur)                   │   │
│  │                                                                  │   │
│  │  NON-LINEAR (Tree):                                             │   │
│  │       [A]                       (bercabang)                     │   │
│  │      /   \                                                      │   │
│  │    [B]   [C]                                                    │   │
│  │    / \     \                                                    │   │
│  │  [D] [E]   [F]                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Terminologi Tree

```
TERMINOLOGI TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH TREE:                                                           │
│                                                                         │
│              [A] ←─────────── ROOT (akar)                              │
│             / | \                                                       │
│           [B][C][D] ←────── INTERNAL NODE (memiliki child)             │
│          / \    |                                                       │
│        [E][F]  [G] ←─────── LEAF (daun, tidak punya child)             │
│        /                                                                │
│       [H]                                                               │
│                                                                         │
│  ISTILAH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ROOT     : Node paling atas (A)                                │   │
│  │  PARENT   : Node yang memiliki child (A parent dari B,C,D)      │   │
│  │  CHILD    : Node yang memiliki parent (B,C,D child dari A)      │   │
│  │  SIBLING  : Node dengan parent sama (B,C,D adalah siblings)     │   │
│  │  LEAF     : Node tanpa child (F,G,H)                            │   │
│  │  INTERNAL : Node yang bukan leaf (A,B,C,D,E)                     │   │
│  │  ANCESTOR : Parent, grandparent, dst (A,B,E ancestor dari H)    │   │
│  │  DESCENDANT: Child, grandchild, dst (B,E,H descendant A)        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROPERTI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  EDGE   : Garis penghubung antar node                           │   │
│  │  PATH   : Jalur dari satu node ke node lain                    │   │
│  │  DEPTH  : Jarak dari root (root depth = 0)                     │   │
│  │           A=0, B=1, E=2, H=3                                    │   │
│  │  HEIGHT : Jarak terjauh ke leaf (leaf height = 0)              │   │
│  │           H=0, E=1, B=2, A=3                                    │   │
│  │  LEVEL  : = Depth (kadang dimulai dari 1)                      │   │
│  │  DEGREE : Jumlah child suatu node                               │   │
│  │           A degree=3, B degree=2, F degree=0                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Binary Tree

```
BINARY TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Binary Tree adalah tree dimana setiap node memiliki                   │
│  PALING BANYAK 2 child (left child dan right child)                    │
│                                                                         │
│  STRUKTUR NODE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int data;                                                  │   │
│  │      struct Node *left;     // pointer ke child kiri           │   │
│  │      struct Node *right;    // pointer ke child kanan          │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌────────────┐                               │   │
│  │                    │   data     │                               │   │
│  │                    │    10      │                               │   │
│  │                    │ left right │                               │   │
│  │                    └──┬────┬───┘                               │   │
│  │                       │    │                                    │   │
│  │              ┌────────┘    └────────┐                          │   │
│  │              ▼                      ▼                          │   │
│  │         ┌────────┐            ┌────────┐                       │   │
│  │         │   5    │            │   15   │                       │   │
│  │         └────────┘            └────────┘                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMBUAT NODE:                                                          │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  Node* createNode(int data) {                                          │
│      Node *newNode = (Node*) malloc(sizeof(Node));                    │
│      newNode->data = data;                                             │
│      newNode->left = NULL;                                             │
│      newNode->right = NULL;                                            │
│      return newNode;                                                    │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Jenis-Jenis Binary Tree

```
JENIS-JENIS BINARY TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FULL BINARY TREE                                                    │
│     Setiap node memiliki 0 atau 2 child                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │           [1]          ✓ Full                                   │   │
│  │          /   \                                                   │   │
│  │        [2]   [3]       Setiap node: 0 atau 2 child             │   │
│  │        / \                                                       │   │
│  │      [4] [5]                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. COMPLETE BINARY TREE                                                │
│     Semua level terisi penuh kecuali level terakhir                    │
│     Level terakhir terisi dari KIRI                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │           [1]          ✓ Complete                               │   │
│  │          /   \                                                   │   │
│  │        [2]   [3]       Level terakhir: dari kiri               │   │
│  │        / \   /                                                   │   │
│  │      [4][5][6]                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PERFECT BINARY TREE                                                 │
│     Semua internal node memiliki 2 child                               │
│     Semua leaf berada di level yang sama                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │           [1]          ✓ Perfect                                │   │
│  │          /   \                                                   │   │
│  │        [2]   [3]       Leaf semua di level sama                │   │
│  │        / \   / \       Jumlah node = 2^h+1 - 1                 │   │
│  │      [4][5][6][7]                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. SKEWED (DEGENERATE) TREE                                            │
│     Setiap node hanya punya 1 child (seperti linked list)             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │      [1]                [1]              Left Skewed /          │   │
│  │        \               /                  Right Skewed          │   │
│  │        [2]           [2]                                        │   │
│  │          \           /                                          │   │
│  │          [3]       [3]                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. BALANCED TREE                                                       │
│     Perbedaan height subtree kiri dan kanan ≤ 1 untuk setiap node    │
│     → AVL Tree, Red-Black Tree                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Properti Binary Tree

```
PROPERTI BINARY TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS PENTING:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Node maksimum di level i = 2^i                             │   │
│  │     Level 0: 2^0 = 1 node (root)                               │   │
│  │     Level 1: 2^1 = 2 nodes                                     │   │
│  │     Level 2: 2^2 = 4 nodes                                     │   │
│  │     Level 3: 2^3 = 8 nodes                                     │   │
│  │                                                                  │   │
│  │  2. Node maksimum di tree height h = 2^(h+1) - 1               │   │
│  │     Perfect tree h=2: 2^3 - 1 = 7 nodes                        │   │
│  │                                                                  │   │
│  │  3. Height minimum untuk n node = ⌊log₂ n⌋                     │   │
│  │     n=7 nodes: min height = 2                                  │   │
│  │                                                                  │   │
│  │  4. Height maksimum untuk n node = n - 1 (skewed)              │   │
│  │                                                                  │   │
│  │  5. Jumlah leaf di full binary tree = internal nodes + 1      │   │
│  │     L = I + 1                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│           [1]          Level 0: 1 node                                 │
│          /   \         Level 1: 2 nodes                                │
│        [2]   [3]       Level 2: 4 nodes                                │
│        / \   / \                                                        │
│      [4][5][6][7]      Total = 7 = 2^3 - 1                             │
│                        Height = 2                                       │
│                        Internal = 3, Leaf = 4                          │
│                        L = I + 1 ✓                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Tree Traversal - DFS

```
TREE TRAVERSAL - DEPTH FIRST SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH TREE:                                                           │
│                                                                         │
│              [1]                                                        │
│             /   \                                                       │
│           [2]   [3]                                                     │
│          /  \     \                                                     │
│        [4]  [5]   [6]                                                   │
│                                                                         │
│  1. INORDER (Left → Root → Right)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void inorder(Node *root) {                                     │   │
│  │      if (root == NULL) return;                                  │   │
│  │      inorder(root->left);      // kunjungi kiri                │   │
│  │      printf("%d ", root->data); // print root                  │   │
│  │      inorder(root->right);     // kunjungi kanan               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Output: 4 → 2 → 5 → 1 → 3 → 6                                 │   │
│  │  Untuk BST: menghasilkan urutan SORTED                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. PREORDER (Root → Left → Right)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void preorder(Node *root) {                                    │   │
│  │      if (root == NULL) return;                                  │   │
│  │      printf("%d ", root->data); // print root dulu             │   │
│  │      preorder(root->left);                                      │   │
│  │      preorder(root->right);                                     │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Output: 1 → 2 → 4 → 5 → 3 → 6                                 │   │
│  │  Kegunaan: Copy tree, prefix expression                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. POSTORDER (Left → Right → Root)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void postorder(Node *root) {                                   │   │
│  │      if (root == NULL) return;                                  │   │
│  │      postorder(root->left);                                     │   │
│  │      postorder(root->right);                                    │   │
│  │      printf("%d ", root->data); // print root terakhir         │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Output: 4 → 5 → 2 → 6 → 3 → 1                                 │   │
│  │  Kegunaan: Delete tree, postfix expression                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Tree Traversal - BFS

```
LEVEL ORDER TRAVERSAL (BREADTH FIRST SEARCH)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Kunjungi node level per level, dari kiri ke kanan                     │
│                                                                         │
│              [1]         Level 0                                       │
│             /   \                                                       │
│           [2]   [3]      Level 1                                       │
│          /  \     \                                                     │
│        [4]  [5]   [6]    Level 2                                       │
│                                                                         │
│  Output: 1 → 2 → 3 → 4 → 5 → 6                                         │
│                                                                         │
│  IMPLEMENTASI DENGAN QUEUE:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void levelOrder(Node *root) {                                  │   │
│  │      if (root == NULL) return;                                  │   │
│  │                                                                  │   │
│  │      Queue q; initQueue(&q);                                    │   │
│  │      enqueue(&q, root);                                         │   │
│  │                                                                  │   │
│  │      while (!isEmpty(&q)) {                                     │   │
│  │          Node *current = dequeue(&q);                           │   │
│  │          printf("%d ", current->data);                          │   │
│  │                                                                  │   │
│  │          if (current->left != NULL)                             │   │
│  │              enqueue(&q, current->left);                        │   │
│  │          if (current->right != NULL)                            │   │
│  │              enqueue(&q, current->right);                       │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRACE:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Queue:      [1]                         Output: -              │   │
│  │  Dequeue 1:  [2, 3]       (add 2, 3)     Output: 1              │   │
│  │  Dequeue 2:  [3, 4, 5]    (add 4, 5)     Output: 1, 2           │   │
│  │  Dequeue 3:  [4, 5, 6]    (add 6)        Output: 1, 2, 3        │   │
│  │  Dequeue 4:  [5, 6]       (no child)     Output: 1, 2, 3, 4     │   │
│  │  Dequeue 5:  [6]          (no child)     Output: 1, 2, 3, 4, 5  │   │
│  │  Dequeue 6:  []           (no child)     Output: 1,2,3,4,5,6    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Operasi Dasar Binary Tree

```
OPERASI DASAR BINARY TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. HITUNG JUMLAH NODE                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int countNodes(Node *root) {                                   │   │
│  │      if (root == NULL) return 0;                                │   │
│  │      return 1 + countNodes(root->left)                          │   │
│  │               + countNodes(root->right);                        │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. HITUNG HEIGHT                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int height(Node *root) {                                       │   │
│  │      if (root == NULL) return -1;  // atau 0 tergantung definisi│   │
│  │      int leftH = height(root->left);                            │   │
│  │      int rightH = height(root->right);                          │   │
│  │      return 1 + max(leftH, rightH);                             │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. HITUNG JUMLAH LEAF                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int countLeaves(Node *root) {                                  │   │
│  │      if (root == NULL) return 0;                                │   │
│  │      if (root->left == NULL && root->right == NULL)            │   │
│  │          return 1;                                              │   │
│  │      return countLeaves(root->left)                             │   │
│  │           + countLeaves(root->right);                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. SEARCH NODE                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* search(Node *root, int key) {                            │   │
│  │      if (root == NULL) return NULL;                             │   │
│  │      if (root->data == key) return root;                        │   │
│  │                                                                  │   │
│  │      Node *leftResult = search(root->left, key);                │   │
│  │      if (leftResult != NULL) return leftResult;                 │   │
│  │                                                                  │   │
│  │      return search(root->right, key);                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. DELETE TREE (Postorder)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void deleteTree(Node *root) {                                  │   │
│  │      if (root == NULL) return;                                  │   │
│  │      deleteTree(root->left);     // hapus kiri dulu            │   │
│  │      deleteTree(root->right);    // hapus kanan                │   │
│  │      free(root);                 // baru hapus root            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Aplikasi Tree

```
APLIKASI TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FILE SYSTEM                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       /root                                                     │   │
│  │      /   |   \                                                  │   │
│  │   home  etc  var                                                │   │
│  │    |          |                                                 │   │
│  │  user       log                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. EXPRESSION TREE                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Expression: (3 + 4) * 5                                        │   │
│  │                                                                  │   │
│  │           [*]                                                   │   │
│  │          /   \                                                  │   │
│  │        [+]   [5]                                                │   │
│  │       /   \                                                     │   │
│  │     [3]   [4]                                                   │   │
│  │                                                                  │   │
│  │  Inorder:   3 + 4 * 5  → (perlu parentheses)                   │   │
│  │  Preorder:  * + 3 4 5  → prefix notation                       │   │
│  │  Postorder: 3 4 + 5 *  → postfix notation                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. HTML/XML DOM                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        <html>                                                   │   │
│  │       /      \                                                  │   │
│  │   <head>    <body>                                              │   │
│  │     |       /    \                                              │   │
│  │  <title>  <div>  <p>                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. LAINNYA:                                                            │
│  • Decision Tree (Machine Learning)                                     │
│  • Huffman Coding (Compression)                                         │
│  • Database Indexing (B-Tree, B+Tree)                                  │
│  • Game Tree (AI)                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TREE                                                                │
│     • Struktur hierarkis non-linear                                    │
│     • Terminologi: root, parent, child, leaf, height, depth           │
│                                                                         │
│  2. BINARY TREE                                                         │
│     • Setiap node max 2 child (left, right)                           │
│     • Jenis: Full, Complete, Perfect, Skewed, Balanced                │
│                                                                         │
│  3. TRAVERSAL                                                           │
│     ┌───────────────┬───────────────────────────────────┐             │
│     │   TRAVERSAL   │        URUTAN                     │             │
│     ├───────────────┼───────────────────────────────────┤             │
│     │   Inorder     │   Left → Root → Right             │             │
│     │   Preorder    │   Root → Left → Right             │             │
│     │   Postorder   │   Left → Right → Root             │             │
│     │   Level Order │   Level by level (BFS)            │             │
│     └───────────────┴───────────────────────────────────┘             │
│                                                                         │
│  4. OPERASI DASAR                                                       │
│     • countNodes, height, countLeaves                                  │
│     • search, deleteTree                                               │
│                                                                         │
│  5. APLIKASI                                                            │
│     • File system, Expression tree, DOM                               │
│     • Decision tree, Huffman coding, Database indexing                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Buat binary tree berikut dan implementasikan semua traversal:
         10
        /  \
       5    15
      / \   / \
     3   7 12  20

2. Hitung height tree di atas.

3. Implementasikan fungsi untuk mengecek apakah dua tree
   adalah IDENTIK (sama struktur dan nilai).

4. Tulis fungsi untuk mencari nilai MAKSIMUM di binary tree.

5. Implementasikan fungsi mirror() yang membalik tree
   (left ↔ right untuk semua node).

6. Hitung sum semua node di binary tree.

7. Print semua path dari root ke setiap leaf.

8. Implementasikan level order traversal yang print
   per baris (level terpisah).
```

---

## 12. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Binary Search Tree (BST)**
- Properti BST
- Operasi: Insert, Search, Delete
- Kompleksitas waktu
- Kelebihan dan kekurangan BST
