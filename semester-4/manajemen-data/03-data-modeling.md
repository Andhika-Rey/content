# Data Modeling
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** data modeling, ERD, normalization, conceptual model, logical model, physical model

---

## 1. Pendahuluan

```
DATA MODELING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA MODELING?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses menciptakan REPRESENTASI VISUAL dari struktur data,   │   │
│  │   hubungan, dan aturan bisnis dalam sebuah sistem"             │   │
│  │                                                                  │   │
│  │  Data Model = BLUEPRINT untuk database                         │   │
│  │                                                                  │   │
│  │  Mengapa Data Modeling Penting:                                 │   │
│  │  ✓ Memahami data sebelum implementasi                         │   │
│  │  ✓ Komunikasi antara business dan technical team              │   │
│  │  ✓ Menghindari redundansi dan inkonsistensi                   │   │
│  │  ✓ Dokumentasi struktur data                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami level data modeling                                       │
│  • Mampu membuat Entity-Relationship Diagram (ERD)                    │
│  • Menguasai konsep normalisasi database                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Level Data Modeling

```
LEVEL DATA MODELING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIGA LEVEL DATA MODEL:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    CONCEPTUAL           LOGICAL              PHYSICAL           │   │
│  │    ┌─────────┐         ┌─────────┐          ┌─────────┐        │   │
│  │    │ Customer│         │Customer │          │customers│        │   │
│  │    │         │   →     │─────────│    →     │─────────│        │   │
│  │    │ Order   │         │id       │          │id INT PK│        │   │
│  │    └─────────┘         │name     │          │name     │        │   │
│  │                        │email    │          │VARCHAR  │        │   │
│  │                        └─────────┘          └─────────┘        │   │
│  │                                                                  │   │
│  │    Business            Database             Implementation      │   │
│  │    View                Design               Details             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. CONCEPTUAL MODEL (What)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • High-level, business-oriented                               │   │
│  │  • Entities dan relationships tanpa detail teknis              │   │
│  │  • Audience: Business stakeholders                             │   │
│  │  • Tools: ERD dengan notasi sederhana                         │   │
│  │                                                                  │   │
│  │  Contoh: "Customer places Order, Order contains Products"     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. LOGICAL MODEL (How - Abstract)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Detail attributes, primary keys, foreign keys              │   │
│  │  • Tidak tergantung DBMS tertentu                             │   │
│  │  • Audience: Database designers, developers                   │   │
│  │  • Tools: ERD dengan attributes                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PHYSICAL MODEL (How - Concrete)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Spesifik untuk DBMS tertentu (MySQL, PostgreSQL)           │   │
│  │  • Include: data types, indexes, constraints                  │   │
│  │  • Audience: DBAs, developers                                 │   │
│  │  • Output: DDL scripts                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Entity-Relationship Diagram (ERD)

```
ENTITY-RELATIONSHIP DIAGRAM (ERD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN ERD:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ENTITY (Entitas)                                            │   │
│  │     Objek atau konsep dunia nyata                              │   │
│  │     ┌─────────────┐                                            │   │
│  │     │  CUSTOMER   │  ← Nama entity dalam kotak                 │   │
│  │     └─────────────┘                                            │   │
│  │                                                                  │   │
│  │  2. ATTRIBUTE (Atribut)                                         │   │
│  │     Properti dari entity                                       │   │
│  │     ┌─────────────┐                                            │   │
│  │     │  CUSTOMER   │                                            │   │
│  │     ├─────────────┤                                            │   │
│  │     │ • id (PK)   │                                            │   │
│  │     │ • name      │                                            │   │
│  │     │ • email     │                                            │   │
│  │     └─────────────┘                                            │   │
│  │                                                                  │   │
│  │  3. RELATIONSHIP (Relasi)                                       │   │
│  │     Hubungan antar entity                                      │   │
│  │     ┌──────────┐         ┌──────────┐                         │   │
│  │     │ CUSTOMER │─────────│  ORDER   │                         │   │
│  │     └──────────┘ places  └──────────┘                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARDINALITY (KARDINALITAS):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1:1 (One-to-One)                                               │   │
│  │  ┌────────┐      1      1      ┌────────┐                      │   │
│  │  │ Person │──────────────────│Passport│                      │   │
│  │  └────────┘                   └────────┘                      │   │
│  │  Satu person punya satu passport                               │   │
│  │                                                                  │   │
│  │  1:N (One-to-Many)                                              │   │
│  │  ┌──────────┐    1      *     ┌────────┐                       │   │
│  │  │ Customer │─────────────────│ Order  │                       │   │
│  │  └──────────┘                 └────────┘                       │   │
│  │  Satu customer punya banyak order                              │   │
│  │                                                                  │   │
│  │  M:N (Many-to-Many)                                             │   │
│  │  ┌────────┐      *      *     ┌─────────┐                      │   │
│  │  │ Student│───────────────────│ Course  │                      │   │
│  │  └────────┘                   └─────────┘                      │   │
│  │  Banyak student mengambil banyak course                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Contoh ERD E-Commerce

```
CONTOH ERD: E-COMMERCE SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────┐       ┌──────────────┐       ┌──────────────┐        │
│  │   CUSTOMER   │       │    ORDER     │       │ORDER_ITEM    │        │
│  ├──────────────┤       ├──────────────┤       ├──────────────┤        │
│  │• id (PK)     │       │• id (PK)     │       │• id (PK)     │        │
│  │• name        │  1──*│• customer_id │* ──1 │• order_id(FK)│        │
│  │• email       │──────│  (FK)        │──────│• product_id  │        │
│  │• phone       │       │• order_date  │       │  (FK)        │        │
│  │• address     │       │• total       │       │• quantity    │        │
│  │• created_at  │       │• status      │       │• price       │        │
│  └──────────────┘       └──────────────┘       └──────────────┘        │
│                                                        │               │
│                                                       *│               │
│                                                        │               │
│  ┌──────────────┐       ┌──────────────┐       ┌──────┴───────┐        │
│  │   CATEGORY   │       │   PRODUCT    │       │              │        │
│  ├──────────────┤       ├──────────────┤       │   PRODUCT    │        │
│  │• id (PK)     │  1──*│• id (PK)     │1 ─────┤              │        │
│  │• name        │──────│• category_id │       └──────────────┘        │
│  │• description │       │  (FK)        │                               │
│  └──────────────┘       │• name        │                               │
│                         │• price       │                               │
│                         │• stock       │                               │
│                         └──────────────┘                               │
│                                                                         │
│  RELASI:                                                                │
│  • Customer (1) ──── (*) Order (One customer, many orders)            │
│  • Order (1) ──── (*) OrderItem (One order, many items)               │
│  • Category (1) ──── (*) Product (One category, many products)        │
│  • Product (1) ──── (*) OrderItem (One product in many order items)   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Normalisasi Database

```
NORMALISASI DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU NORMALISASI?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses mengorganisir data untuk MENGURANGI REDUNDANSI        │   │
│  │   dan meningkatkan INTEGRITAS data"                            │   │
│  │                                                                  │   │
│  │  Tujuan:                                                        │   │
│  │  ✓ Menghilangkan duplikasi data                               │   │
│  │  ✓ Menghindari anomali (insert, update, delete)               │   │
│  │  ✓ Memastikan data dependency masuk akal                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANOMALI TANPA NORMALISASI:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tabel TIDAK NORMAL (orders dengan customer info):             │   │
│  │  ┌────────┬─────────┬──────────────┬───────────┬─────────┐     │   │
│  │  │order_id│cust_name│ cust_email   │ cust_addr │ product │     │   │
│  │  ├────────┼─────────┼──────────────┼───────────┼─────────┤     │   │
│  │  │   1    │  John   │ john@x.com   │ Jakarta   │ Laptop  │     │   │
│  │  │   2    │  John   │ john@x.com   │ Jakarta   │ Mouse   │     │   │
│  │  │   3    │  John   │ john@x.com   │ Jakarta   │ Keyboard│     │   │
│  │  └────────┴─────────┴──────────────┴───────────┴─────────┘     │   │
│  │                                                                  │   │
│  │  MASALAH:                                                       │   │
│  │  • Update Anomaly: Ubah email John → 3 rows harus diupdate    │   │
│  │  • Insert Anomaly: Tidak bisa tambah customer tanpa order     │   │
│  │  • Delete Anomaly: Hapus order → data customer juga hilang    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Normal Forms (1NF - 3NF)

```
NORMAL FORMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1NF (FIRST NORMAL FORM):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Aturan:                                                        │   │
│  │  • Setiap kolom berisi nilai ATOMIK (tidak boleh multi-value) │   │
│  │  • Tidak ada repeating groups                                  │   │
│  │  • Setiap baris unik (ada primary key)                         │   │
│  │                                                                  │   │
│  │  SEBELUM (Tidak 1NF):                                           │   │
│  │  ┌────────┬─────────────────────────┐                          │   │
│  │  │  id    │  phone_numbers          │                          │   │
│  │  ├────────┼─────────────────────────┤                          │   │
│  │  │   1    │  08123, 08456, 08789    │ ← Multi-value!          │   │
│  │  └────────┴─────────────────────────┘                          │   │
│  │                                                                  │   │
│  │  SESUDAH (1NF):                                                 │   │
│  │  ┌────────┬─────────────┐                                      │   │
│  │  │  id    │  phone      │                                      │   │
│  │  ├────────┼─────────────┤                                      │   │
│  │  │   1    │  08123      │                                      │   │
│  │  │   1    │  08456      │                                      │   │
│  │  │   1    │  08789      │                                      │   │
│  │  └────────┴─────────────┘                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2NF (SECOND NORMAL FORM):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Aturan:                                                        │   │
│  │  • Sudah 1NF                                                   │   │
│  │  • Semua non-key attribute bergantung pada SELURUH primary key│   │
│  │    (tidak partial dependency)                                  │   │
│  │                                                                  │   │
│  │  SEBELUM (Tidak 2NF) - Composite Key (order_id, product_id):   │   │
│  │  ┌────────┬────────────┬──────────────┬───────┐                │   │
│  │  │order_id│ product_id │ product_name │  qty  │                │   │
│  │  └────────┴────────────┴──────────────┴───────┘                │   │
│  │       ↑ product_name hanya bergantung pada product_id         │   │
│  │         (partial dependency) → Pisahkan!                       │   │
│  │                                                                  │   │
│  │  SESUDAH (2NF):                                                 │   │
│  │  Order_Items: (order_id, product_id, qty)                      │   │
│  │  Products: (product_id, product_name)                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3NF (THIRD NORMAL FORM):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Aturan:                                                        │   │
│  │  • Sudah 2NF                                                   │   │
│  │  • Tidak ada transitive dependency                             │   │
│  │    (non-key → non-key dependency)                             │   │
│  │                                                                  │   │
│  │  SEBELUM (Tidak 3NF):                                           │   │
│  │  ┌────────┬──────────┬───────────────┐                         │   │
│  │  │ emp_id │ dept_id  │ dept_name     │                         │   │
│  │  └────────┴──────────┴───────────────┘                         │   │
│  │       ↑ dept_name bergantung pada dept_id (bukan emp_id)      │   │
│  │         Transitive: emp_id → dept_id → dept_name             │   │
│  │                                                                  │   │
│  │  SESUDAH (3NF):                                                 │   │
│  │  Employees: (emp_id, dept_id)                                  │   │
│  │  Departments: (dept_id, dept_name)                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Denormalisasi

```
DENORMALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DENORMALISASI?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses MENAMBAHKAN REDUNDANSI untuk meningkatkan PERFORMA    │   │
│  │   query (READ performance)"                                     │   │
│  │                                                                  │   │
│  │  Trade-off:                                                     │   │
│  │  Normalisasi: Optimal storage, complex queries                 │   │
│  │  Denormalisasi: More storage, simpler/faster queries          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN DENORMALISASI?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Read-heavy workloads (reporting, analytics)                │   │
│  │  ✓ Complex JOINs yang sering dijalankan                       │   │
│  │  ✓ Data Warehouse (OLAP)                                       │   │
│  │  ✓ Caching layer                                               │   │
│  │                                                                  │   │
│  │  ✗ TIDAK untuk OLTP systems dengan banyak writes              │   │
│  │  ✗ TIDAK jika data integrity sangat kritis                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  NORMALIZED (3NF):                                              │   │
│  │  Query: SELECT o.*, c.name FROM orders o JOIN customers c...   │   │
│  │                                                                  │   │
│  │  DENORMALIZED:                                                  │   │
│  │  ┌────────┬───────────────┬──────────┬─────────┐               │   │
│  │  │order_id│ customer_name │ total    │ status  │               │   │
│  │  └────────┴───────────────┴──────────┴─────────┘               │   │
│  │  Query: SELECT * FROM orders (no JOIN needed)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. ERD Notation

```
ERD NOTATION STYLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CHEN NOTATION (Original):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       ┌───────┐                     ┌───────┐                   │   │
│  │       │Entity │────<Relationship>────│Entity │                   │   │
│  │       └───────┘                     └───────┘                   │   │
│  │          │                                                       │   │
│  │        (attr)                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. CROW'S FOOT NOTATION (Paling Umum):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ──┼──    Zero or One                                          │   │
│  │  ─┼│─     Exactly One                                          │   │
│  │  ──┼<     Zero or Many                                         │   │
│  │  ─┼│<     One or Many                                          │   │
│  │                                                                  │   │
│  │  CUSTOMER ─┼│──────────<  ORDER                                 │   │
│  │  (One customer has zero or many orders)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. UML CLASS DIAGRAM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────┐     1..*     ┌─────────────┐                  │   │
│  │  │  Customer   │──────────────│   Order     │                  │   │
│  │  ├─────────────┤              ├─────────────┤                  │   │
│  │  │ -id: int    │              │ -id: int    │                  │   │
│  │  │ -name: str  │              │ -total: dec │                  │   │
│  │  └─────────────┘              └─────────────┘                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA MODELING:                                                         │
│  • Representasi visual struktur data                                  │
│  • 3 Level: Conceptual → Logical → Physical                          │
│                                                                         │
│  ERD COMPONENTS:                                                        │
│  • Entity: Objek (Customer, Order)                                    │
│  • Attribute: Properti (name, email)                                  │
│  • Relationship: Hubungan (places, contains)                         │
│                                                                         │
│  CARDINALITY:                                                           │
│  • 1:1 (One-to-One)                                                   │
│  • 1:N (One-to-Many)                                                  │
│  • M:N (Many-to-Many)                                                 │
│                                                                         │
│  NORMALIZATION:                                                         │
│  • 1NF: Atomic values, no repeating groups                           │
│  • 2NF: No partial dependency                                        │
│  • 3NF: No transitive dependency                                     │
│                                                                         │
│  DENORMALIZATION:                                                       │
│  • Intentional redundancy for read performance                       │
│  • Trade-off: Storage vs Query speed                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan perbedaan Conceptual, Logical, dan Physical data model!

2. Gambarkan ERD untuk sistem Perpustakaan dengan entity:
   - Book, Member, Loan (peminjaman)
   - Tentukan atribut dan kardinalitas

3. Sebutkan 3 jenis anomali yang bisa terjadi tanpa normalisasi!

4. Jelaskan dan berikan contoh:
   a. 1NF (First Normal Form)
   b. 2NF (Second Normal Form)
   c. 3NF (Third Normal Form)

5. Kapan sebaiknya melakukan denormalisasi? Berikan contoh!

6. Apa perbedaan Chen Notation dan Crow's Foot Notation?
```

---

## 11. Referensi

1. Elmasri, R. & Navathe, S. - Fundamentals of Database Systems
2. Teorey, T. - Database Modeling and Design
3. Date, C.J. - An Introduction to Database Systems

---

## 12. Topik Selanjutnya

**SQL Advanced**
- Subqueries
- Views
- Stored Procedures
- Indexing
