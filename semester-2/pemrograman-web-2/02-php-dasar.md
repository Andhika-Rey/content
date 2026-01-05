# PHP Dasar (Syntax, Variabel, Control Flow)
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-18
**Level:** Fundamental
**Keywords:** PHP, syntax, variable, data type, operator, conditional, loop, array

---

## 1. Pendahuluan

```
PHP - HYPERTEXT PREPROCESSOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "PHP is a popular general-purpose scripting language that is          │
│   especially suited to web development."                               │
│                                                                         │
│  KARAKTERISTIK PHP:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Server-side scripting language                               │   │
│  │  • Embedded dalam HTML                                          │   │
│  │  • Interpreted (tidak perlu compile)                            │   │
│  │  • Loosely typed (tipe data fleksibel)                         │   │
│  │  • Case-sensitive untuk variabel                                │   │
│  │  • Case-insensitive untuk function & class                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PHP TAG:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │      // Kode PHP di sini                                        │   │
│  │      echo "Hello World";                                        │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  Shorthand (jika diaktifkan):                                   │   │
│  │  <?= "Hello" ?>   sama dengan   <?php echo "Hello"; ?>         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ATURAN DASAR:                                                          │
│  • Setiap statement diakhiri dengan semicolon (;)                     │
│  • Komentar: // single line atau /* multi line */                     │
│  • File PHP disimpan dengan ekstensi .php                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Output di PHP

```
OUTPUT: echo DAN print

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ECHO:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │      echo "Hello World";                                        │   │
│  │      echo "Hello", " ", "World";   // multiple params          │   │
│  │      echo "<h1>Heading</h1>";      // output HTML              │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRINT:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │      print "Hello World";                                       │   │
│  │      // print hanya bisa 1 parameter                           │   │
│  │      // print return value 1                                    │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBEDAAN echo vs print:                                               │
│  ┌─────────────────────┬─────────────────┬─────────────────────┐       │
│  │      ASPEK          │      echo       │        print        │       │
│  ├─────────────────────┼─────────────────┼─────────────────────┤       │
│  │ Parameter           │ Bisa banyak     │ Hanya satu          │       │
│  │ Return value        │ Tidak ada       │ 1                   │       │
│  │ Kecepatan           │ Sedikit lebih   │ Sedikit lebih       │       │
│  │                     │ cepat           │ lambat              │       │
│  └─────────────────────┴─────────────────┴─────────────────────┘       │
│                                                                         │
│  CONCATENATION (Penggabungan String):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $nama = "Budi";                                                │   │
│  │  echo "Halo " . $nama . "!";     // Menggunakan . (dot)        │   │
│  │  echo "Halo $nama!";              // Double quotes              │   │
│  │  echo 'Halo $nama!';              // Single quotes (literal)    │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  Halo Budi!                                                     │   │
│  │  Halo Budi!                                                     │   │
│  │  Halo $nama!  (variabel tidak diparse)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Variabel

```
VARIABEL DI PHP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN VARIABEL:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Diawali dengan tanda $ (dollar)                              │   │
│  │  • Nama dimulai dengan huruf atau underscore                    │   │
│  │  • Tidak boleh dimulai dengan angka                             │   │
│  │  • Case-sensitive ($nama ≠ $Nama)                               │   │
│  │  • Tidak perlu deklarasi tipe                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │      // Variabel valid                                          │   │
│  │      $nama = "Budi";                                            │   │
│  │      $umur = 20;                                                │   │
│  │      $_nilai = 85.5;                                            │   │
│  │      $nama2 = "Ani";                                            │   │
│  │                                                                  │   │
│  │      // Variabel TIDAK valid                                    │   │
│  │      // $2nama = "salah";     // dimulai angka                 │   │
│  │      // $nama-nilai = 10;     // ada karakter khusus           │   │
│  │                                                                  │   │
│  │      // Case sensitive                                          │   │
│  │      $color = "red";                                            │   │
│  │      $Color = "blue";         // Berbeda dengan $color         │   │
│  │      $COLOR = "green";        // Berbeda lagi                  │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SCOPE VARIABEL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $x = 10;   // Global                                           │   │
│  │                                                                  │   │
│  │  function test() {                                              │   │
│  │      $y = 5;                    // Local                       │   │
│  │      global $x;                 // Akses global                │   │
│  │      echo $x;                   // 10                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Atau menggunakan $GLOBALS                                   │   │
│  │  function test2() {                                             │   │
│  │      echo $GLOBALS['x'];        // 10                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Tipe Data

```
TIPE DATA PHP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIPE DATA SCALAR:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // String                                                      │   │
│  │  $nama = "Hello World";                                         │   │
│  │  $nama = 'Hello World';                                         │   │
│  │                                                                  │   │
│  │  // Integer                                                     │   │
│  │  $angka = 100;                                                  │   │
│  │  $negatif = -50;                                                │   │
│  │  $hex = 0x1A;       // hexadecimal                             │   │
│  │  $octal = 0123;     // octal                                   │   │
│  │  $binary = 0b1010;  // binary                                  │   │
│  │                                                                  │   │
│  │  // Float (Double)                                              │   │
│  │  $decimal = 3.14;                                               │   │
│  │  $scientific = 2.4e3;   // 2400                                │   │
│  │                                                                  │   │
│  │  // Boolean                                                     │   │
│  │  $benar = true;                                                 │   │
│  │  $salah = false;                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIPE DATA COMPOUND:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Array                                                       │   │
│  │  $buah = ["Apel", "Jeruk", "Mangga"];                          │   │
│  │  $siswa = array("Budi", "Ani", "Cici");                        │   │
│  │                                                                  │   │
│  │  // Object                                                      │   │
│  │  class Mobil {                                                  │   │
│  │      public $warna = "merah";                                  │   │
│  │  }                                                              │   │
│  │  $mobil = new Mobil();                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIPE DATA KHUSUS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // NULL                                                        │   │
│  │  $kosong = null;                                                │   │
│  │  $x = NULL;        // case-insensitive                         │   │
│  │                                                                  │   │
│  │  // Resource (handle ke external resource)                     │   │
│  │  $file = fopen("test.txt", "r");                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGECEK TIPE DATA:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  var_dump($variable);    // tipe + nilai                       │   │
│  │  gettype($variable);     // return nama tipe                   │   │
│  │  is_string($x);          // true/false                         │   │
│  │  is_int($x);                                                    │   │
│  │  is_float($x);                                                  │   │
│  │  is_bool($x);                                                   │   │
│  │  is_array($x);                                                  │   │
│  │  is_null($x);                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Operator

```
OPERATOR PHP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARITHMETIC OPERATORS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $a = 10; $b = 3;                                              │   │
│  │                                                                  │   │
│  │  $a + $b    // 13  (Addition)                                  │   │
│  │  $a - $b    // 7   (Subtraction)                               │   │
│  │  $a * $b    // 30  (Multiplication)                            │   │
│  │  $a / $b    // 3.33.. (Division)                               │   │
│  │  $a % $b    // 1   (Modulus)                                   │   │
│  │  $a ** $b   // 1000 (Exponentiation) PHP 5.6+                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ASSIGNMENT OPERATORS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $x = 10;      // Assignment                                   │   │
│  │  $x += 5;      // $x = $x + 5  → 15                           │   │
│  │  $x -= 3;      // $x = $x - 3  → 12                           │   │
│  │  $x *= 2;      // $x = $x * 2  → 24                           │   │
│  │  $x /= 4;      // $x = $x / 4  → 6                            │   │
│  │  $x %= 4;      // $x = $x % 4  → 2                            │   │
│  │  $s .= "abc";  // String concatenation                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON OPERATORS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $a == $b     // Equal (value)                                 │   │
│  │  $a === $b    // Identical (value AND type)                    │   │
│  │  $a != $b     // Not equal                                     │   │
│  │  $a !== $b    // Not identical                                 │   │
│  │  $a > $b      // Greater than                                  │   │
│  │  $a < $b      // Less than                                     │   │
│  │  $a >= $b     // Greater or equal                              │   │
│  │  $a <= $b     // Less or equal                                 │   │
│  │  $a <=> $b    // Spaceship (PHP 7+): -1, 0, atau 1            │   │
│  │                                                                  │   │
│  │  PENTING:                                                       │   │
│  │  5 == "5"     // true  (hanya cek nilai)                       │   │
│  │  5 === "5"    // false (cek nilai DAN tipe)                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LOGICAL OPERATORS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $a && $b     // AND (keduanya true)                           │   │
│  │  $a and $b    // AND (prioritas lebih rendah)                  │   │
│  │  $a || $b     // OR (salah satu true)                          │   │
│  │  $a or $b     // OR (prioritas lebih rendah)                   │   │
│  │  !$a          // NOT (kebalikan)                               │   │
│  │  $a xor $b    // XOR (tepat satu true)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INCREMENT/DECREMENT:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $x++;   // Post-increment                                     │   │
│  │  ++$x;   // Pre-increment                                      │   │
│  │  $x--;   // Post-decrement                                     │   │
│  │  --$x;   // Pre-decrement                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Conditional (If-Else)

```
CONDITIONAL STATEMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IF STATEMENT:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $nilai = 85;                                                   │   │
│  │                                                                  │   │
│  │  if ($nilai >= 80) {                                            │   │
│  │      echo "Nilai A";                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IF-ELSE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $umur = 17;                                                    │   │
│  │                                                                  │   │
│  │  if ($umur >= 18) {                                             │   │
│  │      echo "Boleh SIM";                                          │   │
│  │  } else {                                                       │   │
│  │      echo "Belum boleh SIM";                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IF-ELSEIF-ELSE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $nilai = 75;                                                   │   │
│  │                                                                  │   │
│  │  if ($nilai >= 80) {                                            │   │
│  │      $grade = "A";                                              │   │
│  │  } elseif ($nilai >= 70) {                                      │   │
│  │      $grade = "B";                                              │   │
│  │  } elseif ($nilai >= 60) {                                      │   │
│  │      $grade = "C";                                              │   │
│  │  } elseif ($nilai >= 50) {                                      │   │
│  │      $grade = "D";                                              │   │
│  │  } else {                                                       │   │
│  │      $grade = "E";                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  echo "Grade: $grade";   // Output: Grade: B                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TERNARY OPERATOR:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // kondisi ? nilai_jika_true : nilai_jika_false               │   │
│  │                                                                  │   │
│  │  $umur = 20;                                                    │   │
│  │  $status = ($umur >= 18) ? "Dewasa" : "Anak-anak";             │   │
│  │  echo $status;   // Output: Dewasa                             │   │
│  │                                                                  │   │
│  │  // Null coalescing (PHP 7+)                                    │   │
│  │  $nama = $input ?? "Guest";   // jika $input null/tidak ada   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Switch Statement

```
SWITCH STATEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $hari = 3;                                                     │   │
│  │                                                                  │   │
│  │  switch ($hari) {                                               │   │
│  │      case 1:                                                    │   │
│  │          echo "Senin";                                          │   │
│  │          break;                                                 │   │
│  │      case 2:                                                    │   │
│  │          echo "Selasa";                                         │   │
│  │          break;                                                 │   │
│  │      case 3:                                                    │   │
│  │          echo "Rabu";                                           │   │
│  │          break;                                                 │   │
│  │      case 4:                                                    │   │
│  │          echo "Kamis";                                          │   │
│  │          break;                                                 │   │
│  │      case 5:                                                    │   │
│  │          echo "Jumat";                                          │   │
│  │          break;                                                 │   │
│  │      case 6:                                                    │   │
│  │      case 7:                                                    │   │
│  │          echo "Weekend";   // case 6 dan 7 sama                │   │
│  │          break;                                                 │   │
│  │      default:                                                   │   │
│  │          echo "Hari tidak valid";                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Output: Rabu                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENTING:                                                               │
│  • break wajib untuk menghentikan eksekusi                            │
│  • Tanpa break, akan "fall through" ke case berikutnya                │
│  • default untuk menangani nilai yang tidak cocok                     │
│  • Switch menggunakan loose comparison (==)                            │
│                                                                         │
│  MATCH EXPRESSION (PHP 8+):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $result = match($hari) {                                       │   │
│  │      1 => "Senin",                                              │   │
│  │      2 => "Selasa",                                             │   │
│  │      3 => "Rabu",                                               │   │
│  │      6, 7 => "Weekend",                                         │   │
│  │      default => "Invalid"                                       │   │
│  │  };                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Looping (For, While)

```
LOOPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FOR LOOP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // for (init; condition; increment)                           │   │
│  │                                                                  │   │
│  │  for ($i = 1; $i <= 5; $i++) {                                  │   │
│  │      echo "Iterasi ke-$i <br>";                                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Output:                                                     │   │
│  │  // Iterasi ke-1                                                │   │
│  │  // Iterasi ke-2                                                │   │
│  │  // ... sampai 5                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHILE LOOP:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $i = 1;                                                        │   │
│  │  while ($i <= 5) {                                              │   │
│  │      echo "Nomor: $i <br>";                                     │   │
│  │      $i++;                                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DO-WHILE LOOP:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $i = 1;                                                        │   │
│  │  do {                                                           │   │
│  │      echo "Nomor: $i <br>";                                     │   │
│  │      $i++;                                                      │   │
│  │  } while ($i <= 5);                                             │   │
│  │                                                                  │   │
│  │  // Minimal dieksekusi 1 kali (cek kondisi di akhir)          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BREAK DAN CONTINUE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  for ($i = 1; $i <= 10; $i++) {                                 │   │
│  │      if ($i == 3) continue;   // skip iterasi ke-3            │   │
│  │      if ($i == 8) break;      // berhenti di 8                │   │
│  │      echo "$i ";                                                │   │
│  │  }                                                              │   │
│  │  // Output: 1 2 4 5 6 7                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Array

```
ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INDEXED ARRAY:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Membuat array                                               │   │
│  │  $buah = ["Apel", "Jeruk", "Mangga"];                          │   │
│  │  $warna = array("Merah", "Hijau", "Biru");                     │   │
│  │                                                                  │   │
│  │  // Akses elemen (index mulai dari 0)                          │   │
│  │  echo $buah[0];    // Apel                                     │   │
│  │  echo $buah[2];    // Mangga                                   │   │
│  │                                                                  │   │
│  │  // Menambah elemen                                             │   │
│  │  $buah[] = "Anggur";       // tambah di akhir                 │   │
│  │  $buah[4] = "Pisang";      // tambah di index 4               │   │
│  │                                                                  │   │
│  │  // Panjang array                                               │   │
│  │  echo count($buah);        // jumlah elemen                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ASSOCIATIVE ARRAY:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Array dengan key custom (seperti dictionary/map)           │   │
│  │  $mahasiswa = [                                                 │   │
│  │      "nama" => "Budi",                                         │   │
│  │      "nim" => "123456",                                        │   │
│  │      "jurusan" => "Informatika"                                │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  │  // Akses dengan key                                            │   │
│  │  echo $mahasiswa["nama"];      // Budi                         │   │
│  │  echo $mahasiswa["jurusan"];   // Informatika                  │   │
│  │                                                                  │   │
│  │  // Menambah key baru                                          │   │
│  │  $mahasiswa["email"] = "budi@email.com";                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MULTIDIMENSIONAL ARRAY:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $siswa = [                                                     │   │
│  │      ["Budi", 85, "A"],                                        │   │
│  │      ["Ani", 90, "A"],                                         │   │
│  │      ["Cici", 75, "B"]                                         │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  │  echo $siswa[0][0];    // Budi                                 │   │
│  │  echo $siswa[1][1];    // 90                                   │   │
│  │                                                                  │   │
│  │  // Atau dengan associative                                    │   │
│  │  $data = [                                                      │   │
│  │      ["nama" => "Budi", "nilai" => 85],                        │   │
│  │      ["nama" => "Ani", "nilai" => 90]                          │   │
│  │  ];                                                             │   │
│  │  echo $data[0]["nama"];   // Budi                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Foreach Loop

```
FOREACH - LOOP UNTUK ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INDEXED ARRAY:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $buah = ["Apel", "Jeruk", "Mangga"];                          │   │
│  │                                                                  │   │
│  │  foreach ($buah as $item) {                                     │   │
│  │      echo "$item <br>";                                         │   │
│  │  }                                                              │   │
│  │  // Output: Apel, Jeruk, Mangga                                │   │
│  │                                                                  │   │
│  │  // Dengan index                                                │   │
│  │  foreach ($buah as $index => $item) {                           │   │
│  │      echo "$index: $item <br>";                                 │   │
│  │  }                                                              │   │
│  │  // Output: 0: Apel, 1: Jeruk, 2: Mangga                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ASSOCIATIVE ARRAY:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  $mahasiswa = [                                                 │   │
│  │      "nama" => "Budi",                                         │   │
│  │      "nim" => "123456",                                        │   │
│  │      "jurusan" => "Informatika"                                │   │
│  │  ];                                                             │   │
│  │                                                                  │   │
│  │  foreach ($mahasiswa as $key => $value) {                       │   │
│  │      echo "$key: $value <br>";                                  │   │
│  │  }                                                              │   │
│  │  // Output:                                                     │   │
│  │  // nama: Budi                                                  │   │
│  │  // nim: 123456                                                 │   │
│  │  // jurusan: Informatika                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PRAKTIS: TABEL HTML                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <?php                                                          │   │
│  │      $products = [                                              │   │
│  │          ["Laptop", 15000000],                                 │   │
│  │          ["Mouse", 250000],                                    │   │
│  │          ["Keyboard", 500000]                                  │   │
│  │      ];                                                         │   │
│  │  ?>                                                             │   │
│  │                                                                  │   │
│  │  <table border="1">                                             │   │
│  │      <tr><th>Produk</th><th>Harga</th></tr>                    │   │
│  │      <?php foreach ($products as $p): ?>                        │   │
│  │          <tr>                                                   │   │
│  │              <td><?= $p[0] ?></td>                             │   │
│  │              <td>Rp <?= number_format($p[1]) ?></td>           │   │
│  │          </tr>                                                  │   │
│  │      <?php endforeach; ?>                                       │   │
│  │  </table>                                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Fungsi Array Penting

```
FUNGSI ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI DASAR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  count($arr)         // jumlah elemen                          │   │
│  │  sizeof($arr)        // alias count()                          │   │
│  │  in_array($val, $arr)// cek apakah ada                        │   │
│  │  array_key_exists($key, $arr)  // cek key exists              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENAMBAH/MENGHAPUS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  array_push($arr, $val)   // tambah di akhir                  │   │
│  │  array_pop($arr)          // hapus dari akhir                 │   │
│  │  array_unshift($arr,$val) // tambah di awal                   │   │
│  │  array_shift($arr)        // hapus dari awal                  │   │
│  │  unset($arr[$key])        // hapus elemen tertentu            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SORTING:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  sort($arr)        // ascending, reset index                   │   │
│  │  rsort($arr)       // descending, reset index                  │   │
│  │  asort($arr)       // ascending, maintain key                  │   │
│  │  arsort($arr)      // descending, maintain key                 │   │
│  │  ksort($arr)       // sort by key ascending                   │   │
│  │  krsort($arr)      // sort by key descending                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI LAINNYA:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  array_merge($arr1, $arr2)  // gabungkan array                │   │
│  │  array_slice($arr, 1, 3)    // ambil sebagian                 │   │
│  │  array_search($val, $arr)   // cari index                     │   │
│  │  array_reverse($arr)        // balik urutan                   │   │
│  │  array_unique($arr)         // hapus duplikat                 │   │
│  │  array_keys($arr)           // ambil semua key                │   │
│  │  array_values($arr)         // ambil semua value              │   │
│  │  implode(",", $arr)         // array → string                 │   │
│  │  explode(",", $str)         // string → array                 │   │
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
│  1. PHP BASICS                                                          │
│     • Tag: <?php ... ?>                                                │
│     • Output: echo, print                                              │
│     • Statement diakhiri semicolon (;)                                 │
│                                                                         │
│  2. VARIABEL                                                            │
│     • Diawali $ (dollar sign)                                          │
│     • Case-sensitive                                                    │
│     • Tidak perlu deklarasi tipe                                       │
│                                                                         │
│  3. TIPE DATA                                                           │
│     • Scalar: string, int, float, bool                                 │
│     • Compound: array, object                                          │
│     • Special: null, resource                                          │
│                                                                         │
│  4. OPERATOR                                                            │
│     • Arithmetic: +, -, *, /, %, **                                   │
│     • Comparison: ==, ===, !=, <, >, <=, >=                          │
│     • Logical: &&, ||, !                                              │
│                                                                         │
│  5. CONDITIONAL                                                         │
│     • if, elseif, else                                                 │
│     • switch-case                                                       │
│     • Ternary: condition ? true : false                               │
│                                                                         │
│  6. LOOP                                                                │
│     • for, while, do-while                                             │
│     • foreach (untuk array)                                            │
│     • break, continue                                                   │
│                                                                         │
│  7. ARRAY                                                               │
│     • Indexed: [val1, val2, ...]                                      │
│     • Associative: ["key" => "value"]                                 │
│     • Multidimensional: array dalam array                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Latihan

```
LATIHAN

1. Buat program yang menampilkan bilangan 1-100, tetapi:
   - Ganti kelipatan 3 dengan "Fizz"
   - Ganti kelipatan 5 dengan "Buzz"
   - Ganti kelipatan 3 dan 5 dengan "FizzBuzz"

2. Buat program konversi nilai angka ke huruf:
   A: 80-100, B: 70-79, C: 60-69, D: 50-59, E: <50

3. Buat array associative untuk menyimpan data 5 mahasiswa
   (nama, nim, nilai). Tampilkan dalam tabel HTML.

4. Buat program menghitung rata-rata dari array nilai:
   [85, 90, 78, 92, 88]

5. Buat program yang menampilkan bilangan prima 1-50.

6. Buat program mengubah format tanggal:
   Input: "2025-12-18" → Output: "18 Desember 2025"

7. Buat array produk (nama, harga, stok).
   - Tampilkan produk dengan harga > 100000
   - Hitung total nilai stok (harga × stok)

8. Buat program password checker:
   - Minimal 8 karakter
   - Mengandung huruf besar dan kecil
   - Mengandung angka
```

---

## 14. Referensi

1. PHP Documentation - https://www.php.net/docs.php
2. W3Schools PHP Tutorial - https://www.w3schools.com/php/
3. PHP The Right Way - https://phptherightway.com/
4. Laracasts PHP Series - https://laracasts.com/topics/php

---

## 15. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**PHP Form Handling ($_GET, $_POST)**
- Membuat form HTML
- Mengambil data dengan $_GET
- Mengambil data dengan $_POST
- Validasi input
- Filter dan sanitasi data
