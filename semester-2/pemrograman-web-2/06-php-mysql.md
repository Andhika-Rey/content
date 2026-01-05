# Koneksi PHP-MySQL (CRUD)
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** PHP, MySQL, PDO, MySQLi, CRUD, prepared statement, database connection

---

## 1. Pendahuluan

```
PHP + MySQL = DYNAMIC WEB APPLICATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALUR WEBSITE DINAMIS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Browser                 PHP                   MySQL           │   │
│  │      │                     │                      │             │   │
│  │      │  1. Request         │                      │             │   │
│  │      │ ──────────────────→ │                      │             │   │
│  │      │                     │  2. Query            │             │   │
│  │      │                     │ ───────────────────→ │             │   │
│  │      │                     │                      │             │   │
│  │      │                     │  3. Result           │             │   │
│  │      │                     │ ←─────────────────── │             │   │
│  │      │                     │                      │             │   │
│  │      │  4. HTML Response   │                      │             │   │
│  │      │ ←────────────────── │                      │             │   │
│  │      │                     │                      │             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METODE KONEKSI PHP-MySQL:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MySQLi (MySQL Improved)                                    │   │
│  │     • Khusus untuk MySQL                                       │   │
│  │     • Object-oriented atau Procedural                          │   │
│  │     • Lebih cepat untuk MySQL                                  │   │
│  │                                                                  │   │
│  │  2. PDO (PHP Data Objects) ← RECOMMENDED                       │   │
│  │     • Support banyak database (MySQL, PostgreSQL, SQLite, dll) │   │
│  │     • Object-oriented                                          │   │
│  │     • Lebih fleksibel dan portable                             │   │
│  │                                                                  │   │
│  │  3. mysql_* (DEPRECATED - Jangan digunakan!)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Koneksi dengan PDO

```
PDO - PHP DATA OBJECTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MEMBUAT KONEKSI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // config/database.php                                         │   │
│  │                                                                  │   │
│  │  $host = 'localhost';                                           │   │
│  │  $dbname = 'toko_online';                                       │   │
│  │  $username = 'root';                                            │   │
│  │  $password = '';                                                │   │
│  │                                                                  │   │
│  │  try {                                                          │   │
│  │      $pdo = new PDO(                                           │   │
│  │          "mysql:host=$host;dbname=$dbname;charset=utf8mb4",    │   │
│  │          $username,                                            │   │
│  │          $password,                                            │   │
│  │          [                                                     │   │
│  │              PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,      │   │
│  │              PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC, │   │
│  │              PDO::ATTR_EMULATE_PREPARES => false               │   │
│  │          ]                                                     │   │
│  │      );                                                         │   │
│  │                                                                  │   │
│  │      echo "Koneksi berhasil!";                                  │   │
│  │                                                                  │   │
│  │  } catch (PDOException $e) {                                    │   │
│  │      die("Koneksi gagal: " . $e->getMessage());                │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENJELASAN:                                                            │
│  • PDO::ERRMODE_EXCEPTION : Throw exception jika error                 │
│  • PDO::FETCH_ASSOC : Return array associative                         │
│  • ATTR_EMULATE_PREPARES : Gunakan real prepared statements            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Koneksi dengan MySQLi

```
MySQLi - MySQL IMPROVED

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OBJECT-ORIENTED STYLE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $host = 'localhost';                                           │   │
│  │  $username = 'root';                                            │   │
│  │  $password = '';                                                │   │
│  │  $dbname = 'toko_online';                                       │   │
│  │                                                                  │   │
│  │  // Buat koneksi                                                │   │
│  │  $conn = new mysqli($host, $username, $password, $dbname);     │   │
│  │                                                                  │   │
│  │  // Cek koneksi                                                 │   │
│  │  if ($conn->connect_error) {                                    │   │
│  │      die("Koneksi gagal: " . $conn->connect_error);            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Set charset                                                 │   │
│  │  $conn->set_charset("utf8mb4");                                 │   │
│  │                                                                  │   │
│  │  echo "Koneksi berhasil!";                                      │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROCEDURAL STYLE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $conn = mysqli_connect("localhost", "root", "", "toko_online");│   │
│  │                                                                  │   │
│  │  if (!$conn) {                                                  │   │
│  │      die("Koneksi gagal: " . mysqli_connect_error());          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  mysqli_set_charset($conn, "utf8mb4");                          │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. SELECT - Mengambil Data

```
SELECT DENGAN PDO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  QUERY SEDERHANA:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Ambil semua data                                           │   │
│  │  $stmt = $pdo->query("SELECT * FROM products");                │   │
│  │  $products = $stmt->fetchAll();                                 │   │
│  │                                                                  │   │
│  │  foreach ($products as $product) {                              │   │
│  │      echo $product['nama'] . " - Rp " . $product['harga'];     │   │
│  │      echo "<br>";                                               │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FETCH MODES:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Semua baris sebagai array associative                      │   │
│  │  $rows = $stmt->fetchAll(PDO::FETCH_ASSOC);                    │   │
│  │                                                                  │   │
│  │  // Satu baris saja                                            │   │
│  │  $row = $stmt->fetch();                                         │   │
│  │                                                                  │   │
│  │  // Satu kolom saja                                            │   │
│  │  $value = $stmt->fetchColumn();                                 │   │
│  │                                                                  │   │
│  │  // Fetch sebagai object                                       │   │
│  │  $obj = $stmt->fetch(PDO::FETCH_OBJ);                          │   │
│  │  echo $obj->nama;                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LOOP DENGAN FETCH:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $stmt = $pdo->query("SELECT * FROM products");                │   │
│  │                                                                  │   │
│  │  // Cara 1: fetchAll()                                         │   │
│  │  foreach ($stmt->fetchAll() as $row) {                          │   │
│  │      echo $row['nama'];                                         │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Cara 2: while + fetch() - lebih hemat memory               │   │
│  │  while ($row = $stmt->fetch()) {                                │   │
│  │      echo $row['nama'];                                         │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Prepared Statements

```
PREPARED STATEMENTS - KEAMANAN!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA PREPARED STATEMENTS?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TANPA Prepared Statement (BERBAHAYA!):                        │   │
│  │                                                                  │   │
│  │  $id = $_GET['id'];  // User input: 1; DROP TABLE users;      │   │
│  │                                                                  │   │
│  │  // SQL Injection!                                             │   │
│  │  $sql = "SELECT * FROM users WHERE id = $id";                  │   │
│  │  // Hasil: SELECT * FROM users WHERE id = 1; DROP TABLE users;│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DENGAN PREPARED STATEMENT (AMAN):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $id = $_GET['id'];                                             │   │
│  │                                                                  │   │
│  │  // Cara 1: Named placeholder                                  │   │
│  │  $stmt = $pdo->prepare("SELECT * FROM users WHERE id = :id");  │   │
│  │  $stmt->execute(['id' => $id]);                                │   │
│  │  $user = $stmt->fetch();                                        │   │
│  │                                                                  │   │
│  │  // Cara 2: Positional placeholder                             │   │
│  │  $stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");    │   │
│  │  $stmt->execute([$id]);                                        │   │
│  │  $user = $stmt->fetch();                                        │   │
│  │                                                                  │   │
│  │  // Data di-sanitize otomatis!                                 │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH DENGAN MULTIPLE PARAMETER:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Login check                                                 │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "SELECT * FROM users WHERE email = :email"                │   │
│  │  );                                                             │   │
│  │  $stmt->execute(['email' => $email]);                          │   │
│  │  $user = $stmt->fetch();                                        │   │
│  │                                                                  │   │
│  │  // Search produk                                              │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "SELECT * FROM products                                   │   │
│  │       WHERE nama LIKE :keyword                                 │   │
│  │       AND harga BETWEEN :min AND :max"                         │   │
│  │  );                                                             │   │
│  │  $stmt->execute([                                              │   │
│  │      'keyword' => "%$keyword%",                                │   │
│  │      'min' => $minPrice,                                       │   │
│  │      'max' => $maxPrice                                        │   │
│  │  ]);                                                            │   │
│  │  $products = $stmt->fetchAll();                                 │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. INSERT - Menambah Data

```
INSERT DENGAN PDO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INSERT DENGAN PREPARED STATEMENT:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Data dari form                                              │   │
│  │  $nama = $_POST['nama'];                                        │   │
│  │  $email = $_POST['email'];                                      │   │
│  │  $password = password_hash($_POST['password'], PASSWORD_DEFAULT);│  │
│  │                                                                  │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "INSERT INTO users (nama, email, password)                │   │
│  │       VALUES (:nama, :email, :password)"                       │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  $result = $stmt->execute([                                    │   │
│  │      'nama' => $nama,                                          │   │
│  │      'email' => $email,                                        │   │
│  │      'password' => $password                                   │   │
│  │  ]);                                                            │   │
│  │                                                                  │   │
│  │  if ($result) {                                                 │   │
│  │      $newId = $pdo->lastInsertId();                            │   │
│  │      echo "Data berhasil ditambahkan. ID: $newId";             │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INSERT DENGAN POSITIONIAL PLACEHOLDER:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "INSERT INTO products (nama, harga, stok)                 │   │
│  │       VALUES (?, ?, ?)"                                        │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  $stmt->execute([$nama, $harga, $stok]);                       │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INSERT MULTIPLE ROWS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $products = [                                                  │   │
│  │      ['Laptop', 15000000, 10],                                 │   │
│  │      ['Mouse', 250000, 50],                                    │   │
│  │      ['Keyboard', 500000, 30]                                  │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "INSERT INTO products (nama, harga, stok) VALUES (?, ?, ?)"│  │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  foreach ($products as $product) {                              │   │
│  │      $stmt->execute($product);                                  │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. UPDATE - Mengubah Data

```
UPDATE DENGAN PDO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UPDATE DENGAN PREPARED STATEMENT:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Update profil user                                         │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "UPDATE users                                             │   │
│  │       SET nama = :nama, email = :email                         │   │
│  │       WHERE id = :id"                                          │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  $result = $stmt->execute([                                    │   │
│  │      'nama' => $_POST['nama'],                                 │   │
│  │      'email' => $_POST['email'],                               │   │
│  │      'id' => $_POST['id']                                      │   │
│  │  ]);                                                            │   │
│  │                                                                  │   │
│  │  if ($result) {                                                 │   │
│  │      $affected = $stmt->rowCount();                            │   │
│  │      echo "$affected baris diupdate";                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UPDATE STOK PRODUK:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Kurangi stok                                               │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "UPDATE products                                          │   │
│  │       SET stok = stok - :qty                                   │   │
│  │       WHERE id = :id AND stok >= :qty"                         │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  $stmt->execute([                                              │   │
│  │      'qty' => $quantity,                                       │   │
│  │      'id' => $productId                                        │   │
│  │  ]);                                                            │   │
│  │                                                                  │   │
│  │  if ($stmt->rowCount() == 0) {                                  │   │
│  │      echo "Stok tidak cukup!";                                  │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. DELETE - Menghapus Data

```
DELETE DENGAN PDO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DELETE DENGAN PREPARED STATEMENT:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Hapus user berdasarkan ID                                  │   │
│  │  $stmt = $pdo->prepare("DELETE FROM users WHERE id = :id");    │   │
│  │  $stmt->execute(['id' => $id]);                                │   │
│  │                                                                  │   │
│  │  if ($stmt->rowCount() > 0) {                                   │   │
│  │      echo "Data berhasil dihapus";                             │   │
│  │  } else {                                                       │   │
│  │      echo "Data tidak ditemukan";                              │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOFT DELETE (Recommended):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Soft delete - tandai sebagai deleted                       │   │
│  │  $stmt = $pdo->prepare(                                        │   │
│  │      "UPDATE users                                             │   │
│  │       SET deleted_at = NOW()                                   │   │
│  │       WHERE id = :id"                                          │   │
│  │  );                                                             │   │
│  │  $stmt->execute(['id' => $id]);                                │   │
│  │                                                                  │   │
│  │  // Query dengan soft delete                                   │   │
│  │  $stmt = $pdo->query(                                          │   │
│  │      "SELECT * FROM users WHERE deleted_at IS NULL"            │   │
│  │  );                                                             │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Implementasi CRUD Lengkap

```
CRUD USERS - STRUKTUR FILE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR FOLDER:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  project/                                                       │   │
│  │  ├── config/                                                    │   │
│  │  │   └── database.php      ← Koneksi database                 │   │
│  │  ├── users/                                                     │   │
│  │  │   ├── index.php         ← List users (READ)                │   │
│  │  │   ├── create.php        ← Form & proses tambah (CREATE)    │   │
│  │  │   ├── edit.php          ← Form & proses edit (UPDATE)      │   │
│  │  │   └── delete.php        ← Proses hapus (DELETE)            │   │
│  │  └── index.php             ← Homepage                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE: config/database.php                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $host = 'localhost';                                           │   │
│  │  $dbname = 'toko_online';                                       │   │
│  │  $username = 'root';                                            │   │
│  │  $password = '';                                                │   │
│  │                                                                  │   │
│  │  try {                                                          │   │
│  │      $pdo = new PDO(                                           │   │
│  │          "mysql:host=$host;dbname=$dbname;charset=utf8mb4",    │   │
│  │          $username,                                            │   │
│  │          $password,                                            │   │
│  │          [                                                     │   │
│  │              PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,      │   │
│  │              PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC  │   │
│  │          ]                                                     │   │
│  │      );                                                         │   │
│  │  } catch (PDOException $e) {                                    │   │
│  │      die("Database error: " . $e->getMessage());               │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. READ - List Users

```
FILE: users/index.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│                                                                         │
│  // Ambil semua users                                                  │
│  $stmt = $pdo->query("SELECT * FROM users ORDER BY created_at DESC"); │
│  $users = $stmt->fetchAll();                                           │
│  ?>                                                                    │
│                                                                         │
│  <!DOCTYPE html>                                                       │
│  <html>                                                                │
│  <head><title>Daftar Users</title></head>                              │
│  <body>                                                                │
│      <h1>Daftar Users</h1>                                             │
│      <a href="create.php">Tambah User Baru</a>                         │
│                                                                         │
│      <table border="1">                                                │
│          <tr>                                                          │
│              <th>ID</th>                                               │
│              <th>Nama</th>                                             │
│              <th>Email</th>                                            │
│              <th>Role</th>                                             │
│              <th>Aksi</th>                                             │
│          </tr>                                                         │
│          <?php foreach ($users as $user): ?>                           │
│          <tr>                                                          │
│              <td><?= $user['id'] ?></td>                               │
│              <td><?= htmlspecialchars($user['nama']) ?></td>           │
│              <td><?= htmlspecialchars($user['email']) ?></td>          │
│              <td><?= $user['role'] ?></td>                             │
│              <td>                                                      │
│                  <a href="edit.php?id=<?= $user['id'] ?>">Edit</a>    │
│                  <a href="delete.php?id=<?= $user['id'] ?>"           │
│                     onclick="return confirm('Yakin hapus?')">          │
│                     Hapus                                              │
│                  </a>                                                  │
│              </td>                                                     │
│          </tr>                                                         │
│          <?php endforeach; ?>                                          │
│      </table>                                                          │
│  </body>                                                               │
│  </html>                                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. CREATE - Tambah User

```
FILE: users/create.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│                                                                         │
│  $errors = [];                                                         │
│  $nama = $email = '';                                                  │
│                                                                         │
│  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                          │
│      $nama = trim($_POST['nama'] ?? '');                              │
│      $email = trim($_POST['email'] ?? '');                            │
│      $password = $_POST['password'] ?? '';                            │
│                                                                         │
│      // Validasi                                                       │
│      if (empty($nama)) $errors[] = "Nama wajib diisi";                │
│      if (empty($email)) $errors[] = "Email wajib diisi";              │
│      if (strlen($password) < 8) $errors[] = "Password min 8 karakter";│
│                                                                         │
│      // Cek email unik                                                 │
│      if (empty($errors)) {                                             │
│          $stmt = $pdo->prepare(                                       │
│              "SELECT id FROM users WHERE email = ?"                   │
│          );                                                            │
│          $stmt->execute([$email]);                                    │
│          if ($stmt->fetch()) {                                         │
│              $errors[] = "Email sudah terdaftar";                     │
│          }                                                             │
│      }                                                                 │
│                                                                         │
│      // Simpan jika valid                                              │
│      if (empty($errors)) {                                             │
│          $hashedPassword = password_hash($password, PASSWORD_DEFAULT);│
│                                                                         │
│          $stmt = $pdo->prepare(                                       │
│              "INSERT INTO users (nama, email, password)               │
│               VALUES (:nama, :email, :password)"                      │
│          );                                                            │
│          $stmt->execute([                                             │
│              'nama' => $nama,                                         │
│              'email' => $email,                                       │
│              'password' => $hashedPassword                            │
│          ]);                                                           │
│                                                                         │
│          header("Location: index.php?success=created");               │
│          exit;                                                         │
│      }                                                                 │
│  }                                                                     │
│  ?>                                                                    │
│                                                                         │
│  <!DOCTYPE html>                                                       │
│  <html>                                                                │
│  <head><title>Tambah User</title></head>                               │
│  <body>                                                                │
│      <h1>Tambah User Baru</h1>                                         │
│                                                                         │
│      <?php if ($errors): ?>                                            │
│          <ul style="color:red">                                        │
│              <?php foreach ($errors as $e): ?>                         │
│                  <li><?= htmlspecialchars($e) ?></li>                 │
│              <?php endforeach; ?>                                      │
│          </ul>                                                         │
│      <?php endif; ?>                                                   │
│                                                                         │
│      <form method="POST">                                              │
│          <div>                                                         │
│              <label>Nama:</label><br>                                  │
│              <input type="text" name="nama"                           │
│                     value="<?= htmlspecialchars($nama) ?>">           │
│          </div>                                                        │
│          <div>                                                         │
│              <label>Email:</label><br>                                 │
│              <input type="email" name="email"                         │
│                     value="<?= htmlspecialchars($email) ?>">          │
│          </div>                                                        │
│          <div>                                                         │
│              <label>Password:</label><br>                              │
│              <input type="password" name="password">                  │
│          </div>                                                        │
│          <button type="submit">Simpan</button>                        │
│          <a href="index.php">Batal</a>                                │
│      </form>                                                           │
│  </body>                                                               │
│  </html>                                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. UPDATE - Edit User

```
FILE: users/edit.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│                                                                         │
│  $id = $_GET['id'] ?? 0;                                              │
│  $errors = [];                                                         │
│                                                                         │
│  // Ambil data user                                                    │
│  $stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");           │
│  $stmt->execute([$id]);                                               │
│  $user = $stmt->fetch();                                               │
│                                                                         │
│  if (!$user) {                                                         │
│      header("Location: index.php");                                    │
│      exit;                                                             │
│  }                                                                     │
│                                                                         │
│  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                          │
│      $nama = trim($_POST['nama'] ?? '');                              │
│      $email = trim($_POST['email'] ?? '');                            │
│                                                                         │
│      // Validasi                                                       │
│      if (empty($nama)) $errors[] = "Nama wajib diisi";                │
│      if (empty($email)) $errors[] = "Email wajib diisi";              │
│                                                                         │
│      // Cek email unik (kecuali milik sendiri)                        │
│      if (empty($errors)) {                                             │
│          $stmt = $pdo->prepare(                                       │
│              "SELECT id FROM users WHERE email = ? AND id != ?"       │
│          );                                                            │
│          $stmt->execute([$email, $id]);                               │
│          if ($stmt->fetch()) {                                         │
│              $errors[] = "Email sudah digunakan user lain";           │
│          }                                                             │
│      }                                                                 │
│                                                                         │
│      if (empty($errors)) {                                             │
│          $stmt = $pdo->prepare(                                       │
│              "UPDATE users SET nama = :nama, email = :email          │
│               WHERE id = :id"                                         │
│          );                                                            │
│          $stmt->execute([                                             │
│              'nama' => $nama,                                         │
│              'email' => $email,                                       │
│              'id' => $id                                              │
│          ]);                                                           │
│                                                                         │
│          header("Location: index.php?success=updated");               │
│          exit;                                                         │
│      }                                                                 │
│                                                                         │
│      // Update data untuk form                                        │
│      $user['nama'] = $nama;                                           │
│      $user['email'] = $email;                                         │
│  }                                                                     │
│  ?>                                                                    │
│                                                                         │
│  <!DOCTYPE html>                                                       │
│  <html>                                                                │
│  <head><title>Edit User</title></head>                                 │
│  <body>                                                                │
│      <h1>Edit User</h1>                                                │
│                                                                         │
│      <?php if ($errors): ?>                                            │
│          <ul style="color:red">                                        │
│              <?php foreach ($errors as $e): ?>                         │
│                  <li><?= htmlspecialchars($e) ?></li>                 │
│              <?php endforeach; ?>                                      │
│          </ul>                                                         │
│      <?php endif; ?>                                                   │
│                                                                         │
│      <form method="POST">                                              │
│          <div>                                                         │
│              <label>Nama:</label><br>                                  │
│              <input type="text" name="nama"                           │
│                     value="<?= htmlspecialchars($user['nama']) ?>">   │
│          </div>                                                        │
│          <div>                                                         │
│              <label>Email:</label><br>                                 │
│              <input type="email" name="email"                         │
│                     value="<?= htmlspecialchars($user['email']) ?>">  │
│          </div>                                                        │
│          <button type="submit">Update</button>                        │
│          <a href="index.php">Batal</a>                                │
│      </form>                                                           │
│  </body>                                                               │
│  </html>                                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. DELETE - Hapus User

```
FILE: users/delete.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│                                                                         │
│  $id = $_GET['id'] ?? 0;                                              │
│                                                                         │
│  if ($id) {                                                            │
│      // Cek apakah user ada                                           │
│      $stmt = $pdo->prepare("SELECT id FROM users WHERE id = ?");      │
│      $stmt->execute([$id]);                                           │
│                                                                         │
│      if ($stmt->fetch()) {                                             │
│          // Hapus user                                                │
│          $stmt = $pdo->prepare("DELETE FROM users WHERE id = ?");     │
│          $stmt->execute([$id]);                                       │
│                                                                         │
│          header("Location: index.php?success=deleted");               │
│      } else {                                                          │
│          header("Location: index.php?error=notfound");                │
│      }                                                                 │
│  } else {                                                              │
│      header("Location: index.php");                                    │
│  }                                                                     │
│  exit;                                                                 │
│  ?>                                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

ALTERNATIF: SOFT DELETE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│                                                                         │
│  $id = $_GET['id'] ?? 0;                                              │
│                                                                         │
│  if ($id) {                                                            │
│      // Soft delete - set deleted_at                                  │
│      $stmt = $pdo->prepare(                                           │
│          "UPDATE users SET deleted_at = NOW() WHERE id = ?"           │
│      );                                                                │
│      $stmt->execute([$id]);                                           │
│                                                                         │
│      header("Location: index.php?success=deleted");                   │
│  } else {                                                              │
│      header("Location: index.php");                                    │
│  }                                                                     │
│  exit;                                                                 │
│  ?>                                                                    │
│                                                                         │
│  // Di index.php, query menjadi:                                       │
│  // SELECT * FROM users WHERE deleted_at IS NULL                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Transaction

```
TRANSACTION - OPERASI ATOMIK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA TRANSACTION?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Contoh: Transfer uang                                          │   │
│  │  1. Kurangi saldo pengirim                                     │   │
│  │  2. Tambah saldo penerima                                      │   │
│  │                                                                  │   │
│  │  Jika langkah 2 gagal, langkah 1 harus dibatalkan!             │   │
│  │  Transaction memastikan "All or Nothing"                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH TRANSACTION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  try {                                                          │   │
│  │      $pdo->beginTransaction();                                  │   │
│  │                                                                  │   │
│  │      // Kurangi stok produk                                    │   │
│  │      $stmt = $pdo->prepare(                                    │   │
│  │          "UPDATE products SET stok = stok - :qty WHERE id = :id"│  │
│  │      );                                                         │   │
│  │      $stmt->execute(['qty' => $qty, 'id' => $productId]);      │   │
│  │                                                                  │   │
│  │      // Buat order                                              │   │
│  │      $stmt = $pdo->prepare(                                    │   │
│  │          "INSERT INTO orders (user_id, product_id, total)      │   │
│  │           VALUES (:user_id, :product_id, :total)"              │   │
│  │      );                                                         │   │
│  │      $stmt->execute([                                          │   │
│  │          'user_id' => $userId,                                 │   │
│  │          'product_id' => $productId,                           │   │
│  │          'total' => $total                                     │   │
│  │      ]);                                                        │   │
│  │                                                                  │   │
│  │      // Jika semua berhasil, commit                            │   │
│  │      $pdo->commit();                                            │   │
│  │      echo "Order berhasil!";                                    │   │
│  │                                                                  │   │
│  │  } catch (Exception $e) {                                       │   │
│  │      // Jika ada yang gagal, rollback                          │   │
│  │      $pdo->rollBack();                                          │   │
│  │      echo "Error: " . $e->getMessage();                        │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 15. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. KONEKSI DATABASE                                                    │
│     • PDO (recommended) atau MySQLi                                    │
│     • Gunakan try-catch untuk error handling                           │
│     • Set charset UTF-8                                                │
│                                                                         │
│  2. PREPARED STATEMENTS (WAJIB!)                                        │
│     • Mencegah SQL Injection                                           │
│     • Named (:param) atau positional (?)                               │
│     • prepare() → execute() → fetch()                                  │
│                                                                         │
│  3. CRUD OPERATIONS                                                     │
│     • CREATE: INSERT + lastInsertId()                                  │
│     • READ: SELECT + fetch/fetchAll                                    │
│     • UPDATE: UPDATE + rowCount()                                      │
│     • DELETE: DELETE atau soft delete                                  │
│                                                                         │
│  4. BEST PRACTICES                                                      │
│     • Selalu gunakan prepared statements                               │
│     • Hash password dengan password_hash()                             │
│     • Escape output dengan htmlspecialchars()                          │
│     • Gunakan transaction untuk operasi multiple                       │
│     • Pisahkan config database ke file terpisah                        │
│                                                                         │
│  5. ERROR HANDLING                                                      │
│     • PDO::ERRMODE_EXCEPTION                                           │
│     • try-catch untuk menangkap error                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 16. Latihan

```
LATIHAN

1. Buat CRUD lengkap untuk tabel "products":
   - List produk dengan pagination (10 per halaman)
   - Tambah produk baru
   - Edit produk
   - Hapus produk (soft delete)

2. Buat fitur search produk:
   - Search by nama
   - Filter by kategori
   - Sort by harga

3. Buat sistem login:
   - Registrasi dengan password_hash()
   - Login dengan password_verify()
   - Session untuk menyimpan status login

4. Buat mini e-commerce:
   - List produk
   - Add to cart (session)
   - Checkout (simpan ke database orders)
   - Kurangi stok (transaction)

5. Implementasi soft delete:
   - Tambah kolom deleted_at
   - Modify query untuk exclude deleted
   - Buat halaman "Trash" untuk restore
```

---

## 17. Referensi

1. PHP PDO - https://www.php.net/manual/en/book.pdo.php
2. PHP MySQLi - https://www.php.net/manual/en/book.mysqli.php
3. SQL Injection Prevention - https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html

---

## 18. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Autentikasi (Login, Register)**
- Sistem registrasi lengkap
- Password hashing & verification
- Login dengan session
- Authorization (role-based access)
- Remember me dengan cookie
