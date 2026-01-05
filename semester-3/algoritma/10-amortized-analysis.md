# Amortized Analysis
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate to Advanced
**Keywords:** amortized analysis, aggregate method, accounting method, potential method, dynamic array, splay tree, union-find

---

## 1. Pengantar Amortized Analysis

### 1.1 Mengapa Amortized Analysis?

```
MENGAPA PERLU AMORTIZED ANALYSIS?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Worst-case analysis per operasi TERLALU PESIMISTIS!                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Dynamic Array (ArrayList/Vector)                              │
│                                                                         │
│  append() operation:                                                    │
│  • Biasanya: O(1) - tambah di akhir                                   │
│  • Kadang-kadang: O(n) - perlu resize (copy semua elemen)              │
│                                                                         │
│  Worst-case analysis: O(n) per operasi → n operasi = O(n²)?           │
│  TERLALU PESIMISTIS!                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REALITA:                                                               │
│  Resize tidak terjadi setiap operasi                                   │
│  Jika kita double kapasitas setiap resize:                             │
│  • Resize terjadi di operasi ke-1, 2, 4, 8, 16, 32, ...               │
│  • Total biaya n operasi = n + 1 + 2 + 4 + ... + n ≈ 3n               │
│  • Rata-rata per operasi = O(1)!                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AMORTIZED ANALYSIS:                                                   │
│  Analisis RATA-RATA biaya per operasi dalam SEQUENCE operasi,         │
│  dalam WORST CASE                                                       │
│                                                                         │
│  ⚠️ BERBEDA dengan average-case analysis!                             │
│  • Average-case: rata-rata atas input random                           │
│  • Amortized: worst-case untuk sequence operasi                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Definisi Formal

```
DEFINISI AMORTIZED COST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SETUP:                                                                │
│  • Sequence operasi: o₁, o₂, ..., oₙ                                  │
│  • Actual cost: c₁, c₂, ..., cₙ                                       │
│  • Total actual cost: T(n) = Σcᵢ                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AMORTIZED COST:                                                       │
│  Kita ingin menemukan amortized cost â sehingga:                       │
│                                                                         │
│  n × â ≥ T(n) untuk semua valid sequence                              │
│                                                                         │
│  "Total amortized cost ≥ Total actual cost"                           │
│                                                                         │
│  Maka â adalah upper bound untuk amortized cost per operasi            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIGA METODE:                                                          │
│                                                                         │
│  1. AGGREGATE METHOD                                                   │
│     Hitung total cost untuk n operasi, bagi dengan n                   │
│                                                                         │
│  2. ACCOUNTING METHOD                                                  │
│     "Prepay" untuk operasi mahal dengan operasi murah                  │
│                                                                         │
│  3. POTENTIAL METHOD                                                   │
│     Gunakan "potential function" untuk track state                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KAPAN MENGGUNAKAN:                                                     │
│  • Different operations have different costs                           │
│  • Expensive operations occur infrequently                             │
│  • There's a "charging" relationship between operations                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Aggregate Method

### 2.1 Konsep

```
AGGREGATE METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDE:                                                                   │
│  Hitung TOTAL biaya untuk n operasi terburuk,                          │
│  lalu bagi dengan n                                                     │
│                                                                         │
│  Amortized cost = T(n) / n                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LANGKAH:                                                               │
│  1. Identifikasi sequence operasi terburuk                             │
│  2. Hitung total cost T(n)                                             │
│  3. Bagi dengan n untuk mendapatkan amortized cost                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  ✓ Paling sederhana dan intuitif                                      │
│  ✓ Semua operasi mendapat amortized cost yang SAMA                    │
│  ✗ Tidak fleksibel untuk operasi dengan tipe berbeda                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Contoh: Stack dengan Multipop

```python
# STACK dengan MULTIPOP - Aggregate Analysis

class StackWithMultipop:
    def __init__(self):
        self.items = []
    
    def push(self, item):
        """Cost: 1"""
        self.items.append(item)
    
    def pop(self):
        """Cost: 1"""
        if self.items:
            return self.items.pop()
        return None
    
    def multipop(self, k):
        """
        Pop k elemen sekaligus
        Actual cost: min(k, len(stack))
        Worst case per operasi: O(n)
        """
        count = 0
        while self.items and count < k:
            self.items.pop()
            count += 1
        return count


"""
AGGREGATE ANALYSIS untuk Stack Multipop

Sequence n operasi (push, pop, multipop)

OBSERVASI KUNCI:
Setiap elemen hanya bisa di-pop SATU KALI
(untuk di-pop, harus sudah di-push terlebih dahulu)

Total push ≤ n
Total pop (termasuk dari multipop) ≤ total push ≤ n

Total cost = push cost + pop cost + multipop cost
           ≤ n + (total pops)
           ≤ n + n = 2n

Amortized cost per operasi = 2n/n = O(1)!

Meskipun multipop worst case O(n), amortized-nya O(1)
"""
```

### 2.3 Contoh: Binary Counter

```python
# BINARY COUNTER - Aggregate Analysis

class BinaryCounter:
    def __init__(self, k_bits):
        self.bits = [0] * k_bits
        self.k = k_bits
    
    def increment(self):
        """
        Increment counter by 1
        Actual cost = jumlah bit yang di-flip
        """
        flips = 0
        i = 0
        
        while i < self.k:
            flips += 1
            if self.bits[i] == 0:
                self.bits[i] = 1
                break
            else:
                self.bits[i] = 0
            i += 1
        
        return flips
    
    def value(self):
        return sum(b * (2**i) for i, b in enumerate(self.bits))


"""
AGGREGATE ANALYSIS untuk Binary Counter

n operasi increment pada counter k-bit

OBSERVASI:
Bit ke-0 (LSB): flip setiap increment → n flips
Bit ke-1: flip setiap 2 increment → n/2 flips
Bit ke-2: flip setiap 4 increment → n/4 flips
...
Bit ke-i: flip setiap 2^i increment → n/2^i flips

Total flips = n + n/2 + n/4 + ... + n/2^(k-1)
            = n × (1 + 1/2 + 1/4 + ... + 1/2^(k-1))
            < n × 2
            = 2n

Amortized cost per increment = 2n/n = O(1)!

Worst case single increment = O(k)
Amortized = O(1)
"""

# Contoh
counter = BinaryCounter(8)
total_flips = 0
for i in range(16):
    flips = counter.increment()
    total_flips += flips
    print(f"i={i+1:2d}, value={counter.value():3d}, flips={flips}, bits={counter.bits}")

print(f"\nTotal flips for {16} increments: {total_flips}")
print(f"Average flips per increment: {total_flips/16:.2f}")
```

---

## 3. Accounting Method

### 3.1 Konsep

```
ACCOUNTING METHOD (Banker's Method)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDE:                                                                   │
│  "Charge" lebih untuk operasi murah,                                   │
│  simpan "kredit" untuk membayar operasi mahal nanti                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI: Prepaid Card                                                 │
│  • Deposit uang lebih dari yang diperlukan untuk pembelian kecil       │
│  • Gunakan saldo untuk pembelian besar nanti                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEFINISI:                                                              │
│  • Actual cost: cᵢ                                                     │
│  • Amortized cost: âᵢ (yang kita tentukan)                             │
│  • Credit: âᵢ - cᵢ (bisa positif atau negatif)                        │
│                                                                         │
│  INVARIANT:                                                             │
│  Total credit ≥ 0 setiap saat                                         │
│  Σâᵢ ≥ Σcᵢ untuk semua prefix                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LANGKAH:                                                               │
│  1. Tentukan amortized cost untuk setiap TIPE operasi                  │
│  2. Tentukan di mana "credit" disimpan                                 │
│  3. Buktikan credit selalu ≥ 0 (tidak pernah "berhutang")             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh: Stack Multipop

```
ACCOUNTING METHOD untuk Stack Multipop

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Operasi:                                                               │
│  • PUSH: actual cost = 1                                               │
│  • POP: actual cost = 1                                                │
│  • MULTIPOP(k): actual cost = min(k, stack size)                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AMORTIZED COST yang kita tetapkan:                                    │
│  • PUSH: â = 2   (bayar 1 untuk push, simpan 1 kredit di elemen)      │
│  • POP: â = 0    (gunakan kredit dari elemen yang di-pop)             │
│  • MULTIPOP: â = 0 (gunakan kredit dari elemen yang di-pop)           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│  Push X:                                                                │
│  ┌───┐                                                                 │
│  │ X │ ← elemen dengan 1 kredit "attached"                             │
│  └───┘                                                                 │
│    $1                                                                   │
│                                                                         │
│  Pop/Multipop:                                                          │
│  Setiap elemen yang di-pop sudah punya kredit $1                       │
│  → gunakan kredit itu untuk membayar pop                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BUKTI CREDIT ≥ 0:                                                     │
│  • Setiap elemen di stack punya 1 kredit                               │
│  • Pop menggunakan tepat 1 kredit                                      │
│  • Tidak mungkin pop elemen yang tidak ada                             │
│  → Credit selalu ≥ 0 ✓                                                │
│                                                                         │
│  Amortized cost per operasi = O(1)                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Contoh: Dynamic Array

```python
# DYNAMIC ARRAY - Accounting Analysis

class DynamicArray:
    def __init__(self):
        self.capacity = 1
        self.size = 0
        self.array = [None] * self.capacity
    
    def append(self, item):
        """
        Append item ke array
        Jika penuh, double kapasitas
        """
        if self.size == self.capacity:
            self._resize(2 * self.capacity)
        
        self.array[self.size] = item
        self.size += 1
    
    def _resize(self, new_capacity):
        """Copy semua elemen ke array baru"""
        new_array = [None] * new_capacity
        for i in range(self.size):
            new_array[i] = self.array[i]
        self.array = new_array
        self.capacity = new_capacity


"""
ACCOUNTING ANALYSIS untuk Dynamic Array

AMORTIZED COST untuk append: â = 3

Distribusi:
• $1: untuk insert elemen baru
• $1: kredit untuk elemen ini (untuk copy nanti)
• $1: kredit untuk elemen LAMA (yang belum punya kredit cukup)

─────────────────────────────────────────

PENJELASAN:

Sebelum resize:
Array size = n, capacity = n
Elemen [0..n/2-1] sudah punya 0 kredit (sudah dipakai di resize sebelumnya)
Elemen [n/2..n-1] punya masing-masing 2 kredit (dari append mereka)

Total kredit = n/2 × 2 = n kredit

Saat resize:
Perlu copy n elemen → biaya n
Gunakan n kredit yang tersedia → Paid!

Setelah resize:
Array size = n, capacity = 2n
Semua elemen sekarang punya 0 kredit

Proses berulang...

─────────────────────────────────────────

FORMAL:

Setelah resize, kita punya n elemen, capacity 2n
Untuk sampai ke resize berikutnya, perlu n append lagi

Setiap append membayar $2 kredit ke pool
Setelah n append: 2n kredit
Resize berikutnya butuh: 2n copy → 2n kredit
Exactly balanced!

Amortized cost = 3 per append = O(1)
"""
```

---

## 4. Potential Method

### 4.1 Konsep

```
POTENTIAL METHOD (Physicist's Method)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDE:                                                                   │
│  Definisikan "potential function" Φ yang mengukur                      │
│  "stored work" dalam struktur data                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI: Potential Energy dalam Fisika                                │
│  • Barang di ketinggian punya potential energy                         │
│  • Ketika jatuh, potential → kinetic energy                           │
│  • "Work" tersimpan dalam posisi                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEFINISI:                                                              │
│  Φ: State → Real number                                                │
│                                                                         │
│  Dᵢ = state setelah operasi ke-i                                      │
│  Φ(Dᵢ) = potential setelah operasi ke-i                               │
│                                                                         │
│  Amortized cost: âᵢ = cᵢ + Φ(Dᵢ) - Φ(Dᵢ₋₁)                           │
│                     = actual cost + ΔΦ                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROPERTY:                                                              │
│                                                                         │
│  Total amortized = Σâᵢ = Σ(cᵢ + Φ(Dᵢ) - Φ(Dᵢ₋₁))                     │
│                  = Σcᵢ + Φ(Dₙ) - Φ(D₀)                                │
│                  = Total actual + (Φ_final - Φ_initial)               │
│                                                                         │
│  Jika Φ(Dₙ) ≥ Φ(D₀):                                                  │
│  Total amortized ≥ Total actual ✓                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIPS MEMILIH Φ:                                                       │
│  • Φ(D₀) = 0 (initial potential = 0)                                  │
│  • Φ(Dᵢ) ≥ 0 untuk semua i                                            │
│  • Φ tinggi sebelum operasi mahal                                      │
│  • Operasi mahal menurunkan Φ → amortized cost rendah                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh: Stack Multipop

```
POTENTIAL METHOD untuk Stack Multipop

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POTENTIAL FUNCTION:                                                    │
│  Φ(D) = jumlah elemen di stack                                        │
│                                                                         │
│  Initial: Φ(D₀) = 0                                                    │
│  Always: Φ ≥ 0 ✓                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PUSH:                                                                  │
│  • Actual cost: cᵢ = 1                                                │
│  • ΔΦ = +1 (stack size naik 1)                                        │
│  • Amortized: âᵢ = 1 + 1 = 2                                          │
│                                                                         │
│  POP:                                                                   │
│  • Actual cost: cᵢ = 1                                                │
│  • ΔΦ = -1 (stack size turun 1)                                       │
│  • Amortized: âᵢ = 1 - 1 = 0                                          │
│                                                                         │
│  MULTIPOP(k):                                                           │
│  • Actual cost: cᵢ = min(k, s) dimana s = stack size                  │
│  • ΔΦ = -min(k, s)                                                    │
│  • Amortized: âᵢ = min(k,s) - min(k,s) = 0                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALISIS:                                                              │
│  Amortized cost:                                                        │
│  • PUSH: O(1)                                                          │
│  • POP: O(1)                                                           │
│  • MULTIPOP: O(1)                                                      │
│                                                                         │
│  Total amortized = Σâᵢ ≥ Σcᵢ = Total actual ✓                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Contoh: Dynamic Array

```
POTENTIAL METHOD untuk Dynamic Array

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POTENTIAL FUNCTION:                                                    │
│  Φ(D) = 2 × size - capacity                                           │
│                                                                         │
│  Dimana:                                                                │
│  • size = jumlah elemen aktual                                         │
│  • capacity = ukuran array                                             │
│                                                                         │
│  Initial: Φ(D₀) = 2(0) - 1 = -1                                       │
│  Hmm, negatif! Let's use: Φ(D) = 2 × size - capacity (untuk size > 0) │
│                           Φ(D) = 0 (untuk size = 0)                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CASE 1: Append tanpa resize                                           │
│                                                                         │
│  • Actual cost: cᵢ = 1                                                │
│  • ΔΦ = 2(size+1) - cap - (2×size - cap) = 2                          │
│  • Amortized: âᵢ = 1 + 2 = 3                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CASE 2: Append dengan resize (size = capacity = n)                   │
│                                                                         │
│  Sebelum: Φ = 2n - n = n                                               │
│  Setelah resize: capacity = 2n, size = n+1                             │
│  Sesudah: Φ = 2(n+1) - 2n = 2                                          │
│                                                                         │
│  • Actual cost: cᵢ = 1 + n (insert + copy n elemen)                   │
│  • ΔΦ = 2 - n                                                          │
│  • Amortized: âᵢ = (1 + n) + (2 - n) = 3                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Amortized cost per append = 3 = O(1) ✓                               │
│                                                                         │
│  INTUISI:                                                               │
│  Potential "menyimpan" work untuk resize mendatang                     │
│  Semakin penuh array, semakin tinggi potential                         │
│  Resize meng-"konsumsi" potential yang tersimpan                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Splay Trees

### 5.1 Konsep

```
SPLAY TREES - Self-Adjusting BST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SPLAY TREE:                                                            │
│  BST yang melakukan "splay" setiap kali node diakses                   │
│  Splay = pindahkan node ke root melalui rotasi                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WORST CASE per operasi: O(n)                                          │
│  AMORTIZED per operasi: O(log n)                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPERASI SPLAY:                                                         │
│                                                                         │
│  1. ZIG (jika parent adalah root):                                     │
│     Single rotation                                                     │
│                                                                         │
│  2. ZIG-ZIG (same direction):                                          │
│     Double rotation, grandparent dulu                                  │
│                                                                         │
│         g                    x                                          │
│        /                      \                                        │
│       p          →→           p                                        │
│      /                         \                                       │
│     x                           g                                       │
│                                                                         │
│  3. ZIG-ZAG (different direction):                                     │
│     Double rotation, parent dulu                                       │
│                                                                         │
│         g                    x                                          │
│        /                    / \                                        │
│       p          →→       p   g                                        │
│        \                                                                │
│         x                                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Analisis Amortized

```
AMORTIZED ANALYSIS untuk Splay Trees

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POTENTIAL FUNCTION:                                                    │
│                                                                         │
│  Φ(T) = Σ rank(x) untuk semua x di T                                  │
│                                                                         │
│  dimana rank(x) = log₂(size of subtree rooted at x)                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│       a (size=7)                                                        │
│      / \                                                               │
│     b   c (size=3)                                                     │
│    /   / \                                                             │
│   d   e   f (size=1)                                                   │
│  /                                                                      │
│ g                                                                       │
│                                                                         │
│  rank(g) = log(1) = 0                                                  │
│  rank(f) = log(1) = 0                                                  │
│  rank(e) = log(1) = 0                                                  │
│  rank(d) = log(2) ≈ 1                                                 │
│  rank(c) = log(3) ≈ 1.58                                              │
│  rank(b) = log(3) ≈ 1.58                                              │
│  rank(a) = log(7) ≈ 2.81                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AMORTIZED COST of SPLAY:                                              │
│                                                                         │
│  Access Lemma:                                                          │
│  Amortized cost of splay(x) ≤ 3(rank(root) - rank(x)) + 1             │
│                              ≤ 3 log n + 1                             │
│                              = O(log n)                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTUISI:                                                               │
│  • Splay operasi yang "mahal" (path panjang)                           │
│    memperbaiki struktur tree secara signifikan                         │
│  • Penurunan potential "membayar" untuk rotasi                         │
│  • Working set property: recently accessed items stay near root        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Union-Find (Disjoint Set Union)

### 6.1 Struktur

```python
# UNION-FIND dengan Path Compression dan Union by Rank

class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        """
        Find root dengan path compression
        """
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]
    
    def union(self, x, y):
        """
        Union dengan union by rank
        """
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        
        # Union by rank
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        
        return True
```

### 6.2 Analisis Amortized

```
UNION-FIND AMORTIZED ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TANPA OPTIMASI:                                                        │
│  • Union: O(n)                                                         │
│  • Find: O(n)                                                          │
│                                                                         │
│  WITH UNION BY RANK ONLY:                                              │
│  • Tree height ≤ log n                                                 │
│  • Find: O(log n)                                                      │
│                                                                         │
│  WITH PATH COMPRESSION ONLY:                                           │
│  • Amortized O(log n) per operation                                    │
│                                                                         │
│  WITH BOTH (Union by Rank + Path Compression):                         │
│  • Amortized O(α(n)) per operation!                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  α(n) = INVERSE ACKERMANN FUNCTION                                     │
│                                                                         │
│  α(n) ≤ 4 untuk semua n praktis (n ≤ 10^80)                          │
│                                                                         │
│  Praktis KONSTAN!                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ACKERMANN FUNCTION (simplified):                                      │
│                                                                         │
│  A(0) = 1                                                               │
│  A(1) = 2                                                               │
│  A(2) = 4                                                               │
│  A(3) = 16                                                              │
│  A(4) = 65536                                                           │
│  A(5) = 2^65536 ≈ cosmic number                                        │
│                                                                         │
│  α(n) = minimum k such that A(k) ≥ n                                  │
│                                                                         │
│  Untuk n ≤ 2^65536 (lebih dari partikel di universe):                 │
│  α(n) ≤ 5                                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HASIL:                                                                │
│  m operasi pada n elemen: O(m × α(n)) ≈ O(m)                          │
│                                                                         │
│  Union-Find adalah salah satu struktur data paling efisien!            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Fibonacci Heaps

### 7.1 Overview

```
FIBONACCI HEAPS - Amortized Analysis

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Fibonacci Heap adalah priority queue dengan:                          │
│                                                                         │
│  ┌─────────────────────┬─────────────────┬────────────────────────────┐│
│  │ Operation           │ Binary Heap     │ Fibonacci Heap             ││
│  ├─────────────────────┼─────────────────┼────────────────────────────┤│
│  │ Insert              │ O(log n)        │ O(1) amortized             ││
│  │ Find-Min            │ O(1)            │ O(1)                       ││
│  │ Delete-Min          │ O(log n)        │ O(log n) amortized         ││
│  │ Decrease-Key        │ O(log n)        │ O(1) amortized             ││
│  │ Merge (Union)       │ O(n)            │ O(1)                       ││
│  └─────────────────────┴─────────────────┴────────────────────────────┘│
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  APLIKASI:                                                              │
│  • Dijkstra's Algorithm: O((V+E) log V) → O(E + V log V)              │
│  • Prim's MST: O((V+E) log V) → O(E + V log V)                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR:                                                              │
│  • Collection of min-heap ordered trees                                │
│  • Roots linked in circular doubly-linked list                         │
│  • "Lazy" structure - cleanup hanya saat extract-min                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POTENTIAL FUNCTION:                                                    │
│  Φ(H) = t(H) + 2m(H)                                                   │
│                                                                         │
│  t(H) = jumlah trees di root list                                     │
│  m(H) = jumlah marked nodes                                            │
│                                                                         │
│  Dengan potential ini, semua operasi achieves amortized bounds!        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

### Latihan 1: Aggregate Method
Analisis biaya amortized untuk operasi increment dan decrement pada binary counter.

### Latihan 2: Accounting Method
Dalam queue yang diimplementasikan dengan dua stack, tentukan amortized cost untuk enqueue dan dequeue.

### Latihan 3: Potential Method
Definisikan potential function untuk menganalisis operasi insert dan delete pada dynamic array yang bisa shrink (setengah kapasitas jika size < 1/4 capacity).

---

## 9. Ringkasan

```
RINGKASAN AMORTIZED ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI                                                               │
│  Amortized cost = rata-rata biaya per operasi dalam worst case         │
│  sequence, BUKAN average case!                                          │
│                                                                         │
│  TIGA METODE                                                           │
│  ┌──────────────────┬────────────────────────────────────────────────┐ │
│  │ Method           │ Key Idea                                       │ │
│  ├──────────────────┼────────────────────────────────────────────────┤ │
│  │ Aggregate        │ Total cost / n operations                      │ │
│  │ Accounting       │ Prepay for expensive ops with cheap ones       │ │
│  │ Potential        │ Φ function tracks "stored work"                │ │
│  └──────────────────┴────────────────────────────────────────────────┘ │
│                                                                         │
│  HASIL PENTING                                                         │
│  ┌──────────────────────┬────────────────┬────────────────────────┐   │
│  │ Data Structure       │ Worst Case     │ Amortized              │   │
│  ├──────────────────────┼────────────────┼────────────────────────┤   │
│  │ Dynamic Array        │ O(n)           │ O(1)                   │   │
│  │ Stack + Multipop     │ O(n)           │ O(1)                   │   │
│  │ Binary Counter       │ O(k)           │ O(1)                   │   │
│  │ Splay Tree           │ O(n)           │ O(log n)               │   │
│  │ Union-Find           │ O(n)           │ O(α(n)) ≈ O(1)        │   │
│  │ Fibonacci Heap       │ varies         │ O(1) for most ops      │   │
│  └──────────────────────┴────────────────┴────────────────────────┘   │
│                                                                         │
│  KAPAN MENGGUNAKAN                                                     │
│  • Operasi dengan biaya bervariasi                                     │
│  • Operasi mahal terjadi jarang                                        │
│  • Ada "charging" relationship antar operasi                           │
│                                                                         │
│  TIPS                                                                   │
│  • Aggregate: paling simpel, tapi semua ops punya cost sama           │
│  • Accounting: intuitif dengan "credit" metaphor                       │
│  • Potential: paling powerful, butuh skill memilih Φ                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms" Chapter 17
2. Tarjan, R.E. "Amortized Computational Complexity"
3. Sleator, D. & Tarjan, R.E. "Self-Adjusting Binary Search Trees"
4. MIT OpenCourseWare - Advanced Data Structures
5. Stanford CS166 - Data Structures
