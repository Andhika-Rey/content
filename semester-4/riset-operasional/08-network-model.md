# Network Model (Shortest Path, MST)
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** network model, graph, shortest path, Dijkstra, MST, Prim, Kruskal, max flow

---

## 1. Pendahuluan

```
NETWORK MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU NETWORK MODEL?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Model optimisasi yang merepresentasikan masalah dalam        │   │
│  │   bentuk GRAPH (jaringan) yang terdiri dari NODES dan ARCS"    │   │
│  │                                                                  │   │
│  │     ①────────②                                                  │   │
│  │     │╲      ╱│                                                   │   │
│  │     │ ╲    ╱ │                                                   │   │
│  │     │  ╲  ╱  │                                                   │   │
│  │     │   ╳   │                                                   │   │
│  │     │  ╱ ╲  │                                                   │   │
│  │     │ ╱   ╲ │                                                   │   │
│  │     ④────────③                                                  │   │
│  │                                                                  │   │
│  │  Nodes (vertices) = titik/simpul                               │   │
│  │  Arcs (edges) = garis penghubung                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS MASALAH NETWORK:                                                 │
│  • Shortest Path Problem (jalur terpendek)                            │
│  • Minimum Spanning Tree (pohon rentang minimum)                      │
│  • Maximum Flow Problem (aliran maksimum)                             │
│  • Minimum Cost Flow                                                   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami representasi graph                                        │
│  • Mampu menyelesaikan shortest path (Dijkstra)                       │
│  • Mampu menyelesaikan MST (Prim, Kruskal)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Terminologi Graph

```
TERMINOLOGI GRAPH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN GRAPH:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  NODE (Vertex):                                                 │   │
│  │  • Titik dalam graph                                           │   │
│  │  • Representasi: lokasi, kota, mesin, peristiwa               │   │
│  │                                                                  │   │
│  │  ARC (Edge):                                                    │   │
│  │  • Garis yang menghubungkan 2 nodes                            │   │
│  │  • Directed arc: ada arah (→)                                  │   │
│  │  • Undirected arc: tanpa arah (─)                              │   │
│  │                                                                  │   │
│  │  WEIGHT (Bobot):                                                │   │
│  │  • Nilai pada arc (jarak, biaya, waktu, kapasitas)            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS GRAPH:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  UNDIRECTED GRAPH:         DIRECTED GRAPH (Digraph):           │   │
│  │                                                                  │   │
│  │     A───────B                 A──────→B                         │   │
│  │     │       │                 ↑       ↓                         │   │
│  │     │       │                 │       │                         │   │
│  │     C───────D                 C←──────D                         │   │
│  │                                                                  │   │
│  │  WEIGHTED GRAPH:            CONNECTED GRAPH:                    │   │
│  │                             Semua node terhubung               │   │
│  │     A───5───B                                                   │   │
│  │     │       │              TREE:                                │   │
│  │     3       4              Graph tanpa cycle                   │   │
│  │     │       │                                                   │   │
│  │     C───2───D              CYCLE:                              │   │
│  │                            Path yang kembali ke awal           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TERMINOLOGI TAMBAHAN:                                                  │
│  • Path: sequence of nodes yang terhubung                             │
│  • Adjacent: 2 nodes yang langsung terhubung                          │
│  • Degree: jumlah arcs yang terhubung ke sebuah node                  │
│  • Source: node awal (untuk directed graph)                           │
│  • Sink: node akhir (untuk directed graph)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Shortest Path Problem

```
SHORTEST PATH PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Mencari PATH dengan TOTAL WEIGHT MINIMUM dari node sumber    │   │
│  │   (source) ke node tujuan (destination)"                        │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Rute terpendek Google Maps                                  │   │
│  │  • Jalur tercepat pengiriman paket                             │   │
│  │  • Routing jaringan komputer                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH GRAPH:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              4                                                  │   │
│  │     ①────────────────②                                          │   │
│  │     │╲               │                                          │   │
│  │     │ ╲ 2            │ 1                                        │   │
│  │   1 │  ╲             │                                          │   │
│  │     │   ╲            │                                          │   │
│  │     │    ③───────────④                                          │   │
│  │     │   ╱      3     │                                          │   │
│  │     │  ╱             │ 2                                        │   │
│  │   3 │ ╱ 1            │                                          │   │
│  │     │╱               │                                          │   │
│  │     ⑤────────────────⑥                                          │   │
│  │              5                                                  │   │
│  │                                                                  │   │
│  │  Cari shortest path dari ① ke ⑥                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Algoritma Dijkstra

```
ALGORITMA DIJKSTRA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dikembangkan oleh Edsger Dijkstra (1956)                      │   │
│  │  Greedy algorithm untuk shortest path                         │   │
│  │  Catatan: semua weight harus NON-NEGATIVE                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH-LANGKAH:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INISIALISASI                                                │   │
│  │     • Set distance source = 0                                  │   │
│  │     • Set distance semua node lain = ∞                        │   │
│  │     • Set predecessor semua node = undefined                   │   │
│  │     • Masukkan semua node ke UNVISITED set                    │   │
│  │                                                                  │   │
│  │  2. LOOP (selama UNVISITED tidak kosong)                       │   │
│  │     a. Pilih node u dari UNVISITED dengan distance TERKECIL   │   │
│  │     b. Hapus u dari UNVISITED                                  │   │
│  │     c. Untuk setiap neighbor v dari u:                        │   │
│  │        - Hitung alt = distance[u] + weight(u,v)               │   │
│  │        - Jika alt < distance[v]:                              │   │
│  │          • distance[v] = alt                                  │   │
│  │          • predecessor[v] = u                                 │   │
│  │                                                                  │   │
│  │  3. SELESAI                                                     │   │
│  │     • distance[destination] = panjang shortest path           │   │
│  │     • Trace predecessor untuk mendapatkan path                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(V²) atau O((V+E) log V) dengan priority queue        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Contoh Dijkstra

```
CONTOH: ALGORITMA DIJKSTRA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GRAPH:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         7                                                       │   │
│  │    A────────────B                                               │   │
│  │    │╲           │                                               │   │
│  │    │ ╲ 2        │ 3                                             │   │
│  │  3 │  ╲         │                                               │   │
│  │    │   C────────D                                               │   │
│  │    │       1    │                                               │   │
│  │    │            │ 2                                             │   │
│  │    │            │                                               │   │
│  │    E────────────F                                               │   │
│  │         5                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOURCE = A, DESTINATION = F                                           │
│                                                                         │
│  ITERASI:                                                               │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ Step │ Current │  A  │  B  │  C  │  D  │  E  │  F  │          │    │
│  │──────┼─────────┼─────┼─────┼─────┼─────┼─────┼─────┼──────────│    │
│  │  0   │   -     │  0  │  ∞  │  ∞  │  ∞  │  ∞  │  ∞  │ Init     │    │
│  │  1   │   A     │ [0] │  7  │  2  │  ∞  │  3  │  ∞  │          │    │
│  │  2   │   C     │ [0] │  7  │ [2] │  3  │  3  │  ∞  │ via A-C  │    │
│  │  3   │   D     │ [0] │  6  │ [2] │ [3] │  3  │  5  │ via C-D  │    │
│  │  4   │   E     │ [0] │  6  │ [2] │ [3] │ [3] │  5  │          │    │
│  │  5   │   F     │ [0] │  6  │ [2] │ [3] │ [3] │ [5] │ OPTIMAL  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  HASIL:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Shortest distance A → F = 5                                   │   │
│  │                                                                  │   │
│  │  Path: A → C → D → F  (2 + 1 + 2 = 5)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Minimum Spanning Tree (MST)

```
MINIMUM SPANNING TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SPANNING TREE:                                                 │   │
│  │  • Subgraph yang menghubungkan SEMUA nodes                     │   │
│  │  • Berbentuk TREE (tidak ada cycle)                            │   │
│  │  • Jumlah edges = n - 1 (n = jumlah nodes)                     │   │
│  │                                                                  │   │
│  │  MINIMUM SPANNING TREE:                                         │   │
│  │  • Spanning tree dengan TOTAL WEIGHT MINIMUM                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI MST:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Desain jaringan kabel (listrik, telepon, internet)         │   │
│  │  • Jaringan pipa (air, gas, minyak)                            │   │
│  │  • Clustering algorithms                                        │   │
│  │  • Pengelompokkan data                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Graph:                          MST:                           │   │
│  │                                                                  │   │
│  │     A───4───B                    A       B                      │   │
│  │     │╲     ╱│                    │       │                      │   │
│  │     2  ╲ ╱  3                    2       3                      │   │
│  │     │   5   │                    │       │                      │   │
│  │     C───1───D                    C───1───D                      │   │
│  │                                                                  │   │
│  │  Total weight = 2 + 1 + 3 = 6                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Algoritma Prim

```
ALGORITMA PRIM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Greedy algorithm: mulai dari satu node, terus tambahkan      │   │
│  │  edge dengan weight minimum yang menghubungkan tree ke        │   │
│  │  node di luar tree                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH PRIM:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Pilih node awal sembarang → masukkan ke MST                │   │
│  │                                                                  │   │
│  │  2. LOOP (sampai semua nodes dalam MST):                       │   │
│  │     a. Cari edge dengan weight MINIMUM yang menghubungkan     │   │
│  │        node di MST dengan node di luar MST                    │   │
│  │     b. Tambahkan edge dan node tersebut ke MST                │   │
│  │                                                                  │   │
│  │  3. MST lengkap ketika semua nodes terhubung                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PRIM:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Graph:          Step 1:    Step 2:    Step 3:    Step 4:      │   │
│  │                                                                  │   │
│  │  A─4─B           [A]        [A]─2─C    [A]─2─C    [A]─2─C      │   │
│  │  │╲ ╱│                                   │          │          │   │
│  │  2 5 3                                   1          1          │   │
│  │  │╱ ╲│                                   │          │          │   │
│  │  C─1─D                                  [D]       [D]─3─B      │   │
│  │                                                                  │   │
│  │  Start: A                                                       │   │
│  │  1. A → C (weight 2)                                           │   │
│  │  2. C → D (weight 1)                                           │   │
│  │  3. D → B (weight 3)                                           │   │
│  │                                                                  │   │
│  │  MST edges: {A-C, C-D, D-B}, Total = 6                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: O(V²) atau O(E log V) dengan priority queue            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Algoritma Kruskal

```
ALGORITMA KRUSKAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Greedy algorithm: urutkan semua edges berdasarkan weight,    │   │
│  │  pilih edge dengan weight minimum yang TIDAK membentuk cycle  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH KRUSKAL:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. URUTKAN semua edges berdasarkan weight (ascending)         │   │
│  │                                                                  │   │
│  │  2. LOOP (sampai MST memiliki n-1 edges):                      │   │
│  │     a. Pilih edge dengan weight terkecil                       │   │
│  │     b. CEK apakah menambahkan edge membentuk CYCLE             │   │
│  │        - Jika TIDAK: tambahkan edge ke MST                     │   │
│  │        - Jika YA: skip edge tersebut                           │   │
│  │                                                                  │   │
│  │  3. MST lengkap ketika memiliki n-1 edges                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KRUSKAL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Edges sorted:                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │ Edge  │ Weight │ Action                                │    │   │
│  │  │───────┼────────┼───────────────────────────────────────│    │   │
│  │  │ C-D   │   1    │ ADD (no cycle)                       │    │   │
│  │  │ A-C   │   2    │ ADD (no cycle)                       │    │   │
│  │  │ D-B   │   3    │ ADD (no cycle) → MST complete       │    │   │
│  │  │ A-B   │   4    │ SKIP (3 edges done)                  │    │   │
│  │  │ A-D   │   5    │ SKIP                                 │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  n = 4 nodes, MST needs 3 edges                                │   │
│  │  MST: {C-D, A-C, D-B}, Total = 1 + 2 + 3 = 6                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CYCLE DETECTION:                                                       │
│  • Menggunakan Union-Find (Disjoint Set Union)                        │
│  • Edge membentuk cycle jika kedua nodes sudah di komponen sama       │
│                                                                         │
│  KOMPLEKSITAS: O(E log E) atau O(E log V)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Maximum Flow Problem

```
MAXIMUM FLOW PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Mencari ALIRAN MAKSIMUM dari SOURCE ke SINK dalam network   │   │
│  │   dengan KAPASITAS pada setiap arc"                             │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Aliran air dalam pipa                                       │   │
│  │  • Traffic flow dalam jaringan jalan                           │   │
│  │  • Data flow dalam jaringan komputer                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TERMINOLOGI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Source (s): node sumber aliran                              │   │
│  │  • Sink (t): node tujuan aliran                                │   │
│  │  • Capacity c(u,v): kapasitas maksimum arc (u,v)              │   │
│  │  • Flow f(u,v): aliran aktual pada arc (u,v)                  │   │
│  │                                                                  │   │
│  │  CONSTRAINTS:                                                   │   │
│  │  • 0 ≤ f(u,v) ≤ c(u,v)  (capacity constraint)                 │   │
│  │  • Flow in = Flow out untuk semua node kecuali s dan t        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH NETWORK FLOW:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         3                   (flow/capacity)                    │   │
│  │    ●──────────→●                                                │   │
│  │   s│          /│t            2/3                               │   │
│  │    │    ↗   ↙ │         ●──────────→●                         │   │
│  │    │  2   4   │        s│    2/2   /│t                         │   │
│  │    ↓         ↓         │    ↗   ↙ │                           │   │
│  │    ●──────────→●         ↓  2     3  ↓                          │   │
│  │         2                 ●──────────→●                         │   │
│  │                                2/2                              │   │
│  │                                                                  │   │
│  │  Max flow = 4 (2 via atas, 2 via bawah)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALGORITMA: Ford-Fulkerson, Edmonds-Karp                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Perbandingan Algoritma

```
PERBANDINGAN ALGORITMA NETWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SHORTEST PATH:                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Algoritma   │  Kompleksitas    │  Keterangan                 │    │
│  │──────────────┼──────────────────┼─────────────────────────────│    │
│  │  Dijkstra    │  O(V²)           │  Non-negative weights       │    │
│  │  Dijkstra+PQ │  O((V+E)log V)   │  Dengan priority queue      │    │
│  │  Bellman-Ford│  O(VE)           │  Bisa negative weights      │    │
│  │  Floyd-Warsh │  O(V³)           │  All-pairs shortest path    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  MINIMUM SPANNING TREE:                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Algoritma   │  Kompleksitas    │  Keterangan                 │    │
│  │──────────────┼──────────────────┼─────────────────────────────│    │
│  │  Prim        │  O(V²)           │  Baik untuk dense graph     │    │
│  │  Prim + PQ   │  O(E log V)      │  Dengan priority queue      │    │
│  │  Kruskal     │  O(E log E)      │  Baik untuk sparse graph    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  KAPAN MENGGUNAKAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Dijkstra: Single source, non-negative weights               │   │
│  │  • Bellman-Ford: Ada negative weights                          │   │
│  │  • Floyd-Warshall: Shortest path semua pasangan                │   │
│  │  • Prim: Dense graph (banyak edges)                            │   │
│  │  • Kruskal: Sparse graph, edges sudah tersortir               │   │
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
│  NETWORK MODEL:                                                         │
│  • Representasi masalah dalam bentuk graph (nodes + arcs)             │
│  • Directed vs Undirected, Weighted vs Unweighted                     │
│                                                                         │
│  SHORTEST PATH:                                                         │
│  • Cari path dengan total weight minimum                              │
│  • Dijkstra: greedy, non-negative weights                             │
│  • Bellman-Ford: bisa negative weights                                │
│                                                                         │
│  MINIMUM SPANNING TREE:                                                 │
│  • Subgraph yang menghubungkan semua nodes dengan total weight min    │
│  • Prim: grow tree dari satu node                                     │
│  • Kruskal: pilih edges terkecil tanpa cycle                          │
│                                                                         │
│  MAXIMUM FLOW:                                                          │
│  • Cari aliran maksimum dari source ke sink                           │
│  • Constraint: flow ≤ capacity                                        │
│  • Ford-Fulkerson method                                              │
│                                                                         │
│  APLIKASI:                                                              │
│  • Routing, network design, logistics, scheduling                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Gunakan algoritma Dijkstra untuk mencari shortest path dari A ke F:
   
   A──5──B──3──C
   │     │     │
   2     4     2
   │     │     │
   D──1──E──6──F

2. Cari MST menggunakan algoritma Prim:
   
   A──4──B
   │╲   ╱│
   3  5  6
   │╱   ╲│
   C──2──D

3. Cari MST menggunakan algoritma Kruskal untuk graph yang sama!

4. Jelaskan perbedaan Prim dan Kruskal!

5. Kapan menggunakan Dijkstra vs Bellman-Ford?
```

---

## 13. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Cormen, T.H. - Introduction to Algorithms

---

## 14. Topik Selanjutnya

**Teori Antrian**
- Model antrian
- Notasi Kendall
- M/M/1 dan M/M/c systems
