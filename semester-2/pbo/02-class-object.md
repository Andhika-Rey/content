# Class dan Object
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** class, object, instantiation, instance variable, reference, memory allocation

---

## 1. Pendahuluan

```
CLASS DAN OBJECT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Class dan Object adalah FONDASI dari pemrograman berorientasi objek. │
│  Memahami keduanya dengan baik adalah kunci untuk menguasai OOP.      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MENDEFINISIKAN   │  │  MEMBUAT          │  │  MEMAHAMI         │  │
│  │  CLASS DENGAN     │  │  OBJECT DARI      │  │  ALOKASI          │  │
│  │  BENAR            │  │  CLASS            │  │  MEMORI           │  │
│  │                   │  │                   │  │                   │  │
│  │  Syntax, naming   │  │  Instantiation,   │  │  Stack vs Heap,   │  │
│  │  convention,      │  │  reference,       │  │  garbage          │  │
│  │  struktur class   │  │  multiple object  │  │  collection       │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOOLS YANG DIGUNAKAN:                                                 │
│  • JDK (Java Development Kit) 11+                                     │
│  • IDE: IntelliJ IDEA / Eclipse / VS Code                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Definisi Class

### 2.1 Apa itu Class?

```
DEFINISI CLASS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CLASS adalah:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • BLUEPRINT atau cetakan untuk membuat objek                  │   │
│  │  • TEMPLATE yang mendefinisikan struktur dan perilaku          │   │
│  │  • Tipe data BARU yang dibuat oleh programmer                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLASS TERDIRI DARI:                                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                     ┌───────────────────┐                       │   │
│  │                     │      CLASS        │                       │   │
│  │                     │    NamaClass      │                       │   │
│  │                     ├───────────────────┤                       │   │
│  │    ATRIBUT ───────► │ - atribut1        │ ◄─── Variabel/Data   │   │
│  │    (State)          │ - atribut2        │                       │   │
│  │                     │ - atribut3        │                       │   │
│  │                     ├───────────────────┤                       │   │
│  │    METHOD ────────► │ + method1()       │ ◄─── Fungsi/Perilaku │   │
│  │    (Behavior)       │ + method2()       │                       │   │
│  │                     │ + method3()       │                       │   │
│  │                     └───────────────────┘                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Class "Rumah" adalah DENAH ARSITEKTUR                         │   │
│  │  - Menentukan berapa kamar, ukuran, pintu, jendela             │   │
│  │  - Satu denah dapat dipakai untuk membangun banyak rumah      │   │
│  │  - Setiap rumah yang dibangun adalah OBJECT                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Struktur Dasar Class di Java

```java
// Struktur dasar sebuah class
public class NamaClass {
    
    // 1. ATRIBUT (Instance Variables)
    // Menyimpan data/state dari objek
    tipeData namaAtribut1;
    tipeData namaAtribut2;
    
    // 2. CONSTRUCTOR
    // Method khusus untuk inisialisasi objek
    public NamaClass() {
        // Inisialisasi default
    }
    
    // 3. METHOD (Instance Methods)
    // Mendefinisikan perilaku objek
    public tipeReturn namaMethod1() {
        // Implementasi method
    }
    
    public void namaMethod2() {
        // Method tanpa return value
    }
}
```

### 2.3 Contoh Class Lengkap

```java
// File: Mahasiswa.java
public class Mahasiswa {
    
    // ========== ATRIBUT ==========
    String nim;
    String nama;
    String jurusan;
    double ipk;
    
    // ========== CONSTRUCTOR ==========
    // Constructor default
    public Mahasiswa() {
        this.nim = "";
        this.nama = "";
        this.jurusan = "";
        this.ipk = 0.0;
    }
    
    // Constructor dengan parameter
    public Mahasiswa(String nim, String nama, String jurusan) {
        this.nim = nim;
        this.nama = nama;
        this.jurusan = jurusan;
        this.ipk = 0.0;
    }
    
    // ========== METHOD ==========
    public void tampilkanInfo() {
        System.out.println("NIM     : " + nim);
        System.out.println("Nama    : " + nama);
        System.out.println("Jurusan : " + jurusan);
        System.out.println("IPK     : " + ipk);
    }
    
    public void updateIPK(double ipkBaru) {
        if (ipkBaru >= 0.0 && ipkBaru <= 4.0) {
            this.ipk = ipkBaru;
            System.out.println("IPK berhasil diupdate!");
        } else {
            System.out.println("IPK tidak valid!");
        }
    }
    
    public boolean isLulus() {
        return this.ipk >= 2.0;
    }
}
```

---

## 3. Naming Convention

### 3.1 Aturan Penamaan di Java

```
NAMING CONVENTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN PENAMAAN YANG BENAR:                                           │
│                                                                         │
│  1. CLASS NAME                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • PascalCase (UpperCamelCase)                                 │   │
│  │  • Kata benda (noun)                                           │   │
│  │  • Tidak boleh diawali angka                                   │   │
│  │                                                                  │   │
│  │  ✓ Mahasiswa, BankAccount, ShoppingCart                        │   │
│  │  ✗ mahasiswa, bank_account, shopping-cart                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. ATRIBUT (Variable)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • camelCase (lowerCamelCase)                                  │   │
│  │  • Descriptive, bermakna                                       │   │
│  │                                                                  │   │
│  │  ✓ nama, nomorTelepon, emailAddress, dateOfBirth               │   │
│  │  ✗ Nama, nomor_telepon, n, x, temp1                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. METHOD NAME                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • camelCase (lowerCamelCase)                                  │   │
│  │  • Kata kerja (verb) atau verb + noun                          │   │
│  │                                                                  │   │
│  │  ✓ hitungTotal(), getNama(), setAlamat(), isValid()           │   │
│  │  ✗ HitungTotal(), hitung_total(), Total()                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. CONSTANT (Final Variables)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • UPPER_SNAKE_CASE                                            │   │
│  │  • Semua huruf kapital, dipisah underscore                     │   │
│  │                                                                  │   │
│  │  ✓ MAX_SIZE, PI, DEFAULT_COLOR, DATABASE_URL                   │   │
│  │  ✗ maxSize, Max_Size, max_size                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Object (Objek)

### 4.1 Apa itu Object?

```
DEFINISI OBJECT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OBJECT adalah:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • INSTANCE (realisasi) dari sebuah class                      │   │
│  │  • Entitas nyata yang dibuat dari blueprint class              │   │
│  │  • Memiliki STATE (nilai atribut) dan BEHAVIOR (method)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN CLASS DAN OBJECT:                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         CLASS                            OBJECTS                │   │
│  │    ┌─────────────┐               ┌─────────────┐               │   │
│  │    │ Mahasiswa   │               │   mhs1      │               │   │
│  │    ├─────────────┤               ├─────────────┤               │   │
│  │    │ nim         │    ──────►    │ "123456"    │               │   │
│  │    │ nama        │   (new)       │ "Budi"      │               │   │
│  │    │ jurusan     │               │ "Informatika│               │   │
│  │    ├─────────────┤               └─────────────┘               │   │
│  │    │ tampilkan() │               ┌─────────────┐               │   │
│  │    │ updateIPK() │    ──────►    │   mhs2      │               │   │
│  │    └─────────────┘   (new)       ├─────────────┤               │   │
│  │                                  │ "789012"    │               │   │
│  │     1 CLASS dapat               │ "Ani"       │               │   │
│  │     menghasilkan                 │ "SisInfo"   │               │   │
│  │     BANYAK OBJECT                └─────────────┘               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK OBJECT:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. IDENTITY  : Setiap objek unik (alamat memori berbeda)      │   │
│  │  2. STATE     : Nilai dari atribut pada saat tertentu          │   │
│  │  3. BEHAVIOR  : Aksi yang dapat dilakukan (method)             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Membuat Object (Instantiation)

```java
// SYNTAX MEMBUAT OBJECT
// NamaClass namaObjek = new NamaClass();

public class Main {
    public static void main(String[] args) {
        
        // ========== CARA 1: Constructor Default ==========
        Mahasiswa mhs1 = new Mahasiswa();
        mhs1.nim = "123456";
        mhs1.nama = "Budi Santoso";
        mhs1.jurusan = "Informatika";
        
        // ========== CARA 2: Constructor dengan Parameter ==========
        Mahasiswa mhs2 = new Mahasiswa("789012", "Ani Wijaya", "Sistem Informasi");
        
        // ========== MENGAKSES ATRIBUT ==========
        System.out.println("Nama: " + mhs1.nama);
        System.out.println("Jurusan: " + mhs2.jurusan);
        
        // ========== MEMANGGIL METHOD ==========
        mhs1.tampilkanInfo();
        mhs1.updateIPK(3.75);
        
        mhs2.tampilkanInfo();
        
        // ========== MENGGUNAKAN RETURN VALUE ==========
        if (mhs1.isLulus()) {
            System.out.println(mhs1.nama + " lulus!");
        }
    }
}
```

### 4.3 Proses Instantiation

```
PROSES INSTANTIATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Mahasiswa mhs1 = new Mahasiswa();                                     │
│  ─────────┬─────   ─────┬───────                                       │
│           │             │                                               │
│           ▼             ▼                                               │
│   ┌───────────────┐  ┌───────────────────────────────────────────┐     │
│   │ DEKLARASI     │  │ INSTANTIATION                             │     │
│   │ Reference     │  │ 1. Keyword "new" mengalokasi memori      │     │
│   │ Variable      │  │ 2. Constructor dipanggil                  │     │
│   │               │  │ 3. Object tercipta di HEAP memory        │     │
│   │ Tipe: Mhs     │  │ 4. Alamat memori dikembalikan            │     │
│   │ Nama: mhs1    │  │                                           │     │
│   └───────────────┘  └───────────────────────────────────────────┘     │
│                                                                         │
│  LANGKAH DETAIL:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Mahasiswa mhs1                                              │   │
│  │     → Membuat variabel reference di STACK                      │   │
│  │     → Belum menunjuk ke object apapun (null)                   │   │
│  │                                                                  │   │
│  │  2. new Mahasiswa()                                             │   │
│  │     → Mengalokasi ruang di HEAP memory                         │   │
│  │     → Memanggil constructor Mahasiswa()                        │   │
│  │     → Inisialisasi atribut dengan nilai default                │   │
│  │     → Mengembalikan alamat memori object                       │   │
│  │                                                                  │   │
│  │  3. mhs1 = (alamat)                                             │   │
│  │     → Reference mhs1 menyimpan alamat object di HEAP           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Reference Variable

### 5.1 Memahami Reference

```
REFERENCE VARIABLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRIMITIVE vs REFERENCE:                                               │
│                                                                         │
│  PRIMITIVE VARIABLE:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  int angka = 10;                                               │   │
│  │                                                                  │   │
│  │  ┌─────────────┐                                                │   │
│  │  │ angka       │                                                │   │
│  │  │ [   10   ]  │ ← Nilai langsung disimpan                     │   │
│  │  └─────────────┘                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REFERENCE VARIABLE:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Mahasiswa mhs = new Mahasiswa();                              │   │
│  │                                                                  │   │
│  │  STACK                             HEAP                         │   │
│  │  ┌───────────┐                    ┌───────────────────┐        │   │
│  │  │ mhs       │                    │ Object Mahasiswa  │        │   │
│  │  │ [0x1234]──│───────────────────►│ nim: ""           │        │   │
│  │  └───────────┘                    │ nama: ""          │        │   │
│  │      │                            │ jurusan: ""       │        │   │
│  │      │                            │ ipk: 0.0          │        │   │
│  │  Reference                        └───────────────────┘        │   │
│  │  (alamat)                         Objek sebenarnya              │   │
│  │                                   di memori                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Multiple References

```java
public class ReferenceDemo {
    public static void main(String[] args) {
        
        // Membuat satu object
        Mahasiswa mhs1 = new Mahasiswa("123", "Budi", "IF");
        
        // mhs2 menunjuk ke OBJECT YANG SAMA dengan mhs1
        Mahasiswa mhs2 = mhs1;
        
        // Mengubah melalui mhs2
        mhs2.nama = "Budi Wijaya";
        
        // KEDUA reference melihat perubahan!
        System.out.println(mhs1.nama);  // Output: Budi Wijaya
        System.out.println(mhs2.nama);  // Output: Budi Wijaya
        
        // Karena mhs1 dan mhs2 menunjuk ke SATU OBJECT YANG SAMA
    }
}
```

```
VISUALISASI MULTIPLE REFERENCES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEBELUM: Mahasiswa mhs2 = mhs1;                                       │
│                                                                         │
│  STACK                                HEAP                              │
│  ┌───────────┐                       ┌───────────────────┐             │
│  │ mhs1      │───────────────────────│ Object Mahasiswa  │             │
│  │ [0x1234]  │                       │ nama: "Budi"      │             │
│  └───────────┘                       └───────────────────┘             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SESUDAH: mhs2 = mhs1 (COPY REFERENCE, bukan object)                   │
│                                                                         │
│  STACK                                HEAP                              │
│  ┌───────────┐                       ┌───────────────────┐             │
│  │ mhs1      │─────────────────┐     │ Object Mahasiswa  │             │
│  │ [0x1234]  │                 ├────►│ nama: "Budi"      │             │
│  └───────────┘                 │     └───────────────────┘             │
│  ┌───────────┐                 │                                        │
│  │ mhs2      │─────────────────┘     ← DUA reference                   │
│  │ [0x1234]  │                         menunjuk ke                     │
│  └───────────┘                         SATU object                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SESUDAH: mhs2.nama = "Budi Wijaya";                                   │
│                                                                         │
│  STACK                                HEAP                              │
│  ┌───────────┐                       ┌────────────────────┐            │
│  │ mhs1      │─────────────────┐     │ Object Mahasiswa   │            │
│  │ [0x1234]  │                 ├────►│ nama: "Budi Wijaya"│            │
│  └───────────┘                 │     └────────────────────┘            │
│  ┌───────────┐                 │                                        │
│  │ mhs2      │─────────────────┘     ← KEDUANYA melihat                │
│  │ [0x1234]  │                         perubahan!                      │
│  └───────────┘                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Memory Allocation

### 6.1 Stack vs Heap

```
STACK VS HEAP MEMORY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│           STACK MEMORY                      HEAP MEMORY                │
│  ┌─────────────────────────┐     ┌─────────────────────────┐          │
│  │                         │     │                         │          │
│  │  ┌───────────────────┐  │     │   ┌───────────────┐     │          │
│  │  │ Variabel lokal    │  │     │   │   Object 1    │     │          │
│  │  │ Parameter method  │  │     │   │   (Mahasiswa) │     │          │
│  │  │ Reference variable│  │     │   └───────────────┘     │          │
│  │  └───────────────────┘  │     │                         │          │
│  │                         │     │   ┌───────────────┐     │          │
│  │  KARAKTERISTIK:         │     │   │   Object 2    │     │          │
│  │  • LIFO (Stack)         │     │   │   (Mobil)     │     │          │
│  │  • Cepat                │     │   └───────────────┘     │          │
│  │  • Ukuran terbatas      │     │                         │          │
│  │  • Otomatis dealokasi   │     │   ┌───────────────┐     │          │
│  │    saat method selesai  │     │   │   Object 3    │     │          │
│  │                         │     │   │   (String)    │     │          │
│  │                         │     │   └───────────────┘     │          │
│  │                         │     │                         │          │
│  │                         │     │   KARAKTERISTIK:        │          │
│  │                         │     │   • Dynamic allocation  │          │
│  │                         │     │   • Lebih lambat        │          │
│  │                         │     │   • Ukuran fleksibel    │          │
│  │                         │     │   • Garbage Collection  │          │
│  │                         │     │                         │          │
│  └─────────────────────────┘     └─────────────────────────┘          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Garbage Collection

```
GARBAGE COLLECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Garbage Collection (GC) adalah proses otomatis di Java yang          │
│  membersihkan objek yang tidak lagi digunakan dari memori HEAP.       │
│                                                                         │
│  BAGAIMANA GC BEKERJA:                                                 │
│                                                                         │
│  SEBELUM GC:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  STACK                          HEAP                            │   │
│  │  ┌───────────┐                 ┌──────────────┐                 │   │
│  │  │ mhs1      │────────────────►│ Object A     │                 │   │
│  │  └───────────┘                 └──────────────┘                 │   │
│  │  ┌───────────┐                 ┌──────────────┐                 │   │
│  │  │ mhs2      │────────────────►│ Object B     │                 │   │
│  │  └───────────┘                 └──────────────┘                 │   │
│  │                                ┌──────────────┐                 │   │
│  │                                │ Object C     │ ← Tidak ada     │   │
│  │                                │ (orphan)     │   reference!    │   │
│  │                                └──────────────┘                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SESUDAH GC:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  STACK                          HEAP                            │   │
│  │  ┌───────────┐                 ┌──────────────┐                 │   │
│  │  │ mhs1      │────────────────►│ Object A     │                 │   │
│  │  └───────────┘                 └──────────────┘                 │   │
│  │  ┌───────────┐                 ┌──────────────┐                 │   │
│  │  │ mhs2      │────────────────►│ Object B     │                 │   │
│  │  └───────────┘                 └──────────────┘                 │   │
│  │                                                                  │   │
│  │                                Object C DIHAPUS oleh GC!        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN OBJECT ELIGIBLE FOR GC:                                         │
│  1. Reference di-set null: mhs1 = null;                               │
│  2. Reference menunjuk ke object lain: mhs1 = new Mahasiswa();        │
│  3. Method selesai dan variabel lokal keluar scope                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Nilai Default Atribut

### 7.1 Default Values

```
DEFAULT VALUES UNTUK ATRIBUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ketika object dibuat, atribut yang tidak diinisialisasi              │
│  akan mendapat nilai default berdasarkan tipe datanya:                │
│                                                                         │
│  ┌────────────────────┬────────────────────────────────────────────┐   │
│  │ TIPE DATA          │ NILAI DEFAULT                              │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ byte               │ 0                                          │   │
│  │ short              │ 0                                          │   │
│  │ int                │ 0                                          │   │
│  │ long               │ 0L                                         │   │
│  │ float              │ 0.0f                                       │   │
│  │ double             │ 0.0d                                       │   │
│  │ char               │ '\u0000' (null character)                  │   │
│  │ boolean            │ false                                      │   │
│  │ Reference (Object) │ null                                       │   │
│  └────────────────────┴────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Contoh {                                                 │   │
│  │      int angka;           // default: 0                        │   │
│  │      double desimal;      // default: 0.0                      │   │
│  │      boolean aktif;       // default: false                    │   │
│  │      String teks;         // default: null                     │   │
│  │      Mahasiswa mhs;       // default: null                     │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN: Variabel LOKAL (dalam method) TIDAK mendapat               │
│  nilai default dan HARUS diinisialisasi sebelum digunakan!           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh Program Lengkap

### 8.1 Case Study: Sistem Perpustakaan Sederhana

```java
// ========== File: Buku.java ==========
public class Buku {
    // Atribut
    String isbn;
    String judul;
    String penulis;
    int tahunTerbit;
    boolean dipinjam;
    
    // Constructor
    public Buku(String isbn, String judul, String penulis, int tahun) {
        this.isbn = isbn;
        this.judul = judul;
        this.penulis = penulis;
        this.tahunTerbit = tahun;
        this.dipinjam = false;
    }
    
    // Method
    public void tampilkanInfo() {
        System.out.println("=====================================");
        System.out.println("ISBN    : " + isbn);
        System.out.println("Judul   : " + judul);
        System.out.println("Penulis : " + penulis);
        System.out.println("Tahun   : " + tahunTerbit);
        System.out.println("Status  : " + (dipinjam ? "Dipinjam" : "Tersedia"));
    }
    
    public boolean pinjam() {
        if (!dipinjam) {
            dipinjam = true;
            System.out.println("Buku '" + judul + "' berhasil dipinjam.");
            return true;
        } else {
            System.out.println("Buku '" + judul + "' sedang dipinjam.");
            return false;
        }
    }
    
    public void kembalikan() {
        if (dipinjam) {
            dipinjam = false;
            System.out.println("Buku '" + judul + "' berhasil dikembalikan.");
        }
    }
}

// ========== File: Main.java ==========
public class Main {
    public static void main(String[] args) {
        // Membuat beberapa objek buku
        Buku buku1 = new Buku("978-1234567890", 
                              "Clean Code", 
                              "Robert C. Martin", 
                              2008);
        
        Buku buku2 = new Buku("978-0987654321", 
                              "Design Patterns", 
                              "Gang of Four", 
                              1994);
        
        Buku buku3 = new Buku("978-1111222333", 
                              "Effective Java", 
                              "Joshua Bloch", 
                              2018);
        
        // Menampilkan info semua buku
        buku1.tampilkanInfo();
        buku2.tampilkanInfo();
        buku3.tampilkanInfo();
        
        System.out.println("\n===== PROSES PEMINJAMAN =====");
        
        // Proses peminjaman
        buku1.pinjam();       // Berhasil
        buku1.pinjam();       // Gagal (sudah dipinjam)
        buku1.tampilkanInfo();
        
        // Proses pengembalian
        buku1.kembalikan();
        buku1.tampilkanInfo();
    }
}
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POIN-POIN PENTING:                                                    │
│                                                                         │
│  1. CLASS                                                              │
│     • Blueprint/cetakan untuk membuat object                          │
│     • Terdiri dari atribut (data) dan method (perilaku)              │
│     • Nama class menggunakan PascalCase                               │
│                                                                         │
│  2. OBJECT                                                             │
│     • Instance/realisasi dari class                                   │
│     • Dibuat dengan keyword "new"                                     │
│     • Memiliki identity, state, dan behavior                          │
│                                                                         │
│  3. REFERENCE VARIABLE                                                 │
│     • Menyimpan ALAMAT object, bukan object itu sendiri               │
│     • Multiple reference dapat menunjuk ke satu object                │
│                                                                         │
│  4. MEMORY ALLOCATION                                                  │
│     • Reference disimpan di STACK                                     │
│     • Object disimpan di HEAP                                         │
│     • Garbage Collection membersihkan object yang tidak digunakan     │
│                                                                         │
│  5. INSTANTIATION                                                      │
│     NamaClass objek = new NamaClass();                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Membuat Class

```
LATIHAN

Buat class "Produk" dengan spesifikasi:

ATRIBUT:
- kode (String)
- nama (String)
- harga (double)
- stok (int)

METHOD:
- tampilkanInfo()
- jual(int jumlah) - kurangi stok jika tersedia
- tambahStok(int jumlah)
- hitungNilaiInventori() - return harga × stok

Buat Main class untuk menguji class Produk tersebut.
```

### Latihan 2: Multiple Objects

```
LATIHAN

Buat 5 objek Mahasiswa dengan data berbeda, 
lalu tampilkan informasi semua mahasiswa 
yang memiliki IPK di atas 3.0.
```

---

## 11. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). Addison-Wesley.
2. Schildt, H. (2018). *Java: A Beginner's Guide* (8th ed.). McGraw-Hill.
3. Oracle. (2023). *The Java Tutorials - Classes and Objects*.
4. Sierra, K. & Bates, B. (2005). *Head First Java*. O'Reilly Media.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Atribut, Method, dan Constructor**
- Instance variable vs local variable
- Method dengan parameter dan return value
- Constructor overloading
- Keyword `this`
