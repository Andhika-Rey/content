# Polymorphism (Polimorfisme)
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** polymorphism, overloading, overriding, upcasting, downcasting, instanceof, dynamic binding

---

## 1. Pendahuluan

```
POLYMORPHISM (POLIMORFISME)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Polymorphism adalah PILAR KETIGA dari OOP yang memungkinkan objek    │
│  untuk memiliki BANYAK BENTUK. Satu interface dapat digunakan untuk   │
│  berbagai implementasi yang berbeda.                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ASAL KATA:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  POLY   = Banyak                                               │   │
│  │  MORPH  = Bentuk                                               │   │
│  │  ──────────────────                                             │   │
│  │  POLYMORPHISM = Banyak Bentuk                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGUASAI        │  │  MENERAPKAN       │  │
│  │  KONSEP           │  │  UPCASTING &      │  │  POLYMORPHISM     │  │
│  │  POLYMORPHISM     │  │  DOWNCASTING      │  │  DALAM PROGRAM    │  │
│  │                   │  │                   │  │                   │  │
│  │  Overloading vs   │  │  Type casting,    │  │  Design pattern,  │  │
│  │  overriding,      │  │  instanceof,      │  │  flexible code,   │  │
│  │  dynamic binding  │  │  type checking    │  │  extensibility    │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis-Jenis Polymorphism

### 2.1 Overview

```
JENIS POLYMORPHISM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                        POLYMORPHISM                                    │
│                            │                                            │
│              ┌─────────────┴─────────────┐                             │
│              │                           │                             │
│              ▼                           ▼                             │
│    ┌─────────────────────┐    ┌─────────────────────┐                  │
│    │  COMPILE-TIME       │    │  RUN-TIME           │                  │
│    │  POLYMORPHISM       │    │  POLYMORPHISM       │                  │
│    │  (Static Binding)   │    │  (Dynamic Binding)  │                  │
│    ├─────────────────────┤    ├─────────────────────┤                  │
│    │                     │    │                     │                  │
│    │  • Method           │    │  • Method           │                  │
│    │    OVERLOADING      │    │    OVERRIDING       │                  │
│    │                     │    │                     │                  │
│    │  Keputusan method   │    │  Keputusan method   │                  │
│    │  mana yang dipanggil│    │  mana yang dipanggil│                  │
│    │  diambil saat       │    │  diambil saat       │                  │
│    │  COMPILE TIME       │    │  RUN TIME           │                  │
│    │                     │    │                     │                  │
│    └─────────────────────┘    └─────────────────────┘                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Compile-Time Polymorphism (Method Overloading)

### 3.1 Konsep Method Overloading

```
METHOD OVERLOADING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Method overloading adalah memiliki BEBERAPA METHOD dengan NAMA SAMA  │
│  tetapi PARAMETER BERBEDA dalam satu class.                            │
│                                                                         │
│  ATURAN OVERLOADING:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  VALID untuk overloading:                                      │   │
│  │  ✓ Jumlah parameter berbeda                                   │   │
│  │  ✓ Tipe parameter berbeda                                     │   │
│  │  ✓ Urutan tipe parameter berbeda                              │   │
│  │                                                                  │   │
│  │  TIDAK VALID untuk overloading:                                │   │
│  │  ✗ Hanya berbeda return type                                  │   │
│  │  ✗ Hanya berbeda nama parameter                               │   │
│  │  ✗ Hanya berbeda access modifier                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│    tambah(int a, int b)          ← 2 int                              │
│    tambah(int a, int b, int c)   ← 3 int                              │
│    tambah(double a, double b)    ← 2 double                           │
│    tambah(int a, double b)       ← int + double                       │
│                                                                         │
│    Compiler memilih method berdasarkan ARGUMEN yang diberikan         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Method Overloading

```java
public class Kalkulator {
    
    // Overload 1: Dua integer
    public int tambah(int a, int b) {
        System.out.println("Memanggil tambah(int, int)");
        return a + b;
    }
    
    // Overload 2: Tiga integer
    public int tambah(int a, int b, int c) {
        System.out.println("Memanggil tambah(int, int, int)");
        return a + b + c;
    }
    
    // Overload 3: Dua double
    public double tambah(double a, double b) {
        System.out.println("Memanggil tambah(double, double)");
        return a + b;
    }
    
    // Overload 4: String (concatenation)
    public String tambah(String a, String b) {
        System.out.println("Memanggil tambah(String, String)");
        return a + b;
    }
    
    // Overload 5: Array
    public int tambah(int[] angka) {
        System.out.println("Memanggil tambah(int[])");
        int total = 0;
        for (int n : angka) {
            total += n;
        }
        return total;
    }
}

public class Main {
    public static void main(String[] args) {
        Kalkulator calc = new Kalkulator();
        
        // Compiler memilih method berdasarkan argumen
        System.out.println(calc.tambah(5, 3));              // int, int
        System.out.println(calc.tambah(5, 3, 2));           // int, int, int
        System.out.println(calc.tambah(5.5, 3.3));          // double, double
        System.out.println(calc.tambah("Hello ", "World")); // String, String
        System.out.println(calc.tambah(new int[]{1,2,3,4})); // int[]
    }
}
```

### 3.3 Constructor Overloading

```java
public class Mahasiswa {
    
    private String nim;
    private String nama;
    private String jurusan;
    private double ipk;
    
    // Constructor 1: No parameter
    public Mahasiswa() {
        this.nim = "Unknown";
        this.nama = "Unknown";
        this.jurusan = "Unknown";
        this.ipk = 0.0;
    }
    
    // Constructor 2: NIM dan Nama
    public Mahasiswa(String nim, String nama) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = "Belum Dipilih";
        this.ipk = 0.0;
    }
    
    // Constructor 3: NIM, Nama, Jurusan
    public Mahasiswa(String nim, String nama, String jurusan) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = jurusan;
        this.ipk = 0.0;
    }
    
    // Constructor 4: Semua parameter
    public Mahasiswa(String nim, String nama, String jurusan, double ipk) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = jurusan;
        this.ipk = ipk;
    }
    
    // Constructor 5: Copy constructor
    public Mahasiswa(Mahasiswa other) {
        this.nim = other.nim;
        this.nama = other.nama;
        this.jurusan = other.jurusan;
        this.ipk = other.ipk;
    }
}
```

---

## 4. Run-Time Polymorphism (Method Overriding)

### 4.1 Konsep Method Overriding

```
METHOD OVERRIDING (REVIEW)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Method overriding adalah ketika CHILD class menyediakan IMPLEMENTASI │
│  BERBEDA untuk method yang sudah ada di PARENT class.                  │
│                                                                         │
│  ATURAN OVERRIDING:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Nama method HARUS sama                                     │   │
│  │  ✓ Parameter HARUS sama                                       │   │
│  │  ✓ Return type sama atau covariant                            │   │
│  │  ✓ Access modifier sama atau lebih terbuka                    │   │
│  │  ✗ Tidak bisa override method final                           │   │
│  │  ✗ Tidak bisa override method static                          │   │
│  │  ✗ Tidak bisa override method private                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DYNAMIC BINDING:                                                      │
│  Method yang dipanggil ditentukan pada SAAT RUNTIME berdasarkan       │
│  tipe AKTUAL objek, bukan tipe REFERENSI.                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Run-Time Polymorphism

```java
// Parent Class
public class Hewan {
    protected String nama;
    
    public Hewan(String nama) {
        this.nama = nama;
    }
    
    public void bersuara() {
        System.out.println(nama + " mengeluarkan suara...");
    }
    
    public void makan() {
        System.out.println(nama + " sedang makan.");
    }
}

// Child Class 1
public class Kucing extends Hewan {
    
    public Kucing(String nama) {
        super(nama);
    }
    
    @Override
    public void bersuara() {
        System.out.println(nama + " bersuara: Meooong!");
    }
}

// Child Class 2
public class Anjing extends Hewan {
    
    public Anjing(String nama) {
        super(nama);
    }
    
    @Override
    public void bersuara() {
        System.out.println(nama + " bersuara: Guk guk guk!");
    }
}

// Child Class 3
public class Sapi extends Hewan {
    
    public Sapi(String nama) {
        super(nama);
    }
    
    @Override
    public void bersuara() {
        System.out.println(nama + " bersuara: Mooooo!");
    }
}

// Main dengan Run-Time Polymorphism
public class Main {
    public static void main(String[] args) {
        
        // Tipe referensi: Hewan, Tipe aktual: Kucing, Anjing, Sapi
        Hewan hewan1 = new Kucing("Mochi");
        Hewan hewan2 = new Anjing("Buddy");
        Hewan hewan3 = new Sapi("Moo");
        
        // Run-time polymorphism: method yang dipanggil
        // ditentukan oleh tipe AKTUAL objek
        hewan1.bersuara();  // Output: Mochi bersuara: Meooong!
        hewan2.bersuara();  // Output: Buddy bersuara: Guk guk guk!
        hewan3.bersuara();  // Output: Moo bersuara: Mooooo!
        
        System.out.println("\n=== Menggunakan Array ===");
        
        // Polymorphism dengan array
        Hewan[] kebunBinatang = {
            new Kucing("Kitty"),
            new Anjing("Max"),
            new Sapi("Bessy"),
            new Kucing("Luna")
        };
        
        // Iterasi dengan polymorphism
        for (Hewan h : kebunBinatang) {
            h.bersuara();  // Method yang dipanggil sesuai tipe aktual
        }
    }
}
```

---

## 5. Upcasting dan Downcasting

### 5.1 Konsep Upcasting

```
UPCASTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Upcasting adalah mengonversi referensi CHILD ke tipe PARENT.         │
│  Dilakukan secara IMPLISIT (otomatis).                                 │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ParentClass ref = new ChildClass();  // Upcasting implicit    │   │
│  │                                                                  │   │
│  │  // Contoh:                                                     │   │
│  │  Hewan h = new Kucing();  // Kucing → Hewan (upcasting)        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│       ┌─────────────┐                                                  │
│       │   Hewan     │  ← Tipe referensi (lebih umum)                  │
│       └─────────────┘                                                  │
│             ▲                                                           │
│             │  Upcasting (implicit)                                    │
│             │                                                           │
│       ┌─────────────┐                                                  │
│       │   Kucing    │  ← Tipe objek aktual (lebih spesifik)           │
│       └─────────────┘                                                  │
│                                                                         │
│  KARAKTERISTIK SETELAH UPCASTING:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Dapat mengakses method parent                               │   │
│  │  ✓ Jika method di-override, yang dipanggil adalah versi child │   │
│  │  ✗ TIDAK dapat mengakses method khusus child                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Konsep Downcasting

```
DOWNCASTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Downcasting adalah mengonversi referensi PARENT ke tipe CHILD.       │
│  HARUS dilakukan secara EKSPLISIT (manual casting).                   │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ChildClass ref = (ChildClass) parentRef;  // Explicit cast    │   │
│  │                                                                  │   │
│  │  // Contoh:                                                     │   │
│  │  Hewan h = new Kucing();                                        │   │
│  │  Kucing k = (Kucing) h;  // Hewan → Kucing (downcasting)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│       ┌─────────────┐                                                  │
│       │   Hewan     │  ← Tipe referensi                               │
│       └─────────────┘                                                  │
│             │                                                           │
│             │  Downcasting (explicit)                                  │
│             ▼                                                           │
│       ┌─────────────┐                                                  │
│       │   Kucing    │  ← Tipe target                                  │
│       └─────────────┘                                                  │
│                                                                         │
│  RISIKO:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ⚠️ ClassCastException jika objek aktual BUKAN tipe target     │   │
│  │                                                                  │   │
│  │  Hewan h = new Anjing();                                        │   │
│  │  Kucing k = (Kucing) h;  // RUNTIME ERROR!                     │   │
│  │                          // Anjing bukan Kucing                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Contoh Upcasting dan Downcasting

```java
public class Kucing extends Hewan {
    
    public Kucing(String nama) {
        super(nama);
    }
    
    @Override
    public void bersuara() {
        System.out.println(nama + " bersuara: Meong!");
    }
    
    // Method khusus Kucing
    public void cakar() {
        System.out.println(nama + " mencakar!");
    }
}

public class Main {
    public static void main(String[] args) {
        
        // ===== UPCASTING (Implicit) =====
        System.out.println("=== Upcasting ===");
        
        Kucing kucing = new Kucing("Mochi");
        Hewan hewan = kucing;  // Upcasting: Kucing → Hewan
        
        hewan.bersuara();   // OK: method dari Hewan (override)
        hewan.makan();      // OK: method dari Hewan
        // hewan.cakar();   // ERROR! cakar() tidak ada di Hewan
        
        
        // ===== DOWNCASTING (Explicit) =====
        System.out.println("\n=== Downcasting ===");
        
        Hewan hewan2 = new Kucing("Luna");  // Upcasting
        
        // Downcasting untuk mengakses method child
        Kucing kucing2 = (Kucing) hewan2;   // Downcasting
        kucing2.cakar();    // OK sekarang!
        kucing2.bersuara();
        
        
        // ===== DOWNCASTING ERROR =====
        System.out.println("\n=== Downcasting Error ===");
        
        Hewan hewan3 = new Anjing("Buddy");  // Objek aktual adalah Anjing
        
        // Ini akan menyebabkan ClassCastException!
        try {
            Kucing kucing3 = (Kucing) hewan3;  // Runtime Error!
        } catch (ClassCastException e) {
            System.out.println("Error: Tidak bisa cast Anjing ke Kucing!");
        }
    }
}
```

---

## 6. Operator `instanceof`

### 6.1 Konsep instanceof

```
OPERATOR INSTANCEOF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  instanceof adalah operator yang mengecek apakah suatu objek          │
│  merupakan INSTANCE dari class tertentu (atau subclass-nya).          │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  object instanceof ClassName  // Return: true atau false       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Mengecek tipe sebelum DOWNCASTING (mencegah error)         │   │
│  │  2. Menentukan perilaku berdasarkan tipe objek                 │   │
│  │  3. Type checking dalam logic program                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Hewan h = new Kucing("Mochi");                                │   │
│  │                                                                  │   │
│  │  h instanceof Kucing → true  (karena h adalah Kucing)          │   │
│  │  h instanceof Hewan  → true  (Kucing extends Hewan)            │   │
│  │  h instanceof Anjing → false (h bukan Anjing)                  │   │
│  │  h instanceof Object → true  (semua class extends Object)     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Penggunaan instanceof

```java
public class Main {
    public static void main(String[] args) {
        
        // Array dengan berbagai jenis hewan
        Hewan[] hewanArray = {
            new Kucing("Mochi"),
            new Anjing("Buddy"),
            new Kucing("Luna"),
            new Anjing("Max")
        };
        
        // Menggunakan instanceof untuk safe downcasting
        for (Hewan h : hewanArray) {
            System.out.println("\n--- " + h.nama + " ---");
            
            if (h instanceof Kucing) {
                Kucing k = (Kucing) h;  // Safe downcasting
                k.bersuara();
                k.cakar();
            } else if (h instanceof Anjing) {
                Anjing a = (Anjing) h;  // Safe downcasting
                a.bersuara();
                a.jilatMuka();
            }
        }
    }
    
    // Method dengan parameter polymorphic
    public static void prosesHewan(Hewan h) {
        
        h.makan();      // Method umum
        h.bersuara();   // Polymorphic: sesuai tipe aktual
        
        // Behavior spesifik berdasarkan tipe
        if (h instanceof Kucing) {
            System.out.println("Ini adalah kucing!");
            ((Kucing) h).cakar();
        } else if (h instanceof Anjing) {
            System.out.println("Ini adalah anjing!");
            ((Anjing) h).jilatMuka();
        }
    }
}
```

### 6.3 Pattern Matching for instanceof (Java 16+)

```java
// Java 16+ Pattern Matching - lebih ringkas!
public static void prosesHewanModern(Hewan h) {
    
    // Pattern matching: cast otomatis jika instanceof true
    if (h instanceof Kucing k) {    // k otomatis ter-cast ke Kucing
        k.bersuara();
        k.cakar();
    } else if (h instanceof Anjing a) {  // a otomatis ter-cast ke Anjing
        a.bersuara();
        a.jilatMuka();
    }
}
```

---

## 7. Overloading vs Overriding

### 7.1 Perbandingan

```
OVERLOADING VS OVERRIDING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────┬───────────────────────────────────────┐ │
│  │      OVERLOADING          │         OVERRIDING                    │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Compile-time polymorphism │ Run-time polymorphism                 │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Dalam SATU class          │ Antara PARENT dan CHILD class         │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Nama method SAMA          │ Nama method SAMA                      │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Parameter BERBEDA         │ Parameter SAMA                        │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Return type BEBAS         │ Return type SAMA atau covariant       │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Access modifier BEBAS     │ Sama atau LEBIH TERBUKA               │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Static method BISA        │ Static method TIDAK BISA              │ │
│  ├───────────────────────────┼───────────────────────────────────────┤ │
│  │ Tidak perlu inheritance   │ HARUS ada inheritance                 │ │
│  └───────────────────────────┴───────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Contoh Perbandingan

```java
// ===== OVERLOADING (dalam satu class) =====
public class Printer {
    
    // Overload 1
    public void cetak(int angka) {
        System.out.println("Angka: " + angka);
    }
    
    // Overload 2: Parameter berbeda
    public void cetak(String teks) {
        System.out.println("Teks: " + teks);
    }
    
    // Overload 3: Jumlah parameter berbeda
    public void cetak(String teks, int jumlah) {
        for (int i = 0; i < jumlah; i++) {
            System.out.println(teks);
        }
    }
}


// ===== OVERRIDING (antara parent-child) =====
public class Dokumen {
    public void cetak() {
        System.out.println("Mencetak dokumen...");
    }
}

public class PDF extends Dokumen {
    @Override
    public void cetak() {  // Override: implementasi berbeda
        System.out.println("Mencetak PDF dengan format khusus...");
    }
}

public class Word extends Dokumen {
    @Override
    public void cetak() {  // Override: implementasi berbeda
        System.out.println("Mencetak Word dengan header/footer...");
    }
}
```

---

## 8. Polymorphism dalam Praktik

### 8.1 Polymorphic Parameter

```java
// Method dengan parameter polymorphic
public class PembayaranService {
    
    // Menerima berbagai jenis pembayaran
    public void proses(Pembayaran pembayaran) {
        System.out.println("Memproses pembayaran...");
        pembayaran.bayar();  // Polymorphic call
        System.out.println("Selesai!\n");
    }
}

// Parent class
abstract class Pembayaran {
    protected double jumlah;
    
    public Pembayaran(double jumlah) {
        this.jumlah = jumlah;
    }
    
    public abstract void bayar();
}

// Child classes
class CreditCard extends Pembayaran {
    private String nomorKartu;
    
    public CreditCard(double jumlah, String nomorKartu) {
        super(jumlah);
        this.nomorKartu = nomorKartu;
    }
    
    @Override
    public void bayar() {
        System.out.println("Membayar Rp " + jumlah + " dengan Credit Card " + nomorKartu);
    }
}

class BankTransfer extends Pembayaran {
    private String rekening;
    
    public BankTransfer(double jumlah, String rekening) {
        super(jumlah);
        this.rekening = rekening;
    }
    
    @Override
    public void bayar() {
        System.out.println("Transfer Rp " + jumlah + " ke rekening " + rekening);
    }
}

class EWallet extends Pembayaran {
    private String provider;
    
    public EWallet(double jumlah, String provider) {
        super(jumlah);
        this.provider = provider;
    }
    
    @Override
    public void bayar() {
        System.out.println("Membayar Rp " + jumlah + " melalui " + provider);
    }
}

// Penggunaan
public class Main {
    public static void main(String[] args) {
        PembayaranService service = new PembayaranService();
        
        // Polymorphism: satu method, berbagai implementasi
        service.proses(new CreditCard(100000, "1234-5678-9012"));
        service.proses(new BankTransfer(250000, "BCA-123456"));
        service.proses(new EWallet(50000, "GoPay"));
    }
}
```

### 8.2 Polymorphic Return Type

```java
// Factory pattern dengan polymorphic return
public class HewanFactory {
    
    public static Hewan buatHewan(String jenis, String nama) {
        switch (jenis.toLowerCase()) {
            case "kucing":
                return new Kucing(nama);
            case "anjing":
                return new Anjing(nama);
            case "burung":
                return new Burung(nama);
            default:
                return new Hewan(nama);
        }
    }
}

// Penggunaan
public class Main {
    public static void main(String[] args) {
        // Return type: Hewan, tapi objek aktual berbeda-beda
        Hewan h1 = HewanFactory.buatHewan("kucing", "Mochi");
        Hewan h2 = HewanFactory.buatHewan("anjing", "Buddy");
        Hewan h3 = HewanFactory.buatHewan("burung", "Tweety");
        
        h1.bersuara();  // Meong!
        h2.bersuara();  // Guk guk!
        h3.bersuara();  // Cuit cuit!
    }
}
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. POLYMORPHISM                                                       │
│     • "Banyak bentuk" - satu interface, banyak implementasi           │
│     • Membuat kode lebih fleksibel dan extensible                     │
│                                                                         │
│  2. JENIS POLYMORPHISM                                                 │
│     • Compile-time: Method Overloading (static binding)               │
│     • Run-time: Method Overriding (dynamic binding)                   │
│                                                                         │
│  3. OVERLOADING VS OVERRIDING                                          │
│     • Overloading: nama sama, parameter beda, satu class              │
│     • Overriding: nama & param sama, parent-child, beda implementasi  │
│                                                                         │
│  4. UPCASTING & DOWNCASTING                                            │
│     • Upcasting: Child → Parent (implicit, selalu aman)               │
│     • Downcasting: Parent → Child (explicit, perlu hati-hati)         │
│                                                                         │
│  5. INSTANCEOF                                                         │
│     • Mengecek tipe objek sebelum downcasting                         │
│     • Mencegah ClassCastException                                     │
│                                                                         │
│  6. MANFAAT POLYMORPHISM                                               │
│     • Kode lebih fleksibel dan extensible                             │
│     • Mengurangi conditional statement                                │
│     • Mendukung Open-Closed Principle                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

Buat sistem dengan hierarki class sebagai berikut:

1. Parent: Kendaraan
   - Atribut: merk, model, tahun
   - Method: info(), bergerak()

2. Child: Mobil, Motor, Sepeda
   - Override bergerak() dengan implementasi berbeda
   - Tambahkan method spesifik masing-masing

3. Buat class GarasiService dengan method:
   - void service(Kendaraan k) - polymorphic parameter
   - Gunakan instanceof untuk perilaku spesifik

4. Buat Main class:
   - Buat array Kendaraan[] dengan berbagai jenis
   - Panggil bergerak() dengan polymorphism
   - Gunakan GarasiService untuk semua kendaraan
```

---

## 11. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). - Item 52
2. Oracle. (2023). *The Java Tutorials - Polymorphism*.
3. Sierra, K. & Bates, B. (2005). *Head First Java*. O'Reilly Media.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Abstraction (Abstraksi)**
- Abstract Class
- Abstract Method
- Interface
- Perbedaan Abstract Class dan Interface
