# Graph dan Representasinya
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** graph, vertex, edge, adjacency matrix, adjacency list, BFS, DFS

---

## 1. Pendahuluan

```
GRAPH - STRUKTUR DATA NON-LINEAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Graph adalah kumpulan VERTEX (node) yang terhubung oleh EDGE (garis) │
│                                                                         │
│  NOTASI: G = (V, E)                                                     │
│  • V = himpunan vertex                                                 │
│  • E = himpunan edge                                                   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       [A]───────[B]         V = {A, B, C, D, E}                 │   │
│  │        │\       /│          E = {(A,B), (A,C), (A,D),           │   │
│  │        │ \     / │               (B,C), (B,E), (D,E)}           │   │
│  │        │  \   /  │                                               │   │
│  │       [C]  [D]  [E]                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBEDAAN DENGAN TREE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TREE:                          GRAPH:                          │   │
│  │  • Hierarkis                    • Tidak hierarkis               │   │
│  │  • Ada root                     • Tidak ada root                │   │
│  │  • n-1 edge untuk n node        • Edge bisa lebih dari n-1     │   │
│  │  • Tidak ada cycle              • Bisa ada cycle               │   │
│  │  • Satu path antar node         • Bisa banyak path             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI GRAPH:                                                        │
│  • Social Network (Facebook, LinkedIn)                                 │
│  • Google Maps (shortest path)                                         │
│  • Internet (network routing)                                          │
│  • Rekomendasi (e-commerce)                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Terminologi Graph

```
TERMINOLOGI GRAPH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VERTEX (NODE):                                                         │
│  Titik/simpul dalam graph                                              │
│                                                                         │
│  EDGE:                                                                  │
│  Garis yang menghubungkan dua vertex                                   │
│                                                                         │
│  ADJACENT (BERTETANGGA):                                                │
│  Dua vertex yang terhubung langsung oleh edge                          │
│  A adjacent dengan B jika ada edge (A,B)                               │
│                                                                         │
│  DEGREE:                                                                │
│  Jumlah edge yang terhubung ke vertex                                  │
│                                                                         │
│       [A]───[B]───[C]         degree(A) = 1                            │
│             │                 degree(B) = 3                            │
│            [D]                degree(C) = 1                            │
│                               degree(D) = 1                            │
│                                                                         │
│  PATH:                                                                  │
│  Urutan vertex dimana setiap pasangan berurutan dihubungkan edge       │
│  Path dari A ke D: A → B → D                                           │
│                                                                         │
│  CYCLE:                                                                 │
│  Path yang dimulai dan berakhir di vertex yang sama                    │
│                                                                         │
│       [A]───[B]               Cycle: A → B → C → A                     │
│        \   /                                                            │
│         [C]                                                             │
│                                                                         │
│  CONNECTED:                                                             │
│  Graph dimana ada path antara setiap pasangan vertex                   │
│                                                                         │
│  KOMPONENKONEKSI:                                                       │
│  Subgraph yang connected                                                │
│                                                                         │
│       [A]─[B]    [D]─[E]      2 komponen                               │
│         \ /                                                             │
│         [C]                                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis-Jenis Graph

```
JENIS-JENIS GRAPH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. UNDIRECTED vs DIRECTED                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   UNDIRECTED:              DIRECTED (DIGRAPH):                  │   │
│  │   Edge tanpa arah          Edge dengan arah                    │   │
│  │                                                                  │   │
│  │   [A]───[B]                [A]──→[B]                           │   │
│  │    │     │                  ↑     │                            │   │
│  │   [C]───[D]                [C]←──[D]                           │   │
│  │                                                                  │   │
│  │   Edge (A,B) = (B,A)       Edge (A,B) ≠ Edge (B,A)             │   │
│  │                                                                  │   │
│  │   Contoh: Facebook         Contoh: Twitter (follow)            │   │
│  │   (pertemanan mutual)      (follow satu arah)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. WEIGHTED vs UNWEIGHTED                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   UNWEIGHTED:              WEIGHTED:                            │   │
│  │                            Edge memiliki nilai (weight)         │   │
│  │                                                                  │   │
│  │   [A]───[B]                [A]─5─[B]                           │   │
│  │    │     │                  │     │                            │   │
│  │   [C]───[D]                3│    2│                            │   │
│  │                             │     │                            │   │
│  │                            [C]─4─[D]                           │   │
│  │                                                                  │   │
│  │   Contoh: Social network   Contoh: Google Maps (jarak)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. JENIS LAIN                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CYCLIC: Ada cycle                                              │   │
│  │  ACYCLIC: Tidak ada cycle (DAG = Directed Acyclic Graph)       │   │
│  │                                                                  │   │
│  │  COMPLETE: Semua vertex terhubung ke semua vertex lain         │   │
│  │  SPARSE: Sedikit edge (E << V²)                                │   │
│  │  DENSE: Banyak edge (E ≈ V²)                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Representasi: Adjacency Matrix

```
ADJACENCY MATRIX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Matrix 2D dimana M[i][j] = 1 jika ada edge dari i ke j               │
│                                                                         │
│  GRAPH:                       MATRIX:                                   │
│       [0]───[1]                     0  1  2  3                         │
│        │     │               0  [ 0  1  1  0 ]                         │
│       [2]───[3]               1  [ 1  0  0  1 ]                        │
│                               2  [ 1  0  0  1 ]                        │
│                               3  [ 0  1  1  0 ]                        │
│                                                                         │
│  UNTUK WEIGHTED GRAPH:                                                  │
│  M[i][j] = weight dari edge (i,j), 0 atau ∞ jika tidak ada edge      │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  #define MAX_V 100                                              │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      int matrix[MAX_V][MAX_V];                                  │   │
│  │      int numVertices;                                           │   │
│  │  } Graph;                                                       │   │
│  │                                                                  │   │
│  │  void initGraph(Graph *g, int n) {                              │   │
│  │      g->numVertices = n;                                        │   │
│  │      for (int i = 0; i < n; i++)                                │   │
│  │          for (int j = 0; j < n; j++)                            │   │
│  │              g->matrix[i][j] = 0;                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  void addEdge(Graph *g, int u, int v) {                         │   │
│  │      g->matrix[u][v] = 1;                                       │   │
│  │      g->matrix[v][u] = 1;  // untuk undirected                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  • Space: O(V²)                                                        │
│  • Check edge: O(1)                                                    │
│  • Find all neighbors: O(V)                                            │
│  • Add edge: O(1)                                                      │
│                                                                         │
│  COCOK UNTUK: Dense graph, frequent edge checking                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Representasi: Adjacency List

```
ADJACENCY LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Array of linked lists, setiap vertex menyimpan list neighbors-nya    │
│                                                                         │
│  GRAPH:                       ADJACENCY LIST:                           │
│       [0]───[1]               0: [1] → [2]                             │
│        │     │                1: [0] → [3]                             │
│       [2]───[3]               2: [0] → [3]                             │
│                               3: [1] → [2]                             │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int vertex;                                                │   │
│  │      int weight;        // untuk weighted graph                │   │
│  │      struct Node *next;                                         │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      Node *head[MAX_V];                                         │   │
│  │      int numVertices;                                           │   │
│  │  } Graph;                                                       │   │
│  │                                                                  │   │
│  │  void initGraph(Graph *g, int n) {                              │   │
│  │      g->numVertices = n;                                        │   │
│  │      for (int i = 0; i < n; i++)                                │   │
│  │          g->head[i] = NULL;                                     │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  void addEdge(Graph *g, int u, int v) {                         │   │
│  │      // Add v to u's list                                       │   │
│  │      Node *newNode = createNode(v);                             │   │
│  │      newNode->next = g->head[u];                                │   │
│  │      g->head[u] = newNode;                                      │   │
│  │                                                                  │   │
│  │      // Add u to v's list (undirected)                          │   │
│  │      newNode = createNode(u);                                   │   │
│  │      newNode->next = g->head[v];                                │   │
│  │      g->head[v] = newNode;                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  • Space: O(V + E)                                                     │
│  • Check edge: O(degree(v))                                            │
│  • Find all neighbors: O(degree(v))                                    │
│  • Add edge: O(1)                                                      │
│                                                                         │
│  COCOK UNTUK: Sparse graph, iterate neighbors                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Matrix vs List

```
PERBANDINGAN ADJACENCY MATRIX vs LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬─────────────────┬─────────────────┐           │
│  │     OPERASI         │     MATRIX      │      LIST       │           │
│  ├─────────────────────┼─────────────────┼─────────────────┤           │
│  │ Space               │     O(V²)       │    O(V + E)     │           │
│  │ Check edge (u,v)    │     O(1)        │   O(degree)     │           │
│  │ Find all neighbors  │     O(V)        │   O(degree)     │           │
│  │ Add edge            │     O(1)        │     O(1)        │           │
│  │ Remove edge         │     O(1)        │   O(degree)     │           │
│  │ Add vertex          │     O(V²)       │     O(1)        │           │
│  └─────────────────────┴─────────────────┴─────────────────┘           │
│                                                                         │
│  KAPAN PAKAI MATRIX:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Graph DENSE (E ≈ V²)                                        │   │
│  │  ✓ Sering cek apakah edge ada                                  │   │
│  │  ✓ V kecil (memory O(V²) tidak masalah)                       │   │
│  │  ✓ Butuh akses edge O(1)                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN PAKAI LIST:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Graph SPARSE (E << V²)                                      │   │
│  │  ✓ Sering iterate semua neighbors                              │   │
│  │  ✓ V besar (hemat memory)                                       │   │
│  │  ✓ Graph bisa berubah (add/remove vertex)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  Social network 1 juta user, rata-rata 500 friends                     │
│  • Matrix: 1M × 1M = 1 trillion cells!                                 │
│  • List: 1M + 500M = jauh lebih kecil                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. BFS (Breadth First Search)

```
BREADTH FIRST SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Kunjungi semua vertex level per level (seperti level order di tree)  │
│  Gunakan QUEUE                                                          │
│                                                                         │
│  GRAPH:                       TRAVERSAL dari 0:                        │
│       [0]───[1]               Level 0: 0                               │
│        │\    │                Level 1: 1, 2                            │
│        │ \   │                Level 2: 3                               │
│       [2]──[3]                                                          │
│                               Output: 0 → 1 → 2 → 3                    │
│                                                                         │
│  ALGORITMA:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Masukkan start vertex ke queue, mark as visited             │   │
│  │  2. While queue not empty:                                       │   │
│  │     a. Dequeue vertex v                                         │   │
│  │     b. Process v                                                 │   │
│  │     c. Enqueue semua neighbor yang belum visited               │   │
│  │        Mark as visited                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void BFS(Graph *g, int start) {                                │   │
│  │      int visited[MAX_V] = {0};                                  │   │
│  │      Queue q; initQueue(&q);                                    │   │
│  │                                                                  │   │
│  │      visited[start] = 1;                                        │   │
│  │      enqueue(&q, start);                                        │   │
│  │                                                                  │   │
│  │      while (!isEmpty(&q)) {                                     │   │
│  │          int v = dequeue(&q);                                   │   │
│  │          printf("%d ", v);                                      │   │
│  │                                                                  │   │
│  │          // Visit all neighbors                                 │   │
│  │          Node *temp = g->head[v];                               │   │
│  │          while (temp != NULL) {                                 │   │
│  │              int u = temp->vertex;                              │   │
│  │              if (!visited[u]) {                                 │   │
│  │                  visited[u] = 1;                                │   │
│  │                  enqueue(&q, u);                                │   │
│  │              }                                                  │   │
│  │              temp = temp->next;                                 │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(V + E)                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. DFS (Depth First Search)

```
DEPTH FIRST SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Telusuri sedalam mungkin sebelum backtrack                            │
│  Gunakan STACK (atau rekursi)                                          │
│                                                                         │
│  GRAPH:                       TRAVERSAL dari 0:                        │
│       [0]───[1]               0 → 1 → 3 → 2                            │
│        │\    │                (atau 0 → 2 → 3 → 1)                     │
│        │ \   │                tergantung urutan neighbor               │
│       [2]──[3]                                                          │
│                                                                         │
│  TRACE (rekursif):                                                      │
│  DFS(0): visit 0                                                       │
│    DFS(1): visit 1                                                     │
│      DFS(3): visit 3                                                   │
│        DFS(2): visit 2                                                 │
│          0,1 sudah visited → return                                    │
│        return                                                          │
│      return                                                            │
│    return                                                              │
│                                                                         │
│  IMPLEMENTASI REKURSIF:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void DFS(Graph *g, int v, int visited[]) {                     │   │
│  │      visited[v] = 1;                                            │   │
│  │      printf("%d ", v);                                          │   │
│  │                                                                  │   │
│  │      Node *temp = g->head[v];                                   │   │
│  │      while (temp != NULL) {                                     │   │
│  │          int u = temp->vertex;                                  │   │
│  │          if (!visited[u]) {                                     │   │
│  │              DFS(g, u, visited);                                │   │
│  │          }                                                      │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  void DFSTraversal(Graph *g, int start) {                       │   │
│  │      int visited[MAX_V] = {0};                                  │   │
│  │      DFS(g, start, visited);                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI ITERATIF (Stack):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void DFSIterative(Graph *g, int start) {                       │   │
│  │      int visited[MAX_V] = {0};                                  │   │
│  │      Stack s; initStack(&s);                                    │   │
│  │                                                                  │   │
│  │      push(&s, start);                                           │   │
│  │                                                                  │   │
│  │      while (!isEmpty(&s)) {                                     │   │
│  │          int v = pop(&s);                                       │   │
│  │                                                                  │   │
│  │          if (!visited[v]) {                                     │   │
│  │              visited[v] = 1;                                    │   │
│  │              printf("%d ", v);                                  │   │
│  │                                                                  │   │
│  │              Node *temp = g->head[v];                           │   │
│  │              while (temp != NULL) {                             │   │
│  │                  if (!visited[temp->vertex])                    │   │
│  │                      push(&s, temp->vertex);                    │   │
│  │                  temp = temp->next;                             │   │
│  │              }                                                  │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(V + E)                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. BFS vs DFS

```
PERBANDINGAN BFS vs DFS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬─────────────────┬─────────────────┐           │
│  │     ASPEK           │      BFS        │      DFS        │           │
│  ├─────────────────────┼─────────────────┼─────────────────┤           │
│  │ Data Structure      │     Queue       │     Stack       │           │
│  │ Traversal           │   Level by level│   Deep first    │           │
│  │ Memory              │   O(width)      │   O(depth)      │           │
│  │ Shortest Path       │     ✓ Yes       │     ✗ No       │           │
│  │ Complete Solution   │     ✓ Yes       │     ✓ Yes       │           │
│  └─────────────────────┴─────────────────┴─────────────────┘           │
│                                                                         │
│  GUNAKAN BFS UNTUK:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Shortest path (unweighted graph)                             │   │
│  │  • Level order traversal                                        │   │
│  │  • Find all vertices within k distance                         │   │
│  │  • Web crawler (explore pages level by level)                  │   │
│  │  • Social network (degree of connection)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUNAKAN DFS UNTUK:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Detect cycle                                                 │   │
│  │  • Topological sort                                             │   │
│  │  • Path finding (any path, not shortest)                       │   │
│  │  • Maze solving                                                 │   │
│  │  • Connected components                                         │   │
│  │  • Strongly connected components                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Aplikasi Graph

```
APLIKASI GRAPH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SHORTEST PATH (BFS untuk unweighted)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void shortestPath(Graph *g, int start, int end) {              │   │
│  │      int visited[MAX_V] = {0};                                  │   │
│  │      int parent[MAX_V];                                         │   │
│  │      for (int i = 0; i < MAX_V; i++) parent[i] = -1;           │   │
│  │                                                                  │   │
│  │      Queue q; initQueue(&q);                                    │   │
│  │      visited[start] = 1;                                        │   │
│  │      enqueue(&q, start);                                        │   │
│  │                                                                  │   │
│  │      while (!isEmpty(&q)) {                                     │   │
│  │          int v = dequeue(&q);                                   │   │
│  │          if (v == end) break;                                   │   │
│  │                                                                  │   │
│  │          // ... visit neighbors, set parent[u] = v             │   │
│  │      }                                                          │   │
│  │      // Reconstruct path dari parent array                     │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DETECT CYCLE (DFS)                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  bool hasCycle(Graph *g, int v, int visited[], int parent) {    │   │
│  │      visited[v] = 1;                                            │   │
│  │      Node *temp = g->head[v];                                   │   │
│  │      while (temp != NULL) {                                     │   │
│  │          int u = temp->vertex;                                  │   │
│  │          if (!visited[u]) {                                     │   │
│  │              if (hasCycle(g, u, visited, v))                   │   │
│  │                  return true;                                   │   │
│  │          } else if (u != parent) {                              │   │
│  │              return true;   // back edge = cycle               │   │
│  │          }                                                      │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │      return false;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. CONNECTED COMPONENTS                                                │
│  4. TOPOLOGICAL SORT (untuk DAG)                                        │
│  5. DIJKSTRA (shortest path weighted)                                   │
│  6. MINIMUM SPANNING TREE (Prim, Kruskal)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. GRAPH                                                               │
│     • G = (V, E) - vertices dan edges                                  │
│     • Undirected/Directed, Weighted/Unweighted                         │
│                                                                         │
│  2. TERMINOLOGI                                                         │
│     • Vertex, Edge, Degree, Path, Cycle                               │
│     • Adjacent, Connected, Component                                   │
│                                                                         │
│  3. REPRESENTASI                                                        │
│     ┌─────────────────┬─────────────────────────────────┐             │
│     │ Adjacency Matrix│ O(V²) space, O(1) edge check   │             │
│     │ Adjacency List  │ O(V+E) space, O(deg) neighbor  │             │
│     └─────────────────┴─────────────────────────────────┘             │
│                                                                         │
│  4. TRAVERSAL                                                           │
│     ┌───────────┬───────────────────────────────────────┐             │
│     │    BFS    │ Queue, level-by-level, shortest path │             │
│     │    DFS    │ Stack/recursion, deep first          │             │
│     └───────────┴───────────────────────────────────────┘             │
│     Keduanya: O(V + E)                                                 │
│                                                                         │
│  5. APLIKASI                                                            │
│     • Shortest path, cycle detection                                   │
│     • Connected components, topological sort                           │
│     • Social networks, maps, routing                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Representasikan graph berikut dengan adjacency matrix DAN list:
      [A]───[B]
       │\   /│
       │ [C] │
       │/   \│
      [D]───[E]

2. Lakukan BFS dan DFS dari vertex A pada graph di atas.
   Tuliskan urutan kunjungan.

3. Implementasikan fungsi untuk menghitung degree setiap vertex.

4. Tulis fungsi untuk mengecek apakah graph connected.

5. Implementasikan BFS untuk mencari shortest path (jumlah edge)
   dari vertex start ke semua vertex lain.

6. Implementasikan DFS untuk mendeteksi cycle di undirected graph.

7. Hitung jumlah connected components di graph:
   Vertices: 0,1,2,3,4,5,6
   Edges: (0,1), (1,2), (3,4), (5,6)

8. Implementasikan graph dengan weighted edges menggunakan
   adjacency list.
```

---

## 13. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 14. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Hashing dan Hash Table**
- Konsep Hashing dan Hash Function
- Collision Resolution: Chaining, Open Addressing
- Load Factor dan Rehashing
- Aplikasi Hash Table
