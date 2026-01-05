# SQL Advanced
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** SQL, subquery, views, stored procedure, index, transactions, triggers

---

## 1. Pendahuluan

```
SQL ADVANCED

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MATERI SQL LANJUTAN:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │  BASIC SQL           │  ADVANCED SQL                   │    │   │
│  │  │──────────────────────┼──────────────────────────────────│    │   │
│  │  │  SELECT, INSERT      │  Subqueries                     │    │   │
│  │  │  UPDATE, DELETE      │  Views                          │    │   │
│  │  │  WHERE, ORDER BY     │  Stored Procedures              │    │   │
│  │  │  JOIN                │  Triggers                       │    │   │
│  │  │  GROUP BY            │  Indexes                        │    │   │
│  │  │                      │  Transactions                   │    │   │
│  │  │                      │  Window Functions               │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Menguasai subqueries dan views                                     │
│  • Memahami stored procedures dan triggers                            │
│  • Menerapkan indexing untuk optimasi                                 │
│  • Mengelola transactions dengan ACID                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Subqueries

```
SUBQUERIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SUBQUERY?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Query di dalam query lain (nested query)"                    │   │
│  │                                                                  │   │
│  │  SELECT * FROM products                                         │   │
│  │  WHERE price > (SELECT AVG(price) FROM products);              │   │
│  │                ───────────────────────────────                  │   │
│  │                      ↑ Subquery                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS SUBQUERY:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SCALAR SUBQUERY (Return single value)                      │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  SELECT name, price,                                     │  │   │
│  │  │      (SELECT AVG(price) FROM products) AS avg_price      │  │   │
│  │  │  FROM products;                                          │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  2. ROW SUBQUERY (Return single row)                           │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  SELECT * FROM products                                  │  │   │
│  │  │  WHERE (category_id, price) =                           │  │   │
│  │  │      (SELECT category_id, MAX(price)                    │  │   │
│  │  │       FROM products GROUP BY category_id LIMIT 1);      │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  3. TABLE SUBQUERY (Return multiple rows)                      │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  SELECT * FROM customers                                 │  │   │
│  │  │  WHERE id IN (SELECT customer_id FROM orders             │  │   │
│  │  │               WHERE total > 1000000);                    │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  4. CORRELATED SUBQUERY (Depends on outer query)               │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  SELECT p1.* FROM products p1                            │  │   │
│  │  │  WHERE price > (SELECT AVG(price) FROM products p2       │  │   │
│  │  │                 WHERE p2.category_id = p1.category_id);  │  │   │
│  │  │  -- Produk dengan harga di atas rata-rata kategorinya   │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXISTS vs IN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- IN: Check if value is in result set                        │   │
│  │  SELECT * FROM customers                                        │   │
│  │  WHERE id IN (SELECT customer_id FROM orders);                 │   │
│  │                                                                  │   │
│  │  -- EXISTS: Check if subquery returns any rows                 │   │
│  │  SELECT * FROM customers c                                      │   │
│  │  WHERE EXISTS (SELECT 1 FROM orders o                          │   │
│  │                WHERE o.customer_id = c.id);                    │   │
│  │                                                                  │   │
│  │  EXISTS lebih efisien untuk large datasets                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Views

```
VIEWS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU VIEW?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Virtual table berdasarkan hasil SELECT query"                │   │
│  │                                                                  │   │
│  │  View = Saved Query (tidak menyimpan data, hanya definisi)    │   │
│  │                                                                  │   │
│  │  Keuntungan:                                                    │   │
│  │  ✓ Simplify complex queries                                   │   │
│  │  ✓ Security (hide columns)                                    │   │
│  │  ✓ Abstraction layer                                          │   │
│  │  ✓ Reusability                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- CREATE VIEW                                                 │   │
│  │  CREATE VIEW customer_orders AS                                │   │
│  │  SELECT c.id, c.name, COUNT(o.id) AS order_count,             │   │
│  │         SUM(o.total) AS total_spent                            │   │
│  │  FROM customers c                                               │   │
│  │  LEFT JOIN orders o ON c.id = o.customer_id                    │   │
│  │  GROUP BY c.id, c.name;                                        │   │
│  │                                                                  │   │
│  │  -- USE VIEW (seperti table biasa)                             │   │
│  │  SELECT * FROM customer_orders WHERE total_spent > 1000000;   │   │
│  │                                                                  │   │
│  │  -- UPDATE VIEW                                                 │   │
│  │  CREATE OR REPLACE VIEW customer_orders AS ...                 │   │
│  │                                                                  │   │
│  │  -- DROP VIEW                                                   │   │
│  │  DROP VIEW customer_orders;                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH USE CASE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- View untuk reporting (hide complexity)                     │   │
│  │  CREATE VIEW monthly_sales AS                                  │   │
│  │  SELECT DATE_FORMAT(created_at, '%Y-%m') AS month,            │   │
│  │         COUNT(*) AS total_orders,                              │   │
│  │         SUM(total) AS revenue                                  │   │
│  │  FROM orders                                                    │   │
│  │  GROUP BY DATE_FORMAT(created_at, '%Y-%m');                   │   │
│  │                                                                  │   │
│  │  -- View untuk security (hide sensitive data)                  │   │
│  │  CREATE VIEW public_employees AS                               │   │
│  │  SELECT id, name, department, hire_date                       │   │
│  │  FROM employees;  -- salary not included                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Stored Procedures

```
STORED PROCEDURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU STORED PROCEDURE?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Kumpulan SQL statements yang disimpan di database dan        │   │
│  │   dapat dieksekusi berulang dengan satu pemanggilan"           │   │
│  │                                                                  │   │
│  │  Keuntungan:                                                    │   │
│  │  ✓ Reusability                                                 │   │
│  │  ✓ Reduced network traffic                                    │   │
│  │  ✓ Security (GRANT EXECUTE)                                   │   │
│  │  ✓ Centralized business logic                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX (MySQL):                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- CREATE PROCEDURE                                            │   │
│  │  DELIMITER //                                                   │   │
│  │  CREATE PROCEDURE GetCustomerOrders(IN cust_id INT)            │   │
│  │  BEGIN                                                          │   │
│  │      SELECT * FROM orders WHERE customer_id = cust_id;         │   │
│  │  END //                                                         │   │
│  │  DELIMITER ;                                                    │   │
│  │                                                                  │   │
│  │  -- CALL PROCEDURE                                              │   │
│  │  CALL GetCustomerOrders(1);                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROCEDURE DENGAN OUTPUT:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DELIMITER //                                                   │   │
│  │  CREATE PROCEDURE GetOrderTotal(                               │   │
│  │      IN order_id INT,                                          │   │
│  │      OUT total DECIMAL(10,2)                                   │   │
│  │  )                                                              │   │
│  │  BEGIN                                                          │   │
│  │      SELECT SUM(price * quantity)                              │   │
│  │      INTO total                                                 │   │
│  │      FROM order_items                                           │   │
│  │      WHERE order_id = order_id;                                │   │
│  │  END //                                                         │   │
│  │  DELIMITER ;                                                    │   │
│  │                                                                  │   │
│  │  -- Call dengan output                                          │   │
│  │  CALL GetOrderTotal(101, @total);                              │   │
│  │  SELECT @total;                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROCEDURE DENGAN LOGIC:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DELIMITER //                                                   │   │
│  │  CREATE PROCEDURE UpdateStock(                                 │   │
│  │      IN p_product_id INT,                                      │   │
│  │      IN p_quantity INT                                         │   │
│  │  )                                                              │   │
│  │  BEGIN                                                          │   │
│  │      DECLARE current_stock INT;                                │   │
│  │                                                                  │   │
│  │      SELECT stock INTO current_stock                           │   │
│  │      FROM products WHERE id = p_product_id;                    │   │
│  │                                                                  │   │
│  │      IF current_stock >= p_quantity THEN                       │   │
│  │          UPDATE products                                        │   │
│  │          SET stock = stock - p_quantity                        │   │
│  │          WHERE id = p_product_id;                              │   │
│  │      ELSE                                                       │   │
│  │          SIGNAL SQLSTATE '45000'                               │   │
│  │          SET MESSAGE_TEXT = 'Insufficient stock';              │   │
│  │      END IF;                                                    │   │
│  │  END //                                                         │   │
│  │  DELIMITER ;                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Triggers

```
TRIGGERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TRIGGER?                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Stored procedure yang dieksekusi OTOMATIS saat event         │   │
│  │   tertentu terjadi (INSERT, UPDATE, DELETE)"                   │   │
│  │                                                                  │   │
│  │  ┌────────────┐      ┌─────────┐      ┌────────────┐           │   │
│  │  │   EVENT    │ ───► │ TRIGGER │ ───► │   ACTION   │           │   │
│  │  │ (INSERT)   │      │         │      │ (Auto Log) │           │   │
│  │  └────────────┘      └─────────┘      └────────────┘           │   │
│  │                                                                  │   │
│  │  Timing: BEFORE atau AFTER event                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- AFTER INSERT Trigger (Audit Log)                           │   │
│  │  DELIMITER //                                                   │   │
│  │  CREATE TRIGGER after_order_insert                             │   │
│  │  AFTER INSERT ON orders                                         │   │
│  │  FOR EACH ROW                                                   │   │
│  │  BEGIN                                                          │   │
│  │      INSERT INTO order_logs (order_id, action, created_at)    │   │
│  │      VALUES (NEW.id, 'INSERT', NOW());                         │   │
│  │  END //                                                         │   │
│  │  DELIMITER ;                                                    │   │
│  │                                                                  │   │
│  │  -- BEFORE UPDATE Trigger (Validation)                         │   │
│  │  DELIMITER //                                                   │   │
│  │  CREATE TRIGGER before_product_update                          │   │
│  │  BEFORE UPDATE ON products                                      │   │
│  │  FOR EACH ROW                                                   │   │
│  │  BEGIN                                                          │   │
│  │      IF NEW.price < 0 THEN                                     │   │
│  │          SIGNAL SQLSTATE '45000'                               │   │
│  │          SET MESSAGE_TEXT = 'Price cannot be negative';       │   │
│  │      END IF;                                                    │   │
│  │      SET NEW.updated_at = NOW();                               │   │
│  │  END //                                                         │   │
│  │  DELIMITER ;                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NEW vs OLD:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Event   │ NEW            │ OLD                               │    │
│  │──────────┼────────────────┼───────────────────────────────────│    │
│  │ INSERT   │ Available      │ Not available                    │    │
│  │ UPDATE   │ Available      │ Available                        │    │
│  │ DELETE   │ Not available  │ Available                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Indexes

```
INDEXES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU INDEX?                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Struktur data yang mempercepat pencarian data"              │   │
│  │                                                                  │   │
│  │  Analogi: Index buku → langsung ke halaman yang dicari        │   │
│  │                                                                  │   │
│  │  TANPA INDEX:  O(n) - Full Table Scan                         │   │
│  │  DENGAN INDEX: O(log n) - B-Tree lookup                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS INDEX:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PRIMARY INDEX                                               │   │
│  │     CREATE TABLE users (id INT PRIMARY KEY);                   │   │
│  │                                                                  │   │
│  │  2. UNIQUE INDEX                                                │   │
│  │     CREATE UNIQUE INDEX idx_email ON users(email);             │   │
│  │                                                                  │   │
│  │  3. COMPOSITE INDEX (Multiple columns)                         │   │
│  │     CREATE INDEX idx_name_city ON users(name, city);           │   │
│  │                                                                  │   │
│  │  4. FULL-TEXT INDEX (Text search)                              │   │
│  │     CREATE FULLTEXT INDEX idx_content ON articles(content);    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN MENGGUNAKAN INDEX:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ GUNAKAN INDEX pada:                                         │   │
│  │    • Kolom dalam WHERE clause yang sering diquery             │   │
│  │    • Kolom dalam JOIN conditions                              │   │
│  │    • Kolom dalam ORDER BY                                     │   │
│  │    • Foreign Keys                                              │   │
│  │                                                                  │   │
│  │  ✗ HINDARI INDEX pada:                                         │   │
│  │    • Tabel kecil (full scan lebih cepat)                      │   │
│  │    • Kolom dengan banyak NULL                                 │   │
│  │    • Kolom yang sering di-UPDATE                              │   │
│  │    • Kolom dengan low cardinality (sedikit unique values)     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXPLAIN QUERY:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Check if index is used                                     │   │
│  │  EXPLAIN SELECT * FROM users WHERE email = 'test@test.com';    │   │
│  │                                                                  │   │
│  │  -- Output shows: type, possible_keys, key, rows examined     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Transactions

```
TRANSACTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TRANSACTION?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Serangkaian operasi yang dieksekusi sebagai SATU UNIT       │   │
│  │   (all or nothing)"                                             │   │
│  │                                                                  │   │
│  │  Contoh: Transfer uang                                          │   │
│  │  1. Kurangi saldo pengirim                                     │   │
│  │  2. Tambah saldo penerima                                      │   │
│  │  → Kedua operasi HARUS sukses atau KEDUANYA dibatalkan        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ACID PROPERTIES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  A - ATOMICITY                                                  │   │
│  │      All or nothing (semua sukses atau rollback)               │   │
│  │                                                                  │   │
│  │  C - CONSISTENCY                                                │   │
│  │      Database tetap valid sebelum dan sesudah transaction      │   │
│  │                                                                  │   │
│  │  I - ISOLATION                                                  │   │
│  │      Transaction tidak terpengaruh transaction lain            │   │
│  │                                                                  │   │
│  │  D - DURABILITY                                                 │   │
│  │      Committed data tersimpan permanen                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Start transaction                                           │   │
│  │  START TRANSACTION;                                             │   │
│  │                                                                  │   │
│  │  -- Transfer money                                              │   │
│  │  UPDATE accounts SET balance = balance - 1000000               │   │
│  │  WHERE id = 1;                                                  │   │
│  │                                                                  │   │
│  │  UPDATE accounts SET balance = balance + 1000000               │   │
│  │  WHERE id = 2;                                                  │   │
│  │                                                                  │   │
│  │  -- If all OK, commit                                           │   │
│  │  COMMIT;                                                        │   │
│  │                                                                  │   │
│  │  -- If error, rollback                                          │   │
│  │  ROLLBACK;                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Window Functions

```
WINDOW FUNCTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU WINDOW FUNCTION?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Fungsi yang beroperasi pada SUBSET rows (window) terkait    │   │
│  │   dengan current row, TANPA menggabungkan rows"                │   │
│  │                                                                  │   │
│  │  Aggregate: Menggabungkan rows → 1 result                     │   │
│  │  Window: Calculate per row, keep all rows                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON WINDOW FUNCTIONS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- ROW_NUMBER: Nomor urut unik                                │   │
│  │  SELECT name, price,                                            │   │
│  │         ROW_NUMBER() OVER (ORDER BY price DESC) AS rank        │   │
│  │  FROM products;                                                 │   │
│  │                                                                  │   │
│  │  -- RANK: Ranking dengan gaps                                  │   │
│  │  SELECT name, score,                                            │   │
│  │         RANK() OVER (ORDER BY score DESC) AS rank              │   │
│  │  FROM students;                                                 │   │
│  │  -- 1, 2, 2, 4 (skip 3)                                        │   │
│  │                                                                  │   │
│  │  -- DENSE_RANK: Ranking tanpa gaps                             │   │
│  │  SELECT name, score,                                            │   │
│  │         DENSE_RANK() OVER (ORDER BY score DESC) AS rank        │   │
│  │  FROM students;                                                 │   │
│  │  -- 1, 2, 2, 3 (no skip)                                       │   │
│  │                                                                  │   │
│  │  -- Running total dengan SUM                                   │   │
│  │  SELECT order_date, total,                                      │   │
│  │         SUM(total) OVER (ORDER BY order_date) AS running_total │   │
│  │  FROM orders;                                                   │   │
│  │                                                                  │   │
│  │  -- PARTITION BY (per group)                                    │   │
│  │  SELECT category, name, price,                                  │   │
│  │         RANK() OVER (PARTITION BY category                     │   │
│  │                      ORDER BY price DESC) AS rank_in_category  │   │
│  │  FROM products;                                                 │   │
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
│  SUBQUERIES:                                                            │
│  • Nested query dalam query lain                                      │
│  • Types: Scalar, Row, Table, Correlated                              │
│  • EXISTS lebih efisien dari IN untuk large datasets                 │
│                                                                         │
│  VIEWS:                                                                 │
│  • Virtual table dari saved query                                     │
│  • Simplify, security, abstraction                                    │
│                                                                         │
│  STORED PROCEDURES:                                                     │
│  • Reusable SQL code blocks                                           │
│  • Parameters: IN, OUT, INOUT                                         │
│                                                                         │
│  TRIGGERS:                                                              │
│  • Auto-executed on INSERT/UPDATE/DELETE                             │
│  • BEFORE atau AFTER event                                            │
│  • NEW (new values), OLD (old values)                                │
│                                                                         │
│  INDEXES:                                                               │
│  • Speed up queries (O(n) → O(log n))                                │
│  • Use on WHERE, JOIN, ORDER BY columns                              │
│                                                                         │
│  TRANSACTIONS:                                                          │
│  • ACID: Atomicity, Consistency, Isolation, Durability               │
│  • COMMIT (save) atau ROLLBACK (undo)                                │
│                                                                         │
│  WINDOW FUNCTIONS:                                                      │
│  • ROW_NUMBER, RANK, DENSE_RANK, SUM OVER                            │
│  • PARTITION BY untuk grouping                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Tulis subquery untuk mencari produk dengan harga di atas rata-rata!

2. Buat VIEW "active_customers" untuk customer dengan order dalam 30 hari!

3. Buat stored procedure untuk menghitung total penjualan per bulan!

4. Buat trigger untuk mencatat perubahan harga produk ke tabel log!

5. Jelaskan kapan sebaiknya membuat index dan kapan tidak!

6. Tulis transaction untuk proses checkout (update stock, create order)!

7. Gunakan window function untuk ranking produk per kategori berdasarkan harga!
```

---

## 11. Referensi

1. MySQL Documentation - mysql.com
2. PostgreSQL Documentation - postgresql.org
3. SQL Performance Explained - Markus Winand
4. High Performance MySQL - Baron Schwartz

---

## 12. Topik Selanjutnya

**Data Integration (ETL)**
- Extract, Transform, Load
- Data Pipeline
- Data Integration Tools
