# String Matching Algorithms
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate to Advanced
**Keywords:** string matching, pattern matching, naive, KMP, Knuth-Morris-Pratt, Rabin-Karp, Boyer-Moore, Z-algorithm, suffix array, trie

---

## 1. Pengantar String Matching

### 1.1 Definisi Masalah

```
STRING MATCHING PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan:                                                             │
│  • Text T dengan panjang n                                             │
│  • Pattern P dengan panjang m                                          │
│                                                                         │
│  Temukan semua kemunculan P di dalam T                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  Text:    A B A B C A B A B A B                                        │
│  Pattern: A B A B                                                       │
│                                                                         │
│  Kemunculan di posisi: 0, 5, 7                                         │
│                                                                         │
│  Position 0:  A B A B C A B A B A B                                    │
│               ─────────                                                 │
│               A B A B   ✓                                              │
│                                                                         │
│  Position 5:  A B A B C A B A B A B                                    │
│                         ─────────                                       │
│                         A B A B   ✓                                    │
│                                                                         │
│  Position 7:  A B A B C A B A B A B                                    │
│                             ─────────                                   │
│                             A B A B   ✓                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  APLIKASI:                                                              │
│  • Text editor (Find & Replace)                                        │
│  • Search engine                                                       │
│  • Bioinformatika (DNA sequence)                                       │
│  • Plagiarism detection                                                │
│  • Spam filter                                                         │
│  • Network intrusion detection                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Overview Algoritma

```
PERBANDINGAN ALGORITMA STRING MATCHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────┬────────────────┬─────────────┬──────────────────┐  │
│  │ Algoritma      │ Preprocessing  │ Matching    │ Space            │  │
│  ├────────────────┼────────────────┼─────────────┼──────────────────┤  │
│  │ Naive          │ O(1)           │ O(nm)       │ O(1)             │  │
│  │ KMP            │ O(m)           │ O(n)        │ O(m)             │  │
│  │ Rabin-Karp     │ O(m)           │ O(n) avg    │ O(1)             │  │
│  │ Boyer-Moore    │ O(m + σ)       │ O(n/m) best │ O(m + σ)         │  │
│  │ Z-Algorithm    │ O(m)           │ O(n)        │ O(n + m)         │  │
│  └────────────────┴────────────────┴─────────────┴──────────────────┘  │
│                                                                         │
│  n = panjang text                                                      │
│  m = panjang pattern                                                   │
│  σ = ukuran alphabet                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REKOMENDASI PENGGUNAAN:                                               │
│  • Simple/short: Naive                                                 │
│  • General purpose: KMP                                                │
│  • Multiple patterns: Rabin-Karp                                       │
│  • English text: Boyer-Moore                                           │
│  • Competitive programming: Z-Algorithm                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Naive Algorithm

### 2.1 Konsep

```
NAIVE STRING MATCHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP: Brute Force                                                  │
│  Coba cocokkan pattern di setiap posisi text                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Text:    A B C A B D A B C                                            │
│  Pattern: A B C                                                         │
│                                                                         │
│  Pos 0: A B C A B D A B C                                              │
│         A B C           ✓ Match!                                       │
│                                                                         │
│  Pos 1: A B C A B D A B C                                              │
│           A B C         ✗ (B ≠ A)                                     │
│                                                                         │
│  Pos 2: A B C A B D A B C                                              │
│             A B C       ✗ (C ≠ A)                                     │
│                                                                         │
│  Pos 3: A B C A B D A B C                                              │
│               A B C     ✗ (B ≠ C)                                     │
│                                                                         │
│  ... dan seterusnya                                                    │
│                                                                         │
│  Pos 6: A B C A B D A B C                                              │
│                     A B C  ✓ Match!                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Implementasi

```python
# NAIVE STRING MATCHING

def naive_search(text, pattern):
    """
    Cari semua kemunculan pattern di text
    Return: list posisi kemunculan
    """
    n, m = len(text), len(pattern)
    positions = []
    
    for i in range(n - m + 1):  # Coba setiap posisi
        match = True
        for j in range(m):
            if text[i + j] != pattern[j]:
                match = False
                break
        
        if match:
            positions.append(i)
    
    return positions


# Versi lebih Pythonic
def naive_search_pythonic(text, pattern):
    """Menggunakan slicing"""
    positions = []
    m = len(pattern)
    
    for i in range(len(text) - m + 1):
        if text[i:i+m] == pattern:
            positions.append(i)
    
    return positions


# Contoh
text = "ABABCABABAB"
pattern = "ABAB"
print(f"Pattern '{pattern}' ditemukan di posisi: {naive_search(text, pattern)}")
# Output: [0, 5, 7]

# Kompleksitas:
# - Best case: O(n) jika mismatch selalu di karakter pertama
# - Worst case: O(nm) jika banyak partial match
# - Contoh worst: text = "AAAAAAA", pattern = "AAAB"
```

---

## 3. Knuth-Morris-Pratt (KMP)

### 3.1 Konsep KMP

```
KNUTH-MORRIS-PRATT ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDE UTAMA:                                                            │
│  Ketika terjadi mismatch, JANGAN mulai dari awal!                      │
│  Gunakan informasi dari karakter yang sudah di-match                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KONSEP: Failure Function / Prefix Function / LPS Array               │
│                                                                         │
│  LPS[i] = Panjang prefix terpanjang dari pattern[0..i]                │
│           yang juga merupakan suffix dari pattern[0..i]                │
│           (tidak termasuk seluruh string)                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  Pattern: A B A B C A B A B                                            │
│  Index:   0 1 2 3 4 5 6 7 8                                            │
│  LPS:     0 0 1 2 0 1 2 3 4                                            │
│                                                                         │
│  LPS[3] = 2 karena:                                                    │
│  pattern[0..3] = "ABAB"                                                │
│  Prefix "AB" = Suffix "AB" → panjang 2                                │
│                                                                         │
│  LPS[7] = 3 karena:                                                    │
│  pattern[0..7] = "ABABCABA"                                            │
│  Prefix "ABA" = Suffix "ABA" → panjang 3                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA BERGUNA?                                                       │
│                                                                         │
│  Text:    A B A B A B C                                                │
│  Pattern: A B A B C                                                     │
│                                                                         │
│  Posisi 0: A B A B A B C                                              │
│            A B A B C                                                   │
│                    ↑ Mismatch di index 4 (A ≠ C)                      │
│                                                                         │
│  Naive: mulai lagi dari posisi 1                                       │
│  KMP:   pattern[0..3] = "ABAB", LPS[3] = 2                            │
│         → kita tahu "AB" sudah match                                  │
│         → geser pattern sehingga "AB" di depan align                   │
│                                                                         │
│  Text:    A B A B A B C                                                │
│  Pattern:     A B A B C                                                │
│               ↑ Lanjut dari sini, bukan dari awal!                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Implementasi

```python
# KMP ALGORITHM

def compute_lps(pattern):
    """
    Compute Longest Proper Prefix which is also Suffix (LPS) array
    """
    m = len(pattern)
    lps = [0] * m
    
    length = 0  # Panjang prefix sebelumnya
    i = 1
    
    while i < m:
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        else:
            if length != 0:
                # Gunakan LPS sebelumnya untuk skip
                length = lps[length - 1]
            else:
                lps[i] = 0
                i += 1
    
    return lps


def kmp_search(text, pattern):
    """
    KMP string matching algorithm
    """
    n, m = len(text), len(pattern)
    
    if m == 0:
        return []
    
    lps = compute_lps(pattern)
    positions = []
    
    i = 0  # Index untuk text
    j = 0  # Index untuk pattern
    
    while i < n:
        if text[i] == pattern[j]:
            i += 1
            j += 1
            
            if j == m:
                # Pattern ditemukan!
                positions.append(i - j)
                j = lps[j - 1]  # Lanjut cari kemunculan berikutnya
        else:
            if j != 0:
                j = lps[j - 1]  # Skip menggunakan LPS
            else:
                i += 1
    
    return positions


# Contoh
pattern = "ABABCABAB"
print(f"Pattern: {pattern}")
print(f"LPS: {compute_lps(pattern)}")

text = "ABABDABACDABABCABABABABCABAB"
positions = kmp_search(text, "ABABCABAB")
print(f"Ditemukan di posisi: {positions}")

# Kompleksitas:
# - Preprocessing (LPS): O(m)
# - Matching: O(n)
# - Total: O(n + m)
# - Space: O(m)
```

### 3.3 Visualisasi LPS

```
VISUALISASI PEMBANGUNAN LPS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pattern: A A B A A B A A A                                            │
│  Index:   0 1 2 3 4 5 6 7 8                                            │
│                                                                         │
│  i=1: pattern[1]='A' = pattern[0]='A' → lps[1] = 1                    │
│       A A                                                               │
│       ↑ prefix = suffix = "A"                                          │
│                                                                         │
│  i=2: pattern[2]='B' ≠ pattern[1]='A'                                 │
│       length=1 → length = lps[0] = 0                                   │
│       pattern[2]='B' ≠ pattern[0]='A' → lps[2] = 0                    │
│                                                                         │
│  i=3: pattern[3]='A' = pattern[0]='A' → lps[3] = 1                    │
│                                                                         │
│  i=4: pattern[4]='A' = pattern[1]='A' → lps[4] = 2                    │
│       A A B A A                                                         │
│       ↑─↑     ↑─↑  prefix = suffix = "AA"                              │
│                                                                         │
│  i=5: pattern[5]='B' = pattern[2]='B' → lps[5] = 3                    │
│       A A B A A B                                                       │
│       ↑───↑   ↑───↑  prefix = suffix = "AAB"                          │
│                                                                         │
│  i=6: pattern[6]='A' = pattern[3]='A' → lps[6] = 4                    │
│       A A B A A B A                                                     │
│       ↑─────↑   ↑─────↑  prefix = suffix = "AABA"                      │
│                                                                         │
│  i=7: pattern[7]='A' = pattern[4]='A' → lps[7] = 5                    │
│                                                                         │
│  i=8: pattern[8]='A' ≠ pattern[5]='B'                                 │
│       length=5 → length = lps[4] = 2                                   │
│       pattern[8]='A' ≠ pattern[2]='B'                                 │
│       length=2 → length = lps[1] = 1                                   │
│       pattern[8]='A' = pattern[1]='A' → lps[8] = 2                    │
│                                                                         │
│  LPS = [0, 1, 0, 1, 2, 3, 4, 5, 2]                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Rabin-Karp Algorithm

### 4.1 Konsep

```
RABIN-KARP ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDE UTAMA:                                                            │
│  Gunakan HASHING untuk mempercepat perbandingan                        │
│                                                                         │
│  Jika hash(text[i:i+m]) != hash(pattern)                               │
│     → Pasti tidak match                                                │
│  Jika hash sama                                                         │
│     → Mungkin match, perlu verifikasi (menghindari collision)          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROLLING HASH:                                                          │
│  Kunci efisiensi adalah menghitung hash window berikutnya              │
│  dalam O(1) dari hash sebelumnya                                       │
│                                                                         │
│  hash(s[0:m]) = s[0]*d^(m-1) + s[1]*d^(m-2) + ... + s[m-1]*d^0        │
│                                                                         │
│  Untuk window berikutnya s[1:m+1]:                                     │
│  hash(s[1:m+1]) = (hash(s[0:m]) - s[0]*d^(m-1)) * d + s[m]             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH ROLLING HASH:                                                   │
│                                                                         │
│  d = 10 (base)                                                          │
│  "234" = 2*100 + 3*10 + 4 = 234                                        │
│                                                                         │
│  Untuk mendapat hash "345" dari "234":                                 │
│  (234 - 2*100) * 10 + 5 = 34 * 10 + 5 = 345                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KELEBIHAN:                                                             │
│  • Mudah dimodifikasi untuk multiple pattern matching                  │
│  • Cocok untuk approximate matching                                    │
│                                                                         │
│  KEKURANGAN:                                                            │
│  • Hash collision dapat menyebabkan worst case O(nm)                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Implementasi

```python
# RABIN-KARP ALGORITHM

def rabin_karp(text, pattern, d=256, q=101):
    """
    Rabin-Karp string matching dengan rolling hash
    d: base (ukuran alphabet)
    q: modulo (bilangan prima untuk mengurangi collision)
    """
    n, m = len(text), len(pattern)
    
    if m > n:
        return []
    
    # Hitung h = d^(m-1) mod q
    h = pow(d, m - 1, q)
    
    # Hitung hash pattern dan window pertama text
    pattern_hash = 0
    text_hash = 0
    
    for i in range(m):
        pattern_hash = (d * pattern_hash + ord(pattern[i])) % q
        text_hash = (d * text_hash + ord(text[i])) % q
    
    positions = []
    
    for i in range(n - m + 1):
        # Jika hash sama, verifikasi character by character
        if pattern_hash == text_hash:
            if text[i:i+m] == pattern:
                positions.append(i)
        
        # Hitung hash window berikutnya (rolling)
        if i < n - m:
            text_hash = (d * (text_hash - ord(text[i]) * h) + ord(text[i + m])) % q
            
            # Pastikan hash positif
            if text_hash < 0:
                text_hash += q
    
    return positions


# Multiple Pattern Matching
def rabin_karp_multiple(text, patterns, d=256, q=101):
    """
    Cari multiple patterns sekaligus
    """
    n = len(text)
    result = {p: [] for p in patterns}
    
    # Group patterns by length
    by_length = {}
    for p in patterns:
        m = len(p)
        if m not in by_length:
            by_length[m] = []
        by_length[m].append(p)
    
    for m, pattern_group in by_length.items():
        if m > n:
            continue
        
        # Hitung hash semua pattern dengan panjang m
        pattern_hashes = {}
        for p in pattern_group:
            h = 0
            for c in p:
                h = (d * h + ord(c)) % q
            pattern_hashes[h] = pattern_hashes.get(h, []) + [p]
        
        # Rolling hash untuk text
        h_val = pow(d, m - 1, q)
        text_hash = 0
        for i in range(m):
            text_hash = (d * text_hash + ord(text[i])) % q
        
        for i in range(n - m + 1):
            if text_hash in pattern_hashes:
                for p in pattern_hashes[text_hash]:
                    if text[i:i+m] == p:
                        result[p].append(i)
            
            if i < n - m:
                text_hash = (d * (text_hash - ord(text[i]) * h_val) + ord(text[i + m])) % q
                if text_hash < 0:
                    text_hash += q
    
    return result


# Contoh
text = "AABAACAADAABAABA"
pattern = "AABA"
print(f"Pattern '{pattern}' ditemukan di: {rabin_karp(text, pattern)}")

patterns = ["AABA", "CAA", "DAA"]
result = rabin_karp_multiple(text, patterns)
print(f"Multiple patterns: {result}")

# Kompleksitas:
# - Average: O(n + m)
# - Worst case (banyak collision): O(nm)
```

---

## 5. Boyer-Moore Algorithm

### 5.1 Konsep

```
BOYER-MOORE ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDE UTAMA:                                                            │
│  1. Bandingkan dari KANAN ke KIRI                                      │
│  2. Gunakan informasi mismatch untuk skip lebih banyak                 │
│                                                                         │
│  DUA HEURISTIC:                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. BAD CHARACTER RULE                                                 │
│  ───────────────────────                                               │
│  Ketika mismatch, geser pattern sehingga karakter yang mismatch        │
│  align dengan kemunculan terakhirnya di pattern                        │
│                                                                         │
│  Text:    G C A A T G C C T A T G T G                                  │
│  Pattern:     T A T G T G                                              │
│                     ↑ Mismatch: 'C' di text                            │
│                                                                         │
│  'C' tidak ada di pattern → geser pattern melewati 'C'                │
│                                                                         │
│  Text:    G C A A T G C C T A T G T G                                  │
│  Pattern:               T A T G T G                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. GOOD SUFFIX RULE                                                   │
│  ─────────────────────                                                 │
│  Ketika mismatch, jika ada suffix yang sudah match,                    │
│  geser pattern sehingga suffix tersebut align dengan                   │
│  kemunculannya yang lain di pattern                                    │
│                                                                         │
│  Text:    ... X A B C A B C ...                                        │
│  Pattern:     C A B C A B C                                            │
│                 ↑ Mismatch di sini                                     │
│                   ───────                                               │
│                   "BCABC" sudah match                                   │
│                                                                         │
│  Cari "BCABC" atau prefix yang match dengan suffix-nya                 │
│  di tempat lain dalam pattern                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNGGULAN:                                                            │
│  • Best case: O(n/m) - sublinear!                                      │
│  • Sangat cepat untuk alphabet besar (English text)                    │
│  • Pattern panjang = lebih cepat (lebih banyak skip)                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Implementasi (Bad Character Rule)

```python
# BOYER-MOORE (Bad Character Rule Only)

def boyer_moore_bc(text, pattern):
    """
    Boyer-Moore dengan Bad Character Rule
    """
    n, m = len(text), len(pattern)
    
    if m > n:
        return []
    
    # Preprocess: Bad Character Table
    # bad_char[c] = posisi terakhir karakter c di pattern
    bad_char = {}
    for i in range(m):
        bad_char[pattern[i]] = i
    
    positions = []
    i = 0  # Posisi di text
    
    while i <= n - m:
        j = m - 1  # Mulai dari kanan pattern
        
        # Match dari kanan ke kiri
        while j >= 0 and pattern[j] == text[i + j]:
            j -= 1
        
        if j < 0:
            # Pattern ditemukan!
            positions.append(i)
            # Geser pattern
            if i + m < n:
                i += m - bad_char.get(text[i + m], -1)
            else:
                i += 1
        else:
            # Mismatch
            char = text[i + j]
            bc_shift = j - bad_char.get(char, -1)
            i += max(1, bc_shift)
    
    return positions


# Boyer-Moore dengan Good Suffix dan Bad Character
def boyer_moore_full(text, pattern):
    """
    Full Boyer-Moore dengan Good Suffix dan Bad Character rules
    """
    n, m = len(text), len(pattern)
    
    if m > n:
        return []
    
    # Bad Character preprocessing
    bad_char = {}
    for i in range(m):
        bad_char[pattern[i]] = i
    
    # Good Suffix preprocessing
    # suffix[i] = length of longest suffix of pattern[i:] that matches a suffix
    suffix = [0] * m
    suffix[m - 1] = m
    
    g = m - 1
    f = 0
    for i in range(m - 2, -1, -1):
        if i > g and suffix[i + m - 1 - f] < i - g:
            suffix[i] = suffix[i + m - 1 - f]
        else:
            if i < g:
                g = i
            f = i
            while g >= 0 and pattern[g] == pattern[g + m - 1 - f]:
                g -= 1
            suffix[i] = f - g
    
    # Good suffix shift table
    good_suffix = [m] * m
    
    j = 0
    for i in range(m - 1, -1, -1):
        if suffix[i] == i + 1:
            while j < m - 1 - i:
                if good_suffix[j] == m:
                    good_suffix[j] = m - 1 - i
                j += 1
    
    for i in range(m - 1):
        good_suffix[m - 1 - suffix[i]] = m - 1 - i
    
    # Searching
    positions = []
    i = 0
    
    while i <= n - m:
        j = m - 1
        while j >= 0 and pattern[j] == text[i + j]:
            j -= 1
        
        if j < 0:
            positions.append(i)
            i += good_suffix[0]
        else:
            bc_shift = j - bad_char.get(text[i + j], -1)
            gs_shift = good_suffix[j]
            i += max(bc_shift, gs_shift)
    
    return positions


# Contoh
text = "HERE IS A SIMPLE EXAMPLE"
pattern = "EXAMPLE"
print(f"Boyer-Moore: {boyer_moore_bc(text, pattern)}")

# Kompleksitas:
# - Preprocessing: O(m + σ)
# - Best case: O(n/m) - sublinear!
# - Worst case: O(nm)
# - Average: O(n) untuk natural language text
```

---

## 6. Z-Algorithm

### 6.1 Konsep

```
Z-ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Z-ARRAY:                                                               │
│  Z[i] = panjang substring terpanjang starting di i yang               │
│         merupakan prefix dari string                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│  String: a a b a a c d a a b a a b                                     │
│  Index:  0 1 2 3 4 5 6 7 8 9 10 11 12                                  │
│  Z:      - 1 0 2 1 0 0 5 1 0 2  1  0                                   │
│                                                                         │
│  Z[1] = 1: "a" = prefix "a"                                            │
│  Z[3] = 2: "aa" = prefix "aa"                                          │
│  Z[7] = 5: "aabaa" = prefix "aabaa"                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNTUK STRING MATCHING:                                                 │
│  Gabungkan: P + "$" + T                                                │
│                                                                         │
│  Contoh:                                                                │
│  Pattern = "aab"                                                        │
│  Text = "baabaa"                                                        │
│  Combined = "aab$baabaa"                                               │
│                                                                         │
│  Jika Z[i] == len(pattern), berarti pattern ditemukan di              │
│  posisi i - len(pattern) - 1                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Implementasi

```python
# Z-ALGORITHM

def compute_z_array(s):
    """
    Compute Z-array untuk string s
    """
    n = len(s)
    z = [0] * n
    
    # [l, r] adalah Z-box window yang sudah diketahui
    l, r = 0, 0
    
    for i in range(1, n):
        if i < r:
            # i ada di dalam Z-box
            z[i] = min(r - i, z[i - l])
        
        # Extend Z[i]
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        
        # Update Z-box jika perlu
        if i + z[i] > r:
            l, r = i, i + z[i]
    
    return z


def z_search(text, pattern):
    """
    String matching menggunakan Z-algorithm
    """
    combined = pattern + "$" + text
    z = compute_z_array(combined)
    
    m = len(pattern)
    positions = []
    
    for i in range(m + 1, len(combined)):
        if z[i] == m:
            positions.append(i - m - 1)
    
    return positions


# Contoh
text = "aabaabaab"
pattern = "aab"
print(f"Z-search: {z_search(text, pattern)}")

s = "aabaacdaabaabcd"
z = compute_z_array(s)
print(f"String: {s}")
print(f"Z-array: {z}")

# Kompleksitas: O(n + m)
```

---

## 7. Trie (Prefix Tree)

### 7.1 Konsep dan Implementasi

```python
# TRIE - PREFIX TREE

class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.count = 0  # Untuk counting


class Trie:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        """Insert word ke trie"""
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
        node.count += 1
    
    def search(self, word):
        """Cek apakah word ada di trie"""
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end
    
    def starts_with(self, prefix):
        """Cek apakah ada word dengan prefix ini"""
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
    
    def words_with_prefix(self, prefix):
        """Return semua word yang dimulai dengan prefix"""
        node = self.root
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]
        
        # DFS untuk mengumpulkan semua word
        result = []
        
        def dfs(node, current):
            if node.is_end:
                result.append(current)
            for char, child in node.children.items():
                dfs(child, current + char)
        
        dfs(node, prefix)
        return result


# Contoh
trie = Trie()
words = ["apple", "app", "application", "apt", "banana"]
for w in words:
    trie.insert(w)

print(f"search('app'): {trie.search('app')}")
print(f"search('appl'): {trie.search('appl')}")
print(f"starts_with('app'): {trie.starts_with('app')}")
print(f"words_with_prefix('app'): {trie.words_with_prefix('app')}")

# Kompleksitas:
# - Insert: O(m) dimana m = panjang word
# - Search: O(m)
# - Prefix search: O(m + k) dimana k = jumlah hasil
```

### 7.2 Visualisasi Trie

```
VISUALISASI TRIE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Words: "app", "apple", "apt", "banana"                                │
│                                                                         │
│                        (root)                                           │
│                       /      \                                          │
│                      a        b                                         │
│                      |        |                                         │
│                      p        a                                         │
│                     / \       |                                         │
│                    p   t*     n                                         │
│                    |          |                                         │
│                   (*)         a                                         │
│                    |          |                                         │
│                    l          n                                         │
│                    |          |                                         │
│                    e*         a*                                        │
│                                                                         │
│  (*) = is_end = True                                                   │
│                                                                         │
│  APLIKASI TRIE:                                                         │
│  • Autocomplete                                                        │
│  • Spell checker                                                        │
│  • IP routing (CIDR)                                                   │
│  • Dictionary implementation                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aho-Corasick (Multiple Pattern Matching)

### 8.1 Konsep dan Implementasi

```python
from collections import deque

# AHO-CORASICK ALGORITHM
# Multiple pattern matching dalam O(n + m + z)
# n = text length, m = total pattern length, z = number of matches

class AhoCorasick:
    def __init__(self):
        self.goto = [{}]          # Goto function (trie)
        self.fail = [0]           # Failure function
        self.output = [[]]        # Output function (patterns that end here)
    
    def add_pattern(self, pattern, pattern_id):
        """Add pattern to trie"""
        state = 0
        for char in pattern:
            if char not in self.goto[state]:
                self.goto.append({})
                self.fail.append(0)
                self.output.append([])
                self.goto[state][char] = len(self.goto) - 1
            state = self.goto[state][char]
        self.output[state].append(pattern_id)
    
    def build(self):
        """Build failure function using BFS"""
        queue = deque()
        
        # Initialize failure for depth 1
        for char, state in self.goto[0].items():
            queue.append(state)
            self.fail[state] = 0
        
        # BFS
        while queue:
            r = queue.popleft()
            for char, s in self.goto[r].items():
                queue.append(s)
                
                # Find failure state
                state = self.fail[r]
                while state != 0 and char not in self.goto[state]:
                    state = self.fail[state]
                
                self.fail[s] = self.goto[state].get(char, 0)
                if self.fail[s] == s:
                    self.fail[s] = 0
                
                # Merge output
                self.output[s] = self.output[s] + self.output[self.fail[s]]
    
    def search(self, text):
        """Search for all patterns in text"""
        state = 0
        results = []
        
        for i, char in enumerate(text):
            while state != 0 and char not in self.goto[state]:
                state = self.fail[state]
            state = self.goto[state].get(char, 0)
            
            if self.output[state]:
                for pattern_id in self.output[state]:
                    results.append((i, pattern_id))
        
        return results


# Contoh
patterns = ["he", "she", "his", "hers"]
text = "ahishers"

ac = AhoCorasick()
for i, p in enumerate(patterns):
    ac.add_pattern(p, i)
ac.build()

matches = ac.search(text)
print("Matches:")
for end_pos, pattern_id in matches:
    p = patterns[pattern_id]
    start = end_pos - len(p) + 1
    print(f"  Pattern '{p}' at position {start}")

# Output:
# Pattern 'his' at position 1
# Pattern 'she' at position 3
# Pattern 'he' at position 4
# Pattern 'hers' at position 4
```

---

## 9. Latihan

### Latihan 1: KMP
Bangun LPS array untuk pattern "AABAACAABAA" dan cari pattern di text "AABAACAADAABAABA".

### Latihan 2: Implementasi
Implementasikan fungsi untuk menghitung jumlah kemunculan pattern (overlapping) menggunakan algoritma pilihan Anda.

### Latihan 3: Wildcard Matching
Implementasikan pattern matching dengan wildcard:
- '?' matches any single character
- '*' matches any sequence of characters

---

## 10. Ringkasan

```
RINGKASAN STRING MATCHING ALGORITHMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SINGLE PATTERN MATCHING                                               │
│  ┌────────────────┬──────────────┬───────────────────────────────────┐ │
│  │ Algorithm      │ Complexity   │ Best For                          │ │
│  ├────────────────┼──────────────┼───────────────────────────────────┤ │
│  │ Naive          │ O(nm)        │ Simple, short patterns            │ │
│  │ KMP            │ O(n + m)     │ General purpose, streaming        │ │
│  │ Rabin-Karp     │ O(n + m) avg │ Multiple patterns, approximate    │ │
│  │ Boyer-Moore    │ O(n/m) best  │ Long patterns, large alphabet     │ │
│  │ Z-Algorithm    │ O(n + m)     │ Simple implementation             │ │
│  └────────────────┴──────────────┴───────────────────────────────────┘ │
│                                                                         │
│  MULTIPLE PATTERN MATCHING                                             │
│  • Rabin-Karp: Rolling hash untuk setiap pattern length                │
│  • Aho-Corasick: Automaton-based, O(n + m + z)                        │
│  • Trie: Prefix matching, autocomplete                                 │
│                                                                         │
│  KEY CONCEPTS                                                          │
│  • KMP: LPS/Failure function untuk skip                               │
│  • Rabin-Karp: Rolling hash untuk O(1) window hash                    │
│  • Boyer-Moore: Right-to-left comparison, skip heuristics             │
│  • Z-Algorithm: Z-array untuk prefix matching                         │
│                                                                         │
│  PREPROCESSING vs MATCHING                                             │
│  • Preprocessing: O(m) atau O(m + σ)                                  │
│  • Matching: O(n) atau O(n/m) best case                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms" Chapter 32
2. Sedgewick, R. & Wayne, K. "Algorithms" Chapter 5.3
3. Gusfield, D. "Algorithms on Strings, Trees, and Sequences"
4. MIT OpenCourseWare - String Algorithms
5. CP-Algorithms - String Processing
