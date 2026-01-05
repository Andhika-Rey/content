# Inheritance (Pewarisan)
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** inheritance, extends, super class, sub class, overriding, super keyword

---

## 1. Pendahuluan

```
INHERITANCE (PEWARISAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Inheritance adalah PILAR KEDUA dari OOP yang memungkinkan sebuah     │
│  class MEWARISI atribut dan method dari class lain. Ini menciptakan   │
│  hubungan "IS-A" antara parent class dan child class.                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGGUNAKAN      │  │  MENERAPKAN       │  │
│  │  KONSEP           │  │  EXTENDS &        │  │  METHOD           │  │
│  │  INHERITANCE      │  │  SUPER            │  │  OVERRIDING       │  │
│  │                   │  │                   │  │                   │  │
│  │  IS-A relation,   │  │  Mewarisi class,  │  │  Override method, │  │
│  │  parent-child,    │  │  akses parent,    │  │  @Override,       │  │
│  │  hierarchy        │  │  constructor      │  │  covariant        │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "Inheritance provides a powerful and natural mechanism for           │
│   organizing and structuring your software."                           │
│                                           — Oracle Java Documentation  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Inheritance

### 2.1 Definisi Inheritance

```
DEFINISI INHERITANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INHERITANCE ADALAH:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Mekanisme di mana sebuah class (CHILD/SUBCLASS) dapat         │   │
│  │  mewarisi atribut dan method dari class lain (PARENT/SUPERCLASS│   │
│  │                                                                  │   │
│  │  • PARENT CLASS = Super Class = Base Class                     │   │
│  │  • CHILD CLASS  = Sub Class = Derived Class                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN "IS-A":                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kucing IS-A Hewan      ──►  Kucing mewarisi dari Hewan        │   │
│  │  Mobil IS-A Kendaraan   ──►  Mobil mewarisi dari Kendaraan     │   │
│  │  Mahasiswa IS-A Orang   ──►  Mahasiswa mewarisi dari Orang     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌─────────────┐                              │   │
│  │                    │   HEWAN     │  ← Parent/Super Class       │   │
│  │                    │ (umum)      │                              │   │
│  │                    ├─────────────┤                              │   │
│  │                    │ nama        │                              │   │
│  │                    │ umur        │                              │   │
│  │                    ├─────────────┤                              │   │
│  │                    │ makan()     │                              │   │
│  │                    │ tidur()     │                              │   │
│  │                    └──────┬──────┘                              │   │
│  │                           │                                      │   │
│  │               ┌───────────┼───────────┐                         │   │
│  │               │           │           │                         │   │
│  │               ▼           ▼           ▼                         │   │
│  │         ┌─────────┐ ┌─────────┐ ┌─────────┐                    │   │
│  │         │  KUCING │ │  ANJING │ │  BURUNG │  ← Child/Subclass  │   │
│  │         │(spesifik│ │(spesifik│ │(spesifik│                    │   │
│  │         ├─────────┤ ├─────────┤ ├─────────┤                    │   │
│  │         │ meong() │ │ gonggong│ │ terbang │                    │   │
│  │         └─────────┘ └─────────┘ └─────────┘                    │   │
│  │                                                                  │   │
│  │         Semua child mewarisi: nama, umur, makan(), tidur()     │   │
│  │         Tapi punya method spesifik masing-masing                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Mengapa Menggunakan Inheritance?

```
MANFAAT INHERITANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CODE REUSABILITY (Penggunaan Ulang Kode)                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Kode yang umum ditulis SEKALI di parent class dan diwarisi   │   │
│  │  oleh semua child class. Tidak perlu menulis ulang.            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. EXTENSIBILITY (Dapat Diperluas)                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Child class dapat menambahkan atribut dan method baru         │   │
│  │  tanpa mengubah parent class.                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. MAINTAINABILITY (Mudah Dipelihara)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Perubahan di parent class otomatis berlaku untuk semua       │   │
│  │  child class.                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. POLYMORPHISM SUPPORT                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Inheritance adalah dasar untuk polymorphism                   │   │
│  │  (akan dibahas di materi selanjutnya).                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. LOGICAL STRUCTURE (Struktur Logis)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Memodelkan hubungan hierarkis yang natural seperti di        │   │
│  │  dunia nyata.                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Keyword `extends`

### 3.1 Syntax Dasar

```java
// Parent Class (Super Class)
public class ParentClass {
    // Atribut parent
    // Method parent
}

// Child Class (Sub Class) - menggunakan extends
public class ChildClass extends ParentClass {
    // Mewarisi semua atribut dan method dari ParentClass
    // Dapat menambahkan atribut dan method baru
}
```

### 3.2 Contoh Implementasi

```java
// ========== PARENT CLASS ==========
public class Hewan {
    
    // Atribut
    protected String nama;
    protected int umur;
    protected String jenis;
    
    // Constructor
    public Hewan(String nama, int umur) {
        this.nama = nama;
        this.umur = umur;
        this.jenis = "Tidak diketahui";
    }
    
    // Method
    public void makan() {
        System.out.println(nama + " sedang makan.");
    }
    
    public void tidur() {
        System.out.println(nama + " sedang tidur.");
    }
    
    public void tampilkanInfo() {
        System.out.println("Nama : " + nama);
        System.out.println("Umur : " + umur + " tahun");
        System.out.println("Jenis: " + jenis);
    }
}

// ========== CHILD CLASS 1 ==========
public class Kucing extends Hewan {
    
    // Atribut tambahan (hanya milik Kucing)
    private String warnaRambut;
    
    // Constructor
    public Kucing(String nama, int umur, String warnaRambut) {
        super(nama, umur);  // Memanggil constructor parent
        this.jenis = "Kucing";
        this.warnaRambut = warnaRambut;
    }
    
    // Method tambahan (hanya milik Kucing)
    public void meong() {
        System.out.println(nama + " bersuara: Meooong!");
    }
    
    public void cakar() {
        System.out.println(nama + " mencakar.");
    }
    
    // Getter untuk atribut baru
    public String getWarnaRambut() {
        return warnaRambut;
    }
}

// ========== CHILD CLASS 2 ==========
public class Anjing extends Hewan {
    
    // Atribut tambahan
    private String ras;
    
    // Constructor
    public Anjing(String nama, int umur, String ras) {
        super(nama, umur);
        this.jenis = "Anjing";
        this.ras = ras;
    }
    
    // Method tambahan
    public void gonggong() {
        System.out.println(nama + " bersuara: Guk guk guk!");
    }
    
    public void jilatMuka() {
        System.out.println(nama + " menjilat muka tuannya.");
    }
    
    public String getRas() {
        return ras;
    }
}

// ========== MAIN CLASS ==========
public class Main {
    public static void main(String[] args) {
        
        // Membuat objek Kucing
        Kucing kucing = new Kucing("Mochi", 2, "Orange");
        
        // Menggunakan method dari PARENT (Hewan)
        kucing.tampilkanInfo();   // Inherited
        kucing.makan();           // Inherited
        kucing.tidur();           // Inherited
        
        // Menggunakan method dari CHILD (Kucing)
        kucing.meong();           // Own method
        kucing.cakar();           // Own method
        
        System.out.println();
        
        // Membuat objek Anjing
        Anjing anjing = new Anjing("Buddy", 3, "Golden Retriever");
        
        anjing.tampilkanInfo();   // Inherited
        anjing.makan();           // Inherited
        anjing.gonggong();        // Own method
        anjing.jilatMuka();       // Own method
    }
}
```

---

## 4. Keyword `super`

### 4.1 Kegunaan Keyword `super`

```
KEYWORD SUPER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Keyword "super" digunakan untuk MENGAKSES member dari PARENT class:  │
│                                                                         │
│  1. MEMANGGIL CONSTRUCTOR PARENT                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  super(parameter1, parameter2);                                │   │
│  │                                                                  │   │
│  │  • HARUS menjadi statement PERTAMA dalam constructor child     │   │
│  │  • Digunakan untuk menginisialisasi atribut parent             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. MENGAKSES ATRIBUT PARENT                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  super.namaAtribut                                             │   │
│  │                                                                  │   │
│  │  • Digunakan jika ada nama atribut yang sama (shadowing)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. MEMANGGIL METHOD PARENT                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  super.namaMethod();                                           │   │
│  │                                                                  │   │
│  │  • Digunakan untuk memanggil versi parent dari method          │   │
│  │    yang di-override                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Penggunaan `super`

```java
// Parent Class
public class Kendaraan {
    
    protected String merk;
    protected int tahun;
    protected int kecepatan;
    
    public Kendaraan(String merk, int tahun) {
        this.merk = merk;
        this.tahun = tahun;
        this.kecepatan = 0;
    }
    
    public void jalan() {
        kecepatan = 20;
        System.out.println(merk + " berjalan dengan kecepatan " + kecepatan + " km/h");
    }
    
    public void berhenti() {
        kecepatan = 0;
        System.out.println(merk + " berhenti.");
    }
    
    public void tampilkanInfo() {
        System.out.println("Merk  : " + merk);
        System.out.println("Tahun : " + tahun);
    }
}

// Child Class
public class Mobil extends Kendaraan {
    
    private int jumlahPintu;
    private String tipeBBM;
    
    public Mobil(String merk, int tahun, int jumlahPintu, String tipeBBM) {
        // 1. MEMANGGIL CONSTRUCTOR PARENT
        super(merk, tahun);  // HARUS pertama!
        
        this.jumlahPintu = jumlahPintu;
        this.tipeBBM = tipeBBM;
    }
    
    // Override method dengan memanggil versi parent
    @Override
    public void jalan() {
        // 3. MEMANGGIL METHOD PARENT
        super.jalan();  // Panggil method jalan() dari Kendaraan
        
        // Tambahan behavior untuk Mobil
        System.out.println("Mobil menyalakan AC.");
    }
    
    @Override
    public void tampilkanInfo() {
        // Memanggil tampilkanInfo() dari parent
        super.tampilkanInfo();
        
        // Menambahkan info khusus Mobil
        System.out.println("Pintu : " + jumlahPintu);
        System.out.println("BBM   : " + tipeBBM);
    }
    
    // Method khusus Mobil
    public void klakson() {
        System.out.println(merk + " membunyikan klakson: Tiiiin!");
    }
}
```

---

## 5. Method Overriding

### 5.1 Konsep Method Overriding

```
METHOD OVERRIDING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Method Overriding adalah ketika CHILD class menyediakan IMPLEMENTASI │
│  BARU untuk method yang sudah ada di PARENT class.                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ATURAN OVERRIDING:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Nama method HARUS SAMA                                     │   │
│  │  2. Parameter HARUS SAMA (jumlah, tipe, urutan)                │   │
│  │  3. Return type SAMA atau COVARIANT (turunan)                  │   │
│  │  4. Access modifier: sama atau LEBIH TERBUKA                   │   │
│  │  5. Tidak bisa override method yang bersifat:                  │   │
│  │     - final                                                     │   │
│  │     - static                                                    │   │
│  │     - private (karena tidak diwarisi)                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│       PARENT: Hewan                                                    │
│       ┌─────────────────────────────────────────┐                      │
│       │  void suara() {                         │                      │
│       │      System.out.println("...");         │  ← Versi umum       │
│       │  }                                      │                      │
│       └─────────────────────────────────────────┘                      │
│                      │                                                  │
│                      │ extends                                          │
│                      ▼                                                  │
│       CHILD: Kucing                                                    │
│       ┌─────────────────────────────────────────┐                      │
│       │  @Override                              │                      │
│       │  void suara() {                         │                      │
│       │      System.out.println("Meong!");      │  ← Versi spesifik   │
│       │  }                                      │                      │
│       └─────────────────────────────────────────┘                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Annotation `@Override`

```
ANNOTATION @Override

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  @Override adalah ANNOTATION yang memberitahu compiler bahwa method   │
│  ini dimaksudkan untuk meng-override method parent.                    │
│                                                                         │
│  MANFAAT:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. COMPILE-TIME CHECK                                         │   │
│  │     Compiler akan error jika method tidak benar-benar          │   │
│  │     override method parent (misal typo nama method)            │   │
│  │                                                                  │   │
│  │  2. READABILITY                                                 │   │
│  │     Programmer lain langsung tahu bahwa method ini             │   │
│  │     meng-override method parent                                │   │
│  │                                                                  │   │
│  │  3. DOCUMENTATION                                               │   │
│  │     Berfungsi sebagai dokumentasi kode                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH ERROR DETECTION:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  class Hewan {                                                  │   │
│  │      void makan() { ... }                                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  class Kucing extends Hewan {                                   │   │
│  │      @Override                                                  │   │
│  │      void Makan() { ... }  // ERROR! 'M' capital              │   │
│  │                            // tidak ada method Makan() di Hewan│   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Contoh Complete Overriding

```java
// Parent Class
public class Bentuk {
    
    protected String nama;
    protected String warna;
    
    public Bentuk(String nama, String warna) {
        this.nama = nama;
        this.warna = warna;
    }
    
    // Method yang akan di-override
    public double hitungLuas() {
        return 0;  // Default, akan di-override oleh child
    }
    
    public double hitungKeliling() {
        return 0;  // Default
    }
    
    public void tampilkanInfo() {
        System.out.println("Nama  : " + nama);
        System.out.println("Warna : " + warna);
    }
}

// Child Class 1: Persegi
public class Persegi extends Bentuk {
    
    private double sisi;
    
    public Persegi(String warna, double sisi) {
        super("Persegi", warna);
        this.sisi = sisi;
    }
    
    @Override
    public double hitungLuas() {
        return sisi * sisi;
    }
    
    @Override
    public double hitungKeliling() {
        return 4 * sisi;
    }
    
    @Override
    public void tampilkanInfo() {
        super.tampilkanInfo();
        System.out.println("Sisi     : " + sisi);
        System.out.println("Luas     : " + hitungLuas());
        System.out.println("Keliling : " + hitungKeliling());
    }
}

// Child Class 2: Lingkaran
public class Lingkaran extends Bentuk {
    
    private double jariJari;
    
    public Lingkaran(String warna, double jariJari) {
        super("Lingkaran", warna);
        this.jariJari = jariJari;
    }
    
    @Override
    public double hitungLuas() {
        return Math.PI * jariJari * jariJari;
    }
    
    @Override
    public double hitungKeliling() {
        return 2 * Math.PI * jariJari;
    }
    
    @Override
    public void tampilkanInfo() {
        super.tampilkanInfo();
        System.out.println("Jari-jari: " + jariJari);
        System.out.printf("Luas     : %.2f%n", hitungLuas());
        System.out.printf("Keliling : %.2f%n", hitungKeliling());
    }
}

// Child Class 3: Segitiga
public class Segitiga extends Bentuk {
    
    private double alas;
    private double tinggi;
    private double sisiMiring1;
    private double sisiMiring2;
    
    public Segitiga(String warna, double alas, double tinggi, 
                    double sisiMiring1, double sisiMiring2) {
        super("Segitiga", warna);
        this.alas = alas;
        this.tinggi = tinggi;
        this.sisiMiring1 = sisiMiring1;
        this.sisiMiring2 = sisiMiring2;
    }
    
    @Override
    public double hitungLuas() {
        return 0.5 * alas * tinggi;
    }
    
    @Override
    public double hitungKeliling() {
        return alas + sisiMiring1 + sisiMiring2;
    }
}
```

---

## 6. Tipe-Tipe Inheritance

### 6.1 Jenis Inheritance

```
TIPE-TIPE INHERITANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SINGLE INHERITANCE                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Satu child mewarisi dari SATU parent saja                     │   │
│  │  Java HANYA mendukung single inheritance untuk class           │   │
│  │                                                                  │   │
│  │       ┌───────────┐                                             │   │
│  │       │   Parent  │                                             │   │
│  │       └─────┬─────┘                                             │   │
│  │             │                                                    │   │
│  │             ▼                                                    │   │
│  │       ┌───────────┐                                             │   │
│  │       │   Child   │                                             │   │
│  │       └───────────┘                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. MULTILEVEL INHERITANCE                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Rantai inheritance: A → B → C                                 │   │
│  │                                                                  │   │
│  │       ┌───────────┐                                             │   │
│  │       │ Makhluk   │                                             │   │
│  │       └─────┬─────┘                                             │   │
│  │             │                                                    │   │
│  │             ▼                                                    │   │
│  │       ┌───────────┐                                             │   │
│  │       │  Hewan    │                                             │   │
│  │       └─────┬─────┘                                             │   │
│  │             │                                                    │   │
│  │             ▼                                                    │   │
│  │       ┌───────────┐                                             │   │
│  │       │  Kucing   │                                             │   │
│  │       └───────────┘                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. HIERARCHICAL INHERITANCE                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Satu parent memiliki BANYAK child langsung                    │   │
│  │                                                                  │   │
│  │               ┌───────────┐                                     │   │
│  │               │  Hewan    │                                     │   │
│  │               └─────┬─────┘                                     │   │
│  │          ┌──────────┼──────────┐                                │   │
│  │          │          │          │                                │   │
│  │          ▼          ▼          ▼                                │   │
│  │     ┌────────┐ ┌────────┐ ┌────────┐                           │   │
│  │     │ Kucing │ │ Anjing │ │ Burung │                           │   │
│  │     └────────┘ └────────┘ └────────┘                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. MULTIPLE INHERITANCE (TIDAK DIDUKUNG JAVA UNTUK CLASS)            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Satu child mewarisi dari BANYAK parent                        │   │
│  │  ✗ Java TIDAK mendukung ini untuk class                       │   │
│  │  ✓ Tapi bisa dengan INTERFACE (implements multiple interfaces) │   │
│  │                                                                  │   │
│  │     ┌────────┐  ┌────────┐                                      │   │
│  │     │ Parent1│  │ Parent2│                                      │   │
│  │     └────┬───┘  └───┬────┘                                      │   │
│  │          │          │                                            │   │
│  │          └────┬─────┘                                            │   │
│  │               ▼                                                  │   │
│  │          ┌────────┐                                              │   │
│  │          │ Child  │  ← TIDAK BISA di Java (untuk class)        │   │
│  │          └────────┘                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Class Object (Root Class)

### 7.1 Class Object di Java

```
CLASS OBJECT - ROOT OF ALL CLASSES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Di Java, SEMUA class secara implisit mewarisi dari class "Object".   │
│  Object adalah ROOT dari semua class di Java.                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌──────────────────┐                         │   │
│  │                    │  java.lang.Object│  ← Root class          │   │
│  │                    └────────┬─────────┘                         │   │
│  │                             │                                    │   │
│  │       ┌─────────────────────┼─────────────────────┐             │   │
│  │       │            │        │        │            │             │   │
│  │       ▼            ▼        ▼        ▼            ▼             │   │
│  │   ┌───────┐   ┌───────┐ ┌───────┐ ┌───────┐ ┌───────────┐      │   │
│  │   │String │   │Integer│ │ Hewan │ │ Mobil │ │ YourClass │      │   │
│  │   └───────┘   └───────┘ └───────┘ └───────┘ └───────────┘      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METHOD-METHOD DARI CLASS Object (yang sering di-override):          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • toString()      : Representasi String dari objek             │   │
│  │  • equals(Object)  : Membandingkan kesamaan objek               │   │
│  │  • hashCode()      : Mengembalikan hash code objek              │   │
│  │  • getClass()      : Mengembalikan class dari objek             │   │
│  │  • clone()         : Membuat copy dari objek                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Override toString() dan equals()

```java
public class Mahasiswa {
    
    private String nim;
    private String nama;
    private double ipk;
    
    public Mahasiswa(String nim, String nama, double ipk) {
        this.nim = nim;
        this.nama = nama;
        this.ipk = ipk;
    }
    
    // Override toString() dari Object
    @Override
    public String toString() {
        return "Mahasiswa{nim='" + nim + "', nama='" + nama + "', ipk=" + ipk + "}";
    }
    
    // Override equals() dari Object
    @Override
    public boolean equals(Object obj) {
        // Check if same object
        if (this == obj) return true;
        
        // Check if null or different class
        if (obj == null || getClass() != obj.getClass()) return false;
        
        // Cast and compare fields
        Mahasiswa other = (Mahasiswa) obj;
        return nim.equals(other.nim);  // Mahasiswa sama jika NIM sama
    }
    
    // Best practice: override hashCode() jika override equals()
    @Override
    public int hashCode() {
        return nim.hashCode();
    }
}

// Penggunaan
public class Main {
    public static void main(String[] args) {
        Mahasiswa mhs1 = new Mahasiswa("123", "Budi", 3.5);
        Mahasiswa mhs2 = new Mahasiswa("123", "Budi Santoso", 3.8);
        Mahasiswa mhs3 = new Mahasiswa("456", "Ani", 3.9);
        
        // toString()
        System.out.println(mhs1);  // Otomatis memanggil toString()
        
        // equals()
        System.out.println(mhs1.equals(mhs2));  // true (NIM sama)
        System.out.println(mhs1.equals(mhs3));  // false (NIM berbeda)
    }
}
```

---

## 8. Keyword `final` dalam Inheritance

### 8.1 Penggunaan `final`

```
KEYWORD FINAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FINAL CLASS - Tidak bisa di-extend                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  public final class String { ... }                             │   │
│  │                                                                  │   │
│  │  // ERROR! Cannot extend final class                           │   │
│  │  public class MyString extends String { }                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. FINAL METHOD - Tidak bisa di-override                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Parent {                                                 │   │
│  │      public final void penting() {                             │   │
│  │          // Tidak boleh diubah oleh child                      │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  class Child extends Parent {                                   │   │
│  │      // ERROR! Cannot override final method                    │   │
│  │      @Override                                                  │   │
│  │      public void penting() { }                                 │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN MENGGUNAKAN FINAL:                                              │
│  • Class yang tidak boleh diubah perilakunya (String, Integer)        │
│  • Method yang implementasinya tidak boleh diubah                     │
│  • Mencegah inheritance yang tidak diinginkan                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Contoh Program Lengkap

### 9.1 Sistem Karyawan

```java
// ========== Parent Class ==========
public class Karyawan {
    
    protected String id;
    protected String nama;
    protected double gajiPokok;
    
    public Karyawan(String id, String nama, double gajiPokok) {
        this.id = id;
        this.nama = nama;
        this.gajiPokok = gajiPokok;
    }
    
    public double hitungGaji() {
        return gajiPokok;
    }
    
    public void tampilkanInfo() {
        System.out.println("\n=== Info Karyawan ===");
        System.out.println("ID   : " + id);
        System.out.println("Nama : " + nama);
        System.out.println("Gaji : Rp " + hitungGaji());
    }
}

// ========== Child Class 1: Manager ==========
public class Manager extends Karyawan {
    
    private double tunjangan;
    private double bonus;
    
    public Manager(String id, String nama, double gajiPokok, 
                   double tunjangan, double bonus) {
        super(id, nama, gajiPokok);
        this.tunjangan = tunjangan;
        this.bonus = bonus;
    }
    
    @Override
    public double hitungGaji() {
        return gajiPokok + tunjangan + bonus;
    }
    
    @Override
    public void tampilkanInfo() {
        System.out.println("\n=== Info Manager ===");
        System.out.println("ID        : " + id);
        System.out.println("Nama      : " + nama);
        System.out.println("Gaji Pokok: Rp " + gajiPokok);
        System.out.println("Tunjangan : Rp " + tunjangan);
        System.out.println("Bonus     : Rp " + bonus);
        System.out.println("Total Gaji: Rp " + hitungGaji());
    }
}

// ========== Child Class 2: Programmer ==========
public class Programmer extends Karyawan {
    
    private int jumlahProject;
    private double bonusPerProject;
    
    public Programmer(String id, String nama, double gajiPokok, 
                      int jumlahProject, double bonusPerProject) {
        super(id, nama, gajiPokok);
        this.jumlahProject = jumlahProject;
        this.bonusPerProject = bonusPerProject;
    }
    
    @Override
    public double hitungGaji() {
        return gajiPokok + (jumlahProject * bonusPerProject);
    }
    
    @Override
    public void tampilkanInfo() {
        System.out.println("\n=== Info Programmer ===");
        System.out.println("ID           : " + id);
        System.out.println("Nama         : " + nama);
        System.out.println("Gaji Pokok   : Rp " + gajiPokok);
        System.out.println("Jml Project  : " + jumlahProject);
        System.out.println("Bonus/Project: Rp " + bonusPerProject);
        System.out.println("Total Gaji   : Rp " + hitungGaji());
    }
}

// ========== Main ==========
public class Main {
    public static void main(String[] args) {
        
        Karyawan k1 = new Karyawan("K001", "Andi", 5000000);
        Manager m1 = new Manager("M001", "Budi", 10000000, 3000000, 2000000);
        Programmer p1 = new Programmer("P001", "Citra", 8000000, 3, 500000);
        
        k1.tampilkanInfo();
        m1.tampilkanInfo();
        p1.tampilkanInfo();
    }
}
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. INHERITANCE                                                        │
│     • Mewarisi atribut dan method dari parent class                   │
│     • Menggunakan keyword "extends"                                   │
│     • Membentuk hubungan IS-A                                         │
│                                                                         │
│  2. KEYWORD SUPER                                                      │
│     • super() - memanggil constructor parent                          │
│     • super.atribut - mengakses atribut parent                        │
│     • super.method() - memanggil method parent                        │
│                                                                         │
│  3. METHOD OVERRIDING                                                  │
│     • Menyediakan implementasi baru untuk method parent               │
│     • Menggunakan @Override annotation                                │
│     • Nama dan parameter harus sama                                   │
│                                                                         │
│  4. TIPE INHERITANCE                                                   │
│     • Single, Multilevel, Hierarchical                                │
│     • Multiple inheritance TIDAK didukung untuk class                 │
│                                                                         │
│  5. CLASS OBJECT                                                       │
│     • Root dari semua class di Java                                   │
│     • Override: toString(), equals(), hashCode()                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

Buat hierarki class sebagai berikut:

1. Parent: Elektronik
   - Atribut: merk, model, harga, daya (watt)
   - Method: nyalakan(), matikan(), tampilkanInfo()

2. Child 1: Televisi extends Elektronik
   - Atribut tambahan: ukuranLayar, tipe (LED/OLED)
   - Override: tampilkanInfo()
   - Method baru: gantiChannel(int channel)

3. Child 2: AC extends Elektronik
   - Atribut tambahan: pk, suhuMin, suhuMax
   - Override: tampilkanInfo()
   - Method baru: aturSuhu(int suhu)

4. Buat Main class untuk menguji semua class.
```

---

## 12. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). Addison-Wesley. - Item 18-19
2. Oracle. (2023). *The Java Tutorials - Inheritance*.
3. Sierra, K. & Bates, B. (2005). *Head First Java*. O'Reilly Media.

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Polymorphism (Polimorfisme)**
- Konsep polymorphism
- Runtime polymorphism
- Upcasting dan downcasting
- Method overloading vs overriding
- instanceof operator
