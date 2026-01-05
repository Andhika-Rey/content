# Upload File dan Gambar
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** file upload, image upload, validation, PHP, move_uploaded_file, security

---

## 1. Pendahuluan

```
FILE UPLOAD - KONSEP DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALUR UPLOAD FILE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   [Browser]                   [Server]                          │   │
│  │      │                           │                              │   │
│  │      │  1. User pilih file      │                              │   │
│  │      │                           │                              │   │
│  │      │  2. Form submit           │                              │   │
│  │      │ ─────────────────────────→│                              │   │
│  │      │  (multipart/form-data)    │                              │   │
│  │      │                           │                              │   │
│  │      │                      3. File masuk ke                    │   │
│  │      │                         temp folder                      │   │
│  │      │                           │                              │   │
│  │      │                      4. PHP proses:                      │   │
│  │      │                         - Validasi                       │   │
│  │      │                         - Pindahkan ke folder tujuan     │   │
│  │      │                           │                              │   │
│  │      │  5. Response              │                              │   │
│  │      │ ←─────────────────────────│                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEGUNAAN:                                                              │
│  • Upload foto profil                                                  │
│  • Upload dokumen (PDF, Word)                                          │
│  • Upload gambar produk                                                │
│  • Import data (CSV, Excel)                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Form Upload

```
HTML FORM UNTUK UPLOAD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORM UPLOAD SEDERHANA:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <form action="upload.php"                                      │   │
│  │        method="POST"                                            │   │
│  │        enctype="multipart/form-data">  ← WAJIB!                │   │
│  │                                                                  │   │
│  │      <label>Pilih File:</label>                                 │   │
│  │      <input type="file" name="myfile" required>                │   │
│  │                                                                  │   │
│  │      <button type="submit">Upload</button>                      │   │
│  │  </form>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATRIBUT PENTING:                                                       │
│  • method="POST" : Upload hanya bisa via POST                          │
│  • enctype="multipart/form-data" : WAJIB untuk upload file            │
│  • type="file" : Input untuk memilih file                              │
│                                                                         │
│  UPLOAD MULTIPLE FILES:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- multiple + array name -->                                 │   │
│  │  <input type="file" name="files[]" multiple>                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILTER TIPE FILE (HTML5):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- Hanya gambar -->                                          │   │
│  │  <input type="file" name="image" accept="image/*">             │   │
│  │                                                                  │   │
│  │  <!-- Hanya ekstensi tertentu -->                              │   │
│  │  <input type="file" accept=".jpg,.jpeg,.png,.gif">             │   │
│  │                                                                  │   │
│  │  <!-- Hanya PDF -->                                             │   │
│  │  <input type="file" accept="application/pdf">                  │   │
│  │                                                                  │   │
│  │  ⚠️ CATATAN: accept hanya filter di browser,                   │   │
│  │     TETAP validasi di server!                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. $_FILES Superglobal

```
$_FILES - DATA FILE YANG DIUPLOAD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR $_FILES:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <input type="file" name="myfile">                             │   │
│  │                                                                  │   │
│  │  $_FILES['myfile'] = [                                         │   │
│  │      'name'     => 'photo.jpg',      // Nama file asli         │   │
│  │      'type'     => 'image/jpeg',     // MIME type              │   │
│  │      'size'     => 123456,           // Ukuran (bytes)         │   │
│  │      'tmp_name' => '/tmp/phpABC123', // Lokasi temp            │   │
│  │      'error'    => 0                 // Error code             │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ERROR CODES:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  UPLOAD_ERR_OK         (0) : Berhasil                          │   │
│  │  UPLOAD_ERR_INI_SIZE   (1) : Melebihi upload_max_filesize      │   │
│  │  UPLOAD_ERR_FORM_SIZE  (2) : Melebihi MAX_FILE_SIZE di form    │   │
│  │  UPLOAD_ERR_PARTIAL    (3) : Upload tidak lengkap              │   │
│  │  UPLOAD_ERR_NO_FILE    (4) : Tidak ada file yang diupload      │   │
│  │  UPLOAD_ERR_NO_TMP_DIR (6) : Folder temp tidak ada             │   │
│  │  UPLOAD_ERR_CANT_WRITE (7) : Gagal tulis ke disk               │   │
│  │  UPLOAD_ERR_EXTENSION  (8) : PHP extension stop upload         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PENGGUNAAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      $file = $_FILES['myfile'];                                │   │
│  │                                                                  │   │
│  │      echo "Nama: " . $file['name'];                            │   │
│  │      echo "Size: " . $file['size'] . " bytes";                 │   │
│  │      echo "Type: " . $file['type'];                            │   │
│  │      echo "Temp: " . $file['tmp_name'];                        │   │
│  │      echo "Error: " . $file['error'];                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Upload Sederhana

```
PROSES UPLOAD DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: upload.php                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $message = '';                                                 │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      // Cek apakah ada file                                    │   │
│  │      if (isset($_FILES['myfile']) &&                           │   │
│  │          $_FILES['myfile']['error'] === UPLOAD_ERR_OK) {       │   │
│  │                                                                  │   │
│  │          $file = $_FILES['myfile'];                            │   │
│  │          $uploadDir = 'uploads/';                               │   │
│  │                                                                  │   │
│  │          // Buat folder jika belum ada                         │   │
│  │          if (!is_dir($uploadDir)) {                            │   │
│  │              mkdir($uploadDir, 0755, true);                    │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          // Path tujuan                                        │   │
│  │          $destination = $uploadDir . $file['name'];            │   │
│  │                                                                  │   │
│  │          // Pindahkan file dari temp ke folder tujuan          │   │
│  │          if (move_uploaded_file($file['tmp_name'], $destination)) {│ │
│  │              $message = "File berhasil diupload!";             │   │
│  │          } else {                                               │   │
│  │              $message = "Gagal memindahkan file.";             │   │
│  │          }                                                      │   │
│  │      } else {                                                   │   │
│  │          $message = "Error: " . $_FILES['myfile']['error'];    │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <body>                                                         │   │
│  │      <h2>Upload File</h2>                                       │   │
│  │      <?php if ($message): ?>                                    │   │
│  │          <p><?= htmlspecialchars($message) ?></p>              │   │
│  │      <?php endif; ?>                                            │   │
│  │                                                                  │   │
│  │      <form method="POST" enctype="multipart/form-data">        │   │
│  │          <input type="file" name="myfile" required>            │   │
│  │          <button type="submit">Upload</button>                 │   │
│  │      </form>                                                    │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Validasi File

```
VALIDASI FILE - SANGAT PENTING!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VALIDASI YANG HARUS DILAKUKAN:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  function validateFile(array $file, array $options = []): array {│  │
│  │      $errors = [];                                              │   │
│  │                                                                  │   │
│  │      // Default options                                         │   │
│  │      $maxSize = $options['maxSize'] ?? 5 * 1024 * 1024; // 5MB │   │
│  │      $allowedTypes = $options['allowedTypes'] ?? [              │   │
│  │          'image/jpeg', 'image/png', 'image/gif'                │   │
│  │      ];                                                         │   │
│  │      $allowedExtensions = $options['allowedExtensions'] ?? [    │   │
│  │          'jpg', 'jpeg', 'png', 'gif'                           │   │
│  │      ];                                                         │   │
│  │                                                                  │   │
│  │      // 1. Cek error code                                      │   │
│  │      if ($file['error'] !== UPLOAD_ERR_OK) {                   │   │
│  │          $errors[] = "Upload error: " . $file['error'];        │   │
│  │          return $errors;                                        │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // 2. Cek ukuran file                                     │   │
│  │      if ($file['size'] > $maxSize) {                           │   │
│  │          $errors[] = "File terlalu besar. Max: " .             │   │
│  │                      ($maxSize / 1024 / 1024) . "MB";          │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // 3. Cek ekstensi file                                   │   │
│  │      $ext = strtolower(pathinfo($file['name'], PATHINFO_EXTENSION));│ │
│  │      if (!in_array($ext, $allowedExtensions)) {                │   │
│  │          $errors[] = "Ekstensi tidak diizinkan: $ext";         │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // 4. Cek MIME type (lebih aman)                          │   │
│  │      $finfo = finfo_open(FILEINFO_MIME_TYPE);                  │   │
│  │      $mimeType = finfo_file($finfo, $file['tmp_name']);        │   │
│  │      finfo_close($finfo);                                       │   │
│  │                                                                  │   │
│  │      if (!in_array($mimeType, $allowedTypes)) {                │   │
│  │          $errors[] = "Tipe file tidak diizinkan: $mimeType";   │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // 5. Untuk gambar: Cek apakah benar-benar gambar         │   │
│  │      if (strpos($mimeType, 'image/') === 0) {                  │   │
│  │          $imageInfo = getimagesize($file['tmp_name']);         │   │
│  │          if ($imageInfo === false) {                           │   │
│  │              $errors[] = "File bukan gambar yang valid";       │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      return $errors;                                            │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ⚠️ PERINGATAN:                                                        │
│  • Jangan percaya $_FILES['type'] - bisa dimanipulasi client          │
│  • Selalu gunakan finfo untuk cek MIME type                           │
│  • Untuk gambar, gunakan getimagesize() sebagai validasi tambahan     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Generate Nama File Aman

```
GENERATE NAMA FILE YANG AMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA PERLU RENAME?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mencegah overwrite file dengan nama sama                    │   │
│  │  • Menghindari karakter berbahaya di nama file                 │   │
│  │  • Menyembunyikan nama asli untuk keamanan                     │   │
│  │  • Konsistensi penamaan                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI GENERATE NAMA FILE:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  /**                                                            │   │
│  │   * Generate nama file yang unik dan aman                      │   │
│  │   */                                                            │   │
│  │  function generateFilename(string $originalName): string {     │   │
│  │      // Ambil ekstensi                                         │   │
│  │      $ext = strtolower(                                        │   │
│  │          pathinfo($originalName, PATHINFO_EXTENSION)           │   │
│  │      );                                                         │   │
│  │                                                                  │   │
│  │      // Generate nama unik                                     │   │
│  │      $uniqueName = uniqid() . '_' . bin2hex(random_bytes(8));  │   │
│  │                                                                  │   │
│  │      return $uniqueName . '.' . $ext;                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Contoh output: 65a1b2c3d4e5f_a1b2c3d4e5f6g7h8.jpg          │   │
│  │                                                                  │   │
│  │  /**                                                            │   │
│  │   * Alternatif: dengan timestamp                               │   │
│  │   */                                                            │   │
│  │  function generateFilenameWithDate(string $originalName): string {│ │
│  │      $ext = strtolower(                                        │   │
│  │          pathinfo($originalName, PATHINFO_EXTENSION)           │   │
│  │      );                                                         │   │
│  │                                                                  │   │
│  │      $date = date('Y-m-d_His');                                │   │
│  │      $random = bin2hex(random_bytes(4));                       │   │
│  │                                                                  │   │
│  │      return $date . '_' . $random . '.' . $ext;                │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Contoh output: 2024-01-15_143025_a1b2c3d4.jpg              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Upload Lengkap dengan Validasi

```
IMPLEMENTASI UPLOAD LENGKAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: upload-secure.php                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $message = '';                                                 │   │
│  │  $messageType = '';                                             │   │
│  │                                                                  │   │
│  │  // Konfigurasi                                                 │   │
│  │  $config = [                                                    │   │
│  │      'uploadDir' => 'uploads/',                                │   │
│  │      'maxSize' => 2 * 1024 * 1024,  // 2MB                     │   │
│  │      'allowedTypes' => ['image/jpeg', 'image/png', 'image/gif'],│  │
│  │      'allowedExtensions' => ['jpg', 'jpeg', 'png', 'gif']      │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      if (!isset($_FILES['image']) ||                           │   │
│  │          $_FILES['image']['error'] === UPLOAD_ERR_NO_FILE) {   │   │
│  │          $message = "Pilih file untuk diupload";               │   │
│  │          $messageType = 'error';                               │   │
│  │      } else {                                                   │   │
│  │          $file = $_FILES['image'];                             │   │
│  │          $errors = [];                                          │   │
│  │                                                                  │   │
│  │          // Validasi error code                                │   │
│  │          if ($file['error'] !== UPLOAD_ERR_OK) {               │   │
│  │              $errors[] = "Error upload: " . $file['error'];    │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          // Validasi ukuran                                    │   │
│  │          if ($file['size'] > $config['maxSize']) {             │   │
│  │              $errors[] = "File terlalu besar. Max 2MB";        │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          // Validasi ekstensi                                  │   │
│  │          $ext = strtolower(                                    │   │
│  │              pathinfo($file['name'], PATHINFO_EXTENSION)       │   │
│  │          );                                                     │   │
│  │          if (!in_array($ext, $config['allowedExtensions'])) {  │   │
│  │              $errors[] = "Ekstensi tidak diizinkan";           │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          // Validasi MIME type                                 │   │
│  │          $finfo = finfo_open(FILEINFO_MIME_TYPE);              │   │
│  │          $mimeType = finfo_file($finfo, $file['tmp_name']);    │   │
│  │          finfo_close($finfo);                                   │   │
│  │                                                                  │   │
│  │          if (!in_array($mimeType, $config['allowedTypes'])) {  │   │
│  │              $errors[] = "Tipe file tidak diizinkan";          │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          // Validasi gambar                                    │   │
│  │          if (empty($errors)) {                                  │   │
│  │              $imageInfo = getimagesize($file['tmp_name']);     │   │
│  │              if ($imageInfo === false) {                       │   │
│  │                  $errors[] = "File bukan gambar valid";        │   │
│  │              }                                                  │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          // Proses upload                                      │   │
│  │          if (empty($errors)) {                                  │   │
│  │              // Buat folder                                    │   │
│  │              if (!is_dir($config['uploadDir'])) {              │   │
│  │                  mkdir($config['uploadDir'], 0755, true);      │   │
│  │              }                                                  │   │
│  │                                                                  │   │
│  │              // Generate nama unik                             │   │
│  │              $newName = uniqid() . '_' .                       │   │
│  │                         bin2hex(random_bytes(8)) . '.' . $ext; │   │
│  │                                                                  │   │
│  │              $destination = $config['uploadDir'] . $newName;   │   │
│  │                                                                  │   │
│  │              if (move_uploaded_file($file['tmp_name'], $destination)) {│
│  │                  $message = "Upload berhasil! File: $newName"; │   │
│  │                  $messageType = 'success';                     │   │
│  │              } else {                                           │   │
│  │                  $message = "Gagal memindahkan file";          │   │
│  │                  $messageType = 'error';                       │   │
│  │              }                                                  │   │
│  │          } else {                                               │   │
│  │              $message = implode('<br>', $errors);              │   │
│  │              $messageType = 'error';                           │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Upload Foto Profil

```
UPLOAD FOTO PROFIL - CONTOH PRAKTIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: profile/upload-avatar.php                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  require_once '../config/database.php';                        │   │
│  │  require_once '../helpers/auth.php';                           │   │
│  │                                                                  │   │
│  │  requireLogin();                                                │   │
│  │                                                                  │   │
│  │  $message = '';                                                 │   │
│  │  $user = null;                                                  │   │
│  │                                                                  │   │
│  │  // Ambil data user                                            │   │
│  │  $stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");    │   │
│  │  $stmt->execute([userId()]);                                   │   │
│  │  $user = $stmt->fetch();                                        │   │
│  │                                                                  │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      $file = $_FILES['avatar'] ?? null;                        │   │
│  │                                                                  │   │
│  │      if (!$file || $file['error'] !== UPLOAD_ERR_OK) {         │   │
│  │          $message = "Error upload file";                       │   │
│  │      } else {                                                   │   │
│  │          // Validasi                                            │   │
│  │          $maxSize = 1024 * 1024;  // 1MB                       │   │
│  │          $allowedTypes = ['image/jpeg', 'image/png'];          │   │
│  │                                                                  │   │
│  │          $finfo = finfo_open(FILEINFO_MIME_TYPE);              │   │
│  │          $mimeType = finfo_file($finfo, $file['tmp_name']);    │   │
│  │          finfo_close($finfo);                                   │   │
│  │                                                                  │   │
│  │          if ($file['size'] > $maxSize) {                       │   │
│  │              $message = "Ukuran file maksimal 1MB";            │   │
│  │          } elseif (!in_array($mimeType, $allowedTypes)) {      │   │
│  │              $message = "Hanya JPG dan PNG yang diizinkan";    │   │
│  │          } else {                                               │   │
│  │              // Hapus avatar lama jika ada                     │   │
│  │              if ($user['avatar'] &&                            │   │
│  │                  file_exists('uploads/' . $user['avatar'])) {  │   │
│  │                  unlink('uploads/' . $user['avatar']);         │   │
│  │              }                                                  │   │
│  │                                                                  │   │
│  │              // Generate nama baru                             │   │
│  │              $ext = $mimeType === 'image/jpeg' ? 'jpg' : 'png';│   │
│  │              $newName = 'avatar_' . userId() . '_' .           │   │
│  │                         time() . '.' . $ext;                   │   │
│  │                                                                  │   │
│  │              $uploadDir = 'uploads/avatars/';                  │   │
│  │              if (!is_dir($uploadDir)) {                        │   │
│  │                  mkdir($uploadDir, 0755, true);                │   │
│  │              }                                                  │   │
│  │                                                                  │   │
│  │              if (move_uploaded_file(                           │   │
│  │                  $file['tmp_name'],                            │   │
│  │                  $uploadDir . $newName                         │   │
│  │              )) {                                               │   │
│  │                  // Update database                            │   │
│  │                  $stmt = $pdo->prepare(                        │   │
│  │                      "UPDATE users SET avatar = ? WHERE id = ?"│   │
│  │                  );                                             │   │
│  │                  $stmt->execute([$newName, userId()]);          │   │
│  │                                                                  │   │
│  │                  $message = "Avatar berhasil diupload!";       │   │
│  │                  $user['avatar'] = $newName;                   │   │
│  │              }                                                  │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Upload Multiple Files

```
UPLOAD BANYAK FILE SEKALIGUS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORM MULTIPLE UPLOAD:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <form method="POST" enctype="multipart/form-data">            │   │
│  │      <input type="file" name="images[]" multiple required>     │   │
│  │      <button type="submit">Upload All</button>                 │   │
│  │  </form>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR $_FILES UNTUK MULTIPLE:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $_FILES['images'] = [                                         │   │
│  │      'name'     => ['img1.jpg', 'img2.png', 'img3.gif'],       │   │
│  │      'type'     => ['image/jpeg', 'image/png', 'image/gif'],    │   │
│  │      'size'     => [12345, 23456, 34567],                      │   │
│  │      'tmp_name' => ['/tmp/php1', '/tmp/php2', '/tmp/php3'],    │   │
│  │      'error'    => [0, 0, 0]                                   │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROSES MULTIPLE UPLOAD:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  if ($_SERVER['REQUEST_METHOD'] === 'POST') {                   │   │
│  │      $files = $_FILES['images'];                               │   │
│  │      $uploadDir = 'uploads/';                                   │   │
│  │      $uploaded = [];                                            │   │
│  │      $errors = [];                                              │   │
│  │                                                                  │   │
│  │      // Loop setiap file                                       │   │
│  │      $totalFiles = count($files['name']);                      │   │
│  │                                                                  │   │
│  │      for ($i = 0; $i < $totalFiles; $i++) {                    │   │
│  │          $fileName = $files['name'][$i];                       │   │
│  │          $tmpName = $files['tmp_name'][$i];                    │   │
│  │          $fileSize = $files['size'][$i];                       │   │
│  │          $fileError = $files['error'][$i];                     │   │
│  │                                                                  │   │
│  │          if ($fileError !== UPLOAD_ERR_OK) {                   │   │
│  │              $errors[] = "$fileName: Upload error";            │   │
│  │              continue;                                          │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          if ($fileSize > 2 * 1024 * 1024) {                    │   │
│  │              $errors[] = "$fileName: Terlalu besar";           │   │
│  │              continue;                                          │   │
│  │          }                                                      │   │
│  │                                                                  │   │
│  │          // Generate nama baru                                 │   │
│  │          $ext = pathinfo($fileName, PATHINFO_EXTENSION);       │   │
│  │          $newName = uniqid() . '.' . $ext;                     │   │
│  │                                                                  │   │
│  │          if (move_uploaded_file($tmpName, $uploadDir . $newName)) {│ │
│  │              $uploaded[] = $newName;                           │   │
│  │          } else {                                               │   │
│  │              $errors[] = "$fileName: Gagal upload";            │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      echo count($uploaded) . " file berhasil diupload";        │   │
│  │  }                                                              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Menampilkan Gambar

```
MENAMPILKAN GAMBAR YANG DIUPLOAD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TAMPILKAN LANGSUNG:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!-- Asumsi gambar di folder uploads/ -->                     │   │
│  │  <img src="uploads/<?= htmlspecialchars($filename) ?>"         │   │
│  │       alt="User Image"                                         │   │
│  │       width="200">                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GALLERY DARI DATABASE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $stmt = $pdo->query("SELECT * FROM images ORDER BY created_at DESC");│
│  │  $images = $stmt->fetchAll();                                  │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <div class="gallery">                                         │   │
│  │      <?php foreach ($images as $img): ?>                       │   │
│  │          <div class="gallery-item">                            │   │
│  │              <img src="uploads/<?= htmlspecialchars($img['filename']) ?>"│
│  │                   alt="<?= htmlspecialchars($img['title']) ?>">│   │
│  │              <p><?= htmlspecialchars($img['title']) ?></p>     │   │
│  │          </div>                                                 │   │
│  │      <?php endforeach; ?>                                      │   │
│  │  </div>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AVATAR DENGAN FALLBACK:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  $avatarPath = $user['avatar']                                 │   │
│  │      ? 'uploads/avatars/' . $user['avatar']                    │   │
│  │      : 'assets/images/default-avatar.png';                     │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <img src="<?= $avatarPath ?>"                                 │   │
│  │       alt="Avatar"                                             │   │
│  │       class="avatar"                                           │   │
│  │       onerror="this.src='assets/images/default-avatar.png'">  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Resize Gambar

```
RESIZE GAMBAR DENGAN GD LIBRARY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI RESIZE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │  /**                                                            │   │
│  │   * Resize gambar dengan mempertahankan aspect ratio           │   │
│  │   */                                                            │   │
│  │  function resizeImage(                                         │   │
│  │      string $source,                                           │   │
│  │      string $destination,                                      │   │
│  │      int $maxWidth,                                            │   │
│  │      int $maxHeight,                                           │   │
│  │      int $quality = 85                                         │   │
│  │  ): bool {                                                     │   │
│  │      // Ambil info gambar                                      │   │
│  │      $info = getimagesize($source);                            │   │
│  │      if (!$info) return false;                                  │   │
│  │                                                                  │   │
│  │      [$origWidth, $origHeight, $type] = $info;                 │   │
│  │                                                                  │   │
│  │      // Hitung dimensi baru                                    │   │
│  │      $ratio = min($maxWidth / $origWidth, $maxHeight / $origHeight);│ │
│  │      $newWidth = (int)($origWidth * $ratio);                   │   │
│  │      $newHeight = (int)($origHeight * $ratio);                 │   │
│  │                                                                  │   │
│  │      // Buat image dari source                                 │   │
│  │      switch ($type) {                                          │   │
│  │          case IMAGETYPE_JPEG:                                   │   │
│  │              $srcImage = imagecreatefromjpeg($source);         │   │
│  │              break;                                             │   │
│  │          case IMAGETYPE_PNG:                                    │   │
│  │              $srcImage = imagecreatefrompng($source);          │   │
│  │              break;                                             │   │
│  │          case IMAGETYPE_GIF:                                    │   │
│  │              $srcImage = imagecreatefromgif($source);          │   │
│  │              break;                                             │   │
│  │          default:                                               │   │
│  │              return false;                                      │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Buat image baru dengan ukuran resize                   │   │
│  │      $newImage = imagecreatetruecolor($newWidth, $newHeight);  │   │
│  │                                                                  │   │
│  │      // Preserve transparency untuk PNG/GIF                    │   │
│  │      if ($type == IMAGETYPE_PNG || $type == IMAGETYPE_GIF) {   │   │
│  │          imagealphablending($newImage, false);                 │   │
│  │          imagesavealpha($newImage, true);                      │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      // Resize                                                  │   │
│  │      imagecopyresampled(                                       │   │
│  │          $newImage, $srcImage,                                 │   │
│  │          0, 0, 0, 0,                                           │   │
│  │          $newWidth, $newHeight,                                │   │
│  │          $origWidth, $origHeight                               │   │
│  │      );                                                         │   │
│  │                                                                  │   │
│  │      // Simpan                                                  │   │
│  │      $result = match($type) {                                  │   │
│  │          IMAGETYPE_JPEG => imagejpeg($newImage, $destination, $quality),│
│  │          IMAGETYPE_PNG => imagepng($newImage, $destination),   │   │
│  │          IMAGETYPE_GIF => imagegif($newImage, $destination),   │   │
│  │          default => false                                       │   │
│  │      };                                                         │   │
│  │                                                                  │   │
│  │      // Cleanup                                                 │   │
│  │      imagedestroy($srcImage);                                   │   │
│  │      imagedestroy($newImage);                                   │   │
│  │                                                                  │   │
│  │      return $result;                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Penggunaan:                                                 │   │
│  │  resizeImage('uploads/photo.jpg', 'uploads/thumb_photo.jpg', 200, 200);│
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Security Considerations

```
KEAMANAN UPLOAD FILE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VALIDASI DI SERVER (WAJIB):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Gunakan finfo untuk cek MIME type                           │   │
│  │  ✓ Jangan percaya $_FILES['type'] (bisa dimanipulasi)          │   │
│  │  ✓ Batasi ukuran file                                          │   │
│  │  ✓ Whitelist ekstensi yang diizinkan                           │   │
│  │  ✓ Untuk gambar, gunakan getimagesize()                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. NAMA FILE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Generate nama file baru (jangan pakai nama asli)            │   │
│  │  ✓ Hindari karakter spesial                                    │   │
│  │  ✓ Gunakan ekstensi yang benar                                 │   │
│  │  ✗ Jangan: ../../../etc/passwd                                 │   │
│  │  ✗ Jangan: shell.php.jpg                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. FOLDER UPLOAD:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Simpan di luar document root jika memungkinkan             │   │
│  │  ✓ Buat .htaccess untuk disable PHP execution:                 │   │
│  │                                                                  │   │
│  │  # uploads/.htaccess                                           │   │
│  │  php_flag engine off                                           │   │
│  │  <FilesMatch "\.(php|phtml|php3|php4|php5|pl|cgi|py)$">       │   │
│  │      Deny from all                                             │   │
│  │  </FilesMatch>                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. PHP.INI SETTINGS:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ; Batasi ukuran upload                                        │   │
│  │  upload_max_filesize = 2M                                      │   │
│  │  post_max_size = 8M                                            │   │
│  │  max_file_uploads = 20                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. ANTI-PATTERN (JANGAN LAKUKAN):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✗ Percaya input dari client                                   │   │
│  │  ✗ Simpan file dengan nama asli                                │   │
│  │  ✗ Allow .php extension                                        │   │
│  │  ✗ Tidak validasi MIME type                                    │   │
│  │  ✗ Simpan di folder yang bisa execute PHP                      │   │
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
│  1. FORM UPLOAD                                                         │
│     • method="POST"                                                    │
│     • enctype="multipart/form-data"                                    │
│     • type="file"                                                      │
│                                                                         │
│  2. $_FILES SUPERGLOBAL                                                 │
│     • name, type, size, tmp_name, error                               │
│     • Cek error code sebelum proses                                   │
│                                                                         │
│  3. VALIDASI                                                            │
│     • Ukuran file                                                      │
│     • MIME type (gunakan finfo)                                        │
│     • Ekstensi file                                                    │
│     • Untuk gambar: getimagesize()                                     │
│                                                                         │
│  4. PROSES UPLOAD                                                       │
│     • Validasi → Generate nama → move_uploaded_file()                 │
│     • Simpan info ke database                                          │
│                                                                         │
│  5. KEAMANAN                                                            │
│     • Generate nama file baru                                          │
│     • Disable PHP execution di folder upload                          │
│     • Validasi server-side (jangan percaya client)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Latihan

```
LATIHAN

1. Buat form upload gambar dengan validasi:
   - Hanya JPG, PNG, GIF
   - Maksimal 2MB
   - Tampilkan preview setelah upload

2. Buat fitur upload foto profil:
   - Validasi dan resize
   - Simpan nama file ke database
   - Hapus foto lama saat upload baru

3. Buat gallery dengan fitur:
   - Upload multiple gambar
   - Auto-generate thumbnail (150x150)
   - Tampilkan dalam grid

4. Buat fitur upload dokumen (PDF):
   - Validasi hanya PDF
   - Maksimal 10MB
   - Simpan dengan nama asli + timestamp

5. Buat form upload produk:
   - Upload gambar utama + 4 gambar tambahan
   - Validasi semua gambar
   - Simpan semua ke database

6. Implementasi drag & drop upload:
   - Gunakan JavaScript untuk UI
   - AJAX upload
   - Progress bar
```

---

## 15. Referensi

1. PHP File Uploads - https://www.php.net/manual/en/features.file-upload.php
2. PHP GD Library - https://www.php.net/manual/en/book.image.php
3. OWASP File Upload - https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html

---

## 16. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengenalan MVC (Model-View-Controller)**
- Konsep dan manfaat MVC
- Struktur folder MVC
- Implementasi sederhana
- Routing dasar
