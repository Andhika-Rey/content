# PHP Form Handling ($_GET, $_POST)
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** form, GET, POST, validation, sanitization, superglobal

---

## 1. Pendahuluan

```
FORM HANDLING - INTERAKSI USER DENGAN SERVER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA FORM PENTING?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Form adalah JEMBATAN utama interaksi user dengan server       │   │
│  │                                                                  │   │
│  │  Contoh penggunaan:                                             │   │
│  │  • Login & Register                                             │   │
│  │  • Search box                                                   │   │
│  │  • Contact form                                                 │   │
│  │  • Checkout e-commerce                                          │   │
│  │  • Upload file                                                  │   │
│  │  • Comment system                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALUR FORM:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   [Browser]                      [Server]                       │   │
│  │       │                              │                          │   │
│  │       │  1. User isi form           │                          │   │
│  │       │  2. Klik submit             │                          │   │
│  │       │─────────────────────────────→│                          │   │
│  │       │     HTTP Request            │                          │   │
│  │       │     (GET/POST + data)       │                          │   │
│  │       │                              │                          │   │
│  │       │                              │ 3. PHP terima data       │   │
│  │       │                              │ 4. Proses/validasi       │   │
│  │       │                              │ 5. Simpan ke DB          │   │
│  │       │←─────────────────────────────│                          │   │
│  │       │     HTTP Response           │                          │   │
│  │       │     (HTML hasil)            │                          │   │
│  │       │                              │                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. HTML Form Dasar

```
HTML FORM ELEMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR FORM:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <form action="proses.php" method="POST">                       │   │
│  │                                                                  │   │
│  │      <!-- Text Input -->                                        │   │
│  │      <label>Nama:</label>                                       │   │
│  │      <input type="text" name="nama" placeholder="Nama Anda">   │   │
│  │                                                                  │   │
│  │      <!-- Email Input -->                                       │   │
│  │      <label>Email:</label>                                      │   │
│  │      <input type="email" name="email">                         │   │
│  │                                                                  │   │
│  │      <!-- Password -->                                          │   │
│  │      <label>Password:</label>                                   │   │
│  │      <input type="password" name="password">                   │   │
│  │                                                                  │   │
│  │      <!-- Number -->                                            │   │
│  │      <label>Umur:</label>                                       │   │
│  │      <input type="number" name="umur" min="1" max="100">       │   │
│  │                                                                  │   │
│  │      <!-- Textarea -->                                          │   │
│  │      <label>Pesan:</label>                                      │   │
│  │      <textarea name="pesan" rows="5"></textarea>               │   │
│  │                                                                  │   │
│  │      <!-- Submit Button -->                                     │   │
│  │      <button type="submit">Kirim</button>                      │   │
│  │                                                                  │   │
│  │  </form>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATRIBUT PENTING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  action   : URL tujuan data dikirim                            │   │
│  │  method   : GET atau POST                                       │   │
│  │  name     : Nama variabel untuk PHP                            │   │
│  │  value    : Nilai default/yang dikirim                         │   │
│  │  required : Wajib diisi                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Input Types

```
TIPE-TIPE INPUT HTML5

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEXT INPUTS:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <input type="text" name="nama">                                │   │
│  │  <input type="email" name="email">                              │   │
│  │  <input type="password" name="password">                        │   │
│  │  <input type="tel" name="telepon">                              │   │
│  │  <input type="url" name="website">                              │   │
│  │  <input type="search" name="cari">                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NUMBER & DATE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <input type="number" name="umur" min="0" max="100">           │   │
│  │  <input type="range" name="rating" min="1" max="10">           │   │
│  │  <input type="date" name="tanggal">                             │   │
│  │  <input type="time" name="waktu">                               │   │
│  │  <input type="datetime-local" name="jadwal">                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SELECTION:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- Radio (pilih satu) -->                                    │   │
│  │  <input type="radio" name="gender" value="L"> Laki-laki        │   │
│  │  <input type="radio" name="gender" value="P"> Perempuan        │   │
│  │                                                                  │   │
│  │  <!-- Checkbox (pilih banyak) -->                               │   │
│  │  <input type="checkbox" name="hobby[]" value="baca"> Baca      │   │
│  │  <input type="checkbox" name="hobby[]" value="game"> Game      │   │
│  │  <input type="checkbox" name="hobby[]" value="musik"> Musik    │   │
│  │                                                                  │   │
│  │  <!-- Select/Dropdown -->                                       │   │
│  │  <select name="kota">                                           │   │
│  │      <option value="">Pilih Kota</option>                      │   │
│  │      <option value="jakarta">Jakarta</option>                  │   │
│  │      <option value="bandung">Bandung</option>                  │   │
│  │      <option value="surabaya">Surabaya</option>                │   │
│  │  </select>                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OTHER:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <input type="file" name="foto">                                │   │
│  │  <input type="hidden" name="user_id" value="123">              │   │
│  │  <input type="color" name="warna">                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Metode GET

```
METODE GET

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Data dikirim melalui URL (query string)                     │   │
│  │  • Terlihat di address bar browser                             │   │
│  │  • Limit data: ~2048 karakter                                  │   │
│  │  • Bisa di-bookmark                                             │   │
│  │  • Disimpan di browser history                                  │   │
│  │  • TIDAK cocok untuk data sensitif                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH FORM:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- search.html -->                                           │   │
│  │  <form action="hasil.php" method="GET">                         │   │
│  │      <input type="text" name="keyword">                         │   │
│  │      <select name="kategori">                                   │   │
│  │          <option value="produk">Produk</option>                │   │
│  │          <option value="artikel">Artikel</option>              │   │
│  │      </select>                                                  │   │
│  │      <button type="submit">Cari</button>                       │   │
│  │  </form>                                                        │   │
│  │                                                                  │   │
│  │  URL hasil: hasil.php?keyword=laptop&kategori=produk           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAMBIL DATA DI PHP:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // hasil.php                                                   │   │
│  │                                                                  │   │
│  │  // Cek apakah parameter ada                                   │   │
│  │  if (isset($_GET['keyword'])) {                                 │   │
│  │      $keyword = $_GET['keyword'];                               │   │
│  │      $kategori = $_GET['kategori'];                             │   │
│  │                                                                  │   │
│  │      echo "Mencari: $keyword";                                  │   │
│  │      echo "Kategori: $kategori";                                │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN GET:                                                          │
│  • Search/pencarian                                                    │
│  • Filter produk                                                       │
│  • Pagination (halaman)                                                │
│  • Sorting data                                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Metode POST

```
METODE POST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Data dikirim di body HTTP request                           │   │
│  │  • TIDAK terlihat di URL                                       │   │
│  │  • Tidak ada limit data (praktis)                              │   │
│  │  • TIDAK bisa di-bookmark                                      │   │
│  │  • Tidak disimpan di browser history                           │   │
│  │  • Lebih cocok untuk data sensitif                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH FORM LOGIN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- login.html -->                                            │   │
│  │  <form action="proses_login.php" method="POST">                 │   │
│  │      <label>Username:</label>                                   │   │
│  │      <input type="text" name="username" required>              │   │
│  │                                                                  │   │
│  │      <label>Password:</label>                                   │   │
│  │      <input type="password" name="password" required>          │   │
│  │                                                                  │   │
│  │      <button type="submit">Login</button>                      │   │
│  │  </form>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAMBIL DATA DI PHP:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  // proses_login.php                                            │   │
│  │                                                                  │   │
│  │  // Cek method POST                                             │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │                                                                  │   │
│  │      $username = $_POST['username'];                            │   │
│  │      $password = $_POST['password'];                            │   │
│  │                                                                  │   │
│  │      // Proses login...                                         │   │
│  │      if ($username == "admin" && $password == "123456") {       │   │
│  │          echo "Login berhasil!";                                │   │
│  │      } else {                                                   │   │
│  │          echo "Username atau password salah!";                  │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN POST:                                                         │
│  • Login & Register                                                    │
│  • Mengirim data sensitif                                              │
│  • Upload file                                                         │
│  • Menyimpan data ke database                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. GET vs POST

```
PERBANDINGAN GET vs POST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬─────────────────┬─────────────────────┐       │
│  │      ASPEK          │       GET       │        POST         │       │
│  ├─────────────────────┼─────────────────┼─────────────────────┤       │
│  │ Data di URL         │ Ya              │ Tidak               │       │
│  │ Limit data          │ ~2KB            │ Tidak terbatas      │       │
│  │ Security            │ Kurang aman     │ Lebih aman          │       │
│  │ Bookmark            │ Bisa            │ Tidak bisa          │       │
│  │ Cache               │ Ya              │ Tidak               │       │
│  │ Back button         │ Aman            │ Warning resend      │       │
│  │ Idempotent          │ Ya              │ Tidak               │       │
│  │ Superglobal         │ $_GET           │ $_POST              │       │
│  └─────────────────────┴─────────────────┴─────────────────────┘       │
│                                                                         │
│  KAPAN GUNAKAN APA?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  GET:                                                           │   │
│  │  ✓ Pencarian/search                                            │   │
│  │  ✓ Filter & sorting                                            │   │
│  │  ✓ Pagination                                                  │   │
│  │  ✓ Link yang bisa di-share                                     │   │
│  │                                                                  │   │
│  │  POST:                                                          │   │
│  │  ✓ Login/Register                                              │   │
│  │  ✓ Data sensitif (password, kartu kredit)                     │   │
│  │  ✓ Upload file                                                 │   │
│  │  ✓ Mengubah data di database                                   │   │
│  │  ✓ Form dengan banyak data                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN PENTING:                                                       │
│  POST bukan berarti AMAN! Data POST masih bisa dilihat dengan         │
│  developer tools. Untuk keamanan, gunakan HTTPS.                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Superglobal Variables

```
PHP SUPERGLOBAL VARIABLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SUPERGLOBAL = Variabel yang bisa diakses dari mana saja              │
│                                                                         │
│  DAFTAR SUPERGLOBAL:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $_GET       : Data dari URL (query string)                    │   │
│  │  $_POST      : Data dari form method POST                      │   │
│  │  $_REQUEST   : Gabungan GET, POST, COOKIE                     │   │
│  │  $_SERVER    : Informasi server dan request                   │   │
│  │  $_FILES     : Data file yang diupload                         │   │
│  │  $_SESSION   : Data session                                    │   │
│  │  $_COOKIE    : Data cookie                                     │   │
│  │  $_ENV       : Environment variables                           │   │
│  │  $GLOBALS    : Semua variabel global                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  $_SERVER YANG SERING DIGUNAKAN:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $_SERVER['REQUEST_METHOD']   // GET atau POST                 │   │
│  │  $_SERVER['PHP_SELF']         // Path file PHP saat ini       │   │
│  │  $_SERVER['HTTP_HOST']        // Domain (localhost)            │   │
│  │  $_SERVER['DOCUMENT_ROOT']    // Root folder                   │   │
│  │  $_SERVER['HTTP_USER_AGENT']  // Info browser user            │   │
│  │  $_SERVER['REMOTE_ADDR']      // IP address user              │   │
│  │  $_SERVER['QUERY_STRING']     // Query string URL             │   │
│  │                                                                  │   │
│  │  // Contoh penggunaan                                          │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      // Proses data POST                                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Validasi Form

```
VALIDASI INPUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA VALIDASI PENTING?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mencegah data kosong/tidak valid                            │   │
│  │  • Keamanan (mencegah injection)                               │   │
│  │  • Konsistensi data                                             │   │
│  │  • User experience yang baik                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VALIDASI DASAR:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $errors = [];                                                  │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │                                                                  │   │
│  │      // Cek apakah input ada dan tidak kosong                  │   │
│  │      if (empty($_POST['nama'])) {                               │   │
│  │          $errors[] = "Nama wajib diisi";                       │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Validasi email                                          │   │
│  │      if (empty($_POST['email'])) {                              │   │
│  │          $errors[] = "Email wajib diisi";                      │   │
│  │      } elseif (!filter_var($_POST['email'], FILTER_VALIDATE_EMAIL)) {│
│  │          $errors[] = "Format email tidak valid";               │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Validasi umur (harus angka, range tertentu)            │   │
│  │      $umur = $_POST['umur'];                                    │   │
│  │      if (!is_numeric($umur) || $umur < 1 || $umur > 120) {     │   │
│  │          $errors[] = "Umur harus angka 1-120";                 │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Validasi password                                       │   │
│  │      if (strlen($_POST['password']) < 8) {                      │   │
│  │          $errors[] = "Password minimal 8 karakter";            │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Jika tidak ada error                                    │   │
│  │      if (empty($errors)) {                                      │   │
│  │          // Proses data...                                     │   │
│  │          echo "Data valid!";                                    │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENAMPILKAN ERROR:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php if (!empty($errors)): ?>                                 │   │
│  │      <div class="errors">                                       │   │
│  │          <ul>                                                   │   │
│  │              <?php foreach ($errors as $error): ?>              │   │
│  │                  <li><?= htmlspecialchars($error) ?></li>      │   │
│  │              <?php endforeach; ?>                               │   │
│  │          </ul>                                                  │   │
│  │      </div>                                                     │   │
│  │  <?php endif; ?>                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Sanitasi Input

```
SANITASI INPUT - KEAMANAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BAHAYA INPUT TIDAK DISANITASI:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  XSS (Cross-Site Scripting):                                   │   │
│  │  User input: <script>alert('Hacked!')</script>                 │   │
│  │                                                                  │   │
│  │  SQL Injection:                                                │   │
│  │  User input: ' OR '1'='1                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI SANITASI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // htmlspecialchars - mencegah XSS                            │   │
│  │  $nama = htmlspecialchars($_POST['nama'], ENT_QUOTES, 'UTF-8');│   │
│  │  // <script> menjadi &lt;script&gt;                           │   │
│  │                                                                  │   │
│  │  // trim - hapus spasi di awal/akhir                           │   │
│  │  $email = trim($_POST['email']);                                │   │
│  │                                                                  │   │
│  │  // stripslashes - hapus backslash                             │   │
│  │  $data = stripslashes($_POST['data']);                          │   │
│  │                                                                  │   │
│  │  // strip_tags - hapus tag HTML                                │   │
│  │  $komentar = strip_tags($_POST['komentar']);                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI HELPER UNTUK SANITASI:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  function sanitize($data) {                                     │   │
│  │      $data = trim($data);                                       │   │
│  │      $data = stripslashes($data);                               │   │
│  │      $data = htmlspecialchars($data, ENT_QUOTES, 'UTF-8');     │   │
│  │      return $data;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Penggunaan                                                  │   │
│  │  $nama = sanitize($_POST['nama']);                              │   │
│  │  $email = sanitize($_POST['email']);                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  filter_var UNTUK VALIDASI & SANITASI:                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Sanitasi                                                    │   │
│  │  $email = filter_var($email, FILTER_SANITIZE_EMAIL);           │   │
│  │  $url = filter_var($url, FILTER_SANITIZE_URL);                 │   │
│  │  $int = filter_var($angka, FILTER_SANITIZE_NUMBER_INT);        │   │
│  │                                                                  │   │
│  │  // Validasi                                                    │   │
│  │  if (filter_var($email, FILTER_VALIDATE_EMAIL)) {               │   │
│  │      echo "Email valid";                                        │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  if (filter_var($url, FILTER_VALIDATE_URL)) {                   │   │
│  │      echo "URL valid";                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Form Lengkap dengan Validasi

```
CONTOH FORM LENGKAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: register.php                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $errors = [];                                                  │   │
│  │  $nama = $email = $password = "";                               │   │
│  │                                                                  │   │
│  │  function sanitize($data) {                                     │   │
│  │      return htmlspecialchars(trim($data), ENT_QUOTES, 'UTF-8');│   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │                                                                  │   │
│  │      // Sanitasi                                                │   │
│  │      $nama = sanitize($_POST['nama'] ?? '');                   │   │
│  │      $email = sanitize($_POST['email'] ?? '');                 │   │
│  │      $password = $_POST['password'] ?? '';                     │   │
│  │                                                                  │   │
│  │      // Validasi nama                                           │   │
│  │      if (empty($nama)) {                                        │   │
│  │          $errors['nama'] = "Nama wajib diisi";                 │   │
│  │      } elseif (strlen($nama) < 3) {                            │   │
│  │          $errors['nama'] = "Nama minimal 3 karakter";          │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Validasi email                                          │   │
│  │      if (empty($email)) {                                       │   │
│  │          $errors['email'] = "Email wajib diisi";               │   │
│  │      } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {   │   │
│  │          $errors['email'] = "Format email tidak valid";        │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Validasi password                                       │   │
│  │      if (empty($password)) {                                    │   │
│  │          $errors['password'] = "Password wajib diisi";         │   │
│  │      } elseif (strlen($password) < 8) {                        │   │
│  │          $errors['password'] = "Password minimal 8 karakter";  │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Jika valid                                              │   │
│  │      if (empty($errors)) {                                      │   │
│  │          // Simpan ke database...                              │   │
│  │          echo "Registrasi berhasil!";                          │   │
│  │          exit;                                                  │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head><title>Register</title></head>                          │   │
│  │  <body>                                                         │   │
│  │      <h1>Form Registrasi</h1>                                   │   │
│  │                                                                  │   │
│  │      <form method="POST">                                       │   │
│  │          <div>                                                  │   │
│  │              <label>Nama:</label>                               │   │
│  │              <input type="text" name="nama"                    │   │
│  │                     value="<?= $nama ?>">                      │   │
│  │              <span class="error">                              │   │
│  │                  <?= $errors['nama'] ?? '' ?>                  │   │
│  │              </span>                                            │   │
│  │          </div>                                                 │   │
│  │                                                                  │   │
│  │          <div>                                                  │   │
│  │              <label>Email:</label>                              │   │
│  │              <input type="email" name="email"                  │   │
│  │                     value="<?= $email ?>">                     │   │
│  │              <span class="error">                              │   │
│  │                  <?= $errors['email'] ?? '' ?>                 │   │
│  │              </span>                                            │   │
│  │          </div>                                                 │   │
│  │                                                                  │   │
│  │          <div>                                                  │   │
│  │              <label>Password:</label>                           │   │
│  │              <input type="password" name="password">           │   │
│  │              <span class="error">                              │   │
│  │                  <?= $errors['password'] ?? '' ?>              │   │
│  │              </span>                                            │   │
│  │          </div>                                                 │   │
│  │                                                                  │   │
│  │          <button type="submit">Register</button>               │   │
│  │      </form>                                                    │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Handling Checkbox dan Select

```
CHECKBOX DAN SELECT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHECKBOX (Multiple Selection):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- HTML -->                                                  │   │
│  │  <label>Hobi:</label>                                           │   │
│  │  <input type="checkbox" name="hobi[]" value="baca"> Membaca    │   │
│  │  <input type="checkbox" name="hobi[]" value="musik"> Musik     │   │
│  │  <input type="checkbox" name="hobi[]" value="olahraga"> Olahraga│  │
│  │                                                                  │   │
│  │  <!-- PHP -->                                                   │   │
│  │  <?php                                                          │   │
│  │  if (isset($_POST['hobi'])) {                                   │   │
│  │      $hobi = $_POST['hobi'];  // Array!                        │   │
│  │                                                                  │   │
│  │      echo "Hobi Anda: ";                                        │   │
│  │      foreach ($hobi as $h) {                                    │   │
│  │          echo "$h, ";                                           │   │
│  │      }                                                          │   │
│  │      // Output: baca, musik,                                   │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SELECT DROPDOWN:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- HTML -->                                                  │   │
│  │  <select name="kota">                                           │   │
│  │      <option value="">-- Pilih Kota --</option>                │   │
│  │      <option value="jakarta">Jakarta</option>                  │   │
│  │      <option value="bandung">Bandung</option>                  │   │
│  │  </select>                                                      │   │
│  │                                                                  │   │
│  │  <!-- PHP -->                                                   │   │
│  │  <?php                                                          │   │
│  │  $kota = $_POST['kota'] ?? '';                                  │   │
│  │  if (empty($kota)) {                                            │   │
│  │      echo "Pilih kota!";                                        │   │
│  │  } else {                                                       │   │
│  │      echo "Kota: $kota";                                        │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SELECT MULTIPLE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <select name="bahasa[]" multiple>                              │   │
│  │      <option value="php">PHP</option>                          │   │
│  │      <option value="js">JavaScript</option>                    │   │
│  │      <option value="python">Python</option>                    │   │
│  │  </select>                                                      │   │
│  │                                                                  │   │
│  │  // PHP: $_POST['bahasa'] adalah array                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMPERTAHANKAN PILIHAN SETELAH SUBMIT:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php $kota = $_POST['kota'] ?? ''; ?>                         │   │
│  │                                                                  │   │
│  │  <select name="kota">                                           │   │
│  │      <option value="">-- Pilih --</option>                     │   │
│  │      <option value="jakarta"                                   │   │
│  │          <?= $kota == 'jakarta' ? 'selected' : '' ?>>          │   │
│  │          Jakarta                                                │   │
│  │      </option>                                                  │   │
│  │      <option value="bandung"                                   │   │
│  │          <?= $kota == 'bandung' ? 'selected' : '' ?>>          │   │
│  │          Bandung                                                │   │
│  │      </option>                                                  │   │
│  │  </select>                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. HTML FORM                                                           │
│     • action: URL tujuan                                               │
│     • method: GET atau POST                                            │
│     • name: identifier untuk PHP                                       │
│                                                                         │
│  2. GET vs POST                                                         │
│     ┌───────────┬───────────────────────────────────────┐             │
│     │ GET       │ Data di URL, untuk search/filter     │             │
│     │ POST      │ Data tersembunyi, untuk data sensitif│             │
│     └───────────┴───────────────────────────────────────┘             │
│                                                                         │
│  3. SUPERGLOBAL                                                         │
│     • $_GET, $_POST, $_REQUEST                                        │
│     • $_SERVER untuk info request                                      │
│                                                                         │
│  4. VALIDASI                                                            │
│     • empty() - cek kosong                                             │
│     • filter_var() - validasi format                                   │
│     • strlen(), is_numeric() - validasi lainnya                       │
│                                                                         │
│  5. SANITASI                                                            │
│     • htmlspecialchars() - mencegah XSS                               │
│     • trim() - hapus whitespace                                        │
│     • filter_var() dengan FILTER_SANITIZE_*                           │
│                                                                         │
│  6. BEST PRACTICES                                                      │
│     • Selalu validasi input                                            │
│     • Selalu sanitasi sebelum output                                   │
│     • Gunakan POST untuk data sensitif                                 │
│     • Tampilkan error message yang jelas                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Latihan

```
LATIHAN

1. Buat form pendaftaran mahasiswa dengan field:
   - Nama (wajib, min 3 karakter)
   - NIM (wajib, 8 digit angka)
   - Email (wajib, format valid)
   - Jurusan (dropdown: IF, TI, SI)
   - Hobi (checkbox: minimal pilih 1)
   Tampilkan data setelah submit.

2. Buat form kalkulator sederhana:
   - Input 2 angka
   - Pilih operasi (+, -, *, /)
   - Tampilkan hasil
   Gunakan metode GET.

3. Buat form pencarian produk:
   - Keyword (text)
   - Kategori (dropdown)
   - Range harga (min, max)
   - Sort by (nama, harga)
   Tampilkan parameter pencarian.

4. Buat form contact us dengan validasi:
   - Nama, Email, Subject, Pesan
   - Semua field wajib
   - Email harus valid
   - Pesan minimal 20 karakter

5. Buat form survei dengan:
   - Rating (1-5, radio button)
   - Pilihan produk (multiple checkbox)
   - Komentar (textarea)
   Simpan hasil ke dalam array dan tampilkan.
```

---

## 14. Referensi

1. PHP Documentation - https://www.php.net/manual/en/reserved.variables.post.php
2. W3Schools PHP Forms - https://www.w3schools.com/php/php_forms.asp
3. OWASP Input Validation - https://owasp.org/www-community/Input_Validation

---

## 15. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Session dan Cookie**
- Memahami stateless HTTP
- Membuat dan menggunakan session
- Membuat dan menggunakan cookie
- Perbedaan session vs cookie
- Implementasi "Remember Me"
