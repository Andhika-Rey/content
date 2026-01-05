# Dynamic Programming
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate to Advanced
**Keywords:** dynamic programming, memoization, tabulation, overlapping subproblems, optimal substructure, fibonacci, knapsack, LCS, LIS

---

## 1. Konsep Dynamic Programming

### 1.1 Apa itu Dynamic Programming?

Dynamic Programming (DP) adalah teknik desain algoritma yang memecahkan masalah dengan membagi menjadi sub-masalah yang lebih kecil, menyimpan hasilnya, dan menghindari perhitungan ulang.

```
DYNAMIC PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  "Memecahkan masalah kompleks dengan memecahnya menjadi sub-masalah    │
│   yang lebih sederhana dan MENYIMPAN hasilnya untuk menghindari        │
│   perhitungan yang BERULANG"                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI: Mengingat Hasil Perkalian                                    │
│                                                                         │
│  Pertama kali: 7 × 8 = ? (hitung)                                      │
│  Kedua kali:   7 × 8 = 56 (ingat, tidak hitung lagi!)                  │
│                                                                         │
│  DP = "Jangan hitung hal yang sama dua kali"                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NAMA "DYNAMIC PROGRAMMING":                                           │
│  • Diciptakan oleh Richard Bellman (1950s)                             │
│  • "Dynamic" dipilih agar terdengar keren (seriously!)                 │
│  • "Programming" = planning/optimization, bukan coding                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Dua Syarat DP

```
SYARAT DYNAMIC PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. OVERLAPPING SUBPROBLEMS                                            │
│  ────────────────────────────                                          │
│  Sub-masalah yang sama muncul BERULANG kali                            │
│                                                                         │
│  Contoh: Fibonacci                                                      │
│                                                                         │
│                     fib(5)                                              │
│                    /      \                                             │
│               fib(4)      fib(3)    ← fib(3) dihitung di sini         │
│              /     \      /    \                                        │
│          fib(3)  fib(2) fib(2) fib(1) ← fib(2) muncul 2x              │
│          /   \                                                          │
│      fib(2) fib(1)  ← fib(2) lagi!                                    │
│                                                                         │
│  fib(3) dihitung 2 kali, fib(2) dihitung 3 kali!                       │
│  → DP menyimpan hasil agar tidak hitung ulang                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. OPTIMAL SUBSTRUCTURE                                               │
│  ─────────────────────────                                             │
│  Solusi optimal dapat dibangun dari solusi optimal sub-masalahnya      │
│                                                                         │
│  Contoh: Shortest Path                                                  │
│                                                                         │
│  Jika jalur terpendek A → C melewati B:                                │
│  A ──► B ──► C                                                         │
│                                                                         │
│  Maka jalur A → B HARUS jalur terpendek ke B                          │
│  Dan jalur B → C HARUS jalur terpendek dari B                          │
│                                                                         │
│  optimal(A→C) = optimal(A→B) + optimal(B→C)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Dua Pendekatan DP

```
PENDEKATAN DYNAMIC PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TOP-DOWN dengan MEMOIZATION                                        │
│  ───────────────────────────────                                       │
│  • Mulai dari masalah besar                                            │
│  • Pecah secara rekursif                                               │
│  • SIMPAN hasil dalam cache (memo)                                     │
│  • Jika sudah pernah dihitung, ambil dari cache                        │
│                                                                         │
│  Karakteristik:                                                         │
│  ✓ Natural, mirip recursive biasa                                      │
│  ✓ Hanya hitung subproblem yang dibutuhkan                            │
│  ✗ Overhead rekursi (call stack)                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. BOTTOM-UP dengan TABULATION                                        │
│  ───────────────────────────────                                       │
│  • Mulai dari kasus terkecil (base case)                               │
│  • Bangun solusi secara iteratif                                       │
│  • SIMPAN hasil dalam tabel (array)                                    │
│  • Solusi masalah besar = kombinasi solusi kecil                       │
│                                                                         │
│  Karakteristik:                                                         │
│  ✓ Tidak ada overhead rekursi                                          │
│  ✓ Lebih efisien memory (kadang bisa dioptimasi)                       │
│  ✗ Perlu identifikasi urutan perhitungan                              │
│  ✗ Mungkin hitung subproblem yang tidak perlu                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│  TOP-DOWN:     BOTTOM-UP:                                              │
│    [5]           [1] ← start                                           │
│    / \            ↓                                                     │
│  [4] [3]         [2]                                                   │
│  / \ / \          ↓                                                     │
│ [3][2][2][1]     [3]                                                   │
│  ↓               ↓                                                     │
│ start           [4]                                                    │
│                  ↓                                                     │
│                 [5] ← answer                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Fibonacci - Pengantar DP

### 2.1 Naive Recursive (Tanpa DP)

```python
# FIBONACCI - Naive Recursive (LAMBAT!)

def fib_naive(n):
    """
    Hitung Fibonacci ke-n secara rekursif
    MASALAH: Menghitung subproblem yang sama berkali-kali!
    """
    if n <= 1:
        return n
    return fib_naive(n - 1) + fib_naive(n - 2)


# Trace untuk fib(5):
# fib(5) = fib(4) + fib(3)
#        = (fib(3) + fib(2)) + (fib(2) + fib(1))
#        = ((fib(2) + fib(1)) + (fib(1) + fib(0))) + ...
# dan seterusnya...

# fib(3) dihitung 2 kali
# fib(2) dihitung 3 kali
# fib(1) dihitung 5 kali!

# Kompleksitas: O(2^n) - EKSPONENSIAL!
# Untuk n=50, butuh SANGAT lama
```

### 2.2 Top-Down dengan Memoization

```python
# FIBONACCI - Top-Down Memoization

def fib_memo(n, memo=None):
    """
    Fibonacci dengan memoization
    Simpan hasil yang sudah dihitung
    """
    if memo is None:
        memo = {}
    
    # Base case
    if n <= 1:
        return n
    
    # Cek apakah sudah pernah dihitung
    if n in memo:
        return memo[n]
    
    # Hitung dan simpan
    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]


# Dengan Python decorator (lebih elegan)
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_cached(n):
    if n <= 1:
        return n
    return fib_cached(n - 1) + fib_cached(n - 2)


# Kompleksitas: O(n) waktu, O(n) space
# Sekarang fib(50) sangat cepat!
print(fib_memo(50))  # 12586269025
```

### 2.3 Bottom-Up dengan Tabulation

```python
# FIBONACCI - Bottom-Up Tabulation

def fib_tab(n):
    """
    Fibonacci dengan tabulation (iteratif)
    Bangun dari base case ke atas
    """
    if n <= 1:
        return n
    
    # Tabel untuk menyimpan hasil
    dp = [0] * (n + 1)
    dp[0] = 0
    dp[1] = 1
    
    # Bangun dari bawah
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    
    return dp[n]


# OPTIMISASI SPACE: Kita hanya butuh 2 nilai sebelumnya!
def fib_optimized(n):
    """
    Fibonacci dengan O(1) space
    """
    if n <= 1:
        return n
    
    prev2, prev1 = 0, 1
    
    for i in range(2, n + 1):
        current = prev1 + prev2
        prev2 = prev1
        prev1 = current
    
    return prev1


# Kompleksitas: O(n) waktu, O(1) space
print(fib_optimized(50))  # 12586269025
```

### 2.4 Perbandingan

```
PERBANDINGAN PENDEKATAN FIBONACCI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────┬──────────────┬────────────┬──────────────────┐ │
│  │ Pendekatan         │ Time         │ Space      │ Karakteristik    │ │
│  ├────────────────────┼──────────────┼────────────┼──────────────────┤ │
│  │ Naive Recursive    │ O(2^n)       │ O(n)       │ Lambat, stack    │ │
│  │ Top-Down Memo      │ O(n)         │ O(n)       │ Cache + stack    │ │
│  │ Bottom-Up Tab      │ O(n)         │ O(n)       │ Tabel array      │ │
│  │ Bottom-Up Optimized│ O(n)         │ O(1)       │ Hanya 2 variabel │ │
│  └────────────────────┴──────────────┴────────────┴──────────────────┘ │
│                                                                         │
│  WAKTU AKTUAL untuk n = 40:                                            │
│  • Naive Recursive: ~1 menit                                           │
│  • DP approaches:  < 0.001 detik                                       │
│                                                                         │
│  Speedup: 60.000x lebih cepat!                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. 0/1 Knapsack Problem

### 3.1 Deskripsi Masalah

```
0/1 KNAPSACK PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan:                                                             │
│  - Kapasitas knapsack = W                                              │
│  - n item dengan berat w[i] dan nilai v[i]                             │
│  - Setiap item hanya boleh diambil SEKALI (0/1)                        │
│                                                                         │
│  Tujuan: Maksimalkan total nilai dengan total berat ≤ W               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  Kapasitas = 7                                                          │
│                                                                         │
│  ┌──────┬────────┬───────┐                                             │
│  │ Item │ Berat  │ Nilai │                                             │
│  ├──────┼────────┼───────┤                                             │
│  │  1   │   1    │   1   │                                             │
│  │  2   │   3    │   4   │                                             │
│  │  3   │   4    │   5   │                                             │
│  │  4   │   5    │   7   │                                             │
│  └──────┴────────┴───────┘                                             │
│                                                                         │
│  SOLUSI OPTIMAL:                                                        │
│  Ambil item 2 (berat 3, nilai 4) + item 3 (berat 4, nilai 5)           │
│  Total berat = 7, Total nilai = 9                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA DP?                                                           │
│  • Greedy tidak optimal (sudah dibuktikan sebelumnya)                  │
│  • Brute force O(2^n) - terlalu lambat                                 │
│  • DP: Overlapping subproblems + Optimal substructure ✓                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Formulasi DP

```
FORMULASI DP UNTUK 0/1 KNAPSACK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STATE:                                                                 │
│  dp[i][w] = Nilai maksimum dengan i item pertama dan kapasitas w       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RECURRENCE RELATION:                                                   │
│                                                                         │
│  Untuk setiap item i, ada 2 pilihan:                                   │
│                                                                         │
│  1. TIDAK ambil item i:                                                │
│     dp[i][w] = dp[i-1][w]                                              │
│     (hanya gunakan i-1 item sebelumnya)                                │
│                                                                         │
│  2. AMBIL item i (jika berat cukup):                                   │
│     dp[i][w] = dp[i-1][w - weight[i]] + value[i]                       │
│     (gunakan i-1 item dengan sisa kapasitas + nilai item i)            │
│                                                                         │
│  Pilih yang MAKSIMUM:                                                   │
│                                                                         │
│  dp[i][w] = max(                                                        │
│      dp[i-1][w],                        // tidak ambil                 │
│      dp[i-1][w-weight[i]] + value[i]    // ambil (jika w >= weight[i]) │
│  )                                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BASE CASE:                                                             │
│  dp[0][w] = 0 untuk semua w (tidak ada item)                           │
│  dp[i][0] = 0 untuk semua i (tidak ada kapasitas)                      │
│                                                                         │
│  ANSWER:                                                                │
│  dp[n][W] = nilai maksimum dengan n item dan kapasitas W               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Implementasi

```python
# 0/1 KNAPSACK - Bottom-Up DP

def knapsack_01(capacity, weights, values):
    """
    Solve 0/1 Knapsack dengan DP
    """
    n = len(weights)
    
    # dp[i][w] = max value dengan i item pertama dan kapasitas w
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    
    # Fill tabel
    for i in range(1, n + 1):
        weight = weights[i - 1]
        value = values[i - 1]
        
        for w in range(capacity + 1):
            # Tidak ambil item i
            dp[i][w] = dp[i - 1][w]
            
            # Ambil item i (jika kapasitas cukup)
            if w >= weight:
                dp[i][w] = max(dp[i][w], dp[i - 1][w - weight] + value)
    
    return dp[n][capacity]


# Rekonstruksi item yang dipilih
def knapsack_items(capacity, weights, values):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            dp[i][w] = dp[i - 1][w]
            if w >= weights[i - 1]:
                dp[i][w] = max(dp[i][w], dp[i - 1][w - weights[i - 1]] + values[i - 1])
    
    # Backtrack untuk menemukan item
    selected = []
    w = capacity
    for i in range(n, 0, -1):
        if dp[i][w] != dp[i - 1][w]:
            selected.append(i - 1)  # Item i-1 dipilih
            w -= weights[i - 1]
    
    return dp[n][capacity], selected[::-1]


# Contoh
weights = [1, 3, 4, 5]
values = [1, 4, 5, 7]
capacity = 7

max_value, items = knapsack_items(capacity, weights, values)
print(f"Nilai maksimum: {max_value}")
print(f"Item dipilih: {items}")
print(f"Berat: {sum(weights[i] for i in items)}")

# Output:
# Nilai maksimum: 9
# Item dipilih: [1, 2]  (item index 1 dan 2)
# Berat: 7
```

### 3.4 Visualisasi Tabel DP

```
TABEL DP UNTUK KNAPSACK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Items: weight=[1,3,4,5], value=[1,4,5,7], Capacity=7                  │
│                                                                         │
│  ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐               │
│  │     │ w=0 │ w=1 │ w=2 │ w=3 │ w=4 │ w=5 │ w=6 │ w=7 │               │
│  ├─────┼─────┼─────┼─────┼─────┼─────┼─────┼─────┼─────┤               │
│  │ i=0 │  0  │  0  │  0  │  0  │  0  │  0  │  0  │  0  │               │
│  │ i=1 │  0  │  1  │  1  │  1  │  1  │  1  │  1  │  1  │               │
│  │ i=2 │  0  │  1  │  1  │  4  │  5  │  5  │  5  │  5  │               │
│  │ i=3 │  0  │  1  │  1  │  4  │  5  │  6  │  6  │  9★ │               │
│  │ i=4 │  0  │  1  │  1  │  4  │  5  │  7  │  8  │  9★ │               │
│  └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘               │
│                                                                         │
│  BACKTRACK dari dp[4][7] = 9:                                          │
│  • dp[4][7] = 9 = dp[3][7] → item 4 tidak dipilih                      │
│  • dp[3][7] = 9 ≠ dp[2][7] = 5 → item 3 DIPILIH                       │
│    w = 7 - 4 = 3                                                        │
│  • dp[2][3] = 4 ≠ dp[1][3] = 1 → item 2 DIPILIH                       │
│    w = 3 - 3 = 0                                                        │
│                                                                         │
│  Selected: Item 2 dan Item 3                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.5 Space Optimization

```python
# KNAPSACK dengan O(W) space

def knapsack_optimized(capacity, weights, values):
    """
    Space-optimized 0/1 Knapsack
    Hanya menggunakan 1D array
    """
    n = len(weights)
    dp = [0] * (capacity + 1)
    
    for i in range(n):
        # PENTING: Iterasi dari KANAN ke KIRI
        # Agar tidak menggunakan nilai yang sudah di-update
        for w in range(capacity, weights[i] - 1, -1):
            dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    
    return dp[capacity]


# Kompleksitas: O(nW) waktu, O(W) space
```

---

## 4. Longest Common Subsequence (LCS)

### 4.1 Deskripsi Masalah

```
LONGEST COMMON SUBSEQUENCE (LCS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan 2 string, temukan subsequence TERPANJANG yang ada           │
│  di kedua string                                                        │
│                                                                         │
│  Subsequence ≠ Substring                                               │
│  Subsequence: karakter tidak harus berurutan langsung                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  X = "ABCDGH"                                                           │
│  Y = "AEDFHR"                                                           │
│                                                                         │
│  LCS = "ADH" (panjang 3)                                               │
│                                                                         │
│  A B C D G H                                                            │
│  ↓     ↓   ↓                                                           │
│  A E D F H R                                                            │
│  ↓   ↓   ↓                                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH LAIN:                                                          │
│  X = "AGGTAB"                                                           │
│  Y = "GXTXAYB"                                                          │
│                                                                         │
│  LCS = "GTAB" (panjang 4)                                              │
│                                                                         │
│  APLIKASI:                                                              │
│  • Git diff (perbandingan file)                                        │
│  • DNA sequence alignment                                              │
│  • Spell checker                                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Formulasi DP

```
FORMULASI DP UNTUK LCS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STATE:                                                                 │
│  dp[i][j] = Panjang LCS dari X[0..i-1] dan Y[0..j-1]                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RECURRENCE RELATION:                                                   │
│                                                                         │
│  Jika X[i-1] == Y[j-1]:                                                │
│      dp[i][j] = dp[i-1][j-1] + 1                                       │
│      (karakter sama, tambahkan ke LCS)                                 │
│                                                                         │
│  Jika X[i-1] != Y[j-1]:                                                │
│      dp[i][j] = max(dp[i-1][j], dp[i][j-1])                           │
│      (karakter beda, ambil max dari skip salah satu)                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│  X = "A B"                                                              │
│  Y = "A C"                                                              │
│                                                                         │
│       ""    A    C                                                      │
│  ""   0     0    0                                                      │
│   A   0     1←   1                                                      │
│   B   0     1    1                                                      │
│            ↑                                                            │
│         diagonal +1 karena A == A                                       │
│                                                                         │
│  BASE CASE:                                                             │
│  dp[0][j] = 0 (string kosong)                                          │
│  dp[i][0] = 0 (string kosong)                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Implementasi

```python
# LONGEST COMMON SUBSEQUENCE - DP

def lcs(X, Y):
    """
    Hitung panjang LCS dari X dan Y
    """
    m, n = len(X), len(Y)
    
    # dp[i][j] = LCS length of X[0..i-1] and Y[0..j-1]
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if X[i - 1] == Y[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    
    return dp[m][n]


# Rekonstruksi LCS string
def lcs_string(X, Y):
    """
    Kembalikan string LCS
    """
    m, n = len(X), len(Y)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if X[i - 1] == Y[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    
    # Backtrack
    lcs_chars = []
    i, j = m, n
    while i > 0 and j > 0:
        if X[i - 1] == Y[j - 1]:
            lcs_chars.append(X[i - 1])
            i -= 1
            j -= 1
        elif dp[i - 1][j] > dp[i][j - 1]:
            i -= 1
        else:
            j -= 1
    
    return ''.join(reversed(lcs_chars))


# Contoh
X = "AGGTAB"
Y = "GXTXAYB"

print(f"X = {X}")
print(f"Y = {Y}")
print(f"LCS Length: {lcs(X, Y)}")
print(f"LCS String: {lcs_string(X, Y)}")

# Output:
# X = AGGTAB
# Y = GXTXAYB
# LCS Length: 4
# LCS String: GTAB
```

---

## 5. Longest Increasing Subsequence (LIS)

### 5.1 Deskripsi dan Implementasi

```python
# LONGEST INCREASING SUBSEQUENCE

# Contoh: [10, 22, 9, 33, 21, 50, 41, 60, 80]
# LIS: [10, 22, 33, 50, 60, 80] dengan panjang 6

def lis_dp(arr):
    """
    O(n²) DP solution
    dp[i] = panjang LIS yang berakhir di index i
    """
    n = len(arr)
    if n == 0:
        return 0
    
    dp = [1] * n  # Minimal LIS = 1 (elemen itu sendiri)
    
    for i in range(1, n):
        for j in range(i):
            if arr[j] < arr[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    
    return max(dp)


def lis_binary_search(arr):
    """
    O(n log n) solution dengan binary search
    """
    from bisect import bisect_left
    
    if not arr:
        return 0
    
    # tails[i] = smallest ending element of LIS with length i+1
    tails = []
    
    for x in arr:
        pos = bisect_left(tails, x)
        if pos == len(tails):
            tails.append(x)
        else:
            tails[pos] = x
    
    return len(tails)


# Rekonstruksi LIS
def lis_with_sequence(arr):
    """
    Return LIS sequence
    """
    n = len(arr)
    if n == 0:
        return []
    
    dp = [1] * n
    parent = [-1] * n
    
    for i in range(1, n):
        for j in range(i):
            if arr[j] < arr[i] and dp[j] + 1 > dp[i]:
                dp[i] = dp[j] + 1
                parent[i] = j
    
    # Find index of max LIS
    max_idx = dp.index(max(dp))
    
    # Backtrack
    lis = []
    idx = max_idx
    while idx != -1:
        lis.append(arr[idx])
        idx = parent[idx]
    
    return lis[::-1]


# Contoh
arr = [10, 22, 9, 33, 21, 50, 41, 60, 80]
print(f"Array: {arr}")
print(f"LIS Length: {lis_dp(arr)}")
print(f"LIS Sequence: {lis_with_sequence(arr)}")

# Output:
# Array: [10, 22, 9, 33, 21, 50, 41, 60, 80]
# LIS Length: 6
# LIS Sequence: [10, 22, 33, 50, 60, 80]
```

---

## 6. Edit Distance

### 6.1 Deskripsi dan Implementasi

```python
# EDIT DISTANCE (Levenshtein Distance)

# Minimum operasi untuk mengubah string X menjadi Y
# Operasi yang diperbolehkan:
# - Insert karakter
# - Delete karakter
# - Replace karakter

def edit_distance(X, Y):
    """
    Hitung minimum edit distance dari X ke Y
    """
    m, n = len(X), len(Y)
    
    # dp[i][j] = edit distance dari X[0..i-1] ke Y[0..j-1]
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    # Base case: mengubah string ke/dari string kosong
    for i in range(m + 1):
        dp[i][0] = i  # delete i characters
    for j in range(n + 1):
        dp[0][j] = j  # insert j characters
    
    # Fill tabel
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if X[i - 1] == Y[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]  # No operation needed
            else:
                dp[i][j] = 1 + min(
                    dp[i - 1][j],      # Delete from X
                    dp[i][j - 1],      # Insert to X
                    dp[i - 1][j - 1]   # Replace in X
                )
    
    return dp[m][n]


# Contoh
X = "sunday"
Y = "saturday"
print(f"Edit distance '{X}' → '{Y}': {edit_distance(X, Y)}")
# Output: 3 (s→s, u→a, n→t, d→u, a→r, y→d, →a, →y)
# Sebenarnya: insert 'at', replace 'n'→'r' = 3 operasi

X = "kitten"
Y = "sitting"
print(f"Edit distance '{X}' → '{Y}': {edit_distance(X, Y)}")
# Output: 3 (k→s, e→i, +g)
```

---

## 7. Coin Change Problem

### 7.1 Minimum Coins

```python
# COIN CHANGE - Minimum number of coins

def min_coins(coins, amount):
    """
    Minimum jumlah koin untuk membuat amount
    Return -1 jika tidak mungkin
    """
    # dp[i] = minimum koin untuk membuat jumlah i
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0  # 0 koin untuk jumlah 0
    
    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i and dp[i - coin] + 1 < dp[i]:
                dp[i] = dp[i - coin] + 1
    
    return dp[amount] if dp[amount] != float('inf') else -1


# Contoh
coins = [1, 2, 5]
amount = 11
print(f"Coins: {coins}, Amount: {amount}")
print(f"Minimum coins: {min_coins(coins, amount)}")
# Output: 3 (5 + 5 + 1)
```

### 7.2 Number of Ways

```python
# COIN CHANGE - Number of ways

def coin_ways(coins, amount):
    """
    Jumlah cara untuk membuat amount dengan coins
    """
    # dp[i] = jumlah cara untuk membuat jumlah i
    dp = [0] * (amount + 1)
    dp[0] = 1  # 1 cara untuk membuat 0 (tidak ambil koin)
    
    for coin in coins:
        for i in range(coin, amount + 1):
            dp[i] += dp[i - coin]
    
    return dp[amount]


# Contoh
coins = [1, 2, 5]
amount = 5
print(f"Ways to make {amount}: {coin_ways(coins, amount)}")
# Output: 4 (5, 2+2+1, 2+1+1+1, 1+1+1+1+1)
```

---

## 8. Matrix Chain Multiplication

### 8.1 Deskripsi dan Implementasi

```python
# MATRIX CHAIN MULTIPLICATION

# Problem: Tentukan urutan perkalian matrix yang optimal
# dengan jumlah operasi perkalian skalar MINIMUM

# Contoh: A(10×30), B(30×5), C(5×60)
# (AB)C = 10×30×5 + 10×5×60 = 1500 + 3000 = 4500
# A(BC) = 30×5×60 + 10×30×60 = 9000 + 18000 = 27000
# Urutan berbeda, biaya beda!

def matrix_chain_order(dims):
    """
    dims[i] adalah dimensi matrix i yaitu dims[i-1] × dims[i]
    Return minimum operasi perkalian
    """
    n = len(dims) - 1  # jumlah matrix
    
    # dp[i][j] = minimum cost untuk mengalikan matrix i sampai j
    dp = [[0] * n for _ in range(n)]
    
    # l = panjang chain
    for l in range(2, n + 1):
        for i in range(n - l + 1):
            j = i + l - 1
            dp[i][j] = float('inf')
            
            # Coba semua posisi split
            for k in range(i, j):
                cost = dp[i][k] + dp[k + 1][j] + dims[i] * dims[k + 1] * dims[j + 1]
                dp[i][j] = min(dp[i][j], cost)
    
    return dp[0][n - 1]


# Contoh
# Matrix dimensions: A1(10×30), A2(30×5), A3(5×60)
dims = [10, 30, 5, 60]
print(f"Minimum scalar multiplications: {matrix_chain_order(dims)}")
# Output: 4500
```

---

## 9. Langkah Menyelesaikan DP

```
LANGKAH-LANGKAH MENYELESAIKAN DP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. IDENTIFIKASI SUBPROBLEM                                            │
│  ──────────────────────────                                            │
│  • Apa yang berubah di setiap langkah?                                 │
│  • Parameter apa yang mendefinisikan subproblem?                       │
│                                                                         │
│  2. DEFINISIKAN STATE                                                  │
│  ──────────────────────                                                │
│  • dp[...] = ? (apa yang disimpan)                                     │
│  • Misalnya: dp[i] = nilai optimal untuk i elemen pertama              │
│                                                                         │
│  3. TENTUKAN RECURRENCE RELATION                                       │
│  ─────────────────────────────────                                     │
│  • Bagaimana menghitung dp[i] dari dp[...] yang lebih kecil?           │
│  • Pikirkan pilihan/keputusan di setiap langkah                        │
│                                                                         │
│  4. IDENTIFIKASI BASE CASE                                             │
│  ───────────────────────────                                           │
│  • Nilai dp[...] yang sudah diketahui tanpa perhitungan                │
│  • Biasanya untuk kasus terkecil/kosong                                │
│                                                                         │
│  5. TENTUKAN URUTAN KOMPUTASI                                          │
│  ─────────────────────────────                                         │
│  • Hitung dependency dan urutan pengisian tabel                        │
│  • Pastikan subproblem yang dibutuhkan sudah dihitung                  │
│                                                                         │
│  6. EKSTRAK JAWABAN                                                    │
│  ──────────────────────                                                │
│  • Di mana dalam tabel dp jawaban berada?                              │
│  • Perlu backtrack untuk rekonstruksi solusi?                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Climbing Stairs
Anda bisa naik 1 atau 2 anak tangga sekaligus. Berapa cara untuk naik n tangga?

### Latihan 2: Minimum Path Sum
Diberikan grid m×n dengan nilai di setiap cell, temukan path dari top-left ke bottom-right dengan sum minimum (hanya boleh gerak kanan atau bawah).

### Latihan 3: Subset Sum
Diberikan array dan target sum, apakah ada subset dengan sum = target?

---

## 11. Ringkasan

```
RINGKASAN DYNAMIC PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP UTAMA                                                          │
│  • Overlapping Subproblems: Subproblem berulang                        │
│  • Optimal Substructure: Solusi optimal dari subsolusi optimal         │
│                                                                         │
│  PENDEKATAN                                                            │
│  • Top-Down (Memoization): Rekursif + cache                           │
│  • Bottom-Up (Tabulation): Iteratif + tabel                           │
│                                                                         │
│  MASALAH KLASIK DP                                                     │
│  ┌────────────────────────┬──────────────┬──────────────────────────┐ │
│  │ Problem                │ Time         │ Space                    │ │
│  ├────────────────────────┼──────────────┼──────────────────────────┤ │
│  │ Fibonacci              │ O(n)         │ O(1) optimized           │ │
│  │ 0/1 Knapsack           │ O(nW)        │ O(W) optimized           │ │
│  │ LCS                    │ O(mn)        │ O(min(m,n)) optimized   │ │
│  │ LIS                    │ O(n log n)   │ O(n)                     │ │
│  │ Edit Distance          │ O(mn)        │ O(n) optimized           │ │
│  │ Coin Change            │ O(nS)        │ O(S)                     │ │
│  │ Matrix Chain           │ O(n³)        │ O(n²)                    │ │
│  └────────────────────────┴──────────────┴──────────────────────────┘ │
│                                                                         │
│  LANGKAH PENYELESAIAN                                                  │
│  1. Identifikasi subproblem                                            │
│  2. Definisikan state                                                  │
│  3. Tentukan recurrence relation                                       │
│  4. Tentukan base case                                                 │
│  5. Hitung dengan urutan yang benar                                    │
│  6. Ekstrak jawaban                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms" Chapter 15
2. Kleinberg, J. & Tardos, E. "Algorithm Design" Chapter 6
3. Sedgewick, R. & Wayne, K. "Algorithms" Chapter 5
4. MIT OpenCourseWare - Dynamic Programming Lectures
5. GeeksforGeeks - Dynamic Programming
