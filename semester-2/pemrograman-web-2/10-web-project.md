# Project: Mini E-Commerce
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-19
**Level:** Advanced
**Keywords:** project, e-commerce, CRUD, authentication, cart, checkout, PHP, MySQL

---

## 1. Pendahuluan

```
PROJECT AKHIR - MINI E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN:                                                                │
│  • Mengkombinasikan semua materi yang telah dipelajari                │
│  • Membangun aplikasi web lengkap dari awal                           │
│  • Menerapkan best practices development                              │
│                                                                         │
│  FITUR YANG AKAN DIBANGUN:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Authentication (Register, Login, Logout)                   │   │
│  │  2. Product Management (CRUD Admin)                            │   │
│  │  3. Shopping Cart                                              │   │
│  │  4. Checkout & Orders                                          │   │
│  │  5. User Profile & Order History                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Database Schema

```sql
-- Database: toko_online

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin', 'user') DEFAULT 'user',
    alamat TEXT,
    telepon VARCHAR(20),
    avatar VARCHAR(255),
    is_active TINYINT(1) DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE categories (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    category_id INT,
    nama VARCHAR(200) NOT NULL,
    slug VARCHAR(200) NOT NULL UNIQUE,
    harga DECIMAL(12,2) NOT NULL,
    stok INT DEFAULT 0,
    deskripsi TEXT,
    gambar VARCHAR(255),
    is_active TINYINT(1) DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id)
);

CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    total DECIMAL(12,2) NOT NULL,
    status ENUM('pending','processing','shipped','completed','cancelled') DEFAULT 'pending',
    alamat_kirim TEXT NOT NULL,
    catatan TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE order_items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    qty INT NOT NULL,
    harga DECIMAL(12,2) NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);

CREATE TABLE cart (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    qty INT DEFAULT 1,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id),
    UNIQUE KEY unique_cart (user_id, product_id)
);
```

---

## 3. Struktur Folder

```
toko-online/
├── config/
│   └── database.php
├── helpers/
│   ├── auth.php
│   └── functions.php
├── admin/
│   ├── index.php           ← Dashboard
│   ├── products/           ← CRUD Products
│   ├── categories/         ← CRUD Categories
│   └── orders/             ← Manage Orders
├── auth/
│   ├── login.php
│   ├── register.php
│   └── logout.php
├── cart/
│   ├── index.php           ← View Cart
│   ├── add.php             ← Add to Cart
│   ├── update.php          ← Update Qty
│   └── remove.php          ← Remove Item
├── checkout/
│   └── index.php           ← Checkout Process
├── orders/
│   └── index.php           ← Order History
├── profile/
│   ├── index.php           ← View Profile
│   └── edit.php            ← Edit Profile
├── products/
│   ├── index.php           ← Product List
│   └── detail.php          ← Product Detail
├── uploads/
│   ├── products/
│   └── avatars/
├── assets/
│   ├── css/
│   └── js/
├── includes/
│   ├── header.php
│   └── footer.php
└── index.php               ← Homepage
```

---

## 4. Helper Functions

```php
<?php
// helpers/functions.php

function e($str) {
    return htmlspecialchars($str, ENT_QUOTES, 'UTF-8');
}

function redirect($url) {
    header("Location: $url");
    exit;
}

function formatRupiah($num) {
    return 'Rp ' . number_format($num, 0, ',', '.');
}

function flash($key, $message = null) {
    if ($message) {
        $_SESSION['flash'][$key] = $message;
    } else {
        $msg = $_SESSION['flash'][$key] ?? null;
        unset($_SESSION['flash'][$key]);
        return $msg;
    }
}

function old($key, $default = '') {
    return $_SESSION['old'][$key] ?? $default;
}

function generateSlug($text) {
    $text = strtolower($text);
    $text = preg_replace('/[^a-z0-9]+/', '-', $text);
    return trim($text, '-');
}
?>
```

---

## 5. Shopping Cart

```php
<?php
// cart/add.php
require_once '../config/database.php';
require_once '../helpers/auth.php';
require_once '../helpers/functions.php';

requireLogin();

$productId = (int) ($_POST['product_id'] ?? 0);
$qty = (int) ($_POST['qty'] ?? 1);

if ($productId <= 0) redirect('/products');

// Cek produk ada
$stmt = $pdo->prepare("SELECT * FROM products WHERE id = ? AND is_active = 1");
$stmt->execute([$productId]);
$product = $stmt->fetch();

if (!$product) redirect('/products');

// Cek stok
if ($product['stok'] < $qty) {
    flash('error', 'Stok tidak mencukupi');
    redirect('/products/detail.php?id=' . $productId);
}

// Insert atau update cart
$stmt = $pdo->prepare("
    INSERT INTO cart (user_id, product_id, qty) 
    VALUES (?, ?, ?)
    ON DUPLICATE KEY UPDATE qty = qty + VALUES(qty)
");
$stmt->execute([userId(), $productId, $qty]);

flash('success', 'Produk ditambahkan ke keranjang!');
redirect('/cart');
?>
```

```php
<?php
// cart/index.php - View Cart
require_once '../config/database.php';
require_once '../helpers/auth.php';

requireLogin();

$stmt = $pdo->prepare("
    SELECT c.*, p.nama, p.harga, p.gambar, p.stok
    FROM cart c
    JOIN products p ON c.product_id = p.id
    WHERE c.user_id = ?
");
$stmt->execute([userId()]);
$cartItems = $stmt->fetchAll();

$total = 0;
foreach ($cartItems as $item) {
    $total += $item['harga'] * $item['qty'];
}
?>

<h1>Keranjang Belanja</h1>
<?php foreach ($cartItems as $item): ?>
<div class="cart-item">
    <img src="/uploads/products/<?= e($item['gambar']) ?>" width="80">
    <h4><?= e($item['nama']) ?></h4>
    <p><?= formatRupiah($item['harga']) ?></p>
    <form action="/cart/update.php" method="POST">
        <input type="hidden" name="id" value="<?= $item['id'] ?>">
        <input type="number" name="qty" value="<?= $item['qty'] ?>" min="1" max="<?= $item['stok'] ?>">
        <button type="submit">Update</button>
    </form>
    <a href="/cart/remove.php?id=<?= $item['id'] ?>">Hapus</a>
    <p>Subtotal: <?= formatRupiah($item['harga'] * $item['qty']) ?></p>
</div>
<?php endforeach; ?>

<h3>Total: <?= formatRupiah($total) ?></h3>
<a href="/checkout">Checkout</a>
```

---

## 6. Checkout Process

```php
<?php
// checkout/index.php
require_once '../config/database.php';
require_once '../helpers/auth.php';

requireLogin();

// Ambil cart items
$stmt = $pdo->prepare("
    SELECT c.*, p.nama, p.harga, p.stok
    FROM cart c
    JOIN products p ON c.product_id = p.id
    WHERE c.user_id = ?
");
$stmt->execute([userId()]);
$cartItems = $stmt->fetchAll();

if (empty($cartItems)) redirect('/cart');

$errors = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $alamat = trim($_POST['alamat'] ?? '');
    $catatan = trim($_POST['catatan'] ?? '');
    
    if (empty($alamat)) $errors[] = "Alamat wajib diisi";
    
    // Validasi stok
    $total = 0;
    foreach ($cartItems as $item) {
        if ($item['qty'] > $item['stok']) {
            $errors[] = "{$item['nama']} stok tidak mencukupi";
        }
        $total += $item['harga'] * $item['qty'];
    }
    
    if (empty($errors)) {
        try {
            $pdo->beginTransaction();
            
            // Create order
            $stmt = $pdo->prepare("
                INSERT INTO orders (user_id, total, alamat_kirim, catatan)
                VALUES (?, ?, ?, ?)
            ");
            $stmt->execute([userId(), $total, $alamat, $catatan]);
            $orderId = $pdo->lastInsertId();
            
            // Create order items & update stok
            foreach ($cartItems as $item) {
                $stmt = $pdo->prepare("
                    INSERT INTO order_items (order_id, product_id, qty, harga)
                    VALUES (?, ?, ?, ?)
                ");
                $stmt->execute([$orderId, $item['product_id'], $item['qty'], $item['harga']]);
                
                $stmt = $pdo->prepare("UPDATE products SET stok = stok - ? WHERE id = ?");
                $stmt->execute([$item['qty'], $item['product_id']]);
            }
            
            // Clear cart
            $stmt = $pdo->prepare("DELETE FROM cart WHERE user_id = ?");
            $stmt->execute([userId()]);
            
            $pdo->commit();
            
            flash('success', 'Order berhasil dibuat!');
            redirect('/orders');
            
        } catch (Exception $e) {
            $pdo->rollBack();
            $errors[] = "Terjadi kesalahan: " . $e->getMessage();
        }
    }
}
?>
```

---

## 7. Admin Product CRUD

```php
<?php
// admin/products/create.php
require_once '../../config/database.php';
require_once '../../helpers/auth.php';

requireAdmin();

$errors = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $data = [
        'category_id' => (int) $_POST['category_id'],
        'nama' => trim($_POST['nama']),
        'harga' => (float) $_POST['harga'],
        'stok' => (int) $_POST['stok'],
        'deskripsi' => trim($_POST['deskripsi'])
    ];
    
    // Validasi
    if (empty($data['nama'])) $errors[] = "Nama wajib diisi";
    if ($data['harga'] <= 0) $errors[] = "Harga harus > 0";
    
    // Upload gambar
    $gambar = null;
    if (isset($_FILES['gambar']) && $_FILES['gambar']['error'] === 0) {
        $allowed = ['image/jpeg', 'image/png'];
        $finfo = finfo_open(FILEINFO_MIME_TYPE);
        $mime = finfo_file($finfo, $_FILES['gambar']['tmp_name']);
        
        if (!in_array($mime, $allowed)) {
            $errors[] = "Format gambar tidak valid";
        } else {
            $ext = $mime === 'image/jpeg' ? 'jpg' : 'png';
            $gambar = uniqid() . '.' . $ext;
            move_uploaded_file(
                $_FILES['gambar']['tmp_name'],
                "../../uploads/products/$gambar"
            );
        }
    }
    
    if (empty($errors)) {
        $data['slug'] = generateSlug($data['nama']);
        $data['gambar'] = $gambar;
        
        $stmt = $pdo->prepare("
            INSERT INTO products (category_id, nama, slug, harga, stok, deskripsi, gambar)
            VALUES (:category_id, :nama, :slug, :harga, :stok, :deskripsi, :gambar)
        ");
        $stmt->execute($data);
        
        flash('success', 'Produk berhasil ditambahkan!');
        redirect('/admin/products');
    }
}

// Ambil categories
$categories = $pdo->query("SELECT * FROM categories")->fetchAll();
?>
```

---

## 8. Order Management

```php
<?php
// admin/orders/index.php
require_once '../../config/database.php';
require_once '../../helpers/auth.php';

requireAdmin();

$stmt = $pdo->query("
    SELECT o.*, u.nama as customer, u.email
    FROM orders o
    JOIN users u ON o.user_id = u.id
    ORDER BY o.created_at DESC
");
$orders = $stmt->fetchAll();
?>

<h1>Manage Orders</h1>
<table>
    <tr>
        <th>ID</th><th>Customer</th><th>Total</th><th>Status</th><th>Tanggal</th><th>Aksi</th>
    </tr>
    <?php foreach ($orders as $o): ?>
    <tr>
        <td>#<?= $o['id'] ?></td>
        <td><?= e($o['customer']) ?></td>
        <td><?= formatRupiah($o['total']) ?></td>
        <td><?= $o['status'] ?></td>
        <td><?= date('d M Y H:i', strtotime($o['created_at'])) ?></td>
        <td>
            <a href="detail.php?id=<?= $o['id'] ?>">Detail</a>
            <a href="update-status.php?id=<?= $o['id'] ?>">Update Status</a>
        </td>
    </tr>
    <?php endforeach; ?>
</table>
```

```php
<?php
// admin/orders/update-status.php
require_once '../../config/database.php';
require_once '../../helpers/auth.php';

requireAdmin();

$id = (int) ($_GET['id'] ?? 0);
$stmt = $pdo->prepare("SELECT * FROM orders WHERE id = ?");
$stmt->execute([$id]);
$order = $stmt->fetch();

if (!$order) redirect('/admin/orders');

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $status = $_POST['status'];
    $allowed = ['pending', 'processing', 'shipped', 'completed', 'cancelled'];
    
    if (in_array($status, $allowed)) {
        $stmt = $pdo->prepare("UPDATE orders SET status = ? WHERE id = ?");
        $stmt->execute([$status, $id]);
        flash('success', 'Status berhasil diupdate!');
    }
    redirect('/admin/orders');
}
?>

<form method="POST">
    <select name="status">
        <option value="pending" <?= $order['status'] === 'pending' ? 'selected' : '' ?>>Pending</option>
        <option value="processing" <?= $order['status'] === 'processing' ? 'selected' : '' ?>>Processing</option>
        <option value="shipped" <?= $order['status'] === 'shipped' ? 'selected' : '' ?>>Shipped</option>
        <option value="completed" <?= $order['status'] === 'completed' ? 'selected' : '' ?>>Completed</option>
        <option value="cancelled" <?= $order['status'] === 'cancelled' ? 'selected' : '' ?>>Cancelled</option>
    </select>
    <button type="submit">Update</button>
</form>
```

---

## 9. Best Practices

```
BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SECURITY:                                                              │
│  ✓ Prepared statements untuk semua query                              │
│  ✓ htmlspecialchars() untuk output                                    │
│  ✓ password_hash() untuk password                                     │
│  ✓ Validasi input di server                                           │
│  ✓ Session regenerate setelah login                                   │
│  ✓ CSRF token untuk forms                                             │
│                                                                         │
│  CODE QUALITY:                                                          │
│  ✓ Pisahkan config dari code                                          │
│  ✓ Helper functions untuk reuse                                       │
│  ✓ Consistent naming convention                                       │
│  ✓ Gunakan try-catch untuk error handling                             │
│  ✓ Transaction untuk operasi multiple                                 │
│                                                                         │
│  UX:                                                                    │
│  ✓ Flash messages untuk feedback                                      │
│  ✓ Validasi form dengan old input                                     │
│  ✓ Responsive design                                                   │
│  ✓ Loading states                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Deployment Checklist

```
DEPLOYMENT CHECKLIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  [ ] Ubah error_reporting ke 0 di production                          │
│  [ ] Set display_errors = Off                                          │
│  [ ] Gunakan HTTPS                                                     │
│  [ ] Update database credentials                                       │
│  [ ] Hapus file test/development                                       │
│  [ ] Buat .htaccess untuk security                                    │
│  [ ] Backup database secara berkala                                   │
│  [ ] Set folder permissions dengan benar                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman Materi Semester

```
RANGKUMAN PEMROGRAMAN WEB 2

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PHP Dasar: Variabel, tipe data, operator, kontrol, fungsi        │
│  2. Form Handling: GET, POST, validasi, sanitasi                      │
│  3. Session & Cookie: State management, security                      │
│  4. MySQL: Database, SQL, CRUD operations                             │
│  5. PHP-MySQL: PDO, prepared statements, CRUD                         │
│  6. Authentication: Login, register, password hash                    │
│  7. File Upload: Validasi, security, resize                          │
│  8. MVC: Arsitektur, separation of concerns                           │
│  9. Project: Kombinasi semua materi                                   │
│                                                                         │
│  SKILL YANG DIDAPAT:                                                    │
│  ✓ Membangun web application lengkap                                  │
│  ✓ Mengelola database dengan aman                                     │
│  ✓ Implementasi autentikasi dan otorisasi                            │
│  ✓ Best practices security dan code quality                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan Akhir

```
TUGAS PROJECT

Buat aplikasi Mini E-Commerce dengan fitur:

1. USER:
   - Register & Login
   - Browse products
   - Shopping cart
   - Checkout
   - Order history

2. ADMIN:
   - Dashboard dengan statistik
   - CRUD Products & Categories
   - Manage Orders
   - Manage Users

3. REQUIREMENTS:
   - Minimum 3 kategori, 10 produk
   - Upload gambar produk
   - Responsive design
   - Security best practices

4. BONUS:
   - Search products
   - Filter by category
   - Pagination
   - Email notification
```

---

## 13. Referensi

1. PHP Documentation - https://www.php.net/manual/
2. MySQL Documentation - https://dev.mysql.com/doc/
3. OWASP Security Guidelines - https://owasp.org/
4. Bootstrap CSS - https://getbootstrap.com/

---

## Penutup

Selamat! Anda telah menyelesaikan mata kuliah **Pemrograman Web 2**.

Dengan materi yang telah dipelajari, Anda sekarang memiliki kemampuan untuk membangun aplikasi web dinamis yang lengkap dan aman.

**Langkah selanjutnya:**
- Pelajari framework seperti Laravel atau CodeIgniter
- Eksplorasi JavaScript dan AJAX
- Pelajari API development (REST API)
- Implementasi testing (PHPUnit)

Selamat berkarya! 🎉
