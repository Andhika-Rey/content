# NP-Completeness
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Advanced
**Keywords:** complexity theory, P, NP, NP-Complete, NP-Hard, reduction, SAT, TSP, clique, vertex cover, subset sum

---

## 1. Teori Kompleksitas

### 1.1 Pengantar

```
MENGAPA TEORI KOMPLEKSITAS PENTING?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tidak semua masalah bisa diselesaikan dengan efisien!                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PERTANYAAN FUNDAMENTAL:                                               │
│                                                                         │
│  1. Diberikan masalah M, adakah algoritma yang efisien?                │
│  2. Jika tidak ada, bagaimana kita MEMBUKTIKANNYA?                    │
│  3. Bagaimana kita mengklasifikasikan masalah berdasarkan kesulitan?   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLIKASI PRAKTIS:                                                    │
│                                                                         │
│  Jika masalah Anda adalah NP-Complete:                                │
│  • Jangan buang waktu mencari algoritma O(n²) - tidak ada!            │
│  • Fokus pada: approximation, heuristic, atau special cases            │
│                                                                         │
│  Jika masalah Anda di P:                                               │
│  • Ada harapan menemukan algoritma polynomial time                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Masalah Keputusan (Decision Problem)

```
MASALAH KEPUTUSAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Teori kompleksitas fokus pada DECISION PROBLEMS:                      │
│  Masalah dengan jawaban YES atau NO                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH KONVERSI:                                                       │
│                                                                         │
│  Optimization Problem:                                                  │
│  "Berapa jalur terpendek dari A ke B?"                                 │
│                                                                         │
│  Decision Problem:                                                      │
│  "Apakah ada jalur dari A ke B dengan panjang ≤ k?"                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA DECISION?                                                      │
│                                                                         │
│  • Lebih mudah dipelajari secara formal                                │
│  • Jika decision version sulit, optimization version juga sulit       │
│  • Bisa di-reduce antar masalah dengan lebih jelas                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CERTIFICATE (Witness):                                                │
│  Bukti bahwa jawabannya YES                                            │
│                                                                         │
│  Contoh: "Ada jalur A→B dengan panjang ≤ 10?"                         │
│  Certificate: jalur spesifik A→C→D→B dengan panjang 8                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Kelas Kompleksitas P dan NP

### 2.1 Kelas P

```
KELAS P (Polynomial Time)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  P adalah kelas masalah keputusan yang dapat DISELESAIKAN             │
│  oleh algoritma deterministik dalam waktu polynomial O(n^k)            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "TRACTABLE" = dapat diselesaikan dengan efisien                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH MASALAH DI P:                                                  │
│                                                                         │
│  • Sorting: O(n log n)                                                 │
│  • Shortest Path: O(V² ) atau O((V+E) log V)                          │
│  • Minimum Spanning Tree: O(E log V)                                   │
│  • Maximum Flow: O(VE²)                                               │
│  • Primality Testing: O(log^6 n)                                       │
│  • Linear Programming: polynomial (interior point)                     │
│  • 2-SAT: O(V + E)                                                     │
│  • Bipartite Matching: O(VE)                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Ada algoritma yang MENJAMIN solusi dalam polynomial time            │
│  • Algoritma bisa dijalankan pada mesin Turing deterministik           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Kelas NP

```
KELAS NP (Nondeterministic Polynomial Time)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  NP adalah kelas masalah keputusan yang solusinya dapat               │
│  DIVERIFIKASI dalam waktu polynomial                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ⚠️ NP BUKAN "Not Polynomial"!                                        │
│  NP = Nondeterministic Polynomial                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CARA BERPIKIR NP:                                                     │
│                                                                         │
│  Misalkan ada "oracle" / "penebak ajaib" yang memberikan               │
│  kandidat solusi. Kita bisa VERIFIKASI dalam polynomial time           │
│  apakah kandidat tersebut benar.                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Sudoku                                                         │
│                                                                         │
│  Menyelesaikan Sudoku: Mungkin butuh waktu lama (eksponensial)         │
│  Memverifikasi solusi: Cepat! Cek setiap baris, kolom, kotak          │
│                                                                         │
│  → Sudoku di NP                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH MASALAH DI NP:                                                 │
│                                                                         │
│  • Semua masalah di P (jika bisa solve, pasti bisa verify)            │
│  • Traveling Salesman: "Ada tour ≤ k?"                                │
│  • 0/1 Knapsack: "Ada subset dengan value ≥ v dan weight ≤ w?"       │
│  • Graph Coloring: "Bisa diwarnai dengan k warna?"                    │
│  • Clique: "Ada clique berukuran ≥ k?"                                │
│  • SAT: "Ada assignment yang memuaskan formula?"                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HUBUNGAN P dan NP:                                                    │
│                                                                         │
│  P ⊆ NP (pasti)                                                       │
│                                                                         │
│  Apakah P = NP? → TIDAK DIKETAHUI (masalah terbuka terbesar!)         │
│                                                                         │
│  ┌────────────────────────────────────────┐                            │
│  │             NP                         │                            │
│  │   ┌────────────────────┐              │                            │
│  │   │         P          │              │                            │
│  │   │                    │    NP-C      │                            │
│  │   │                    │     ●        │                            │
│  │   └────────────────────┘              │                            │
│  │                                       │                            │
│  └────────────────────────────────────────┘                            │
│                                                                         │
│  Jika P = NP, lingkaran P dan NP akan sama!                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Kelas co-NP

```
KELAS co-NP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  co-NP adalah kelas masalah yang KOMPLEMENNYA ada di NP               │
│                                                                         │
│  Jika L ∈ NP, maka L̄ ∈ co-NP                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  SAT ∈ NP:                                                             │
│  "Apakah formula bisa dipuaskan?"                                      │
│  Certificate: assignment yang memuaskan                                │
│                                                                         │
│  UNSAT ∈ co-NP:                                                        │
│  "Apakah formula TIDAK bisa dipuaskan?"                               │
│  Sulit memberikan certificate pendek untuk UNSAT                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HUBUNGAN:                                                              │
│  • P ⊆ NP ∩ co-NP                                                     │
│  • Apakah NP = co-NP? Tidak diketahui                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Polynomial Reduction

### 3.1 Konsep Reduksi

```
POLYNOMIAL-TIME REDUCTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Masalah A dapat direduksi ke masalah B (A ≤p B) jika:                │
│  Ada fungsi f yang dapat dihitung dalam polynomial time,               │
│  sehingga x ∈ A ⟺ f(x) ∈ B                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERPRETASI:                                                          │
│  "Masalah A bisa DITRANSFORMASI menjadi masalah B"                    │
│  "Jika kita bisa solve B, kita bisa solve A"                          │
│  "B SETIDAKNYA SE-SULIT A"                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│      Instance of A          Instance of B                              │
│           x      ─────────►     f(x)                                   │
│           │       f (poly)       │                                     │
│           │                      │                                     │
│           ▼                      ▼                                     │
│       Answer for A ◄───────  Answer for B                              │
│                     (sama!)                                             │
│                                                                         │
│  x ∈ A (YES) ⟺ f(x) ∈ B (YES)                                        │
│  x ∉ A (NO)  ⟺ f(x) ∉ B (NO)                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLIKASI:                                                             │
│  • Jika A ≤p B dan B ∈ P, maka A ∈ P                                 │
│  • Jika A ≤p B dan A ∉ P, maka B ∉ P                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Reduksi

```
CONTOH REDUKSI: INDEPENDENT SET ≤p CLIQUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INDEPENDENT SET:                                                       │
│  Himpunan vertex yang tidak ada edge di antaranya                      │
│  "Apakah ada independent set ukuran ≥ k?"                             │
│                                                                         │
│  CLIQUE:                                                                │
│  Himpunan vertex yang semua pasangan terhubung edge                    │
│  "Apakah ada clique ukuran ≥ k?"                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REDUKSI:                                                               │
│  Diberikan graph G = (V, E), buat komplemen G' = (V, E')              │
│  dimana (u,v) ∈ E' ⟺ (u,v) ∉ E                                       │
│                                                                         │
│  CLAIM: G punya independent set ukuran k                               │
│         ⟺ G' punya clique ukuran k                                   │
│                                                                         │
│  BUKTI:                                                                │
│  Independent set di G = tidak ada edge                                 │
│  Di G', tidak ada edge berarti SEMUA ada edge → Clique!               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  G:                    G' (komplemen):                                 │
│     A ─── B               A     B                                      │
│     │     │                \   /                                       │
│     │     │                 \ /                                        │
│     C ─── D                  C ─── D                                   │
│                                                                         │
│  Independent set di G: {A, D} atau {B, C}                             │
│  Clique di G': {A, D} atau {B, C} (yang sama!)                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. NP-Complete dan NP-Hard

### 4.1 Definisi

```
NP-COMPLETE dan NP-HARD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NP-HARD:                                                               │
│  Masalah L adalah NP-Hard jika:                                        │
│  Untuk SETIAP masalah A ∈ NP, A ≤p L                                  │
│                                                                         │
│  "Setidaknya se-sulit semua masalah di NP"                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NP-COMPLETE:                                                           │
│  Masalah L adalah NP-Complete jika:                                    │
│  1. L ∈ NP (bisa diverifikasi dalam polynomial)                       │
│  2. L adalah NP-Hard                                                   │
│                                                                         │
│  "Masalah TERSULIT di NP"                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIAGRAM:                                                               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────┐               │
│  │                    NP-Hard                          │               │
│  │  ┌───────────────────────────────────────────┐     │               │
│  │  │                 NP                         │     │               │
│  │  │   ┌───────────────────────┐               │     │               │
│  │  │   │          P            │  NP-Complete  │     │               │
│  │  │   │                       │      ●        │     │               │
│  │  │   │                       │               │     │               │
│  │  │   └───────────────────────┘               │     │               │
│  │  └───────────────────────────────────────────┘     │               │
│  │                                     Halting Problem│               │
│  │                                          ●         │               │
│  └─────────────────────────────────────────────────────┘               │
│                                                                         │
│  NP-Complete = NP ∩ NP-Hard                                           │
│  Some NP-Hard are NOT in NP (e.g., Halting Problem)                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Signifikansi NP-Complete

```
SIGNIFIKANSI NP-COMPLETE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FAKTA PENTING:                                                        │
│                                                                         │
│  Jika SATU SAJA masalah NP-Complete bisa diselesaikan                 │
│  dalam polynomial time, maka SEMUA masalah di NP bisa!                │
│                                                                         │
│  NPC ∈ P → P = NP                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA?                                                               │
│                                                                         │
│  Misalkan SAT ∈ P (ada algoritma O(n^k))                              │
│                                                                         │
│  Untuk setiap masalah NP lain, misal CLIQUE:                          │
│  1. CLIQUE ≤p SAT (definisi NP-Complete)                              │
│  2. Transform CLIQUE instance → SAT instance dalam O(n^j)             │
│  3. Solve SAT dalam O(n^k)                                            │
│  4. Total: O(n^j) + O(n^k) = polynomial!                              │
│                                                                         │
│  → CLIQUE ∈ P, begitu juga semua masalah NP lainnya                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLIKASI PRAKTIS:                                                     │
│                                                                         │
│  Jika masalah Anda adalah NP-Complete:                                │
│  ✗ Kemungkinan TIDAK ada algoritma polynomial                         │
│  ✓ Fokus pada: approximation, heuristic, special cases                │
│  ✓ Tidak perlu merasa gagal - masalah memang sulit!                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Masalah NP-Complete Klasik

### 5.1 SAT (Boolean Satisfiability)

```
SAT - SATISFIABILITY PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan formula Boolean dalam CNF (Conjunctive Normal Form),        │
│  apakah ada assignment variabel yang membuat formula TRUE?             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CNF (Conjunctive Normal Form):                                        │
│  (clause₁) ∧ (clause₂) ∧ ... ∧ (clauseₘ)                              │
│                                                                         │
│  Clause: disjunction of literals                                       │
│  Literal: variable atau negasinya                                      │
│                                                                         │
│  CONTOH:                                                                │
│  (x₁ ∨ ¬x₂) ∧ (¬x₁ ∨ x₂ ∨ x₃) ∧ (¬x₃)                               │
│                                                                         │
│  Satisfiable? x₁=TRUE, x₂=TRUE, x₃=FALSE                              │
│  Check: (T ∨ F) ∧ (F ∨ T ∨ F) ∧ (T) = T ∧ T ∧ T = TRUE               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VARIAN:                                                                │
│                                                                         │
│  • SAT: General CNF formula                      [NP-Complete]         │
│  • 3-SAT: Setiap clause punya tepat 3 literal   [NP-Complete]         │
│  • 2-SAT: Setiap clause punya tepat 2 literal   [P - O(n)]            │
│  • Horn-SAT: Setiap clause punya ≤1 literal positif [P]              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COOK-LEVIN THEOREM (1971):                                            │
│  SAT adalah NP-Complete                                                │
│                                                                         │
│  Ini adalah masalah NP-Complete PERTAMA yang dibuktikan!              │
│  Semua masalah NP lain dapat direduksi ke SAT.                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 3-SAT

```python
# 3-SAT EXAMPLE

def verify_3sat(formula, assignment):
    """
    Verifikasi apakah assignment memuaskan formula 3-SAT
    formula: list of clauses, each clause is list of (var, negated)
    assignment: dict {var: True/False}
    
    Time: O(m) dimana m = jumlah clause - POLYNOMIAL!
    """
    for clause in formula:
        clause_satisfied = False
        for var, negated in clause:
            value = assignment.get(var, False)
            if negated:
                value = not value
            if value:
                clause_satisfied = True
                break
        if not clause_satisfied:
            return False
    return True


# Contoh
# Formula: (x1 ∨ ¬x2 ∨ x3) ∧ (¬x1 ∨ x2 ∨ ¬x3) ∧ (x1 ∨ x2 ∨ x3)
formula = [
    [('x1', False), ('x2', True), ('x3', False)],   # x1 ∨ ¬x2 ∨ x3
    [('x1', True), ('x2', False), ('x3', True)],    # ¬x1 ∨ x2 ∨ ¬x3
    [('x1', False), ('x2', False), ('x3', False)],  # x1 ∨ x2 ∨ x3
]

assignment = {'x1': True, 'x2': True, 'x3': False}
print(f"Satisfiable: {verify_3sat(formula, assignment)}")

# Verifikasi: O(m) = polynomial
# Solving: O(2^n) brute force - exponential!
```

### 5.3 CLIQUE

```
CLIQUE PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan graph G dan integer k,                                      │
│  apakah ada clique (subgraph lengkap) berukuran ≥ k?                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CLIQUE: Subset vertex dimana SETIAP pasangan terhubung edge           │
│                                                                         │
│       A ─── B                                                           │
│       │╲   ╱│         {A, B, C, D} adalah clique ukuran 4              │
│       │ ╲ ╱ │         Semua pasangan terhubung                         │
│       │  ╳  │                                                          │
│       │ ╱ ╲ │                                                          │
│       │╱   ╲│                                                          │
│       C ─── D                                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VERIFIKASI (Polynomial):                                              │
│  Diberikan subset S, cek apakah ukuran ≥ k dan semua pasangan         │
│  terhubung. Time: O(k²) = polynomial.                                  │
│                                                                         │
│  SOLVE (Exponential):                                                   │
│  Brute force: coba semua subset ukuran k → O(C(n,k)) = O(n^k)         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.4 VERTEX COVER

```
VERTEX COVER PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan graph G dan integer k,                                      │
│  apakah ada vertex cover berukuran ≤ k?                               │
│                                                                         │
│  VERTEX COVER: Subset vertex S sehingga setiap edge                    │
│                memiliki setidaknya satu endpoint di S                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│       A ─── B ─── C                                                    │
│       │     │                                                          │
│       D ─── E                                                           │
│                                                                         │
│  Edges: (A,B), (B,C), (A,D), (D,E), (B,E)                             │
│                                                                         │
│  Vertex Cover: {B, D}                                                   │
│  Cek: (A,B)→B✓, (B,C)→B✓, (A,D)→D✓, (D,E)→D✓, (B,E)→B✓              │
│                                                                         │
│  Minimum Vertex Cover: ukuran 2                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HUBUNGAN DENGAN INDEPENDENT SET:                                       │
│                                                                         │
│  S adalah vertex cover ⟺ V - S adalah independent set                │
│                                                                         │
│  Vertex Cover ukuran k ⟺ Independent Set ukuran n - k                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.5 SUBSET SUM

```
SUBSET SUM PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan set integer S dan target t,                                 │
│  apakah ada subset dari S yang jumlahnya tepat t?                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  S = {3, 7, 1, 8, 2}                                                   │
│  t = 11                                                                 │
│                                                                         │
│  Jawaban: YES, subset {3, 8} atau {3, 7, 1}                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VERIFIKASI (Polynomial):                                              │
│  Diberikan subset, jumlahkan dan bandingkan dengan t                   │
│  Time: O(n)                                                             │
│                                                                         │
│  SOLVE:                                                                 │
│  • Brute force: O(2^n)                                                 │
│  • DP: O(nt) - pseudo-polynomial (polynomial jika t polynomial)       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VARIASI:                                                               │
│  • Partition: Bagi set menjadi 2 subset dengan jumlah sama            │
│  • 0/1 Knapsack: Seperti subset sum tapi dengan optimisasi            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.6 Traveling Salesman Problem (TSP)

```
TRAVELING SALESMAN PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH (Decision Version):                                           │
│  Diberikan weighted complete graph dan integer k,                      │
│  apakah ada Hamiltonian cycle dengan total weight ≤ k?                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HAMILTONIAN CYCLE: Cycle yang mengunjungi setiap vertex tepat sekali │
│                                                                         │
│  CONTOH:                                                                │
│       A ──3── B                                                         │
│      ╱│ ╲   ╱ │                                                        │
│     4 │  5 7  │2                                                        │
│    ╱  │   ╳   │                                                        │
│   D ──1── C───┘                                                        │
│                                                                         │
│  Tour: A → B → C → D → A                                               │
│  Cost: 3 + 2 + 1 + 4 = 10                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VERIFIKASI:                                                            │
│  Diberikan tour, cek apakah mengunjungi semua vertex dan total ≤ k   │
│  Time: O(n)                                                             │
│                                                                         │
│  SOLVE:                                                                 │
│  • Brute force: O(n!)                                                  │
│  • DP (Held-Karp): O(n² 2^n)                                          │
│  • Branch and Bound: bisa lebih cepat praktis                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TSP Optimization adalah NP-Hard (bukan NP-Complete)                  │
│  TSP Decision adalah NP-Complete                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Cara Membuktikan NP-Completeness

### 6.1 Langkah Pembuktian

```
CARA MEMBUKTIKAN MASALAH L ADALAH NP-COMPLETE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH 1: Buktikan L ∈ NP                                           │
│  ─────────────────────────                                             │
│  Tunjukkan ada verifier polynomial-time                                │
│                                                                         │
│  "Diberikan kandidat solusi (certificate), bisa diverifikasi          │
│   dalam polynomial time"                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LANGKAH 2: Buktikan L adalah NP-Hard                                  │
│  ────────────────────────────────────                                  │
│  Pilih masalah NP-Complete yang sudah diketahui, misal A               │
│  Tunjukkan A ≤p L (A dapat direduksi ke L)                            │
│                                                                         │
│  Substeps:                                                              │
│  a) Pilih masalah A yang "mirip" dengan L                              │
│  b) Deskripsikan fungsi transformasi f                                 │
│  c) Buktikan f dapat dihitung dalam polynomial time                    │
│  d) Buktikan: x ∈ A ⟺ f(x) ∈ L                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIAGRAM REDUKSI UMUM:                                                  │
│                                                                         │
│               SAT                                                       │
│                │                                                        │
│                ▼                                                        │
│              3-SAT                                                      │
│         ╱    │    ╲                                                    │
│        ╱     │     ╲                                                   │
│       ▼      ▼      ▼                                                  │
│    CLIQUE  SUBSET  VERTEX                                              │
│       │     SUM    COVER                                               │
│       ▼      │                                                         │
│   INDEPENDENT├──────┐                                                  │
│     SET      │      │                                                  │
│              ▼      ▼                                                  │
│         KNAPSACK  HAMILTONIAN                                          │
│                     │                                                  │
│                     ▼                                                  │
│                    TSP                                                  │
│                                                                         │
│  Panah menunjukkan arah reduksi                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Pembuktian: 3-SAT ≤p CLIQUE

```
REDUKSI 3-SAT → CLIQUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INTUISI:                                                               │
│  Setiap clause di 3-SAT harus memiliki setidaknya 1 literal TRUE       │
│  Pilih 1 literal dari setiap clause → total k literal                 │
│  Literal yang dipilih harus konsisten (tidak kontradiksi)             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KONSTRUKSI:                                                            │
│                                                                         │
│  Diberikan formula 3-SAT dengan k clauses:                             │
│  φ = C₁ ∧ C₂ ∧ ... ∧ Cₖ                                               │
│                                                                         │
│  Buat graph G:                                                          │
│  • Untuk setiap literal di setiap clause, buat vertex                  │
│    (k clauses × 3 literals = 3k vertices)                              │
│  • Hubungkan dua vertex jika:                                          │
│    - Dari clause BERBEDA, DAN                                          │
│    - TIDAK saling kontradiksi (x dan ¬x)                              │
│                                                                         │
│  CLAIM: φ satisfiable ⟺ G punya clique ukuran k                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  φ = (x₁ ∨ x₂ ∨ x₃) ∧ (¬x₁ ∨ ¬x₂ ∨ x₃) ∧ (x₁ ∨ x₂ ∨ ¬x₃)           │
│                                                                         │
│  Clause 1: x₁, x₂, x₃                                                  │
│  Clause 2: ¬x₁, ¬x₂, x₃                                                │
│  Clause 3: x₁, x₂, ¬x₃                                                 │
│                                                                         │
│  Graph (edges antara non-contradicting literals di clause berbeda):   │
│                                                                         │
│  Clique: {x₁ dari C1, ¬x₂ dari C2, x₁ dari C3} → size 3               │
│  Ini mengindikasikan assignment: x₁=T, x₂=F, x₃=don't care            │
│  Formula satisfied!                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POLYNOMIAL TIME:                                                       │
│  • Create 3k vertices: O(k)                                            │
│  • Create edges: O(k²) comparisons                                     │
│  • Total: O(k²) = polynomial ✓                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Menghadapi Masalah NP-Hard

### 7.1 Strategi

```
STRATEGI MENGHADAPI MASALAH NP-HARD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. EXACT ALGORITHMS (untuk input kecil)                               │
│  ─────────────────────────────────────────                             │
│  • Brute force dengan pruning                                          │
│  • Branch and Bound                                                    │
│  • Dynamic Programming (jika ada struktur)                             │
│                                                                         │
│  Contoh: TSP dengan n=20 masih bisa di-solve dalam hitungan detik     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. APPROXIMATION ALGORITHMS                                           │
│  ──────────────────────────────                                        │
│  Algoritma polynomial yang menjamin solusi dalam faktor tertentu       │
│  dari optimal                                                           │
│                                                                         │
│  Contoh: Vertex Cover - 2-approximation                                │
│  "Solusi kita paling buruk 2x ukuran optimal"                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. HEURISTIC / METAHEURISTIC                                          │
│  ─────────────────────────────                                         │
│  Algoritma yang biasanya memberikan solusi bagus, tapi tidak           │
│  ada jaminan kualitas                                                   │
│                                                                         │
│  • Greedy                                                               │
│  • Local Search                                                         │
│  • Simulated Annealing                                                 │
│  • Genetic Algorithm                                                   │
│  • Tabu Search                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. SPECIAL CASES                                                      │
│  ───────────────                                                       │
│  Identifikasi apakah instance Anda adalah kasus khusus yang tractable │
│                                                                         │
│  Contoh:                                                                │
│  • TSP umum: NP-Hard                                                   │
│  • TSP metric: 2-approximable                                          │
│  • TSP Euclidean: PTAS (approximation scheme)                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. FIXED-PARAMETER TRACTABLE (FPT)                                    │
│  ────────────────────────────────────                                  │
│  Jika ada parameter k yang kecil, bisa polynomial dalam n              │
│                                                                         │
│  Contoh: Vertex Cover parameterized by k                               │
│  Complexity: O(2^k × n) - FPT jika k kecil                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Contoh Approximation

```python
# VERTEX COVER - 2-Approximation Algorithm

def vertex_cover_2approx(graph):
    """
    2-approximation untuk minimum vertex cover
    graph: adjacency list {v: [neighbors]}
    
    Guarantee: Solusi paling buruk 2x optimal
    """
    cover = set()
    edges = set()
    
    # Collect all edges
    for u in graph:
        for v in graph[u]:
            if (v, u) not in edges:
                edges.add((u, v))
    
    # Greedily pick edges and add both endpoints
    for u, v in edges:
        if u not in cover and v not in cover:
            cover.add(u)
            cover.add(v)
    
    return cover


# MENGAPA 2-APPROXIMATION?
"""
Misalkan OPT = minimum vertex cover
Algoritma kita memilih edge yang tidak di-cover
Untuk setiap edge yang dipilih, kita tambahkan 2 vertex
Optimal harus memiliki setidaknya 1 dari 2 vertex ini

Jumlah edge yang dipilih = |ALG| / 2
Optimal ≥ jumlah edge yang dipilih (setiap edge perlu ≥1 vertex)
OPT ≥ |ALG| / 2
|ALG| ≤ 2 × OPT

Jadi ALG adalah 2-approximation!
"""

# Contoh
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'C', 'D'],
    'C': ['A', 'B', 'D'],
    'D': ['B', 'C', 'E'],
    'E': ['D']
}

cover = vertex_cover_2approx(graph)
print(f"Vertex Cover: {cover}")
# Mungkin output: {'B', 'A', 'D', 'C'} atau subset
```

---

## 8. Latihan

### Latihan 1: Klasifikasi
Klasifikasikan masalah berikut ke P, NP-Complete, atau (mungkin) NP-Hard:
1. Mencari shortest path di graph
2. Mencari Hamiltonian path
3. Sorting array
4. Graph coloring dengan 3 warna

### Latihan 2: Verifikasi
Untuk masalah CLIQUE, apa certificate-nya dan bagaimana verifier bekerja?

### Latihan 3: Reduksi
Jelaskan mengapa INDEPENDENT SET ≤p VERTEX COVER.

---

## 9. Ringkasan

```
RINGKASAN NP-COMPLETENESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KELAS KOMPLEKSITAS                                                    │
│  • P: Solvable dalam polynomial time                                   │
│  • NP: Verifiable dalam polynomial time                                │
│  • NP-Hard: ≥ se-sulit semua NP                                       │
│  • NP-Complete: NP ∩ NP-Hard                                          │
│                                                                         │
│  MASALAH NP-COMPLETE KLASIK                                            │
│  ┌────────────────────┬────────────────────────────────────────────┐  │
│  │ Problem            │ Description                                │  │
│  ├────────────────────┼────────────────────────────────────────────┤  │
│  │ SAT / 3-SAT        │ Boolean formula satisfiability             │  │
│  │ CLIQUE             │ Complete subgraph of size k                │  │
│  │ VERTEX COVER       │ Cover all edges with k vertices            │  │
│  │ INDEPENDENT SET    │ k vertices with no edges                   │  │
│  │ SUBSET SUM         │ Subset summing to target                   │  │
│  │ HAMILTONIAN CYCLE  │ Cycle visiting all vertices once           │  │
│  │ TSP (decision)     │ Tour of cost ≤ k                           │  │
│  │ GRAPH COLORING     │ Color with k colors                        │  │
│  └────────────────────┴────────────────────────────────────────────┘  │
│                                                                         │
│  CARA MEMBUKTIKAN NP-COMPLETE                                          │
│  1. Buktikan L ∈ NP (ada poly-time verifier)                          │
│  2. Pilih masalah NPC yang diketahui, misal A                         │
│  3. Tunjukkan A ≤p L (reduksi polynomial)                             │
│                                                                         │
│  MENGHADAPI MASALAH NP-HARD                                            │
│  • Exact algorithm (input kecil)                                       │
│  • Approximation algorithm                                             │
│  • Heuristic / metaheuristic                                          │
│  • Special cases                                                       │
│  • Fixed-parameter tractable                                           │
│                                                                         │
│  P vs NP                                                               │
│  • Apakah P = NP? TIDAK DIKETAHUI                                     │
│  • Mayoritas percaya P ≠ NP                                           │
│  • Clay Mathematics Institute: $1 million prize                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Garey, M. & Johnson, D. "Computers and Intractability: A Guide to NP-Completeness"
2. Cormen, T.H. et al. "Introduction to Algorithms" Chapter 34
3. Arora, S. & Barak, B. "Computational Complexity: A Modern Approach"
4. Sipser, M. "Introduction to the Theory of Computation"
5. MIT OpenCourseWare - Computational Complexity
