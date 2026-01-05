# JavaScript Introduction
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** JavaScript, variabel, tipe data, operator, kondisi, perulangan, fungsi

---

## 1. Pendahuluan

```
JAVASCRIPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JavaScript adalah bahasa pemrograman untuk membuat halaman web        │
│  menjadi INTERAKTIF dan DINAMIS.                                       │
│                                                                         │
│  TANPA JS:                          DENGAN JS:                         │
│  ┌─────────────────────┐            ┌─────────────────────┐            │
│  │ Halaman statis     │            │ Halaman interaktif  │            │
│  │ Tidak ada animasi  │    →      │ Animasi, validasi   │            │
│  │ Reload untuk update│            │ Update tanpa reload │            │
│  └─────────────────────┘            └─────────────────────┘            │
│                                                                         │
│  HUBUNGAN HTML, CSS, JavaScript:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  HTML  = Struktur / Konten (tulang)                            │   │
│  │  CSS   = Tampilan / Style (kulit, pakaian)                     │   │
│  │  JS    = Perilaku / Interaksi (otak, saraf)                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami peran JavaScript di web                             │   │
│  │ • Menambahkan JavaScript ke HTML                               │   │
│  │ • Menggunakan variabel dan tipe data                           │   │
│  │ • Menguasai operator dan expressions                           │   │
│  │ • Menggunakan kondisi dan perulangan                           │   │
│  │ • Membuat dan memanggil fungsi                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Menambahkan JavaScript ke HTML

```
CARA MENAMBAHKAN JAVASCRIPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. INLINE (di atribut):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <button onclick="alert('Hello!')">Klik</button>                │   │
│  │                                                                  │   │
│  │  ❌ Tidak direkomendasikan                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INTERNAL (di dalam <script>):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <body>                                                         │   │
│  │    <h1>Hello</h1>                                               │   │
│  │                                                                  │   │
│  │    <script>                                                     │   │
│  │      console.log('Hello World!');                               │   │
│  │      alert('Selamat datang!');                                  │   │
│  │    </script>                                                    │   │
│  │  </body>                                                        │   │
│  │                                                                  │   │
│  │  ⚠️ Letakkan sebelum </body> agar HTML load dulu               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. EXTERNAL (file terpisah) - DIREKOMENDASIKAN:                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Di HTML -->                                               │   │
│  │  <body>                                                         │   │
│  │    <h1>Hello</h1>                                               │   │
│  │    <script src="script.js"></script>                            │   │
│  │  </body>                                                        │   │
│  │                                                                  │   │
│  │  // Di script.js                                                │   │
│  │  console.log('Hello from external file!');                      │   │
│  │                                                                  │   │
│  │  ✅ Best practice - reusable, cacheable                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEFER vs ASYNC:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Di head dengan defer -->                                  │   │
│  │  <head>                                                         │   │
│  │    <script src="script.js" defer></script>                      │   │
│  │  </head>                                                        │   │
│  │                                                                  │   │
│  │  defer: Load parallel, execute setelah HTML parsed             │   │
│  │  async: Load parallel, execute segera setelah load             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Variabel

```
VARIABEL JAVASCRIPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  3 CARA MENDEKLARASIKAN VARIABEL:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  var nama = "Andi";     // Old way, function-scoped             │   │
│  │  let umur = 20;         // Block-scoped, bisa re-assign ⭐     │   │
│  │  const PI = 3.14;       // Block-scoped, tidak bisa re-assign ⭐│  │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                         │
│  ┌───────────────┬───────────┬───────────┬─────────────────────────┐   │
│  │   Keyword     │  Scope    │ Re-assign │ Re-declare              │   │
│  ├───────────────┼───────────┼───────────┼─────────────────────────┤   │
│  │ var           │ function  │ ✅        │ ✅                      │   │
│  │ let           │ block     │ ✅        │ ❌                      │   │
│  │ const         │ block     │ ❌        │ ❌                      │   │
│  └───────────────┴───────────┴───────────┴─────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // let - bisa di-reassign                                      │   │
│  │  let score = 100;                                               │   │
│  │  score = 150;        // OK                                      │   │
│  │                                                                  │   │
│  │  // const - tidak bisa di-reassign                              │   │
│  │  const MAX = 999;                                               │   │
│  │  MAX = 1000;         // ERROR!                                  │   │
│  │                                                                  │   │
│  │  // const dengan object/array - isinya bisa diubah              │   │
│  │  const user = { name: "Andi" };                                 │   │
│  │  user.name = "Budi";  // OK (mengubah property)                 │   │
│  │  user = {};           // ERROR! (mengubah reference)            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATURAN PENAMAAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✅ Boleh: huruf, angka, underscore, $                         │   │
│  │  ✅ Harus diawali: huruf, underscore, atau $                   │   │
│  │  ❌ Tidak boleh diawali angka                                  │   │
│  │  ❌ Tidak boleh menggunakan reserved words                     │   │
│  │                                                                  │   │
│  │  // Konvensi: camelCase                                         │   │
│  │  let firstName = "Andi";                                        │   │
│  │  let totalScore = 0;                                            │   │
│  │  const MAX_SIZE = 100;  // uppercase untuk konstanta           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Tipe Data

```
TIPE DATA JAVASCRIPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRIMITIVE TYPES:                                                      │
│  ┌─────────────┬──────────────────────────────────────────────────┐    │
│  │   Type      │  Contoh                                          │    │
│  ├─────────────┼──────────────────────────────────────────────────┤    │
│  │ String      │  "Hello", 'World', `Template`                   │    │
│  │ Number      │  42, 3.14, -10, Infinity, NaN                   │    │
│  │ Boolean     │  true, false                                    │    │
│  │ Undefined   │  undefined (variabel belum diisi)               │    │
│  │ Null        │  null (sengaja kosong)                          │    │
│  │ Symbol      │  Symbol('id') (ES6)                             │    │
│  │ BigInt      │  123n (untuk angka sangat besar)                │    │
│  └─────────────┴──────────────────────────────────────────────────┘    │
│                                                                         │
│  REFERENCE TYPES:                                                      │
│  ┌─────────────┬──────────────────────────────────────────────────┐    │
│  │   Type      │  Contoh                                          │    │
│  ├─────────────┼──────────────────────────────────────────────────┤    │
│  │ Object      │  { name: "Andi", age: 20 }                       │    │
│  │ Array       │  [1, 2, 3, 4, 5]                                 │    │
│  │ Function    │  function() {}                                   │    │
│  └─────────────┴──────────────────────────────────────────────────┘    │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // String                                                      │   │
│  │  let nama = "Andi";                                             │   │
│  │  let pesan = 'Hello';                                           │   │
│  │  let template = `Halo, ${nama}!`;  // Template literal         │   │
│  │                                                                  │   │
│  │  // Number                                                      │   │
│  │  let umur = 20;                                                 │   │
│  │  let nilai = 85.5;                                              │   │
│  │                                                                  │   │
│  │  // Boolean                                                     │   │
│  │  let aktif = true;                                              │   │
│  │  let lulus = false;                                             │   │
│  │                                                                  │   │
│  │  // Undefined & Null                                            │   │
│  │  let x;                // undefined                             │   │
│  │  let y = null;         // null (intentionally empty)           │   │
│  │                                                                  │   │
│  │  // Object                                                      │   │
│  │  let mahasiswa = {                                              │   │
│  │    nama: "Andi",                                                │   │
│  │    umur: 20,                                                    │   │
│  │    jurusan: "Informatika"                                       │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  │  // Array                                                       │   │
│  │  let nilai = [85, 90, 78, 92];                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGECEK TIPE DATA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  typeof "Hello"    // "string"                                  │   │
│  │  typeof 42         // "number"                                  │   │
│  │  typeof true       // "boolean"                                 │   │
│  │  typeof undefined  // "undefined"                               │   │
│  │  typeof null       // "object" (bug JavaScript!)               │   │
│  │  typeof {}         // "object"                                  │   │
│  │  typeof []         // "object" (array adalah object)           │   │
│  │  Array.isArray([]) // true (cara cek array)                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Operator

```
OPERATOR JAVASCRIPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARITHMETIC OPERATORS:                                                 │
│  ┌───────────┬───────────────────────────────────────────────────┐     │
│  │ Operator  │  Contoh                                           │     │
│  ├───────────┼───────────────────────────────────────────────────┤     │
│  │    +      │  5 + 3 = 8, "Hello" + " World"                   │     │
│  │    -      │  5 - 3 = 2                                        │     │
│  │    *      │  5 * 3 = 15                                       │     │
│  │    /      │  6 / 3 = 2                                        │     │
│  │    %      │  7 % 3 = 1 (modulus/sisa bagi)                   │     │
│  │    **     │  2 ** 3 = 8 (pangkat)                            │     │
│  │    ++     │  x++ atau ++x (increment)                        │     │
│  │    --     │  x-- atau --x (decrement)                        │     │
│  └───────────┴───────────────────────────────────────────────────┘     │
│                                                                         │
│  COMPARISON OPERATORS:                                                 │
│  ┌───────────┬───────────────────────────────────────────────────┐     │
│  │ Operator  │  Contoh                                           │     │
│  ├───────────┼───────────────────────────────────────────────────┤     │
│  │    ==     │  5 == "5"  → true (nilai sama)                   │     │
│  │    ===    │  5 === "5" → false (nilai & tipe sama) ⭐        │     │
│  │    !=     │  5 != "6"  → true                                │     │
│  │    !==    │  5 !== "5" → true                                │     │
│  │    >      │  5 > 3     → true                                │     │
│  │    <      │  5 < 3     → false                               │     │
│  │    >=     │  5 >= 5    → true                                │     │
│  │    <=     │  5 <= 3    → false                               │     │
│  └───────────┴───────────────────────────────────────────────────┘     │
│  ⭐ Gunakan === (strict equality) untuk menghindari bug!              │
│                                                                         │
│  LOGICAL OPERATORS:                                                    │
│  ┌───────────┬───────────────────────────────────────────────────┐     │
│  │ Operator  │  Penjelasan                                       │     │
│  ├───────────┼───────────────────────────────────────────────────┤     │
│  │    &&     │  AND - keduanya true                             │     │
│  │    ||     │  OR - salah satu true                            │     │
│  │    !      │  NOT - kebalikan                                 │     │
│  └───────────┴───────────────────────────────────────────────────┘     │
│                                                                         │
│  ASSIGNMENT OPERATORS:                                                 │
│  ┌───────────┬───────────────────────────────────────────────────┐     │
│  │ Operator  │  Sama dengan                                      │     │
│  ├───────────┼───────────────────────────────────────────────────┤     │
│  │  x = 5    │  x = 5                                            │     │
│  │  x += 3   │  x = x + 3                                        │     │
│  │  x -= 3   │  x = x - 3                                        │     │
│  │  x *= 3   │  x = x * 3                                        │     │
│  │  x /= 3   │  x = x / 3                                        │     │
│  └───────────┴───────────────────────────────────────────────────┘     │
│                                                                         │
│  TERNARY OPERATOR:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  let hasil = (nilai >= 70) ? "Lulus" : "Tidak Lulus";           │   │
│  │  //          kondisi     ?  jika true : jika false              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Kondisi (if, switch)

```
CONDITIONAL STATEMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IF STATEMENT:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  let nilai = 85;                                                │   │
│  │                                                                  │   │
│  │  if (nilai >= 90) {                                             │   │
│  │    console.log("A");                                            │   │
│  │  } else if (nilai >= 80) {                                      │   │
│  │    console.log("B");                                            │   │
│  │  } else if (nilai >= 70) {                                      │   │
│  │    console.log("C");                                            │   │
│  │  } else {                                                       │   │
│  │    console.log("D");                                            │   │
│  │  }                                                              │   │
│  │  // Output: B                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SWITCH STATEMENT:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  let hari = "Senin";                                            │   │
│  │                                                                  │   │
│  │  switch (hari) {                                                │   │
│  │    case "Senin":                                                │   │
│  │      console.log("Hari kerja");                                 │   │
│  │      break;                                                     │   │
│  │    case "Sabtu":                                                │   │
│  │    case "Minggu":                                               │   │
│  │      console.log("Hari libur");                                 │   │
│  │      break;                                                     │   │
│  │    default:                                                     │   │
│  │      console.log("Hari biasa");                                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  ⚠️ Jangan lupa break! Tanpa break, eksekusi lanjut ke case    │   │
│  │     berikutnya (fall-through)                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRUTHY vs FALSY:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // FALSY values (dianggap false):                              │   │
│  │  false, 0, "", null, undefined, NaN                             │   │
│  │                                                                  │   │
│  │  // TRUTHY values (dianggap true):                              │   │
│  │  Semua nilai lainnya, termasuk "0", [], {}                     │   │
│  │                                                                  │   │
│  │  if (nama) {  // truthy check                                   │   │
│  │    console.log("Nama ada");                                     │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Perulangan (Loops)

```
LOOPS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FOR LOOP:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  for (let i = 0; i < 5; i++) {                                  │   │
│  │    console.log(i);  // 0, 1, 2, 3, 4                            │   │
│  │  }                                                              │   │
│  │       └──────┘└────┘└──┘                                        │   │
│  │         init  cond  update                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHILE LOOP:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  let i = 0;                                                     │   │
│  │  while (i < 5) {                                                │   │
│  │    console.log(i);                                              │   │
│  │    i++;                                                         │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DO-WHILE LOOP:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  let i = 0;                                                     │   │
│  │  do {                                                           │   │
│  │    console.log(i);                                              │   │
│  │    i++;                                                         │   │
│  │  } while (i < 5);                                               │   │
│  │  // Minimal satu kali eksekusi                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FOR...OF (iterasi nilai):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const fruits = ["apel", "jeruk", "mangga"];                    │   │
│  │  for (const fruit of fruits) {                                  │   │
│  │    console.log(fruit);  // apel, jeruk, mangga                  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FOR...IN (iterasi key/index):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const user = { nama: "Andi", umur: 20 };                       │   │
│  │  for (const key in user) {                                      │   │
│  │    console.log(key, user[key]);  // nama Andi, umur 20          │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BREAK & CONTINUE:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  for (let i = 0; i < 10; i++) {                                 │   │
│  │    if (i === 5) break;     // keluar loop                       │   │
│  │    if (i % 2 === 0) continue;  // skip iterasi ini              │   │
│  │    console.log(i);         // 1, 3                              │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Fungsi

```
FUNCTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNCTION DECLARATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  function greet(name) {                                         │   │
│  │    return "Hello, " + name + "!";                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  console.log(greet("Andi"));  // Hello, Andi!                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNCTION EXPRESSION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const greet = function(name) {                                 │   │
│  │    return "Hello, " + name + "!";                               │   │
│  │  };                                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ARROW FUNCTION (ES6):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Sintaks lengkap                                             │   │
│  │  const greet = (name) => {                                      │   │
│  │    return "Hello, " + name + "!";                               │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  │  // Shorthand (1 statement)                                     │   │
│  │  const greet = (name) => "Hello, " + name + "!";                │   │
│  │                                                                  │   │
│  │  // Shorthand (1 parameter)                                     │   │
│  │  const double = x => x * 2;                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARAMETERS:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Default parameter                                           │   │
│  │  function greet(name = "Guest") {                               │   │
│  │    return "Hello, " + name;                                     │   │
│  │  }                                                              │   │
│  │  greet();        // Hello, Guest                                │   │
│  │  greet("Andi");  // Hello, Andi                                 │   │
│  │                                                                  │   │
│  │  // Rest parameter (...)                                        │   │
│  │  function sum(...numbers) {                                     │   │
│  │    return numbers.reduce((a, b) => a + b, 0);                   │   │
│  │  }                                                              │   │
│  │  sum(1, 2, 3, 4);  // 10                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SCOPE:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  let globalVar = "global";                                      │   │
│  │                                                                  │   │
│  │  function myFunction() {                                        │   │
│  │    let localVar = "local";                                      │   │
│  │    console.log(globalVar);  // OK                               │   │
│  │    console.log(localVar);   // OK                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  console.log(globalVar);    // OK                               │   │
│  │  console.log(localVar);     // ERROR! Not defined               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Array Methods

```
ARRAY METHODS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BASIC METHODS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  let arr = [1, 2, 3];                                           │   │
│  │                                                                  │   │
│  │  arr.push(4);        // [1, 2, 3, 4] - tambah di akhir         │   │
│  │  arr.pop();          // [1, 2, 3] - hapus dari akhir           │   │
│  │  arr.unshift(0);     // [0, 1, 2, 3] - tambah di awal          │   │
│  │  arr.shift();        // [1, 2, 3] - hapus dari awal            │   │
│  │                                                                  │   │
│  │  arr.length;         // 3                                       │   │
│  │  arr.indexOf(2);     // 1                                       │   │
│  │  arr.includes(2);    // true                                    │   │
│  │  arr.join(", ");     // "1, 2, 3"                               │   │
│  │  arr.reverse();      // [3, 2, 1]                               │   │
│  │  arr.slice(1, 3);    // [2, 3] (tidak mengubah asli)           │   │
│  │  arr.splice(1, 1);   // hapus 1 elemen dari index 1            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HIGHER-ORDER METHODS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const numbers = [1, 2, 3, 4, 5];                               │   │
│  │                                                                  │   │
│  │  // forEach - loop                                              │   │
│  │  numbers.forEach(n => console.log(n));                          │   │
│  │                                                                  │   │
│  │  // map - transform setiap elemen                               │   │
│  │  const doubled = numbers.map(n => n * 2);                       │   │
│  │  // [2, 4, 6, 8, 10]                                            │   │
│  │                                                                  │   │
│  │  // filter - pilih elemen yang sesuai                           │   │
│  │  const evens = numbers.filter(n => n % 2 === 0);                │   │
│  │  // [2, 4]                                                      │   │
│  │                                                                  │   │
│  │  // find - cari 1 elemen                                        │   │
│  │  const found = numbers.find(n => n > 3);                        │   │
│  │  // 4                                                           │   │
│  │                                                                  │   │
│  │  // reduce - akumulasi nilai                                    │   │
│  │  const sum = numbers.reduce((acc, n) => acc + n, 0);            │   │
│  │  // 15                                                          │   │
│  │                                                                  │   │
│  │  // some - apakah ada yang sesuai?                              │   │
│  │  numbers.some(n => n > 3);    // true                           │   │
│  │                                                                  │   │
│  │  // every - apakah semua sesuai?                                │   │
│  │  numbers.every(n => n > 0);   // true                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 7

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JAVASCRIPT:                                                           │
│  • Bahasa pemrograman untuk web interaktif                            │
│  • Tambahkan dengan <script> tag atau file eksternal                  │
│                                                                         │
│  VARIABEL:                                                             │
│  • let: block-scoped, bisa re-assign                                  │
│  • const: block-scoped, tidak bisa re-assign                          │
│  • var: function-scoped (hindari)                                     │
│                                                                         │
│  TIPE DATA:                                                            │
│  • Primitive: String, Number, Boolean, Null, Undefined                │
│  • Reference: Object, Array, Function                                 │
│                                                                         │
│  OPERATORS:                                                            │
│  • Arithmetic: +, -, *, /, %, **                                      │
│  • Comparison: ===, !==, <, >, <=, >=                                 │
│  • Logical: &&, ||, !                                                 │
│                                                                         │
│  CONTROL FLOW:                                                         │
│  • Kondisi: if/else, switch                                           │
│  • Loop: for, while, for...of, for...in                              │
│                                                                         │
│  FUNCTIONS:                                                            │
│  • Declaration, Expression, Arrow function                            │
│  • Default & rest parameters                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Kalkulator Sederhana
Buat fungsi untuk operasi add, subtract, multiply, divide.

### Latihan 2: FizzBuzz
Cetak 1-100: "Fizz" jika habis dibagi 3, "Buzz" jika 5, "FizzBuzz" jika keduanya.

### Latihan 3: Array Manipulation
Buat fungsi untuk mencari nilai max, min, dan rata-rata dari array.

---

## 12. Referensi

1. MDN Web Docs. "JavaScript Guide."
2. JavaScript.info. "The Modern JavaScript Tutorial."
3. Eloquent JavaScript by Marijn Haverbeke.

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**DOM Manipulation**
- Apa itu DOM
- Selecting elements
- Modifying elements
- Creating & removing elements
