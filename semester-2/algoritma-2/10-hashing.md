# Hashing dan Hash Table
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** hash table, hash function, collision, chaining, open addressing, load factor

---

## 1. Pendahuluan

```
HASHING - AKSES DATA O(1)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Bagaimana mencari data dengan SANGAT CEPAT?                           │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌─────────────────────┬─────────────┬───────────────┐                 │
│  │   STRUKTUR DATA     │   SEARCH    │    INSERT     │                 │
│  ├─────────────────────┼─────────────┼───────────────┤                 │
│  │ Array (unsorted)    │   O(n)      │     O(1)      │                 │
│  │ Array (sorted)      │   O(log n)  │     O(n)      │                 │
│  │ Linked List         │   O(n)      │     O(1)      │                 │
│  │ BST                 │   O(log n)  │     O(log n)  │                 │
│  │ Hash Table          │   O(1)*     │     O(1)*     │                 │
│  └─────────────────────┴─────────────┴───────────────┘                 │
│  * average case                                                         │
│                                                                         │
│  KONSEP HASHING:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       KEY            HASH FUNCTION           INDEX              │   │
│  │      "John"    ─────────────────────→    hash("John") = 3      │   │
│  │                                                                  │   │
│  │  ┌───────────────────────────────────┐                          │   │
│  │  │  0  │  1  │  2  │  3  │  4  │  5  │                          │   │
│  │  │     │     │     │John │     │     │                          │   │
│  │  └───────────────────────────────────┘                          │   │
│  │                      ↑                                          │   │
│  │               Langsung akses!                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN:                                                              │
│  1. Hash Table: Array untuk menyimpan data                             │
│  2. Hash Function: Fungsi untuk mengubah key → index                  │
│  3. Collision Resolution: Cara menangani key dengan index sama        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Hash Function

```
HASH FUNCTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Fungsi yang mengubah KEY menjadi INDEX (0 sampai table_size-1)        │
│                                                                         │
│  SYARAT HASH FUNCTION YANG BAIK:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DETERMINISTIK                                               │   │
│  │     Key yang sama SELALU menghasilkan index yang sama           │   │
│  │                                                                  │   │
│  │  2. DISTRIBUSI MERATA                                           │   │
│  │     Keys tersebar merata di seluruh table                       │   │
│  │                                                                  │   │
│  │  3. CEPAT DIHITUNG                                              │   │
│  │     O(1) atau O(k) dimana k = panjang key                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HASH FUNCTION UNTUK INTEGER:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Division Method (paling umum)                               │   │
│  │  int hash(int key, int tableSize) {                             │   │
│  │      return key % tableSize;                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Contoh: tableSize = 10                                         │   │
│  │  hash(25) = 25 % 10 = 5                                        │   │
│  │  hash(37) = 37 % 10 = 7                                        │   │
│  │  hash(15) = 15 % 10 = 5  ← COLLISION dengan 25!                │   │
│  │                                                                  │   │
│  │  TIP: Pilih tableSize = bilangan PRIMA                         │   │
│  │       untuk distribusi lebih merata                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HASH FUNCTION UNTUK STRING:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Polynomial Rolling Hash                                     │   │
│  │  unsigned int hashString(char *str, int tableSize) {            │   │
│  │      unsigned int hash = 0;                                     │   │
│  │      int base = 31;    // bilangan prima                       │   │
│  │                                                                  │   │
│  │      while (*str) {                                             │   │
│  │          hash = hash * base + (*str);                          │   │
│  │          str++;                                                 │   │
│  │      }                                                          │   │
│  │      return hash % tableSize;                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Contoh: hash("abc")                                            │   │
│  │  = ((97 * 31 + 98) * 31 + 99) % tableSize                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Collision

```
COLLISION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Ketika DUA KEY berbeda menghasilkan INDEX yang SAMA                   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  tableSize = 10                                                 │   │
│  │                                                                  │   │
│  │  hash(25) = 25 % 10 = 5                                        │   │
│  │  hash(15) = 15 % 10 = 5  ← COLLISION!                          │   │
│  │  hash(35) = 35 % 10 = 5  ← COLLISION!                          │   │
│  │                                                                  │   │
│  │  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐                     │   │
│  │  │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │                     │   │
│  │  │   │   │   │   │   │25?│   │   │   │   │                     │   │
│  │  │   │   │   │   │   │15?│   │   │   │   │                     │   │
│  │  │   │   │   │   │   │35?│   │   │   │   │                     │   │
│  │  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA COLLISION PASTI TERJADI?                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Pigeonhole Principle:                                          │   │
│  │  - Jumlah kemungkinan key: SANGAT BANYAK (misal semua string)  │   │
│  │  - Jumlah slot di table: TERBATAS (misal 1000)                 │   │
│  │                                                                  │   │
│  │  Jika key > tableSize, PASTI ada collision                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI COLLISION:                                                      │
│  1. Chaining (Separate Chaining)                                       │
│  2. Open Addressing (Linear Probing, Quadratic, Double Hashing)        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Chaining (Separate Chaining)

```
SEPARATE CHAINING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Setiap slot di table adalah LINKED LIST                               │
│  Keys dengan hash yang sama disimpan di list yang sama                 │
│                                                                         │
│  VISUALISASI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Index                                                          │   │
│  │   0   →  [10] → NULL                                           │   │
│  │   1   →  NULL                                                   │   │
│  │   2   →  [12] → [22] → [32] → NULL                             │   │
│  │   3   →  [23] → NULL                                           │   │
│  │   4   →  NULL                                                   │   │
│  │   5   →  [25] → [15] → [35] → NULL                             │   │
│  │   ...                                                           │   │
│  │                                                                  │   │
│  │  Keys 12, 22, 32 semua hash ke index 2                         │   │
│  │  Keys 25, 15, 35 semua hash ke index 5                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR DATA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int key;                                                   │   │
│  │      int value;                                                 │   │
│  │      struct Node *next;                                         │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      Node *table[TABLE_SIZE];                                   │   │
│  │      int count;                                                 │   │
│  │  } HashTable;                                                   │   │
│  │                                                                  │   │
│  │  void init(HashTable *ht) {                                     │   │
│  │      ht->count = 0;                                             │   │
│  │      for (int i = 0; i < TABLE_SIZE; i++)                       │   │
│  │          ht->table[i] = NULL;                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Operasi dengan Chaining

```
OPERASI HASH TABLE (CHAINING)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INSERT:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void insert(HashTable *ht, int key, int value) {               │   │
│  │      int index = hash(key);                                     │   │
│  │                                                                  │   │
│  │      // Cek apakah key sudah ada                                │   │
│  │      Node *temp = ht->table[index];                             │   │
│  │      while (temp != NULL) {                                     │   │
│  │          if (temp->key == key) {                                │   │
│  │              temp->value = value;  // update                   │   │
│  │              return;                                            │   │
│  │          }                                                      │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Insert di awal list (O(1))                              │   │
│  │      Node *newNode = createNode(key, value);                    │   │
│  │      newNode->next = ht->table[index];                          │   │
│  │      ht->table[index] = newNode;                                │   │
│  │      ht->count++;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SEARCH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int search(HashTable *ht, int key) {                           │   │
│  │      int index = hash(key);                                     │   │
│  │      Node *temp = ht->table[index];                             │   │
│  │                                                                  │   │
│  │      while (temp != NULL) {                                     │   │
│  │          if (temp->key == key)                                  │   │
│  │              return temp->value;                                │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │      return -1;  // tidak ditemukan                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DELETE:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void delete(HashTable *ht, int key) {                          │   │
│  │      int index = hash(key);                                     │   │
│  │      Node *temp = ht->table[index];                             │   │
│  │      Node *prev = NULL;                                         │   │
│  │                                                                  │   │
│  │      while (temp != NULL && temp->key != key) {                 │   │
│  │          prev = temp;                                           │   │
│  │          temp = temp->next;                                     │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      if (temp == NULL) return;  // tidak ada                   │   │
│  │                                                                  │   │
│  │      if (prev == NULL)                                          │   │
│  │          ht->table[index] = temp->next;                         │   │
│  │      else                                                       │   │
│  │          prev->next = temp->next;                               │   │
│  │                                                                  │   │
│  │      free(temp);                                                │   │
│  │      ht->count--;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Open Addressing

```
OPEN ADDRESSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Semua data disimpan langsung di table (bukan linked list)             │
│  Jika terjadi collision, cari slot kosong berikutnya                   │
│                                                                         │
│  STRUKTUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      int key;                                                   │   │
│  │      int value;                                                 │   │
│  │      int isOccupied;    // 0=empty, 1=occupied, 2=deleted      │   │
│  │  } Entry;                                                       │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      Entry table[TABLE_SIZE];                                   │   │
│  │      int count;                                                 │   │
│  │  } HashTable;                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3 METODE PROBING:                                                      │
│                                                                         │
│  1. LINEAR PROBING                                                      │
│     h(k, i) = (h(k) + i) % tableSize                                   │
│     Cari slot: 0, 1, 2, 3, ...                                         │
│                                                                         │
│  2. QUADRATIC PROBING                                                   │
│     h(k, i) = (h(k) + c₁*i + c₂*i²) % tableSize                       │
│     Cari slot: 0, 1, 4, 9, ...                                         │
│                                                                         │
│  3. DOUBLE HASHING                                                      │
│     h(k, i) = (h₁(k) + i*h₂(k)) % tableSize                           │
│     Gunakan hash function kedua                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Linear Probing

```
LINEAR PROBING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH: Insert 25, 15, 35 (semua hash ke 5)                           │
│                                                                         │
│  Insert 25: hash(25) = 5 → slot 5 kosong → INSERT                      │
│  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐                             │
│  │   │   │   │   │   │25 │   │   │   │   │                             │
│  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘                             │
│                       ↑                                                 │
│                                                                         │
│  Insert 15: hash(15) = 5 → COLLISION!                                  │
│             probe 6 → kosong → INSERT                                  │
│  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐                             │
│  │   │   │   │   │   │25 │15 │   │   │   │                             │
│  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘                             │
│                           ↑                                             │
│                                                                         │
│  Insert 35: hash(35) = 5 → COLLISION!                                  │
│             probe 6 → terisi → probe 7 → kosong → INSERT               │
│  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐                             │
│  │   │   │   │   │   │25 │15 │35 │   │   │                             │
│  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘                             │
│                               ↑                                         │
│                                                                         │
│  IMPLEMENTASI INSERT:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void insert(HashTable *ht, int key, int value) {               │   │
│  │      int index = hash(key);                                     │   │
│  │      int i = 0;                                                 │   │
│  │                                                                  │   │
│  │      while (i < TABLE_SIZE) {                                   │   │
│  │          int probe = (index + i) % TABLE_SIZE;                  │   │
│  │                                                                  │   │
│  │          if (ht->table[probe].isOccupied != 1) {                │   │
│  │              ht->table[probe].key = key;                        │   │
│  │              ht->table[probe].value = value;                    │   │
│  │              ht->table[probe].isOccupied = 1;                   │   │
│  │              ht->count++;                                       │   │
│  │              return;                                            │   │
│  │          }                                                      │   │
│  │          if (ht->table[probe].key == key) {                     │   │
│  │              ht->table[probe].value = value;  // update        │   │
│  │              return;                                            │   │
│  │          }                                                      │   │
│  │          i++;                                                   │   │
│  │      }                                                          │   │
│  │      printf("Table full!\n");                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MASALAH: PRIMARY CLUSTERING                                            │
│  Keys cenderung mengelompok, memperlambat operasi                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Load Factor dan Rehashing

```
LOAD FACTOR DAN REHASHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOAD FACTOR (α):                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  α = n / m                                                      │   │
│  │                                                                  │   │
│  │  n = jumlah elemen dalam table                                  │   │
│  │  m = ukuran table                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENGARUH LOAD FACTOR:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  α rendah: Banyak slot kosong, operasi cepat, memory terbuang  │   │
│  │  α tinggi: Banyak collision, operasi lambat                    │   │
│  │                                                                  │   │
│  │  REKOMENDASI:                                                   │   │
│  │  • Chaining: α < 1.0 (bisa lebih, tapi performa turun)        │   │
│  │  • Open Addressing: α < 0.7 (idealnya 0.5)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REHASHING:                                                             │
│  Ketika α melewati threshold, PERBESAR table dan hash ulang semua     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void rehash(HashTable *ht) {                                   │   │
│  │      Entry *oldTable = ht->table;                               │   │
│  │      int oldSize = ht->size;                                    │   │
│  │                                                                  │   │
│  │      ht->size = oldSize * 2;  // double size                   │   │
│  │      ht->table = malloc(ht->size * sizeof(Entry));             │   │
│  │      ht->count = 0;                                             │   │
│  │      initTable(ht);                                             │   │
│  │                                                                  │   │
│  │      // Re-insert semua elemen                                  │   │
│  │      for (int i = 0; i < oldSize; i++) {                        │   │
│  │          if (oldTable[i].isOccupied == 1) {                     │   │
│  │              insert(ht, oldTable[i].key, oldTable[i].value);   │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │      free(oldTable);                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AMORTIZED ANALYSIS:                                                    │
│  Insert tetap O(1) amortized meskipun ada rehashing                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Perbandingan Collision Resolution

```
PERBANDINGAN COLLISION RESOLUTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────┬───────────────┬───────────────┐                 │
│  │      ASPEK        │   CHAINING    │OPEN ADDRESSING│                 │
│  ├───────────────────┼───────────────┼───────────────┤                 │
│  │ Memory            │ Extra pointer │ No overhead   │                 │
│  │ Load factor       │ Bisa > 1      │ Harus < 1     │                 │
│  │ Cache performance │ Poor (random) │ Better (locality)│              │
│  │ Delete            │ Easy          │ Perlu tombstone│                │
│  │ Implementasi      │ Lebih mudah   │ Lebih kompleks│                 │
│  │ Clustering        │ Tidak ada     │ Ada (linear)  │                 │
│  └───────────────────┴───────────────┴───────────────┘                 │
│                                                                         │
│  KAPAN GUNAKAN CHAINING:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Jumlah keys tidak diketahui (bisa sangat banyak)            │   │
│  │  ✓ Delete sering dilakukan                                      │   │
│  │  ✓ Implementasi sederhana diperlukan                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN GUNAKAN OPEN ADDRESSING:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Jumlah keys bisa diprediksi                                 │   │
│  │  ✓ Memory terbatas (no pointer overhead)                       │   │
│  │  ✓ Cache performance penting                                   │   │
│  │  ✓ Delete jarang dilakukan                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Aplikasi Hash Table

```
APLIKASI HASH TABLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DICTIONARY / MAP                                                    │
│     • Python dict, Java HashMap, C++ unordered_map                     │
│     • Key-value storage dengan O(1) access                             │
│                                                                         │
│  2. DATABASE INDEXING                                                   │
│     • Hash index untuk equality queries                                │
│     • SELECT * FROM users WHERE id = 12345                             │
│                                                                         │
│  3. CACHING                                                             │
│     • Memcached, Redis                                                 │
│     • Quick lookup untuk data yang sering diakses                      │
│                                                                         │
│  4. SYMBOL TABLE (Compiler)                                             │
│     • Menyimpan variabel dan fungsi                                    │
│     • Quick lookup saat parsing                                        │
│                                                                         │
│  5. DETECTING DUPLICATES                                                │
│     • Cek apakah elemen sudah ada: O(1)                               │
│     • Menghitung frekuensi elemen                                      │
│                                                                         │
│  6. SET IMPLEMENTATION                                                  │
│     • HashSet di Java                                                   │
│     • Unique elements dengan O(1) contains                             │
│                                                                         │
│  7. CONTOH PENGGUNAAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Menghitung frekuensi kata                                   │   │
│  │  HashTable wordCount;                                           │   │
│  │  init(&wordCount);                                              │   │
│  │                                                                  │   │
│  │  while (readWord(&word)) {                                      │   │
│  │      int count = search(&wordCount, word);                      │   │
│  │      if (count == -1)                                           │   │
│  │          insert(&wordCount, word, 1);                          │   │
│  │      else                                                       │   │
│  │          insert(&wordCount, word, count + 1);                  │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Kompleksitas Hash Table

```
KOMPLEKSITAS HASH TABLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬───────────────┬───────────────┐               │
│  │      OPERASI        │   AVERAGE     │    WORST      │               │
│  ├─────────────────────┼───────────────┼───────────────┤               │
│  │ Insert              │    O(1)       │     O(n)      │               │
│  │ Search              │    O(1)       │     O(n)      │               │
│  │ Delete              │    O(1)       │     O(n)      │               │
│  └─────────────────────┴───────────────┴───────────────┘               │
│                                                                         │
│  KAPAN WORST CASE TERJADI?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Semua keys hash ke index yang SAMA                          │   │
│  │  • Hash function BURUK (tidak merata)                          │   │
│  │  • Load factor TERLALU TINGGI                                  │   │
│  │                                                                  │   │
│  │  Contoh worst case:                                             │   │
│  │  Keys: 10, 20, 30, 40, 50 dengan hash(k) = k % 10 = 0 semua   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SPACE COMPLEXITY: O(n)                                                 │
│                                                                         │
│  TIPS UNTUK PERFORMA OPTIMAL:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Gunakan hash function yang BAIK (distribusi merata)        │   │
│  │  2. Pilih table size = bilangan PRIMA                          │   │
│  │  3. Jaga load factor RENDAH (< 0.7 untuk open addressing)     │   │
│  │  4. Rehash ketika load factor terlalu tinggi                   │   │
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
│  1. HASH TABLE                                                          │
│     • Struktur data dengan O(1) average untuk operasi dasar           │
│     • Komponen: Table + Hash Function + Collision Resolution          │
│                                                                         │
│  2. HASH FUNCTION                                                       │
│     • Mengubah key → index                                             │
│     • Harus deterministik dan distribusi merata                       │
│                                                                         │
│  3. COLLISION RESOLUTION                                                │
│     ┌─────────────────────────────────────────────────────────┐       │
│     │ Chaining   │ Linked list di setiap slot              │       │
│     │ Open Addr. │ Probing: linear, quadratic, double hash │       │
│     └─────────────────────────────────────────────────────────┘       │
│                                                                         │
│  4. LOAD FACTOR                                                         │
│     • α = n/m (jumlah elemen / ukuran table)                          │
│     • Jaga α rendah untuk performa optimal                            │
│     • Rehash ketika α terlalu tinggi                                  │
│                                                                         │
│  5. KOMPLEKSITAS                                                        │
│     • Average: O(1) untuk insert, search, delete                      │
│     • Worst: O(n) jika banyak collision                               │
│                                                                         │
│  6. APLIKASI                                                            │
│     • Dictionary, caching, database indexing                          │
│     • Symbol table, set, duplicate detection                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Latihan

```
LATIHAN

1. Implementasikan hash table dengan chaining untuk menyimpan
   nama mahasiswa (key: NIM, value: nama).

2. Insert keys: 10, 22, 31, 4, 15, 28, 17, 88, 59
   ke hash table ukuran 11 menggunakan:
   a. Chaining
   b. Linear Probing
   Gambarkan isi table setelah semua insert.

3. Implementasikan hash function untuk string menggunakan
   polynomial rolling hash.

4. Implementasikan hash table dengan linear probing.
   Tangani kasus delete dengan tombstone.

5. Hitung load factor untuk hash table dengan 50 elemen
   dan 100 slot. Apakah perlu rehash?

6. Implementasikan fungsi rehash yang memperbesar table
   2x lipat dan memindahkan semua elemen.

7. Tulis program untuk menghitung frekuensi setiap kata
   dalam teks menggunakan hash table.

8. Bandingkan performa (waktu) operasi search pada:
   - Array (linear search)
   - BST
   - Hash Table
   untuk 100.000 operasi.
```

---

## 14. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 15. Penutup Mata Kuliah

```
PENUTUP MATA KULIAH ALGORITMA DAN STRUKTUR DATA 2

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SELAMAT! Anda telah menyelesaikan seluruh materi                      │
│  Algoritma dan Struktur Data 2                                          │
│                                                                         │
│  RINGKASAN MATERI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1.  Review Pointer dan Memori                                  │   │
│  │  2.  Linked List (Single, Double, Circular)                    │   │
│  │  3.  Stack                                                      │   │
│  │  4.  Queue dan Deque                                            │   │
│  │  5.  Tree dan Binary Tree                                       │   │
│  │  6.  Binary Search Tree                                         │   │
│  │  7.  AVL Tree                                                   │   │
│  │  8.  Heap dan Priority Queue                                    │   │
│  │  9.  Graph                                                      │   │
│  │  10. Hashing dan Hash Table                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SKILL YANG TELAH DIPELAJARI:                                           │
│  • Pemahaman mendalam tentang struktur data                            │
│  • Analisis kompleksitas waktu dan ruang                               │
│  • Implementasi dalam bahasa C                                         │
│  • Pemilihan struktur data yang tepat untuk masalah                    │
│                                                                         │
│  LANGKAH SELANJUTNYA:                                                   │
│  • Algoritma lanjutan (Dijkstra, MST, DP)                             │
│  • Competitive programming                                              │
│  • Implementasi proyek nyata                                           │
│                                                                         │
│  "Good programmers know what to write.                                 │
│   Great programmers know what to rewrite (and reuse)."                │
│   - Eric S. Raymond                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

*Referensi utama mata kuliah: Cormen et al., "Introduction to Algorithms"*
