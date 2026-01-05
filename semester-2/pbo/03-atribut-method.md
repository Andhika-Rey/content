# Atribut, Method, dan Constructor
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** atribut, method, constructor, instance variable, parameter, return value, this keyword

---

## 1. Pendahuluan

```
ATRIBUT, METHOD, DAN CONSTRUCTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tiga komponen utama dalam sebuah class adalah ATRIBUT, METHOD, dan   │
│  CONSTRUCTOR. Memahami ketiganya sangat penting untuk dapat           │
│  membangun class yang efektif dan efisien.                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MENGUASAI        │  │  MEMAHAMI         │  │  MENGGUNAKAN      │  │
│  │  ATRIBUT          │  │  METHOD           │  │  CONSTRUCTOR      │  │
│  │                   │  │                   │  │                   │  │
│  │  Instance vs      │  │  Parameter,       │  │  Default,         │  │
│  │  class variable,  │  │  return value,    │  │  parameterized,   │  │
│  │  scope            │  │  overloading      │  │  overloading      │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR CLASS:                                                       │
│                                                                         │
│         ┌─────────────────────────────────────────┐                    │
│         │            CLASS                        │                    │
│         ├─────────────────────────────────────────┤                    │
│         │  ATRIBUT (Data/State)                   │                    │
│         │  - Instance Variables                   │                    │
│         │  - Class Variables (static)             │                    │
│         ├─────────────────────────────────────────┤                    │
│         │  CONSTRUCTOR                            │                    │
│         │  - Inisialisasi objek                   │                    │
│         ├─────────────────────────────────────────┤                    │
│         │  METHOD (Behavior/Action)               │                    │
│         │  - Instance Methods                     │                    │
│         │  - Class Methods (static)               │                    │
│         └─────────────────────────────────────────┘                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Atribut (Instance Variables)

### 2.1 Definisi Atribut

```
ATRIBUT (INSTANCE VARIABLES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Atribut adalah variabel yang dideklarasikan dalam class (tapi di     │
│  luar method) yang menyimpan STATE atau DATA dari sebuah objek.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JENIS ATRIBUT:                                                        │
│                                                                         │
│  1. INSTANCE VARIABLE (Non-static)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Setiap objek memiliki SALINAN SENDIRI                       │   │
│  │  • Nilai dapat berbeda antar objek                             │   │
│  │  • Dibuat saat objek di-instantiate                            │   │
│  │                                                                  │   │
│  │  class Mahasiswa {                                              │   │
│  │      String nama;      // Instance variable                     │   │
│  │      double ipk;       // Instance variable                     │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. CLASS VARIABLE (Static)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • DIBAGIKAN oleh semua objek dari class yang sama             │   │
│  │  • Hanya ada SATU SALINAN untuk semua objek                    │   │
│  │  • Menggunakan keyword "static"                                 │   │
│  │                                                                  │   │
│  │  class Mahasiswa {                                              │   │
│  │      static int jumlahMahasiswa = 0;  // Class variable        │   │
│  │      String nama;                      // Instance variable     │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Instance vs Class Variable

```
INSTANCE VS CLASS VARIABLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INSTANCE VARIABLE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  mhs1                    mhs2                    mhs3           │   │
│  │  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐│   │
│  │  │ nama: Budi  │         │ nama: Ani   │         │ nama: Cika  ││   │
│  │  │ ipk:  3.5   │         │ ipk:  3.8   │         │ ipk:  3.2   ││   │
│  │  └─────────────┘         └─────────────┘         └─────────────┘│   │
│  │       ↑                       ↑                       ↑         │   │
│  │   Nilai berbeda           Nilai berbeda           Nilai berbeda │   │
│  │   untuk setiap objek                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLASS VARIABLE (static):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        ┌──────────────────────────────────────┐                 │   │
│  │        │    jumlahMahasiswa = 3               │                 │   │
│  │        │    (SHARED by all objects)           │                 │   │
│  │        └──────────────────────────────────────┘                 │   │
│  │              ↑            ↑            ↑                        │   │
│  │  mhs1 ───────┘            │            └─────── mhs3            │   │
│  │                    mhs2 ──┘                                     │   │
│  │                                                                  │   │
│  │  Semua objek mengakses NILAI YANG SAMA                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Contoh Penggunaan

```java
public class Mahasiswa {
    
    // ========== CLASS VARIABLE (static) ==========
    static int jumlahMahasiswa = 0;          // Dibagi semua objek
    static String namaKampus = "Universitas Indonesia";
    
    // ========== INSTANCE VARIABLE ==========
    String nim;                               // Unik per objek
    String nama;
    String jurusan;
    double ipk;
    
    // Constructor
    public Mahasiswa(String nim, String nama, String jurusan) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = jurusan;
        this.ipk = 0.0;
        
        jumlahMahasiswa++;  // Increment class variable
    }
    
    // Method untuk menampilkan info
    public void tampilkanInfo() {
        System.out.println("NIM     : " + nim);
        System.out.println("Nama    : " + nama);
        System.out.println("Jurusan : " + jurusan);
        System.out.println("Kampus  : " + namaKampus);  // Akses class variable
    }
    
    // Static method untuk akses class variable
    public static void tampilkanJumlah() {
        System.out.println("Total Mahasiswa: " + jumlahMahasiswa);
    }
}

// Main class
public class Main {
    public static void main(String[] args) {
        Mahasiswa.tampilkanJumlah();  // Output: Total Mahasiswa: 0
        
        Mahasiswa mhs1 = new Mahasiswa("001", "Budi", "Informatika");
        Mahasiswa mhs2 = new Mahasiswa("002", "Ani", "Sistem Informasi");
        Mahasiswa mhs3 = new Mahasiswa("003", "Cika", "Data Science");
        
        Mahasiswa.tampilkanJumlah();  // Output: Total Mahasiswa: 3
        
        // Mengakses class variable melalui class name
        System.out.println("Kampus: " + Mahasiswa.namaKampus);
    }
}
```

---

## 3. Method

### 3.1 Definisi Method

```
METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Method adalah blok kode yang mendefinisikan PERILAKU atau AKSI       │
│  yang dapat dilakukan oleh objek. Method dapat menerima input         │
│  (parameter) dan menghasilkan output (return value).                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR METHOD:                                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  accessModifier returnType methodName(parameterList) {         │   │
│  │      // Body method                                             │   │
│  │      // Logika/operasi                                          │   │
│  │      return value;  // jika ada return type                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐ │   │
│  │  │  public double hitungLuas(double panjang, double lebar) {  │ │   │
│  │  │      double luas = panjang * lebar;                        │ │   │
│  │  │      return luas;                                          │ │   │
│  │  │  }                                                         │ │   │
│  │  └────────────────────────────────────────────────────────────┘ │   │
│  │       │       │          │              │                       │   │
│  │       │       │          │              └── Parameter           │   │
│  │       │       │          └── Method Name                        │   │
│  │       │       └── Return Type (tipe data yang dikembalikan)    │   │
│  │       └── Access Modifier                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Jenis-Jenis Method

```
JENIS-JENIS METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BERDASARKAN RETURN TYPE:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A. void METHOD (Tidak mengembalikan nilai)                    │   │
│  │  ┌──────────────────────────────────────────┐                   │   │
│  │  │  public void tampilkanInfo() {           │                   │   │
│  │  │      System.out.println("Info...");      │                   │   │
│  │  │  }                                       │                   │   │
│  │  └──────────────────────────────────────────┘                   │   │
│  │                                                                  │   │
│  │  B. NON-VOID METHOD (Mengembalikan nilai)                      │   │
│  │  ┌──────────────────────────────────────────┐                   │   │
│  │  │  public int hitungUmur() {               │                   │   │
│  │  │      return 2024 - tahunLahir;           │                   │   │
│  │  │  }                                       │                   │   │
│  │  │                                          │                   │   │
│  │  │  public String getNama() {               │                   │   │
│  │  │      return this.nama;                   │                   │   │
│  │  │  }                                       │                   │   │
│  │  └──────────────────────────────────────────┘                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BERDASARKAN PARAMETER:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A. TANPA PARAMETER                                             │   │
│  │  ┌──────────────────────────────────────────┐                   │   │
│  │  │  public void sapa() {                    │                   │   │
│  │  │      System.out.println("Halo!");        │                   │   │
│  │  │  }                                       │                   │   │
│  │  └──────────────────────────────────────────┘                   │   │
│  │                                                                  │   │
│  │  B. DENGAN PARAMETER                                            │   │
│  │  ┌──────────────────────────────────────────┐                   │   │
│  │  │  public void sapa(String nama) {         │                   │   │
│  │  │      System.out.println("Halo, " + nama);│                   │   │
│  │  │  }                                       │                   │   │
│  │  └──────────────────────────────────────────┘                   │   │
│  │                                                                  │   │
│  │  C. DENGAN MULTIPLE PARAMETER                                   │   │
│  │  ┌──────────────────────────────────────────┐                   │   │
│  │  │  public double hitung(int a, int b) {    │                   │   │
│  │  │      return a + b;                       │                   │   │
│  │  │  }                                       │                   │   │
│  │  └──────────────────────────────────────────┘                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Parameter dan Argumen

```
PARAMETER VS ARGUMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PARAMETER: Variabel dalam DEFINISI method                             │
│  ARGUMEN  : Nilai yang DIKIRIM saat memanggil method                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // PARAMETER dalam definisi method                             │   │
│  │  public void setNama(String namaBaru) {   ← "namaBaru" = param │   │
│  │      this.nama = namaBaru;                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // ARGUMEN saat memanggil method                               │   │
│  │  mhs.setNama("Budi Santoso");   ← "Budi Santoso" = argumen     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PASS BY VALUE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Di Java, semua parameter di-pass by value:                    │   │
│  │                                                                  │   │
│  │  • PRIMITIVE: Nilai di-copy, perubahan tidak mempengaruhi     │   │
│  │               variabel asli                                     │   │
│  │                                                                  │   │
│  │  • REFERENCE: Alamat reference di-copy, sehingga method       │   │
│  │               dapat mengubah atribut objek                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Method Overloading

```
METHOD OVERLOADING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Method overloading adalah kemampuan untuk memiliki BEBERAPA METHOD   │
│  dengan NAMA YANG SAMA tapi dengan PARAMETER BERBEDA dalam satu class │
│                                                                         │
│  ATURAN OVERLOADING:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Jumlah parameter berbeda                                    │   │
│  │  ✓ Tipe parameter berbeda                                      │   │
│  │  ✓ Urutan tipe parameter berbeda                               │   │
│  │                                                                  │   │
│  │  ✗ Return type TIDAK cukup untuk overloading                   │   │
│  │  ✗ Nama parameter TIDAK cukup untuk overloading                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  class Kalkulator {                                             │   │
│  │                                                                  │   │
│  │      // Overload: Jumlah parameter berbeda                     │   │
│  │      int tambah(int a, int b) {                                │   │
│  │          return a + b;                                          │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      int tambah(int a, int b, int c) {                         │   │
│  │          return a + b + c;                                      │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Overload: Tipe parameter berbeda                       │   │
│  │      double tambah(double a, double b) {                       │   │
│  │          return a + b;                                          │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Penggunaan                                                  │   │
│  │  Kalkulator calc = new Kalkulator();                           │   │
│  │  calc.tambah(1, 2);         // Memilih method int, int        │   │
│  │  calc.tambah(1, 2, 3);      // Memilih method int, int, int   │   │
│  │  calc.tambah(1.5, 2.5);     // Memilih method double, double  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Constructor

### 4.1 Definisi Constructor

```
CONSTRUCTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Constructor adalah METHOD KHUSUS yang dipanggil SECARA OTOMATIS      │
│  saat objek dibuat (instantiation). Digunakan untuk INISIALISASI      │
│  atribut objek.                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK CONSTRUCTOR:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Nama SAMA dengan nama class                                │   │
│  │  2. TIDAK memiliki return type (bahkan void pun TIDAK)         │   │
│  │  3. Dipanggil OTOMATIS saat "new ClassName()"                  │   │
│  │  4. Tidak bisa dipanggil langsung seperti method biasa         │   │
│  │  5. Dapat di-OVERLOAD (multiple constructors)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  public class NamaClass {                                       │   │
│  │                                                                  │   │
│  │      // Constructor                                             │   │
│  │      public NamaClass() {     ← Nama sama dengan class         │   │
│  │          // Inisialisasi      ← Tidak ada return type          │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Dipanggil dengan:                                           │   │
│  │  NamaClass obj = new NamaClass();                              │   │
│  │                       ↑                                         │   │
│  │                  Constructor dipanggil                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Jenis-Jenis Constructor

```java
public class Mahasiswa {
    
    String nim;
    String nama;
    String jurusan;
    double ipk;
    
    // ========== 1. DEFAULT CONSTRUCTOR ==========
    // Tanpa parameter, inisialisasi dengan nilai default
    public Mahasiswa() {
        this.nim = "";
        this.nama = "";
        this.jurusan = "";
        this.ipk = 0.0;
        System.out.println("Default constructor dipanggil");
    }
    
    // ========== 2. PARAMETERIZED CONSTRUCTOR ==========
    // Dengan parameter untuk inisialisasi langsung
    public Mahasiswa(String nim, String nama) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = "";
        this.ipk = 0.0;
        System.out.println("Constructor 2 parameter dipanggil");
    }
    
    // ========== 3. FULL PARAMETERIZED CONSTRUCTOR ==========
    public Mahasiswa(String nim, String nama, String jurusan, double ipk) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = jurusan;
        this.ipk = ipk;
        System.out.println("Constructor 4 parameter dipanggil");
    }
    
    // ========== 4. COPY CONSTRUCTOR ==========
    // Membuat objek baru dari objek yang sudah ada
    public Mahasiswa(Mahasiswa other) {
        this.nim = other.nim;
        this.nama = other.nama;
        this.jurusan = other.jurusan;
        this.ipk = other.ipk;
        System.out.println("Copy constructor dipanggil");
    }
}

// Penggunaan
public class Main {
    public static void main(String[] args) {
        // Menggunakan default constructor
        Mahasiswa mhs1 = new Mahasiswa();
        
        // Menggunakan constructor 2 parameter
        Mahasiswa mhs2 = new Mahasiswa("001", "Budi");
        
        // Menggunakan constructor 4 parameter
        Mahasiswa mhs3 = new Mahasiswa("002", "Ani", "IF", 3.5);
        
        // Menggunakan copy constructor
        Mahasiswa mhs4 = new Mahasiswa(mhs3);  // Copy dari mhs3
    }
}
```

### 4.3 Constructor Chaining

```
CONSTRUCTOR CHAINING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Constructor Chaining adalah teknik memanggil CONSTRUCTOR LAIN        │
│  dari dalam constructor menggunakan keyword "this()"                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```java
public class Mahasiswa {
    
    String nim;
    String nama;
    String jurusan;
    double ipk;
    
    // Full constructor (master)
    public Mahasiswa(String nim, String nama, String jurusan, double ipk) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = jurusan;
        this.ipk = ipk;
    }
    
    // Constructor dengan 2 parameter → memanggil constructor 4 parameter
    public Mahasiswa(String nim, String nama) {
        this(nim, nama, "Belum Dipilih", 0.0);  // Chaining!
    }
    
    // Default constructor → memanggil constructor 2 parameter
    public Mahasiswa() {
        this("", "Unknown");  // Chaining!
    }
}
```

```
VISUALISASI CONSTRUCTOR CHAINING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  new Mahasiswa()                                                       │
│        │                                                                │
│        ▼                                                                │
│  ┌─────────────────────────────────────┐                               │
│  │  Mahasiswa()                        │                               │
│  │  {                                  │                               │
│  │      this("", "Unknown");  ─────────┼───────────────┐               │
│  │  }                                  │               │               │
│  └─────────────────────────────────────┘               │               │
│                                                        ▼               │
│                              ┌─────────────────────────────────────┐   │
│                              │  Mahasiswa(String nim, String nama) │   │
│                              │  {                                  │   │
│                              │      this(nim, nama, "...", 0.0); ──┼──┐│
│                              │  }                                  │  ││
│                              └─────────────────────────────────────┘  ││
│                                                                       ▼│
│                              ┌─────────────────────────────────────────┐
│                              │  Mahasiswa(String, String, String, double)
│                              │  {                                      
│                              │      this.nim = nim;      ← FINAL       
│                              │      this.nama = nama;      Execution   
│                              │      this.jurusan = jurusan;            
│                              │      this.ipk = ipk;                    
│                              │  }                                      
│                              └─────────────────────────────────────────┘
│                                                                         │
│  ATURAN this():                                                        │
│  • HARUS menjadi statement PERTAMA dalam constructor                   │
│  • Tidak boleh ada rekursi (constructor memanggil dirinya sendiri)    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Keyword `this`

### 5.1 Penggunaan Keyword `this`

```
KEYWORD "this"

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "this" adalah REFERENCE ke OBJEK SAAT INI (current object).          │
│  Digunakan untuk:                                                       │
│                                                                         │
│  1. MEMBEDAKAN atribut dengan parameter yang namanya sama              │
│  2. MEMANGGIL constructor lain (constructor chaining)                  │
│  3. MELEWATKAN objek saat ini sebagai parameter                        │
│  4. MENGEMBALIKAN objek saat ini dari method                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```java
public class Mahasiswa {
    
    String nama;    // Instance variable
    int umur;
    
    // ========== PENGGUNAAN 1: Membedakan atribut dengan parameter ==========
    public void setNama(String nama) {
        this.nama = nama;   // this.nama = atribut, nama = parameter
        //  ↑           ↑
        // Atribut   Parameter
    }
    
    // ========== PENGGUNAAN 2: Constructor chaining ==========
    public Mahasiswa() {
        this("Unknown", 0);  // Memanggil constructor lain
    }
    
    public Mahasiswa(String nama, int umur) {
        this.nama = nama;
        this.umur = umur;
    }
    
    // ========== PENGGUNAAN 3: Melewatkan this sebagai parameter ==========
    public void daftarMataKuliah(MataKuliah mk) {
        mk.tambahMahasiswa(this);  // Melewatkan objek ini
    }
    
    // ========== PENGGUNAAN 4: Method chaining (fluent interface) ==========
    public Mahasiswa setNamaChain(String nama) {
        this.nama = nama;
        return this;  // Mengembalikan objek saat ini
    }
    
    public Mahasiswa setUmurChain(int umur) {
        this.umur = umur;
        return this;
    }
}

// Method chaining usage
public class Main {
    public static void main(String[] args) {
        Mahasiswa mhs = new Mahasiswa()
            .setNamaChain("Budi")     // Chained call
            .setUmurChain(20);        // Chained call
    }
}
```

---

## 6. Contoh Program Lengkap

### 6.1 Case Study: Sistem Rekening Bank

```java
// ========== File: RekeningBank.java ==========
public class RekeningBank {
    
    // ===== CLASS VARIABLES =====
    private static int counter = 0;
    private static double sukuBunga = 0.05;  // 5%
    
    // ===== INSTANCE VARIABLES =====
    private String nomorRekening;
    private String namaPemilik;
    private double saldo;
    
    // ===== CONSTRUCTORS =====
    
    // Default constructor
    public RekeningBank() {
        this("Unknown", 0);
    }
    
    // Parameterized constructor
    public RekeningBank(String namaPemilik, double saldoAwal) {
        counter++;
        this.nomorRekening = generateNomorRekening();
        this.namaPemilik = namaPemilik;
        this.saldo = saldoAwal;
    }
    
    // Copy constructor
    public RekeningBank(RekeningBank other) {
        counter++;
        this.nomorRekening = generateNomorRekening();
        this.namaPemilik = other.namaPemilik;
        this.saldo = other.saldo;
    }
    
    // ===== PRIVATE METHOD =====
    private String generateNomorRekening() {
        return "REK-" + String.format("%04d", counter);
    }
    
    // ===== PUBLIC METHODS =====
    
    // Getter methods
    public String getNomorRekening() {
        return this.nomorRekening;
    }
    
    public String getNamaPemilik() {
        return this.namaPemilik;
    }
    
    public double getSaldo() {
        return this.saldo;
    }
    
    // Setter methods
    public void setNamaPemilik(String namaPemilik) {
        this.namaPemilik = namaPemilik;
    }
    
    // Business methods
    public boolean setor(double jumlah) {
        if (jumlah > 0) {
            this.saldo += jumlah;
            System.out.println("Setor Rp " + jumlah + " berhasil.");
            return true;
        }
        System.out.println("Jumlah tidak valid!");
        return false;
    }
    
    public boolean tarik(double jumlah) {
        if (jumlah > 0 && jumlah <= this.saldo) {
            this.saldo -= jumlah;
            System.out.println("Tarik Rp " + jumlah + " berhasil.");
            return true;
        }
        System.out.println("Penarikan gagal! Saldo tidak cukup.");
        return false;
    }
    
    // Method overloading - transfer
    public boolean transfer(RekeningBank tujuan, double jumlah) {
        if (this.tarik(jumlah)) {
            tujuan.setor(jumlah);
            System.out.println("Transfer ke " + tujuan.getNomorRekening() + " berhasil.");
            return true;
        }
        return false;
    }
    
    public boolean transfer(String nomorRekeningTujuan, double jumlah) {
        System.out.println("Transfer ke rekening " + nomorRekeningTujuan);
        // Implementasi pencarian rekening berdasarkan nomor
        return false;  // Simplified
    }
    
    // Hitung bunga
    public double hitungBunga() {
        return this.saldo * sukuBunga;
    }
    
    public double hitungBunga(int bulan) {
        return this.saldo * (sukuBunga / 12) * bulan;
    }
    
    // Tampilkan info
    public void tampilkanInfo() {
        System.out.println("\n================================");
        System.out.println("Nomor Rekening : " + nomorRekening);
        System.out.println("Nama Pemilik   : " + namaPemilik);
        System.out.println("Saldo          : Rp " + saldo);
        System.out.println("================================");
    }
    
    // Static method
    public static int getTotalRekening() {
        return counter;
    }
    
    public static void setSukuBunga(double bunga) {
        sukuBunga = bunga;
    }
}

// ========== File: Main.java ==========
public class Main {
    public static void main(String[] args) {
        
        System.out.println("=== DEMO SISTEM REKENING BANK ===\n");
        
        // Membuat rekening
        RekeningBank rek1 = new RekeningBank("Budi Santoso", 1000000);
        RekeningBank rek2 = new RekeningBank("Ani Wijaya", 500000);
        
        // Tampilkan info awal
        rek1.tampilkanInfo();
        rek2.tampilkanInfo();
        
        // Operasi
        System.out.println("\n--- Operasi Transaksi ---");
        rek1.setor(500000);
        rek1.tarik(200000);
        rek1.transfer(rek2, 300000);
        
        // Tampilkan info akhir
        rek1.tampilkanInfo();
        rek2.tampilkanInfo();
        
        // Hitung bunga
        System.out.println("\nBunga 6 bulan untuk " + rek1.getNamaPemilik() + 
                          ": Rp " + rek1.hitungBunga(6));
        
        // Total rekening
        System.out.println("\nTotal Rekening: " + RekeningBank.getTotalRekening());
    }
}
```

---

## 7. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ATRIBUT                                                            │
│     • Instance Variable: unik per objek (tanpa static)                │
│     • Class Variable: dibagi semua objek (dengan static)              │
│                                                                         │
│  2. METHOD                                                             │
│     • Void method: tidak mengembalikan nilai                          │
│     • Non-void method: mengembalikan nilai dengan return              │
│     • Dapat memiliki parameter                                        │
│     • Method Overloading: nama sama, parameter berbeda                │
│                                                                         │
│  3. CONSTRUCTOR                                                        │
│     • Method khusus untuk inisialisasi                                │
│     • Nama SAMA dengan nama class                                     │
│     • TIDAK ada return type                                           │
│     • Constructor Overloading: multiple constructors                  │
│     • Constructor Chaining: this()                                    │
│                                                                         │
│  4. KEYWORD "this"                                                     │
│     • Reference ke objek saat ini                                     │
│     • Membedakan atribut dengan parameter                             │
│     • Memanggil constructor lain                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

### Latihan 1: Membuat Class dengan Constructor Overloading

```
LATIHAN

Buat class "Buku" dengan spesifikasi:

ATRIBUT:
- isbn, judul, penulis, tahunTerbit, harga

CONSTRUCTOR:
- Default constructor
- Constructor dengan isbn dan judul
- Constructor dengan semua parameter
- Copy constructor

METHOD:
- Getter dan setter untuk semua atribut
- tampilkanInfo()
- hitungDiskon(double persen)
```

---

## 9. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). Addison-Wesley.
2. Schildt, H. (2018). *Java: A Beginner's Guide* (8th ed.). McGraw-Hill.
3. Oracle. (2023). *The Java Tutorials - Constructors*.

---

## 10. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Encapsulation (Enkapsulasi)**
- Access Modifier (public, private, protected, default)
- Getter dan Setter
- Data Hiding
- Immutable Objects
