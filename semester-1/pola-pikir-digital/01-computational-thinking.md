# Pengantar Computational Thinking
**Persona:** Dr. Andi Wijaya, S.Kom., M.Cs.
**Mata Kuliah:** Pola Pikir Digital
**Kode:** 01151
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** computational thinking, pemikiran komputasional, problem solving, dekomposisi, abstraksi, algoritma

---

## 1. Pendahuluan

```
COMPUTATIONAL THINKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Computational Thinking (Pemikiran Komputasional) adalah proses        │
│  pemecahan masalah yang melibatkan cara berpikir seperti ilmuwan      │
│  komputer - memformulasikan masalah dan mengekspresikan solusinya     │
│  dengan cara yang dapat dieksekusi oleh komputer atau manusia.        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "Computational thinking is a fundamental skill for everyone,          │
│  not just for computer scientists."                                    │
│                                                - Jeannette M. Wing     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA CT PENTING?                                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Skill abad 21 yang fundamental                                │   │
│  │ • Berlaku di semua bidang (bukan hanya komputer)               │   │
│  │ • Meningkatkan kemampuan problem solving                       │   │
│  │ • Dasar untuk belajar programming                              │   │
│  │ • Membantu menghadapi masalah kompleks                         │   │
│  │ • Dibutuhkan di era digital                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Empat Pilar Computational Thinking

### 2.1 Overview

```
EMPAT PILAR COMPUTATIONAL THINKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    ┌───────────────────────┐                           │
│                    │   COMPUTATIONAL       │                           │
│                    │     THINKING          │                           │
│                    └───────────┬───────────┘                           │
│                                │                                        │
│       ┌────────────────────────┼────────────────────────┐              │
│       │                        │                        │              │
│       ▼                        ▼                        ▼              │
│  ┌─────────┐            ┌─────────────┐           ┌─────────┐         │
│  │DEKOMPO- │            │   PATTERN   │           │ABSTRAKSI│         │
│  │  SISI   │            │ RECOGNITION │           │         │         │
│  └────┬────┘            └──────┬──────┘           └────┬────┘         │
│       │                        │                        │              │
│       │                        │                        │              │
│       └────────────────────────┼────────────────────────┘              │
│                                │                                        │
│                                ▼                                        │
│                         ┌─────────────┐                                │
│                         │  ALGORITMA  │                                │
│                         │   DESIGN    │                                │
│                         └─────────────┘                                │
│                                                                         │
│  1. DEKOMPOSISI     - Memecah masalah besar menjadi bagian kecil      │
│  2. PATTERN RECOG.  - Menemukan pola dan kesamaan                     │
│  3. ABSTRAKSI       - Fokus pada hal penting, abaikan detail          │
│  4. ALGORITMA       - Membuat langkah-langkah penyelesaian            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Detail Empat Pilar

| Pilar | Definisi | Pertanyaan Kunci |
|-------|----------|------------------|
| **Dekomposisi** | Memecah masalah kompleks menjadi bagian-bagian kecil yang lebih mudah | Bagaimana membagi masalah ini? |
| **Pattern Recognition** | Menemukan pola, tren, atau kesamaan antar masalah | Apa yang sama dari kasus-kasus ini? |
| **Abstraksi** | Fokus pada informasi penting, mengabaikan detail tidak relevan | Apa yang benar-benar penting? |
| **Algoritma** | Merancang langkah-langkah sistematis untuk menyelesaikan masalah | Bagaimana urutan langkah-langkahnya? |

---

## 3. Dekomposisi

### 3.1 Konsep Dekomposisi

```
DEKOMPOSISI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dekomposisi adalah memecah masalah kompleks menjadi bagian-bagian    │
│  yang lebih kecil dan mudah dikelola.                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Membuat Website                                               │
│                                                                         │
│                    ┌────────────────────┐                              │
│                    │ Website E-Commerce │                              │
│                    └─────────┬──────────┘                              │
│                              │                                          │
│       ┌──────────────────────┼──────────────────────┐                  │
│       │                      │                      │                  │
│       ▼                      ▼                      ▼                  │
│  ┌─────────┐           ┌─────────┐           ┌─────────┐              │
│  │ Frontend│           │ Backend │           │ Database│              │
│  └────┬────┘           └────┬────┘           └────┬────┘              │
│       │                     │                     │                    │
│   ┌───┴───┐             ┌───┴───┐             ┌───┴───┐               │
│   │       │             │       │             │       │               │
│ Home   Product        Auth    API          Users  Products            │
│ Page   Page           User   Payment       Table  Table               │
│                                                                         │
│  KEUNTUNGAN DEKOMPOSISI:                                               │
│  • Lebih mudah dipahami                                               │
│  • Dapat dikerjakan paralel                                           │
│  • Mudah di-debug                                                     │
│  • Reusable components                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Dekomposisi Sehari-hari

| Masalah | Dekomposisi |
|---------|-------------|
| **Memasak Nasi Goreng** | Siapkan bahan → Potong bumbu → Panaskan minyak → Tumis bumbu → Masukkan nasi → Aduk → Sajikan |
| **Belajar untuk Ujian** | Kumpulkan materi → Buat rangkuman → Latihan soal → Review → Istirahat → Ujian |
| **Membuat Aplikasi** | Analisis kebutuhan → Desain UI → Setup database → Coding → Testing → Deploy |

---

## 4. Pattern Recognition

### 4.1 Konsep Pattern Recognition

```
PATTERN RECOGNITION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pattern Recognition adalah kemampuan menemukan kesamaan atau pola    │
│  dalam masalah yang berbeda.                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Mengenali Pola Bilangan                                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  2, 4, 6, 8, 10, ?                                              │   │
│  │  Pola: +2 setiap angka → Jawaban: 12                            │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  1, 1, 2, 3, 5, 8, ?                                            │   │
│  │  Pola: Fibonacci (n = n-1 + n-2) → Jawaban: 13                  │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  A1, B2, C3, D4, ?                                               │   │
│  │  Pola: Huruf naik, angka naik → Jawaban: E5                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA POLA PENTING?                                                 │
│  • Solusi yang sudah ada dapat digunakan ulang                        │
│  • Memahami satu pola = Menyelesaikan banyak masalah                 │
│  • Basis dari machine learning dan AI                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Jenis Pola

| Jenis Pola | Contoh |
|------------|--------|
| **Sequential** | 1, 2, 3, 4, 5... (naik 1) |
| **Geometric** | 2, 4, 8, 16... (kali 2) |
| **Repetitive** | ABAB, ABAB, ABAB... |
| **Structural** | Layout website yang mirip |
| **Behavioral** | User selalu klik tombol X sebelum Y |

---

## 5. Abstraksi

### 5.1 Konsep Abstraksi

```
ABSTRAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Abstraksi adalah proses menyederhanakan masalah dengan fokus pada    │
│  informasi yang relevan dan mengabaikan detail yang tidak penting.    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Peta                                                          │
│                                                                         │
│  ┌─────────────────────┐    ┌─────────────────────────────────────┐   │
│  │  DUNIA NYATA:      │    │  PETA (ABSTRAKSI):                  │   │
│  │                     │    │                                     │   │
│  │  • Gedung tinggi   │    │  • Titik A, B, C                    │   │
│  │  • Pohon-pohon     │ ► │  • Garis (jalan)                    │   │
│  │  • Orang berjalan  │    │  • Skala jarak                      │   │
│  │  • Mobil parkir    │    │  • Nama lokasi                      │   │
│  │  • Cuaca           │    │                                     │   │
│  │  • Detail bangunan │    │  (Detail tidak relevan dihilangkan) │   │
│  └─────────────────────┘    └─────────────────────────────────────┘   │
│                                                                         │
│  LEVEL ABSTRAKSI:                                                      │
│  • High level: Konsep umum (misal: "transportasi")                    │
│  • Mid level: Lebih spesifik (misal: "mobil")                        │
│  • Low level: Detail (misal: "Toyota Avanza 2020, plat B 1234 XY")   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Abstraksi dalam IT

| Konteks | Detail Diabaikan | Fokus Utama |
|---------|------------------|-------------|
| **User Interface** | Kode backend, database | Tampilan, interaksi |
| **API** | Implementasi internal | Input/output, endpoint |
| **Database** | Cara data disimpan di disk | Tabel, query |
| **Function** | Implementasi dalam function | Parameter, return value |

---

## 6. Desain Algoritma

### 6.1 Konsep Algoritma

```
ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Algoritma adalah serangkaian langkah-langkah yang terurut dan        │
│  sistematis untuk menyelesaikan suatu masalah atau mencapai tujuan.   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CIRI-CIRI ALGORITMA:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. FINITE          - Ada titik awal dan akhir                   │   │
│  │ 2. DEFINITENESS    - Setiap langkah jelas dan tidak ambigu     │   │
│  │ 3. INPUT           - Menerima input (bisa nol atau lebih)       │   │
│  │ 4. OUTPUT          - Menghasilkan output                        │   │
│  │ 5. EFFECTIVENESS   - Dapat dieksekusi dalam waktu terbatas     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH ALGORITMA: Membuat Kopi                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. Siapkan gelas                                                │   │
│  │ 2. Masukkan kopi bubuk 2 sendok                                 │   │
│  │ 3. Masukkan gula 1 sendok                                       │   │
│  │ 4. Panaskan air sampai mendidih                                 │   │
│  │ 5. Tuang air panas ke gelas                                     │   │
│  │ 6. Aduk sampai merata                                           │   │
│  │ 7. Kopi siap diminum                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Representasi Algoritma

| Bentuk | Deskripsi | Contoh Penggunaan |
|--------|-----------|-------------------|
| **Natural Language** | Deskripsi dengan bahasa sehari-hari | Dokumentasi awal |
| **Pseudocode** | Kode semu, mirip bahasa pemrograman | Perencanaan program |
| **Flowchart** | Diagram dengan simbol standar | Visualisasi alur |
| **Code** | Bahasa pemrograman aktual | Implementasi final |

---

## 7. CT dalam Kehidupan Sehari-hari

### 7.1 Contoh Penerapan

```
CT DALAM KEHIDUPAN SEHARI-HARI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Merencanakan Liburan                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ DEKOMPOSISI:                                                    │   │
│  │ • Tentukan destinasi                                            │   │
│  │ • Booking transportasi                                          │   │
│  │ • Booking akomodasi                                             │   │
│  │ • Rencanakan itinerary                                          │   │
│  │ • Siapkan budget                                                │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ PATTERN RECOGNITION:                                            │   │
│  │ • Harga tiket pesawat murah di weekday                         │   │
│  │ • Hotel murah jika book jauh-jauh hari                         │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ ABSTRAKSI:                                                      │   │
│  │ • Fokus: Tanggal, budget, destinasi utama                      │   │
│  │ • Abaikan: Cuaca detail setiap jam, restoran sekunder          │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ ALGORITMA:                                                      │   │
│  │ 1. Tentukan tanggal → 2. Cari tiket → 3. Booking hotel →       │   │
│  │ 4. Buat itinerary → 5. Persiapan → 6. Berangkat                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Debugging Bug di Kode                                       │
│                                                                         │
│  • DEKOMPOSISI: Pisahkan masalah per modul/fungsi                     │
│  • PATTERN: Cari error message yang mirip di Stack Overflow           │
│  • ABSTRAKSI: Fokus pada bagian yang error, abaikan yang berfungsi   │
│  • ALGORITMA: Reproduce → Identify → Fix → Test → Verify             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. CT vs Traditional Problem Solving

### 8.1 Perbandingan

| Aspek | Traditional | Computational Thinking |
|-------|-------------|------------------------|
| **Pendekatan** | Intuisi, trial-error | Sistematis, terstruktur |
| **Skalabilitas** | Sulit di-scale | Mudah diotomasi |
| **Reproduksibilitas** | Sulit diulang | Konsisten, repeatable |
| **Kolaborasi** | Terbatas | Mudah dibagi (modular) |
| **Dokumentasi** | Sering tidak ada | Algoritma terdokumentasi |

---

## 9. Rangkuman

```
RINGKASAN COMPUTATIONAL THINKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Cara berpikir untuk menyelesaikan masalah secara sistematis     │
│     • Fundamental skill abad 21                                       │
│                                                                         │
│  2. EMPAT PILAR                                                        │
│     • DEKOMPOSISI: Pecah masalah besar → kecil                       │
│     • PATTERN RECOGNITION: Temukan pola dan kesamaan                 │
│     • ABSTRAKSI: Fokus pada yang penting                             │
│     • ALGORITMA: Buat langkah-langkah sistematis                     │
│                                                                         │
│  3. PENERAPAN                                                          │
│     • Berlaku di semua bidang, bukan hanya IT                        │
│     • Merencanakan liburan, memasak, debugging                       │
│     • Dasar untuk belajar programming                                │
│                                                                         │
│  4. KEUNTUNGAN                                                         │
│     • Sistematis dan terstruktur                                     │
│     • Scalable dan repeatable                                        │
│     • Dapat diotomasi                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Identifikasi Pilar

```
SOAL:

Untuk setiap masalah berikut, identifikasi bagaimana Anda akan 
menerapkan keempat pilar CT:

1. Anda ingin membuat aplikasi to-do list sederhana.
   - Dekomposisi: ?
   - Pattern Recognition: ?
   - Abstraksi: ?
   - Algoritma: ?

2. Anda diminta menghitung nilai rata-rata ujian 100 mahasiswa.
   - Dekomposisi: ?
   - Pattern Recognition: ?
   - Abstraksi: ?
   - Algoritma: ?

3. Anda ingin menemukan rute tercepat dari rumah ke kampus.
   - Dekomposisi: ?
   - Pattern Recognition: ?
   - Abstraksi: ?
   - Algoritma: ?
```

### Latihan 2: Pattern Recognition

```
SOAL:

Temukan pola dari deret berikut:

1. 3, 6, 9, 12, 15, ?
2. 1, 4, 9, 16, 25, ?
3. 2, 3, 5, 7, 11, 13, ?
4. A, C, E, G, I, ?
5. MON, TUE, WED, THU, ?
```

---

## 11. Referensi

1. Wing, Jeannette M. "Computational Thinking." *Communications of the ACM*, 2006.
2. Google for Education. *Computational Thinking for Educators*.
3. BBC Bitesize. Introduction to Computational Thinking.
4. Code.org. *What is Computational Thinking?*

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas lebih dalam tentang:

**Dekomposisi Masalah**
- Teknik dekomposisi
- Top-down vs Bottom-up
- Modularisasi
- Studi kasus dekomposisi
