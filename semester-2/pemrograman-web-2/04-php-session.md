# Session dan Cookie
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** session, cookie, stateless, login, authentication, state management

---

## 1. Pendahuluan

```
MASALAH: HTTP ADALAH STATELESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STATELESS = Server tidak "mengingat" client                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   User              Server                                      │   │
│  │    │                   │                                        │   │
│  │    │ Request 1         │                                        │   │
│  │    │ "Saya Budi"       │                                        │   │
│  │    │──────────────────→│                                        │   │
│  │    │                   │ "OK, halo Budi"                       │   │
│  │    │←──────────────────│                                        │   │
│  │    │                   │                                        │   │
│  │    │ Request 2         │                                        │   │
│  │    │ "Tampilkan profil"│                                        │   │
│  │    │──────────────────→│                                        │   │
│  │    │                   │ "Profil siapa??"                      │   │
│  │    │←──────────────────│ (Server lupa!)                        │   │
│  │    │                   │                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MASALAH NYATA:                                                         │
│  • Bagaimana website "ingat" kita sudah login?                        │
│  • Bagaimana shopping cart menyimpan barang?                          │
│  • Bagaimana preferensi user tersimpan?                               │
│                                                                         │
│  SOLUSI: SESSION dan COOKIE                                             │
│                                                                         │
│  ┌───────────────────┐    ┌───────────────────┐                        │
│  │      SESSION      │    │      COOKIE       │                        │
│  │  Disimpan di      │    │  Disimpan di      │                        │
│  │  SERVER           │    │  BROWSER/CLIENT   │                        │
│  └───────────────────┘    └───────────────────┘                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Session

```
SESSION - STATE DI SERVER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CARA KERJA SESSION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Browser                              Server                   │   │
│  │      │                                    │                     │   │
│  │      │  1. Request (pertama kali)        │                     │   │
│  │      │───────────────────────────────────→│                     │   │
│  │      │                                    │                     │   │
│  │      │                                    │ 2. Buat Session ID  │   │
│  │      │                                    │    ABCD1234         │   │
│  │      │                                    │                     │   │
│  │      │  3. Response + Set-Cookie          │                     │   │
│  │      │     PHPSESSID=ABCD1234            │                     │   │
│  │      │←───────────────────────────────────│                     │   │
│  │      │                                    │                     │   │
│  │      │  4. Request berikutnya            │                     │   │
│  │      │     Cookie: PHPSESSID=ABCD1234    │                     │   │
│  │      │───────────────────────────────────→│                     │   │
│  │      │                                    │                     │   │
│  │      │                                    │ 5. Server cari data │   │
│  │      │                                    │    session ABCD1234 │   │
│  │      │                                    │                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENYIMPANAN SESSION:                                                   │
│  • Default: File di server (folder tmp/sess_*)                        │
│  • Bisa juga: Database, Redis, Memcached                               │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Data aman di server (user tidak bisa manipulasi)                   │
│  • Berakhir saat browser ditutup (default)                            │
│  • Kapasitas lebih besar                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Memulai Session

```
MEMULAI DAN MENGGUNAKAN SESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  session_start() - WAJIB DI SETIAP FILE YANG PAKAI SESSION             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // HARUS di paling awal, sebelum output HTML apapun!          │   │
│  │  session_start();                                               │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  ...                                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENYIMPAN DATA KE SESSION:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Menyimpan data                                              │   │
│  │  $_SESSION['username'] = "budi";                                │   │
│  │  $_SESSION['user_id'] = 123;                                    │   │
│  │  $_SESSION['is_logged_in'] = true;                              │   │
│  │  $_SESSION['cart'] = ['item1', 'item2', 'item3'];              │   │
│  │                                                                  │   │
│  │  echo "Session tersimpan!";                                     │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAMBIL DATA DARI SESSION:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Cek dan ambil data                                         │   │
│  │  if (isset($_SESSION['username'])) {                            │   │
│  │      echo "Halo, " . $_SESSION['username'];                     │   │
│  │  } else {                                                       │   │
│  │      echo "Anda belum login";                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Menggunakan null coalescing                                │   │
│  │  $username = $_SESSION['username'] ?? 'Guest';                  │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Menghapus Session

```
MENGHAPUS SESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGHAPUS SATU DATA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Hapus satu variabel session                                │   │
│  │  unset($_SESSION['username']);                                  │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGHAPUS SEMUA DATA (LOGOUT):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // logout.php                                                  │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Cara 1: Hapus semua variabel session                       │   │
│  │  $_SESSION = [];                                                │   │
│  │                                                                  │   │
│  │  // Cara 2: Destroy session (lebih lengkap)                    │   │
│  │  session_unset();      // Hapus semua variabel                 │   │
│  │  session_destroy();    // Hapus session file                   │   │
│  │                                                                  │   │
│  │  // Hapus cookie session (optional, tapi recommended)          │   │
│  │  if (ini_get("session.use_cookies")) {                          │   │
│  │      $params = session_get_cookie_params();                     │   │
│  │      setcookie(session_name(), '', time() - 42000,             │   │
│  │          $params["path"], $params["domain"],                   │   │
│  │          $params["secure"], $params["httponly"]                │   │
│  │      );                                                         │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Redirect ke halaman login                                  │   │
│  │  header("Location: login.php");                                 │   │
│  │  exit;                                                          │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Contoh Login dengan Session

```
IMPLEMENTASI LOGIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: login.php                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Jika sudah login, redirect ke dashboard                    │   │
│  │  if (isset($_SESSION['is_logged_in'])) {                        │   │
│  │      header("Location: dashboard.php");                         │   │
│  │      exit;                                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  $error = "";                                                   │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      $username = $_POST['username'] ?? '';                     │   │
│  │      $password = $_POST['password'] ?? '';                     │   │
│  │                                                                  │   │
│  │      // Simulasi cek database (nanti pakai MySQL)              │   │
│  │      if ($username === "admin" && $password === "123456") {    │   │
│  │                                                                  │   │
│  │          // Login berhasil - set session                       │   │
│  │          $_SESSION['is_logged_in'] = true;                     │   │
│  │          $_SESSION['username'] = $username;                    │   │
│  │          $_SESSION['user_id'] = 1;                             │   │
│  │          $_SESSION['login_time'] = time();                     │   │
│  │                                                                  │   │
│  │          header("Location: dashboard.php");                     │   │
│  │          exit;                                                  │   │
│  │      } else {                                                   │   │
│  │          $error = "Username atau password salah!";             │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head><title>Login</title></head>                              │   │
│  │  <body>                                                         │   │
│  │      <h1>Login</h1>                                             │   │
│  │                                                                  │   │
│  │      <?php if ($error): ?>                                      │   │
│  │          <p style="color:red"><?= $error ?></p>                │   │
│  │      <?php endif; ?>                                            │   │
│  │                                                                  │   │
│  │      <form method="POST">                                       │   │
│  │          <input type="text" name="username"                    │   │
│  │                 placeholder="Username" required><br>           │   │
│  │          <input type="password" name="password"                │   │
│  │                 placeholder="Password" required><br>           │   │
│  │          <button type="submit">Login</button>                  │   │
│  │      </form>                                                    │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE: dashboard.php                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Proteksi halaman - cek login                               │   │
│  │  if (!isset($_SESSION['is_logged_in'])) {                       │   │
│  │      header("Location: login.php");                             │   │
│  │      exit;                                                      │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <body>                                                         │   │
│  │      <h1>Dashboard</h1>                                         │   │
│  │      <p>Selamat datang, <?= $_SESSION['username'] ?>!</p>      │   │
│  │      <p>User ID: <?= $_SESSION['user_id'] ?></p>               │   │
│  │      <a href="logout.php">Logout</a>                           │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Cookie

```
COOKIE - STATE DI BROWSER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK COOKIE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Disimpan di BROWSER user                                    │   │
│  │  • Dikirim otomatis ke server setiap request                   │   │
│  │  • Punya waktu expired                                         │   │
│  │  • Max size: ~4KB per cookie                                   │   │
│  │  • User bisa melihat/menghapus/memanipulasi                    │   │
│  │  • JANGAN simpan data sensitif!                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMBUAT COOKIE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // setcookie(name, value, expire, path, domain, secure, httponly)│ │
│  │                                                                  │   │
│  │  // Cookie sederhana (expired saat browser ditutup)            │   │
│  │  setcookie("username", "budi");                                 │   │
│  │                                                                  │   │
│  │  // Cookie dengan expired time (1 hari)                        │   │
│  │  setcookie("theme", "dark", time() + (86400 * 1));             │   │
│  │                                                                  │   │
│  │  // Cookie dengan semua parameter                              │   │
│  │  setcookie(                                                     │   │
│  │      "remember_token",    // name                              │   │
│  │      "abc123xyz",         // value                              │   │
│  │      time() + (86400*30), // expire: 30 hari                   │   │
│  │      "/",                 // path: seluruh website             │   │
│  │      "",                  // domain                            │   │
│  │      true,                // secure: hanya HTTPS               │   │
│  │      true                 // httponly: tidak bisa JS           │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  │  // PHP 7.3+ - Menggunakan array                               │   │
│  │  setcookie("name", "value", [                                   │   │
│  │      'expires' => time() + 86400,                              │   │
│  │      'path' => '/',                                            │   │
│  │      'secure' => true,                                         │   │
│  │      'httponly' => true,                                       │   │
│  │      'samesite' => 'Strict'   // atau 'Lax'                   │   │
│  │  ]);                                                            │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  PENTING: setcookie() harus sebelum output HTML apapun!        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Membaca dan Menghapus Cookie

```
MEMBACA DAN MENGHAPUS COOKIE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MEMBACA COOKIE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Cek apakah cookie ada                                      │   │
│  │  if (isset($_COOKIE['username'])) {                             │   │
│  │      echo "Halo, " . $_COOKIE['username'];                      │   │
│  │  } else {                                                       │   │
│  │      echo "Cookie tidak ditemukan";                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Menggunakan null coalescing                                │   │
│  │  $theme = $_COOKIE['theme'] ?? 'light';                         │   │
│  │  echo "Theme: $theme";                                          │   │
│  │                                                                  │   │
│  │  // Melihat semua cookie                                       │   │
│  │  print_r($_COOKIE);                                             │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGHAPUS COOKIE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Set expired time ke masa lalu                              │   │
│  │  setcookie("username", "", time() - 3600);                      │   │
│  │                                                                  │   │
│  │  // Atau dengan unset (tidak langsung dihapus dari browser)    │   │
│  │  unset($_COOKIE['username']);                                   │   │
│  │                                                                  │   │
│  │  // Cara lengkap (dengan path yang sama)                       │   │
│  │  setcookie("username", "", time() - 3600, "/");                │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN:                                                               │
│  • Cookie yang baru diset TIDAK langsung tersedia di $_COOKIE          │
│  • Baru tersedia di REQUEST BERIKUTNYA                                 │
│  • Ini karena cookie dikirim dari browser ke server                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Session vs Cookie

```
PERBANDINGAN SESSION vs COOKIE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬─────────────────┬─────────────────────┐       │
│  │      ASPEK          │    SESSION      │      COOKIE         │       │
│  ├─────────────────────┼─────────────────┼─────────────────────┤       │
│  │ Penyimpanan         │ Server          │ Browser (Client)    │       │
│  │ Kapasitas           │ Tidak terbatas  │ ~4KB per cookie     │       │
│  │ Keamanan            │ Lebih aman      │ Kurang aman         │       │
│  │ Lifetime            │ Sampai browser  │ Bisa permanen       │       │
│  │                     │ ditutup         │                     │       │
│  │ User akses          │ Tidak           │ Ya (bisa diedit)    │       │
│  │ Beban               │ Server          │ Bandwidth           │       │
│  │ Fungsi di PHP       │ $_SESSION       │ $_COOKIE            │       │
│  └─────────────────────┴─────────────────┴─────────────────────┘       │
│                                                                         │
│  KAPAN GUNAKAN APA?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SESSION:                                                       │   │
│  │  ✓ Login status                                                │   │
│  │  ✓ User ID & role                                              │   │
│  │  ✓ Shopping cart                                               │   │
│  │  ✓ Data sensitif                                               │   │
│  │  ✓ Form data multi-step                                        │   │
│  │                                                                  │   │
│  │  COOKIE:                                                        │   │
│  │  ✓ Remember me (token)                                         │   │
│  │  ✓ User preferences (theme, language)                          │   │
│  │  ✓ Tracking (analytics, ads)                                   │   │
│  │  ✓ Data yang perlu bertahan lama                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMBINASI SESSION + COOKIE:                                            │
│  • Session untuk data sensitif                                         │
│  • Cookie untuk "Remember Me" feature                                  │
│  • Cookie menyimpan token, session menyimpan user data                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Remember Me

```
IMPLEMENTASI REMEMBER ME

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. User login dengan "Remember Me" dicentang                  │   │
│  │  2. Buat token unik, simpan di database                        │   │
│  │  3. Simpan token di COOKIE (30 hari)                           │   │
│  │  4. Saat user kembali, cek cookie token                        │   │
│  │  5. Jika valid, login otomatis                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LOGIN DENGAN REMEMBER ME:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      $username = $_POST['username'];                            │   │
│  │      $password = $_POST['password'];                            │   │
│  │      $remember = isset($_POST['remember']);                     │   │
│  │                                                                  │   │
│  │      // Verifikasi login (nanti dari database)                 │   │
│  │      if ($username === "admin" && $password === "123456") {    │   │
│  │                                                                  │   │
│  │          // Set session                                         │   │
│  │          $_SESSION['is_logged_in'] = true;                     │   │
│  │          $_SESSION['username'] = $username;                    │   │
│  │                                                                  │   │
│  │          // Jika remember me                                   │   │
│  │          if ($remember) {                                       │   │
│  │              // Buat token unik                                │   │
│  │              $token = bin2hex(random_bytes(32));               │   │
│  │                                                                  │   │
│  │              // Simpan token di database (nanti)               │   │
│  │              // saveRememberToken($user_id, $token);           │   │
│  │                                                                  │   │
│  │              // Simpan di cookie (30 hari)                     │   │
│  │              setcookie(                                         │   │
│  │                  "remember_token",                             │   │
│  │                  $token,                                       │   │
│  │                  time() + (86400 * 30),                        │   │
│  │                  "/",                                          │   │
│  │                  "",                                           │   │
│  │                  true,   // secure (HTTPS)                     │   │
│  │                  true    // httponly                           │   │
│  │              );                                                 │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          header("Location: dashboard.php");                     │   │
│  │          exit;                                                  │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <form method="POST">                                           │   │
│  │      <input type="text" name="username" required>              │   │
│  │      <input type="password" name="password" required>          │   │
│  │      <label>                                                    │   │
│  │          <input type="checkbox" name="remember"> Remember Me   │   │
│  │      </label>                                                   │   │
│  │      <button type="submit">Login</button>                      │   │
│  │  </form>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AUTO LOGIN DENGAN COOKIE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // Di awal setiap protected page                              │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Jika belum login tapi ada remember token                   │   │
│  │  if (!isset($_SESSION['is_logged_in']) &&                      │   │
│  │       isset($_COOKIE['remember_token'])) {                      │   │
│  │                                                                  │   │
│  │      $token = $_COOKIE['remember_token'];                       │   │
│  │                                                                  │   │
│  │      // Cari user berdasarkan token (dari database)            │   │
│  │      // $user = findUserByToken($token);                       │   │
│  │                                                                  │   │
│  │      // if ($user) {                                           │   │
│  │      //     $_SESSION['is_logged_in'] = true;                  │   │
│  │      //     $_SESSION['username'] = $user['username'];         │   │
│  │      // }                                                      │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Session Configuration

```
KONFIGURASI SESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  php.ini SETTINGS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  session.name = PHPSESSID          ; Nama cookie session       │   │
│  │  session.save_path = "/tmp"         ; Folder penyimpanan       │   │
│  │  session.gc_maxlifetime = 1440      ; Lifetime (24 menit)      │   │
│  │  session.cookie_lifetime = 0        ; 0 = sampai browser tutup │   │
│  │  session.cookie_secure = 1          ; Hanya HTTPS              │   │
│  │  session.cookie_httponly = 1        ; Tidak bisa JS            │   │
│  │  session.cookie_samesite = Strict   ; CSRF protection          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGUBAH KONFIGURASI VIA PHP:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // SEBELUM session_start()!                                   │   │
│  │                                                                  │   │
│  │  // Ubah nama cookie session                                   │   │
│  │  session_name("MYAPP_SESSION");                                 │   │
│  │                                                                  │   │
│  │  // Set lifetime (dalam detik)                                 │   │
│  │  ini_set('session.gc_maxlifetime', 3600);   // 1 jam           │   │
│  │                                                                  │   │
│  │  // Set cookie params                                          │   │
│  │  session_set_cookie_params([                                    │   │
│  │      'lifetime' => 3600,                                       │   │
│  │      'path' => '/',                                            │   │
│  │      'domain' => '',                                           │   │
│  │      'secure' => true,                                         │   │
│  │      'httponly' => true,                                       │   │
│  │      'samesite' => 'Strict'                                    │   │
│  │  ]);                                                            │   │
│  │                                                                  │   │
│  │  // Baru start session                                         │   │
│  │  session_start();                                               │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI SESSION LAINNYA:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  session_id()          // Mendapatkan session ID               │   │
│  │  session_regenerate_id(true)   // Ganti session ID (security) │   │
│  │  session_status()      // Status: NONE, ACTIVE, DISABLED       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Session Security

```
KEAMANAN SESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ANCAMAN KEAMANAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Session Hijacking                                          │   │
│  │     Attacker mencuri session ID user                           │   │
│  │                                                                  │   │
│  │  2. Session Fixation                                            │   │
│  │     Attacker memaksa user menggunakan session ID tertentu      │   │
│  │                                                                  │   │
│  │  3. XSS (Cross-Site Scripting)                                 │   │
│  │     JavaScript mencuri session cookie                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BEST PRACTICES:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // 1. Regenerate session ID setelah login                    │   │
│  │  session_regenerate_id(true);                                   │   │
│  │                                                                  │   │
│  │  // 2. Set cookie sebagai httponly (JS tidak bisa akses)       │   │
│  │  ini_set('session.cookie_httponly', 1);                         │   │
│  │                                                                  │   │
│  │  // 3. Set cookie sebagai secure (hanya HTTPS)                 │   │
│  │  ini_set('session.cookie_secure', 1);                           │   │
│  │                                                                  │   │
│  │  // 4. Set SameSite untuk cegah CSRF                           │   │
│  │  ini_set('session.cookie_samesite', 'Strict');                  │   │
│  │                                                                  │   │
│  │  // 5. Simpan IP dan User-Agent untuk verifikasi              │   │
│  │  $_SESSION['ip'] = $_SERVER['REMOTE_ADDR'];                     │   │
│  │  $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];        │   │
│  │                                                                  │   │
│  │  // Cek di setiap request                                      │   │
│  │  if ($_SESSION['ip'] !== $_SERVER['REMOTE_ADDR'] ||           │   │
│  │      $_SESSION['user_agent'] !== $_SERVER['HTTP_USER_AGENT']) {│   │
│  │      session_destroy();                                         │   │
│  │      die("Session invalid!");                                   │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SESSION TIMEOUT:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  $timeout = 30 * 60;  // 30 menit                              │   │
│  │                                                                  │   │
│  │  if (isset($_SESSION['last_activity']) &&                       │   │
│  │      (time() - $_SESSION['last_activity'] > $timeout)) {       │   │
│  │                                                                  │   │
│  │      session_unset();                                           │   │
│  │      session_destroy();                                         │   │
│  │      header("Location: login.php?expired=1");                   │   │
│  │      exit;                                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  $_SESSION['last_activity'] = time();                           │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Contoh Shopping Cart

```
SHOPPING CART DENGAN SESSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: products.php                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  // Inisialisasi cart                                          │   │
│  │  if (!isset($_SESSION['cart'])) {                               │   │
│  │      $_SESSION['cart'] = [];                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Data produk (simulasi database)                            │   │
│  │  $products = [                                                  │   │
│  │      1 => ['name' => 'Laptop', 'price' => 15000000],           │   │
│  │      2 => ['name' => 'Mouse', 'price' => 250000],              │   │
│  │      3 => ['name' => 'Keyboard', 'price' => 500000],           │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  │  // Handle add to cart                                         │   │
│  │  if (isset($_GET['add'])) {                                     │   │
│  │      $id = (int)$_GET['add'];                                  │   │
│  │      if (isset($products[$id])) {                               │   │
│  │          if (isset($_SESSION['cart'][$id])) {                   │   │
│  │              $_SESSION['cart'][$id]++;   // Tambah qty         │   │
│  │          } else {                                               │   │
│  │              $_SESSION['cart'][$id] = 1; // Item baru          │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │      header("Location: products.php");                          │   │
│  │      exit;                                                      │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <h1>Products</h1>                                              │   │
│  │  <?php foreach ($products as $id => $product): ?>              │   │
│  │      <div>                                                      │   │
│  │          <?= $product['name'] ?> -                             │   │
│  │          Rp <?= number_format($product['price']) ?>            │   │
│  │          <a href="?add=<?= $id ?>">Add to Cart</a>             │   │
│  │      </div>                                                     │   │
│  │  <?php endforeach; ?>                                           │   │
│  │                                                                  │   │
│  │  <a href="cart.php">View Cart                                  │   │
│  │      (<?= array_sum($_SESSION['cart']) ?> items)</a>           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE: cart.php                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  session_start();                                               │   │
│  │                                                                  │   │
│  │  $products = [                                                  │   │
│  │      1 => ['name' => 'Laptop', 'price' => 15000000],           │   │
│  │      2 => ['name' => 'Mouse', 'price' => 250000],              │   │
│  │      3 => ['name' => 'Keyboard', 'price' => 500000],           │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  │  // Handle remove                                               │   │
│  │  if (isset($_GET['remove'])) {                                  │   │
│  │      unset($_SESSION['cart'][(int)$_GET['remove']]);           │   │
│  │      header("Location: cart.php");                              │   │
│  │      exit;                                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  $total = 0;                                                    │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <h1>Shopping Cart</h1>                                         │   │
│  │  <table border="1">                                             │   │
│  │      <tr><th>Product</th><th>Qty</th><th>Price</th><th></th></tr>│  │
│  │      <?php foreach ($_SESSION['cart'] as $id => $qty): ?>      │   │
│  │          <?php $subtotal = $products[$id]['price'] * $qty; ?>  │   │
│  │          <?php $total += $subtotal; ?>                         │   │
│  │          <tr>                                                   │   │
│  │              <td><?= $products[$id]['name'] ?></td>            │   │
│  │              <td><?= $qty ?></td>                              │   │
│  │              <td>Rp <?= number_format($subtotal) ?></td>       │   │
│  │              <td><a href="?remove=<?= $id ?>">Remove</a></td>  │   │
│  │          </tr>                                                  │   │
│  │      <?php endforeach; ?>                                       │   │
│  │      <tr><td colspan="2">Total</td>                            │   │
│  │          <td>Rp <?= number_format($total) ?></td></tr>         │   │
│  │  </table>                                                       │   │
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
│  1. HTTP STATELESS                                                      │
│     • Server tidak ingat request sebelumnya                           │
│     • Solusi: Session dan Cookie                                       │
│                                                                         │
│  2. SESSION                                                             │
│     • Data disimpan di SERVER                                          │
│     • Diawali dengan session_start()                                   │
│     • Akses via $_SESSION                                              │
│     • Aman untuk data sensitif                                         │
│                                                                         │
│  3. COOKIE                                                              │
│     • Data disimpan di BROWSER                                         │
│     • Dibuat dengan setcookie()                                        │
│     • Akses via $_COOKIE                                               │
│     • Punya waktu expired                                              │
│     • User bisa manipulasi                                             │
│                                                                         │
│  4. USE CASES                                                           │
│     • Session: Login, cart, data sensitif                              │
│     • Cookie: Remember me, preferences, tracking                       │
│                                                                         │
│  5. KEAMANAN                                                            │
│     • Regenerate session ID setelah login                              │
│     • Gunakan httponly dan secure flags                               │
│     • Implementasi session timeout                                     │
│     • Validasi IP dan User-Agent                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Latihan

```
LATIHAN

1. Buat sistem login sederhana dengan:
   - Form login (username, password)
   - Protected dashboard (hanya setelah login)
   - Logout yang menghapus session
   - Tampilkan pesan "Session expired" jika login timeout

2. Buat counter pengunjung menggunakan session:
   - Hitung berapa kali user mengunjungi halaman
   - Reset counter dengan tombol

3. Buat fitur "Remember Me" pada form login:
   - Checkbox Remember Me
   - Cookie tersimpan 30 hari
   - Auto login jika cookie ada

4. Buat halaman setting dengan cookie:
   - Pilihan theme: Light/Dark
   - Pilihan language: ID/EN
   - Preferensi tersimpan dan aktif saat kunjungi lagi

5. Buat shopping cart sederhana:
   - List produk dengan tombol "Add to Cart"
   - Halaman cart dengan daftar item
   - Tombol remove item
   - Hitung total harga

6. Implementasi session security:
   - Session timeout 15 menit
   - Cek IP address
   - Regenerate session ID setelah login
```

---

## 15. Referensi

1. PHP Sessions - https://www.php.net/manual/en/book.session.php
2. PHP Cookies - https://www.php.net/manual/en/features.cookies.php
3. OWASP Session Management - https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

---

## 16. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**MySQL Dasar dan Query**
- Pengenalan database dan MySQL
- Membuat database dan tabel
- SQL: SELECT, INSERT, UPDATE, DELETE
- WHERE, ORDER BY, LIMIT
- JOIN antar tabel
