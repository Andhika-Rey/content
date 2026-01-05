# HTML Form dan Table
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** form, input, select, textarea, checkbox, radio, table, tr, td, th, validasi

---

## 1. Pendahuluan

```
HTML FORM DAN TABLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Form dan Table adalah dua elemen penting dalam HTML:                  │
│                                                                         │
│  FORM: Mengumpulkan input dari pengguna                                │
│  TABLE: Menampilkan data dalam format tabular                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PENGGUNAAN:                                                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FORM:                                                          │   │
│  │  • Login/Register                                               │   │
│  │  • Search box                                                   │   │
│  │  • Contact form                                                 │   │
│  │  • Checkout/pembayaran                                          │   │
│  │  • Survey/kuesioner                                             │   │
│  │                                                                  │   │
│  │  TABLE:                                                         │   │
│  │  • Data produk                                                  │   │
│  │  • Jadwal/schedule                                              │   │
│  │  • Laporan keuangan                                             │   │
│  │  • Leaderboard/ranking                                          │   │
│  │  • Perbandingan fitur                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Membuat form dengan berbagai jenis input                     │   │
│  │ • Memahami atribut form dan input                              │   │
│  │ • Menggunakan validasi HTML5                                   │   │
│  │ • Membuat tabel dengan struktur yang benar                     │   │
│  │ • Menggabungkan sel dengan colspan/rowspan                     │   │
│  │ • Membuat tabel yang accessible                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Struktur Form Dasar

```
STRUKTUR FORM HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SINTAKS DASAR:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <form action="/submit" method="POST">                          │   │
│  │    <label for="nama">Nama:</label>                              │   │
│  │    <input type="text" id="nama" name="nama">                    │   │
│  │                                                                  │   │
│  │    <button type="submit">Kirim</button>                         │   │
│  │  </form>                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATRIBUT FORM:                                                         │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │   Atribut     │  Fungsi                                         │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ action        │  URL tujuan pengiriman data                    │   │
│  │ method        │  GET atau POST                                 │   │
│  │ enctype       │  Encoding type (untuk file upload)             │   │
│  │ autocomplete  │  on/off autofill browser                       │   │
│  │ novalidate    │  Menonaktifkan validasi HTML5                  │   │
│  │ target        │  _self, _blank (seperti link)                  │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  GET vs POST:                                                          │
│  ┌──────────────────────────┬──────────────────────────────────────┐   │
│  │          GET             │            POST                      │   │
│  ├──────────────────────────┼──────────────────────────────────────┤   │
│  │ Data di URL (visible)   │ Data di body (hidden)               │   │
│  │ Limit ~2000 karakter    │ Tidak ada limit                     │   │
│  │ Bisa di-bookmark        │ Tidak bisa di-bookmark              │   │
│  │ Untuk search, filter    │ Untuk login, register, upload       │   │
│  │ Idempotent              │ Non-idempotent                      │   │
│  └──────────────────────────┴──────────────────────────────────────┘   │
│                                                                         │
│  ENCTYPE (untuk file upload):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • application/x-www-form-urlencoded (default)                 │   │
│  │  • multipart/form-data (WAJIB untuk file upload)               │   │
│  │  • text/plain (jarang digunakan)                               │   │
│  │                                                                  │   │
│  │  <form enctype="multipart/form-data" method="POST">             │   │
│  │    <input type="file" name="dokumen">                           │   │
│  │  </form>                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Elemen Input

### 3.1 Input Text

```
INPUT TEXT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS INPUT TEXT:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Text biasa -->                                            │   │
│  │  <input type="text" name="nama" placeholder="Nama lengkap">     │   │
│  │                                                                  │   │
│  │  <!-- Password (tersembunyi) -->                                │   │
│  │  <input type="password" name="password">                        │   │
│  │                                                                  │   │
│  │  <!-- Email (validasi otomatis) -->                             │   │
│  │  <input type="email" name="email">                              │   │
│  │                                                                  │   │
│  │  <!-- Number -->                                                │   │
│  │  <input type="number" name="umur" min="1" max="120">            │   │
│  │                                                                  │   │
│  │  <!-- Tel (nomor telepon) -->                                   │   │
│  │  <input type="tel" name="telepon">                              │   │
│  │                                                                  │   │
│  │  <!-- URL -->                                                   │   │
│  │  <input type="url" name="website">                              │   │
│  │                                                                  │   │
│  │  <!-- Search -->                                                │   │
│  │  <input type="search" name="query">                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATRIBUT INPUT:                                                        │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │   Atribut     │  Fungsi                                         │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ type          │  Jenis input                                   │   │
│  │ name          │  Nama field (untuk submit)                     │   │
│  │ id            │  ID untuk label                                │   │
│  │ value         │  Nilai default                                 │   │
│  │ placeholder   │  Hint text                                     │   │
│  │ required      │  Wajib diisi                                   │   │
│  │ disabled      │  Tidak bisa diisi                              │   │
│  │ readonly      │  Hanya baca                                    │   │
│  │ maxlength     │  Maksimal karakter                             │   │
│  │ minlength     │  Minimal karakter                              │   │
│  │ pattern       │  Regex validasi                                │   │
│  │ autofocus     │  Fokus otomatis saat load                      │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Input Lainnya

```
JENIS INPUT LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATE & TIME INPUTS (HTML5):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <input type="date" name="tanggal">                             │   │
│  │  <input type="time" name="waktu">                               │   │
│  │  <input type="datetime-local" name="jadwal">                    │   │
│  │  <input type="month" name="bulan">                              │   │
│  │  <input type="week" name="minggu">                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANGE & COLOR:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Slider -->                                                │   │
│  │  <input type="range" name="volume" min="0" max="100" step="5">  │   │
│  │                                                                  │   │
│  │  <!-- Color picker -->                                          │   │
│  │  <input type="color" name="warna" value="#ff0000">              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILE UPLOAD:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Single file -->                                           │   │
│  │  <input type="file" name="foto">                                │   │
│  │                                                                  │   │
│  │  <!-- Multiple files -->                                        │   │
│  │  <input type="file" name="dokumen" multiple>                    │   │
│  │                                                                  │   │
│  │  <!-- Filter tipe file -->                                      │   │
│  │  <input type="file" name="gambar" accept="image/*">             │   │
│  │  <input type="file" name="pdf" accept=".pdf,.doc,.docx">        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HIDDEN INPUT:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Menyimpan data yang tidak terlihat user -->               │   │
│  │  <input type="hidden" name="user_id" value="12345">             │   │
│  │  <input type="hidden" name="csrf_token" value="abc123">         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Checkbox dan Radio

```
CHECKBOX DAN RADIO BUTTON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHECKBOX (Pilihan Ganda):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <fieldset>                                                     │   │
│  │    <legend>Pilih hobi:</legend>                                 │   │
│  │                                                                  │   │
│  │    <input type="checkbox" id="musik" name="hobi" value="musik"> │   │
│  │    <label for="musik">Musik</label>                             │   │
│  │                                                                  │   │
│  │    <input type="checkbox" id="olahraga" name="hobi"             │   │
│  │           value="olahraga" checked>                             │   │
│  │    <label for="olahraga">Olahraga</label>                       │   │
│  │                                                                  │   │
│  │    <input type="checkbox" id="gaming" name="hobi" value="gaming">│  │
│  │    <label for="gaming">Gaming</label>                           │   │
│  │  </fieldset>                                                    │   │
│  │                                                                  │   │
│  │  ⚡ Checkbox: User bisa pilih LEBIH DARI SATU                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RADIO BUTTON (Pilihan Tunggal):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <fieldset>                                                     │   │
│  │    <legend>Jenis Kelamin:</legend>                              │   │
│  │                                                                  │   │
│  │    <input type="radio" id="pria" name="gender" value="pria">    │   │
│  │    <label for="pria">Pria</label>                               │   │
│  │                                                                  │   │
│  │    <input type="radio" id="wanita" name="gender" value="wanita">│   │
│  │    <label for="wanita">Wanita</label>                           │   │
│  │  </fieldset>                                                    │   │
│  │                                                                  │   │
│  │  ⚡ Radio: User hanya bisa pilih SATU                          │   │
│  │  ⚠️ Semua radio dalam grup harus punya NAME yang SAMA         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATRIBUT:                                                              │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │   Atribut     │  Fungsi                                         │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ checked       │  Terpilih secara default                       │   │
│  │ value         │  Nilai yang dikirim saat submit                │   │
│  │ name          │  Nama grup (WAJIB sama untuk radio)            │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Select, Textarea, dan Elemen Lainnya

```
SELECT, TEXTAREA, DAN LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SELECT (Dropdown):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <label for="kota">Pilih Kota:</label>                          │   │
│  │  <select id="kota" name="kota">                                 │   │
│  │    <option value="">-- Pilih Kota --</option>                   │   │
│  │    <option value="jakarta">Jakarta</option>                     │   │
│  │    <option value="bandung" selected>Bandung</option>            │   │
│  │    <option value="surabaya">Surabaya</option>                   │   │
│  │  </select>                                                      │   │
│  │                                                                  │   │
│  │  <!-- Dengan grup -->                                           │   │
│  │  <select name="mobil">                                          │   │
│  │    <optgroup label="Jepang">                                    │   │
│  │      <option value="toyota">Toyota</option>                     │   │
│  │      <option value="honda">Honda</option>                       │   │
│  │    </optgroup>                                                  │   │
│  │    <optgroup label="Eropa">                                     │   │
│  │      <option value="bmw">BMW</option>                           │   │
│  │      <option value="mercedes">Mercedes</option>                 │   │
│  │    </optgroup>                                                  │   │
│  │  </select>                                                      │   │
│  │                                                                  │   │
│  │  <!-- Multiple select -->                                       │   │
│  │  <select name="bahasa" multiple size="4">                       │   │
│  │    <option value="id">Indonesia</option>                        │   │
│  │    <option value="en">English</option>                          │   │
│  │    <option value="jp">Japanese</option>                         │   │
│  │  </select>                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEXTAREA (Multi-line text):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <label for="pesan">Pesan:</label>                              │   │
│  │  <textarea id="pesan" name="pesan"                              │   │
│  │            rows="5" cols="40"                                   │   │
│  │            placeholder="Tulis pesan di sini..."                 │   │
│  │            maxlength="500">                                     │   │
│  │  </textarea>                                                    │   │
│  │                                                                  │   │
│  │  Atribut:                                                       │   │
│  │  • rows: jumlah baris terlihat                                 │   │
│  │  • cols: jumlah kolom/karakter                                 │   │
│  │  • maxlength: maksimal karakter                                │   │
│  │  • resize: CSS property (none, both, vertical, horizontal)     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATALIST (Autocomplete):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <input type="text" name="browser" list="browsers">             │   │
│  │  <datalist id="browsers">                                       │   │
│  │    <option value="Chrome">                                      │   │
│  │    <option value="Firefox">                                     │   │
│  │    <option value="Safari">                                      │   │
│  │    <option value="Edge">                                        │   │
│  │  </datalist>                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BUTTON TYPES:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <button type="submit">Kirim</button>    ← Submit form         │   │
│  │  <button type="reset">Reset</button>     ← Reset form          │   │
│  │  <button type="button">Klik</button>     ← Custom (JS)         │   │
│  │                                                                  │   │
│  │  <!-- Atau menggunakan input -->                                │   │
│  │  <input type="submit" value="Kirim">                            │   │
│  │  <input type="reset" value="Reset">                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Label dan Aksesibilitas

```
LABEL DAN AKSESIBILITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Label menghubungkan teks dengan input - PENTING untuk accessibility!  │
│                                                                         │
│  DUA CARA MENGGUNAKAN LABEL:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Cara 1: Explicit (dengan for/id) - DIREKOMENDASIKAN -->   │   │
│  │  <label for="email">Email:</label>                              │   │
│  │  <input type="email" id="email" name="email">                   │   │
│  │                                                                  │   │
│  │  <!-- Cara 2: Implicit (wrapping) -->                           │   │
│  │  <label>                                                        │   │
│  │    Email:                                                       │   │
│  │    <input type="email" name="email">                            │   │
│  │  </label>                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MANFAAT LABEL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Klik label = fokus ke input                                │   │
│  │  ✅ Screen reader membaca label                                │   │
│  │  ✅ Area klik lebih besar (UX lebih baik)                      │   │
│  │  ✅ Untuk checkbox/radio, klik label = toggle                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FIELDSET DAN LEGEND (Grouping):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <form>                                                         │   │
│  │    <fieldset>                                                   │   │
│  │      <legend>Informasi Pribadi</legend>                         │   │
│  │      <label for="nama">Nama:</label>                            │   │
│  │      <input type="text" id="nama" name="nama">                  │   │
│  │      <label for="email">Email:</label>                          │   │
│  │      <input type="email" id="email" name="email">               │   │
│  │    </fieldset>                                                  │   │
│  │                                                                  │   │
│  │    <fieldset>                                                   │   │
│  │      <legend>Alamat</legend>                                    │   │
│  │      <label for="kota">Kota:</label>                            │   │
│  │      <input type="text" id="kota" name="kota">                  │   │
│  │    </fieldset>                                                  │   │
│  │  </form>                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Validasi Form HTML5

```
VALIDASI FORM HTML5

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HTML5 menyediakan validasi built-in tanpa JavaScript!                │
│                                                                         │
│  ATRIBUT VALIDASI:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Required (wajib diisi) -->                                │   │
│  │  <input type="text" name="nama" required>                       │   │
│  │                                                                  │   │
│  │  <!-- Min/Max length -->                                        │   │
│  │  <input type="text" name="username"                             │   │
│  │         minlength="3" maxlength="20">                           │   │
│  │                                                                  │   │
│  │  <!-- Min/Max value (number) -->                                │   │
│  │  <input type="number" name="umur" min="18" max="65">            │   │
│  │                                                                  │   │
│  │  <!-- Step (increment) -->                                      │   │
│  │  <input type="number" name="harga" step="1000">                 │   │
│  │                                                                  │   │
│  │  <!-- Pattern (regex) -->                                       │   │
│  │  <input type="text" name="kodepos"                              │   │
│  │         pattern="[0-9]{5}"                                      │   │
│  │         title="Masukkan 5 digit angka">                         │   │
│  │                                                                  │   │
│  │  <!-- Type-based validation -->                                 │   │
│  │  <input type="email" name="email">     ← validasi email        │   │
│  │  <input type="url" name="website">     ← validasi URL          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PATTERN REGEX:                                                 │
│  ┌───────────────────────┬─────────────────────────────────────────┐   │
│  │      Pattern          │  Validasi                               │   │
│  ├───────────────────────┼─────────────────────────────────────────┤   │
│  │ [0-9]{5}              │  5 digit angka                         │   │
│  │ [A-Za-z]+             │  Huruf saja                            │   │
│  │ [A-Za-z0-9]+          │  Alphanumeric                          │   │
│  │ \d{2,4}               │  2-4 digit angka                       │   │
│  │ ^08[0-9]{8,11}$       │  No HP Indonesia                       │   │
│  │ (?=.*\d)(?=.*[a-z]).{8,}│ Password (min 8, angka+huruf)        │   │
│  └───────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│  FORM VALIDASI LENGKAP:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <form action="/register" method="POST">                        │   │
│  │    <label for="username">Username (3-20 karakter):</label>      │   │
│  │    <input type="text" id="username" name="username"             │   │
│  │           required minlength="3" maxlength="20"                 │   │
│  │           pattern="[A-Za-z0-9_]+"                               │   │
│  │           title="Huruf, angka, underscore saja">                │   │
│  │                                                                  │   │
│  │    <label for="email">Email:</label>                            │   │
│  │    <input type="email" id="email" name="email" required>        │   │
│  │                                                                  │   │
│  │    <label for="password">Password (min 8 karakter):</label>     │   │
│  │    <input type="password" id="password" name="password"         │   │
│  │           required minlength="8">                               │   │
│  │                                                                  │   │
│  │    <label for="umur">Umur (18-65):</label>                      │   │
│  │    <input type="number" id="umur" name="umur"                   │   │
│  │           min="18" max="65" required>                           │   │
│  │                                                                  │   │
│  │    <button type="submit">Daftar</button>                        │   │
│  │  </form>                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Struktur Table

```
STRUKTUR TABLE HTML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TAG TABLE:                                                            │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │     Tag       │  Fungsi                                         │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ <table>       │  Container tabel                               │   │
│  │ <thead>       │  Header group                                  │   │
│  │ <tbody>       │  Body/konten group                             │   │
│  │ <tfoot>       │  Footer group                                  │   │
│  │ <tr>          │  Table Row (baris)                             │   │
│  │ <th>          │  Table Header (cell header)                    │   │
│  │ <td>          │  Table Data (cell data)                        │   │
│  │ <caption>     │  Judul tabel                                   │   │
│  │ <colgroup>    │  Grup kolom untuk styling                      │   │
│  │ <col>         │  Definisi kolom                                │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR DASAR:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <table>                                                        │   │
│  │    <caption>Daftar Mahasiswa</caption>                          │   │
│  │    <thead>                                                      │   │
│  │      <tr>                                                       │   │
│  │        <th>NIM</th>                                             │   │
│  │        <th>Nama</th>                                            │   │
│  │        <th>Nilai</th>                                           │   │
│  │      </tr>                                                      │   │
│  │    </thead>                                                     │   │
│  │    <tbody>                                                      │   │
│  │      <tr>                                                       │   │
│  │        <td>001</td>                                             │   │
│  │        <td>Andi</td>                                            │   │
│  │        <td>85</td>                                              │   │
│  │      </tr>                                                      │   │
│  │      <tr>                                                       │   │
│  │        <td>002</td>                                             │   │
│  │        <td>Budi</td>                                            │   │
│  │        <td>90</td>                                              │   │
│  │      </tr>                                                      │   │
│  │    </tbody>                                                     │   │
│  │    <tfoot>                                                      │   │
│  │      <tr>                                                       │   │
│  │        <td colspan="2">Rata-rata</td>                           │   │
│  │        <td>87.5</td>                                            │   │
│  │      </tr>                                                      │   │
│  │    </tfoot>                                                     │   │
│  │  </table>                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OUTPUT:                                                               │
│  ┌─────────────────────────────────────────┐                           │
│  │         Daftar Mahasiswa                │                           │
│  ├──────────┬───────────────┬──────────────┤                           │
│  │   NIM    │     Nama      │    Nilai     │ ← <thead>                 │
│  ├──────────┼───────────────┼──────────────┤                           │
│  │   001    │     Andi      │      85      │ ← <tbody>                 │
│  │   002    │     Budi      │      90      │                           │
│  ├──────────┴───────────────┼──────────────┤                           │
│  │       Rata-rata          │     87.5     │ ← <tfoot>                 │
│  └──────────────────────────┴──────────────┘                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Colspan dan Rowspan

```
MENGGABUNGKAN SEL: COLSPAN & ROWSPAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COLSPAN (Gabung Kolom Horizontal):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <tr>                                                           │   │
│  │    <td colspan="3">Judul gabungan 3 kolom</td>                  │   │
│  │  </tr>                                                          │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────┐                           │   │
│  │  │  Judul gabungan 3 kolom          │                           │   │
│  │  ├──────────┬──────────┬────────────┤                           │   │
│  │  │   A      │    B     │     C      │                           │   │
│  │  └──────────┴──────────┴────────────┘                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ROWSPAN (Gabung Baris Vertikal):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <tr>                                                           │   │
│  │    <td rowspan="2">Gabung 2 baris</td>                          │   │
│  │    <td>A</td>                                                   │   │
│  │  </tr>                                                          │   │
│  │  <tr>                                                           │   │
│  │    <td>B</td>                                                   │   │
│  │  </tr>                                                          │   │
│  │                                                                  │   │
│  │  ┌─────────────────┬──────────┐                                 │   │
│  │  │  Gabung         │    A     │                                 │   │
│  │  │  2 baris        ├──────────┤                                 │   │
│  │  │                 │    B     │                                 │   │
│  │  └─────────────────┴──────────┘                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KOMBINASI:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <table border="1">                                             │   │
│  │    <tr>                                                         │   │
│  │      <th rowspan="2">Nama</th>                                  │   │
│  │      <th colspan="3">Nilai</th>                                 │   │
│  │    </tr>                                                        │   │
│  │    <tr>                                                         │   │
│  │      <th>UTS</th>                                               │   │
│  │      <th>UAS</th>                                               │   │
│  │      <th>Tugas</th>                                             │   │
│  │    </tr>                                                        │   │
│  │    <tr>                                                         │   │
│  │      <td>Andi</td>                                              │   │
│  │      <td>80</td>                                                │   │
│  │      <td>85</td>                                                │   │
│  │      <td>90</td>                                                │   │
│  │    </tr>                                                        │   │
│  │  </table>                                                       │   │
│  │                                                                  │   │
│  │  OUTPUT:                                                        │   │
│  │  ┌──────────┬───────────────────────────┐                       │   │
│  │  │          │          Nilai            │                       │   │
│  │  │   Nama   ├─────────┬─────────┬───────┤                       │   │
│  │  │          │   UTS   │   UAS   │ Tugas │                       │   │
│  │  ├──────────┼─────────┼─────────┼───────┤                       │   │
│  │  │   Andi   │   80    │   85    │  90   │                       │   │
│  │  └──────────┴─────────┴─────────┴───────┘                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Table Accessibility

```
TABLE ACCESSIBILITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tabel yang accessible membantu screen reader dan SEO.                │
│                                                                         │
│  BEST PRACTICES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Gunakan <caption> untuk judul tabel                        │   │
│  │  2. Gunakan <th> untuk header                                  │   │
│  │  3. Gunakan scope attribute pada <th>                          │   │
│  │  4. Pisahkan thead, tbody, tfoot                               │   │
│  │  5. Jangan gunakan tabel untuk layout!                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SCOPE ATTRIBUTE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <table>                                                        │   │
│  │    <caption>Jadwal Mata Kuliah</caption>                        │   │
│  │    <thead>                                                      │   │
│  │      <tr>                                                       │   │
│  │        <th scope="col">Hari</th>                                │   │
│  │        <th scope="col">Jam</th>                                 │   │
│  │        <th scope="col">Mata Kuliah</th>                         │   │
│  │      </tr>                                                      │   │
│  │    </thead>                                                     │   │
│  │    <tbody>                                                      │   │
│  │      <tr>                                                       │   │
│  │        <th scope="row">Senin</th>                               │   │
│  │        <td>08:00</td>                                           │   │
│  │        <td>Pemrograman Web</td>                                 │   │
│  │      </tr>                                                      │   │
│  │      <tr>                                                       │   │
│  │        <th scope="row">Selasa</th>                              │   │
│  │        <td>10:00</td>                                           │   │
│  │        <td>Algoritma</td>                                       │   │
│  │      </tr>                                                      │   │
│  │    </tbody>                                                     │   │
│  │  </table>                                                       │   │
│  │                                                                  │   │
│  │  scope="col"  → Header untuk kolom                             │   │
│  │  scope="row"  → Header untuk baris                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COLGROUP (Styling Kolom):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <table>                                                        │   │
│  │    <colgroup>                                                   │   │
│  │      <col style="background-color: #f0f0f0;">                   │   │
│  │      <col span="2">                                             │   │
│  │      <col style="background-color: #ffff00;">                   │   │
│  │    </colgroup>                                                  │   │
│  │    <tr>...</tr>                                                 │   │
│  │  </table>                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Contoh Lengkap Form dan Table

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Registrasi & Daftar Peserta</title>
</head>
<body>

    <h1>Form Registrasi Workshop</h1>
    
    <form action="/register" method="POST">
        <fieldset>
            <legend>Data Pribadi</legend>
            
            <label for="nama">Nama Lengkap:</label><br>
            <input type="text" id="nama" name="nama" 
                   required minlength="3" maxlength="50"><br><br>
            
            <label for="email">Email:</label><br>
            <input type="email" id="email" name="email" required><br><br>
            
            <label for="telepon">No. Telepon:</label><br>
            <input type="tel" id="telepon" name="telepon" 
                   pattern="08[0-9]{8,11}"
                   title="Format: 08xxxxxxxxxx"><br><br>
        </fieldset>
        
        <fieldset>
            <legend>Pilihan Workshop</legend>
            
            <label for="workshop">Pilih Workshop:</label><br>
            <select id="workshop" name="workshop" required>
                <option value="">-- Pilih --</option>
                <option value="html">HTML & CSS</option>
                <option value="js">JavaScript</option>
                <option value="react">React.js</option>
            </select><br><br>
            
            <p>Level:</p>
            <input type="radio" id="pemula" name="level" value="pemula" checked>
            <label for="pemula">Pemula</label>
            
            <input type="radio" id="menengah" name="level" value="menengah">
            <label for="menengah">Menengah</label>
            
            <input type="radio" id="lanjut" name="level" value="lanjut">
            <label for="lanjut">Lanjut</label><br><br>
            
            <input type="checkbox" id="setuju" name="setuju" required>
            <label for="setuju">Saya setuju dengan syarat & ketentuan</label>
        </fieldset>
        
        <br>
        <button type="submit">Daftar</button>
        <button type="reset">Reset</button>
    </form>
    
    <hr>
    
    <h2>Daftar Peserta Terdaftar</h2>
    
    <table border="1">
        <caption>Peserta Workshop Web Development 2025</caption>
        <thead>
            <tr>
                <th scope="col">No</th>
                <th scope="col">Nama</th>
                <th scope="col">Email</th>
                <th scope="col">Workshop</th>
                <th scope="col">Level</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>Andi Wijaya</td>
                <td>andi@email.com</td>
                <td>HTML & CSS</td>
                <td>Pemula</td>
            </tr>
            <tr>
                <td>2</td>
                <td>Budi Santoso</td>
                <td>budi@email.com</td>
                <td>JavaScript</td>
                <td>Menengah</td>
            </tr>
            <tr>
                <td>3</td>
                <td>Citra Dewi</td>
                <td>citra@email.com</td>
                <td>React.js</td>
                <td>Lanjut</td>
            </tr>
        </tbody>
        <tfoot>
            <tr>
                <td colspan="5">Total Peserta: 3 orang</td>
            </tr>
        </tfoot>
    </table>

</body>
</html>
```

---

## 11. Rangkuman

```
RINGKASAN CHAPTER 3

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORM HTML:                                                            │
│  • Container: <form action="" method="">                              │
│  • Input: text, password, email, number, date, file, dll             │
│  • Pilihan: checkbox (multi), radio (single), select (dropdown)      │
│  • Multi-line: <textarea>                                             │
│  • Label: hubungkan dengan for/id untuk accessibility                 │
│  • Fieldset/Legend: grup form elements                                │
│                                                                         │
│  VALIDASI HTML5:                                                       │
│  • required, minlength, maxlength                                     │
│  • min, max, step (untuk number)                                      │
│  • pattern (regex)                                                    │
│  • type="email", type="url" (auto-validate)                          │
│                                                                         │
│  TABLE HTML:                                                           │
│  • Struktur: <table>, <thead>, <tbody>, <tfoot>                      │
│  • Baris: <tr>                                                        │
│  • Sel: <th> (header), <td> (data)                                   │
│  • Merge: colspan (horizontal), rowspan (vertical)                   │
│  • Caption: judul tabel                                               │
│  • Scope: col/row untuk accessibility                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

### Latihan 1: Form Registrasi
Buat form pendaftaran akun dengan:
- Username (3-20 karakter, alphanumeric)
- Email (validasi email)
- Password (min 8 karakter)
- Konfirmasi password
- Tanggal lahir
- Jenis kelamin (radio)
- Hobi (checkbox, min 1)
- Tombol submit dan reset

### Latihan 2: Tabel Kompleks
Buat tabel jadwal pelajaran dengan:
- Header multi-level (colspan)
- Merge jam (rowspan)
- Caption dan thead/tbody/tfoot

### Latihan 3: Form + Table
Buat form input data dan tabel yang menampilkan data tersebut.

---

## 13. Referensi

1. MDN Web Docs. "HTML Forms." Mozilla.
2. MDN Web Docs. "HTML Tables." Mozilla.
3. W3C. "HTML5 Form Validation."

---

## 14. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**CSS Dasar**
- Cara menghubungkan CSS ke HTML
- Selector CSS
- Properties CSS dasar (color, font, background)
- Box model
