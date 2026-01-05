# Pengantar Teknologi Web
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** web, internet, HTTP, client-server, browser, frontend, backend, URL, web development

---

## 1. Pendahuluan

```
PENGANTAR TEKNOLOGI WEB

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Teknologi web adalah fondasi dari internet modern yang kita gunakan  │
│  setiap hari. Dari browsing social media hingga e-commerce, semuanya  │
│  berjalan di atas teknologi web.                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EVOLUSI WEB:                                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1990s          2000s          2010s          2020s             │   │
│  │    │              │              │              │               │   │
│  │  Web 1.0       Web 2.0       Web 3.0       Web 4.0+            │   │
│  │  ┌─────┐      ┌─────┐      ┌─────┐      ┌─────┐               │   │
│  │  │Read │  →   │Read/│  →   │Read/│  →   │Intelli-│            │   │
│  │  │Only │      │Write│      │Own  │      │gent   │            │   │
│  │  └─────┘      └─────┘      └─────┘      └─────┘               │   │
│  │                                                                  │   │
│  │  Statis        Interaktif    Desentralisasi  AI-Powered       │   │
│  │  HTML          AJAX, Social   Blockchain     Semantic Web     │   │
│  │                Media                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami sejarah dan perkembangan teknologi web               │   │
│  │ • Menguasai konsep client-server architecture                  │   │
│  │ • Memahami cara kerja protokol HTTP/HTTPS                      │   │
│  │ • Mengenal komponen teknologi web (HTML, CSS, JavaScript)      │   │
│  │ • Memahami perbedaan frontend dan backend                       │   │
│  │ • Mengenal tools dan environment web development                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Sejarah Singkat World Wide Web

```
SEJARAH WORLD WIDE WEB

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIMELINE PENTING:                                                     │
│                                                                         │
│  1969 ─ ARPANET                                                        │
│         │ Cikal bakal internet, proyek militer AS                      │
│         │                                                              │
│  1989 ─ Tim Berners-Lee                                                │
│         │ Mengusulkan World Wide Web di CERN                           │
│         │                                                              │
│  1990 ─ Browser Pertama                                                │
│         │ WorldWideWeb (kemudian Nexus)                                │
│         │                                                              │
│  1993 ─ Mosaic Browser                                                 │
│         │ Browser grafis pertama yang populer                          │
│         │                                                              │
│  1994 ─ Netscape Navigator                                             │
│         │ Browser komersial pertama                                    │
│         │                                                              │
│  1995 ─ JavaScript, Internet Explorer                                  │
│         │ Era browser wars dimulai                                     │
│         │                                                              │
│  1996 ─ CSS                                                            │
│         │ Cascading Style Sheets diperkenalkan                        │
│         │                                                              │
│  2004 ─ Web 2.0, AJAX                                                  │
│         │ Era aplikasi web interaktif (Gmail, Maps)                    │
│         │                                                              │
│  2008 ─ HTML5                                                          │
│         │ Standar web modern                                           │
│         │                                                              │
│  2010+ ─ Mobile First, Frameworks                                      │
│         │ React, Angular, Vue.js                                       │
│         │                                                              │
│  2020+ ─ JAMstack, Serverless                                          │
│           Web modern dan cloud-native                                  │
│                                                                         │
│  PENEMU WWW:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Sir Tim Berners-Lee (1955-)                                    │   │
│  │  • Ilmuwan komputer Inggris                                     │   │
│  │  • Penemu WWW di CERN tahun 1989                                │   │
│  │  • Membuat protokol HTTP, HTML, dan URL                         │   │
│  │  • Pendiri W3C (World Wide Web Consortium)                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Arsitektur Client-Server

```
ARSITEKTUR CLIENT-SERVER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Web bekerja dengan model CLIENT-SERVER:                               │
│                                                                         │
│  ┌──────────────┐                           ┌──────────────┐           │
│  │              │      HTTP Request         │              │           │
│  │   CLIENT     │  ────────────────────▶   │   SERVER     │           │
│  │   (Browser)  │                           │   (Apache,   │           │
│  │              │      HTTP Response        │    Nginx,    │           │
│  │  🖥️ / 📱    │  ◀────────────────────   │    Node.js)  │           │
│  │              │                           │              │           │
│  └──────────────┘                           └──────────────┘           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROSES LENGKAP MENGAKSES WEBSITE:                                     │
│                                                                         │
│  1. User mengetik URL di browser                                       │
│     ┌─────────────────────────────────────┐                            │
│     │  https://www.example.com/page.html  │                            │
│     └─────────────────────────────────────┘                            │
│                          │                                             │
│                          ▼                                             │
│  2. DNS Lookup - Mencari IP address dari domain                        │
│     ┌─────────────────────────────────────┐                            │
│     │  www.example.com → 93.184.216.34    │                            │
│     └─────────────────────────────────────┘                            │
│                          │                                             │
│                          ▼                                             │
│  3. Browser mengirim HTTP Request                                      │
│     ┌─────────────────────────────────────┐                            │
│     │  GET /page.html HTTP/1.1            │                            │
│     │  Host: www.example.com              │                            │
│     └─────────────────────────────────────┘                            │
│                          │                                             │
│                          ▼                                             │
│  4. Server memproses request                                           │
│     ┌─────────────────────────────────────┐                            │
│     │  Server mencari file page.html      │                            │
│     │  atau menjalankan script            │                            │
│     └─────────────────────────────────────┘                            │
│                          │                                             │
│                          ▼                                             │
│  5. Server mengirim HTTP Response                                      │
│     ┌─────────────────────────────────────┐                            │
│     │  HTTP/1.1 200 OK                    │                            │
│     │  Content-Type: text/html            │                            │
│     │                                     │                            │
│     │  <html>...</html>                   │                            │
│     └─────────────────────────────────────┘                            │
│                          │                                             │
│                          ▼                                             │
│  6. Browser merender halaman                                           │
│     ┌─────────────────────────────────────┐                            │
│     │  Parse HTML → Build DOM → Render    │                            │
│     └─────────────────────────────────────┘                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. URL (Uniform Resource Locator)

```
ANATOMI URL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  URL adalah alamat unik untuk setiap resource di web.                  │
│                                                                         │
│  STRUKTUR URL:                                                         │
│                                                                         │
│  https://www.example.com:443/path/page.html?name=value#section         │
│  └──┬──┘└───────┬───────┘└┬─┘└──────┬──────┘└────┬────┘└───┬───┘       │
│     │           │         │        │            │         │            │
│  Scheme      Domain     Port     Path        Query     Fragment        │
│  (Protocol)  (Host)                         String                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PENJELASAN:                                                           │
│                                                                         │
│  ┌─────────────┬───────────────────────────────────────────────────┐   │
│  │  Komponen   │  Penjelasan                                       │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │  Scheme     │  Protokol (http, https, ftp, mailto)             │   │
│  │  Domain     │  Alamat server (www.example.com)                 │   │
│  │  Port       │  Nomor port (80=HTTP, 443=HTTPS) - opsional      │   │
│  │  Path       │  Lokasi resource di server (/path/page.html)     │   │
│  │  Query      │  Parameter (key=value pairs) - opsional          │   │
│  │  Fragment   │  Anchor ke section tertentu (#section) - opsional│   │
│  └─────────────┴───────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH URL:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  https://www.google.com/search?q=web+development                │   │
│  │                                                                  │   │
│  │  • Scheme: https (secure)                                       │   │
│  │  • Domain: www.google.com                                       │   │
│  │  • Path: /search                                                │   │
│  │  • Query: q=web+development (search term)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Protokol HTTP/HTTPS

```
PROTOKOL HTTP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HTTP (HyperText Transfer Protocol) adalah protokol komunikasi         │
│  untuk transfer data di web.                                           │
│                                                                         │
│  HTTP REQUEST METHODS:                                                 │
│  ┌────────────┬────────────────────────────────────────────────────┐   │
│  │   Method   │  Penggunaan                                        │   │
│  ├────────────┼────────────────────────────────────────────────────┤   │
│  │   GET      │  Mengambil data (tidak mengubah server)           │   │
│  │   POST     │  Mengirim data baru (create)                      │   │
│  │   PUT      │  Memperbarui data keseluruhan (replace)           │   │
│  │   PATCH    │  Memperbarui sebagian data                        │   │
│  │   DELETE   │  Menghapus data                                   │   │
│  │   HEAD     │  Seperti GET tapi hanya header                    │   │
│  │   OPTIONS  │  Mengetahui method yang didukung                  │   │
│  └────────────┴────────────────────────────────────────────────────┘   │
│                                                                         │
│  HTTP STATUS CODES:                                                    │
│  ┌────────────┬────────────────────────────────────────────────────┐   │
│  │   Range    │  Kategori                                          │   │
│  ├────────────┼────────────────────────────────────────────────────┤   │
│  │ 1xx (100)  │  Informational - Request diterima, proses berlanjut│   │
│  │ 2xx (200)  │  Success - Request berhasil                       │   │
│  │ 3xx (301)  │  Redirection - Perlu aksi tambahan                │   │
│  │ 4xx (404)  │  Client Error - Kesalahan dari client             │   │
│  │ 5xx (500)  │  Server Error - Kesalahan dari server             │   │
│  └────────────┴────────────────────────────────────────────────────┘   │
│                                                                         │
│  STATUS CODES UMUM:                                                    │
│  ┌──────┬──────────────────────────────────────────────────────────┐   │
│  │ Code │  Meaning                                                 │   │
│  ├──────┼──────────────────────────────────────────────────────────┤   │
│  │ 200  │  OK - Request berhasil                                  │   │
│  │ 201  │  Created - Resource baru dibuat                         │   │
│  │ 301  │  Moved Permanently - URL pindah permanen               │   │
│  │ 302  │  Found - Redirect sementara                            │   │
│  │ 400  │  Bad Request - Request tidak valid                     │   │
│  │ 401  │  Unauthorized - Perlu autentikasi                      │   │
│  │ 403  │  Forbidden - Akses ditolak                             │   │
│  │ 404  │  Not Found - Resource tidak ditemukan                  │   │
│  │ 500  │  Internal Server Error - Error di server               │   │
│  │ 503  │  Service Unavailable - Server tidak tersedia           │   │
│  └──────┴──────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HTTP vs HTTPS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  HTTP:   Data dikirim dalam plain text (tidak aman)            │   │
│  │  HTTPS:  Data dienkripsi dengan SSL/TLS (aman)                 │   │
│  │                                                                  │   │
│  │  ⚠️ Selalu gunakan HTTPS untuk website yang menangani         │   │
│  │     data sensitif (login, pembayaran, dll)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Komponen Teknologi Web

```
TEKNOLOGI WEB: HTML, CSS, JAVASCRIPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Website dibangun dari 3 teknologi utama:                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐          │   │
│  │   │    HTML     │   │    CSS      │   │ JavaScript  │          │   │
│  │   │  (Struktur) │   │   (Style)   │   │ (Behavior)  │          │   │
│  │   │             │   │             │   │             │          │   │
│  │   │   🏗️       │   │   🎨        │   │   ⚡       │          │   │
│  │   │             │   │             │   │             │          │   │
│  │   │  Kerangka   │   │  Tampilan   │   │ Interaksi   │          │   │
│  │   │  Konten     │   │  Visual     │   │ Dinamis     │          │   │
│  │   └─────────────┘   └─────────────┘   └─────────────┘          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI: Membangun Rumah                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  HTML = Struktur bangunan (dinding, atap, pintu, jendela)      │   │
│  │  CSS  = Dekorasi interior (cat, furniture, pencahayaan)        │   │
│  │  JS   = Instalasi listrik & sistem (lampu, AC, smart home)     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HTML (HyperText Markup Language):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!DOCTYPE html>                                                │   │
│  │  <html>                                                         │   │
│  │    <head>                                                       │   │
│  │      <title>Judul Halaman</title>                               │   │
│  │    </head>                                                      │   │
│  │    <body>                                                       │   │
│  │      <h1>Heading</h1>                                           │   │
│  │      <p>Paragraf teks.</p>                                      │   │
│  │    </body>                                                      │   │
│  │  </html>                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CSS (Cascading Style Sheets):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  h1 {                                                           │   │
│  │    color: blue;                                                 │   │
│  │    font-size: 24px;                                             │   │
│  │    text-align: center;                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  p {                                                            │   │
│  │    margin: 10px;                                                │   │
│  │    line-height: 1.5;                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JavaScript:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Menambah interaktivitas                                     │   │
│  │  document.querySelector('button').addEventListener('click',     │   │
│  │    function() {                                                 │   │
│  │      alert('Tombol diklik!');                                   │   │
│  │    }                                                            │   │
│  │  );                                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Frontend vs Backend

```
FRONTEND VS BACKEND

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────────┐│
│  │                        FULL STACK                                  ││
│  │  ┌─────────────────────────┐  ┌─────────────────────────┐         ││
│  │  │       FRONTEND          │  │        BACKEND         │         ││
│  │  │   (Client-Side)         │  │    (Server-Side)       │         ││
│  │  │                         │  │                         │         ││
│  │  │  ┌─────────────────┐   │  │  ┌─────────────────┐   │         ││
│  │  │  │  User Interface │   │  │  │  Business Logic │   │         ││
│  │  │  │  HTML, CSS, JS  │   │  │  │  PHP, Python,   │   │         ││
│  │  │  │                 │   │  │  │  Node.js, Java  │   │         ││
│  │  │  └─────────────────┘   │  │  └─────────────────┘   │         ││
│  │  │                         │  │                         │         ││
│  │  │  • Tampilan website    │  │  • Logika aplikasi     │         ││
│  │  │  • Animasi, efek      │  │  • Koneksi database    │         ││
│  │  │  • Form validation    │  │  • Autentikasi         │         ││
│  │  │  • Responsif design   │  │  • API endpoints       │         ││
│  │  │                         │  │                         │         ││
│  │  │  "Apa yang user lihat"│  │  "Apa yang user         │         ││
│  │  │                         │  │   tidak lihat"         │         ││
│  │  │                         │  │                         │         ││
│  │  └─────────────────────────┘  └─────────────────────────┘         ││
│  │               ▲                          ▲                         ││
│  │               │       HTTP/HTTPS         │                         ││
│  │               └──────────────────────────┘                         ││
│  │                         API                                        ││
│  └────────────────────────────────────────────────────────────────────┘│
│                                                                         │
│  TEKNOLOGI POPULER:                                                    │
│                                                                         │
│  FRONTEND:                      BACKEND:                               │
│  ┌─────────────────────┐       ┌─────────────────────┐                │
│  │ • HTML5, CSS3       │       │ • PHP               │                │
│  │ • JavaScript        │       │ • Python (Django,   │                │
│  │ • React, Vue,       │       │   Flask)            │                │
│  │   Angular           │       │ • Node.js (Express) │                │
│  │ • Bootstrap,        │       │ • Java (Spring)     │                │
│  │   Tailwind CSS      │       │ • Ruby (Rails)      │                │
│  └─────────────────────┘       │ • Go, Rust          │                │
│                                └─────────────────────┘                │
│                                                                         │
│  DATABASE:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • MySQL, PostgreSQL (Relational)                                │   │
│  │ • MongoDB (NoSQL Document)                                      │   │
│  │ • Redis (Key-Value Cache)                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Web Browser

```
WEB BROWSER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Browser adalah aplikasi yang digunakan untuk mengakses web.          │
│                                                                         │
│  BROWSER POPULER:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  🌐 Google Chrome    │ Market share ~65%                       │   │
│  │  🦊 Mozilla Firefox  │ Open source, privacy-focused            │   │
│  │  🧭 Safari           │ Bawaan macOS/iOS                        │   │
│  │  🔷 Microsoft Edge   │ Chromium-based, bawaan Windows 10+      │   │
│  │  🎭 Opera            │ Fitur unik (VPN, sidebar)               │   │
│  │  🦁 Brave            │ Privacy & crypto focused                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN BROWSER:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. User Interface (UI)                                         │   │
│  │     Address bar, tombol navigasi, bookmarks                     │   │
│  │                                                                  │   │
│  │  2. Browser Engine                                               │   │
│  │     Menghubungkan UI dengan rendering engine                    │   │
│  │                                                                  │   │
│  │  3. Rendering Engine                                             │   │
│  │     Parse HTML/CSS, render halaman                              │   │
│  │     - Blink (Chrome, Edge, Opera)                               │   │
│  │     - Gecko (Firefox)                                           │   │
│  │     - WebKit (Safari)                                           │   │
│  │                                                                  │   │
│  │  4. JavaScript Engine                                            │   │
│  │     Menjalankan kode JavaScript                                 │   │
│  │     - V8 (Chrome, Edge)                                         │   │
│  │     - SpiderMonkey (Firefox)                                    │   │
│  │     - JavaScriptCore (Safari)                                   │   │
│  │                                                                  │   │
│  │  5. Networking                                                   │   │
│  │     Handle HTTP requests                                        │   │
│  │                                                                  │   │
│  │  6. Data Storage                                                 │   │
│  │     Cookies, LocalStorage, IndexedDB                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEVELOPER TOOLS (F12):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Elements: Inspect & edit HTML/CSS                            │   │
│  │  • Console: JavaScript console & errors                         │   │
│  │  • Network: Monitor HTTP requests                               │   │
│  │  • Sources: Debug JavaScript                                    │   │
│  │  • Application: Storage, cookies, cache                         │   │
│  │  • Performance: Analyze page load time                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Tools untuk Web Development

```
TOOLS WEB DEVELOPMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEXT EDITOR / IDE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Visual Studio Code (VS Code) ⭐ - Paling populer, gratis     │   │
│  │  • Sublime Text - Ringan dan cepat                              │   │
│  │  • Atom - Open source dari GitHub                               │   │
│  │  • WebStorm - IDE berbayar dari JetBrains                       │   │
│  │  • Notepad++ - Sederhana untuk pemula                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EKSTENSI VS CODE UNTUK WEB:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Live Server - Auto-reload browser                            │   │
│  │  • Prettier - Code formatter                                    │   │
│  │  • ESLint - JavaScript linter                                   │   │
│  │  • HTML CSS Support - Autocomplete                              │   │
│  │  • Emmet - HTML/CSS shortcuts                                   │   │
│  │  • Auto Rename Tag - Rename paired tags                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERSION CONTROL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Git - Version control system                                 │   │
│  │  • GitHub / GitLab / Bitbucket - Repository hosting             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PACKAGE MANAGERS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • npm (Node Package Manager)                                   │   │
│  │  • yarn - Alternative to npm                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BROWSER EXTENSIONS:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • React Developer Tools                                        │   │
│  │  • Vue.js devtools                                              │   │
│  │  • Web Developer                                                │   │
│  │  • ColorZilla - Color picker                                    │   │
│  │  • WhatFont - Font identifier                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ONLINE TOOLS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • CodePen - HTML/CSS/JS playground                             │   │
│  │  • JSFiddle - JavaScript sandbox                                │   │
│  │  • Figma - UI/UX design                                         │   │
│  │  • Can I Use - Browser compatibility check                      │   │
│  │  • Google Fonts - Free web fonts                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Website Statis vs Dinamis

```
WEBSITE STATIS VS DINAMIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WEBSITE STATIS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Konten tetap sama untuk setiap pengunjung.                    │   │
│  │                                                                  │   │
│  │  User ───▶ Server ───▶ File HTML yang sama                     │   │
│  │                                                                  │   │
│  │  Teknologi: HTML, CSS, JavaScript (frontend saja)              │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Landing page                                                 │   │
│  │  • Portfolio website                                            │   │
│  │  • Dokumentasi                                                  │   │
│  │  • Blog sederhana (JAMstack)                                    │   │
│  │                                                                  │   │
│  │  ✅ Kelebihan: Cepat, aman, mudah di-host                      │   │
│  │  ❌ Kekurangan: Tidak interaktif, update manual                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WEBSITE DINAMIS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Konten dihasilkan berdasarkan request (dari database).        │   │
│  │                                                                  │   │
│  │  User ───▶ Server ───▶ Script ───▶ Database                    │   │
│  │                 ◀─────────────────────┘                         │   │
│  │             HTML yang di-generate                               │   │
│  │                                                                  │   │
│  │  Teknologi: PHP, Python, Node.js + Database                    │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • E-commerce (Tokopedia, Shopee)                               │   │
│  │  • Social media (Facebook, Twitter)                             │   │
│  │  • Web aplikasi (Gmail, Google Docs)                            │   │
│  │  • CMS (WordPress)                                              │   │
│  │                                                                  │   │
│  │  ✅ Kelebihan: Interaktif, personalisasi, CMS                  │   │
│  │  ❌ Kekurangan: Lebih kompleks, perlu server                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DALAM MATA KULIAH INI:                                                │
│  Kita akan fokus pada pembuatan WEBSITE STATIS menggunakan            │
│  HTML, CSS, dan JavaScript dasar.                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RINGKASAN CHAPTER 1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WEB adalah sistem dokumen yang saling terhubung via internet.        │
│                                                                         │
│  KONSEP PENTING:                                                       │
│  • Client-Server: Browser meminta, server merespons                   │
│  • URL: Alamat unik setiap resource                                   │
│  • HTTP/HTTPS: Protokol komunikasi web                                │
│                                                                         │
│  TEKNOLOGI WEB:                                                        │
│  • HTML: Struktur dan konten                                          │
│  • CSS: Styling dan layout                                            │
│  • JavaScript: Interaktivitas                                         │
│                                                                         │
│  FRONTEND vs BACKEND:                                                  │
│  • Frontend: Apa yang user lihat (HTML, CSS, JS)                      │
│  • Backend: Server-side logic (PHP, Python, Node.js)                  │
│                                                                         │
│  TOOLS:                                                                │
│  • VS Code sebagai text editor                                        │
│  • Browser Developer Tools (F12)                                      │
│  • Git untuk version control                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

### Latihan 1: Eksplorasi
1. Buka browser dan tekan F12 (Developer Tools)
2. Pergi ke tab "Network" dan refresh halaman
3. Amati HTTP requests yang terjadi

### Latihan 2: Analisis URL
1. Buka 5 website favorit Anda
2. Catat dan analisis struktur URL masing-masing
3. Identifikasi: scheme, domain, path, query string

### Latihan 3: Setup Environment
1. Install Visual Studio Code
2. Install ekstensi: Live Server, Prettier, HTML CSS Support
3. Buat file `index.html` sederhana dan jalankan dengan Live Server

---

## 13. Referensi

1. MDN Web Docs. "How the Web Works." Mozilla.
2. W3Schools. "Web Development Tutorials."
3. Berners-Lee, Tim. "Weaving the Web." Harper Business.

---

## 14. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**HTML Dasar**
- Struktur dokumen HTML
- Tag, elemen, dan atribut
- Heading, paragraf, dan list
- Link dan gambar
- Semantic HTML5
