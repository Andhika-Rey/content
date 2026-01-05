# Backtracking
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate to Advanced
**Keywords:** backtracking, recursion, pruning, constraint satisfaction, N-Queens, sudoku, permutation, combination, subset

---

## 1. Konsep Backtracking

### 1.1 Apa itu Backtracking?

Backtracking adalah teknik algoritmik untuk menyelesaikan masalah secara rekursif dengan mencoba membangun solusi secara bertahap dan membatalkan (backtrack) ketika menemui jalan buntu.

```
KONSEP BACKTRACKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  "Membangun solusi kandidat secara INCREMENTAL, dan MEMBUANG           │
│   kandidat yang tidak mungkin menjadi solusi valid"                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI: Labirin                                                       │
│                                                                         │
│  ┌─────────────────────────────┐                                       │
│  │ S ─┬─ ─ ─┬─ ─ ─┬─ ─ ─┐     │                                       │
│  │    │     │     │     │     │                                       │
│  │    ├─────┼─────┤     E     │                                       │
│  │    │     │     │           │                                       │
│  │    └─────┴─────┴───────────│                                       │
│  └─────────────────────────────┘                                       │
│                                                                         │
│  1. Mulai dari S                                                       │
│  2. Pilih jalan (kanan, bawah, dll)                                    │
│  3. Jika mentok (jalan buntu) → BACKTRACK                              │
│  4. Coba jalan lain                                                    │
│  5. Ulangi sampai menemukan E                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRINSIP:                                                               │
│  • Eksplorasi semua kemungkinan secara sistematis                      │
│  • Batalkan pilihan yang tidak valid (pruning)                         │
│  • Kembali dan coba alternatif lain                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Template Backtracking

```
TEMPLATE UMUM BACKTRACKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  function backtrack(state):                                            │
│      if is_goal(state):                                                │
│          record_solution(state)                                        │
│          return                                                         │
│                                                                         │
│      for each choice in get_choices(state):                            │
│          if is_valid(choice, state):           # Constraint check      │
│              make_choice(choice, state)        # Choose                │
│              backtrack(state)                  # Explore               │
│              undo_choice(choice, state)        # Unchoose (backtrack)  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN UTAMA:                                                       │
│                                                                         │
│  1. STATE                                                               │
│     Kondisi solusi saat ini (parsial)                                  │
│                                                                         │
│  2. CHOICES                                                             │
│     Pilihan-pilihan yang tersedia                                      │
│                                                                         │
│  3. CONSTRAINT                                                          │
│     Batasan yang harus dipenuhi                                        │
│                                                                         │
│  4. GOAL                                                                │
│     Kondisi solusi lengkap/valid                                       │
│                                                                         │
│  5. BACKTRACK                                                           │
│     Batalkan pilihan dan coba alternatif                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 State Space Tree

```
STATE SPACE TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Backtracking menjelajahi "State Space Tree" secara DFS                │
│                                                                         │
│  Contoh: Semua subset dari {1, 2, 3}                                   │
│                                                                         │
│                           []                                            │
│                    ┌──────┴──────┐                                     │
│               include 1?    exclude 1?                                  │
│                    │              │                                     │
│                   [1]            []                                     │
│              ┌────┴────┐    ┌────┴────┐                                │
│             [1,2]     [1]  [2]       []                                │
│           ┌───┴───┐ ┌───┴───┐ ┌───┴───┐ ┌───┴───┐                     │
│        [1,2,3][1,2][1,3][1] [2,3][2] [3] []                            │
│                                                                         │
│  Setiap node = state                                                   │
│  Setiap edge = choice                                                   │
│  Leaf node = complete solution atau dead-end                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRUNING: Memotong cabang yang tidak mungkin menghasilkan solusi       │
│                                                                         │
│                           ●                                             │
│                    ┌──────┴──────┐                                     │
│                    ●              ●                                     │
│              ┌─────┴─────┐        ✗  ← pruned (invalid)                │
│              ●           ●                                              │
│           ┌──┴──┐     ┌──┴──┐                                          │
│           ●     ✗     ✓     ●                                          │
│                       ↑                                                 │
│                   solution found                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Generasi Kombinatorik

### 2.1 Subsets (Power Set)

```python
# GENERATE ALL SUBSETS - Backtracking

def subsets(nums):
    """
    Generate semua subset dari nums
    Contoh: [1,2,3] → [[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]]
    """
    result = []
    
    def backtrack(start, current):
        # Setiap state adalah subset yang valid
        result.append(current[:])  # Copy current
        
        # Coba tambahkan setiap elemen dari index start
        for i in range(start, len(nums)):
            current.append(nums[i])     # Choose
            backtrack(i + 1, current)   # Explore
            current.pop()               # Unchoose (backtrack)
    
    backtrack(0, [])
    return result


# Alternatif: Iterasi bitmask
def subsets_bitmask(nums):
    """
    Generate subsets dengan bitmask
    """
    result = []
    n = len(nums)
    
    for mask in range(1 << n):  # 0 to 2^n - 1
        subset = []
        for i in range(n):
            if mask & (1 << i):
                subset.append(nums[i])
        result.append(subset)
    
    return result


# Contoh
print(subsets([1, 2, 3]))
# [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
```

### 2.2 Permutations

```python
# GENERATE ALL PERMUTATIONS - Backtracking

def permutations(nums):
    """
    Generate semua permutasi dari nums
    Contoh: [1,2,3] → [[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]
    """
    result = []
    
    def backtrack(current, remaining):
        if not remaining:
            result.append(current[:])
            return
        
        for i in range(len(remaining)):
            # Choose: ambil elemen ke-i
            current.append(remaining[i])
            new_remaining = remaining[:i] + remaining[i+1:]
            
            # Explore
            backtrack(current, new_remaining)
            
            # Unchoose
            current.pop()
    
    backtrack([], nums)
    return result


# Alternatif: In-place swap
def permutations_swap(nums):
    """
    Permutasi dengan swap in-place
    """
    result = []
    
    def backtrack(start):
        if start == len(nums):
            result.append(nums[:])
            return
        
        for i in range(start, len(nums)):
            nums[start], nums[i] = nums[i], nums[start]  # Swap
            backtrack(start + 1)
            nums[start], nums[i] = nums[i], nums[start]  # Swap back
    
    backtrack(0)
    return result


# Contoh
print(permutations([1, 2, 3]))
# [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

### 2.3 Combinations

```python
# GENERATE ALL COMBINATIONS - Backtracking

def combinations(n, k):
    """
    Generate semua kombinasi k elemen dari 1..n
    Contoh: n=4, k=2 → [[1,2], [1,3], [1,4], [2,3], [2,4], [3,4]]
    """
    result = []
    
    def backtrack(start, current):
        if len(current) == k:
            result.append(current[:])
            return
        
        # Pruning: cek apakah masih cukup elemen tersisa
        remaining = (n - start + 1)
        needed = k - len(current)
        if remaining < needed:
            return  # Tidak mungkin menghasilkan solusi
        
        for i in range(start, n + 1):
            current.append(i)
            backtrack(i + 1, current)
            current.pop()
    
    backtrack(1, [])
    return result


# Combination Sum: elemen boleh dipakai berulang
def combination_sum(candidates, target):
    """
    Temukan kombinasi yang jumlahnya = target
    Elemen boleh dipakai ulang
    """
    result = []
    
    def backtrack(start, current, remaining):
        if remaining == 0:
            result.append(current[:])
            return
        if remaining < 0:
            return
        
        for i in range(start, len(candidates)):
            current.append(candidates[i])
            # i (bukan i+1) karena boleh pakai ulang
            backtrack(i, current, remaining - candidates[i])
            current.pop()
    
    backtrack(0, [], target)
    return result


# Contoh
print(combinations(4, 2))
# [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]

print(combination_sum([2, 3, 6, 7], 7))
# [[2, 2, 3], [7]]
```

---

## 3. N-Queens Problem

### 3.1 Deskripsi Masalah

```
N-QUEENS PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Tempatkan N ratu di papan catur N×N sehingga tidak ada                │
│  dua ratu yang saling serang (baris, kolom, atau diagonal sama)        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: 4-Queens                                                       │
│                                                                         │
│  Solusi 1:           Solusi 2:                                         │
│  ┌───┬───┬───┬───┐   ┌───┬───┬───┬───┐                                │
│  │   │ Q │   │   │   │   │   │ Q │   │                                │
│  ├───┼───┼───┼───┤   ├───┼───┼───┼───┤                                │
│  │   │   │   │ Q │   │ Q │   │   │   │                                │
│  ├───┼───┼───┼───┤   ├───┼───┼───┼───┤                                │
│  │ Q │   │   │   │   │   │   │   │ Q │                                │
│  ├───┼───┼───┼───┤   ├───┼───┼───┼───┤                                │
│  │   │   │ Q │   │   │   │ Q │   │   │                                │
│  └───┴───┴───┴───┘   └───┴───┴───┴───┘                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ATURAN SERANGAN:                                                       │
│                                                                         │
│      ↖   ↑   ↗                                                         │
│        \ │ /                                                            │
│  ← ─ ─ ─ Q ─ ─ ─ →   Ratu menyerang di:                                │
│        / │ \         • Horizontal (baris sama)                         │
│      ↙   ↓   ↘       • Vertikal (kolom sama)                          │
│                      • Diagonal (|row1-row2| = |col1-col2|)            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Implementasi

```python
# N-QUEENS - Backtracking Solution

def solve_n_queens(n):
    """
    Temukan semua solusi N-Queens
    Return: list of solutions, setiap solusi adalah list posisi kolom
    """
    solutions = []
    
    def is_safe(queens, row, col):
        """
        Cek apakah aman menempatkan ratu di (row, col)
        queens[i] = kolom ratu di baris i
        """
        for r in range(row):
            c = queens[r]
            # Cek kolom sama
            if c == col:
                return False
            # Cek diagonal (|row diff| == |col diff|)
            if abs(r - row) == abs(c - col):
                return False
        return True
    
    def backtrack(row, queens):
        if row == n:
            solutions.append(queens[:])
            return
        
        for col in range(n):
            if is_safe(queens, row, col):
                queens.append(col)
                backtrack(row + 1, queens)
                queens.pop()
    
    backtrack(0, [])
    return solutions


def print_board(solution, n):
    """Print papan catur dari solusi"""
    for col in solution:
        row = ['.' for _ in range(n)]
        row[col] = 'Q'
        print(' '.join(row))
    print()


# Optimasi dengan set untuk tracking
def solve_n_queens_optimized(n):
    """
    Versi optimasi dengan set untuk O(1) constraint check
    """
    solutions = []
    cols = set()        # Kolom yang sudah dipakai
    diag1 = set()       # Diagonal /  (row + col)
    diag2 = set()       # Diagonal \  (row - col)
    
    def backtrack(row, queens):
        if row == n:
            solutions.append(queens[:])
            return
        
        for col in range(n):
            if col in cols or (row + col) in diag1 or (row - col) in diag2:
                continue
            
            # Choose
            queens.append(col)
            cols.add(col)
            diag1.add(row + col)
            diag2.add(row - col)
            
            # Explore
            backtrack(row + 1, queens)
            
            # Unchoose
            queens.pop()
            cols.remove(col)
            diag1.remove(row + col)
            diag2.remove(row - col)
    
    backtrack(0, [])
    return solutions


# Contoh
n = 4
solutions = solve_n_queens_optimized(n)
print(f"Jumlah solusi {n}-Queens: {len(solutions)}")
for i, sol in enumerate(solutions):
    print(f"Solusi {i+1}: {sol}")
    print_board(sol, n)

# Output:
# Jumlah solusi 4-Queens: 2
# Solusi 1: [1, 3, 0, 2]
# . Q . .
# . . . Q
# Q . . .
# . . Q .
```

---

## 4. Sudoku Solver

### 4.1 Deskripsi dan Implementasi

```python
# SUDOKU SOLVER - Backtracking

def solve_sudoku(board):
    """
    Selesaikan Sudoku 9x9
    board: list 9x9, 0 = sel kosong
    Modifikasi board in-place
    Return True jika berhasil
    """
    
    def is_valid(board, row, col, num):
        """Cek apakah num valid di posisi (row, col)"""
        # Cek baris
        if num in board[row]:
            return False
        
        # Cek kolom
        for r in range(9):
            if board[r][col] == num:
                return False
        
        # Cek kotak 3x3
        box_row, box_col = 3 * (row // 3), 3 * (col // 3)
        for r in range(box_row, box_row + 3):
            for c in range(box_col, box_col + 3):
                if board[r][c] == num:
                    return False
        
        return True
    
    def find_empty(board):
        """Cari sel kosong pertama"""
        for r in range(9):
            for c in range(9):
                if board[r][c] == 0:
                    return (r, c)
        return None
    
    def backtrack():
        empty = find_empty(board)
        if not empty:
            return True  # Sudah terisi semua
        
        row, col = empty
        
        for num in range(1, 10):
            if is_valid(board, row, col, num):
                board[row][col] = num  # Choose
                
                if backtrack():        # Explore
                    return True
                
                board[row][col] = 0    # Unchoose
        
        return False  # Tidak ada solusi dari state ini
    
    return backtrack()


def print_sudoku(board):
    for i, row in enumerate(board):
        if i % 3 == 0 and i != 0:
            print("-" * 21)
        row_str = ""
        for j, num in enumerate(row):
            if j % 3 == 0 and j != 0:
                row_str += " | "
            row_str += f" {num}" if num != 0 else " ."
        print(row_str)


# Contoh
board = [
    [5, 3, 0, 0, 7, 0, 0, 0, 0],
    [6, 0, 0, 1, 9, 5, 0, 0, 0],
    [0, 9, 8, 0, 0, 0, 0, 6, 0],
    [8, 0, 0, 0, 6, 0, 0, 0, 3],
    [4, 0, 0, 8, 0, 3, 0, 0, 1],
    [7, 0, 0, 0, 2, 0, 0, 0, 6],
    [0, 6, 0, 0, 0, 0, 2, 8, 0],
    [0, 0, 0, 4, 1, 9, 0, 0, 5],
    [0, 0, 0, 0, 8, 0, 0, 7, 9]
]

print("Sebelum:")
print_sudoku(board)

if solve_sudoku(board):
    print("\nSesudah:")
    print_sudoku(board)
else:
    print("Tidak ada solusi!")
```

---

## 5. Maze Solving

### 5.1 Implementasi

```python
# MAZE SOLVING - Backtracking

def solve_maze(maze):
    """
    Temukan path dari (0,0) ke (n-1, m-1)
    maze: 2D grid, 0 = jalan, 1 = tembok
    Return: path sebagai list koordinat
    """
    if not maze or maze[0][0] == 1:
        return []
    
    rows, cols = len(maze), len(maze[0])
    
    def backtrack(r, c, path, visited):
        # Goal: sampai di pojok kanan bawah
        if r == rows - 1 and c == cols - 1:
            return path + [(r, c)]
        
        # Mark visited
        visited.add((r, c))
        path.append((r, c))
        
        # Coba 4 arah: bawah, kanan, atas, kiri
        directions = [(1, 0), (0, 1), (-1, 0), (0, -1)]
        
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            
            # Cek valid dan belum dikunjungi
            if (0 <= nr < rows and 0 <= nc < cols and 
                maze[nr][nc] == 0 and (nr, nc) not in visited):
                
                result = backtrack(nr, nc, path, visited)
                if result:
                    return result
        
        # Backtrack
        path.pop()
        return []
    
    return backtrack(0, 0, [], set())


def print_maze_solution(maze, path):
    """Visualisasi maze dengan path"""
    path_set = set(path)
    for i, row in enumerate(maze):
        line = ""
        for j, cell in enumerate(row):
            if (i, j) in path_set:
                line += " * "
            elif cell == 1:
                line += " # "
            else:
                line += " . "
        print(line)


# Contoh
maze = [
    [0, 1, 0, 0, 0],
    [0, 1, 0, 1, 0],
    [0, 0, 0, 1, 0],
    [1, 1, 0, 0, 0],
    [0, 0, 0, 1, 0]
]

path = solve_maze(maze)
if path:
    print(f"Path ditemukan: {path}")
    print_maze_solution(maze, path)
else:
    print("Tidak ada jalan!")

# Output:
# Path ditemukan: [(0,0), (1,0), (2,0), (2,1), (2,2), (3,2), (3,3), (3,4), (4,4)]
```

---

## 6. Word Search

### 6.1 Implementasi

```python
# WORD SEARCH - Backtracking

def word_search(board, word):
    """
    Cari apakah word ada di board (horizontal/vertikal, connected)
    """
    if not board or not word:
        return False
    
    rows, cols = len(board), len(board[0])
    
    def backtrack(r, c, index, visited):
        if index == len(word):
            return True
        
        # Boundary check
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            (r, c) in visited or board[r][c] != word[index]):
            return False
        
        # Choose
        visited.add((r, c))
        
        # Explore 4 arah
        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            if backtrack(r + dr, c + dc, index + 1, visited):
                return True
        
        # Unchoose
        visited.remove((r, c))
        return False
    
    # Coba mulai dari setiap sel
    for r in range(rows):
        for c in range(cols):
            if board[r][c] == word[0]:
                if backtrack(r, c, 0, set()):
                    return True
    
    return False


# Contoh
board = [
    ['A', 'B', 'C', 'E'],
    ['S', 'F', 'C', 'S'],
    ['A', 'D', 'E', 'E']
]

print(word_search(board, "ABCCED"))  # True
print(word_search(board, "SEE"))     # True
print(word_search(board, "ABCB"))    # False (tidak boleh reuse)
```

---

## 7. Graph Coloring

### 7.1 M-Coloring Problem

```python
# GRAPH COLORING - Backtracking

def graph_coloring(graph, m):
    """
    Cek apakah graph bisa diwarnai dengan m warna
    sehingga tidak ada dua vertex adjacent yang sama warna
    graph: adjacency list
    """
    vertices = list(graph.keys())
    n = len(vertices)
    colors = [0] * n  # 0 = belum diwarnai
    
    def is_safe(vertex_idx, color):
        """Cek apakah color valid untuk vertex"""
        vertex = vertices[vertex_idx]
        for neighbor in graph[vertex]:
            neighbor_idx = vertices.index(neighbor)
            if colors[neighbor_idx] == color:
                return False
        return True
    
    def backtrack(vertex_idx):
        if vertex_idx == n:
            return True  # Semua vertex sudah diwarnai
        
        for color in range(1, m + 1):
            if is_safe(vertex_idx, color):
                colors[vertex_idx] = color
                
                if backtrack(vertex_idx + 1):
                    return True
                
                colors[vertex_idx] = 0
        
        return False
    
    if backtrack(0):
        return dict(zip(vertices, colors))
    return None


# Contoh
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'C', 'D'],
    'C': ['A', 'B', 'D'],
    'D': ['B', 'C']
}

result = graph_coloring(graph, 3)
if result:
    print(f"Coloring: {result}")
else:
    print("Tidak bisa diwarnai dengan warna tersebut")

# Output: Coloring: {'A': 1, 'B': 2, 'C': 3, 'D': 1}
```

---

## 8. Optimasi dan Pruning

### 8.1 Teknik Pruning

```
TEKNIK OPTIMASI BACKTRACKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CONSTRAINT PROPAGATION                                             │
│  ───────────────────────────                                           │
│  Kurangi domain pilihan sebelum backtrack                              │
│                                                                         │
│  Contoh Sudoku:                                                         │
│  Sebelum: Coba 1-9                                                     │
│  Sesudah: Hitung nilai yang masih valid, coba yang itu saja            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. VARIABLE ORDERING (MRV - Minimum Remaining Values)                 │
│  ─────────────────────────────────────────────────────────             │
│  Pilih variable dengan domain terkecil terlebih dahulu                 │
│                                                                         │
│  Contoh Sudoku:                                                         │
│  Sel dengan paling sedikit kandidat diproses duluan                    │
│  → Deteksi konflik lebih awal                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. VALUE ORDERING (LCV - Least Constraining Value)                    │
│  ──────────────────────────────────────────────────────                │
│  Pilih nilai yang membatasi paling sedikit pilihan tetangga            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. EARLY TERMINATION                                                  │
│  ──────────────────────                                                │
│  Berhenti segera jika ketahuan tidak mungkin sukses                    │
│                                                                         │
│  if not is_valid_partial(state):                                       │
│      return  # Pruning                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. SYMMETRY BREAKING                                                  │
│  ─────────────────────                                                 │
│  Hindari eksplorasi solusi yang simetris                               │
│                                                                         │
│  Contoh N-Queens:                                                       │
│  Ratu pertama hanya di setengah papan (kiri)                           │
│  (solusi mirror bisa digenerate dari solusi)                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Contoh dengan Pruning

```python
# SUBSET SUM dengan Pruning

def subset_sum_optimized(nums, target):
    """
    Temukan subset yang jumlahnya = target
    Dengan pruning untuk efisiensi
    """
    nums.sort()  # Sort untuk pruning yang lebih baik
    result = []
    
    def backtrack(start, current, current_sum):
        if current_sum == target:
            result.append(current[:])
            return
        
        for i in range(start, len(nums)):
            # Pruning 1: Skip jika melebihi target
            if current_sum + nums[i] > target:
                break  # Karena sorted, elemen selanjutnya juga > target
            
            # Pruning 2: Skip duplikat
            if i > start and nums[i] == nums[i - 1]:
                continue
            
            current.append(nums[i])
            backtrack(i + 1, current, current_sum + nums[i])
            current.pop()
    
    backtrack(0, [], 0)
    return result


# Contoh
nums = [2, 3, 6, 7, 2, 5]
target = 7
print(subset_sum_optimized(nums, target))
# [[2, 5], [7]]
```

---

## 9. Latihan

### Latihan 1: Palindrome Partitioning
Partisi string sehingga setiap bagian adalah palindrome.
Contoh: "aab" → [["a","a","b"], ["aa","b"]]

### Latihan 2: Letter Combinations
Diberikan string digit 2-9, generate semua kombinasi huruf.
(seperti keypad HP: 2="abc", 3="def", dll)

### Latihan 3: Restore IP Addresses
Diberikan string digit, kembalikan semua alamat IP valid.
Contoh: "25525511135" → ["255.255.11.135", "255.255.111.35"]

---

## 10. Ringkasan

```
RINGKASAN BACKTRACKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP UTAMA                                                          │
│  • Eksplorasi sistematis state space                                   │
│  • Choose → Explore → Unchoose                                         │
│  • Pruning untuk efisiensi                                             │
│                                                                         │
│  TEMPLATE                                                               │
│  function backtrack(state):                                            │
│      if is_goal(state): record_solution()                              │
│      for choice in choices:                                            │
│          if valid(choice):                                             │
│              make(choice) → backtrack() → undo(choice)                 │
│                                                                         │
│  MASALAH KLASIK                                                        │
│  ┌────────────────────┬─────────────────────────────────────────────┐ │
│  │ Problem            │ Constraint                                  │ │
│  ├────────────────────┼─────────────────────────────────────────────┤ │
│  │ Subsets            │ Include/exclude each element                │ │
│  │ Permutations       │ Use each element exactly once               │ │
│  │ Combinations       │ Choose k from n                             │ │
│  │ N-Queens           │ No attack horizontal/vertical/diagonal      │ │
│  │ Sudoku             │ 1-9 unique in row/col/box                   │ │
│  │ Graph Coloring     │ No adjacent vertices same color             │ │
│  └────────────────────┴─────────────────────────────────────────────┘ │
│                                                                         │
│  OPTIMASI                                                               │
│  • Constraint propagation                                               │
│  • Variable ordering (MRV)                                             │
│  • Value ordering (LCV)                                                │
│  • Symmetry breaking                                                    │
│  • Early termination                                                   │
│                                                                         │
│  KOMPLEKSITAS                                                           │
│  • Worst case: Eksponensial O(b^d) atau O(n!)                         │
│  • Pruning dapat mengurangi signifikan                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms"
2. Skiena, S. "The Algorithm Design Manual" Chapter 7
3. LeetCode - Backtracking Problems
4. MIT OpenCourseWare - Search Algorithms
5. GeeksforGeeks - Backtracking
