# AVL Tree dan Balancing
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** AVL tree, balanced, rotation, balance factor, self-balancing

---

## 1. Pendahuluan

```
AVL TREE - SELF-BALANCING BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH BST:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Insert: 10, 20, 30, 40, 50   (sorted order)                    │   │
│  │                                                                  │   │
│  │      [10]         SKEWED TREE!                                  │   │
│  │        \          Height = n - 1                                │   │
│  │        [20]       Search = O(n)                                 │   │
│  │          \        Seperti Linked List                           │   │
│  │          [30]                                                   │   │
│  │            \                                                    │   │
│  │            [40]                                                 │   │
│  │              \                                                  │   │
│  │              [50]                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI: AVL TREE                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Named after: Adelson-Velsky dan Landis (1962)                 │   │
│  │                                                                  │   │
│  │  PROPERTI:                                                      │   │
│  │  BST dimana untuk SETIAP node:                                 │   │
│  │                                                                  │   │
│  │  |height(left_subtree) - height(right_subtree)| ≤ 1            │   │
│  │                                                                  │   │
│  │  Ini disebut BALANCE FACTOR                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HASIL:                                                                 │
│                                                                         │
│           [30]            BALANCED!                                    │
│          /    \           Height = O(log n)                            │
│       [20]    [40]        Search = O(log n)                            │
│       /         \                                                       │
│    [10]        [50]                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Balance Factor

```
BALANCE FACTOR (BF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Balance Factor (BF) = height(left) - height(right)            │   │
│  │                                                                  │   │
│  │  AVL Tree VALID jika: BF ∈ {-1, 0, 1} untuk SEMUA node        │   │
│  │                                                                  │   │
│  │  BF = -1 : Right subtree lebih tinggi 1                        │   │
│  │  BF =  0 : Kedua subtree sama tinggi                           │   │
│  │  BF =  1 : Left subtree lebih tinggi 1                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│           [30] BF=0                                                    │
│          /    \           height(left) = 2                             │
│   BF=1 [20]   [40] BF=-1  height(right) = 2                            │
│        /        \         BF = 2-2 = 0 ✓                               │
│ BF=0 [10]      [50] BF=0                                               │
│                                                                         │
│  MENGHITUNG HEIGHT:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int height(Node *node) {                                       │   │
│  │      if (node == NULL) return -1;  // atau 0                   │   │
│  │      return node->height;                                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  int getBalanceFactor(Node *node) {                             │   │
│  │      if (node == NULL) return 0;                                │   │
│  │      return height(node->left) - height(node->right);          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR NODE AVL:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int data;                                                  │   │
│  │      struct Node *left;                                         │   │
│  │      struct Node *right;                                        │   │
│  │      int height;        // tambahan untuk AVL                  │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Rotasi - Konsep Dasar

```
ROTASI - KONSEP DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ketika BF > 1 atau BF < -1 → Tree UNBALANCED                          │
│  SOLUSI: Lakukan ROTASI untuk menyeimbangkan                           │
│                                                                         │
│  4 JENIS ROTASI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. LEFT ROTATION (LL case)                                     │   │
│  │  2. RIGHT ROTATION (RR case)                                    │   │
│  │  3. LEFT-RIGHT ROTATION (LR case)                               │   │
│  │  4. RIGHT-LEFT ROTATION (RL case)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DETEKSI KASUS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BF(node) > 1  (Left Heavy)                                     │   │
│  │      - BF(node->left) >= 0 → LL case → Right Rotation          │   │
│  │      - BF(node->left) < 0  → LR case → Left-Right Rotation     │   │
│  │                                                                  │   │
│  │  BF(node) < -1 (Right Heavy)                                    │   │
│  │      - BF(node->right) <= 0 → RR case → Left Rotation          │   │
│  │      - BF(node->right) > 0  → RL case → Right-Left Rotation    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Right Rotation (LL Case)

```
RIGHT ROTATION (untuk LL Case)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN: BF(node) > 1 DAN BF(node->left) >= 0                          │
│  (Tree heavy di kiri, dan anak kiri juga heavy di kiri)               │
│                                                                         │
│  SEBELUM:                       SESUDAH:                               │
│                                                                         │
│        [z] BF=2                      [y] BF=0                          │
│        /                            /   \                              │
│      [y] BF=1        →           [x]   [z]                            │
│      /                            / \   / \                            │
│    [x]                          T1 T2 T3 T4                           │
│    / \                                                                 │
│  T1  T2                                                                │
│                                                                         │
│  LANGKAH:                                                               │
│  1. y menjadi root baru                                                │
│  2. z menjadi right child dari y                                       │
│  3. T3 (right subtree dari y) menjadi left child dari z               │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* rightRotate(Node *z) {                                   │   │
│  │      Node *y = z->left;                                         │   │
│  │      Node *T3 = y->right;                                       │   │
│  │                                                                  │   │
│  │      // Rotasi                                                  │   │
│  │      y->right = z;                                              │   │
│  │      z->left = T3;                                              │   │
│  │                                                                  │   │
│  │      // Update height                                           │   │
│  │      z->height = 1 + max(height(z->left), height(z->right));   │   │
│  │      y->height = 1 + max(height(y->left), height(y->right));   │   │
│  │                                                                  │   │
│  │      return y;   // y adalah root baru                         │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KONKRET:                                                        │
│                                                                         │
│        [30] BF=2                    [20] BF=0                          │
│        /                           /    \                              │
│      [20] BF=1      →           [10]   [30]                           │
│      /                                                                 │
│    [10]                                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Left Rotation (RR Case)

```
LEFT ROTATION (untuk RR Case)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN: BF(node) < -1 DAN BF(node->right) <= 0                        │
│  (Tree heavy di kanan, dan anak kanan juga heavy di kanan)            │
│                                                                         │
│  SEBELUM:                       SESUDAH:                               │
│                                                                         │
│    [z] BF=-2                        [y] BF=0                           │
│       \                            /   \                               │
│       [y] BF=-1      →          [z]   [x]                             │
│          \                      / \   / \                              │
│          [x]                  T1 T2 T3 T4                             │
│          / \                                                           │
│        T3  T4                                                          │
│                                                                         │
│  LANGKAH:                                                               │
│  1. y menjadi root baru                                                │
│  2. z menjadi left child dari y                                        │
│  3. T2 (left subtree dari y) menjadi right child dari z               │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Node* leftRotate(Node *z) {                                    │   │
│  │      Node *y = z->right;                                        │   │
│  │      Node *T2 = y->left;                                        │   │
│  │                                                                  │   │
│  │      // Rotasi                                                  │   │
│  │      y->left = z;                                               │   │
│  │      z->right = T2;                                             │   │
│  │                                                                  │   │
│  │      // Update height                                           │   │
│  │      z->height = 1 + max(height(z->left), height(z->right));   │   │
│  │      y->height = 1 + max(height(y->left), height(y->right));   │   │
│  │                                                                  │   │
│  │      return y;   // y adalah root baru                         │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KONKRET:                                                        │
│                                                                         │
│    [10] BF=-2                       [20] BF=0                          │
│       \                            /    \                              │
│       [20] BF=-1    →           [10]   [30]                           │
│          \                                                             │
│          [30]                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Left-Right Rotation (LR Case)

```
LEFT-RIGHT ROTATION (untuk LR Case)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN: BF(node) > 1 DAN BF(node->left) < 0                           │
│  (Tree heavy di kiri, tapi anak kiri heavy di kanan)                  │
│                                                                         │
│  SOLUSI: Double Rotation                                                │
│  1. Left Rotate pada left child                                        │
│  2. Right Rotate pada node                                             │
│                                                                         │
│  STEP 1: Left Rotate pada [y]                                          │
│                                                                         │
│      [z]                    [z]                                        │
│      /                      /                                          │
│    [y]         →          [x]                                         │
│      \                    /                                            │
│      [x]                [y]                                            │
│                                                                         │
│  STEP 2: Right Rotate pada [z]                                         │
│                                                                         │
│      [z]                    [x]                                        │
│      /                     /   \                                       │
│    [x]         →        [y]   [z]                                     │
│    /                                                                   │
│  [y]                                                                   │
│                                                                         │
│  CONTOH KONKRET:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      [30] BF=2              [30]              [25]              │   │
│  │      /                      /                /    \             │   │
│  │    [20] BF=-1    →       [25]      →      [20]  [30]           │   │
│  │       \                  /                                      │   │
│  │       [25]             [20]                                     │   │
│  │                                                                  │   │
│  │   Left Rotate 20    Right Rotate 30                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Right-Left Rotation (RL Case)

```
RIGHT-LEFT ROTATION (untuk RL Case)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN: BF(node) < -1 DAN BF(node->right) > 0                         │
│  (Tree heavy di kanan, tapi anak kanan heavy di kiri)                 │
│                                                                         │
│  SOLUSI: Double Rotation                                                │
│  1. Right Rotate pada right child                                      │
│  2. Left Rotate pada node                                              │
│                                                                         │
│  STEP 1: Right Rotate pada [y]                                         │
│                                                                         │
│    [z]                    [z]                                          │
│       \                      \                                         │
│       [y]       →           [x]                                       │
│       /                        \                                       │
│     [x]                        [y]                                     │
│                                                                         │
│  STEP 2: Left Rotate pada [z]                                          │
│                                                                         │
│    [z]                        [x]                                      │
│       \                      /   \                                     │
│       [x]       →         [z]   [y]                                   │
│          \                                                             │
│          [y]                                                           │
│                                                                         │
│  CONTOH KONKRET:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    [10] BF=-2          [10]              [15]                   │   │
│  │       \                   \             /    \                  │   │
│  │       [20] BF=1    →     [15]    →   [10]  [20]                │   │
│  │       /                     \                                   │   │
│  │     [15]                   [20]                                 │   │
│  │                                                                  │   │
│  │   Right Rotate 20    Left Rotate 10                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Insert dengan Balancing

```
INSERT DENGAN BALANCING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Node* insert(Node *node, int data) {                                  │
│      // 1. BST Insert biasa                                            │
│      if (node == NULL)                                                 │
│          return createNode(data);                                      │
│                                                                         │
│      if (data < node->data)                                            │
│          node->left = insert(node->left, data);                       │
│      else if (data > node->data)                                       │
│          node->right = insert(node->right, data);                     │
│      else                                                              │
│          return node;   // no duplicates                               │
│                                                                         │
│      // 2. Update height                                               │
│      node->height = 1 + max(height(node->left),                       │
│                             height(node->right));                      │
│                                                                         │
│      // 3. Cek balance factor                                          │
│      int bf = getBalanceFactor(node);                                  │
│                                                                         │
│      // 4. Balancing (4 kasus)                                         │
│                                                                         │
│      // LL Case                                                        │
│      if (bf > 1 && data < node->left->data)                           │
│          return rightRotate(node);                                     │
│                                                                         │
│      // RR Case                                                        │
│      if (bf < -1 && data > node->right->data)                         │
│          return leftRotate(node);                                      │
│                                                                         │
│      // LR Case                                                        │
│      if (bf > 1 && data > node->left->data) {                         │
│          node->left = leftRotate(node->left);                         │
│          return rightRotate(node);                                     │
│      }                                                                 │
│                                                                         │
│      // RL Case                                                        │
│      if (bf < -1 && data < node->right->data) {                       │
│          node->right = rightRotate(node->right);                      │
│          return leftRotate(node);                                      │
│      }                                                                 │
│                                                                         │
│      return node;                                                      │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Delete dengan Balancing

```
DELETE DENGAN BALANCING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Node* deleteNode(Node *root, int data) {                              │
│      // 1. BST Delete biasa                                            │
│      if (root == NULL) return root;                                    │
│                                                                         │
│      if (data < root->data)                                            │
│          root->left = deleteNode(root->left, data);                   │
│      else if (data > root->data)                                       │
│          root->right = deleteNode(root->right, data);                 │
│      else {                                                            │
│          // Node dengan 1 atau 0 child                                 │
│          if (root->left == NULL || root->right == NULL) {             │
│              Node *temp = root->left ? root->left : root->right;      │
│              if (temp == NULL) {                                       │
│                  temp = root;                                          │
│                  root = NULL;                                          │
│              } else {                                                  │
│                  *root = *temp;                                        │
│              }                                                         │
│              free(temp);                                               │
│          } else {                                                      │
│              // Node dengan 2 children                                 │
│              Node *temp = findMin(root->right);                       │
│              root->data = temp->data;                                  │
│              root->right = deleteNode(root->right, temp->data);       │
│          }                                                             │
│      }                                                                 │
│                                                                         │
│      if (root == NULL) return root;                                    │
│                                                                         │
│      // 2. Update height                                               │
│      root->height = 1 + max(height(root->left),                       │
│                             height(root->right));                      │
│                                                                         │
│      // 3. Cek balance factor                                          │
│      int bf = getBalanceFactor(root);                                  │
│                                                                         │
│      // 4. Balancing (4 kasus - sama seperti insert)                   │
│      // LL                                                             │
│      if (bf > 1 && getBalanceFactor(root->left) >= 0)                 │
│          return rightRotate(root);                                     │
│      // LR                                                             │
│      if (bf > 1 && getBalanceFactor(root->left) < 0) {                │
│          root->left = leftRotate(root->left);                         │
│          return rightRotate(root);                                     │
│      }                                                                 │
│      // RR                                                             │
│      if (bf < -1 && getBalanceFactor(root->right) <= 0)               │
│          return leftRotate(root);                                      │
│      // RL                                                             │
│      if (bf < -1 && getBalanceFactor(root->right) > 0) {              │
│          root->right = rightRotate(root->right);                      │
│          return leftRotate(root);                                      │
│      }                                                                 │
│                                                                         │
│      return root;                                                      │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Contoh Step-by-Step

```
CONTOH INSERT: 10, 20, 30, 40, 50

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INSERT 10:                                                             │
│      [10] BF=0     → OK                                                │
│                                                                         │
│  INSERT 20:                                                             │
│      [10] BF=-1                                                        │
│         \          → OK                                                 │
│         [20]                                                           │
│                                                                         │
│  INSERT 30:                                                             │
│      [10] BF=-2 ← UNBALANCED!                                          │
│         \                                                               │
│         [20] BF=-1    RR Case → Left Rotate                            │
│            \                                                            │
│            [30]                                                        │
│                                                                         │
│  SETELAH LEFT ROTATE:                                                   │
│        [20] BF=0                                                        │
│       /    \        → OK                                               │
│     [10]  [30]                                                         │
│                                                                         │
│  INSERT 40:                                                             │
│        [20] BF=-1                                                       │
│       /    \                                                           │
│     [10]  [30] BF=-1  → OK                                             │
│              \                                                          │
│              [40]                                                       │
│                                                                         │
│  INSERT 50:                                                             │
│        [20] BF=-2 ← UNBALANCED!                                        │
│       /    \                                                           │
│     [10]  [30] BF=-2                                                   │
│              \          RR Case → Left Rotate pada 30                  │
│              [40]                                                       │
│                 \                                                       │
│                 [50]                                                    │
│                                                                         │
│  SETELAH LEFT ROTATE PADA 30:                                           │
│        [20] BF=-1                                                       │
│       /    \                                                           │
│     [10]  [40] BF=0    → OK                                            │
│           /   \                                                         │
│         [30] [50]                                                       │
│                                                                         │
│  TREE TETAP BALANCED!                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Kompleksitas AVL Tree

```
KOMPLEKSITAS AVL TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────┬───────────────┬───────────────┐                   │
│  │    OPERASI      │     BST       │   AVL TREE    │                   │
│  ├─────────────────┼───────────────┼───────────────┤                   │
│  │ Search          │ O(n) worst    │  O(log n)     │                   │
│  │ Insert          │ O(n) worst    │  O(log n)     │                   │
│  │ Delete          │ O(n) worst    │  O(log n)     │                   │
│  └─────────────────┴───────────────┴───────────────┘                   │
│                                                                         │
│  MENGAPA O(log n)?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Karena AVL Tree SELALU BALANCED:                               │   │
│  │  Height maksimum ≈ 1.44 * log₂(n)                              │   │
│  │                                                                  │   │
│  │  Untuk n = 1,000,000:                                           │   │
│  │  • BST skewed: 1,000,000 operasi                               │   │
│  │  • AVL Tree: ~29 operasi                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRADEOFF:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PRO:                                                           │   │
│  │  • Search SELALU O(log n)                                      │   │
│  │  • Strictly balanced                                            │   │
│  │                                                                  │   │
│  │  CON:                                                           │   │
│  │  • Insert/Delete lebih kompleks (perlu rotasi)                 │   │
│  │  • Overhead penyimpanan height                                  │   │
│  │  • Rotasi bisa sering terjadi                                  │   │
│  │                                                                  │   │
│  │  ALTERNATIF:                                                    │   │
│  │  • Red-Black Tree: lebih sedikit rotasi, digunakan di STL     │   │
│  │  • B-Tree: untuk disk-based storage                            │   │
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
│  1. AVL TREE                                                            │
│     • Self-balancing BST                                               │
│     • |BF| ≤ 1 untuk semua node                                       │
│     • Height selalu O(log n)                                           │
│                                                                         │
│  2. BALANCE FACTOR                                                      │
│     • BF = height(left) - height(right)                               │
│     • Valid: {-1, 0, 1}                                                │
│                                                                         │
│  3. ROTASI                                                              │
│     ┌────────────┬────────────────────────────────┐                   │
│     │   KASUS    │           ROTASI               │                   │
│     ├────────────┼────────────────────────────────┤                   │
│     │ LL (BF>1, BF_L≥0)  │ Right Rotation         │                   │
│     │ RR (BF<-1, BF_R≤0) │ Left Rotation          │                   │
│     │ LR (BF>1, BF_L<0)  │ Left-Right (double)    │                   │
│     │ RL (BF<-1, BF_R>0) │ Right-Left (double)    │                   │
│     └────────────┴────────────────────────────────┘                   │
│                                                                         │
│  4. KOMPLEKSITAS                                                        │
│     • Search, Insert, Delete: O(log n)                                │
│                                                                         │
│  5. KAPAN GUNAKAN AVL                                                   │
│     • Ketika search >> insert/delete                                   │
│     • Butuh worst-case O(log n) terjamin                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Latihan

```
LATIHAN

1. Insert elemen berikut ke AVL Tree dan gambarkan langkah rotasi:
   50, 25, 75, 10, 30, 60, 80, 5, 15, 27, 55

2. Dari AVL Tree hasil soal 1, delete elemen 75.
   Gambarkan proses rebalancing jika diperlukan.

3. Tentukan jenis rotasi yang diperlukan untuk masing-masing:
   a. Insert 5 ke tree: [10, 8, 15, 6]
   b. Insert 25 ke tree: [10, 5, 30, 20]
   c. Insert 7 ke tree: [10, 5, 15, 8]

4. Implementasikan fungsi untuk print tree dengan format:
   - Tampilkan balance factor setiap node
   - Format: data(BF)

5. Tulis fungsi untuk mengecek apakah tree adalah valid AVL Tree.

6. Bandingkan performa insert 1-10000 (sorted order):
   - BST biasa
   - AVL Tree
   Ukur height akhir dan waktu eksekusi.

7. Implementasikan fungsi countRotations() yang menghitung
   berapa kali rotasi dilakukan saat insert.
```

---

## 14. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 15. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Heap dan Priority Queue**
- Konsep Heap (Min-Heap, Max-Heap)
- Representasi array
- Operasi: Insert, Extract, Heapify
- Heap Sort
- Implementasi Priority Queue
