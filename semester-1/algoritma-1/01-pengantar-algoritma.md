# Pengantar Algoritma dan Pemrograman
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** algoritma, pemrograman, program, flowchart, pseudocode, bahasa pemrograman

---

## 1. Pendahuluan

```
ALGORITMA DAN PEMROGRAMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Algoritma adalah jantung dari setiap program komputer.                │
│  Tanpa algoritma yang baik, program tidak akan berjalan efisien.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "An algorithm must be seen to be believed."                           │
│                                              - Donald Knuth             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami definisi dan karakteristik algoritma                │   │
│  │ • Mengenal sejarah dan perkembangan algoritma                  │   │
│  │ • Memahami hubungan algoritma dengan pemrograman               │   │
│  │ • Mengenal representasi algoritma (flowchart, pseudocode)      │   │
│  │ • Memahami paradigma pemrograman dasar                         │   │
│  │ • Mengenal bahasa pemrograman dan kompilasi                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Definisi Algoritma

### 2.1 Apa itu Algoritma?

```
DEFINISI ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA adalah:                                                     │
│                                                                         │
│  "Urutan langkah-langkah logis dan sistematis untuk menyelesaikan     │
│  suatu masalah atau mencapai tujuan tertentu."                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI SEHARI-HARI:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  RESEP MASAKAN = ALGORITMA                                      │   │
│  │                                                                  │   │
│  │  Input:                                                         │   │
│  │  • Bahan-bahan (nasi, telur, bumbu)                            │   │
│  │                                                                  │   │
│  │  Proses (Algoritma):                                            │   │
│  │  1. Panaskan minyak di wajan                                    │   │
│  │  2. Masukkan telur, orak-arik                                   │   │
│  │  3. Masukkan nasi, aduk rata                                    │   │
│  │  4. Tambahkan bumbu                                             │   │
│  │  5. Aduk hingga matang                                          │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  • Nasi goreng siap saji                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LAIN:                                                          │
│  • Petunjuk jalan (navigasi GPS)                                      │
│  • Langkah-langkah mengoperasikan ATM                                 │
│  • Prosedur login ke sistem                                           │
│  • Manual perakitan furniture                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Sejarah Algoritma

| Era | Tokoh | Kontribusi |
|-----|-------|------------|
| 825 M | **Al-Khawarizmi** | Penemu konsep algoritma, asal kata "Algorithm" |
| 300 SM | Euclid | Algoritma Euclidean (GCD/FPB) |
| 1936 | Alan Turing | Mesin Turing, dasar komputasi modern |
| 1945 | John von Neumann | Arsitektur stored-program |
| 1960an | Dijkstra, Knuth | Algoritma modern, analisis kompleksitas |

---

## 3. Karakteristik Algoritma

### 3.1 Lima Karakteristik Algoritma (Knuth)

```
LIMA KARAKTERISTIK ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FINITENESS (Keterbatasan)                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Algoritma HARUS berhenti setelah sejumlah langkah tertentu.    │   │
│  │                                                                  │   │
│  │  ✓ BENAR: Hitung 1+2+3+...+100 → Berhenti setelah 100 iterasi  │   │
│  │  ✗ SALAH: Hitung semua bilangan prima → Tidak pernah berhenti  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DEFINITENESS (Kepastian)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Setiap langkah harus JELAS dan TIDAK AMBIGU.                   │   │
│  │                                                                  │   │
│  │  ✓ BENAR: "Tambahkan 5 ke variabel x"                          │   │
│  │  ✗ SALAH: "Tambahkan beberapa ke x"                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. INPUT (Masukan)                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Algoritma memiliki NOL atau LEBIH input.                       │   │
│  │                                                                  │   │
│  │  • Bisa tanpa input: Generate bilangan random                  │   │
│  │  • Satu input: Cari faktorial dari n                           │   │
│  │  • Banyak input: Cari nilai maksimum dari array                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. OUTPUT (Keluaran)                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Algoritma memiliki SATU atau LEBIH output.                     │   │
│  │                                                                  │   │
│  │  • Hasil perhitungan                                            │   │
│  │  • Pesan sukses/error                                           │   │
│  │  • Data yang telah diproses                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. EFFECTIVENESS (Efektivitas)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Setiap langkah harus DAPAT DILAKSANAKAN secara konkret.        │   │
│  │                                                                  │   │
│  │  ✓ BENAR: "Bagi x dengan 2"                                    │   │
│  │  ✗ SALAH: "Temukan solusi optimal untuk semua kemungkinan"    │   │
│  │           (terlalu abstrak, tidak operasional)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Kriteria Algoritma yang Baik

| Kriteria | Deskripsi | Contoh |
|----------|-----------|--------|
| **Correctness** | Menghasilkan output benar | Sort menghasilkan urutan benar |
| **Efficiency** | Hemat waktu dan memori | O(n log n) vs O(n²) |
| **Clarity** | Mudah dipahami | Nama variabel deskriptif |
| **Generality** | Berlaku untuk berbagai input | Bekerja untuk array ukuran apapun |
| **Simplicity** | Tidak rumit berlebihan | KISS principle |

---

## 4. Algoritma vs Program

### 4.1 Perbedaan Fundamental

```
ALGORITMA VS PROGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────┐   ┌─────────────────────────────┐     │
│  │        ALGORITMA            │   │         PROGRAM             │     │
│  ├─────────────────────────────┤   ├─────────────────────────────┤     │
│  │ • Konsep/ide               │   │ • Implementasi konkret      │     │
│  │ • Bahasa manusia/notasi    │   │ • Bahasa pemrograman        │     │
│  │ • Tidak bergantung platform│   │ • Platform-specific         │     │
│  │ • Fokus pada logika        │   │ • Fokus pada eksekusi       │     │
│  │ • Bisa di kertas           │   │ • Harus di komputer         │     │
│  └─────────────────────────────┘   └─────────────────────────────┘     │
│                                                                         │
│  ANALOGI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ALGORITMA = RESEP MASAKAN                                      │   │
│  │  PROGRAM   = MASAKAN YANG SUDAH JADI                           │   │
│  │                                                                  │   │
│  │  ALGORITMA = BLUEPRINT RUMAH                                    │   │
│  │  PROGRAM   = RUMAH YANG SUDAH DIBANGUN                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │   │
│  │  │ MASALAH  │───▶│ALGORITMA │───▶│  KODE    │───▶│ PROGRAM  │  │   │
│  │  │          │    │(Logika)  │    │(Syntax)  │    │(Eksekusi)│  │   │
│  │  └──────────┘    └──────────┘    └──────────┘    └──────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Perbandingan

```
CONTOH: MENCARI BILANGAN TERBESAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA (Bahasa Natural):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Mulai                                                       │   │
│  │  2. Baca kumpulan bilangan                                      │   │
│  │  3. Anggap bilangan pertama adalah yang terbesar                │   │
│  │  4. Untuk setiap bilangan berikutnya:                           │   │
│  │     - Jika bilangan ini > terbesar, ganti terbesar             │   │
│  │  5. Tampilkan bilangan terbesar                                 │   │
│  │  6. Selesai                                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION findMax(numbers)                                      │   │
│  │      SET max = numbers[0]                                       │   │
│  │      FOR i FROM 1 TO length(numbers)-1 DO                       │   │
│  │          IF numbers[i] > max THEN                               │   │
│  │              SET max = numbers[i]                               │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN max                                                 │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROGRAM (Python):                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  def find_max(numbers):                                         │   │
│  │      max_val = numbers[0]                                       │   │
│  │      for i in range(1, len(numbers)):                           │   │
│  │          if numbers[i] > max_val:                               │   │
│  │              max_val = numbers[i]                               │   │
│  │      return max_val                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROGRAM (C):                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  int findMax(int numbers[], int n) {                            │   │
│  │      int max = numbers[0];                                      │   │
│  │      for (int i = 1; i < n; i++) {                              │   │
│  │          if (numbers[i] > max) {                                │   │
│  │              max = numbers[i];                                  │   │
│  │          }                                                      │   │
│  │      }                                                          │   │
│  │      return max;                                                │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Representasi Algoritma

### 5.1 Jenis Representasi

```
REPRESENTASI ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DESKRIPSI NARATIF (Bahasa Natural)                                 │
│     • Menggunakan bahasa sehari-hari                                   │
│     • Mudah dipahami, tapi bisa ambigu                                 │
│                                                                         │
│  2. FLOWCHART (Diagram Alir)                                           │
│     • Representasi visual dengan simbol standar                        │
│     • Mudah dilihat alur logika                                        │
│                                                                         │
│  3. PSEUDOCODE                                                         │
│     • Notasi mirip bahasa pemrograman                                  │
│     • Tidak bergantung bahasa tertentu                                 │
│                                                                         │
│  4. KODE PROGRAM                                                       │
│     • Bahasa pemrograman spesifik                                      │
│     • Dapat langsung dieksekusi                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Simbol Flowchart

```
SIMBOL FLOWCHART STANDAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ╭───────────────╮                                                     │
│  │   TERMINATOR  │    Start / End                                      │
│  ╰───────────────╯                                                     │
│                                                                         │
│  ┌───────────────┐                                                     │
│  │    PROCESS    │    Proses / Operasi                                 │
│  └───────────────┘                                                     │
│                                                                         │
│  ╱╲                                                                    │
│ ╱  ╲                                                                   │
│╱    ╲                     Decision / Kondisi                           │
│╲    ╱                                                                   │
│ ╲  ╱                                                                    │
│  ╲╱                                                                     │
│                                                                         │
│  ┌──┬─────────┬──┐                                                     │
│  │ ╱│         │╲ │    Input / Output                                   │
│  └──┴─────────┴──┘                                                     │
│                                                                         │
│       │                                                                 │
│       ▼                   Arrow / Flow                                 │
│                                                                         │
│      (A)                  Connector                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Contoh Flowchart: Cek Bilangan Ganjil/Genap

```
FLOWCHART: CEK GANJIL/GENAP

                    ╭───────────╮
                    │   START   │
                    ╰─────┬─────╯
                          │
                          ▼
                  ┌──┬─────────┬──┐
                  │ ╱│Input N  │╲ │
                  └──┴────┬────┴──┘
                          │
                          ▼
                        ╱╲
                       ╱  ╲
                      ╱ N  ╲
                     ╱ MOD 2╲
                     ╲ == 0 ╱
                      ╲  ? ╱
                       ╲  ╱
                        ╲╱
                       / \
                   Ya /   \ Tidak
                     /     \
                    ▼       ▼
          ┌──┬─────────┬──┐   ┌──┬─────────┬──┐
          │ ╱│ "Genap" │╲ │   │ ╱│ "Ganjil"│╲ │
          └──┴────┬────┴──┘   └──┴────┬────┴──┘
                  │                    │
                  └─────────┬──────────┘
                            │
                            ▼
                    ╭───────────╮
                    │    END    │
                    ╰───────────╯
```

---

## 6. Bahasa Pemrograman

### 6.1 Klasifikasi Bahasa Pemrograman

```
KLASIFIKASI BAHASA PEMROGRAMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN LEVEL:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  HIGH-LEVEL          │  Python, Java, C++, JavaScript          │   │
│  │  (Mendekati manusia) │  Mudah dipahami, portable               │   │
│  ├──────────────────────┼──────────────────────────────────────────┤   │
│  │  LOW-LEVEL           │  Assembly, Machine Code                 │   │
│  │  (Mendekati mesin)   │  Cepat, sulit dipahami                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN PARADIGMA:                                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROSEDURAL       │  C, Pascal      │  Step-by-step            │   │
│  │  BERORIENTASI OBJ │  Java, C++      │  Objek dan class         │   │
│  │  FUNGSIONAL       │  Haskell, Lisp  │  Fungsi murni            │   │
│  │  SCRIPTING        │  Python, JS     │  Interpreted, dinamis    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN EKSEKUSI:                                                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  COMPILED    │  C, C++, Go     │  Diterjemahkan ke binary      │   │
│  │  INTERPRETED │  Python, JS     │  Dijalankan langsung          │   │
│  │  HYBRID      │  Java           │  Compile ke bytecode, lalu JIT│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Proses Kompilasi vs Interpretasi

```
KOMPILASI VS INTERPRETASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPILASI (C, C++, Go):                                               │
│                                                                         │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐         │
│  │  Source  │───▶│ Compiler │───▶│  Binary  │───▶│  Eksekusi │         │
│  │  Code    │    │          │    │  (.exe)  │    │           │         │
│  │ (hello.c)│    │          │    │(hello.exe│    │           │         │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘         │
│                                                                         │
│  • Compile sekali, jalankan berkali-kali                               │
│  • Eksekusi lebih cepat                                                │
│  • Error ditemukan saat kompilasi                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERPRETASI (Python, JavaScript):                                    │
│                                                                         │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                          │
│  │  Source  │───▶│Interpreter───▶│ Eksekusi │                          │
│  │  Code    │    │          │    │           │                          │
│  │(hello.py)│    │ (Python) │    │           │                          │
│  └──────────┘    └──────────┘    └──────────┘                          │
│                                                                         │
│  • Langsung dijalankan                                                 │
│  • Lebih fleksibel untuk development                                   │
│  • Error ditemukan saat runtime                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Paradigma Pemrograman

### 7.1 Pemrograman Prosedural

```
PEMROGRAMAN PROSEDURAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Fokus pada PROSEDUR/FUNGSI yang memproses data.                       │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  • Eksekusi step-by-step dari atas ke bawah                           │
│  • Data dan fungsi terpisah                                            │
│  • Menggunakan variabel, loop, conditional                             │
│                                                                         │
│  CONTOH (C):                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  #include <stdio.h>                                             │   │
│  │                                                                  │   │
│  │  int hitungLuas(int panjang, int lebar) {                       │   │
│  │      return panjang * lebar;                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  int main() {                                                   │   │
│  │      int p = 10, l = 5;                                         │   │
│  │      int luas = hitungLuas(p, l);                               │   │
│  │      printf("Luas: %d\n", luas);                                │   │
│  │      return 0;                                                  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BAHASA: C, Pascal, Fortran, COBOL                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Pemrograman Berorientasi Objek

```
PEMROGRAMAN BERORIENTASI OBJEK (OOP)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Fokus pada OBJEK yang menggabungkan data dan metode.                  │
│                                                                         │
│  PRINSIP OOP:                                                          │
│  • Encapsulation: Data tersembunyi dalam objek                        │
│  • Inheritance: Pewarisan sifat dari class induk                      │
│  • Polymorphism: Objek berbeda, perilaku sama                         │
│  • Abstraction: Menyembunyikan kompleksitas                           │
│                                                                         │
│  CONTOH (Java):                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  class Persegi {                                                │   │
│  │      private int panjang;                                       │   │
│  │      private int lebar;                                         │   │
│  │                                                                  │   │
│  │      public Persegi(int p, int l) {                             │   │
│  │          this.panjang = p;                                      │   │
│  │          this.lebar = l;                                        │   │
│  │      }                                                          │   │
│  │                                                                  │   │
│  │      public int hitungLuas() {                                  │   │
│  │          return panjang * lebar;                                │   │
│  │      }                                                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Penggunaan                                                  │   │
│  │  Persegi p = new Persegi(10, 5);                                │   │
│  │  System.out.println(p.hitungLuas());                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BAHASA: Java, C++, Python, C#                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Tahapan Pengembangan Program

```
TAHAPAN PENGEMBANGAN PROGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ANALISIS MASALAH                                                   │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Pahami masalah secara menyeluruh                          │    │
│     │ • Tentukan input yang diperlukan                            │    │
│     │ • Tentukan output yang diharapkan                           │    │
│     │ • Identifikasi batasan dan asumsi                           │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  2. DESAIN ALGORITMA                                                   │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Buat flowchart atau pseudocode                            │    │
│     │ • Uji logika secara manual (trace)                          │    │
│     │ • Optimalkan jika perlu                                     │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  3. PENULISAN KODE (CODING)                                            │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Terjemahkan algoritma ke bahasa pemrograman               │    │
│     │ • Ikuti coding standards                                    │    │
│     │ • Beri komentar yang jelas                                  │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  4. TESTING & DEBUGGING                                                │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Compile dan jalankan program                              │    │
│     │ • Uji dengan berbagai test case                             │    │
│     │ • Perbaiki error (debug)                                    │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                              │                                          │
│                              ▼                                          │
│  5. DOKUMENTASI & MAINTENANCE                                          │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Buat dokumentasi penggunaan                               │    │
│     │ • Perbaiki bug yang ditemukan kemudian                      │    │
│     │ • Update sesuai kebutuhan baru                              │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA adalah urutan langkah logis untuk menyelesaikan masalah.   │
│                                                                         │
│  LIMA KARAKTERISTIK ALGORITMA:                                         │
│  1. Finiteness   - Harus berhenti                                      │
│  2. Definiteness - Langkah jelas, tidak ambigu                         │
│  3. Input        - Nol atau lebih masukan                              │
│  4. Output       - Satu atau lebih keluaran                            │
│  5. Effectiveness- Dapat dilaksanakan secara konkret                   │
│                                                                         │
│  REPRESENTASI:                                                         │
│  • Deskripsi naratif (bahasa natural)                                 │
│  • Flowchart (diagram alir)                                           │
│  • Pseudocode (notasi semi-formal)                                    │
│  • Kode program (bahasa pemrograman)                                  │
│                                                                         │
│  BAHASA PEMROGRAMAN:                                                   │
│  • High-level vs Low-level                                            │
│  • Compiled vs Interpreted                                            │
│  • Prosedural vs OOP                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Konsep Dasar

1. Jelaskan perbedaan algoritma dan program!
2. Sebutkan dan jelaskan 5 karakteristik algoritma menurut Knuth!
3. Apa perbedaan compiled language dan interpreted language?

### Latihan 2: Flowchart

Buatkan flowchart untuk:
1. Menentukan apakah suatu bilangan positif, negatif, atau nol
2. Menghitung luas lingkaran (input: jari-jari)
3. Menentukan grade nilai (A, B, C, D, E) berdasarkan input skor

### Latihan 3: Pseudocode

Tuliskan pseudocode untuk:
1. Menghitung rata-rata dari 5 bilangan
2. Mencari bilangan terbesar dari 3 bilangan input
3. Menentukan apakah suatu bilangan adalah bilangan prima

---

## 11. Referensi

1. Knuth, Donald. "The Art of Computer Programming." Addison-Wesley.
2. Cormen, Thomas H. "Introduction to Algorithms." MIT Press.
3. Sedgewick, Robert. "Algorithms." Addison-Wesley.
4. Wirth, Niklaus. "Algorithms + Data Structures = Programs."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Variabel, Tipe Data, dan Operator**
- Konsep variabel dan konstanta
- Tipe data primitif dan komposit
- Operator aritmatika, relasional, dan logika
- Konversi tipe data
