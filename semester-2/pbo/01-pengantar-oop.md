# Pengantar Pemrograman Berorientasi Objek
**Persona:** Adam Mukharil Bachtiar, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Berorientasi Objek (PBO)
**Code:** 01070
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** OOP, paradigma pemrograman, objek, class, encapsulation, inheritance, polymorphism

---

## 1. Pendahuluan

```
PENGANTAR PEMROGRAMAN BERORIENTASI OBJEK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Selamat datang di mata kuliah PEMROGRAMAN BERORIENTASI OBJEK (PBO)!  │
│                                                                         │
│  PBO adalah paradigma pemrograman yang menggunakan OBJEK sebagai      │
│  unit dasar dalam pengembangan perangkat lunak. Paradigma ini         │
│  memodelkan dunia nyata ke dalam program komputer.                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPAIAN PEMBELAJARAN:                                                 │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │  MEMAHAMI         │  │  MENJELASKAN      │  │  MEMBANDINGKAN    │  │
│  │  PARADIGMA OOP    │  │  PILAR-PILAR      │  │  DENGAN PARADIGMA │  │
│  │                   │  │  OOP              │  │  LAIN             │  │
│  │                   │  │                   │  │                   │  │
│  │  Konsep dasar     │  │  Encapsulation,   │  │  Prosedural vs    │  │
│  │  dan filosofi     │  │  Inheritance,     │  │  OOP, keunggulan  │  │
│  │  pemrograman OOP  │  │  Polymorphism     │  │  dan kekurangan   │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BAHASA PEMROGRAMAN YANG MENDUKUNG OOP:                                │
│  • Java (focus utama kuliah ini)                                       │
│  • Python, C++, C#, JavaScript, PHP, Kotlin, Swift                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Paradigma Pemrograman

### 2.1 Apa itu Paradigma Pemrograman?

```
PARADIGMA PEMROGRAMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                             │
│  Paradigma pemrograman adalah GAYA atau PENDEKATAN dalam menulis      │
│  program. Setiap paradigma memiliki cara berpikir dan struktur        │
│  kode yang berbeda.                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JENIS-JENIS PARADIGMA:                                                │
│                                                                         │
│  1. PROSEDURAL / IMPERATIVE                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Program = urutan instruksi step-by-step                     │   │
│  │  • Fokus pada BAGAIMANA menyelesaikan masalah                  │   │
│  │  • Menggunakan fungsi/prosedur                                  │   │
│  │  • Contoh: C, Pascal, Fortran                                   │   │
│  │                                                                  │   │
│  │  Contoh: Menghitung luas persegi                               │   │
│  │  ┌──────────────────────────────────────┐                       │   │
│  │  │  int sisi = 5;                       │                       │   │
│  │  │  int luas = sisi * sisi;             │                       │   │
│  │  │  printf("Luas: %d", luas);           │                       │   │
│  │  └──────────────────────────────────────┘                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BERORIENTASI OBJEK (OOP)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Program = kumpulan objek yang berinteraksi                  │   │
│  │  • Fokus pada DATA dan PERILAKU sebagai satu kesatuan          │   │
│  │  • Menggunakan class dan object                                 │   │
│  │  • Contoh: Java, C++, Python, C#                               │   │
│  │                                                                  │   │
│  │  Contoh: Menghitung luas persegi                               │   │
│  │  ┌──────────────────────────────────────┐                       │   │
│  │  │  class Persegi {                     │                       │   │
│  │  │      int sisi;                       │                       │   │
│  │  │      int hitungLuas() {              │                       │   │
│  │  │          return sisi * sisi;         │                       │   │
│  │  │      }                               │                       │   │
│  │  │  }                                   │                       │   │
│  │  └──────────────────────────────────────┘                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. FUNGSIONAL                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Program = komposisi fungsi-fungsi                           │   │
│  │  • Menghindari side effect dan mutable state                   │   │
│  │  • Fokus pada APA yang ingin dicapai                           │   │
│  │  • Contoh: Haskell, Lisp, Erlang                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Perbandingan Prosedural vs OOP

```
PROSEDURAL VS OOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│       PROSEDURAL                        BERORIENTASI OBJEK             │
│  ┌─────────────────────────┐      ┌─────────────────────────┐          │
│  │                         │      │                         │          │
│  │  Data dan Fungsi       │      │  Data + Fungsi = Objek  │          │
│  │  terpisah               │      │  (encapsulated)         │          │
│  │                         │      │                         │          │
│  │  ┌───────┐ ┌───────┐   │      │  ┌───────────────────┐  │          │
│  │  │ Data  │ │ Fungsi│   │      │  │     OBJEK         │  │          │
│  │  │       │ │       │   │      │  │  ┌─────┐ ┌─────┐  │  │          │
│  │  │ nama  │ │ cetak │   │      │  │  │Data │ │Func │  │  │          │
│  │  │ umur  │ │ hitung│   │      │  │  │nama │ │cetak│  │  │          │
│  │  │       │ │       │   │      │  │  │umur │ │hidup│  │  │          │
│  │  └───────┘ └───────┘   │      │  │  └─────┘ └─────┘  │  │          │
│  │                         │      │  └───────────────────┘  │          │
│  └─────────────────────────┘      └─────────────────────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PERBANDINGAN DETAIL:                                                  │
│                                                                         │
│  ┌────────────────────┬────────────────────┬────────────────────┐      │
│  │      Aspek         │    Prosedural      │       OOP          │      │
│  ├────────────────────┼────────────────────┼────────────────────┤      │
│  │ Unit Dasar         │ Fungsi/Prosedur    │ Objek              │      │
│  │ Fokus              │ Aksi/Proses        │ Data + Perilaku    │      │
│  │ Data               │ Global, shared     │ Private per objek  │      │
│  │ Reusability        │ Library/Function   │ Class/Inheritance  │      │
│  │ Maintenance        │ Lebih sulit        │ Lebih mudah        │      │
│  │ Skala Project      │ Kecil-Menengah     │ Menengah-Besar     │      │
│  └────────────────────┴────────────────────┴────────────────────┘      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Konsep Dasar OOP

### 3.1 Objek dan Class

```
OBJEK DAN CLASS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OBJEK (Object)                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Objek adalah REPRESENTASI dari benda atau entitas di dunia    │   │
│  │  nyata dalam program. Setiap objek memiliki:                    │   │
│  │                                                                  │   │
│  │  • ATRIBUT (State)   : Karakteristik/data objek                │   │
│  │  • METHOD (Behavior) : Aksi/perilaku yang dapat dilakukan      │   │
│  │  • IDENTITAS         : Pembeda dengan objek lain               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLASS (Kelas)                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Class adalah BLUEPRINT atau CETAKAN untuk membuat objek.      │   │
│  │  Class mendefinisikan apa saja atribut dan method yang         │   │
│  │  dimiliki objek.                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │             CLASS                           OBJEK               │   │
│  │        (CETAKAN KUE)                    (KUE-KUE)              │   │
│  │                                                                  │   │
│  │        ┌─────────┐                 ┌───┐  ┌───┐  ┌───┐         │   │
│  │        │  STAR   │   ─────────►    │ ★ │  │ ★ │  │ ★ │         │   │
│  │        │  SHAPE  │                 └───┘  └───┘  └───┘         │   │
│  │        └─────────┘                 Kue 1  Kue 2  Kue 3         │   │
│  │                                                                  │   │
│  │        1 Class dapat menghasilkan BANYAK Objek                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Class Mobil                                                   │
│                                                                         │
│        CLASS Mobil                      OBJEK mobil1, mobil2           │
│  ┌─────────────────────┐          ┌──────────────┬──────────────┐     │
│  │ Atribut:            │          │   mobil1     │   mobil2     │     │
│  │ - merk              │          ├──────────────┼──────────────┤     │
│  │ - warna             │   ──►    │ merk: Toyota │ merk: Honda  │     │
│  │ - tahun             │          │ warna: Merah │ warna: Biru  │     │
│  │                     │          │ tahun: 2023  │ tahun: 2022  │     │
│  │ Method:             │          │              │              │     │
│  │ - jalan()           │          │ jalan()      │ jalan()      │     │
│  │ - berhenti()        │          │ berhenti()   │ berhenti()   │     │
│  └─────────────────────┘          └──────────────┴──────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Kode Class dan Object di Java

```java
// Definisi Class
public class Mobil {
    // Atribut (State)
    String merk;
    String warna;
    int tahun;
    
    // Method (Behavior)
    void jalan() {
        System.out.println(merk + " sedang berjalan");
    }
    
    void berhenti() {
        System.out.println(merk + " berhenti");
    }
    
    void tampilkanInfo() {
        System.out.println("Merk: " + merk);
        System.out.println("Warna: " + warna);
        System.out.println("Tahun: " + tahun);
    }
}

// Membuat Objek (Instantiation)
public class Main {
    public static void main(String[] args) {
        // Membuat objek dari class Mobil
        Mobil mobil1 = new Mobil();
        mobil1.merk = "Toyota";
        mobil1.warna = "Merah";
        mobil1.tahun = 2023;
        
        Mobil mobil2 = new Mobil();
        mobil2.merk = "Honda";
        mobil2.warna = "Biru";
        mobil2.tahun = 2022;
        
        // Memanggil method
        mobil1.tampilkanInfo();
        mobil1.jalan();
        
        mobil2.tampilkanInfo();
        mobil2.berhenti();
    }
}
```

---

## 4. Empat Pilar OOP

### 4.1 Overview Pilar-Pilar OOP

```
EMPAT PILAR OOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         ┌─────────────────────┐                        │
│                         │   PEMROGRAMAN       │                        │
│                         │   BERORIENTASI      │                        │
│                         │   OBJEK (OOP)       │                        │
│                         └──────────┬──────────┘                        │
│                                    │                                    │
│      ┌─────────────┬───────────────┼───────────────┬─────────────┐     │
│      │             │               │               │             │     │
│      ▼             ▼               ▼               ▼             │     │
│  ┌───────┐    ┌───────┐       ┌───────┐       ┌───────┐         │     │
│  │ENCAP- │    │INHERI-│       │POLY-  │       │ABSTRAC│         │     │
│  │SULATION│   │TANCE  │       │MORPHISM│      │TION   │         │     │
│  └───┬───┘    └───┬───┘       └───┬───┘       └───┬───┘         │     │
│      │            │               │               │              │     │
│      ▼            ▼               ▼               ▼              │     │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐       │     │
│  │Menyembun- │ │Mewarisi   │ │Banyak     │ │Menyembu-  │       │     │
│  │yikan      │ │sifat dari │ │bentuk,    │ │nyikan     │       │     │
│  │detail     │ │parent     │ │satu       │ │detail     │       │     │
│  │implementa-│ │class ke   │ │interface  │ │dan        │       │     │
│  │si         │ │child class│ │           │ │kompleks-  │       │     │
│  │           │ │           │ │           │ │itas       │       │     │
│  └───────────┘ └───────────┘ └───────────┘ └───────────┘       │     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Penjelasan Singkat Setiap Pilar

```
RINGKASAN PILAR-PILAR OOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ENCAPSULATION (Enkapsulasi)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Membungkus data dan method dalam satu unit (class) dan        │   │
│  │  mengontrol akses ke data tersebut.                              │   │
│  │                                                                  │   │
│  │  • Menggunakan access modifier: private, public, protected    │   │
│  │  • Data disembunyikan, diakses melalui getter/setter           │   │
│  │                                                                  │   │
│  │  Analogi: Remote TV - kita tidak perlu tahu cara kerja        │   │
│  │           internal, cukup tekan tombol.                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INHERITANCE (Pewarisan)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Class dapat mewarisi atribut dan method dari class lain.      │   │
│  │                                                                  │   │
│  │  • Parent Class (Super) → Child Class (Sub)                    │   │
│  │  • Mengurangi duplikasi kode                                   │   │
│  │  • Menggunakan keyword "extends"                                │   │
│  │                                                                  │   │
│  │  Contoh: Kendaraan → Mobil, Motor                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. POLYMORPHISM (Polimorfisme)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Kemampuan objek untuk memiliki banyak bentuk.                 │   │
│  │                                                                  │   │
│  │  • Overloading: method sama, parameter berbeda                 │   │
│  │  • Overriding: method sama, implementasi berbeda               │   │
│  │                                                                  │   │
│  │  Contoh: Method suara() - Kucing = "Meow", Anjing = "Guk"     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. ABSTRACTION (Abstraksi)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Menyembunyikan detail kompleks dan menunjukkan hanya          │   │
│  │  fungsionalitas yang diperlukan.                                │   │
│  │                                                                  │   │
│  │  • Abstract Class                                               │   │
│  │  • Interface                                                    │   │
│  │                                                                  │   │
│  │  Analogi: Mesin ATM - kita tidak tahu proses internal,        │   │
│  │           hanya interface yang sederhana.                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Keunggulan OOP

### 5.1 Mengapa Menggunakan OOP?

```
KEUNGGULAN OOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MODULARITY (Modularitas)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Program dipecah menjadi class-class independen yang           │   │
│  │  dapat dikembangkan dan diuji secara terpisah.                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. REUSABILITY (Dapat Digunakan Ulang)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Class dapat digunakan kembali dalam project yang berbeda.    │   │
│  │  Inheritance memungkinkan penggunaan kode yang sudah ada.     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. MAINTAINABILITY (Mudah Dipelihara)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Perubahan pada satu class tidak mempengaruhi class lain.     │   │
│  │  Encapsulation melindungi data dari perubahan tak terduga.    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. SCALABILITY (Skalabilitas)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Mudah menambahkan fitur baru dengan membuat class baru       │   │
│  │  atau meng-extend class yang sudah ada.                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. REAL-WORLD MODELING                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  OOP memodelkan dunia nyata dengan lebih natural.              │   │
│  │  Objek dalam program merepresentasikan entitas nyata.          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  6. DATA SECURITY                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Encapsulation menyembunyikan data sensitif.                   │   │
│  │  Akses ke data dikontrol melalui method.                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Keunggulan dalam Praktik

```
CONTOH KEUNGGULAN OOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SKENARIO: Sistem E-Commerce                                           │
│                                                                         │
│  TANPA OOP (Prosedural):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  - Data produk, user, order terpisah-pisah                     │   │
│  │  - Fungsi-fungsi standalone                                    │   │
│  │  - Sulit menambah fitur baru                                   │   │
│  │  - Rentan bug jika data berubah                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DENGAN OOP:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     ┌─────────┐      ┌─────────┐      ┌─────────┐              │   │
│  │     │  User   │──────│  Order  │──────│ Product │              │   │
│  │     ├─────────┤      ├─────────┤      ├─────────┤              │   │
│  │     │ nama    │      │ id      │      │ nama    │              │   │
│  │     │ email   │      │ tanggal │      │ harga   │              │   │
│  │     │ password│      │ items   │      │ stok    │              │   │
│  │     ├─────────┤      ├─────────┤      ├─────────┤              │   │
│  │     │ login() │      │ hitung  │      │ update  │              │   │
│  │     │ logout()│      │ Total() │      │ Stok()  │              │   │
│  │     └─────────┘      └─────────┘      └─────────┘              │   │
│  │                                                                  │   │
│  │  - Setiap class mandiri dan jelas tanggung jawabnya            │   │
│  │  - Mudah menambah fitur tanpa mengubah class lain              │   │
│  │  - Data terlindungi dalam masing-masing class                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Sejarah & Perkembangan OOP

### 6.1 Timeline OOP

| Tahun | Milestone |
|-------|-----------|
| **1960s** | Simula 67 - Bahasa pertama dengan konsep class dan object |
| **1970s** | Smalltalk - Mengembangkan konsep OOP lebih lanjut |
| **1980s** | C++ - Menggabungkan OOP dengan C |
| **1990s** | Java - OOP menjadi mainstream, "Write once, run anywhere" |
| **2000s** | C#, Python 2.x - OOP semakin populer |
| **2010s** | Kotlin, Swift - Modern OOP dengan fitur tambahan |
| **2020s** | OOP tetap dominan, dikombinasikan dengan paradigma lain |

---

## 7. Hubungan dengan Mata Kuliah Lain

```
HUBUNGAN DENGAN MATA KULIAH LAIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRASYARAT:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Algoritma & Struktur Data 1 (Pemahaman dasar pemrograman)   │   │
│  │  • Pengantar Basis Data (Konsep data dan relasi)               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MATA KULIAH LANJUTAN YANG MENGGUNAKAN OOP:                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                      PBO (Semester 2)                           │   │
│  │                           │                                      │   │
│  │           ┌───────────────┼───────────────┐                     │   │
│  │           │               │               │                     │   │
│  │           ▼               ▼               ▼                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │
│  │  │ Pemrograman │  │ Algoritma   │  │ Rekayasa    │             │   │
│  │  │ Web 2       │  │ & SD 2      │  │ Perangkat   │             │   │
│  │  │             │  │             │  │ Lunak       │             │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘             │   │
│  │           │               │               │                     │   │
│  │           └───────────────┴───────────────┘                     │   │
│  │                           │                                      │   │
│  │                           ▼                                      │   │
│  │                  ┌─────────────────┐                            │   │
│  │                  │ Mobile App Dev  │                            │   │
│  │                  │ Machine Learning│                            │   │
│  │                  │ Game Dev        │                            │   │
│  │                  └─────────────────┘                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POIN-POIN PENTING:                                                    │
│                                                                         │
│  1. PARADIGMA OOP                                                      │
│     Program = kumpulan objek yang berinteraksi                        │
│                                                                         │
│  2. OBJEK DAN CLASS                                                    │
│     • Class = Blueprint/Cetakan                                       │
│     • Object = Instance dari class                                     │
│     • Object memiliki: Atribut + Method + Identitas                   │
│                                                                         │
│  3. EMPAT PILAR OOP                                                    │
│     ┌─────────────────────────────────────────────────────────────┐   │
│     │  Encapsulation : Menyembunyikan detail, kontrol akses      │   │
│     │  Inheritance   : Mewarisi sifat dari parent class          │   │
│     │  Polymorphism  : Satu interface, banyak bentuk             │   │
│     │  Abstraction   : Menyederhanakan kompleksitas              │   │
│     └─────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. KEUNGGULAN OOP                                                     │
│     • Modular, Reusable, Maintainable                                 │
│     • Scalable, Real-world modeling, Secure                           │
│                                                                         │
│  5. BAHASA UTAMA                                                       │
│     Java (fokus kuliah ini), C++, Python, C#, dll                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Konsep Dasar

```
LATIHAN KONSEP

1. Jelaskan perbedaan antara class dan object dengan contoh!

2. Sebutkan dan jelaskan 4 pilar OOP!

3. Mengapa OOP lebih cocok untuk pengembangan aplikasi 
   skala besar dibanding prosedural?

4. Identifikasi class, atribut, dan method yang mungkin
   ada dalam sistem:
   a. Aplikasi perpustakaan
   b. Game sederhana
   c. Sistem pemesanan tiket
```

### Latihan 2: Identifikasi Class

```
LATIHAN

Dari deskripsi berikut, tentukan class, atribut, dan method:

"Dalam sebuah toko online, terdapat produk yang memiliki nama, 
harga, dan stok. Produk dapat ditambahkan ke keranjang, 
dikurangi stoknya saat dibeli, dan dapat menampilkan informasinya."

JAWAB:
Class   : _______________
Atribut : _______________
Method  : _______________
```

---

## 10. Referensi

1. Bloch, J. (2018). *Effective Java* (3rd ed.). Addison-Wesley.
2. Eckel, B. (2006). *Thinking in Java* (4th ed.). Prentice Hall.
3. Schildt, H. (2018). *Java: A Beginner's Guide* (8th ed.). McGraw-Hill.
4. Gamma, E., et al. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.

---

## 11. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Class dan Object**
- Mendefinisikan class di Java
- Membuat object (instantiation)
- Instance variable dan class variable
- Memory allocation untuk object
