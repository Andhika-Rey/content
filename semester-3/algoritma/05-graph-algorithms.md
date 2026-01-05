# Graph Algorithms
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate to Advanced
**Keywords:** graph, BFS, DFS, shortest path, dijkstra, bellman-ford, floyd-warshall, topological sort, strongly connected components

---

## 1. Pengantar Graf

### 1.1 Definisi Graf

Graf adalah struktur data yang terdiri dari vertex (node) dan edge (sisi) yang menghubungkan antar vertex.

```
KOMPONEN GRAF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI FORMAL:                                                       │
│  G = (V, E)                                                             │
│  • V = himpunan vertex/node                                            │
│  • E = himpunan edge (pasangan vertex)                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH GRAF:                                                           │
│                                                                         │
│       1 ─────── 2                                                       │
│      / \       / \                                                      │
│     /   \     /   \                                                     │
│    0     \   /     4                                                    │
│     \     \ /     /                                                     │
│      \     3 ────/                                                      │
│       \   /                                                             │
│        5                                                                │
│                                                                         │
│  V = {0, 1, 2, 3, 4, 5}                                                │
│  E = {(0,1), (0,5), (1,2), (1,3), (2,3), (2,4), (3,4), (3,5)}          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TERMINOLOGI:                                                           │
│  • Vertex/Node: Titik dalam graf                                       │
│  • Edge: Hubungan antar vertex                                         │
│  • Adjacent: Dua vertex yang terhubung langsung                        │
│  • Degree: Jumlah edge yang terhubung ke vertex                        │
│  • Path: Urutan vertex yang dihubungkan edge                           │
│  • Cycle: Path yang kembali ke vertex awal                             │
│  • Connected: Semua vertex bisa dicapai dari vertex lain               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Jenis-Jenis Graf

```
JENIS-JENIS GRAF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DIRECTED vs UNDIRECTED                                             │
│  ──────────────────────────                                            │
│                                                                         │
│  Undirected:          Directed:                                        │
│    A ─── B              A ───► B                                       │
│    │     │              │      ▲                                       │
│    │     │              ▼      │                                       │
│    C ─── D              C ◄─── D                                       │
│                                                                         │
│  Edge tanpa arah       Edge dengan arah                                │
│  (a,b) = (b,a)         (a,b) ≠ (b,a)                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. WEIGHTED vs UNWEIGHTED                                             │
│  ──────────────────────────                                            │
│                                                                         │
│  Unweighted:          Weighted:                                        │
│    A ─── B              A ──5── B                                      │
│    │     │              │       │                                      │
│    │     │              3       2                                      │
│    C ─── D              │       │                                      │
│                         C ──7── D                                      │
│                                                                         │
│  Semua edge sama       Edge punya bobot/biaya                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CYCLIC vs ACYCLIC                                                  │
│  ─────────────────────                                                 │
│                                                                         │
│  Cyclic (ada cycle):  Acyclic (DAG):                                   │
│    A ───► B              A ───► B                                      │
│    ▲      │              │      │                                      │
│    │      ▼              ▼      ▼                                      │
│    D ◄─── C              C      D                                      │
│                                                                         │
│  DAG = Directed Acyclic Graph                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. SPARSE vs DENSE                                                    │
│  ──────────────────                                                    │
│  Sparse: |E| ≈ |V|     (sedikit edge)                                 │
│  Dense: |E| ≈ |V|²     (banyak edge)                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Representasi Graf

```python
# REPRESENTASI GRAF

# 1. ADJACENCY MATRIX
# Cocok untuk dense graph, cek edge O(1)

class GraphMatrix:
    def __init__(self, num_vertices):
        self.V = num_vertices
        self.adj = [[0] * num_vertices for _ in range(num_vertices)]
    
    def add_edge(self, u, v, weight=1):
        self.adj[u][v] = weight
        self.adj[v][u] = weight  # Hilangkan untuk directed
    
    def has_edge(self, u, v):
        return self.adj[u][v] != 0

# Space: O(V²)
# Add edge: O(1)
# Check edge: O(1)
# Get neighbors: O(V)


# 2. ADJACENCY LIST
# Cocok untuk sparse graph, lebih hemat memory

class GraphList:
    def __init__(self, num_vertices):
        self.V = num_vertices
        self.adj = [[] for _ in range(num_vertices)]
    
    def add_edge(self, u, v, weight=1):
        self.adj[u].append((v, weight))
        self.adj[v].append((u, weight))  # Hilangkan untuk directed
    
    def get_neighbors(self, u):
        return self.adj[u]

# Space: O(V + E)
# Add edge: O(1)
# Check edge: O(degree)
# Get neighbors: O(1)


# 3. EDGE LIST
# Cocok untuk algoritma yang iterasi semua edge

edges = [
    (0, 1, 5),   # (u, v, weight)
    (0, 2, 3),
    (1, 2, 2),
]

# Space: O(E)
# Add edge: O(1)
# Check edge: O(E)
```

---

## 2. Breadth-First Search (BFS)

### 2.1 Konsep BFS

```
BREADTH-FIRST SEARCH (BFS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP: Eksplorasi LEVEL by LEVEL                                   │
│  "Kunjungi semua tetangga dulu, baru tetangga dari tetangga"           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│  Graf:                     BFS dari 0:                                 │
│                                                                         │
│       1 ─── 2              Level 0: [0]                                │
│      /│    /│              Level 1: [1, 3]                             │
│     / │   / │              Level 2: [2, 4]                             │
│    0  │  4  │              Level 3: [5]                                │
│     \ │ /   │                                                           │
│      \│/    │              Urutan kunjungan: 0 → 1 → 3 → 2 → 4 → 5    │
│       3 ─── 5                                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR DATA: QUEUE (FIFO)                                           │
│                                                                         │
│  Step 1: queue = [0]                visited = {0}                      │
│  Step 2: pop 0, add 1,3             visited = {0,1,3}                  │
│          queue = [1, 3]                                                │
│  Step 3: pop 1, add 2               visited = {0,1,3,2}                │
│          queue = [3, 2]                                                │
│  Step 4: pop 3, add 4               visited = {0,1,3,2,4}              │
│          queue = [2, 4]                                                │
│  Step 5: pop 2, skip (sudah)        queue = [4]                        │
│  Step 6: pop 4, add 5               visited = {0,1,3,2,4,5}            │
│          queue = [5]                                                   │
│  Step 7: pop 5, selesai             queue = []                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Implementasi BFS

```python
from collections import deque

# BFS - Breadth-First Search

def bfs(graph, start):
    """
    BFS traversal dari start vertex
    graph: adjacency list {v: [neighbors]}
    """
    visited = set()
    queue = deque([start])
    visited.add(start)
    order = []
    
    while queue:
        vertex = queue.popleft()
        order.append(vertex)
        
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    
    return order


# BFS untuk mencari shortest path (unweighted)
def bfs_shortest_path(graph, start, end):
    """
    Cari shortest path dari start ke end
    Return: (distance, path)
    """
    if start == end:
        return (0, [start])
    
    visited = {start}
    queue = deque([(start, [start])])  # (vertex, path)
    
    while queue:
        vertex, path = queue.popleft()
        
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                new_path = path + [neighbor]
                
                if neighbor == end:
                    return (len(new_path) - 1, new_path)
                
                visited.add(neighbor)
                queue.append((neighbor, new_path))
    
    return (-1, [])  # Tidak ada path


# Contoh penggunaan
graph = {
    0: [1, 3],
    1: [0, 2, 3],
    2: [1, 4],
    3: [0, 1, 4],
    4: [2, 3, 5],
    5: [4]
}

print("BFS order:", bfs(graph, 0))
# Output: [0, 1, 3, 2, 4, 5]

dist, path = bfs_shortest_path(graph, 0, 5)
print(f"Shortest path 0→5: distance={dist}, path={path}")
# Output: distance=3, path=[0, 1, 2, 4, 5] atau [0, 3, 4, 5]
```

### 2.3 Aplikasi BFS

```
APLIKASI BFS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SHORTEST PATH (Unweighted Graph)                                   │
│     BFS menjamin path pertama yang ditemukan adalah terpendek          │
│                                                                         │
│  2. CONNECTED COMPONENTS                                               │
│     Jalankan BFS dari setiap vertex yang belum dikunjungi              │
│                                                                         │
│  3. BIPARTITE CHECK                                                    │
│     Bisa diwarnai dengan 2 warna tanpa konflik?                        │
│                                                                         │
│  4. LEVEL ORDER TRAVERSAL (Tree)                                       │
│     Traverse tree per level                                            │
│                                                                         │
│  5. WEB CRAWLER                                                        │
│     Eksplorasi halaman web berdasarkan tingkat kedalaman               │
│                                                                         │
│  6. SOCIAL NETWORK                                                     │
│     "6 degrees of separation" - cari koneksi antar orang               │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  • Time:  O(V + E)                                                     │
│  • Space: O(V) untuk visited dan queue                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Depth-First Search (DFS)

### 3.1 Konsep DFS

```
DEPTH-FIRST SEARCH (DFS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP: Eksplorasi SE-DALAM mungkin sebelum backtrack                │
│  "Terus maju sampai mentok, baru mundur dan coba jalan lain"           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│  Graf:                     DFS dari 0:                                 │
│                                                                         │
│       1 ─── 2              0 → 1 → 2 → 4 → 3 → 5                       │
│      /│    /│                  │   │   │   │   │                       │
│     / │   / │              ────┴───┴───┴───┴───┴──► (terus maju)       │
│    0  │  4  │                                                           │
│     \ │ /   │              Ketika mentok, backtrack:                   │
│      \│/    │              4 sudah habis → back ke 2                   │
│       3 ─── 5              2 sudah habis → back ke 1                   │
│                            1 → 3 → 5                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR DATA: STACK (LIFO) atau REKURSI                              │
│                                                                         │
│  Rekursif lebih natural, Stack untuk iteratif                          │
│                                                                         │
│  Kunjungan: 0 → 1 → 2 → 4 → 3 → 5                                     │
│  (Urutan bisa berbeda tergantung urutan neighbor)                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Implementasi DFS

```python
# DFS - Depth-First Search

# Versi Rekursif
def dfs_recursive(graph, vertex, visited=None, order=None):
    """
    DFS traversal secara rekursif
    """
    if visited is None:
        visited = set()
        order = []
    
    visited.add(vertex)
    order.append(vertex)
    
    for neighbor in graph[vertex]:
        if neighbor not in visited:
            dfs_recursive(graph, neighbor, visited, order)
    
    return order


# Versi Iteratif (dengan Stack)
def dfs_iterative(graph, start):
    """
    DFS traversal dengan stack
    """
    visited = set()
    stack = [start]
    order = []
    
    while stack:
        vertex = stack.pop()
        
        if vertex not in visited:
            visited.add(vertex)
            order.append(vertex)
            
            # Push neighbors ke stack (reverse untuk urutan yang sama dengan rekursif)
            for neighbor in reversed(graph[vertex]):
                if neighbor not in visited:
                    stack.append(neighbor)
    
    return order


# DFS dengan tracking waktu (untuk algoritma lanjut)
def dfs_with_time(graph, start):
    """
    DFS dengan discovery dan finish time
    Berguna untuk topological sort, SCC, dll
    """
    visited = set()
    discovery = {}
    finish = {}
    time = [0]  # Gunakan list agar mutable dalam closure
    
    def dfs(v):
        time[0] += 1
        discovery[v] = time[0]
        visited.add(v)
        
        for neighbor in graph[v]:
            if neighbor not in visited:
                dfs(neighbor)
        
        time[0] += 1
        finish[v] = time[0]
    
    dfs(start)
    return discovery, finish


# Contoh
graph = {
    0: [1, 3],
    1: [0, 2, 3],
    2: [1, 4],
    3: [0, 1, 4],
    4: [2, 3, 5],
    5: [4]
}

print("DFS recursive:", dfs_recursive(graph, 0))
print("DFS iterative:", dfs_iterative(graph, 0))
```

### 3.3 Aplikasi DFS

```
APLIKASI DFS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CYCLE DETECTION                                                    │
│     Ada back edge? → Ada cycle                                          │
│                                                                         │
│  2. TOPOLOGICAL SORT                                                   │
│     Urutkan DAG sehingga semua edge u→v, u muncul sebelum v           │
│                                                                         │
│  3. CONNECTED COMPONENTS                                               │
│     Sama seperti BFS                                                   │
│                                                                         │
│  4. STRONGLY CONNECTED COMPONENTS (SCC)                                │
│     Komponen di directed graph yang saling reachable                   │
│                                                                         │
│  5. PATH FINDING                                                       │
│     Temukan path (bukan shortest) antara dua vertex                    │
│                                                                         │
│  6. MAZE SOLVING                                                       │
│     Eksplorasi semua kemungkinan jalan                                 │
│                                                                         │
│  7. TREE TRAVERSAL                                                     │
│     Preorder, Inorder, Postorder                                       │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  • Time:  O(V + E)                                                     │
│  • Space: O(V) untuk visited dan stack/rekursi                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Perbandingan BFS vs DFS

```
BFS vs DFS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────┬─────────────────┬─────────────────────────────┐ │
│  │ Aspek             │ BFS             │ DFS                         │ │
│  ├───────────────────┼─────────────────┼─────────────────────────────┤ │
│  │ Struktur Data     │ Queue           │ Stack/Rekursi               │ │
│  │ Eksplorasi        │ Level by level  │ Branch by branch            │ │
│  │ Memory            │ O(branching^d)  │ O(max depth)                │ │
│  │ Shortest Path     │ ✓ (unweighted)  │ ✗                           │ │
│  │ Complete          │ ✓               │ ✓                           │ │
│  │ Cycle Detection   │ ✓               │ ✓ (lebih natural)           │ │
│  │ Topological Sort  │ ✗               │ ✓                           │ │
│  └───────────────────┴─────────────────┴─────────────────────────────┘ │
│                                                                         │
│  KAPAN GUNAKAN BFS:                                                    │
│  • Cari shortest path (unweighted)                                     │
│  • Level-order traversal                                               │
│  • Graf wide (banyak cabang, dangkal)                                  │
│                                                                         │
│  KAPAN GUNAKAN DFS:                                                    │
│  • Cari semua solusi / all paths                                       │
│  • Topological sort                                                    │
│  • Detect cycle                                                        │
│  • Graf deep (sedikit cabang, dalam)                                   │
│  • Memory terbatas                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Topological Sort

### 4.1 Konsep Topological Sort

```
TOPOLOGICAL SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Urutan linear dari vertex dalam DAG sehingga untuk setiap edge u→v,   │
│  u muncul SEBELUM v dalam urutan                                       │
│                                                                         │
│  HANYA untuk DAG (Directed Acyclic Graph)!                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Prerequisite mata kuliah                                      │
│                                                                         │
│       Kalkulus ──────────┐                                             │
│          │               │                                              │
│          ▼               ▼                                              │
│    Aljabar Linear ──► Statistik                                        │
│          │                                                              │
│          ▼                                                              │
│    Machine Learning                                                     │
│                                                                         │
│  Topological Order:                                                     │
│  Kalkulus → Aljabar Linear → Statistik → Machine Learning              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  APLIKASI:                                                              │
│  • Task scheduling                                                      │
│  • Build systems (Makefile)                                            │
│  • Course prerequisite                                                 │
│  • Spreadsheet formula evaluation                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Implementasi

```python
from collections import deque

# TOPOLOGICAL SORT - Dua Metode

# Metode 1: DFS-based (Reverse Post-order)
def topological_sort_dfs(graph):
    """
    Topological sort menggunakan DFS
    Return: urutan topological atau None jika ada cycle
    """
    visited = set()
    rec_stack = set()  # Untuk deteksi cycle
    result = []
    
    def dfs(v):
        visited.add(v)
        rec_stack.add(v)
        
        for neighbor in graph.get(v, []):
            if neighbor in rec_stack:
                return False  # Cycle detected!
            if neighbor not in visited:
                if not dfs(neighbor):
                    return False
        
        rec_stack.remove(v)
        result.append(v)  # Post-order
        return True
    
    for vertex in graph:
        if vertex not in visited:
            if not dfs(vertex):
                return None  # Has cycle
    
    return result[::-1]  # Reverse post-order


# Metode 2: Kahn's Algorithm (BFS-based using in-degree)
def topological_sort_kahn(graph, num_vertices):
    """
    Topological sort menggunakan Kahn's algorithm
    Lebih intuitif untuk dependency resolution
    """
    # Hitung in-degree
    in_degree = [0] * num_vertices
    for v in graph:
        for neighbor in graph[v]:
            in_degree[neighbor] += 1
    
    # Queue untuk vertex dengan in-degree 0
    queue = deque([v for v in range(num_vertices) if in_degree[v] == 0])
    result = []
    
    while queue:
        v = queue.popleft()
        result.append(v)
        
        for neighbor in graph.get(v, []):
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    if len(result) != num_vertices:
        return None  # Has cycle
    
    return result


# Contoh
# 0: Kalkulus, 1: Aljabar, 2: Statistik, 3: ML
graph = {
    0: [1, 2],    # Kalkulus → Aljabar, Statistik
    1: [2, 3],    # Aljabar → Statistik, ML
    2: [],        # Statistik
    3: []         # ML
}

print("Topological Sort (DFS):", topological_sort_dfs(graph))
print("Topological Sort (Kahn):", topological_sort_kahn(graph, 4))
# Output: [0, 1, 2, 3] atau urutan valid lainnya
```

---

## 5. Shortest Path Algorithms

### 5.1 Dijkstra's Algorithm

```
DIJKSTRA'S ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Single-source shortest path dengan bobot NON-NEGATIF        │
│                                                                         │
│  PRINSIP GREEDY:                                                       │
│  Selalu proses vertex dengan jarak terpendek yang belum diproses       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│         1                                                               │
│    A ─────► B                                                          │
│    │\      /│                                                          │
│   4│ \2  3/ │1                                                         │
│    │  \  /  │                                                          │
│    ▼   ▼▼   ▼                                                          │
│    C ─────► D                                                          │
│        1                                                                │
│                                                                         │
│  Dari A:                                                                │
│  Step 1: A=0 (source)                                                  │
│  Step 2: Process A → B=1, C=4                                          │
│  Step 3: Process B (min) → D=1+1=2                                     │
│  Step 4: Process D → C tidak update (4 < 2+1)                          │
│  Step 5: Process C → selesai                                           │
│                                                                         │
│  Hasil: A=0, B=1, C=4, D=2                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
import heapq

# DIJKSTRA'S ALGORITHM

def dijkstra(graph, start):
    """
    Single-source shortest path dengan Dijkstra
    graph: adjacency list {v: [(neighbor, weight), ...]}
    Return: distances dict dan parents untuk rekonstruksi
    """
    distances = {v: float('inf') for v in graph}
    distances[start] = 0
    parents = {v: None for v in graph}
    
    # Priority queue: (distance, vertex)
    pq = [(0, start)]
    visited = set()
    
    while pq:
        dist, u = heapq.heappop(pq)
        
        if u in visited:
            continue
        visited.add(u)
        
        for v, weight in graph[u]:
            if v not in visited:
                new_dist = dist + weight
                if new_dist < distances[v]:
                    distances[v] = new_dist
                    parents[v] = u
                    heapq.heappush(pq, (new_dist, v))
    
    return distances, parents


def reconstruct_path(parents, end):
    """Rekonstruksi path dari parents"""
    path = []
    current = end
    while current is not None:
        path.append(current)
        current = parents[current]
    return path[::-1]


# Contoh
graph = {
    'A': [('B', 1), ('C', 4)],
    'B': [('A', 1), ('C', 2), ('D', 5)],
    'C': [('A', 4), ('B', 2), ('D', 1)],
    'D': [('B', 5), ('C', 1)]
}

distances, parents = dijkstra(graph, 'A')
print("Distances from A:", distances)
print("Path A→D:", reconstruct_path(parents, 'D'))

# Kompleksitas: O((V + E) log V) dengan binary heap
```

### 5.2 Bellman-Ford Algorithm

```
BELLMAN-FORD ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Single-source shortest path dengan bobot BISA NEGATIF       │
│                                                                         │
│  KELEBIHAN:                                                             │
│  • Bisa handle negative weights                                        │
│  • Bisa detect negative cycle                                          │
│                                                                         │
│  KEKURANGAN:                                                            │
│  • Lebih lambat: O(VE) vs Dijkstra O((V+E) log V)                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRINSIP:                                                               │
│  • Relax semua edge sebanyak V-1 kali                                  │
│  • Setelah V-1 iterasi, jika masih bisa relax → negative cycle        │
│                                                                         │
│  RELAX:                                                                 │
│  if dist[u] + weight(u,v) < dist[v]:                                   │
│      dist[v] = dist[u] + weight(u,v)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
# BELLMAN-FORD ALGORITHM

def bellman_ford(vertices, edges, start):
    """
    Bellman-Ford untuk graph dengan negative weights
    vertices: list of vertices
    edges: list of (u, v, weight)
    Return: distances dict, atau None jika ada negative cycle
    """
    distances = {v: float('inf') for v in vertices}
    distances[start] = 0
    parents = {v: None for v in vertices}
    
    # Relax V-1 kali
    for _ in range(len(vertices) - 1):
        for u, v, weight in edges:
            if distances[u] + weight < distances[v]:
                distances[v] = distances[u] + weight
                parents[v] = u
    
    # Check negative cycle
    for u, v, weight in edges:
        if distances[u] + weight < distances[v]:
            return None, None  # Negative cycle detected!
    
    return distances, parents


# Contoh
vertices = ['A', 'B', 'C', 'D']
edges = [
    ('A', 'B', 1),
    ('A', 'C', 4),
    ('B', 'C', -2),  # Negative weight!
    ('B', 'D', 5),
    ('C', 'D', 1)
]

distances, parents = bellman_ford(vertices, edges, 'A')
if distances:
    print("Distances from A:", distances)
else:
    print("Negative cycle detected!")

# Kompleksitas: O(VE)
```

### 5.3 Floyd-Warshall Algorithm

```
FLOYD-WARSHALL ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: ALL-PAIRS shortest path                                      │
│  "Jarak terpendek antara SETIAP pasangan vertex"                       │
│                                                                         │
│  PRINSIP DP:                                                           │
│  dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])                │
│                                                                         │
│  "Apakah lewat k lebih pendek daripada langsung?"                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│       i ───────────────► j                                             │
│        \                /                                               │
│         \              /                                                │
│          \    k       /                                                 │
│           ▼   ↑      ╱                                                  │
│            ───┴─────╱                                                   │
│                                                                         │
│  Bandingkan: i→j langsung vs i→k→j                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
# FLOYD-WARSHALL ALGORITHM

def floyd_warshall(graph, n):
    """
    All-pairs shortest path
    graph: adjacency matrix (infinity untuk no edge)
    n: jumlah vertex
    """
    # Copy graph ke dist
    dist = [[float('inf')] * n for _ in range(n)]
    for i in range(n):
        dist[i][i] = 0
    for i in range(n):
        for j in range(n):
            if graph[i][j] != 0:
                dist[i][j] = graph[i][j]
    
    # DP: coba setiap k sebagai intermediate
    for k in range(n):
        for i in range(n):
            for j in range(n):
                if dist[i][k] + dist[k][j] < dist[i][j]:
                    dist[i][j] = dist[i][k] + dist[k][j]
    
    # Check negative cycle (diagonal < 0)
    for i in range(n):
        if dist[i][i] < 0:
            return None  # Negative cycle
    
    return dist


# Contoh
INF = float('inf')
graph = [
    [0, 3, INF, 5],
    [2, 0, INF, 4],
    [INF, 1, 0, INF],
    [INF, INF, 2, 0]
]

dist = floyd_warshall(graph, 4)
print("All-pairs shortest distances:")
for row in dist:
    print([x if x != INF else "∞" for x in row])

# Kompleksitas: O(V³)
```

### 5.4 Perbandingan Shortest Path

```
PERBANDINGAN ALGORITMA SHORTEST PATH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────┬─────────────┬───────────────┬─────────────────────┐  │
│  │ Algoritma    │ Kompleksitas│ Negative Edge │ Use Case            │  │
│  ├──────────────┼─────────────┼───────────────┼─────────────────────┤  │
│  │ BFS          │ O(V + E)    │ ✗             │ Unweighted graph    │  │
│  │ Dijkstra     │ O((V+E)logV)│ ✗             │ Non-negative weight │  │
│  │ Bellman-Ford │ O(VE)       │ ✓             │ Negative weights    │  │
│  │ Floyd-Warshall│ O(V³)      │ ✓             │ All-pairs           │  │
│  └──────────────┴─────────────┴───────────────┴─────────────────────┘  │
│                                                                         │
│  KAPAN GUNAKAN:                                                        │
│  • BFS: Graf tidak berbobot                                            │
│  • Dijkstra: Graf berbobot non-negatif, single source                  │
│  • Bellman-Ford: Ada edge negatif, atau perlu detect negative cycle    │
│  • Floyd-Warshall: Butuh semua pasangan, graf dense                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Strongly Connected Components

### 6.1 Konsep SCC

```
STRONGLY CONNECTED COMPONENTS (SCC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  SCC adalah subset vertex maksimal di directed graph dimana             │
│  setiap vertex reachable dari setiap vertex lain dalam subset          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  ┌───────────────┐     ┌───────────────┐                               │
│  │ ┌───┐   ┌───┐ │     │     ┌───┐     │                               │
│  │ │ A ├──►│ B │ │ ──► │     │ E │     │                               │
│  │ └─▲─┘   └─┬─┘ │     │     └─┬─┘     │                               │
│  │   │       │   │     │       │       │                               │
│  │   │       ▼   │     │       ▼       │                               │
│  │ ┌─┴─┐   ┌───┐ │     │     ┌───┐     │                               │
│  │ │ D │◄──┤ C │ │     │     │ F │     │                               │
│  │ └───┘   └───┘ │     │     └───┘     │                               │
│  └───────────────┘     └───────────────┘                               │
│       SCC 1                 SCC 2                                      │
│                                                                         │
│  SCC 1: {A, B, C, D} - semua saling reachable                         │
│  SCC 2: {E, F} - semua saling reachable                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  APLIKASI:                                                              │
│  • Simplifikasi graf (kondensasi)                                      │
│  • Analisis dependensi                                                 │
│  • 2-SAT problem                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Kosaraju's Algorithm

```python
# KOSARAJU'S ALGORITHM untuk SCC

def kosaraju_scc(graph):
    """
    Temukan semua SCC menggunakan Kosaraju's algorithm
    """
    vertices = list(graph.keys())
    
    # Step 1: DFS dan push ke stack berdasarkan finish time
    visited = set()
    stack = []
    
    def dfs1(v):
        visited.add(v)
        for neighbor in graph.get(v, []):
            if neighbor not in visited:
                dfs1(neighbor)
        stack.append(v)
    
    for v in vertices:
        if v not in visited:
            dfs1(v)
    
    # Step 2: Transpose graph
    transposed = {v: [] for v in vertices}
    for v in graph:
        for neighbor in graph[v]:
            transposed[neighbor].append(v)
    
    # Step 3: DFS pada transposed graph sesuai stack order
    visited = set()
    sccs = []
    
    def dfs2(v, component):
        visited.add(v)
        component.append(v)
        for neighbor in transposed.get(v, []):
            if neighbor not in visited:
                dfs2(neighbor, component)
    
    while stack:
        v = stack.pop()
        if v not in visited:
            component = []
            dfs2(v, component)
            sccs.append(component)
    
    return sccs


# Contoh
graph = {
    'A': ['B'],
    'B': ['C'],
    'C': ['A', 'D'],
    'D': ['E'],
    'E': ['F'],
    'F': ['D']
}

sccs = kosaraju_scc(graph)
print("Strongly Connected Components:")
for i, scc in enumerate(sccs):
    print(f"  SCC {i+1}: {scc}")

# Output:
# SCC 1: ['A', 'C', 'B']
# SCC 2: ['D', 'F', 'E']
```

---

## 7. Latihan

### Latihan 1: BFS & DFS
Diberikan graf berikut, lakukan BFS dan DFS dari vertex A:
```
A --- B --- E
|     |
C --- D --- F
```

### Latihan 2: Topological Sort
Urutkan task berikut (task dan dependensinya):
- D depends on B, C
- B depends on A
- C depends on A
- E depends on D

### Latihan 3: Shortest Path
Temukan shortest path dari S ke semua vertex:
```
S --1-- A --2-- C
|       |       |
2       3       1
|       |       |
B --1-- D --4-- T
```

---

## 8. Ringkasan

```
RINGKASAN GRAPH ALGORITHMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REPRESENTASI GRAF                                                     │
│  • Adjacency Matrix: O(V²) space, O(1) edge check                     │
│  • Adjacency List: O(V+E) space, O(degree) edge check                 │
│                                                                         │
│  TRAVERSAL                                                              │
│  ┌───────────┬────────────┬────────────────────────────────────────┐   │
│  │ Algorithm │ Struktur   │ Use Case                               │   │
│  ├───────────┼────────────┼────────────────────────────────────────┤   │
│  │ BFS       │ Queue      │ Shortest path (unweighted), level order│   │
│  │ DFS       │ Stack/Rec  │ Cycle detect, topo sort, all paths     │   │
│  └───────────┴────────────┴────────────────────────────────────────┘   │
│                                                                         │
│  SHORTEST PATH                                                         │
│  ┌──────────────┬─────────────┬────────────────────────────────────┐   │
│  │ Algorithm    │ Complexity  │ Use Case                           │   │
│  ├──────────────┼─────────────┼────────────────────────────────────┤   │
│  │ Dijkstra     │ O((V+E)logV)│ Non-negative weights               │   │
│  │ Bellman-Ford │ O(VE)       │ Negative weights, detect neg cycle │   │
│  │ Floyd-Warshall│ O(V³)      │ All-pairs shortest path            │   │
│  └──────────────┴─────────────┴────────────────────────────────────┘   │
│                                                                         │
│  TOPOLOGICAL SORT                                                      │
│  • DFS post-order (reverse)                                            │
│  • Kahn's algorithm (in-degree)                                        │
│  • Only for DAG                                                        │
│                                                                         │
│  SCC                                                                    │
│  • Kosaraju's: 2x DFS + transpose                                      │
│  • Tarjan's: Single DFS with low-link                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms" Chapters 22-25
2. Sedgewick, R. & Wayne, K. "Algorithms" Chapter 4
3. Kleinberg, J. & Tardos, E. "Algorithm Design" Chapters 3, 6
4. MIT OpenCourseWare - Graph Algorithms
5. GeeksforGeeks - Graph Algorithms
