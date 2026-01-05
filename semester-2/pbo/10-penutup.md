# Penutup: Rangkuman & Langkah Selanjutnya
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** oop summary, best practices, design patterns, solid principles, clean code

---

## 1. Selamat!

```
SELAMAT ANDA TELAH MENYELESAIKAN MATA KULIAH PBO!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         ★ ★ ★ ★ ★                                      │
│                                                                         │
│                    CONGRATULATIONS!                                     │
│                                                                         │
│            Anda telah menguasai konsep-konsep dasar                    │
│            Pemrograman Berorientasi Objek (OOP)                        │
│                                                                         │
│                         ★ ★ ★ ★ ★                                      │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  PERJALANAN YANG TELAH ANDA LALUI:                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  01. Pengantar OOP          - Paradigma & Konsep Dasar         │   │
│  │  02. Class & Object         - Blueprint & Instance             │   │
│  │  03. Atribut & Method       - State & Behavior                 │   │
│  │  04. Encapsulation          - Data Hiding & Access Control     │   │
│  │  05. Inheritance            - Code Reuse & Hierarchy           │   │
│  │  06. Polymorphism           - Many Forms & Flexibility         │   │
│  │  07. Abstraction            - Essential Features               │   │
│  │  08. Exception Handling     - Error Management                 │   │
│  │  09. Collection Framework   - Data Structures                  │   │
│  │  10. Penutup                - Summary & Next Steps             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Rangkuman Empat Pilar OOP

### 2.1 Recap Visual

```
EMPAT PILAR OOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                        ┌─────────────────┐                             │
│                        │      OOP        │                             │
│                        └────────┬────────┘                             │
│                                 │                                       │
│       ┌─────────────────┬──────┴──────┬─────────────────┐              │
│       │                 │             │                 │              │
│       ▼                 ▼             ▼                 ▼              │
│  ┌─────────┐       ┌─────────┐   ┌─────────┐       ┌─────────┐        │
│  │ENCAPSU- │       │INHERI-  │   │POLYMOR- │       │ABSTRAC- │        │
│  │LATION   │       │TANCE    │   │PHISM    │       │TION     │        │
│  └────┬────┘       └────┬────┘   └────┬────┘       └────┬────┘        │
│       │                 │             │                 │              │
│       ▼                 ▼             ▼                 ▼              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │Menyembunyi- │  │Mewarisi     │  │Satu inter-  │  │Menyembuny-  │   │
│  │kan detail   │  │properti &   │  │face, banyak │  │ikan detail  │   │
│  │internal,    │  │behavior     │  │implementasi │  │implementasi │   │
│  │akses lewat  │  │dari parent  │  │             │  │& menampil-  │   │
│  │getter/      │  │class        │  │Overloading  │  │kan fitur    │   │
│  │setter       │  │             │  │& Overriding │  │esensial     │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                                         │
│  KEYWORD:          KEYWORD:        KEYWORD:        KEYWORD:            │
│  private           extends         @Override       abstract            │
│  public            super           instanceof      interface           │
│  protected         this            upcasting       implements          │
│                                    downcasting                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Ringkasan Per Pilar

```
TABEL RINGKASAN

┌──────────────┬────────────────────────────────────────────────────────┐
│    PILAR     │  KONSEP UTAMA                                         │
├──────────────┼────────────────────────────────────────────────────────┤
│              │  • private, protected, public, default                 │
│ ENCAPSULATION│  • Getter dan Setter methods                          │
│              │  • Validasi dalam setter                               │
│              │  • Immutable class                                     │
├──────────────┼────────────────────────────────────────────────────────┤
│              │  • extends keyword                                     │
│ INHERITANCE  │  • super() untuk constructor parent                   │
│              │  • Method overriding                                   │
│              │  • Single inheritance, class Object                    │
├──────────────┼────────────────────────────────────────────────────────┤
│              │  • Compile-time (overloading)                         │
│ POLYMORPHISM │  • Runtime (overriding + dynamic binding)             │
│              │  • Upcasting & Downcasting                             │
│              │  • instanceof operator                                 │
├──────────────┼────────────────────────────────────────────────────────┤
│              │  • Abstract class & abstract method                   │
│ ABSTRACTION  │  • Interface & implements                             │
│              │  • Default & static method (Java 8+)                  │
│              │  • Contract & capability                               │
└──────────────┴────────────────────────────────────────────────────────┘
```

---

## 3. Best Practices OOP

### 3.1 Clean Code Guidelines

```
BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NAMING CONVENTIONS                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Class: PascalCase      → Mahasiswa, BankAccount             │   │
│  │  • Method: camelCase      → hitungGaji(), getNama()            │   │
│  │  • Variable: camelCase    → totalHarga, namaPengguna           │   │
│  │  • Constant: UPPER_SNAKE  → MAX_SIZE, DEFAULT_VALUE            │   │
│  │  • Package: lowercase     → com.universitas.pbo                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLASS DESIGN                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Single Responsibility - satu class, satu tanggung jawab    │   │
│  │  ✓ Encapsulate fields - selalu private + getter/setter        │   │
│  │  ✓ Favor composition over inheritance                         │   │
│  │  ✓ Program to interface, not implementation                   │   │
│  │  ✓ Keep classes small and focused                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METHOD DESIGN                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Method pendek dan fokus (max ~20 baris)                    │   │
│  │  ✓ Satu method, satu tugas                                    │   │
│  │  ✓ Parameter tidak terlalu banyak (max 3-4)                   │   │
│  │  ✓ Return early untuk menghindari nested if                   │   │
│  │  ✓ Validate input parameters                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXCEPTION HANDLING                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Catch specific exceptions, not generic Exception           │   │
│  │  ✓ Don't swallow exceptions (empty catch block)               │   │
│  │  ✓ Use try-with-resources for AutoCloseable                   │   │
│  │  ✓ Throw early, catch late                                    │   │
│  │  ✓ Create meaningful custom exceptions                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Code Example: Good vs Bad

```java
// ===== BAD PRACTICE =====

public class u {  // Nama class tidak jelas
    public String n;  // Public field, nama tidak jelas
    public int a;
    
    public void p() {  // Nama method tidak jelas
        System.out.println(n + " " + a);
    }
}


// ===== GOOD PRACTICE =====

/**
 * Represents a user in the system.
 */
public class User {
    
    private String name;
    private int age;
    
    public User(String name, int age) {
        setName(name);
        setAge(age);
    }
    
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        if (name == null || name.trim().isEmpty()) {
            throw new IllegalArgumentException("Name cannot be empty");
        }
        this.name = name.trim();
    }
    
    public int getAge() {
        return age;
    }
    
    public void setAge(int age) {
        if (age < 0 || age > 150) {
            throw new IllegalArgumentException("Age must be between 0-150");
        }
        this.age = age;
    }
    
    public void printInfo() {
        System.out.println("Name: " + name + ", Age: " + age);
    }
    
    @Override
    public String toString() {
        return "User{name='" + name + "', age=" + age + "}";
    }
}
```

---

## 4. Pengenalan SOLID Principles

### 4.1 Overview SOLID

```
SOLID PRINCIPLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOLID adalah 5 prinsip desain OOP yang membantu membuat kode         │
│  yang lebih maintainable, flexible, dan extensible.                    │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  S - Single Responsibility Principle (SRP)                       │ │
│  │      "Satu class, satu alasan untuk berubah"                     │ │
│  │                                                                   │ │
│  │  O - Open/Closed Principle (OCP)                                 │ │
│  │      "Terbuka untuk extension, tertutup untuk modification"      │ │
│  │                                                                   │ │
│  │  L - Liskov Substitution Principle (LSP)                         │ │
│  │      "Child class harus bisa menggantikan parent class"          │ │
│  │                                                                   │ │
│  │  I - Interface Segregation Principle (ISP)                       │ │
│  │      "Interface yang spesifik lebih baik dari satu umum"         │ │
│  │                                                                   │ │
│  │  D - Dependency Inversion Principle (DIP)                        │ │
│  │      "Depend on abstractions, not concretions"                   │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Singkat SOLID

```java
// ===== S - Single Responsibility =====
// BAD: Satu class banyak tanggung jawab
class Employee {
    void calculateSalary() { }
    void saveToDatabase() { }    // Tidak related!
    void generateReport() { }     // Tidak related!
}

// GOOD: Pisahkan tanggung jawab
class Employee { 
    void calculateSalary() { } 
}
class EmployeeRepository { 
    void save(Employee e) { } 
}
class EmployeeReportGenerator { 
    void generate(Employee e) { } 
}


// ===== O - Open/Closed =====
// BAD: Harus modify class untuk menambah shape baru
class AreaCalculator {
    double calculate(Object shape) {
        if (shape instanceof Rectangle) { /*...*/ }
        else if (shape instanceof Circle) { /*...*/ }
        // Harus tambah else if untuk shape baru!
    }
}

// GOOD: Extend dengan new class, tidak modify existing
interface Shape {
    double calculateArea();
}
class Rectangle implements Shape { ... }
class Circle implements Shape { ... }
class Triangle implements Shape { ... }  // Extend tanpa modify!


// ===== D - Dependency Inversion =====
// BAD: High-level depend on low-level
class UserService {
    private MySQLDatabase db = new MySQLDatabase();  // Hard dependency!
}

// GOOD: Depend on abstraction
interface Database { void save(Object o); }
class UserService {
    private Database db;  // Depend on interface
    public UserService(Database db) { this.db = db; }
}
```

---

## 5. Pengenalan Design Patterns

### 5.1 Overview

```
DESIGN PATTERNS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Design Patterns adalah SOLUSI UMUM yang sudah teruji untuk           │
│  masalah-masalah yang sering muncul dalam software design.            │
│                                                                         │
│  KATEGORI:                                                              │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  CREATIONAL         STRUCTURAL         BEHAVIORAL                │ │
│  │  (Object creation)  (Composition)      (Communication)           │ │
│  │                                                                   │ │
│  │  • Singleton        • Adapter          • Observer                │ │
│  │  • Factory          • Decorator        • Strategy                │ │
│  │  • Builder          • Facade           • Command                 │ │
│  │  • Prototype        • Composite        • Iterator                │ │
│  │                     • Proxy            • State                   │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Pattern Sederhana

```java
// ===== SINGLETON PATTERN =====
// Memastikan hanya ada SATU instance dari class

public class DatabaseConnection {
    
    private static DatabaseConnection instance;
    private String connectionString;
    
    // Private constructor
    private DatabaseConnection() {
        connectionString = "jdbc:mysql://localhost:3306/db";
    }
    
    // Public method untuk mendapatkan instance
    public static synchronized DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }
    
    public void connect() {
        System.out.println("Connected to: " + connectionString);
    }
}

// Penggunaan
DatabaseConnection db1 = DatabaseConnection.getInstance();
DatabaseConnection db2 = DatabaseConnection.getInstance();
System.out.println(db1 == db2);  // true - sama!


// ===== FACTORY PATTERN =====
// Membuat objek tanpa expose logic creation

public interface Notification {
    void send(String message);
}

public class EmailNotification implements Notification {
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}

public class SMSNotification implements Notification {
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}

public class NotificationFactory {
    public static Notification create(String type) {
        switch (type.toLowerCase()) {
            case "email": return new EmailNotification();
            case "sms": return new SMSNotification();
            default: throw new IllegalArgumentException("Unknown type");
        }
    }
}

// Penggunaan
Notification notif = NotificationFactory.create("email");
notif.send("Hello!");
```

---

## 6. Peta Perjalanan Selanjutnya

### 6.1 Roadmap Belajar

```
ROADMAP SETELAH PBO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LEVEL 1: FOUNDATION (Selesai ✓)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ OOP Basics: Class, Object, 4 Pillars                       │   │
│  │  ✓ Exception Handling                                          │   │
│  │  ✓ Collection Framework                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL 2: INTERMEDIATE                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  □ Generics & Advanced Collections                             │   │
│  │  □ Stream API & Lambda Expressions                              │   │
│  │  □ File I/O & Serialization                                    │   │
│  │  □ Multithreading & Concurrency                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL 3: ADVANCED OOP                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  □ SOLID Principles (Deep Dive)                                │   │
│  │  □ Design Patterns (GoF)                                       │   │
│  │  □ Clean Code & Refactoring                                    │   │
│  │  □ Unit Testing (JUnit, Mockito)                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL 4: APPLICATION                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  □ Java GUI (JavaFX/Swing)                                     │   │
│  │  □ Database (JDBC, JPA, Hibernate)                             │   │
│  │  □ Web Development (Spring Boot)                               │   │
│  │  □ Build Tools (Maven, Gradle)                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Mata Kuliah Terkait

```
MATA KULIAH LANJUTAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SEMESTER 3                                                     │   │
│  │  • Algoritma & Struktur Data 2                                 │   │
│  │  • Basis Data                                                   │   │
│  │  • Pemrograman Web Lanjut                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SEMESTER 4-5                                                   │   │
│  │  • Rekayasa Perangkat Lunak                                    │   │
│  │  • Analisis & Perancangan Sistem                               │   │
│  │  • Pemrograman Mobile                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SEMESTER 6-8                                                   │   │
│  │  • Proyek Perangkat Lunak                                      │   │
│  │  • Kerja Praktik                                                │   │
│  │  • Tugas Akhir / Skripsi                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Self-Assessment Checklist

### 7.1 Checklist Penguasaan

```
SELF-ASSESSMENT

Evaluasi pemahaman Anda dengan checklist berikut:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DASAR OOP                                                             │
│  [ ] Bisa menjelaskan perbedaan paradigma OOP vs prosedural           │
│  [ ] Bisa membuat class dengan atribut dan method                     │
│  [ ] Bisa membuat dan menggunakan constructor                         │
│  [ ] Memahami keyword this dan static                                 │
│                                                                         │
│  ENCAPSULATION                                                         │
│  [ ] Bisa menggunakan access modifier dengan benar                    │
│  [ ] Bisa membuat getter/setter dengan validasi                       │
│  [ ] Memahami konsep data hiding                                      │
│                                                                         │
│  INHERITANCE                                                           │
│  [ ] Bisa membuat hierarki class dengan extends                       │
│  [ ] Bisa menggunakan super untuk akses parent                        │
│  [ ] Memahami constructor chaining                                    │
│                                                                         │
│  POLYMORPHISM                                                          │
│  [ ] Bisa melakukan method overloading                                │
│  [ ] Bisa melakukan method overriding                                 │
│  [ ] Memahami upcasting dan downcasting                               │
│  [ ] Bisa menggunakan instanceof                                      │
│                                                                         │
│  ABSTRACTION                                                           │
│  [ ] Bisa membuat abstract class                                      │
│  [ ] Bisa membuat dan implement interface                             │
│  [ ] Memahami kapan pakai abstract vs interface                       │
│                                                                         │
│  EXCEPTION HANDLING                                                    │
│  [ ] Bisa menggunakan try-catch-finally                               │
│  [ ] Memahami checked vs unchecked exception                          │
│  [ ] Bisa membuat custom exception                                    │
│                                                                         │
│  COLLECTION                                                            │
│  [ ] Bisa menggunakan ArrayList dan LinkedList                        │
│  [ ] Bisa menggunakan HashSet dan TreeSet                             │
│  [ ] Bisa menggunakan HashMap dan TreeMap                             │
│  [ ] Memahami cara iterasi collection                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Tips Sukses

```
TIPS UNTUK SUKSES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PRACTICE, PRACTICE, PRACTICE                                       │
│     • Koding setiap hari minimal 1 jam                                │
│     • Buat proyek kecil untuk menerapkan konsep                       │
│     • Jangan hanya membaca, tapi KERJAKAN                             │
│                                                                         │
│  2. UNDERSTAND, DON'T MEMORIZE                                         │
│     • Pahami MENGAPA, bukan hanya BAGAIMANA                           │
│     • Jika bingung, cari tau alasannya                                │
│     • Hubungkan konsep satu dengan lainnya                            │
│                                                                         │
│  3. READ GOOD CODE                                                     │
│     • Pelajari kode dari proyek open source                           │
│     • Perhatikan bagaimana expert menulis kode                        │
│     • Adopt best practices                                             │
│                                                                         │
│  4. BUILD PROJECTS                                                      │
│     • Mulai dari yang sederhana, tingkatkan kompleksitas              │
│     • Terapkan semua konsep yang dipelajari                           │
│     • Dokumentasikan proses belajar                                   │
│                                                                         │
│  5. JOIN COMMUNITY                                                      │
│     • Bergabung dengan komunitas developer                            │
│     • Diskusi dan berbagi pengetahuan                                 │
│     • Ikut hackathon atau coding competition                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Proyek Akhir (Rekomendasi)

```
PROYEK AKHIR

Untuk mengkonsolidasi pemahaman, buatlah salah satu proyek berikut:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROYEK 1: SISTEM PERPUSTAKAAN                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Class: Buku, Anggota, Peminjaman                            │   │
│  │  • Fitur: Pinjam, Kembalikan, Denda, Cari Buku                │   │
│  │  • Gunakan: Inheritance, Collection, Exception                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROYEK 2: SISTEM INVENTORY TOKO                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Class: Produk, Kategori, Transaksi, Customer                │   │
│  │  • Fitur: CRUD Produk, Transaksi, Report                       │   │
│  │  • Gunakan: Polymorphism, Interface, Map                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROYEK 3: SISTEM PERBANKAN SEDERHANA                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Class: Akun (Tabungan, Giro), Nasabah, Transaksi           │   │
│  │  • Fitur: Setor, Tarik, Transfer, History                      │   │
│  │  • Gunakan: Abstract Class, Custom Exception                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Referensi Lanjutan

### 10.1 Buku Rekomendasi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). Addison-Wesley.
2. Martin, R. C. (2008). *Clean Code*. Prentice Hall.
3. Gamma, E. et al. (1994). *Design Patterns* (GoF). Addison-Wesley.
4. Sierra, K. & Bates, B. (2005). *Head First Java*. O'Reilly.
5. Horstmann, C. (2019). *Core Java* (11th ed.). Prentice Hall.

### 10.2 Sumber Online

- **Oracle Java Documentation**: docs.oracle.com/javase
- **Baeldung**: baeldung.com (Tutorial Java)
- **GeeksforGeeks**: geeksforgeeks.org/java
- **Java Code Geeks**: javacodegeeks.com
- **Stack Overflow**: stackoverflow.com/questions/tagged/java

---

## 11. Penutup

```
KATA PENUTUP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│           "Object-oriented programming is an exceptionally             │
│            bad idea which could only have originated in                │
│            California." - Edsger Dijkstra                              │
│                                                                         │
│           "Despite what the previous quote says, OOP has              │
│            become the dominant paradigm and understanding              │
│            it is essential for any software developer."                │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Terima kasih telah mengikuti mata kuliah ini dengan baik.            │
│                                                                         │
│  Ingat, programming adalah SKILL yang perlu terus DIASAH.             │
│  Jangan berhenti belajar, jangan takut membuat kesalahan,             │
│  dan teruslah membangun proyek-proyek menarik!                        │
│                                                                         │
│  Sampai jumpa di mata kuliah selanjutnya!                             │
│                                                                         │
│                                                                         │
│                       ◆ ◆ ◆                                            │
│                                                                         │
│                    SELAMAT BELAJAR                                     │
│                   DAN SUKSES SELALU!                                   │
│                                                                         │
│                       ◆ ◆ ◆                                            │
│                                                                         │
│                                                                         │
│  Adam Mukharil Bachtiar, S.Kom., M.T.                                  │
│  Dosen Pemrograman Berorientasi Objek                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

**Selesai - End of Course**
