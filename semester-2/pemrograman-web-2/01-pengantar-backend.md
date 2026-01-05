# Pengantar Backend Development
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** backend, server-side, client-server, HTTP, web server, PHP

---

## 1. Pendahuluan

```
DARI FRONTEND KE BACKEND

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEMESTER 1: Frontend Development                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  HTML ─────→ Struktur halaman                                   │   │
│  │  CSS  ─────→ Tampilan/Styling                                   │   │
│  │  JavaScript → Interaktivitas                                    │   │
│  │                                                                  │   │
│  │  Semua berjalan di BROWSER (Client-side)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SEMESTER 2: Backend Development                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PHP ──────→ Logic di server                                    │   │
│  │  MySQL ───→ Database                                            │   │
│  │  Session ──→ State management                                   │   │
│  │                                                                  │   │
│  │  Semua berjalan di SERVER (Server-side)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERTANYAAN PENTING:                                                    │
│  • Bagaimana login/register bekerja?                                   │
│  • Bagaimana data tersimpan dan diambil?                               │
│  • Bagaimana website "mengingat" kita sudah login?                     │
│  • Bagaimana upload file bekerja?                                       │
│                                                                         │
│  JAWABAN: Backend Development!                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Frontend vs Backend

```
FRONTEND vs BACKEND

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                       [Internet]                                │   │
│  │                           ↑↓                                    │   │
│  │   ┌─────────────┐                    ┌─────────────────────┐   │   │
│  │   │             │   HTTP Request     │                     │   │   │
│  │   │   BROWSER   │ ─────────────────→ │      SERVER         │   │   │
│  │   │  (Client)   │                    │                     │   │   │
│  │   │             │ ←───────────────── │    ┌───────────┐    │   │   │
│  │   │  HTML/CSS/JS│   HTTP Response    │    │ Database  │    │   │   │
│  │   │             │                    │    └───────────┘    │   │   │
│  │   └─────────────┘                    │    PHP, Python, etc │   │   │
│  │      FRONTEND                        └─────────────────────┘   │   │
│  │                                           BACKEND              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌─────────────────────┬─────────────────┬─────────────────────┐       │
│  │      ASPEK          │    FRONTEND     │      BACKEND        │       │
│  ├─────────────────────┼─────────────────┼─────────────────────┤       │
│  │ Berjalan di         │ Browser (Client)│ Server              │       │
│  │ Bahasa              │ HTML, CSS, JS   │ PHP, Python, Java   │       │
│  │ User bisa lihat     │ Ya (View Source)│ Tidak               │       │
│  │ Akses database      │ Tidak langsung  │ Ya                  │       │
│  │ Keamanan            │ Tidak aman      │ Lebih aman          │       │
│  │ Fokus               │ Tampilan, UX    │ Logic, Data         │       │
│  └─────────────────────┴─────────────────┴─────────────────────┘       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Model Client-Server

```
MODEL CLIENT-SERVER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CARA KERJA:                                                            │
│                                                                         │
│  1. User membuka browser, ketik URL                                    │
│  2. Browser mengirim REQUEST ke server                                 │
│  3. Server memproses request                                            │
│  4. Server mengirim RESPONSE (HTML)                                    │
│  5. Browser menampilkan halaman                                         │
│                                                                         │
│  ILUSTRASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  USER                    SERVER                                 │   │
│  │   │                         │                                   │   │
│  │   │  1. Request halaman     │                                   │   │
│  │   │  GET /index.php         │                                   │   │
│  │   │ ──────────────────────→ │                                   │   │
│  │   │                         │  2. Proses PHP                   │   │
│  │   │                         │  3. Query database               │   │
│  │   │                         │  4. Generate HTML                │   │
│  │   │  5. Response (HTML)     │                                   │   │
│  │   │ ←────────────────────── │                                   │   │
│  │   │                         │                                   │   │
│  │   ▼                         │                                   │   │
│  │  Browser render             │                                   │   │
│  │  halaman                    │                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENTING:                                                               │
│  • Server TIDAK tahu apa-apa tentang client sebelum request           │
│  • Setiap request INDEPENDEN (stateless)                               │
│  • Untuk "ingat" user, butuh SESSION atau COOKIE                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Protokol HTTP

```
HTTP (HYPERTEXT TRANSFER PROTOCOL)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Protokol komunikasi antara client (browser) dan server                │
│                                                                         │
│  HTTP REQUEST:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  GET /products.php?id=123 HTTP/1.1                              │   │
│  │  Host: www.example.com                                          │   │
│  │  User-Agent: Mozilla/5.0                                        │   │
│  │  Accept: text/html                                              │   │
│  │                                                                  │   │
│  │  ┌─────────────┐                                                │   │
│  │  │ GET         │ ─→ Method (GET, POST, PUT, DELETE)            │   │
│  │  │ /products   │ ─→ Path (URL)                                 │   │
│  │  │ ?id=123     │ ─→ Query String (parameter)                   │   │
│  │  │ HTTP/1.1    │ ─→ Protocol version                           │   │
│  │  │ Host: ...   │ ─→ Headers                                    │   │
│  │  └─────────────┘                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HTTP RESPONSE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  HTTP/1.1 200 OK                                                │   │
│  │  Content-Type: text/html                                        │   │
│  │  Content-Length: 1234                                           │   │
│  │                                                                  │   │
│  │  <html>                                                         │   │
│  │    <body>Hello World</body>                                     │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  │  ┌─────────────┐                                                │   │
│  │  │ 200 OK      │ ─→ Status Code                                │   │
│  │  │ Headers     │ ─→ Metadata response                          │   │
│  │  │ Body        │ ─→ Konten (HTML, JSON, dll)                   │   │
│  │  └─────────────┘                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. HTTP Methods

```
HTTP METHODS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METHOD UTAMA:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  GET     : Mengambil data (Read)                                │   │
│  │            - Data di URL (query string)                        │   │
│  │            - Bisa di-bookmark                                   │   │
│  │            - Contoh: /products.php?id=123                      │   │
│  │                                                                  │   │
│  │  POST    : Mengirim data (Create)                               │   │
│  │            - Data di body request                               │   │
│  │            - Tidak terlihat di URL                             │   │
│  │            - Untuk form, upload file                           │   │
│  │                                                                  │   │
│  │  PUT     : Update data                                          │   │
│  │            - Mengganti seluruh resource                        │   │
│  │                                                                  │   │
│  │  DELETE  : Hapus data                                           │   │
│  │                                                                  │   │
│  │  PATCH   : Update sebagian data                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GET vs POST:                                                           │
│  ┌─────────────────────┬─────────────────┬─────────────────────┐       │
│  │      ASPEK          │      GET        │       POST          │       │
│  ├─────────────────────┼─────────────────┼─────────────────────┤       │
│  │ Data terlihat       │ Ya (di URL)     │ Tidak               │       │
│  │ Limit data          │ ~2048 karakter  │ Tidak terbatas      │       │
│  │ Cacheable           │ Ya              │ Tidak               │       │
│  │ Bookmark            │ Bisa            │ Tidak bisa          │       │
│  │ Kegunaan            │ Ambil data      │ Kirim data          │       │
│  │ Idempotent          │ Ya              │ Tidak               │       │
│  └─────────────────────┴─────────────────┴─────────────────────┘       │
│                                                                         │
│  CONTOH:                                                                │
│  • GET: Melihat daftar produk, search, filter                         │
│  • POST: Login, register, submit form, upload file                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. HTTP Status Codes

```
HTTP STATUS CODES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KATEGORI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1xx : Informational (jarang digunakan)                        │   │
│  │  2xx : Success ✓                                                │   │
│  │  3xx : Redirection ↪                                            │   │
│  │  4xx : Client Error ✗ (kesalahan user)                         │   │
│  │  5xx : Server Error ✗ (kesalahan server)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  YANG PALING SERING DITEMUI:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  200 OK          : Request berhasil                             │   │
│  │  201 Created     : Resource berhasil dibuat                     │   │
│  │                                                                  │   │
│  │  301 Moved       : URL pindah permanen                          │   │
│  │  302 Found       : Redirect sementara                           │   │
│  │  304 Not Modified: Gunakan cache                                │   │
│  │                                                                  │   │
│  │  400 Bad Request : Request tidak valid                          │   │
│  │  401 Unauthorized: Belum login                                  │   │
│  │  403 Forbidden   : Tidak punya akses                           │   │
│  │  404 Not Found   : Halaman tidak ditemukan                     │   │
│  │  405 Method Not  : Method tidak diizinkan                      │   │
│  │      Allowed                                                    │   │
│  │                                                                  │   │
│  │  500 Internal    : Error di server                              │   │
│  │      Server Error                                               │   │
│  │  502 Bad Gateway : Server proxy error                           │   │
│  │  503 Service     : Server overload/maintenance                  │   │
│  │      Unavailable                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Web Server

```
WEB SERVER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Software yang menerima HTTP request dan mengirim HTTP response        │
│                                                                         │
│  WEB SERVER POPULER:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  APACHE HTTP Server                                             │   │
│  │  • Paling populer, open source                                  │   │
│  │  • Support .htaccess untuk konfigurasi                         │   │
│  │  • Banyak modul tersedia                                        │   │
│  │                                                                  │   │
│  │  NGINX                                                          │   │
│  │  • Performa tinggi, event-driven                               │   │
│  │  • Bagus untuk static files dan reverse proxy                  │   │
│  │  • Lebih ringan dari Apache                                     │   │
│  │                                                                  │   │
│  │  Microsoft IIS                                                   │   │
│  │  • Untuk Windows Server                                         │   │
│  │  • Integrasi dengan ASP.NET                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UNTUK DEVELOPMENT (Local):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  XAMPP  : Apache + MySQL + PHP + Perl (Windows/Mac/Linux)      │   │
│  │  WAMP   : Windows + Apache + MySQL + PHP                        │   │
│  │  MAMP   : Mac + Apache + MySQL + PHP                           │   │
│  │  LAMP   : Linux + Apache + MySQL + PHP                         │   │
│  │  Laragon: Modern, ringan (Windows)                              │   │
│  │                                                                  │   │
│  │  PHP Built-in Server:                                           │   │
│  │  $ php -S localhost:8000                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Arsitektur Website Dinamis

```
ARSITEKTUR WEBSITE DINAMIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WEBSITE STATIS vs DINAMIS:                                             │
│                                                                         │
│  STATIS:                         DINAMIS:                               │
│  ┌────────────────────┐          ┌────────────────────┐                │
│  │                    │          │                    │                │
│  │   Browser          │          │   Browser          │                │
│  │      ↓             │          │      ↓             │                │
│  │   Web Server       │          │   Web Server       │                │
│  │      ↓             │          │      ↓             │                │
│  │   file.html        │          │   PHP Engine       │                │
│  │   (langsung)       │          │      ↓             │                │
│  │                    │          │   Database         │                │
│  │                    │          │      ↓             │                │
│  │                    │          │   Generate HTML    │                │
│  └────────────────────┘          └────────────────────┘                │
│                                                                         │
│  ALUR WEBSITE DINAMIS (Detail):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Browser: GET /products.php?category=electronics             │   │
│  │                                                                  │   │
│  │  2. Web Server: "Ini file .php, serahkan ke PHP"               │   │
│  │                                                                  │   │
│  │  3. PHP Engine:                                                 │   │
│  │     - Parse file products.php                                   │   │
│  │     - Baca parameter: category = electronics                   │   │
│  │     - Query database: SELECT * FROM products WHERE ...         │   │
│  │     - Terima hasil: [produk1, produk2, produk3]                │   │
│  │     - Generate HTML dengan data tersebut                       │   │
│  │                                                                  │   │
│  │  4. Web Server: Kirim HTML ke browser                          │   │
│  │                                                                  │   │
│  │  5. Browser: Render dan tampilkan halaman                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Stack yang akan kita pelajari: LAMP                                    │
│  Linux + Apache + MySQL + PHP                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Mengapa PHP?

```
MENGAPA BELAJAR PHP?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEUNGGULAN PHP:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MUDAH DIPELAJARI                                            │   │
│  │     - Syntax mirip C/JavaScript                                │   │
│  │     - Banyak tutorial dan dokumentasi                          │   │
│  │     - Error message jelas                                       │   │
│  │                                                                  │   │
│  │  2. POPULER & DIGUNAKAN BANYAK WEBSITE                         │   │
│  │     - WordPress (43% website dunia)                            │   │
│  │     - Facebook (awalnya), Wikipedia                            │   │
│  │     - Tokopedia, Bukalapak                                     │   │
│  │                                                                  │   │
│  │  3. MUDAH DI-DEPLOY                                             │   │
│  │     - Hampir semua hosting support PHP                         │   │
│  │     - Murah dan banyak pilihan                                  │   │
│  │                                                                  │   │
│  │  4. EKOSISTEM BESAR                                             │   │
│  │     - Framework: Laravel, CodeIgniter, Symfony                 │   │
│  │     - CMS: WordPress, Drupal, Joomla                           │   │
│  │     - Package manager: Composer                                 │   │
│  │                                                                  │   │
│  │  5. TERUS BERKEMBANG                                            │   │
│  │     - PHP 8.x: Lebih cepat, fitur modern                       │   │
│  │     - JIT Compiler, Type system                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BAHASA BACKEND LAINNYA:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Python    : Django, Flask (Data Science, AI)                  │   │
│  │  JavaScript: Node.js, Express (Full-stack JS)                  │   │
│  │  Java      : Spring Boot (Enterprise)                          │   │
│  │  Go        : Performance, microservices                        │   │
│  │  Ruby      : Ruby on Rails (Startup, MVP)                      │   │
│  │  C#        : ASP.NET (Microsoft ecosystem)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Setup Development Environment

```
SETUP DEVELOPMENT ENVIRONMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH INSTALASI XAMPP:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Download XAMPP dari https://www.apachefriends.org          │   │
│  │                                                                  │   │
│  │  2. Install (pilih komponen: Apache, MySQL, PHP)               │   │
│  │                                                                  │   │
│  │  3. Jalankan XAMPP Control Panel                               │   │
│  │     - Start Apache (web server)                                │   │
│  │     - Start MySQL (database)                                   │   │
│  │                                                                  │   │
│  │  4. Test di browser:                                           │   │
│  │     http://localhost                                           │   │
│  │                                                                  │   │
│  │  5. Folder project:                                            │   │
│  │     Windows: C:\xampp\htdocs\                                  │   │
│  │     Mac/Linux: /opt/lampp/htdocs/                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR FOLDER:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  C:\xampp\                                                      │   │
│  │  ├── htdocs\              ← Folder untuk project               │   │
│  │  │   ├── index.php        ← File default                       │   │
│  │  │   └── myproject\       ← Project Anda                       │   │
│  │  │       ├── index.php                                         │   │
│  │  │       ├── about.php                                         │   │
│  │  │       └── css\                                              │   │
│  │  │                                                              │   │
│  │  ├── mysql\               ← Database files                     │   │
│  │  └── php\                 ← PHP installation                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AKSES PROJECT:                                                         │
│  File: C:\xampp\htdocs\myproject\index.php                             │
│  URL: http://localhost/myproject/index.php                             │
│  atau: http://localhost/myproject/ (jika ada index.php)                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Hello World PHP

```
HELLO WORLD PHP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FILE: C:\xampp\htdocs\hello.php                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │  <head>                                                         │   │
│  │      <title>Hello PHP</title>                                   │   │
│  │  </head>                                                        │   │
│  │  <body>                                                         │   │
│  │      <h1>                                                       │   │
│  │          <?php                                                  │   │
│  │              echo "Hello, World!";                              │   │
│  │          ?>                                                     │   │
│  │      </h1>                                                      │   │
│  │                                                                  │   │
│  │      <p>Tanggal: <?php echo date("d-m-Y"); ?></p>              │   │
│  │                                                                  │   │
│  │      <p>Waktu: <?php echo date("H:i:s"); ?></p>                │   │
│  │  </body>                                                        │   │
│  │  </html>                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AKSES: http://localhost/hello.php                                     │
│                                                                         │
│  OUTPUT DI BROWSER:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hello, World!                                                  │   │
│  │                                                                  │   │
│  │  Tanggal: 18-12-2025                                           │   │
│  │                                                                  │   │
│  │  Waktu: 21:30:00                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENTING:                                                               │
│  • PHP ditulis di antara <?php dan ?>                                  │
│  • PHP bisa dicampur dengan HTML                                       │
│  • PHP diproses di server, yang dikirim ke browser adalah HTML        │
│  • File HARUS berekstensi .php (bukan .html)                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BACKEND vs FRONTEND                                                 │
│     • Frontend: Browser, HTML/CSS/JS, tampilan                        │
│     • Backend: Server, PHP/Database, logic & data                     │
│                                                                         │
│  2. CLIENT-SERVER MODEL                                                 │
│     • Client (browser) mengirim REQUEST                               │
│     • Server memproses dan mengirim RESPONSE                          │
│     • Komunikasi via HTTP                                              │
│                                                                         │
│  3. HTTP                                                                │
│     • Methods: GET (ambil), POST (kirim)                              │
│     • Status: 200 (OK), 404 (Not Found), 500 (Error)                 │
│     • Request & Response memiliki header dan body                     │
│                                                                         │
│  4. WEB SERVER                                                          │
│     • Apache, NGINX, IIS                                               │
│     • Development: XAMPP, WAMP, Laragon                               │
│                                                                         │
│  5. PHP                                                                 │
│     • Bahasa server-side populer                                       │
│     • Mudah dipelajari, banyak digunakan                              │
│     • Framework: Laravel, CodeIgniter                                  │
│                                                                         │
│  6. SETUP                                                               │
│     • Install XAMPP                                                    │
│     • Project di htdocs/                                               │
│     • Akses via http://localhost/                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Latihan

```
LATIHAN

1. Install XAMPP di komputer Anda.
   Jalankan Apache, buka http://localhost di browser.

2. Buat file info.php di htdocs/ dengan isi:
   <?php phpinfo(); ?>
   Akses di browser untuk melihat informasi PHP.

3. Buat file hello.php yang menampilkan:
   - Nama Anda
   - NIM
   - Tanggal dan waktu sekarang (gunakan date())

4. Jelaskan perbedaan antara:
   a. Frontend dan Backend
   b. GET dan POST
   c. Website statis dan dinamis

5. Sebutkan 5 HTTP Status Code dan artinya.

6. Mengapa PHP code tidak terlihat di "View Source" browser?

7. Buat halaman dengan HTML + PHP yang menampilkan
   pesan berbeda berdasarkan waktu:
   - Pagi (05-11): "Selamat Pagi!"
   - Siang (12-14): "Selamat Siang!"
   - Sore (15-18): "Selamat Sore!"
   - Malam (19-04): "Selamat Malam!"
```

---

## 14. Referensi

1. PHP Documentation - https://www.php.net/docs.php
2. MDN Web Docs - HTTP - https://developer.mozilla.org/en-US/docs/Web/HTTP
3. W3Schools PHP Tutorial - https://www.w3schools.com/php/
4. XAMPP Official - https://www.apachefriends.org/

---

## 15. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**PHP Dasar (Syntax, Variabel, Control Flow)**
- Syntax dasar PHP
- Variabel dan tipe data
- Operator
- Conditional (if, switch)
- Looping (for, while, foreach)
- Array
