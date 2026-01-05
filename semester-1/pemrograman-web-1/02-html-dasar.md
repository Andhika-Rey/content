# HTML Dasar
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** HTML, tag, elemen, atribut, heading, paragraf, list, link, gambar, semantic

---

## 1. Pendahuluan

```
HTML (HYPERTEXT MARKUP LANGUAGE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HTML adalah bahasa markup standar untuk membuat halaman web.          │
│  HTML mendefinisikan STRUKTUR dan KONTEN dari sebuah halaman web.      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POIN PENTING:                                                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • HTML bukan bahasa pemrograman, tapi MARKUP language         │   │
│  │  • HTML menggunakan TAG untuk menandai konten                  │   │
│  │  • Browser membaca HTML dan menampilkannya ke layar            │   │
│  │  • Versi terbaru: HTML5 (standar sejak 2014)                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALOGI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  HTML = Kerangka/Tulang dari tubuh manusia                     │   │
│  │  CSS  = Kulit, pakaian, tampilan luar                          │   │
│  │  JS   = Otak dan sistem saraf (fungsi dan interaksi)           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami struktur dasar dokumen HTML                         │   │
│  │ • Menguasai konsep tag, elemen, dan atribut                    │   │
│  │ • Menggunakan tag heading, paragraf, dan list                  │   │
│  │ • Membuat link dan menyisipkan gambar                          │   │
│  │ • Memahami semantic HTML5                                      │   │
│  │ • Membuat halaman HTML sederhana                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Struktur Dasar HTML

```
STRUKTUR DASAR DOKUMEN HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  <!DOCTYPE html>           ← Deklarasi tipe dokumen (HTML5)            │
│  <html lang="id">          ← Elemen root, dengan bahasa                │
│    <head>                  ← Metadata (tidak terlihat di browser)      │
│      <meta charset="UTF-8">                                            │
│      <meta name="viewport" content="width=device-width, initial-scale=1.0">
│      <title>Judul Halaman</title>                                      │
│    </head>                                                             │
│    <body>                  ← Konten yang terlihat di browser           │
│      <h1>Hello, World!</h1>                                            │
│      <p>Ini adalah paragraf pertama.</p>                               │
│    </body>                                                             │
│  </html>                                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PENJELASAN:                                                           │
│                                                                         │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │    Bagian       │  Fungsi                                       │   │
│  ├─────────────────┼───────────────────────────────────────────────┤   │
│  │ <!DOCTYPE html> │  Memberitahu browser ini adalah HTML5        │   │
│  │ <html>          │  Elemen root yang membungkus semua konten    │   │
│  │ <head>          │  Metadata: title, charset, CSS links, dll    │   │
│  │ <meta charset>  │  Encoding karakter (UTF-8 = universal)       │   │
│  │ <meta viewport> │  Responsif untuk mobile                      │   │
│  │ <title>         │  Judul di tab browser                        │   │
│  │ <body>          │  Konten yang ditampilkan ke pengguna         │   │
│  └─────────────────┴───────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ <html>                                                        │     │
│  │ ┌─────────────────────────────────────────────────────────┐   │     │
│  │ │ <head>                                                  │   │     │
│  │ │  metadata, title, links to CSS                         │   │     │
│  │ └─────────────────────────────────────────────────────────┘   │     │
│  │ ┌─────────────────────────────────────────────────────────┐   │     │
│  │ │ <body>                                                  │   │     │
│  │ │  semua konten yang terlihat                            │   │     │
│  │ │  heading, paragraf, gambar, dll                        │   │     │
│  │ └─────────────────────────────────────────────────────────┘   │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Tag, Elemen, dan Atribut

### 3.1 Konsep Tag dan Elemen

```
TAG DAN ELEMEN HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TAG adalah penanda yang memberitahu browser cara menampilkan konten.  │
│                                                                         │
│  ANATOMI ELEMEN HTML:                                                  │
│                                                                         │
│  <p class="intro">Ini adalah paragraf.</p>                             │
│   └┬┘└────┬─────┘└────────┬──────────┘└─┬┘                             │
│    │      │               │             │                              │
│  Opening Atribut       Konten       Closing                            │
│   Tag                               Tag                                │
│                                                                         │
│  ELEMEN = Opening Tag + Konten + Closing Tag                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JENIS TAG:                                                            │
│                                                                         │
│  1. PAIRED TAG (ada opening dan closing):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <h1>Heading</h1>                                               │   │
│  │  <p>Paragraf</p>                                                │   │
│  │  <div>Container</div>                                           │   │
│  │  <a href="#">Link</a>                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SELF-CLOSING TAG (void elements):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <br>        ← Line break                                      │   │
│  │  <hr>        ← Horizontal rule (garis horizontal)              │   │
│  │  <img>       ← Gambar                                          │   │
│  │  <input>     ← Input form                                      │   │
│  │  <meta>      ← Metadata                                        │   │
│  │  <link>      ← Link ke resource eksternal                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NESTED ELEMENTS (Elemen Bersarang):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <div>                                                          │   │
│  │    <h1>Judul</h1>                                               │   │
│  │    <p>Ini adalah <strong>teks tebal</strong> dalam paragraf.</p>│   │
│  │  </div>                                                         │   │
│  │                                                                  │   │
│  │  ⚠️ PENTING: Tutup tag dalam urutan yang benar!                │   │
│  │  ✅ <p><strong>text</strong></p>                                │   │
│  │  ❌ <p><strong>text</p></strong>                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Atribut

```
ATRIBUT HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Atribut memberikan informasi tambahan tentang elemen.                 │
│                                                                         │
│  SINTAKS:                                                              │
│  <tag atribut="nilai">Konten</tag>                                     │
│                                                                         │
│  ATRIBUT UMUM (Global Attributes):                                     │
│  ┌──────────────┬──────────────────────────────────────────────────┐   │
│  │   Atribut    │  Fungsi                                          │   │
│  ├──────────────┼──────────────────────────────────────────────────┤   │
│  │ id           │  Identifier unik untuk elemen                   │   │
│  │ class        │  Kelas untuk styling (bisa multiple)            │   │
│  │ style        │  Inline CSS styling                             │   │
│  │ title        │  Tooltip saat hover                             │   │
│  │ lang         │  Bahasa konten                                  │   │
│  │ hidden       │  Menyembunyikan elemen                          │   │
│  │ data-*       │  Custom data attributes                         │   │
│  └──────────────┴──────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PENGGUNAAN:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- ID: identifier unik -->                                   │   │
│  │  <div id="header">Header Website</div>                          │   │
│  │                                                                  │   │
│  │  <!-- Class: untuk styling, bisa banyak -->                     │   │
│  │  <p class="text-center text-bold">Teks penting</p>              │   │
│  │                                                                  │   │
│  │  <!-- Style: inline CSS (tidak direkomendasikan) -->            │   │
│  │  <p style="color: red;">Teks merah</p>                          │   │
│  │                                                                  │   │
│  │  <!-- Title: tooltip -->                                        │   │
│  │  <abbr title="HyperText Markup Language">HTML</abbr>            │   │
│  │                                                                  │   │
│  │  <!-- Data attribute: custom data -->                           │   │
│  │  <div data-user-id="123" data-role="admin">User Info</div>      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ID vs CLASS:                                                          │
│  ┌──────────────────────────────┬──────────────────────────────────┐   │
│  │          ID                  │          CLASS                   │   │
│  ├──────────────────────────────┼──────────────────────────────────┤   │
│  │ Harus unik dalam halaman    │ Bisa dipakai berkali-kali       │   │
│  │ Selector CSS: #id           │ Selector CSS: .class             │   │
│  │ Untuk satu elemen spesifik  │ Untuk grup elemen serupa        │   │
│  │ Contoh: #navbar, #footer    │ Contoh: .btn, .card, .text-red  │   │
│  └──────────────────────────────┴──────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Heading dan Paragraf

```
HEADING DAN PARAGRAF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HEADING (h1 - h6):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <h1>Heading 1 (Paling Penting)</h1>     ← 1 per halaman       │   │
│  │  <h2>Heading 2</h2>                                             │   │
│  │  <h3>Heading 3</h3>                                             │   │
│  │  <h4>Heading 4</h4>                                             │   │
│  │  <h5>Heading 5</h5>                                             │   │
│  │  <h6>Heading 6 (Paling Kecil)</h6>                              │   │
│  │                                                                  │   │
│  │  ⚡ TIPS:                                                       │   │
│  │  • Hanya 1 <h1> per halaman (SEO)                              │   │
│  │  • Jangan skip level (h1 → h3)                                 │   │
│  │  • Heading untuk struktur, bukan styling                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH STRUKTUR HEADING:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <h1>Panduan Belajar Pemrograman</h1>                           │   │
│  │    <h2>1. Pengenalan</h2>                                       │   │
│  │      <h3>1.1 Apa itu Pemrograman?</h3>                          │   │
│  │      <h3>1.2 Mengapa Belajar Pemrograman?</h3>                  │   │
│  │    <h2>2. Bahasa Pemrograman</h2>                               │   │
│  │      <h3>2.1 Python</h3>                                        │   │
│  │      <h3>2.2 JavaScript</h3>                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARAGRAF:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <p>Ini adalah paragraf pertama. Paragraf digunakan untuk      │   │
│  │  mengelompokkan teks yang berhubungan.</p>                      │   │
│  │                                                                  │   │
│  │  <p>Ini adalah paragraf kedua. Setiap paragraf secara          │   │
│  │  otomatis memiliki jarak (margin) antar paragraf.</p>           │   │
│  │                                                                  │   │
│  │  <!-- Line break tanpa paragraf baru -->                        │   │
│  │  <p>Baris pertama<br>Baris kedua (sama paragraf)</p>            │   │
│  │                                                                  │   │
│  │  <!-- Horizontal rule (garis pemisah) -->                       │   │
│  │  <hr>                                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Text Formatting

```
TEXT FORMATTING TAGS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEMANTIC TEXT FORMATTING:                                             │
│  ┌───────────────┬───────────────────────────────────────────────────┐ │
│  │     Tag       │  Fungsi & Tampilan                                │ │
│  ├───────────────┼───────────────────────────────────────────────────┤ │
│  │ <strong>      │  Teks penting (tebal) - semantic                 │ │
│  │ <em>          │  Penekanan (italic) - semantic                   │ │
│  │ <mark>        │  Highlight (yellow background)                   │ │
│  │ <del>         │  Teks dihapus (strikethrough)                    │ │
│  │ <ins>         │  Teks ditambahkan (underline)                    │ │
│  │ <sub>         │  Subscript (H₂O)                                 │ │
│  │ <sup>         │  Superscript (x²)                                │ │
│  │ <code>        │  Kode inline (monospace)                         │ │
│  │ <pre>         │  Preformatted text (preserve whitespace)         │ │
│  │ <blockquote>  │  Kutipan blok                                    │ │
│  │ <q>           │  Kutipan inline                                  │ │
│  │ <abbr>        │  Singkatan (dengan title)                        │ │
│  │ <cite>        │  Judul karya                                     │ │
│  │ <small>       │  Teks kecil (fine print)                         │ │
│  └───────────────┴───────────────────────────────────────────────────┘ │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <p>Ini adalah <strong>teks penting</strong> dan ini           │   │
│  │  <em>teks dengan penekanan</em>.</p>                            │   │
│  │                                                                  │   │
│  │  <p>Rumus air adalah H<sub>2</sub>O dan                         │   │
│  │  rumus kuadrat adalah x<sup>2</sup>.</p>                        │   │
│  │                                                                  │   │
│  │  <p>Gunakan <code>console.log()</code> untuk debugging.</p>     │   │
│  │                                                                  │   │
│  │  <blockquote>                                                   │   │
│  │    "The only way to do great work is to love what you do."     │   │
│  │    <cite>- Steve Jobs</cite>                                    │   │
│  │  </blockquote>                                                  │   │
│  │                                                                  │   │
│  │  <p><abbr title="HyperText Markup Language">HTML</abbr> adalah  │   │
│  │  bahasa markup untuk web.</p>                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ⚠️ <b> vs <strong>, <i> vs <em>:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <b>, <i>      → Visual only (tidak semantic)                  │   │
│  │  <strong>,<em> → Semantic (meaningful for SEO & accessibility) │   │
│  │                                                                  │   │
│  │  Gunakan <strong> dan <em> untuk konten bermakna!              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. List (Daftar)

```
LIST HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. UNORDERED LIST (Bullet Points):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <ul>                                                           │   │
│  │    <li>Item pertama</li>                                        │   │
│  │    <li>Item kedua</li>                                          │   │
│  │    <li>Item ketiga</li>                                         │   │
│  │  </ul>                                                          │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  • Item pertama                                                 │   │
│  │  • Item kedua                                                   │   │
│  │  • Item ketiga                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. ORDERED LIST (Numbered):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <ol>                                                           │   │
│  │    <li>Langkah pertama</li>                                     │   │
│  │    <li>Langkah kedua</li>                                       │   │
│  │    <li>Langkah ketiga</li>                                      │   │
│  │  </ol>                                                          │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  1. Langkah pertama                                             │   │
│  │  2. Langkah kedua                                               │   │
│  │  3. Langkah ketiga                                              │   │
│  │                                                                  │   │
│  │  <!-- Atribut untuk ordered list -->                            │   │
│  │  <ol type="A">...</ol>   → A, B, C                             │   │
│  │  <ol type="a">...</ol>   → a, b, c                             │   │
│  │  <ol type="I">...</ol>   → I, II, III                          │   │
│  │  <ol type="i">...</ol>   → i, ii, iii                          │   │
│  │  <ol start="5">...</ol>  → mulai dari 5                        │   │
│  │  <ol reversed>...</ol>   → urutan terbalik                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DESCRIPTION LIST:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <dl>                                                           │   │
│  │    <dt>HTML</dt>                                                │   │
│  │    <dd>HyperText Markup Language</dd>                           │   │
│  │                                                                  │   │
│  │    <dt>CSS</dt>                                                 │   │
│  │    <dd>Cascading Style Sheets</dd>                              │   │
│  │  </dl>                                                          │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  HTML                                                           │   │
│  │      HyperText Markup Language                                  │   │
│  │  CSS                                                            │   │
│  │      Cascading Style Sheets                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. NESTED LIST (List Bersarang):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <ul>                                                           │   │
│  │    <li>Frontend                                                 │   │
│  │      <ul>                                                       │   │
│  │        <li>HTML</li>                                            │   │
│  │        <li>CSS</li>                                             │   │
│  │        <li>JavaScript</li>                                      │   │
│  │      </ul>                                                      │   │
│  │    </li>                                                        │   │
│  │    <li>Backend                                                  │   │
│  │      <ul>                                                       │   │
│  │        <li>PHP</li>                                             │   │
│  │        <li>Python</li>                                          │   │
│  │      </ul>                                                      │   │
│  │    </li>                                                        │   │
│  │  </ul>                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Link (Anchor)

```
LINK HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tag <a> (anchor) digunakan untuk membuat hyperlink.                   │
│                                                                         │
│  SINTAKS DASAR:                                                        │
│  <a href="URL">Teks Link</a>                                           │
│                                                                         │
│  JENIS LINK:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Link Eksternal (ke website lain):                           │   │
│  │  <a href="https://www.google.com">Google</a>                    │   │
│  │                                                                  │   │
│  │  2. Link Internal (halaman yang sama):                          │   │
│  │  <a href="about.html">Tentang Kami</a>                          │   │
│  │  <a href="pages/contact.html">Kontak</a>                        │   │
│  │                                                                  │   │
│  │  3. Link ke Section (anchor/bookmark):                          │   │
│  │  <a href="#section1">Ke Section 1</a>                           │   │
│  │  ...                                                            │   │
│  │  <h2 id="section1">Section 1</h2>                               │   │
│  │                                                                  │   │
│  │  4. Link Email:                                                 │   │
│  │  <a href="mailto:email@example.com">Kirim Email</a>             │   │
│  │                                                                  │   │
│  │  5. Link Telepon:                                               │   │
│  │  <a href="tel:+6281234567890">Hubungi Kami</a>                  │   │
│  │                                                                  │   │
│  │  6. Link Download:                                              │   │
│  │  <a href="file.pdf" download>Download PDF</a>                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATRIBUT PENTING:                                                      │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │   Atribut     │  Fungsi                                         │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ href          │  URL tujuan (required)                         │   │
│  │ target        │  Cara membuka link                             │   │
│  │               │  _self (default), _blank (tab baru)            │   │
│  │ title         │  Tooltip saat hover                            │   │
│  │ rel           │  Relationship (noopener, nofollow)             │   │
│  │ download      │  Trigger download file                         │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LENGKAP:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Buka di tab baru dengan keamanan -->                      │   │
│  │  <a href="https://github.com"                                   │   │
│  │     target="_blank"                                             │   │
│  │     rel="noopener noreferrer"                                   │   │
│  │     title="Kunjungi GitHub">                                    │   │
│  │     GitHub                                                      │   │
│  │  </a>                                                           │   │
│  │                                                                  │   │
│  │  <!-- Link dengan gambar -->                                    │   │
│  │  <a href="index.html">                                          │   │
│  │    <img src="logo.png" alt="Logo">                              │   │
│  │  </a>                                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PATH (Lokasi File):                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ABSOLUTE PATH:                                                 │   │
│  │  href="https://example.com/page.html"                           │   │
│  │  href="/images/logo.png"  (dari root)                          │   │
│  │                                                                  │   │
│  │  RELATIVE PATH:                                                 │   │
│  │  href="page.html"         (folder yang sama)                   │   │
│  │  href="sub/page.html"     (subfolder)                          │   │
│  │  href="../page.html"      (folder parent)                      │   │
│  │  href="../../page.html"   (2 level ke atas)                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Gambar (Image)

```
GAMBAR HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tag <img> digunakan untuk menyisipkan gambar.                        │
│                                                                         │
│  SINTAKS:                                                              │
│  <img src="path/gambar.jpg" alt="Deskripsi gambar">                    │
│                                                                         │
│  ATRIBUT WAJIB & PENTING:                                              │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │   Atribut     │  Fungsi                                         │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ src           │  Source/path gambar (WAJIB)                    │   │
│  │ alt           │  Teks alternatif (WAJIB untuk accessibility)   │   │
│  │ width         │  Lebar gambar (pixel atau %)                   │   │
│  │ height        │  Tinggi gambar (pixel atau %)                  │   │
│  │ title         │  Tooltip saat hover                            │   │
│  │ loading       │  lazy (load when visible) atau eager           │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Gambar dasar -->                                          │   │
│  │  <img src="foto.jpg" alt="Foto pemandangan">                    │   │
│  │                                                                  │   │
│  │  <!-- Dengan ukuran -->                                         │   │
│  │  <img src="logo.png"                                            │   │
│  │       alt="Logo perusahaan"                                     │   │
│  │       width="200"                                               │   │
│  │       height="100">                                             │   │
│  │                                                                  │   │
│  │  <!-- Lazy loading (HTML5) -->                                  │   │
│  │  <img src="gambar-besar.jpg"                                    │   │
│  │       alt="Gambar besar"                                        │   │
│  │       loading="lazy">                                           │   │
│  │                                                                  │   │
│  │  <!-- Gambar sebagai link -->                                   │   │
│  │  <a href="halaman.html">                                        │   │
│  │    <img src="button.png" alt="Klik di sini">                    │   │
│  │  </a>                                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMAT GAMBAR:                                                        │
│  ┌─────────────┬───────────────────────────────────────────────────┐   │
│  │   Format    │  Penggunaan                                       │   │
│  ├─────────────┼───────────────────────────────────────────────────┤   │
│  │ JPEG/JPG    │  Foto, gambar dengan banyak warna               │   │
│  │ PNG         │  Gambar dengan transparansi, logo               │   │
│  │ GIF         │  Animasi sederhana, icon                        │   │
│  │ SVG         │  Icon, logo, grafik vektor (scalable)           │   │
│  │ WebP        │  Format modern, lebih kecil & berkualitas       │   │
│  │ AVIF        │  Format terbaru, kompresi terbaik               │   │
│  └─────────────┴───────────────────────────────────────────────────┘   │
│                                                                         │
│  FIGURE & FIGCAPTION (Semantic):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <figure>                                                       │   │
│  │    <img src="diagram.png" alt="Diagram arsitektur">             │   │
│  │    <figcaption>Gambar 1: Arsitektur sistem</figcaption>         │   │
│  │  </figure>                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Semantic HTML5

```
SEMANTIC HTML5

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Semantic HTML menggunakan tag yang menjelaskan MAKNA konten,          │
│  bukan hanya tampilan.                                                 │
│                                                                         │
│  NON-SEMANTIC vs SEMANTIC:                                             │
│  ┌──────────────────────────┬──────────────────────────────────────┐   │
│  │     NON-SEMANTIC         │         SEMANTIC                     │   │
│  ├──────────────────────────┼──────────────────────────────────────┤   │
│  │ <div id="header">        │ <header>                             │   │
│  │ <div id="nav">           │ <nav>                                │   │
│  │ <div id="main">          │ <main>                               │   │
│  │ <div class="article">    │ <article>                            │   │
│  │ <div class="sidebar">    │ <aside>                              │   │
│  │ <div id="footer">        │ <footer>                             │   │
│  └──────────────────────────┴──────────────────────────────────────┘   │
│                                                                         │
│  TAG SEMANTIC HTML5:                                                   │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │     Tag       │  Fungsi                                         │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ <header>      │  Header halaman atau section                   │   │
│  │ <nav>         │  Navigasi (menu)                               │   │
│  │ <main>        │  Konten utama (hanya 1 per halaman)            │   │
│  │ <article>     │  Konten mandiri (blog post, berita)            │   │
│  │ <section>     │  Bagian tematik dari konten                    │   │
│  │ <aside>       │  Konten sampingan (sidebar)                    │   │
│  │ <footer>      │  Footer halaman atau section                   │   │
│  │ <figure>      │  Gambar dengan caption                         │   │
│  │ <figcaption>  │  Caption untuk figure                          │   │
│  │ <details>     │  Konten yang bisa di-expand                    │   │
│  │ <summary>     │  Judul untuk details                           │   │
│  │ <time>        │  Tanggal/waktu                                 │   │
│  │ <mark>        │  Teks yang di-highlight                        │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR HALAMAN SEMANTIC:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <body>                                                         │   │
│  │    <header>                                                     │   │
│  │      <nav>Menu navigasi</nav>                                   │   │
│  │    </header>                                                    │   │
│  │                                                                  │   │
│  │    <main>                                                       │   │
│  │      <article>                                                  │   │
│  │        <header><h1>Judul Artikel</h1></header>                  │   │
│  │        <section>Konten section 1</section>                      │   │
│  │        <section>Konten section 2</section>                      │   │
│  │        <footer>Penulis, tanggal</footer>                        │   │
│  │      </article>                                                 │   │
│  │                                                                  │   │
│  │      <aside>Sidebar / Widget</aside>                            │   │
│  │    </main>                                                      │   │
│  │                                                                  │   │
│  │    <footer>Copyright info</footer>                              │   │
│  │  </body>                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MANFAAT SEMANTIC HTML:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ SEO: Mesin pencari lebih memahami konten                   │   │
│  │  ✅ Accessibility: Screen reader lebih baik membaca            │   │
│  │  ✅ Maintainability: Kode lebih mudah dipahami                 │   │
│  │  ✅ Consistency: Standar yang sama di semua browser            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Contoh Halaman HTML Lengkap

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Website sederhana untuk belajar HTML">
    <title>Belajar HTML - Website Pertama Saya</title>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>Website Pertama Saya</h1>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <!-- Main Content -->
    <main>
        <section id="home">
            <h2>Selamat Datang!</h2>
            <p>Ini adalah website pertama saya menggunakan <strong>HTML</strong>.</p>
            <img src="welcome.jpg" alt="Gambar selamat datang" width="400">
        </section>

        <article id="about">
            <h2>Tentang Saya</h2>
            <p>Saya adalah mahasiswa yang sedang belajar <em>Pemrograman Web</em>.</p>
            
            <h3>Skill yang sedang dipelajari:</h3>
            <ul>
                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
            </ul>

            <h3>Langkah belajar:</h3>
            <ol>
                <li>Pelajari struktur HTML</li>
                <li>Pelajari styling dengan CSS</li>
                <li>Tambahkan interaktivitas dengan JavaScript</li>
            </ol>
        </article>

        <aside>
            <h3>Quote Inspirasi</h3>
            <blockquote>
                "The best way to learn is by doing."
            </blockquote>
        </aside>
    </main>

    <!-- Footer -->
    <footer id="contact">
        <h2>Kontak</h2>
        <p>Email: <a href="mailto:saya@email.com">saya@email.com</a></p>
        <p>&copy; 2025 Website Saya. All rights reserved.</p>
    </footer>

</body>
</html>
```

---

## 11. Rangkuman

```
RINGKASAN CHAPTER 2

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HTML adalah bahasa markup untuk membuat struktur halaman web.        │
│                                                                         │
│  STRUKTUR DASAR:                                                       │
│  • <!DOCTYPE html>, <html>, <head>, <body>                            │
│  • <head>: metadata, title, links                                     │
│  • <body>: konten yang terlihat                                       │
│                                                                         │
│  KONSEP DASAR:                                                         │
│  • Tag: penanda konten (<tag>...</tag>)                               │
│  • Atribut: informasi tambahan (id, class, src, href)                 │
│                                                                         │
│  TAG PENTING:                                                          │
│  • Heading: <h1> - <h6>                                               │
│  • Paragraf: <p>, <br>, <hr>                                          │
│  • List: <ul>, <ol>, <li>, <dl>                                       │
│  • Link: <a href="">                                                  │
│  • Gambar: <img src="" alt="">                                        │
│                                                                         │
│  SEMANTIC HTML5:                                                       │
│  <header>, <nav>, <main>, <article>, <section>, <aside>, <footer>     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

### Latihan 1: Struktur Dasar
1. Buat file `index.html` dengan struktur dasar HTML5
2. Tambahkan judul halaman "Portfolio Saya"

### Latihan 2: Konten
1. Buat halaman dengan heading h1 (nama) dan h2 (biodata, skill, hobi)
2. Tambahkan paragraf, list ordered dan unordered
3. Sisipkan minimal 1 gambar

### Latihan 3: Link dan Navigasi
1. Buat 3 file HTML (index.html, about.html, contact.html)
2. Buat navigasi yang menghubungkan ketiga halaman
3. Tambahkan link ke section dengan anchor (#)

---

## 13. Referensi

1. MDN Web Docs. "HTML Reference." Mozilla.
2. W3Schools. "HTML Tutorial."
3. W3C. "HTML5 Specification."

---

## 14. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**HTML Form dan Table**
- Membuat form input
- Elemen form (input, select, textarea)
- Validasi form HTML5
- Membuat tabel data
