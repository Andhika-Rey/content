# Autentikasi (Login, Register)
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** authentication, login, register, password hashing, session, authorization, role-based

---

## 1. Pendahuluan

```
AUTHENTICATION VS AUTHORIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AUTHENTICATION (Siapa Anda?)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Verifikasi identitas user                                   │   │
│  │  • Proses login dengan username/password                       │   │
│  │  • Menjawab: "Apakah Anda benar Budi?"                        │   │
│  │                                                                  │   │
│  │  Metode:                                                        │   │
│  │  • Username + Password (paling umum)                           │   │
│  │  • OAuth (Login via Google, Facebook)                          │   │
│  │  • Biometric (fingerprint, face)                               │   │
│  │  • Two-Factor Authentication (2FA)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AUTHORIZATION (Apa yang boleh Anda lakukan?)                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Menentukan hak akses user                                   │   │
│  │  • Berdasarkan role/permission                                 │   │
│  │  • Menjawab: "Apakah Budi boleh akses halaman admin?"         │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Admin: full access                                          │   │
│  │  • Editor: bisa edit content                                   │   │
│  │  • User: hanya view                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALUR AUTENTIKASI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  [Register] → [Login] → [Session Created] → [Access Protected] │   │
│  │                              ↓                                  │   │
│  │                        [Check Role]                             │   │
│  │                              ↓                                  │   │
│  │                    [Allow/Deny Access]                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Database Schema

```
STRUKTUR TABEL USERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CREATE TABLE users (                                                  │
│      id INT AUTO_INCREMENT PRIMARY KEY,                                │
│      nama VARCHAR(100) NOT NULL,                                       │
│      email VARCHAR(100) NOT NULL UNIQUE,                               │
│      password VARCHAR(255) NOT NULL,                                   │
│      role ENUM('admin', 'user') DEFAULT 'user',                        │
│      is_active TINYINT(1) DEFAULT 1,                                   │
│      remember_token VARCHAR(100) NULL,                                 │
│      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,                   │
│      updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP                    │
│                  ON UPDATE CURRENT_TIMESTAMP                           │
│  );                                                                    │
│                                                                         │
│  PENJELASAN:                                                            │
│  • password VARCHAR(255): Untuk hash bcrypt (60 char, aman 255)       │
│  • role: Untuk authorization                                           │
│  • is_active: Untuk enable/disable akun                               │
│  • remember_token: Untuk fitur "Remember Me"                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Password Hashing

```
PASSWORD HASHING - JANGAN SIMPAN PASSWORD PLAIN TEXT!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SALAH (BERBAHAYA!):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // JANGAN PERNAH LAKUKAN INI!                                 │   │
│  │  $password = $_POST['password'];                                │   │
│  │  // Simpan langsung ke database                                │   │
│  │  INSERT INTO users (password) VALUES ('password123')           │   │
│  │                                                                  │   │
│  │  Kalau database bocor, semua password terekspos!               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BENAR (GUNAKAN password_hash):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // HASH password sebelum simpan                               │   │
│  │  $password = $_POST['password'];                                │   │
│  │  $hash = password_hash($password, PASSWORD_DEFAULT);           │   │
│  │                                                                  │   │
│  │  // $hash = "$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9..."       │   │
│  │  // Simpan $hash ke database, bukan $password!                 │   │
│  │                                                                  │   │
│  │  // Algoritma:                                                  │   │
│  │  // PASSWORD_DEFAULT = bcrypt (recommended, otomatis update)   │   │
│  │  // PASSWORD_BCRYPT = bcrypt explicit                          │   │
│  │  // PASSWORD_ARGON2I / PASSWORD_ARGON2ID = lebih baru          │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERIFIKASI PASSWORD:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $inputPassword = $_POST['password'];                           │   │
│  │  $hashFromDB = $user['password'];  // Dari database            │   │
│  │                                                                  │   │
│  │  // Verifikasi                                                  │   │
│  │  if (password_verify($inputPassword, $hashFromDB)) {           │   │
│  │      echo "Password benar!";                                    │   │
│  │  } else {                                                       │   │
│  │      echo "Password salah!";                                    │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RE-HASH JIKA PERLU:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  if (password_needs_rehash($hash, PASSWORD_DEFAULT)) {          │   │
│  │      $newHash = password_hash($inputPassword, PASSWORD_DEFAULT);│   │
│  │      // Update hash di database                                │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Struktur File

```
STRUKTUR FILE AUTH SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  project/                                                              │
│  ├── config/                                                           │
│  │   └── database.php         ← Koneksi database                      │
│  ├── helpers/                                                          │
│  │   └── auth.php             ← Fungsi helper autentikasi            │
│  ├── auth/                                                             │
│  │   ├── register.php         ← Form & proses registrasi             │
│  │   ├── login.php            ← Form & proses login                  │
│  │   └── logout.php           ← Proses logout                        │
│  ├── admin/                                                            │
│  │   └── index.php            ← Dashboard admin (protected)          │
│  ├── dashboard.php            ← Dashboard user (protected)           │
│  └── index.php                ← Homepage                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Auth Helper

```
FILE: helpers/auth.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  session_start();                                                      │
│                                                                         │
│  /**                                                                   │
│   * Cek apakah user sudah login                                       │
│   */                                                                   │
│  function isLoggedIn(): bool {                                        │
│      return isset($_SESSION['user_id']);                               │
│  }                                                                     │
│                                                                         │
│  /**                                                                   │
│   * Cek apakah user adalah admin                                      │
│   */                                                                   │
│  function isAdmin(): bool {                                           │
│      return isset($_SESSION['role']) && $_SESSION['role'] === 'admin'; │
│  }                                                                     │
│                                                                         │
│  /**                                                                   │
│   * Dapatkan user ID dari session                                     │
│   */                                                                   │
│  function userId(): ?int {                                            │
│      return $_SESSION['user_id'] ?? null;                             │
│  }                                                                     │
│                                                                         │
│  /**                                                                   │
│   * Redirect jika belum login                                         │
│   */                                                                   │
│  function requireLogin(): void {                                      │
│      if (!isLoggedIn()) {                                             │
│          header("Location: /auth/login.php");                         │
│          exit;                                                         │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
│  /**                                                                   │
│   * Redirect jika bukan admin                                         │
│   */                                                                   │
│  function requireAdmin(): void {                                      │
│      requireLogin();                                                   │
│      if (!isAdmin()) {                                                 │
│          header("HTTP/1.0 403 Forbidden");                            │
│          die("Akses ditolak! Anda bukan admin.");                     │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
│  /**                                                                   │
│   * Redirect jika sudah login (untuk halaman login/register)          │
│   */                                                                   │
│  function redirectIfLoggedIn(): void {                                │
│      if (isLoggedIn()) {                                               │
│          header("Location: /dashboard.php");                          │
│          exit;                                                         │
│      }                                                                 │
│  }                                                                     │
│                                                                         │
│  /**                                                                   │
│   * Set session setelah login                                          │
│   */                                                                   │
│  function loginUser(array $user): void {                              │
│      session_regenerate_id(true);  // Security: cegah session fixation│
│      $_SESSION['user_id'] = $user['id'];                               │
│      $_SESSION['username'] = $user['nama'];                           │
│      $_SESSION['email'] = $user['email'];                             │
│      $_SESSION['role'] = $user['role'];                               │
│      $_SESSION['login_time'] = time();                                │
│  }                                                                     │
│                                                                         │
│  /**                                                                   │
│   * Logout - hapus session                                            │
│   */                                                                   │
│  function logoutUser(): void {                                        │
│      $_SESSION = [];                                                   │
│      session_destroy();                                                │
│  }                                                                     │
│  ?>                                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Register

```
FILE: auth/register.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│  require_once '../helpers/auth.php';                                   │
│                                                                         │
│  redirectIfLoggedIn();                                                 │
│                                                                         │
│  $errors = [];                                                         │
│  $nama = $email = '';                                                  │
│                                                                         │
│  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                          │
│      $nama = trim($_POST['nama'] ?? '');                              │
│      $email = trim($_POST['email'] ?? '');                            │
│      $password = $_POST['password'] ?? '';                            │
│      $confirmPassword = $_POST['confirm_password'] ?? '';             │
│                                                                         │
│      // Validasi                                                       │
│      if (empty($nama)) {                                               │
│          $errors[] = "Nama wajib diisi";                              │
│      } elseif (strlen($nama) < 3) {                                   │
│          $errors[] = "Nama minimal 3 karakter";                       │
│      }                                                                 │
│                                                                         │
│      if (empty($email)) {                                              │
│          $errors[] = "Email wajib diisi";                             │
│      } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {          │
│          $errors[] = "Format email tidak valid";                      │
│      }                                                                 │
│                                                                         │
│      if (strlen($password) < 8) {                                      │
│          $errors[] = "Password minimal 8 karakter";                   │
│      }                                                                 │
│                                                                         │
│      if ($password !== $confirmPassword) {                             │
│          $errors[] = "Konfirmasi password tidak cocok";               │
│      }                                                                 │
│                                                                         │
│      // Cek email unik                                                 │
│      if (empty($errors)) {                                             │
│          $stmt = $pdo->prepare("SELECT id FROM users WHERE email = ?");│
│          $stmt->execute([$email]);                                    │
│          if ($stmt->fetch()) {                                         │
│              $errors[] = "Email sudah terdaftar";                     │
│          }                                                             │
│      }                                                                 │
│                                                                         │
│      // Simpan user                                                    │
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
│          // Auto login setelah register                               │
│          $userId = $pdo->lastInsertId();                               │
│          loginUser([                                                   │
│              'id' => $userId,                                         │
│              'nama' => $nama,                                         │
│              'email' => $email,                                       │
│              'role' => 'user'                                         │
│          ]);                                                           │
│                                                                         │
│          header("Location: /dashboard.php");                          │
│          exit;                                                         │
│      }                                                                 │
│  }                                                                     │
│  ?>                                                                    │
│                                                                         │
│  <!DOCTYPE html>                                                       │
│  <html>                                                                │
│  <head><title>Register</title></head>                                  │
│  <body>                                                                │
│      <h1>Register</h1>                                                 │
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
│                     value="<?= htmlspecialchars($nama) ?>" required>  │
│          </div>                                                        │
│          <div>                                                         │
│              <label>Email:</label><br>                                 │
│              <input type="email" name="email"                         │
│                     value="<?= htmlspecialchars($email) ?>" required> │
│          </div>                                                        │
│          <div>                                                         │
│              <label>Password:</label><br>                              │
│              <input type="password" name="password" required>         │
│          </div>                                                        │
│          <div>                                                         │
│              <label>Konfirmasi Password:</label><br>                   │
│              <input type="password" name="confirm_password" required> │
│          </div>                                                        │
│          <button type="submit">Register</button>                      │
│      </form>                                                           │
│      <p>Sudah punya akun? <a href="login.php">Login</a></p>           │
│  </body>                                                               │
│  </html>                                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Login

```
FILE: auth/login.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│  require_once '../helpers/auth.php';                                   │
│                                                                         │
│  redirectIfLoggedIn();                                                 │
│                                                                         │
│  $error = '';                                                          │
│  $email = '';                                                          │
│                                                                         │
│  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                          │
│      $email = trim($_POST['email'] ?? '');                            │
│      $password = $_POST['password'] ?? '';                            │
│      $remember = isset($_POST['remember']);                           │
│                                                                         │
│      if (empty($email) || empty($password)) {                          │
│          $error = "Email dan password wajib diisi";                   │
│      } else {                                                          │
│          // Cari user berdasarkan email                               │
│          $stmt = $pdo->prepare(                                       │
│              "SELECT * FROM users WHERE email = ? AND is_active = 1"  │
│          );                                                            │
│          $stmt->execute([$email]);                                    │
│          $user = $stmt->fetch();                                       │
│                                                                         │
│          // Verifikasi password                                       │
│          if ($user && password_verify($password, $user['password'])) {│
│              // Login berhasil                                        │
│              loginUser($user);                                        │
│                                                                         │
│              // Handle Remember Me                                    │
│              if ($remember) {                                          │
│                  $token = bin2hex(random_bytes(32));                  │
│                  $hashedToken = password_hash($token, PASSWORD_DEFAULT);│
│                                                                         │
│                  // Simpan hashed token ke database                   │
│                  $stmt = $pdo->prepare(                               │
│                      "UPDATE users SET remember_token = ? WHERE id = ?"│
│                  );                                                    │
│                  $stmt->execute([$hashedToken, $user['id']]);         │
│                                                                         │
│                  // Simpan token + user_id di cookie                  │
│                  $cookieValue = $user['id'] . ':' . $token;           │
│                  setcookie(                                            │
│                      'remember_me',                                   │
│                      $cookieValue,                                    │
│                      time() + 86400 * 30,  // 30 hari                 │
│                      '/',                                             │
│                      '',                                              │
│                      true,   // secure                                │
│                      true    // httponly                              │
│                  );                                                    │
│              }                                                         │
│                                                                         │
│              // Redirect berdasarkan role                             │
│              if ($user['role'] === 'admin') {                          │
│                  header("Location: /admin/index.php");                │
│              } else {                                                  │
│                  header("Location: /dashboard.php");                  │
│              }                                                         │
│              exit;                                                     │
│          } else {                                                      │
│              $error = "Email atau password salah";                    │
│          }                                                             │
│      }                                                                 │
│  }                                                                     │
│  ?>                                                                    │
│                                                                         │
│  <!DOCTYPE html>                                                       │
│  <html>                                                                │
│  <head><title>Login</title></head>                                     │
│  <body>                                                                │
│      <h1>Login</h1>                                                    │
│                                                                         │
│      <?php if ($error): ?>                                             │
│          <p style="color:red"><?= htmlspecialchars($error) ?></p>     │
│      <?php endif; ?>                                                   │
│                                                                         │
│      <form method="POST">                                              │
│          <div>                                                         │
│              <label>Email:</label><br>                                 │
│              <input type="email" name="email"                         │
│                     value="<?= htmlspecialchars($email) ?>" required> │
│          </div>                                                        │
│          <div>                                                         │
│              <label>Password:</label><br>                              │
│              <input type="password" name="password" required>         │
│          </div>                                                        │
│          <div>                                                         │
│              <label>                                                   │
│                  <input type="checkbox" name="remember"> Remember Me  │
│              </label>                                                  │
│          </div>                                                        │
│          <button type="submit">Login</button>                         │
│      </form>                                                           │
│      <p>Belum punya akun? <a href="register.php">Register</a></p>     │
│  </body>                                                               │
│  </html>                                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Logout

```
FILE: auth/logout.php

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <?php                                                                 │
│  require_once '../config/database.php';                                │
│  require_once '../helpers/auth.php';                                   │
│                                                                         │
│  // Hapus remember token dari database                                 │
│  if (isLoggedIn()) {                                                   │
│      $stmt = $pdo->prepare(                                           │
│          "UPDATE users SET remember_token = NULL WHERE id = ?"        │
│      );                                                                │
│      $stmt->execute([userId()]);                                      │
│  }                                                                     │
│                                                                         │
│  // Hapus cookie remember me                                           │
│  if (isset($_COOKIE['remember_me'])) {                                 │
│      setcookie('remember_me', '', time() - 3600, '/');                │
│  }                                                                     │
│                                                                         │
│  // Logout - hapus session                                             │
│  logoutUser();                                                         │
│                                                                         │
│  // Redirect ke login                                                  │
│  header("Location: /auth/login.php");                                  │
│  exit;                                                                 │
│  ?>                                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Auto Login (Remember Me)

```
AUTO LOGIN DARI COOKIE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: helpers/auth.php (tambahan)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  /**                                                            │   │
│  │   * Cek remember me cookie dan auto login                      │   │
│  │   */                                                            │   │
│  │  function checkRememberMe(PDO $pdo): void {                     │   │
│  │      if (isLoggedIn()) return;                                  │   │
│  │                                                                  │   │
│  │      if (!isset($_COOKIE['remember_me'])) return;               │   │
│  │                                                                  │   │
│  │      // Parse cookie value (user_id:token)                     │   │
│  │      $parts = explode(':', $_COOKIE['remember_me']);           │   │
│  │      if (count($parts) !== 2) return;                          │   │
│  │                                                                  │   │
│  │      [$userId, $token] = $parts;                               │   │
│  │                                                                  │   │
│  │      // Cari user                                              │   │
│  │      $stmt = $pdo->prepare(                                    │   │
│  │          "SELECT * FROM users WHERE id = ? AND is_active = 1"  │   │
│  │      );                                                         │   │
│  │      $stmt->execute([$userId]);                                │   │
│  │      $user = $stmt->fetch();                                    │   │
│  │                                                                  │   │
│  │      if (!$user || !$user['remember_token']) return;           │   │
│  │                                                                  │   │
│  │      // Verifikasi token                                       │   │
│  │      if (password_verify($token, $user['remember_token'])) {   │   │
│  │          loginUser($user);                                     │   │
│  │                                                                  │   │
│  │          // Security: regenerate token                         │   │
│  │          $newToken = bin2hex(random_bytes(32));                │   │
│  │          $hashedToken = password_hash($newToken, PASSWORD_DEFAULT);│ │
│  │                                                                  │   │
│  │          $stmt = $pdo->prepare(                                │   │
│  │              "UPDATE users SET remember_token = ? WHERE id = ?"│   │
│  │          );                                                     │   │
│  │          $stmt->execute([$hashedToken, $user['id']]);          │   │
│  │                                                                  │   │
│  │          // Update cookie                                      │   │
│  │          setcookie(                                            │   │
│  │              'remember_me',                                    │   │
│  │              $user['id'] . ':' . $newToken,                   │   │
│  │              time() + 86400 * 30,                              │   │
│  │              '/', '', true, true                               │   │
│  │          );                                                     │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PANGGIL DI SETIAP HALAMAN:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  require_once 'config/database.php';                           │   │
│  │  require_once 'helpers/auth.php';                              │   │
│  │                                                                  │   │
│  │  checkRememberMe($pdo);  // Auto login jika ada cookie valid   │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Protected Pages

```
HALAMAN YANG MEMERLUKAN LOGIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: dashboard.php (User Dashboard)                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  require_once 'config/database.php';                           │   │
│  │  require_once 'helpers/auth.php';                              │   │
│  │                                                                  │   │
│  │  checkRememberMe($pdo);                                        │   │
│  │  requireLogin();  // Redirect ke login jika belum login       │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head><title>Dashboard</title></head>                          │   │
│  │  <body>                                                         │   │
│  │      <h1>Welcome, <?= htmlspecialchars($_SESSION['username']) ?>!</h1>│
│  │      <p>Email: <?= $_SESSION['email'] ?></p>                   │   │
│  │      <p>Role: <?= $_SESSION['role'] ?></p>                     │   │
│  │                                                                  │   │
│  │      <nav>                                                      │   │
│  │          <a href="/profile.php">Profile</a>                    │   │
│  │          <?php if (isAdmin()): ?>                              │   │
│  │              <a href="/admin/index.php">Admin Panel</a>        │   │
│  │          <?php endif; ?>                                        │   │
│  │          <a href="/auth/logout.php">Logout</a>                 │   │
│  │      </nav>                                                     │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE: admin/index.php (Admin Only)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  require_once '../config/database.php';                        │   │
│  │  require_once '../helpers/auth.php';                           │   │
│  │                                                                  │   │
│  │  checkRememberMe($pdo);                                        │   │
│  │  requireAdmin();  // 403 jika bukan admin                      │   │
│  │                                                                  │   │
│  │  // Ambil statistik                                            │   │
│  │  $totalUsers = $pdo->query("SELECT COUNT(*) FROM users")       │   │
│  │                    ->fetchColumn();                            │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head><title>Admin Dashboard</title></head>                    │   │
│  │  <body>                                                         │   │
│  │      <h1>Admin Dashboard</h1>                                   │   │
│  │      <p>Total Users: <?= $totalUsers ?></p>                    │   │
│  │                                                                  │   │
│  │      <nav>                                                      │   │
│  │          <a href="/admin/users.php">Manage Users</a>           │   │
│  │          <a href="/admin/products.php">Manage Products</a>     │   │
│  │          <a href="/auth/logout.php">Logout</a>                 │   │
│  │      </nav>                                                     │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Change Password

```
UBAH PASSWORD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: profile/change-password.php                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  require_once '../config/database.php';                        │   │
│  │  require_once '../helpers/auth.php';                           │   │
│  │                                                                  │   │
│  │  requireLogin();                                                │   │
│  │                                                                  │   │
│  │  $errors = [];                                                  │   │
│  │  $success = false;                                              │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      $currentPassword = $_POST['current_password'] ?? '';      │   │
│  │      $newPassword = $_POST['new_password'] ?? '';              │   │
│  │      $confirmPassword = $_POST['confirm_password'] ?? '';      │   │
│  │                                                                  │   │
│  │      // Ambil password hash dari database                      │   │
│  │      $stmt = $pdo->prepare("SELECT password FROM users WHERE id = ?");│
│  │      $stmt->execute([userId()]);                               │   │
│  │      $user = $stmt->fetch();                                    │   │
│  │                                                                  │   │
│  │      // Validasi                                                │   │
│  │      if (!password_verify($currentPassword, $user['password'])) {│  │
│  │          $errors[] = "Password saat ini salah";                │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      if (strlen($newPassword) < 8) {                           │   │
│  │          $errors[] = "Password baru minimal 8 karakter";       │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      if ($newPassword !== $confirmPassword) {                  │   │
│  │          $errors[] = "Konfirmasi password tidak cocok";        │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      if (empty($errors)) {                                      │   │
│  │          $newHash = password_hash($newPassword, PASSWORD_DEFAULT);│ │
│  │                                                                  │   │
│  │          $stmt = $pdo->prepare(                                │   │
│  │              "UPDATE users SET password = ? WHERE id = ?"      │   │
│  │          );                                                     │   │
│  │          $stmt->execute([$newHash, userId()]);                 │   │
│  │                                                                  │   │
│  │          $success = true;                                      │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!-- Form HTML -->                                             │   │
│  │  <form method="POST">                                           │   │
│  │      <input type="password" name="current_password"            │   │
│  │             placeholder="Password Saat Ini" required>         │   │
│  │      <input type="password" name="new_password"                │   │
│  │             placeholder="Password Baru" required>              │   │
│  │      <input type="password" name="confirm_password"            │   │
│  │             placeholder="Konfirmasi Password" required>        │   │
│  │      <button type="submit">Ubah Password</button>              │   │
│  │  </form>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Security Best Practices

```
KEAMANAN AUTENTIKASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PASSWORD SECURITY                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Gunakan password_hash() dengan PASSWORD_DEFAULT             │   │
│  │  ✓ Minimal 8 karakter, recommend: huruf + angka + simbol       │   │
│  │  ✓ Jangan limit panjang password (bcrypt handle 72 char)       │   │
│  │  ✓ Jangan kirim password via email                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SESSION SECURITY                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ session_regenerate_id(true) setelah login                   │   │
│  │  ✓ Set session cookie: httponly, secure, samesite              │   │
│  │  ✓ Implementasi session timeout                                │   │
│  │  ✓ Hapus session saat logout                                   │   │
│  │                                                                  │   │
│  │  session_set_cookie_params([                                    │   │
│  │      'lifetime' => 0,       // Sampai browser tutup            │   │
│  │      'path' => '/',                                            │   │
│  │      'secure' => true,      // HTTPS only                      │   │
│  │      'httponly' => true,    // Tidak bisa akses via JS         │   │
│  │      'samesite' => 'Strict' // CSRF protection                 │   │
│  │  ]);                                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. BRUTE FORCE PROTECTION                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Rate limiting (batasi percobaan login)                      │   │
│  │  ✓ Account lockout setelah N kali gagal                        │   │
│  │  ✓ CAPTCHA setelah beberapa kali gagal                         │   │
│  │  ✓ Delay response pada login gagal                             │   │
│  │                                                                  │   │
│  │  // Contoh sederhana rate limiting                             │   │
│  │  if ($_SESSION['login_attempts'] >= 5) {                       │   │
│  │      $lastAttempt = $_SESSION['last_attempt'];                 │   │
│  │      if (time() - $lastAttempt < 300) { // 5 menit            │   │
│  │          die("Too many attempts. Try again later.");          │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. GENERAL SECURITY                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Gunakan HTTPS                                               │   │
│  │  ✓ Escape output dengan htmlspecialchars()                     │   │
│  │  ✓ Gunakan prepared statements                                 │   │
│  │  ✓ Jangan tampilkan error detail ke user                      │   │
│  │  ✓ Log failed login attempts                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. AUTHENTICATION vs AUTHORIZATION                                     │
│     • Authentication: Verifikasi identitas (siapa Anda?)              │
│     • Authorization: Hak akses (apa yang boleh dilakukan?)            │
│                                                                         │
│  2. PASSWORD HASHING                                                    │
│     • password_hash() untuk hash                                       │
│     • password_verify() untuk verifikasi                               │
│     • JANGAN simpan password plain text!                               │
│                                                                         │
│  3. SESSION MANAGEMENT                                                  │
│     • session_regenerate_id() setelah login                           │
│     • Simpan user_id, role, login_time                                 │
│     • Hapus session saat logout                                        │
│                                                                         │
│  4. REMEMBER ME                                                         │
│     • Generate token unik                                              │
│     • Hash token sebelum simpan di database                            │
│     • Simpan user_id:token di cookie                                   │
│     • Regenerate token setiap auto login                               │
│                                                                         │
│  5. ROLE-BASED ACCESS                                                   │
│     • Simpan role di session                                           │
│     • Cek role di halaman protected                                    │
│     • Helper functions: isLoggedIn(), isAdmin()                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Latihan

```
LATIHAN

1. Buat sistem autentikasi lengkap:
   - Register dengan validasi email unik
   - Login dengan password_verify
   - Logout dengan hapus session
   - Protected dashboard

2. Implementasi role-based access:
   - Admin bisa akses semua
   - Editor bisa akses /editor/
   - User hanya bisa akses /dashboard/

3. Buat fitur "Remember Me":
   - Checkbox di form login
   - Cookie tersimpan 30 hari
   - Auto login jika ada cookie valid

4. Buat fitur ganti password:
   - Validasi password lama
   - Password baru minimal 8 karakter
   - Konfirmasi password baru

5. Implementasi brute force protection:
   - Catat percobaan login gagal
   - Lockout setelah 5 kali gagal
   - Unlock setelah 15 menit

6. Buat halaman lupa password (sederhana):
   - Form input email
   - Generate token reset
   - Kirim link reset (simulasi)
   - Form reset password
```

---

## 15. Referensi

1. PHP Password Functions - https://www.php.net/manual/en/book.password.php
2. OWASP Authentication Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
3. PHP Session Security - https://www.php.net/manual/en/session.security.php

---

## 16. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Upload File & Gambar**
- Form upload file
- Validasi file (tipe, ukuran)
- Menyimpan file ke server
- Menampilkan gambar
- Security considerations
