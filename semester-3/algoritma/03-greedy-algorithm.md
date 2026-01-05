# Greedy Algorithm
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** greedy, optimasi lokal, activity selection, huffman coding, fractional knapsack, minimum spanning tree, dijkstra

---

## 1. Konsep Greedy Algorithm

### 1.1 Paradigma Greedy

Greedy Algorithm adalah paradigma desain algoritma yang membuat pilihan **optimal lokal** di setiap langkah dengan harapan mencapai solusi **optimal global**.

```
PARADIGMA GREEDY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP GREEDY:                                                       │
│  "Ambil yang TERBAIK saat ini, tanpa memikirkan konsekuensi masa depan"│
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI: Mencari jalan terpendek ke gunung                           │
│                                                                         │
│  Greedy: "Selalu naik ke arah yang paling CURAM"                       │
│                                                                         │
│                           PUNCAK GLOBAL                                │
│                              /\                                         │
│                             /  \                                        │
│  PUNCAK LOKAL              /    \                                       │
│        /\                 /      \                                      │
│       /  \               /        \                                     │
│      /    \             /          \                                    │
│     /      \           /            \                                   │
│    /        \         /              \                                  │
│   START ─────────────►?                                                │
│                                                                         │
│  ⚠️ Greedy BISA terjebak di puncak lokal, bukan puncak global!        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LANGKAH GREEDY:                                                       │
│  1. Pilih kandidat terbaik saat ini (greedy choice)                   │
│  2. Verifikasi apakah kandidat valid                                   │
│  3. Tambahkan ke solusi                                                │
│  4. Ulangi sampai selesai                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Syarat Greedy Optimal

```
KAPAN GREEDY MENGHASILKAN SOLUSI OPTIMAL?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Greedy MENJAMIN optimal jika memenuhi DUA syarat:                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. GREEDY CHOICE PROPERTY                                             │
│  ────────────────────────────                                          │
│  Pilihan optimal lokal dapat mengarah ke solusi optimal global         │
│                                                                         │
│  "Dengan membuat pilihan terbaik SEKARANG, kita tidak menutup          │
│   jalan menuju solusi terbaik SECARA KESELURUHAN"                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. OPTIMAL SUBSTRUCTURE                                               │
│  ─────────────────────────                                             │
│  Solusi optimal mengandung solusi optimal dari sub-masalahnya          │
│                                                                         │
│  "Jika solusi optimal dipotong, setiap potongannya juga optimal        │
│   untuk sub-masalah yang lebih kecil"                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH GREEDY OPTIMAL:                                                │
│  ✓ Activity Selection                                                  │
│  ✓ Huffman Coding                                                      │
│  ✓ Fractional Knapsack                                                │
│  ✓ Minimum Spanning Tree (Kruskal, Prim)                              │
│  ✓ Shortest Path (Dijkstra)                                           │
│                                                                         │
│  CONTOH GREEDY TIDAK OPTIMAL:                                          │
│  ✗ 0/1 Knapsack                                                       │
│  ✗ Traveling Salesman Problem                                         │
│  ✗ Graph Coloring                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Greedy vs Dynamic Programming

```
PERBANDINGAN GREEDY DAN DYNAMIC PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────┬─────────────────┬─────────────────────────────┐ │
│  │ Aspek             │ Greedy          │ Dynamic Programming         │ │
│  ├───────────────────┼─────────────────┼─────────────────────────────┤ │
│  │ Pendekatan        │ Top-down, sekali│ Bottom-up atau memoization  │ │
│  │                   │ jalan           │                             │ │
│  ├───────────────────┼─────────────────┼─────────────────────────────┤ │
│  │ Keputusan         │ Langsung, tidak │ Pertimbangkan semua         │ │
│  │                   │ pernah berubah  │ kemungkinan                 │ │
│  ├───────────────────┼─────────────────┼─────────────────────────────┤ │
│  │ Kompleksitas      │ Biasanya lebih  │ Biasanya lebih tinggi       │ │
│  │                   │ rendah          │ (menyimpan subproblem)      │ │
│  ├───────────────────┼─────────────────┼─────────────────────────────┤ │
│  │ Optimal           │ Tidak selalu    │ Selalu optimal              │ │
│  ├───────────────────┼─────────────────┼─────────────────────────────┤ │
│  │ Memory            │ O(1) atau O(n)  │ O(n) atau O(n²)             │ │
│  └───────────────────┴─────────────────┴─────────────────────────────┘ │
│                                                                         │
│  KAPAN GUNAKAN GREEDY:                                                 │
│  • Masalah memiliki greedy choice property                             │
│  • Perlu solusi cepat, bahkan jika tidak optimal                       │
│  • Sebagai heuristik atau approximation                                │
│                                                                         │
│  KAPAN GUNAKAN DP:                                                     │
│  • Greedy tidak optimal                                                │
│  • Overlapping subproblems                                             │
│  • Butuh solusi PASTI optimal                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Activity Selection Problem

### 2.1 Deskripsi Masalah

```
ACTIVITY SELECTION PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan n aktivitas dengan waktu mulai dan selesai.                 │
│  Pilih aktivitas sebanyak mungkin yang tidak saling tumpang tindih.    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  ┌──────────┬───────┬─────────┐                                        │
│  │ Activity │ Start │ Finish  │                                        │
│  ├──────────┼───────┼─────────┤                                        │
│  │    A1    │   1   │    4    │                                        │
│  │    A2    │   3   │    5    │                                        │
│  │    A3    │   0   │    6    │                                        │
│  │    A4    │   5   │    7    │                                        │
│  │    A5    │   3   │    9    │                                        │
│  │    A6    │   5   │    9    │                                        │
│  │    A7    │   6   │   10    │                                        │
│  │    A8    │   8   │   11    │                                        │
│  │    A9    │   8   │   12    │                                        │
│  │   A10    │   2   │   14    │                                        │
│  │   A11    │  12   │   16    │                                        │
│  └──────────┴───────┴─────────┘                                        │
│                                                                         │
│  VISUALISASI:                                                           │
│  Time: 0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16              │
│        │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │  │               │
│   A1:     ████████                                                      │
│   A2:           ██████                                                  │
│   A3:  ████████████████                                                │
│   A4:                 ██████                                            │
│   A5:           ██████████████████                                     │
│   A6:                 ████████████                                     │
│   A7:                    ████████████                                  │
│   A8:                          ████████                                │
│   A9:                          ████████████                            │
│  A10:        ████████████████████████████████                          │
│  A11:                                    ████████████                  │
│                                                                         │
│  SOLUSI OPTIMAL: {A1, A4, A8, A11} atau {A1, A4, A7, A11}              │
│  Maksimum 4 aktivitas                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Solusi Greedy

```python
# ACTIVITY SELECTION - Greedy Solution

def activity_selection(activities):
    """
    Pilih aktivitas maksimum yang tidak overlap
    activities: list of (start, finish, name)
    
    GREEDY STRATEGY: Pilih aktivitas dengan waktu SELESAI paling awal
    """
    # Sort berdasarkan waktu selesai (finish time)
    sorted_activities = sorted(activities, key=lambda x: x[1])
    
    selected = []
    last_finish = 0  # Waktu selesai aktivitas terakhir yang dipilih
    
    for activity in sorted_activities:
        start, finish, name = activity
        
        # Jika aktivitas ini mulai SETELAH aktivitas terakhir selesai
        if start >= last_finish:
            selected.append(activity)
            last_finish = finish  # Update waktu selesai
    
    return selected


# Contoh penggunaan
activities = [
    (1, 4, 'A1'),
    (3, 5, 'A2'),
    (0, 6, 'A3'),
    (5, 7, 'A4'),
    (3, 9, 'A5'),
    (5, 9, 'A6'),
    (6, 10, 'A7'),
    (8, 11, 'A8'),
    (8, 12, 'A9'),
    (2, 14, 'A10'),
    (12, 16, 'A11'),
]

result = activity_selection(activities)
print("Aktivitas terpilih:")
for act in result:
    print(f"  {act[2]}: {act[0]} - {act[1]}")

# Output:
# Aktivitas terpilih:
#   A1: 1 - 4
#   A4: 5 - 7
#   A8: 8 - 11
#   A11: 12 - 16
```

### 2.3 Pembuktian Optimalitas

```
PEMBUKTIAN GREEDY OPTIMAL UNTUK ACTIVITY SELECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CLAIM: Memilih aktivitas dengan finish time paling awal adalah        │
│         strategi optimal                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BUKTI (Greedy Choice Property):                                       │
│                                                                         │
│  1. Misalkan S = {A1, A2, ..., Ak} adalah solusi optimal                │
│     dimana aktivitas diurutkan berdasarkan finish time                  │
│                                                                         │
│  2. Misalkan A' adalah aktivitas dengan finish time paling awal        │
│     di antara semua aktivitas                                           │
│                                                                         │
│  3. Jika A1 = A', maka greedy choice ada di solusi optimal ✓           │
│                                                                         │
│  4. Jika A1 ≠ A':                                                      │
│     - finish(A') ≤ finish(A1) (definisi A')                           │
│     - Kita bisa ganti A1 dengan A' di solusi                           │
│     - S' = {A', A2, ..., Ak} juga valid (tidak overlap)                │
│     - |S'| = |S|, jadi S' juga optimal                                 │
│     - Greedy choice A' ada di solusi optimal ✓                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTIMAL SUBSTRUCTURE:                                                  │
│                                                                         │
│  Setelah memilih aktivitas A dengan finish time f:                     │
│  - Masalah tersisa = aktivitas yang start ≥ f                          │
│  - Solusi optimal tersisa tetap menggunakan greedy yang sama           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  - Sorting: O(n log n)                                                 │
│  - Selection: O(n)                                                     │
│  - Total: O(n log n)                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Huffman Coding

### 3.1 Konsep Huffman Coding

```
HUFFMAN CODING - KOMPRESI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Buat kode biner untuk setiap karakter sehingga total bit minimal      │
│  Kode harus PREFIX-FREE (tidak ada kode yang prefix dari kode lain)    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  String: "AAAAABBBCCD"                                                 │
│                                                                         │
│  Frekuensi:                                                             │
│  ┌──────────┬───────────┐                                              │
│  │ Karakter │ Frekuensi │                                              │
│  ├──────────┼───────────┤                                              │
│  │    A     │     5     │                                              │
│  │    B     │     3     │                                              │
│  │    C     │     2     │                                              │
│  │    D     │     1     │                                              │
│  └──────────┴───────────┘                                              │
│                                                                         │
│  FIXED-LENGTH CODE (tidak optimal):                                    │
│  A=00, B=01, C=10, D=11                                                │
│  Total bit = 11 × 2 = 22 bit                                           │
│                                                                         │
│  HUFFMAN CODE (optimal):                                               │
│  A=0, B=10, C=110, D=111                                               │
│  Total bit = 5×1 + 3×2 + 2×3 + 1×3 = 5 + 6 + 6 + 3 = 20 bit           │
│                                                                         │
│  PENGHEMATAN: 22 - 20 = 2 bit (9%)                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Membangun Huffman Tree

```
MEMBANGUN HUFFMAN TREE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA GREEDY:                                                     │
│  1. Buat node untuk setiap karakter dengan frekuensi                   │
│  2. Ulangi sampai tersisa 1 node:                                      │
│     a. Ambil 2 node dengan frekuensi TERKECIL                         │
│     b. Gabungkan menjadi satu node baru                               │
│     c. Frekuensi node baru = jumlah frekuensi kedua anak               │
│  3. Node terakhir adalah root dari Huffman Tree                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: A:5, B:3, C:2, D:1                                            │
│                                                                         │
│  Step 1: Gabung C(2) dan D(1) → Node(3)                               │
│                                                                         │
│          (3)                                                            │
│         /   \                                                           │
│       C:2   D:1                                                         │
│                                                                         │
│  Nodes: A:5, B:3, (CD):3                                               │
│                                                                         │
│  Step 2: Gabung B(3) dan (CD)(3) → Node(6)                            │
│                                                                         │
│              (6)                                                        │
│             /   \                                                       │
│           B:3   (3)                                                     │
│                /   \                                                    │
│              C:2   D:1                                                  │
│                                                                         │
│  Nodes: A:5, (BCD):6                                                   │
│                                                                         │
│  Step 3: Gabung A(5) dan (BCD)(6) → Node(11)                          │
│                                                                         │
│                 (11)                                                    │
│                /    \                                                   │
│              A:5    (6)                                                │
│                    /   \                                                │
│                  B:3   (3)                                              │
│                       /   \                                             │
│                     C:2   D:1                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MEMBACA KODE:                                                         │
│  - Kiri = 0, Kanan = 1                                                 │
│                                                                         │
│  A: 0                                                                   │
│  B: 10                                                                  │
│  C: 110                                                                 │
│  D: 111                                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Implementasi Huffman

```python
import heapq
from collections import Counter

# HUFFMAN CODING - Implementasi

class HuffmanNode:
    def __init__(self, char, freq):
        self.char = char
        self.freq = freq
        self.left = None
        self.right = None
    
    def __lt__(self, other):
        return self.freq < other.freq


def build_huffman_tree(text):
    """
    Bangun Huffman Tree dari teks
    """
    # Hitung frekuensi
    frequency = Counter(text)
    
    # Buat priority queue (min-heap)
    heap = [HuffmanNode(char, freq) for char, freq in frequency.items()]
    heapq.heapify(heap)
    
    # Bangun tree
    while len(heap) > 1:
        # Ambil 2 node dengan frekuensi terkecil
        left = heapq.heappop(heap)
        right = heapq.heappop(heap)
        
        # Gabungkan
        merged = HuffmanNode(None, left.freq + right.freq)
        merged.left = left
        merged.right = right
        
        heapq.heappush(heap, merged)
    
    return heap[0]  # Root


def build_codes(root, current_code="", codes=None):
    """
    Traverse tree untuk mendapatkan kode setiap karakter
    """
    if codes is None:
        codes = {}
    
    if root is None:
        return codes
    
    # Leaf node = karakter
    if root.char is not None:
        codes[root.char] = current_code if current_code else "0"
        return codes
    
    # Traverse kiri (0) dan kanan (1)
    build_codes(root.left, current_code + "0", codes)
    build_codes(root.right, current_code + "1", codes)
    
    return codes


def huffman_encode(text):
    """
    Encode teks menggunakan Huffman Coding
    """
    if not text:
        return "", None, {}
    
    root = build_huffman_tree(text)
    codes = build_codes(root)
    
    encoded = "".join(codes[char] for char in text)
    
    return encoded, root, codes


def huffman_decode(encoded, root):
    """
    Decode teks dari Huffman encoding
    """
    if not encoded:
        return ""
    
    decoded = []
    current = root
    
    for bit in encoded:
        if bit == '0':
            current = current.left
        else:
            current = current.right
        
        # Sampai di leaf
        if current.char is not None:
            decoded.append(current.char)
            current = root
    
    return "".join(decoded)


# Contoh penggunaan
text = "AAAAABBBCCD"
encoded, root, codes = huffman_encode(text)

print("Original:", text)
print("Codes:", codes)
print("Encoded:", encoded)
print("Decoded:", huffman_decode(encoded, root))
print(f"Compression: {len(text)*8} bits → {len(encoded)} bits")
```

---

## 4. Fractional Knapsack

### 4.1 Deskripsi Masalah

```
FRACTIONAL KNAPSACK PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan:                                                             │
│  - Kapasitas knapsack = W                                              │
│  - n item dengan berat w[i] dan nilai v[i]                             │
│  - Item boleh dipecah (fraksional)                                     │
│                                                                         │
│  Tujuan: Maksimalkan total nilai dengan total berat ≤ W               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  Kapasitas = 50 kg                                                     │
│                                                                         │
│  ┌──────┬────────┬───────┬──────────────────┐                          │
│  │ Item │ Berat  │ Nilai │ Rasio (nilai/kg) │                          │
│  ├──────┼────────┼───────┼──────────────────┤                          │
│  │  A   │  10 kg │  60   │       6.0        │                          │
│  │  B   │  20 kg │ 100   │       5.0        │                          │
│  │  C   │  30 kg │ 120   │       4.0        │                          │
│  └──────┴────────┴───────┴──────────────────┘                          │
│                                                                         │
│  GREEDY STRATEGY: Pilih item dengan RASIO TERTINGGI dulu              │
│                                                                         │
│  1. Ambil A (10 kg, nilai 60)  → Sisa kapasitas: 40 kg                │
│  2. Ambil B (20 kg, nilai 100) → Sisa kapasitas: 20 kg                │
│  3. Ambil C sebagian (20 kg dari 30 kg)                               │
│     Nilai: 120 × (20/30) = 80                                          │
│                                                                         │
│  Total nilai = 60 + 100 + 80 = 240                                     │
│                                                                         │
│  ⚠️ Berbeda dengan 0/1 Knapsack yang tidak boleh pecah item!          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Implementasi

```python
# FRACTIONAL KNAPSACK - Greedy Solution

def fractional_knapsack(capacity, items):
    """
    Solve fractional knapsack greedily
    items: list of (weight, value, name)
    
    GREEDY STRATEGY: Pilih item dengan rasio value/weight tertinggi
    """
    # Hitung rasio dan sort descending
    items_with_ratio = [
        (value / weight, weight, value, name) 
        for weight, value, name in items
    ]
    items_with_ratio.sort(reverse=True)  # Sort by ratio descending
    
    total_value = 0
    remaining_capacity = capacity
    selected = []
    
    for ratio, weight, value, name in items_with_ratio:
        if remaining_capacity == 0:
            break
        
        if weight <= remaining_capacity:
            # Ambil seluruh item
            selected.append((name, 1.0, value))
            total_value += value
            remaining_capacity -= weight
        else:
            # Ambil sebagian (fraksional)
            fraction = remaining_capacity / weight
            selected.append((name, fraction, value * fraction))
            total_value += value * fraction
            remaining_capacity = 0
    
    return total_value, selected


# Contoh penggunaan
items = [
    (10, 60, 'A'),   # (weight, value, name)
    (20, 100, 'B'),
    (30, 120, 'C'),
]
capacity = 50

total, selected = fractional_knapsack(capacity, items)

print(f"Kapasitas: {capacity} kg")
print(f"Total nilai: {total}")
print("Item terpilih:")
for name, fraction, value in selected:
    print(f"  {name}: {fraction*100:.0f}% → nilai {value:.0f}")

# Output:
# Kapasitas: 50 kg
# Total nilai: 240.0
# Item terpilih:
#   A: 100% → nilai 60
#   B: 100% → nilai 100
#   C: 67% → nilai 80
```

### 4.3 Perbandingan dengan 0/1 Knapsack

```
FRACTIONAL vs 0/1 KNAPSACK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬───────────────────┬───────────────────────┐   │
│  │ Aspek               │ Fractional        │ 0/1 Knapsack          │   │
│  ├─────────────────────┼───────────────────┼───────────────────────┤   │
│  │ Item                │ Boleh dipecah     │ Ambil semua atau tidak│   │
│  │ Algoritma           │ Greedy            │ Dynamic Programming   │   │
│  │ Kompleksitas        │ O(n log n)        │ O(nW)                 │   │
│  │ Greedy Optimal?     │ Ya ✓              │ Tidak ✗               │   │
│  └─────────────────────┴───────────────────┴───────────────────────┘   │
│                                                                         │
│  CONTOH GREEDY GAGAL DI 0/1:                                           │
│                                                                         │
│  Kapasitas = 50                                                         │
│  Item A: berat 10, nilai 60, rasio 6.0                                 │
│  Item B: berat 20, nilai 100, rasio 5.0                                │
│  Item C: berat 30, nilai 120, rasio 4.0                                │
│                                                                         │
│  Greedy (by ratio): A + B = 60 + 100 = 160                             │
│                     (berat 30, sisa 20 tidak cukup untuk C)            │
│                                                                         │
│  Optimal 0/1: B + C = 100 + 120 = 220                                  │
│               (berat 50, pas!)                                          │
│                                                                         │
│  Greedy TIDAK optimal untuk 0/1 Knapsack!                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Minimum Spanning Tree

### 5.1 Konsep MST

```
MINIMUM SPANNING TREE (MST)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  MST adalah subgraph yang:                                             │
│  1. Menghubungkan SEMUA vertex (spanning)                              │
│  2. Tidak ada cycle (tree)                                             │
│  3. Total bobot edge MINIMUM                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  Graph Asli:                      MST:                                  │
│                                                                         │
│       1 ──4── 2                      1 ──4── 2                         │
│      /|      /|                     /|                                 │
│     2 |     3 |                    2 |                                 │
│    /  1    /  5                   /  1                                 │
│   0───────3   |                  0───────3                             │
│    \     / \ 4|                   \     / \                            │
│     3   7    \|                    3   7    \                          │
│      \ /      4                     \ /      4                         │
│       5                              5                                 │
│                                                                         │
│  Total bobot MST = 2 + 1 + 4 + 3 + 7 = 17                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  APLIKASI MST:                                                          │
│  • Network design (minimal kabel)                                       │
│  • Clustering                                                           │
│  • Approximation untuk TSP                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Kruskal's Algorithm

```python
# KRUSKAL'S ALGORITHM - MST dengan Union-Find

class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]
    
    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False  # Already in same set
        
        # Union by rank
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        
        return True


def kruskal_mst(n, edges):
    """
    Kruskal's Algorithm untuk MST
    n: jumlah vertex
    edges: list of (weight, u, v)
    
    GREEDY STRATEGY: Pilih edge dengan bobot TERKECIL yang tidak membuat cycle
    """
    # Sort edges by weight
    edges.sort()
    
    uf = UnionFind(n)
    mst = []
    total_weight = 0
    
    for weight, u, v in edges:
        # Jika u dan v belum terhubung
        if uf.union(u, v):
            mst.append((u, v, weight))
            total_weight += weight
            
            # MST memiliki n-1 edges
            if len(mst) == n - 1:
                break
    
    return mst, total_weight


# Contoh
edges = [
    (4, 0, 1), (2, 0, 2), (3, 0, 5),
    (1, 1, 3), (4, 1, 2),
    (3, 2, 3), (5, 2, 4),
    (7, 3, 5), (4, 3, 4),
    (4, 4, 5)
]
n = 6

mst, total = kruskal_mst(n, edges)
print(f"MST edges: {mst}")
print(f"Total weight: {total}")

# Kompleksitas: O(E log E) untuk sorting
```

### 5.3 Prim's Algorithm

```python
import heapq

# PRIM'S ALGORITHM - MST dengan Priority Queue

def prim_mst(n, adj_list):
    """
    Prim's Algorithm untuk MST
    n: jumlah vertex
    adj_list: adjacency list {u: [(weight, v), ...]}
    
    GREEDY STRATEGY: Dari vertex yang sudah dipilih, 
                     pilih edge terpendek ke vertex baru
    """
    visited = [False] * n
    mst = []
    total_weight = 0
    
    # Min-heap: (weight, u, v)
    # Start dari vertex 0
    heap = [(0, -1, 0)]  # (weight, from, to)
    
    while heap and len(mst) < n:
        weight, u, v = heapq.heappop(heap)
        
        if visited[v]:
            continue
        
        visited[v] = True
        if u != -1:  # Skip initial vertex
            mst.append((u, v, weight))
            total_weight += weight
        
        # Tambahkan semua edge dari v
        for next_weight, next_v in adj_list[v]:
            if not visited[next_v]:
                heapq.heappush(heap, (next_weight, v, next_v))
    
    return mst, total_weight


# Contoh dengan adjacency list
adj_list = {
    0: [(4, 1), (2, 2), (3, 5)],
    1: [(4, 0), (1, 3), (4, 2)],
    2: [(2, 0), (4, 1), (3, 3), (5, 4)],
    3: [(1, 1), (3, 2), (7, 5), (4, 4)],
    4: [(5, 2), (4, 3), (4, 5)],
    5: [(3, 0), (7, 3), (4, 4)],
}

mst, total = prim_mst(6, adj_list)
print(f"MST edges: {mst}")
print(f"Total weight: {total}")

# Kompleksitas: O(E log V) dengan binary heap
```

---

## 6. Dijkstra's Algorithm

### 6.1 Shortest Path

```python
import heapq

# DIJKSTRA'S ALGORITHM - Single Source Shortest Path

def dijkstra(n, adj_list, source):
    """
    Dijkstra's Algorithm untuk shortest path dari source ke semua vertex
    
    GREEDY STRATEGY: Selalu proses vertex dengan jarak TERPENDEK
    """
    # Inisialisasi jarak = infinity
    dist = [float('inf')] * n
    dist[source] = 0
    
    # Parent untuk rekonstruksi path
    parent = [-1] * n
    
    # Min-heap: (distance, vertex)
    heap = [(0, source)]
    visited = [False] * n
    
    while heap:
        d, u = heapq.heappop(heap)
        
        if visited[u]:
            continue
        
        visited[u] = True
        
        # Relax semua edge dari u
        for weight, v in adj_list[u]:
            if not visited[v] and dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight
                parent[v] = u
                heapq.heappush(heap, (dist[v], v))
    
    return dist, parent


def reconstruct_path(parent, target):
    """Rekonstruksi path dari source ke target"""
    path = []
    current = target
    while current != -1:
        path.append(current)
        current = parent[current]
    return path[::-1]


# Contoh
adj_list = {
    0: [(4, 1), (1, 2)],
    1: [(4, 0), (2, 2), (5, 3)],
    2: [(1, 0), (2, 1), (8, 3), (10, 4)],
    3: [(5, 1), (8, 2), (2, 4), (6, 5)],
    4: [(10, 2), (2, 3), (3, 5)],
    5: [(6, 3), (3, 4)],
}

dist, parent = dijkstra(6, adj_list, 0)

print("Jarak dari vertex 0:")
for i, d in enumerate(dist):
    path = reconstruct_path(parent, i)
    print(f"  Ke {i}: jarak = {d}, path = {path}")

# Kompleksitas: O((V + E) log V) dengan binary heap
```

---

## 7. Latihan

### Latihan 1: Activity Selection
Diberikan aktivitas dengan (start, finish):
(1,3), (2,5), (4,7), (1,8), (5,9), (8,10), (9,11), (11,14), (13,16)

Tentukan aktivitas maksimum yang bisa dipilih.

### Latihan 2: Huffman Coding
Buat Huffman Tree untuk string "ABRACADABRA" dan hitung compressionnya.

### Latihan 3: Fractional Knapsack
Kapasitas = 15
Items: (5, 30), (10, 50), (15, 120), (8, 40)
(weight, value)

Tentukan nilai maksimum.

---

## 8. Ringkasan

```
RINGKASAN GREEDY ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP GREEDY                                                        │
│  • Buat pilihan optimal lokal di setiap langkah                        │
│  • Tidak pernah mengubah keputusan yang sudah dibuat                   │
│  • Tidak selalu menghasilkan solusi optimal                            │
│                                                                         │
│  SYARAT OPTIMAL                                                        │
│  • Greedy Choice Property                                              │
│  • Optimal Substructure                                                │
│                                                                         │
│  ALGORITMA GREEDY                                                      │
│  ┌──────────────────────┬────────────────┬────────────────────────┐   │
│  │ Problem              │ Greedy Choice  │ Complexity             │   │
│  ├──────────────────────┼────────────────┼────────────────────────┤   │
│  │ Activity Selection   │ Earliest finish│ O(n log n)             │   │
│  │ Huffman Coding       │ Lowest freq    │ O(n log n)             │   │
│  │ Fractional Knapsack  │ Highest ratio  │ O(n log n)             │   │
│  │ Kruskal's MST        │ Smallest edge  │ O(E log E)             │   │
│  │ Prim's MST           │ Nearest vertex │ O(E log V)             │   │
│  │ Dijkstra             │ Shortest dist  │ O((V+E) log V)         │   │
│  └──────────────────────┴────────────────┴────────────────────────┘   │
│                                                                         │
│  GREEDY TIDAK OPTIMAL UNTUK:                                           │
│  • 0/1 Knapsack                                                        │
│  • Traveling Salesman Problem                                          │
│  • Longest Path (general graph)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms" Chapter 16
2. Kleinberg, J. & Tardos, E. "Algorithm Design" Chapter 4
3. Sedgewick, R. & Wayne, K. "Algorithms" Chapter 4
4. MIT OpenCourseWare - Greedy Algorithms
5. GeeksforGeeks - Greedy Algorithms
