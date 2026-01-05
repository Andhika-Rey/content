# Abstraction (Abstraksi)
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** abstraction, abstract class, abstract method, interface, implements, contract

---

## 1. Pendahuluan

```
ABSTRACTION (ABSTRAKSI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Abstraction adalah PILAR KEEMPAT dari OOP yang menyembunyikan         │
│  detail implementasi dan hanya menampilkan FUNGSIONALITAS ESENSIAL    │
│  kepada pengguna.                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       ┌───────────────────┐                                     │   │
│  │       │   REMOTE TV       │                                     │   │
│  │       │  ┌───┐ ┌───┐      │                                     │   │
│  │       │  │ ▲ │ │ ▼ │ Vol  │  ← Tombol yang TERLIHAT            │   │
│  │       │  └───┘ └───┘      │    (interface sederhana)            │   │
│  │       │  ┌───┐ ┌───┐      │                                     │   │
│  │       │  │ + │ │ - │ Ch   │                                     │   │
│  │       │  └───┘ └───┘      │                                     │   │
│  │       └───────────────────┘                                     │   │
│  │                                                                  │   │
│  │       ┌───────────────────┐                                     │   │
│  │       │ SIRKUIT INTERNAL  │  ← Detail yang TERSEMBUNYI         │   │
│  │       │ ═══════════════   │    (implementasi kompleks)          │   │
│  │       │ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓   │                                     │   │
│  │       │ ║║║║║║║║║║║║║║   │                                     │   │
│  │       └───────────────────┘                                     │   │
│  │                                                                  │   │
│  │  User hanya perlu tahu APA yang bisa dilakukan,                │   │
│  │  TIDAK PERLU tahu BAGAIMANA cara kerjanya.                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENGGUNAKAN      │  │  MENGUASAI        │  │
│  │  ABSTRACT         │  │  INTERFACE        │  │  KAPAN PAKAI      │  │
│  │  CLASS            │  │                   │  │  MASING-MASING    │  │
│  │                   │  │                   │  │                   │  │
│  │  Abstract method, │  │  Contract,        │  │  Abstract vs      │  │
│  │  template,        │  │  multiple impl,   │  │  Interface,       │  │
│  │  partial impl     │  │  default method   │  │  design decision  │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Abstract Class

### 2.1 Definisi Abstract Class

```
ABSTRACT CLASS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Abstract class adalah class yang TIDAK BISA diinstansiasi langsung.  │
│  Digunakan sebagai TEMPLATE atau BLUEPRINT untuk class turunannya.    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. ✗ TIDAK BISA diinstansiasi dengan "new"                   │   │
│  │  2. ✓ BISA memiliki abstract method (tanpa body)              │   │
│  │  3. ✓ BISA memiliki concrete method (dengan body)             │   │
│  │  4. ✓ BISA memiliki constructor                               │   │
│  │  5. ✓ BISA memiliki atribut (instance variables)              │   │
│  │  6. ✓ Child class HARUS implement semua abstract method       │   │
│  │  7. ✓ Child class BISA override concrete method               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  public abstract class NamaClass {                             │   │
│  │      // Atribut                                                 │   │
│  │      protected String nama;                                     │   │
│  │                                                                  │   │
│  │      // Constructor                                             │   │
│  │      public NamaClass(String nama) { ... }                     │   │
│  │                                                                  │   │
│  │      // Abstract method (TANPA body)                           │   │
│  │      public abstract void metodAbstrak();                      │   │
│  │                                                                  │   │
│  │      // Concrete method (DENGAN body)                          │   │
│  │      public void metodKonkrit() { ... }                        │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Abstract Method

```
ABSTRACT METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Abstract method adalah method yang HANYA memiliki DEKLARASI,          │
│  tanpa IMPLEMENTASI (body). Child class WAJIB mengimplementasikan.    │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  public abstract void namaMethod();    ← Tidak ada { }         │   │
│  │  public abstract int hitungSesuatu();  ← Diakhiri dengan ;     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATURAN:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Abstract method HANYA boleh ada di abstract class          │   │
│  │  2. Abstract method TIDAK BOLEH private (harus bisa diakses)  │   │
│  │  3. Abstract method TIDAK BOLEH final (harus bisa override)   │   │
│  │  4. Abstract method TIDAK BOLEH static                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Contoh Abstract Class

```java
// ========== ABSTRACT CLASS ==========
public abstract class Bentuk {
    
    // Atribut (bisa ada di abstract class)
    protected String nama;
    protected String warna;
    
    // Constructor (bisa ada di abstract class)
    public Bentuk(String nama, String warna) {
        this.nama = nama;
        this.warna = warna;
    }
    
    // ABSTRACT METHOD - child WAJIB implement
    public abstract double hitungLuas();
    public abstract double hitungKeliling();
    
    // CONCRETE METHOD - sudah ada implementasi
    public void tampilkanInfo() {
        System.out.println("Bentuk    : " + nama);
        System.out.println("Warna     : " + warna);
        System.out.printf("Luas      : %.2f%n", hitungLuas());
        System.out.printf("Keliling  : %.2f%n", hitungKeliling());
    }
    
    // Getter
    public String getNama() {
        return nama;
    }
    
    public String getWarna() {
        return warna;
    }
}

// ========== CONCRETE CLASS 1: Persegi ==========
public class Persegi extends Bentuk {
    
    private double sisi;
    
    public Persegi(String warna, double sisi) {
        super("Persegi", warna);
        this.sisi = sisi;
    }
    
    // WAJIB implement abstract method
    @Override
    public double hitungLuas() {
        return sisi * sisi;
    }
    
    @Override
    public double hitungKeliling() {
        return 4 * sisi;
    }
}

// ========== CONCRETE CLASS 2: Lingkaran ==========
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
}

// ========== CONCRETE CLASS 3: Segitiga ==========
public class Segitiga extends Bentuk {
    
    private double alas, tinggi, sisi1, sisi2, sisi3;
    
    public Segitiga(String warna, double alas, double tinggi, 
                    double sisi1, double sisi2, double sisi3) {
        super("Segitiga", warna);
        this.alas = alas;
        this.tinggi = tinggi;
        this.sisi1 = sisi1;
        this.sisi2 = sisi2;
        this.sisi3 = sisi3;
    }
    
    @Override
    public double hitungLuas() {
        return 0.5 * alas * tinggi;
    }
    
    @Override
    public double hitungKeliling() {
        return sisi1 + sisi2 + sisi3;
    }
}

// ========== MAIN ==========
public class Main {
    public static void main(String[] args) {
        
        // TIDAK BISA: Bentuk b = new Bentuk(); // Error!
        
        // BISA: Menggunakan polymorphism
        Bentuk[] bentukArray = {
            new Persegi("Merah", 5),
            new Lingkaran("Biru", 3),
            new Segitiga("Hijau", 4, 3, 3, 4, 5)
        };
        
        for (Bentuk b : bentukArray) {
            b.tampilkanInfo();
            System.out.println();
        }
    }
}
```

---

## 3. Interface

### 3.1 Definisi Interface

```
INTERFACE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Interface adalah KONTRAK yang mendefinisikan APA yang harus          │
│  dilakukan class, TANPA menentukan BAGAIMANA implementasinya.         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK INTERFACE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Semua method secara default adalah public abstract         │   │
│  │  2. Semua variabel secara default adalah public static final   │   │
│  │  3. TIDAK BISA diinstansiasi                                   │   │
│  │  4. Class menggunakan keyword "implements"                     │   │
│  │  5. Satu class BISA implements BANYAK interface               │   │
│  │  6. Interface BISA extends interface lain                      │   │
│  │  7. Sejak Java 8: bisa memiliki default & static method       │   │
│  │  8. Sejak Java 9: bisa memiliki private method                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  public interface NamaInterface {                              │   │
│  │                                                                  │   │
│  │      // Konstanta (otomatis public static final)               │   │
│  │      int KONSTANTA = 100;                                       │   │
│  │                                                                  │   │
│  │      // Abstract method (otomatis public abstract)             │   │
│  │      void metod1();                                             │   │
│  │      int metod2(int x);                                         │   │
│  │                                                                  │   │
│  │      // Default method (Java 8+)                               │   │
│  │      default void metodDefault() {                             │   │
│  │          // implementasi                                        │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Static method (Java 8+)                                │   │
│  │      static void metodStatic() {                               │   │
│  │          // implementasi                                        │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Interface

```java
// ========== INTERFACE 1 ==========
public interface Drawable {
    
    // Konstanta (otomatis public static final)
    String CANVAS = "Main Canvas";
    
    // Abstract method (otomatis public abstract)
    void draw();
    void resize(int factor);
    
    // Default method (Java 8+)
    default void display() {
        System.out.println("Displaying on " + CANVAS);
        draw();
    }
}

// ========== INTERFACE 2 ==========
public interface Colorable {
    
    void setColor(String color);
    String getColor();
}

// ========== INTERFACE 3 ==========
public interface Movable {
    
    void moveUp(int pixels);
    void moveDown(int pixels);
    void moveLeft(int pixels);
    void moveRight(int pixels);
    
    // Default method
    default void moveTo(int x, int y) {
        System.out.println("Moving to position (" + x + ", " + y + ")");
    }
}

// ========== CLASS IMPLEMENTING MULTIPLE INTERFACES ==========
public class Circle implements Drawable, Colorable, Movable {
    
    private int x, y, radius;
    private String color;
    
    public Circle(int x, int y, int radius, String color) {
        this.x = x;
        this.y = y;
        this.radius = radius;
        this.color = color;
    }
    
    // Implement Drawable
    @Override
    public void draw() {
        System.out.println("Drawing circle at (" + x + ", " + y + 
                          ") with radius " + radius);
    }
    
    @Override
    public void resize(int factor) {
        radius *= factor;
        System.out.println("Resized to radius: " + radius);
    }
    
    // Implement Colorable
    @Override
    public void setColor(String color) {
        this.color = color;
    }
    
    @Override
    public String getColor() {
        return color;
    }
    
    // Implement Movable
    @Override
    public void moveUp(int pixels) {
        y -= pixels;
    }
    
    @Override
    public void moveDown(int pixels) {
        y += pixels;
    }
    
    @Override
    public void moveLeft(int pixels) {
        x -= pixels;
    }
    
    @Override
    public void moveRight(int pixels) {
        x += pixels;
    }
}

// ========== MAIN ==========
public class Main {
    public static void main(String[] args) {
        
        Circle circle = new Circle(100, 100, 50, "Red");
        
        // Menggunakan interface Drawable
        circle.display();   // Default method
        circle.resize(2);
        
        // Menggunakan interface Colorable
        System.out.println("Color: " + circle.getColor());
        circle.setColor("Blue");
        
        // Menggunakan interface Movable
        circle.moveRight(50);
        circle.moveTo(200, 200);  // Default method
    }
}
```

### 3.3 Interface sebagai Tipe Data

```java
// Interface sebagai tipe parameter
public class Painter {
    
    // Menerima semua objek yang implements Drawable
    public void paint(Drawable item) {
        item.draw();
    }
    
    public void paintAll(Drawable[] items) {
        for (Drawable d : items) {
            d.draw();
        }
    }
}

// Interface sebagai tipe array
public class Main {
    public static void main(String[] args) {
        
        // Array dengan tipe interface
        Drawable[] shapes = {
            new Circle(10, 10, 5, "Red"),
            new Rectangle(20, 20, 10, 5, "Blue"),
            new Triangle(30, 30, 15, "Green")
        };
        
        Painter painter = new Painter();
        painter.paintAll(shapes);
    }
}
```

---

## 4. Multiple Interface Implementation

### 4.1 Konsep Multiple Implementation

```
MULTIPLE INTERFACE IMPLEMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Java TIDAK mendukung multiple inheritance untuk CLASS,               │
│  TAPI mendukung multiple implementation untuk INTERFACE.               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    ┌──────────┐  ┌──────────┐  ┌──────────┐                    │   │
│  │    │ Drawable │  │ Colorable│  │ Movable  │   ← Interfaces    │   │
│  │    └────┬─────┘  └────┬─────┘  └────┬─────┘                    │   │
│  │         │             │             │                           │   │
│  │         │  implements │  implements │                           │   │
│  │         │             │             │                           │   │
│  │         └─────────────┼─────────────┘                           │   │
│  │                       │                                          │   │
│  │                       ▼                                          │   │
│  │               ┌──────────────┐                                   │   │
│  │               │    Circle    │   ← Class                        │   │
│  │               └──────────────┘                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Circle implements Drawable, Colorable, Movable {        │   │
│  │      // implement SEMUA method dari ketiga interface           │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Extends dan Implements

```java
// Abstract class
public abstract class Shape {
    protected String name;
    
    public Shape(String name) {
        this.name = name;
    }
    
    public abstract double area();
}

// Interfaces
public interface Drawable {
    void draw();
}

public interface Printable {
    void print();
}

// Class yang extends DAN implements
public class Rectangle extends Shape implements Drawable, Printable {
    
    private double width, height;
    
    public Rectangle(double width, double height) {
        super("Rectangle");
        this.width = width;
        this.height = height;
    }
    
    // Implement abstract method dari Shape
    @Override
    public double area() {
        return width * height;
    }
    
    // Implement dari Drawable
    @Override
    public void draw() {
        System.out.println("Drawing rectangle " + width + " x " + height);
    }
    
    // Implement dari Printable
    @Override
    public void print() {
        System.out.println("Printing: " + name + ", Area: " + area());
    }
}
```

---

## 5. Interface extends Interface

### 5.1 Interface Inheritance

```java
// Base interface
public interface Animal {
    void eat();
    void sleep();
}

// Extending interface
public interface Pet extends Animal {
    void play();
    String getName();
}

// Further extending
public interface DomesticCat extends Pet {
    void meow();
    void scratch();
}

// Class implementing extended interface
public class Cat implements DomesticCat {
    
    private String name;
    
    public Cat(String name) {
        this.name = name;
    }
    
    // From Animal
    @Override
    public void eat() {
        System.out.println(name + " is eating");
    }
    
    @Override
    public void sleep() {
        System.out.println(name + " is sleeping");
    }
    
    // From Pet
    @Override
    public void play() {
        System.out.println(name + " is playing");
    }
    
    @Override
    public String getName() {
        return name;
    }
    
    // From DomesticCat
    @Override
    public void meow() {
        System.out.println(name + " says: Meow!");
    }
    
    @Override
    public void scratch() {
        System.out.println(name + " is scratching");
    }
}
```

---

## 6. Abstract Class vs Interface

### 6.1 Perbandingan Detail

```
ABSTRACT CLASS VS INTERFACE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────┬─────────────────────────────────────────┐ │
│  │     ABSTRACT CLASS      │           INTERFACE                     │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Keyword: abstract class │ Keyword: interface                      │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Bisa punya constructor  │ TIDAK bisa punya constructor            │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Bisa punya instance     │ Hanya public static final (konstanta)  │ │
│  │ variables               │                                         │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Bisa punya concrete     │ Semua method abstract                   │ │
│  │ methods                 │ (kecuali default/static di Java 8+)    │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Child pakai "extends"   │ Class pakai "implements"                │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ SINGLE inheritance      │ MULTIPLE implementation                 │ │
│  │ (hanya satu parent)     │ (bisa banyak interface)                │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Access modifier:        │ Method: public (default)               │ │
│  │ public, protected, etc  │ Variable: public static final         │ │
│  ├─────────────────────────┼─────────────────────────────────────────┤ │
│  │ Untuk: IS-A relation    │ Untuk: CAN-DO capabilities             │ │
│  │ dengan partial impl     │ (kontrak behavior)                      │ │
│  └─────────────────────────┴─────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Kapan Menggunakan Apa?

```
KAPAN MENGGUNAKAN?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GUNAKAN ABSTRACT CLASS JIKA:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Ada hubungan IS-A yang jelas                                │   │
│  │    Contoh: Dog IS-A Animal, Car IS-A Vehicle                   │   │
│  │                                                                  │   │
│  │  ✓ Ingin berbagi KODE (concrete methods) antar related classes│   │
│  │    Contoh: Semua Hewan punya method makan() yang sama          │   │
│  │                                                                  │   │
│  │  ✓ Membutuhkan non-public members                              │   │
│  │    Contoh: protected atau private atribut/method               │   │
│  │                                                                  │   │
│  │  ✓ Membutuhkan constructor                                     │   │
│  │    Contoh: Inisialisasi state yang kompleks                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUNAKAN INTERFACE JIKA:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Mendefinisikan KONTRAK atau capability                     │   │
│  │    Contoh: Drawable, Comparable, Serializable                  │   │
│  │                                                                  │   │
│  │  ✓ Class-class yang tidak related perlu behavior yang sama    │   │
│  │    Contoh: Bird dan Airplane keduanya bisa fly()              │   │
│  │                                                                  │   │
│  │  ✓ Membutuhkan multiple inheritance of type                   │   │
│  │    Contoh: Class bisa implements Drawable, Printable, dll     │   │
│  │                                                                  │   │
│  │  ✓ Ingin decoupling (loose coupling)                          │   │
│  │    Contoh: Dependency Injection, Strategy Pattern              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Default Method dan Static Method (Java 8+)

### 7.1 Default Method

```java
public interface Vehicle {
    
    void start();
    void stop();
    
    // Default method - sudah ada implementasi
    default void honk() {
        System.out.println("Beep beep!");
    }
    
    default void displayInfo() {
        System.out.println("This is a vehicle");
    }
}

public class Car implements Vehicle {
    
    @Override
    public void start() {
        System.out.println("Car starting...");
    }
    
    @Override
    public void stop() {
        System.out.println("Car stopping...");
    }
    
    // Tidak wajib override default method
    // Tapi BISA di-override jika perlu
    @Override
    public void honk() {
        System.out.println("Car horn: HOOONK!");
    }
}

public class Bicycle implements Vehicle {
    
    @Override
    public void start() {
        System.out.println("Start pedaling...");
    }
    
    @Override
    public void stop() {
        System.out.println("Stop pedaling...");
    }
    
    // Menggunakan default honk() dari interface
}
```

### 7.2 Static Method

```java
public interface MathUtils {
    
    // Abstract method
    double calculate(double a, double b);
    
    // Static method - dipanggil melalui interface
    static double add(double a, double b) {
        return a + b;
    }
    
    static double subtract(double a, double b) {
        return a - b;
    }
    
    static double multiply(double a, double b) {
        return a * b;
    }
    
    static double divide(double a, double b) {
        if (b == 0) {
            throw new ArithmeticException("Cannot divide by zero");
        }
        return a / b;
    }
}

// Penggunaan static method
public class Main {
    public static void main(String[] args) {
        // Dipanggil melalui nama interface
        System.out.println(MathUtils.add(10, 5));      // 15.0
        System.out.println(MathUtils.multiply(4, 3));  // 12.0
    }
}
```

---

## 8. Contoh Program Lengkap

### 8.1 Sistem Pembayaran

```java
// ========== ABSTRACT CLASS ==========
public abstract class Pembayaran {
    
    protected String idTransaksi;
    protected double jumlah;
    protected String tanggal;
    
    public Pembayaran(String idTransaksi, double jumlah) {
        this.idTransaksi = idTransaksi;
        this.jumlah = jumlah;
        this.tanggal = java.time.LocalDate.now().toString();
    }
    
    // Abstract method
    public abstract boolean prosesPembayaran();
    public abstract void tampilkanBukti();
    
    // Concrete method
    public void tampilkanInfo() {
        System.out.println("ID Transaksi: " + idTransaksi);
        System.out.println("Jumlah      : Rp " + jumlah);
        System.out.println("Tanggal     : " + tanggal);
    }
    
    // Getter
    public double getJumlah() {
        return jumlah;
    }
}

// ========== INTERFACES ==========
public interface Refundable {
    boolean refund();
    double getRefundAmount();
}

public interface Cancellable {
    boolean cancel();
}

// ========== CONCRETE CLASS 1 ==========
public class CreditCardPayment extends Pembayaran 
    implements Refundable, Cancellable {
    
    private String nomorKartu;
    private String namaBank;
    
    public CreditCardPayment(String id, double jumlah, 
                             String nomorKartu, String namaBank) {
        super(id, jumlah);
        this.nomorKartu = maskCardNumber(nomorKartu);
        this.namaBank = namaBank;
    }
    
    private String maskCardNumber(String nomor) {
        return "****-****-****-" + nomor.substring(nomor.length() - 4);
    }
    
    @Override
    public boolean prosesPembayaran() {
        System.out.println("Memproses pembayaran Credit Card...");
        System.out.println("Bank: " + namaBank);
        // Simulasi proses
        return true;
    }
    
    @Override
    public void tampilkanBukti() {
        tampilkanInfo();
        System.out.println("Metode     : Credit Card " + namaBank);
        System.out.println("Kartu      : " + nomorKartu);
    }
    
    @Override
    public boolean refund() {
        System.out.println("Memproses refund Credit Card...");
        return true;
    }
    
    @Override
    public double getRefundAmount() {
        return jumlah * 0.95;  // 5% biaya admin
    }
    
    @Override
    public boolean cancel() {
        System.out.println("Membatalkan transaksi Credit Card...");
        return true;
    }
}

// ========== CONCRETE CLASS 2 ==========
public class EWalletPayment extends Pembayaran implements Refundable {
    
    private String provider;
    private String nomorHP;
    
    public EWalletPayment(String id, double jumlah, 
                          String provider, String nomorHP) {
        super(id, jumlah);
        this.provider = provider;
        this.nomorHP = nomorHP;
    }
    
    @Override
    public boolean prosesPembayaran() {
        System.out.println("Memproses pembayaran " + provider + "...");
        System.out.println("Mengirim notifikasi ke " + nomorHP);
        return true;
    }
    
    @Override
    public void tampilkanBukti() {
        tampilkanInfo();
        System.out.println("Metode     : E-Wallet " + provider);
        System.out.println("No. HP     : " + nomorHP);
    }
    
    @Override
    public boolean refund() {
        System.out.println("Memproses refund ke " + provider + "...");
        return true;
    }
    
    @Override
    public double getRefundAmount() {
        return jumlah;  // Full refund untuk e-wallet
    }
}

// ========== CONCRETE CLASS 3 ==========
public class BankTransferPayment extends Pembayaran {
    
    private String namaBank;
    private String noRekening;
    
    public BankTransferPayment(String id, double jumlah, 
                               String namaBank, String noRekening) {
        super(id, jumlah);
        this.namaBank = namaBank;
        this.noRekening = noRekening;
    }
    
    @Override
    public boolean prosesPembayaran() {
        System.out.println("Memproses transfer ke " + namaBank + "...");
        System.out.println("Rekening tujuan: " + noRekening);
        return true;
    }
    
    @Override
    public void tampilkanBukti() {
        tampilkanInfo();
        System.out.println("Metode     : Bank Transfer");
        System.out.println("Bank       : " + namaBank);
        System.out.println("Rekening   : " + noRekening);
    }
    
    // Tidak implement Refundable - transfer tidak bisa refund otomatis
}

// ========== MAIN ==========
public class Main {
    public static void main(String[] args) {
        
        // Array polymorphic
        Pembayaran[] pembayaran = {
            new CreditCardPayment("TRX001", 500000, "1234567890123456", "BCA"),
            new EWalletPayment("TRX002", 150000, "GoPay", "08123456789"),
            new BankTransferPayment("TRX003", 1000000, "Mandiri", "1234567890")
        };
        
        // Proses semua pembayaran
        for (Pembayaran p : pembayaran) {
            System.out.println("\n=== TRANSAKSI ===");
            p.prosesPembayaran();
            p.tampilkanBukti();
            
            // Cek apakah bisa refund
            if (p instanceof Refundable) {
                Refundable r = (Refundable) p;
                System.out.println("Refund tersedia: Rp " + r.getRefundAmount());
            }
        }
    }
}
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ABSTRACTION                                                        │
│     • Menyembunyikan detail, menampilkan fungsi esensial              │
│     • Dicapai melalui abstract class dan interface                    │
│                                                                         │
│  2. ABSTRACT CLASS                                                     │
│     • Template untuk class turunan                                    │
│     • Bisa punya concrete dan abstract method                         │
│     • Single inheritance                                              │
│                                                                         │
│  3. INTERFACE                                                          │
│     • Kontrak yang harus dipenuhi                                     │
│     • Semua method abstract (kecuali default/static)                  │
│     • Multiple implementation diizinkan                               │
│                                                                         │
│  4. ABSTRACT VS INTERFACE                                              │
│     • Abstract: IS-A dengan partial implementation                    │
│     • Interface: CAN-DO capability/contract                           │
│                                                                         │
│  5. DEFAULT & STATIC METHOD                                            │
│     • Java 8+: interface bisa punya implementasi                     │
│     • Default: bisa di-override                                       │
│     • Static: dipanggil via nama interface                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

Buat sistem dengan abstraction:

1. Abstract Class: Karyawan
   - Atribut: id, nama, gajiPokok
   - Abstract method: hitungGaji()
   - Concrete method: tampilkanInfo()

2. Interface: Bonusable
   - Method: double hitungBonus()

3. Interface: Lemburable  
   - Method: double hitungLembur(int jam)

4. Concrete Classes:
   - Manager extends Karyawan implements Bonusable
   - Programmer extends Karyawan implements Bonusable, Lemburable
   - Staff extends Karyawan implements Lemburable

5. Buat Main untuk demo polymorphism
```

---

## 11. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). - Item 20-22
2. Oracle. (2023). *The Java Tutorials - Abstract Methods and Classes*.
3. Oracle. (2023). *The Java Tutorials - Interfaces*.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Exception Handling**
- Try-catch-finally
- Throw dan throws
- Custom exception
- Best practices
