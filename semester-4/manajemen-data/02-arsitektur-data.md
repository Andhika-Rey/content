# Arsitektur Data dan Database
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Fundamental
**Keywords:** data architecture, database, DBMS, relational database, NoSQL, SQL, schema

---

## 1. Pendahuluan

```
ARSITEKTUR DATA DAN DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA ARCHITECTURE?                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "BLUEPRINT yang mendefinisikan struktur, perilaku, dan        │   │
│  │   integrasi dari ASET DATA dalam organisasi"                   │   │
│  │                                                                  │   │
│  │  Data Architecture menjawab:                                    │   │
│  │  • Bagaimana data DIKUMPULKAN?                                 │   │
│  │  • Bagaimana data DISIMPAN?                                    │   │
│  │  • Bagaimana data DIORGANISASI?                                │   │
│  │  • Bagaimana data DIINTEGRASIKAN?                              │   │
│  │  • Bagaimana data DIAKSES?                                     │   │
│  │                                                                  │   │
│  │       ┌─────────────────────────────────────────────────┐      │   │
│  │       │                                                  │      │   │
│  │       │  Architecture = Design (Blueprint)              │      │   │
│  │       │  Database     = Implementation (Building)       │      │   │
│  │       │                                                  │      │   │
│  │       └─────────────────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN DATA ARCHITECTURE:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │
│  │  │    DATA     │  │    DATA     │  │    DATA     │             │   │
│  │  │   MODELS    │  │   STORAGE   │  │    FLOW     │             │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘             │   │
│  │                                                                  │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │   │
│  │  │    DATA     │  │    DATA     │  │    DATA     │             │   │
│  │  │ INTEGRATION │  │  SECURITY   │  │  STANDARDS  │             │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep data architecture                                  │
│  • Mengenal Database Management Systems (DBMS)                        │
│  • Memahami perbedaan SQL dan NoSQL                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Database dan DBMS

```
DATABASE DAN DBMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATABASE?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Kumpulan data yang TERORGANISIR dan dapat diakses,           │   │
│  │   dikelola, dan diperbarui secara elektronik"                  │   │
│  │                                                                  │   │
│  │  Karakteristik:                                                 │   │
│  │  • Terstruktur (organized)                                     │   │
│  │  • Persistent (tersimpan permanen)                             │   │
│  │  • Shared (bisa diakses banyak user)                          │   │
│  │  • Managed (dikelola oleh DBMS)                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APA ITU DBMS (Database Management System)?                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Software yang mengelola DATABASE, menyediakan interface     │   │
│  │   untuk create, read, update, delete data"                     │   │
│  │                                                                  │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                                                            │ │   │
│  │  │     USER/APPLICATION                                      │ │   │
│  │  │            │                                               │ │   │
│  │  │            ▼                                               │ │   │
│  │  │    ┌─────────────────────────────────────────────────┐    │ │   │
│  │  │    │                    DBMS                          │    │ │   │
│  │  │    │  ┌─────────────┐  ┌─────────────┐  ┌──────────┐│    │ │   │
│  │  │    │  │Query        │  │Transaction  │  │Security  ││    │ │   │
│  │  │    │  │Processor    │  │Manager      │  │Manager   ││    │ │   │
│  │  │    │  └─────────────┘  └─────────────┘  └──────────┘│    │ │   │
│  │  │    │  ┌─────────────┐  ┌─────────────┐  ┌──────────┐│    │ │   │
│  │  │    │  │Storage      │  │Buffer       │  │Recovery  ││    │ │   │
│  │  │    │  │Manager      │  │Manager      │  │Manager   ││    │ │   │
│  │  │    │  └─────────────┘  └─────────────┘  └──────────┘│    │ │   │
│  │  │    └─────────────────────────────────────────────────┘    │ │   │
│  │  │            │                                               │ │   │
│  │  │            ▼                                               │ │   │
│  │  │    ┌─────────────────────────────────────────────────┐    │ │   │
│  │  │    │              DATABASE (Storage)                  │    │ │   │
│  │  │    └─────────────────────────────────────────────────┘    │ │   │
│  │  │                                                            │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI UTAMA DBMS:                                                     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Fungsi              │ Deskripsi                              │    │
│  │──────────────────────┼────────────────────────────────────────│    │
│  │  Data Definition     │ CREATE table, schema, indexes         │    │
│  │  Data Manipulation   │ INSERT, UPDATE, DELETE, SELECT        │    │
│  │  Data Control        │ GRANT, REVOKE permissions             │    │
│  │  Transaction Control │ COMMIT, ROLLBACK                      │    │
│  │  Concurrency Control │ Handle multiple users simultaneously  │    │
│  │  Recovery            │ Restore data after failure            │    │
│  │  Security            │ Authentication, authorization         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Relational Database

```
RELATIONAL DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU RELATIONAL DATABASE?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Database yang menyimpan data dalam TABEL yang saling        │   │
│  │   berelasi melalui KEY"                                        │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh: Edgar F. Codd (IBM, 1970)                  │   │
│  │  Bahasa query: SQL (Structured Query Language)                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONSEP DASAR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TERMINOLOGY:                                                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Formal Term     │  Informal Term   │  Contoh         │    │   │
│  │  │──────────────────┼──────────────────┼─────────────────│    │   │
│  │  │  Relation        │  Table           │  customers      │    │   │
│  │  │  Tuple           │  Row/Record      │  (1, "John")    │    │   │
│  │  │  Attribute       │  Column/Field    │  name, email    │    │   │
│  │  │  Domain          │  Data Type       │  VARCHAR(100)   │    │   │
│  │  │  Cardinality     │  Number of rows  │  1000 records   │    │   │
│  │  │  Degree          │  Number of cols  │  5 columns      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  CONTOH TABLE:                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │                    CUSTOMERS                            │    │   │
│  │  │  ←───────────── Relation/Table ──────────────→         │    │   │
│  │  │                                                         │    │   │
│  │  │  ┌────────┬──────────┬───────────────────────┐         │    │   │
│  │  │  │   id   │   name   │        email          │ ← Attributes │   │
│  │  │  ├────────┼──────────┼───────────────────────┤         │    │   │
│  │  │  │   1    │  John    │  john@example.com     │ ← Tuple │    │   │
│  │  │  │   2    │  Jane    │  jane@example.com     │         │    │   │
│  │  │  │   3    │  Bob     │  bob@example.com      │         │    │   │
│  │  │  └────────┴──────────┴───────────────────────┘         │    │   │
│  │  │      ↑                                                  │    │   │
│  │  │  Primary Key                                           │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEYS:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PRIMARY KEY (PK)                                            │   │
│  │     • Mengidentifikasi record secara UNIK                      │   │
│  │     • Tidak boleh NULL                                         │   │
│  │     • Satu table = satu primary key                           │   │
│  │     • Contoh: customer_id, order_id                           │   │
│  │                                                                  │   │
│  │  2. FOREIGN KEY (FK)                                            │   │
│  │     • Referensi ke Primary Key table lain                     │   │
│  │     • Menciptakan RELASI antar table                          │   │
│  │     • Menjaga Referential Integrity                           │   │
│  │                                                                  │   │
│  │  3. COMPOSITE KEY                                               │   │
│  │     • Primary key yang terdiri dari 2+ kolom                  │   │
│  │     • Contoh: (order_id, product_id)                          │   │
│  │                                                                  │   │
│  │  4. UNIQUE KEY                                                  │   │
│  │     • Nilai harus unik, tapi bisa NULL                        │   │
│  │     • Banyak unique key per table                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH RELASI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CUSTOMERS                        ORDERS                        │   │
│  │  ┌────────┬─────────┐            ┌────────┬────────────┬─────┐ │   │
│  │  │ id[PK] │  name   │            │ id[PK] │customer_id │total│ │   │
│  │  ├────────┼─────────┤            │        │   [FK]     │     │ │   │
│  │  │   1    │  John   │◄───────────│   101  │     1      │ 500 │ │   │
│  │  │   2    │  Jane   │◄───────────│   102  │     2      │ 750 │ │   │
│  │  │   3    │  Bob    │            │   103  │     1      │ 300 │ │   │
│  │  └────────┴─────────┘            └────────┴────────────┴─────┘ │   │
│  │                                                                  │   │
│  │  Relasi: One Customer → Many Orders (1:N)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. SQL Fundamentals

```
SQL FUNDAMENTALS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SQL?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SQL = Structured Query Language                                │   │
│  │                                                                  │   │
│  │  "Bahasa standar untuk berkomunikasi dengan Relational DBMS"  │   │
│  │                                                                  │   │
│  │  Kategori SQL Commands:                                         │   │
│  │  • DDL (Data Definition Language): CREATE, ALTER, DROP         │   │
│  │  • DML (Data Manipulation Language): SELECT, INSERT, UPDATE   │   │
│  │  • DCL (Data Control Language): GRANT, REVOKE                  │   │
│  │  • TCL (Transaction Control Language): COMMIT, ROLLBACK       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DDL - DATA DEFINITION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- CREATE TABLE                                                │   │
│  │  CREATE TABLE customers (                                       │   │
│  │      id INT PRIMARY KEY AUTO_INCREMENT,                        │   │
│  │      name VARCHAR(100) NOT NULL,                               │   │
│  │      email VARCHAR(100) UNIQUE,                                │   │
│  │      phone VARCHAR(20),                                        │   │
│  │      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP            │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  -- ALTER TABLE                                                 │   │
│  │  ALTER TABLE customers ADD COLUMN address TEXT;                │   │
│  │                                                                  │   │
│  │  -- DROP TABLE                                                  │   │
│  │  DROP TABLE customers;                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DML - CRUD OPERATIONS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- CREATE (INSERT)                                             │   │
│  │  INSERT INTO customers (name, email, phone)                    │   │
│  │  VALUES ('John Doe', 'john@example.com', '08123456789');       │   │
│  │                                                                  │   │
│  │  -- READ (SELECT)                                               │   │
│  │  SELECT * FROM customers;                                       │   │
│  │  SELECT name, email FROM customers WHERE id = 1;               │   │
│  │  SELECT * FROM customers ORDER BY name ASC;                    │   │
│  │  SELECT * FROM customers LIMIT 10;                             │   │
│  │                                                                  │   │
│  │  -- UPDATE                                                      │   │
│  │  UPDATE customers                                               │   │
│  │  SET phone = '08987654321'                                     │   │
│  │  WHERE id = 1;                                                  │   │
│  │                                                                  │   │
│  │  -- DELETE                                                      │   │
│  │  DELETE FROM customers WHERE id = 1;                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHERE CLAUSE OPERATORS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Comparison                                                  │   │
│  │  SELECT * FROM products WHERE price > 100;                     │   │
│  │  SELECT * FROM products WHERE price BETWEEN 100 AND 500;       │   │
│  │                                                                  │   │
│  │  -- Pattern Matching                                            │   │
│  │  SELECT * FROM customers WHERE name LIKE 'John%';              │   │
│  │  SELECT * FROM customers WHERE name LIKE '%Doe';               │   │
│  │                                                                  │   │
│  │  -- NULL Check                                                  │   │
│  │  SELECT * FROM customers WHERE phone IS NULL;                  │   │
│  │  SELECT * FROM customers WHERE phone IS NOT NULL;              │   │
│  │                                                                  │   │
│  │  -- IN Operator                                                 │   │
│  │  SELECT * FROM products WHERE category IN ('Electronics',      │   │
│  │                                              'Books');          │   │
│  │                                                                  │   │
│  │  -- AND/OR                                                      │   │
│  │  SELECT * FROM products                                         │   │
│  │  WHERE price > 100 AND stock > 0;                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. SQL Joins

```
SQL JOINS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU JOIN?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menggabungkan data dari 2 atau lebih tabel berdasarkan      │   │
│  │   kolom yang berelasi"                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS-JENIS JOIN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INNER JOIN                                                  │   │
│  │     ┌─────────────────────────────────────────────────────┐    │   │
│  │     │                                                      │    │   │
│  │     │       ┌─────┐     ┌─────┐                           │    │   │
│  │     │       │  A  │█████│  B  │    ← Hanya yang cocok    │    │   │
│  │     │       └─────┘     └─────┘                           │    │   │
│  │     │                                                      │    │   │
│  │     │  SELECT * FROM customers c                          │    │   │
│  │     │  INNER JOIN orders o ON c.id = o.customer_id;       │    │   │
│  │     │                                                      │    │   │
│  │     └─────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  2. LEFT JOIN (LEFT OUTER JOIN)                                 │   │
│  │     ┌─────────────────────────────────────────────────────┐    │   │
│  │     │                                                      │    │   │
│  │     │       ┌─────┐     ┌─────┐                           │    │   │
│  │     │       │█████│█████│     │    ← Semua dari A        │    │   │
│  │     │       └─────┘     └─────┘                           │    │   │
│  │     │                                                      │    │   │
│  │     │  SELECT * FROM customers c                          │    │   │
│  │     │  LEFT JOIN orders o ON c.id = o.customer_id;        │    │   │
│  │     │                                                      │    │   │
│  │     │  -- Customers tanpa order juga muncul (order=NULL)  │    │   │
│  │     └─────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  3. RIGHT JOIN (RIGHT OUTER JOIN)                               │   │
│  │     ┌─────────────────────────────────────────────────────┐    │   │
│  │     │                                                      │    │   │
│  │     │       ┌─────┐     ┌─────┐                           │    │   │
│  │     │       │     │█████│█████│    ← Semua dari B        │    │   │
│  │     │       └─────┘     └─────┘                           │    │   │
│  │     │                                                      │    │   │
│  │     │  SELECT * FROM customers c                          │    │   │
│  │     │  RIGHT JOIN orders o ON c.id = o.customer_id;       │    │   │
│  │     │                                                      │    │   │
│  │     └─────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  4. FULL OUTER JOIN                                             │   │
│  │     ┌─────────────────────────────────────────────────────┐    │   │
│  │     │                                                      │    │   │
│  │     │       ┌─────┐     ┌─────┐                           │    │   │
│  │     │       │█████│█████│█████│    ← Semua dari A dan B  │    │   │
│  │     │       └─────┘     └─────┘                           │    │   │
│  │     │                                                      │    │   │
│  │     │  SELECT * FROM customers c                          │    │   │
│  │     │  FULL OUTER JOIN orders o ON c.id = o.customer_id;  │    │   │
│  │     │                                                      │    │   │
│  │     └─────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH JOIN QUERY:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Get customer name with their orders                        │   │
│  │  SELECT c.name, o.id AS order_id, o.total                     │   │
│  │  FROM customers c                                               │   │
│  │  INNER JOIN orders o ON c.id = o.customer_id;                  │   │
│  │                                                                  │   │
│  │  -- Get product details with category name                     │   │
│  │  SELECT p.name, p.price, cat.name AS category                  │   │
│  │  FROM products p                                                │   │
│  │  LEFT JOIN categories cat ON p.category_id = cat.id;          │   │
│  │                                                                  │   │
│  │  -- Multiple joins                                              │   │
│  │  SELECT c.name, o.id, p.name AS product                        │   │
│  │  FROM customers c                                               │   │
│  │  INNER JOIN orders o ON c.id = o.customer_id                   │   │
│  │  INNER JOIN order_items oi ON o.id = oi.order_id               │   │
│  │  INNER JOIN products p ON oi.product_id = p.id;                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Aggregate Functions

```
AGGREGATE FUNCTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI AGGREGATE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Fungsi yang beroperasi pada SEKUMPULAN nilai dan            │   │
│  │   mengembalikan SATU nilai tunggal"                            │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Function  │  Deskripsi           │  Contoh            │    │   │
│  │  │────────────┼──────────────────────┼────────────────────│    │   │
│  │  │  COUNT()   │  Jumlah rows         │  COUNT(*)          │    │   │
│  │  │  SUM()     │  Jumlah total        │  SUM(price)        │    │   │
│  │  │  AVG()     │  Rata-rata           │  AVG(price)        │    │   │
│  │  │  MIN()     │  Nilai minimum       │  MIN(price)        │    │   │
│  │  │  MAX()     │  Nilai maximum       │  MAX(price)        │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PENGGUNAAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Count total customers                                       │   │
│  │  SELECT COUNT(*) AS total_customers FROM customers;            │   │
│  │                                                                  │   │
│  │  -- Sum of all order totals                                     │   │
│  │  SELECT SUM(total) AS revenue FROM orders;                     │   │
│  │                                                                  │   │
│  │  -- Average product price                                       │   │
│  │  SELECT AVG(price) AS avg_price FROM products;                 │   │
│  │                                                                  │   │
│  │  -- Min and Max price                                           │   │
│  │  SELECT MIN(price) AS cheapest,                                │   │
│  │         MAX(price) AS expensive                                 │   │
│  │  FROM products;                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GROUP BY:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Mengelompokkan data berdasarkan satu atau lebih kolom"      │   │
│  │                                                                  │   │
│  │  -- Sales per category                                          │   │
│  │  SELECT category, SUM(price) AS total_sales                    │   │
│  │  FROM products                                                  │   │
│  │  GROUP BY category;                                             │   │
│  │                                                                  │   │
│  │  -- Order count per customer                                    │   │
│  │  SELECT customer_id, COUNT(*) AS order_count                   │   │
│  │  FROM orders                                                    │   │
│  │  GROUP BY customer_id;                                          │   │
│  │                                                                  │   │
│  │  -- Monthly revenue                                             │   │
│  │  SELECT DATE_FORMAT(created_at, '%Y-%m') AS month,             │   │
│  │         SUM(total) AS revenue                                   │   │
│  │  FROM orders                                                    │   │
│  │  GROUP BY DATE_FORMAT(created_at, '%Y-%m');                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HAVING:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Filter GROUP setelah aggregation (WHERE sebelum aggregation)"│   │
│  │                                                                  │   │
│  │  -- Categories with more than 10 products                      │   │
│  │  SELECT category, COUNT(*) AS product_count                    │   │
│  │  FROM products                                                  │   │
│  │  GROUP BY category                                              │   │
│  │  HAVING COUNT(*) > 10;                                          │   │
│  │                                                                  │   │
│  │  -- Customers with total purchases > 1 million                 │   │
│  │  SELECT customer_id, SUM(total) AS total_purchases             │   │
│  │  FROM orders                                                    │   │
│  │  GROUP BY customer_id                                           │   │
│  │  HAVING SUM(total) > 1000000;                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. NoSQL Database

```
NoSQL DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU NoSQL?                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  NoSQL = "Not Only SQL"                                         │   │
│  │                                                                  │   │
│  │  "Database yang TIDAK menggunakan model relasional tradisional"│   │
│  │                                                                  │   │
│  │  Mengapa NoSQL?                                                 │   │
│  │  • Big Data (Volume, Velocity, Variety)                        │   │
│  │  • Scalability horizontal                                       │   │
│  │  • Flexible schema                                              │   │
│  │  • High performance untuk certain use cases                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS NoSQL DATABASE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DOCUMENT STORE                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data disimpan sebagai documents (JSON/BSON)         │ │   │
│  │     │ • Flexible schema                                      │ │   │
│  │     │ • Contoh: MongoDB, CouchDB                            │ │   │
│  │     │                                                        │ │   │
│  │     │  {                                                     │ │   │
│  │     │    "_id": "user123",                                  │ │   │
│  │     │    "name": "John Doe",                                │ │   │
│  │     │    "orders": [                                        │ │   │
│  │     │      {"id": 101, "total": 500},                      │ │   │
│  │     │      {"id": 102, "total": 750}                       │ │   │
│  │     │    ]                                                  │ │   │
│  │     │  }                                                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. KEY-VALUE STORE                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data sebagai pasangan key-value                     │ │   │
│  │     │ • Sangat cepat untuk simple lookups                   │ │   │
│  │     │ • Contoh: Redis, DynamoDB, Memcached                  │ │   │
│  │     │                                                        │ │   │
│  │     │  Key           │  Value                               │ │   │
│  │     │  user:123      │  {"name": "John", "email": "..."}   │ │   │
│  │     │  session:abc   │  "user_id=123"                      │ │   │
│  │     │  counter:views │  10542                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. COLUMN-FAMILY STORE                                         │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Wide-column store                                   │ │   │
│  │     │ • Optimized untuk query column tertentu               │ │   │
│  │     │ • Contoh: Cassandra, HBase, Bigtable                  │ │   │
│  │     │                                                        │ │   │
│  │     │  Row Key  │ Column Family: Profile  │ CF: Activity   │ │   │
│  │     │  user123  │ name: John, age: 30     │ lastLogin: ... │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. GRAPH DATABASE                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data sebagai nodes dan edges (relationships)        │ │   │
│  │     │ • Optimal untuk connected data                        │ │   │
│  │     │ • Contoh: Neo4j, Amazon Neptune                       │ │   │
│  │     │                                                        │ │   │
│  │     │     (John)──[FRIENDS]──>(Jane)                       │ │   │
│  │     │        │                   │                          │ │   │
│  │     │    [LIKES]            [WORKS_AT]                     │ │   │
│  │     │        ▼                   ▼                          │ │   │
│  │     │    (Product X)        (Company Y)                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. SQL vs NoSQL

```
SQL vs NoSQL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek          │  SQL (Relational)  │  NoSQL                 │    │
│  │─────────────────┼────────────────────┼────────────────────────│    │
│  │  Data Model     │  Tables/Rows       │  Varies (doc, KV, etc) │    │
│  │  Schema         │  Fixed, predefined │  Flexible, dynamic     │    │
│  │  Scaling        │  Vertical          │  Horizontal            │    │
│  │  ACID           │  Yes               │  BASE (most)           │    │
│  │  Joins          │  Supported         │  Not typical           │    │
│  │  Query          │  SQL               │  Varies                │    │
│  │  Transactions   │  Strong            │  Limited               │    │
│  │  Use Case       │  Complex queries,  │  Big data, unstructured│    │
│  │                 │  consistency       │  scalability           │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ACID vs BASE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ACID (SQL):                      BASE (NoSQL):                 │   │
│  │  • Atomicity                      • Basically Available        │   │
│  │  • Consistency                    • Soft state                 │   │
│  │  • Isolation                      • Eventually consistent      │   │
│  │  • Durability                                                   │   │
│  │                                                                  │   │
│  │  Strong consistency               Availability over consistency │   │
│  │  (all or nothing)                 (eventual sync)               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN MENGGUNAKAN?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  GUNAKAN SQL KETIKA:                                            │   │
│  │  ✓ Data terstruktur dengan relasi jelas                       │   │
│  │  ✓ Butuh ACID transactions (banking, e-commerce)              │   │
│  │  ✓ Complex queries dengan JOINs                                │   │
│  │  ✓ Data integrity sangat penting                              │   │
│  │                                                                  │   │
│  │  GUNAKAN NoSQL KETIKA:                                          │   │
│  │  ✓ Data tidak terstruktur atau semi-structured                │   │
│  │  ✓ Need horizontal scaling (big data)                         │   │
│  │  ✓ High velocity data (IoT, logs)                             │   │
│  │  ✓ Flexible schema needed                                      │   │
│  │  ✓ Geographic distribution                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POPULAR DATABASES:                                                     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  SQL                    │  NoSQL                              │    │
│  │────────────────────────┼──────────────────────────────────────│    │
│  │  • MySQL               │  • MongoDB (Document)               │    │
│  │  • PostgreSQL          │  • Redis (Key-Value)                │    │
│  │  • Oracle              │  • Cassandra (Column)               │    │
│  │  • SQL Server          │  • Neo4j (Graph)                    │    │
│  │  • MariaDB             │  • DynamoDB (Key-Value)             │    │
│  │  • SQLite              │  • Elasticsearch (Document)         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. DBMS Populer

```
DBMS POPULER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RELATIONAL DBMS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MySQL                                                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Open-source, paling populer                             ││   │
│  │  │ • Digunakan: WordPress, Facebook, Twitter                 ││   │
│  │  │ • Kelebihan: Easy to use, large community                ││   │
│  │  │ • Kekurangan: Limited for very complex queries            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  PostgreSQL                                                     │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Advanced open-source, "most advanced"                   ││   │
│  │  │ • Digunakan: Instagram, Spotify, Netflix                  ││   │
│  │  │ • Kelebihan: Extensible, JSON support, complex queries   ││   │
│  │  │ • Kekurangan: Steeper learning curve                     ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Oracle                                                         │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Enterprise-grade, commercial                            ││   │
│  │  │ • Digunakan: Banks, large enterprises                    ││   │
│  │  │ • Kelebihan: Robust, feature-rich, support               ││   │
│  │  │ • Kekurangan: Expensive licensing                        ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  SQL Server                                                     │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Microsoft's RDBMS                                       ││   │
│  │  │ • Digunakan: Enterprise Microsoft stack                  ││   │
│  │  │ • Kelebihan: Integration with .NET, Azure                ││   │
│  │  │ • Kekurangan: Windows-centric (historically)             ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  SQLite                                                         │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Embedded, serverless                                    ││   │
│  │  │ • Digunakan: Mobile apps, browsers, small apps            ││   │
│  │  │ • Kelebihan: Zero configuration, portable                ││   │
│  │  │ • Kekurangan: Not for concurrent writes                  ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NoSQL DATABASES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MongoDB (Document)                                             │   │
│  │  • Most popular NoSQL, JSON documents                          │   │
│  │  • Use case: Content management, catalogs                      │   │
│  │                                                                  │   │
│  │  Redis (Key-Value)                                              │   │
│  │  • In-memory, extremely fast                                   │   │
│  │  • Use case: Caching, session, real-time                      │   │
│  │                                                                  │   │
│  │  Cassandra (Column)                                             │   │
│  │  • Distributed, high availability                              │   │
│  │  • Use case: IoT, time-series, logs                           │   │
│  │                                                                  │   │
│  │  Neo4j (Graph)                                                  │   │
│  │  • Graph relationships                                         │   │
│  │  • Use case: Social networks, recommendations                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA ARCHITECTURE:                                                     │
│  • Blueprint struktur data organisasi                                 │
│  • Mencakup models, storage, flow, integration                        │
│                                                                         │
│  DATABASE & DBMS:                                                       │
│  • Database: Kumpulan data terorganisir                               │
│  • DBMS: Software untuk mengelola database                            │
│  • Fungsi: DDL, DML, DCL, TCL                                         │
│                                                                         │
│  RELATIONAL DATABASE:                                                   │
│  • Data dalam tabel yang berelasi via keys                           │
│  • Primary Key (PK), Foreign Key (FK)                                 │
│  • Query language: SQL                                                 │
│                                                                         │
│  SQL BASICS:                                                            │
│  • CREATE, INSERT, SELECT, UPDATE, DELETE                             │
│  • JOINs: INNER, LEFT, RIGHT, FULL                                    │
│  • Aggregate: COUNT, SUM, AVG, MIN, MAX                               │
│  • GROUP BY + HAVING                                                   │
│                                                                         │
│  NoSQL TYPES:                                                           │
│  • Document: MongoDB                                                   │
│  • Key-Value: Redis                                                    │
│  • Column-Family: Cassandra                                           │
│  • Graph: Neo4j                                                        │
│                                                                         │
│  SQL vs NoSQL:                                                          │
│  • SQL: Structured, ACID, complex queries                             │
│  • NoSQL: Flexible, scalable, eventually consistent                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan antara Database dan DBMS!
   Berikan contoh masing-masing!

2. Apa perbedaan Primary Key dan Foreign Key?
   Berikan contoh dengan 2 tabel yang berelasi!

3. Tulis SQL query untuk:
   a. Membuat tabel "products" dengan kolom: id, name, price, category_id
   b. Menampilkan semua produk dengan harga > 100000
   c. Menghitung jumlah produk per kategori

4. Jelaskan 4 jenis JOIN dengan contoh visual!

5. Apa perbedaan ACID dan BASE?
   Kapan masing-masing digunakan?

6. Sebutkan 4 jenis NoSQL database dan karakteristik masing-masing!

7. Kapan sebaiknya menggunakan SQL dan kapan NoSQL?
   Berikan contoh use case!

8. Bandingkan MySQL vs PostgreSQL!
   Kapan menggunakan masing-masing?
```

---

## 12. Referensi

1. Elmasri, R. & Navathe, S. - Fundamentals of Database Systems
2. Silberschatz, A. et al. - Database System Concepts
3. Coronel, C. & Morris, S. - Database Systems: Design, Implementation, & Management
4. MongoDB Documentation
5. PostgreSQL Documentation

---

## 13. Topik Selanjutnya

**Data Modeling**
- Conceptual, Logical, Physical Model
- Entity-Relationship Diagram (ERD)
- Normalization
