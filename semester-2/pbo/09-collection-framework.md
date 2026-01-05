# Collection Framework
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** collection, list, set, map, arraylist, hashmap, iterator, generics

---

## 1. Pendahuluan

```
COLLECTION FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Collection Framework adalah ARSITEKTUR TERPADU untuk menyimpan dan   │
│  memanipulasi sekumpulan objek. Framework ini menyediakan interface  │
│  dan class siap pakai untuk berbagai struktur data.                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA COLLECTION FRAMEWORK?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ARRAY                    COLLECTION                            │   │
│  │  ┌─────────────────┐     ┌─────────────────┐                   │   │
│  │  │ • Ukuran tetap   │     │ • Ukuran dinamis │                   │   │
│  │  │ • Tipe primitif  │     │ • Hanya objek    │                   │   │
│  │  │ • Operasi manual │     │ • Operasi built-in│                  │   │
│  │  │ • No generics    │     │ • Type-safe      │                   │   │
│  │  └─────────────────┘     └─────────────────┘                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGGUNAKAN      │  │  MEMILIH          │  │
│  │  COLLECTION       │  │  LIST, SET,       │  │  COLLECTION       │  │
│  │  HIERARCHY        │  │  MAP              │  │  YANG TEPAT       │  │
│  │                   │  │                   │  │                   │  │
│  │  Interface vs     │  │  CRUD operations, │  │  Performa,        │  │
│  │  implementation,  │  │  iterasi,         │  │  use case,        │  │
│  │  generics         │  │  sorting          │  │  trade-offs       │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Collection Hierarchy

### 2.1 Overview Hierarchy

```
COLLECTION HIERARCHY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         ┌────────────────┐                             │
│                         │   Iterable<E>  │                             │
│                         └───────┬────────┘                             │
│                                 │                                       │
│                                 ▼                                       │
│                         ┌────────────────┐                             │
│                         │ Collection<E>  │                             │
│                         └───────┬────────┘                             │
│                                 │                                       │
│          ┌──────────────────────┼──────────────────────┐               │
│          │                      │                      │               │
│          ▼                      ▼                      ▼               │
│   ┌────────────┐         ┌────────────┐         ┌────────────┐        │
│   │  List<E>   │         │  Queue<E>  │         │   Set<E>   │        │
│   │ (Ordered)  │         │  (FIFO)    │         │ (Unique)   │        │
│   └─────┬──────┘         └─────┬──────┘         └─────┬──────┘        │
│         │                      │                      │               │
│   ┌─────┴─────┐          ┌─────┴─────┐          ┌─────┴─────┐        │
│   │           │          │           │          │           │        │
│   ▼           ▼          ▼           ▼          ▼           ▼        │
│ ArrayList  LinkedList  PriorityQ   Deque    HashSet    TreeSet       │
│ Vector     Stack                  ArrayDeque LinkedHashSet           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                         ┌────────────────┐                             │
│                         │   Map<K,V>     │  ← Tidak extends Collection │
│                         └───────┬────────┘                             │
│                                 │                                       │
│          ┌──────────────────────┼──────────────────────┐               │
│          │                      │                      │               │
│          ▼                      ▼                      ▼               │
│      HashMap              LinkedHashMap            TreeMap             │
│      Hashtable                                     SortedMap           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Karakteristik Tiap Interface

```
KARAKTERISTIK COLLECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────┬──────────────────────────────────────────────────┐   │
│  │  Interface   │  Karakteristik                                   │   │
│  ├──────────────┼──────────────────────────────────────────────────┤   │
│  │  List        │  • Ordered (urutan dijaga)                       │   │
│  │              │  • Mengizinkan duplikat                          │   │
│  │              │  • Akses via index                               │   │
│  ├──────────────┼──────────────────────────────────────────────────┤   │
│  │  Set         │  • TIDAK mengizinkan duplikat                   │   │
│  │              │  • Tidak ada index                               │   │
│  │              │  • Cek keunikan via equals()                     │   │
│  ├──────────────┼──────────────────────────────────────────────────┤   │
│  │  Queue       │  • FIFO (First In First Out)                    │   │
│  │              │  • Elemen diproses dari depan                    │   │
│  ├──────────────┼──────────────────────────────────────────────────┤   │
│  │  Map         │  • Key-Value pairs                               │   │
│  │              │  • Key unik, value bisa duplikat                │   │
│  │              │  • Akses via key                                 │   │
│  └──────────────┴──────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. List Interface

### 3.1 ArrayList

```
ARRAYLIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ArrayList adalah implementasi List yang menggunakan DYNAMIC ARRAY.   │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Akses cepat (O(1)) via index - get(i)                      │   │
│  │  ✓ Ukuran dinamis (otomatis grow)                              │   │
│  │  ✗ Insert/Delete di tengah lambat (O(n)) - perlu shift        │   │
│  │  ✗ Memory overhead untuk unused capacity                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐                    │   │
│  │  │ A │ B │ C │ D │ E │   │   │   │   │   │                    │   │
│  │  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘                    │   │
│  │    0   1   2   3   4             ↑                             │   │
│  │    ↑                        Unused capacity                     │   │
│  │  Index-based access                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUNAKAN KETIKA:                                                       │
│  • Sering akses elemen via index                                       │
│  • Iterasi sequential                                                  │
│  • Jarang insert/delete di tengah                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class ArrayListDemo {
    
    public static void main(String[] args) {
        
        // ===== MEMBUAT ARRAYLIST =====
        List<String> buah = new ArrayList<>();
        
        // ===== MENAMBAH ELEMEN =====
        buah.add("Apel");            // Add di akhir
        buah.add("Jeruk");
        buah.add("Mangga");
        buah.add(1, "Pisang");       // Add di index 1
        
        System.out.println("List: " + buah);
        // Output: [Apel, Pisang, Jeruk, Mangga]
        
        // ===== MENGAKSES ELEMEN =====
        String pertama = buah.get(0);        // Get by index
        int ukuran = buah.size();            // Jumlah elemen
        boolean ada = buah.contains("Apel"); // Check existence
        int index = buah.indexOf("Jeruk");   // Find index
        
        System.out.println("Pertama: " + pertama);
        System.out.println("Ukuran: " + ukuran);
        System.out.println("Ada Apel: " + ada);
        
        // ===== MENGUBAH ELEMEN =====
        buah.set(0, "Anggur");  // Replace element at index
        System.out.println("Setelah set: " + buah);
        
        // ===== MENGHAPUS ELEMEN =====
        buah.remove("Pisang");       // Remove by object
        buah.remove(0);              // Remove by index
        System.out.println("Setelah remove: " + buah);
        
        // ===== ITERASI =====
        System.out.println("\nIterasi with for-each:");
        for (String b : buah) {
            System.out.println("- " + b);
        }
        
        // ===== SORTING =====
        buah.add("Alpukat");
        buah.add("Durian");
        Collections.sort(buah);      // Sort ascending
        System.out.println("Sorted: " + buah);
        
        // ===== SUBLIST =====
        List<String> sebagian = buah.subList(0, 2);
        System.out.println("Sublist: " + sebagian);
        
        // ===== CLEAR =====
        buah.clear();
        System.out.println("Is empty: " + buah.isEmpty());
    }
}
```

### 3.2 LinkedList

```
LINKEDLIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LinkedList adalah implementasi List yang menggunakan DOUBLY-LINKED   │
│  LIST. Setiap node menyimpan referensi ke node sebelum dan sesudah.   │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Insert/Delete cepat (O(1)) jika posisi diketahui           │   │
│  │  ✓ Tidak perlu resize seperti ArrayList                        │   │
│  │  ✗ Akses via index lambat (O(n)) - harus traverse             │   │
│  │  ✗ Memory overhead untuk pointer prev/next                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┐    ┌─────┐    ┌─────┐    ┌─────┐                      │   │
│  │  │  A  │◄──►│  B  │◄──►│  C  │◄──►│  D  │                      │   │
│  │  └─────┘    └─────┘    └─────┘    └─────┘                      │   │
│  │    ↑                                  ↑                         │   │
│  │   head                               tail                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUNAKAN KETIKA:                                                       │
│  • Sering insert/delete di awal/tengah/akhir                          │
│  • Implementasi Queue/Deque/Stack                                      │
│  • Jarang akses random via index                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```java
import java.util.LinkedList;

public class LinkedListDemo {
    
    public static void main(String[] args) {
        
        LinkedList<String> list = new LinkedList<>();
        
        // ===== OPERASI LIST BIASA =====
        list.add("B");
        list.add("C");
        
        // ===== OPERASI KHUSUS LINKEDLIST =====
        list.addFirst("A");          // Add di depan
        list.addLast("D");           // Add di belakang
        
        System.out.println("List: " + list);  // [A, B, C, D]
        
        // ===== GET FIRST/LAST =====
        System.out.println("First: " + list.getFirst());
        System.out.println("Last: " + list.getLast());
        
        // ===== REMOVE FIRST/LAST =====
        list.removeFirst();
        list.removeLast();
        System.out.println("After remove: " + list);  // [B, C]
        
        // ===== SEBAGAI QUEUE (FIFO) =====
        LinkedList<String> queue = new LinkedList<>();
        queue.offer("Task 1");       // Add to tail
        queue.offer("Task 2");
        queue.offer("Task 3");
        
        System.out.println("\n=== Queue Demo ===");
        while (!queue.isEmpty()) {
            String task = queue.poll();  // Remove from head
            System.out.println("Processing: " + task);
        }
        
        // ===== SEBAGAI STACK (LIFO) =====
        LinkedList<String> stack = new LinkedList<>();
        stack.push("Bottom");        // Add to head
        stack.push("Middle");
        stack.push("Top");
        
        System.out.println("\n=== Stack Demo ===");
        while (!stack.isEmpty()) {
            String item = stack.pop();   // Remove from head
            System.out.println("Pop: " + item);
        }
    }
}
```

### 3.3 ArrayList vs LinkedList

```
ARRAYLIST VS LINKEDLIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────────┬────────────────┬────────────────┐                │
│  │    Operasi       │   ArrayList    │   LinkedList   │                │
│  ├──────────────────┼────────────────┼────────────────┤                │
│  │ get(index)       │     O(1) ✓     │     O(n)       │                │
│  │ add(element)     │     O(1)*      │     O(1)       │                │
│  │ add(index, e)    │     O(n)       │     O(n)       │                │
│  │ addFirst/Last    │     O(n)/O(1)  │     O(1) ✓     │                │
│  │ remove(index)    │     O(n)       │     O(n)       │                │
│  │ removeFirst/Last │     O(n)/O(1)  │     O(1) ✓     │                │
│  │ contains(o)      │     O(n)       │     O(n)       │                │
│  │ Memory           │   Compact ✓    │   More overhead│                │
│  └──────────────────┴────────────────┴────────────────┘                │
│                                                                         │
│  * Amortized O(1), occasionally O(n) when resizing                     │
│                                                                         │
│  PILIH ArrayList JIKA: Akses random sering, iterasi, read-heavy       │
│  PILIH LinkedList JIKA: Insert/delete sering, Queue/Deque needed      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Set Interface

### 4.1 HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class HashSetDemo {
    
    public static void main(String[] args) {
        
        // HashSet: TIDAK TERURUT, tidak ada duplikat
        Set<String> buah = new HashSet<>();
        
        // ===== ADD =====
        buah.add("Apel");
        buah.add("Jeruk");
        buah.add("Mangga");
        buah.add("Apel");    // Duplikat - TIDAK akan ditambah
        
        System.out.println("Set: " + buah);  // Urutan tidak dijamin
        System.out.println("Size: " + buah.size());  // 3, bukan 4
        
        // ===== OPERASI SET =====
        boolean ada = buah.contains("Apel");
        buah.remove("Jeruk");
        
        // ===== ITERASI =====
        System.out.println("\nIterasi:");
        for (String b : buah) {
            System.out.println("- " + b);
        }
        
        // ===== OPERASI MATEMATIKA SET =====
        Set<Integer> set1 = new HashSet<>();
        set1.add(1); set1.add(2); set1.add(3);
        
        Set<Integer> set2 = new HashSet<>();
        set2.add(2); set2.add(3); set2.add(4);
        
        // Union
        Set<Integer> union = new HashSet<>(set1);
        union.addAll(set2);
        System.out.println("\nUnion: " + union);  // [1, 2, 3, 4]
        
        // Intersection
        Set<Integer> intersection = new HashSet<>(set1);
        intersection.retainAll(set2);
        System.out.println("Intersection: " + intersection);  // [2, 3]
        
        // Difference
        Set<Integer> difference = new HashSet<>(set1);
        difference.removeAll(set2);
        System.out.println("Difference: " + difference);  // [1]
    }
}
```

### 4.2 TreeSet

```java
import java.util.TreeSet;
import java.util.NavigableSet;

public class TreeSetDemo {
    
    public static void main(String[] args) {
        
        // TreeSet: TERURUT (sorted), tidak ada duplikat
        TreeSet<Integer> angka = new TreeSet<>();
        
        angka.add(5);
        angka.add(2);
        angka.add(8);
        angka.add(1);
        angka.add(9);
        
        System.out.println("Set (sorted): " + angka);  // [1, 2, 5, 8, 9]
        
        // ===== NAVIGASI =====
        System.out.println("First: " + angka.first());    // 1
        System.out.println("Last: " + angka.last());      // 9
        System.out.println("Lower(5): " + angka.lower(5));   // 2 (< 5)
        System.out.println("Higher(5): " + angka.higher(5)); // 8 (> 5)
        System.out.println("Floor(6): " + angka.floor(6));   // 5 (<= 6)
        System.out.println("Ceiling(6): " + angka.ceiling(6)); // 8 (>= 6)
        
        // ===== SUBSET =====
        System.out.println("\nSubSet(2, 8): " + angka.subSet(2, 8));   // [2, 5]
        System.out.println("HeadSet(5): " + angka.headSet(5));  // [1, 2]
        System.out.println("TailSet(5): " + angka.tailSet(5));  // [5, 8, 9]
        
        // ===== DESCENDING =====
        System.out.println("Descending: " + angka.descendingSet());
        
        // ===== POLL =====
        System.out.println("\nPollFirst: " + angka.pollFirst());  // Removes 1
        System.out.println("PollLast: " + angka.pollLast());      // Removes 9
        System.out.println("Remaining: " + angka);
    }
}
```

### 4.3 LinkedHashSet

```java
import java.util.LinkedHashSet;
import java.util.Set;

public class LinkedHashSetDemo {
    
    public static void main(String[] args) {
        
        // LinkedHashSet: MENJAGA URUTAN INSERTION
        Set<String> set = new LinkedHashSet<>();
        
        set.add("Pertama");
        set.add("Kedua");
        set.add("Ketiga");
        set.add("Keempat");
        
        System.out.println("LinkedHashSet: " + set);
        // Output: [Pertama, Kedua, Ketiga, Keempat] - urutan dijaga!
        
        // Iterasi sesuai urutan insertion
        for (String s : set) {
            System.out.println(s);
        }
    }
}
```

---

## 5. Map Interface

### 5.1 HashMap

```
HASHMAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HashMap menyimpan data dalam bentuk KEY-VALUE pairs.                  │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Key UNIK, value bisa duplikat                               │   │
│  │  • Akses cepat O(1) via key                                    │   │
│  │  • TIDAK menjaga urutan                                        │   │
│  │  • Mengizinkan null key dan null value                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    KEY           VALUE                                          │   │
│  │  ┌─────┐      ┌─────────┐                                       │   │
│  │  │"ID1"│ ───► │"Budi"   │                                       │   │
│  │  ├─────┤      ├─────────┤                                       │   │
│  │  │"ID2"│ ───► │"Ani"    │                                       │   │
│  │  ├─────┤      ├─────────┤                                       │   │
│  │  │"ID3"│ ───► │"Cika"   │                                       │   │
│  │  └─────┘      └─────────┘                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapDemo {
    
    public static void main(String[] args) {
        
        // ===== MEMBUAT HASHMAP =====
        Map<String, Integer> nilai = new HashMap<>();
        
        // ===== PUT (MENAMBAH/UPDATE) =====
        nilai.put("Budi", 85);
        nilai.put("Ani", 90);
        nilai.put("Cika", 88);
        nilai.put("Budi", 87);  // Update! Key sama = replace value
        
        System.out.println("Map: " + nilai);
        
        // ===== GET =====
        int nilaiBudi = nilai.get("Budi");
        System.out.println("Nilai Budi: " + nilaiBudi);
        
        // Get dengan default value
        int nilaiX = nilai.getOrDefault("Unknown", 0);
        System.out.println("Nilai Unknown: " + nilaiX);
        
        // ===== CHECK =====
        boolean adaBudi = nilai.containsKey("Budi");
        boolean ada90 = nilai.containsValue(90);
        
        // ===== REMOVE =====
        nilai.remove("Cika");
        System.out.println("After remove: " + nilai);
        
        // ===== ITERASI =====
        System.out.println("\n=== Iterasi Keys ===");
        for (String key : nilai.keySet()) {
            System.out.println("Key: " + key);
        }
        
        System.out.println("\n=== Iterasi Values ===");
        for (Integer value : nilai.values()) {
            System.out.println("Value: " + value);
        }
        
        System.out.println("\n=== Iterasi Entry ===");
        for (Map.Entry<String, Integer> entry : nilai.entrySet()) {
            System.out.println(entry.getKey() + " = " + entry.getValue());
        }
        
        // ===== JAVA 8+ METHODS =====
        nilai.forEach((k, v) -> System.out.println(k + ": " + v));
        
        // putIfAbsent - hanya put jika key belum ada
        nilai.putIfAbsent("Dodi", 75);
        nilai.putIfAbsent("Budi", 100);  // Tidak berubah karena Budi ada
        
        // compute - update dengan lambda
        nilai.compute("Budi", (key, val) -> val + 5);
        
        System.out.println("\nFinal: " + nilai);
    }
}
```

### 5.2 TreeMap

```java
import java.util.TreeMap;
import java.util.NavigableMap;

public class TreeMapDemo {
    
    public static void main(String[] args) {
        
        // TreeMap: Key TERURUT (sorted)
        TreeMap<String, Integer> nilai = new TreeMap<>();
        
        nilai.put("Zaki", 85);
        nilai.put("Budi", 90);
        nilai.put("Cika", 88);
        nilai.put("Ani", 92);
        
        System.out.println("TreeMap (sorted by key): " + nilai);
        // Output: {Ani=92, Budi=90, Cika=88, Zaki=85}
        
        // ===== NAVIGASI =====
        System.out.println("First Key: " + nilai.firstKey());
        System.out.println("Last Key: " + nilai.lastKey());
        System.out.println("Floor(Dodi): " + nilai.floorKey("Dodi"));
        System.out.println("Ceiling(Dodi): " + nilai.ceilingKey("Dodi"));
        
        // ===== SUBMAP =====
        System.out.println("\nSubMap(Budi, Zaki): " + nilai.subMap("Budi", "Zaki"));
        
        // ===== DESCENDING =====
        System.out.println("Descending: " + nilai.descendingMap());
    }
}
```

### 5.3 LinkedHashMap

```java
import java.util.LinkedHashMap;
import java.util.Map;

public class LinkedHashMapDemo {
    
    public static void main(String[] args) {
        
        // LinkedHashMap: Menjaga URUTAN INSERTION
        Map<String, String> map = new LinkedHashMap<>();
        
        map.put("pertama", "A");
        map.put("kedua", "B");
        map.put("ketiga", "C");
        
        System.out.println("LinkedHashMap: " + map);
        // Urutan dijaga: {pertama=A, kedua=B, ketiga=C}
        
        // ===== ACCESS ORDER MODE =====
        // Jika accessOrder=true, urutan berdasarkan akses terakhir
        Map<String, String> lruCache = new LinkedHashMap<>(16, 0.75f, true);
        lruCache.put("a", "1");
        lruCache.put("b", "2");
        lruCache.put("c", "3");
        
        lruCache.get("a");  // Access 'a' - pindah ke akhir
        
        System.out.println("LRU mode: " + lruCache);  // b, c, a
    }
}
```

---

## 6. Iterasi dalam Collection

### 6.1 Berbagai Cara Iterasi

```java
import java.util.*;

public class IterasiDemo {
    
    public static void main(String[] args) {
        
        List<String> list = Arrays.asList("A", "B", "C", "D", "E");
        
        // ===== 1. FOR-EACH LOOP =====
        System.out.println("=== For-Each ===");
        for (String item : list) {
            System.out.println(item);
        }
        
        // ===== 2. TRADITIONAL FOR LOOP =====
        System.out.println("\n=== Traditional For ===");
        for (int i = 0; i < list.size(); i++) {
            System.out.println(i + ": " + list.get(i));
        }
        
        // ===== 3. ITERATOR =====
        System.out.println("\n=== Iterator ===");
        Iterator<String> iterator = list.iterator();
        while (iterator.hasNext()) {
            String item = iterator.next();
            System.out.println(item);
        }
        
        // ===== 4. LISTITERATOR (Bidirectional) =====
        System.out.println("\n=== ListIterator (Reverse) ===");
        ListIterator<String> listIter = list.listIterator(list.size());
        while (listIter.hasPrevious()) {
            System.out.println(listIter.previous());
        }
        
        // ===== 5. JAVA 8 forEach dengan Lambda =====
        System.out.println("\n=== forEach + Lambda ===");
        list.forEach(item -> System.out.println(item));
        
        // ===== 6. JAVA 8 forEach dengan Method Reference =====
        System.out.println("\n=== Method Reference ===");
        list.forEach(System.out::println);
        
        // ===== 7. STREAM API =====
        System.out.println("\n=== Stream ===");
        list.stream()
            .filter(s -> !s.equals("C"))
            .forEach(System.out::println);
    }
}
```

### 6.2 Remove Saat Iterasi

```java
import java.util.*;

public class RemoveWhileIterateDemo {
    
    public static void main(String[] args) {
        
        List<Integer> numbers = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6));
        
        // ===== CARA SALAH - ConcurrentModificationException =====
        // for (Integer n : numbers) {
        //     if (n % 2 == 0) {
        //         numbers.remove(n);  // ERROR!
        //     }
        // }
        
        // ===== CARA BENAR 1: Iterator.remove() =====
        Iterator<Integer> iter = numbers.iterator();
        while (iter.hasNext()) {
            if (iter.next() % 2 == 0) {
                iter.remove();  // Safe remove
            }
        }
        System.out.println("After iterator remove: " + numbers);
        
        // ===== CARA BENAR 2: removeIf (Java 8+) =====
        List<Integer> numbers2 = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6));
        numbers2.removeIf(n -> n % 2 == 0);
        System.out.println("After removeIf: " + numbers2);
        
        // ===== CARA BENAR 3: Stream + Collect =====
        List<Integer> numbers3 = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6));
        numbers3 = numbers3.stream()
                          .filter(n -> n % 2 != 0)
                          .collect(Collectors.toList());
        System.out.println("After stream filter: " + numbers3);
    }
}
```

---

## 7. Sorting dan Comparing

### 7.1 Comparable Interface

```java
public class Mahasiswa implements Comparable<Mahasiswa> {
    
    private String nim;
    private String nama;
    private double ipk;
    
    public Mahasiswa(String nim, String nama, double ipk) {
        this.nim = nim;
        this.nama = nama;
        this.ipk = ipk;
    }
    
    // Natural ordering: berdasarkan NIM
    @Override
    public int compareTo(Mahasiswa other) {
        return this.nim.compareTo(other.nim);
    }
    
    // Getters
    public String getNim() { return nim; }
    public String getNama() { return nama; }
    public double getIpk() { return ipk; }
    
    @Override
    public String toString() {
        return nim + " - " + nama + " (IPK: " + ipk + ")";
    }
}

// Penggunaan
public class SortingDemo {
    public static void main(String[] args) {
        List<Mahasiswa> list = new ArrayList<>();
        list.add(new Mahasiswa("003", "Cika", 3.5));
        list.add(new Mahasiswa("001", "Ani", 3.8));
        list.add(new Mahasiswa("002", "Budi", 3.2));
        
        Collections.sort(list);  // Sort by NIM (natural order)
        list.forEach(System.out::println);
    }
}
```

### 7.2 Comparator Interface

```java
import java.util.*;

public class ComparatorDemo {
    
    public static void main(String[] args) {
        
        List<Mahasiswa> list = new ArrayList<>();
        list.add(new Mahasiswa("003", "Cika", 3.5));
        list.add(new Mahasiswa("001", "Ani", 3.8));
        list.add(new Mahasiswa("002", "Budi", 3.2));
        
        // ===== SORT BY IPK (Descending) =====
        Comparator<Mahasiswa> byIpkDesc = (m1, m2) -> 
            Double.compare(m2.getIpk(), m1.getIpk());
        
        Collections.sort(list, byIpkDesc);
        System.out.println("=== By IPK Descending ===");
        list.forEach(System.out::println);
        
        // ===== SORT BY NAMA =====
        list.sort(Comparator.comparing(Mahasiswa::getNama));
        System.out.println("\n=== By Nama ===");
        list.forEach(System.out::println);
        
        // ===== CHAINED COMPARATOR =====
        // Sort by IPK descending, then by Nama ascending
        Comparator<Mahasiswa> chainedComp = 
            Comparator.comparing(Mahasiswa::getIpk).reversed()
                     .thenComparing(Mahasiswa::getNama);
        
        list.sort(chainedComp);
        System.out.println("\n=== By IPK desc, then Nama ===");
        list.forEach(System.out::println);
    }
}
```

---

## 8. Generics

### 8.1 Generic Class dan Method

```java
// ===== GENERIC CLASS =====
public class Box<T> {
    
    private T content;
    
    public void set(T content) {
        this.content = content;
    }
    
    public T get() {
        return content;
    }
}

// ===== GENERIC METHOD =====
public class GenericUtils {
    
    // Generic method untuk print array
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.println(element);
        }
    }
    
    // Generic method dengan bounded type
    public static <T extends Number> double sum(List<T> list) {
        double total = 0;
        for (T num : list) {
            total += num.doubleValue();
        }
        return total;
    }
}

// Penggunaan
public class GenericsDemo {
    public static void main(String[] args) {
        
        // Box untuk String
        Box<String> stringBox = new Box<>();
        stringBox.set("Hello");
        String s = stringBox.get();  // Tidak perlu cast
        
        // Box untuk Integer
        Box<Integer> intBox = new Box<>();
        intBox.set(42);
        Integer i = intBox.get();
        
        // Generic method
        String[] names = {"Ani", "Budi", "Cika"};
        GenericUtils.printArray(names);
        
        // Bounded generic
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
        System.out.println("Sum: " + GenericUtils.sum(numbers));
    }
}
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. COLLECTION FRAMEWORK                                               │
│     • Arsitektur terpadu untuk struktur data                          │
│     • Interface: Collection, List, Set, Queue, Map                    │
│                                                                         │
│  2. LIST                                                               │
│     • ArrayList: akses cepat, resize dynamic                          │
│     • LinkedList: insert/delete cepat, Queue/Stack                    │
│                                                                         │
│  3. SET                                                                │
│     • HashSet: cepat, tidak terurut                                   │
│     • TreeSet: terurut (sorted)                                       │
│     • LinkedHashSet: urutan insertion                                 │
│                                                                         │
│  4. MAP                                                                │
│     • HashMap: key-value, cepat                                       │
│     • TreeMap: key terurut                                            │
│     • LinkedHashMap: urutan insertion                                 │
│                                                                         │
│  5. ITERASI                                                            │
│     • for-each, Iterator, forEach, Stream                             │
│     • Gunakan Iterator.remove() untuk safe removal                    │
│                                                                         │
│  6. SORTING                                                            │
│     • Comparable: natural ordering                                    │
│     • Comparator: custom ordering                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

Buat sistem inventory sederhana:

1. Class Produk:
   - kode, nama, harga, stok
   - Implements Comparable (sort by kode)

2. Class Inventory:
   - Gunakan HashMap<String, Produk> untuk storage
   - Method: tambah, hapus, cari, update stok
   - Method: getSemuaProduk() - return List sorted

3. Fitur:
   - Cari produk dengan harga tertentu (filter)
   - Hitung total nilai inventory
   - Sortir berdasarkan nama/harga/stok

4. Gunakan Stream API untuk operasi filter/sort
```

---

## 11. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). - Chapter 5
2. Oracle. (2023). *The Java Tutorials - Collections*.
3. Horstmann, C. (2019). *Core Java Volume I - Fundamentals*.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Penutup PBO**
- Rangkuman keseluruhan materi
- Best practices OOP
- Design patterns introduction
- Persiapan semester selanjutnya
