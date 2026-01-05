# Pengantar Rekayasa Perangkat Lunak
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Fundamental
**Keywords:** software engineering, rekayasa perangkat lunak, software crisis, software process, software quality

---

## 1. Pendahuluan

```
REKAYASA PERANGKAT LUNAK (SOFTWARE ENGINEERING)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU REKAYASA PERANGKAT LUNAK?                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Penerapan pendekatan yang SISTEMATIS, DISIPLIN, dan          │   │
│  │   TERUKUR dalam pengembangan, pengoperasian, dan pemeliharaan  │   │
│  │   perangkat lunak"                                              │   │
│  │                                                                  │   │
│  │                              - IEEE Definition                  │   │
│  │                                                                  │   │
│  │  ┌───────────┐                                                  │   │
│  │  │Requirements│                                                 │   │
│  │  └─────┬─────┘                                                  │   │
│  │        ▼                                                        │   │
│  │  ┌───────────┐     ┌───────────┐     ┌───────────┐             │   │
│  │  │  Design   │────▶│   Code    │────▶│   Test    │             │   │
│  │  └───────────┘     └───────────┘     └───────────┘             │   │
│  │                                              ▼                  │   │
│  │                                        ┌───────────┐           │   │
│  │                                        │  Deploy   │           │   │
│  │                                        └───────────┘           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA PERLU REKAYASA?                                                │
│  • Software semakin kompleks dan critical                             │
│  • Proyek software sering gagal atau terlambat                        │
│  • Kualitas dan maintainability penting                               │
│  • Perlu pendekatan engineering yang sistematis                       │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami definisi dan karakteristik software                       │
│  • Mengenal sejarah dan software crisis                               │
│  • Memahami prinsip-prinsip rekayasa perangkat lunak                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Definisi Perangkat Lunak

```
DEFINISI PERANGKAT LUNAK (SOFTWARE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SOFTWARE?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Software terdiri dari:                                         │   │
│  │                                                                  │   │
│  │  1. PROGRAM (Instructions)                                      │   │
│  │     Kumpulan instruksi yang menghasilkan fungsi yang diinginkan│   │
│  │                                                                  │   │
│  │  2. DATA STRUCTURES                                             │   │
│  │     Struktur data yang memungkinkan program manipulasi informasi│   │
│  │                                                                  │   │
│  │  3. DOCUMENTATION                                               │   │
│  │     Dokumen yang menjelaskan operasi dan penggunaan program    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOFTWARE vs HARDWARE:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek         │  Software           │  Hardware              │    │
│  │────────────────┼─────────────────────┼────────────────────────│    │
│  │  Wujud         │  Tidak terlihat     │  Fisik, terlihat       │    │
│  │  Produksi      │  Dikembangkan       │  Dipabrikasi           │    │
│  │  Wear-out      │  Tidak aus          │  Aus seiring waktu     │    │
│  │  Perubahan     │  Mudah diubah       │  Sulit diubah          │    │
│  │  Duplikasi     │  Mudah, murah       │  Perlu biaya produksi  │    │
│  │  Komponen      │  Jarang standard    │  Banyak komponen std   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  KARAKTERISTIK SOFTWARE:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Intangible: tidak bisa dilihat/diraba                       │   │
│  │  • Developed, not manufactured: dikembangkan, tidak diproduksi │   │
│  │  • Doesn't wear out: tidak rusak karena pemakaian             │   │
│  │  • Highly complex: sangat kompleks                             │   │
│  │  • Evolving: terus berkembang                                  │   │
│  │  • Difficult to estimate: sulit diperkirakan                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Tipe-tipe Software

```
TIPE-TIPE SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KLASIFIKASI BERDASARKAN FUNGSI:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SYSTEM SOFTWARE                                             │   │
│  │     • Operating Systems (Windows, Linux, macOS)                │   │
│  │     • Device Drivers                                            │   │
│  │     • Utilities (antivirus, backup)                            │   │
│  │     • Compilers, Interpreters                                  │   │
│  │                                                                  │   │
│  │  2. APPLICATION SOFTWARE                                        │   │
│  │     • Word processors, Spreadsheets                            │   │
│  │     • Web browsers, Email clients                              │   │
│  │     • Games, Graphics software                                 │   │
│  │                                                                  │   │
│  │  3. ENGINEERING/SCIENTIFIC SOFTWARE                             │   │
│  │     • CAD/CAM, Simulation                                      │   │
│  │     • Data analysis tools                                      │   │
│  │                                                                  │   │
│  │  4. EMBEDDED SOFTWARE                                           │   │
│  │     • Firmware di perangkat (router, TV, mobil)               │   │
│  │     • IoT devices                                              │   │
│  │                                                                  │   │
│  │  5. WEB APPLICATIONS                                            │   │
│  │     • E-commerce, Social media                                 │   │
│  │     • Online banking, Cloud services                           │   │
│  │                                                                  │   │
│  │  6. MOBILE APPLICATIONS                                         │   │
│  │     • Android apps, iOS apps                                   │   │
│  │     • Cross-platform apps                                      │   │
│  │                                                                  │   │
│  │  7. AI/DATA SCIENCE SOFTWARE                                    │   │
│  │     • Machine learning systems                                 │   │
│  │     • Analytics platforms                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KLASIFIKASI BERDASARKAN PENGEMBANGAN:                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • BESPOKE (Custom): dibuat khusus untuk client tertentu      │   │
│  │  • GENERIC (Off-the-shelf): dijual ke pasar umum              │   │
│  │  • OPEN SOURCE: kode terbuka, gratis                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Software Crisis

```
SOFTWARE CRISIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SOFTWARE CRISIS?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Istilah yang muncul di NATO Conference 1968                   │   │
│  │  Menggambarkan masalah serius dalam pengembangan software:     │   │
│  │                                                                  │   │
│  │  • Proyek melebihi anggaran (Over Budget)                     │   │
│  │  • Proyek terlambat (Over Time)                               │   │
│  │  • Software tidak sesuai kebutuhan                            │   │
│  │  • Kualitas rendah (banyak bug)                               │   │
│  │  • Sulit dipelihara                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KASUS KEGAGALAN SOFTWARE:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. THERAC-25 (1985-1987)                                      │   │
│  │     • Mesin radioterapi yang membunuh 6 pasien                │   │
│  │     • Bug pada software kontrol dosis radiasi                 │   │
│  │                                                                  │   │
│  │  2. ARIANE 5 (1996)                                             │   │
│  │     • Roket meledak 40 detik setelah peluncuran               │   │
│  │     • Overflow error pada konversi data                       │   │
│  │     • Kerugian: $370 juta                                     │   │
│  │                                                                  │   │
│  │  3. KNIGHT CAPITAL (2012)                                       │   │
│  │     • Bug pada trading software                               │   │
│  │     • Kerugian: $440 juta dalam 45 menit                      │   │
│  │                                                                  │   │
│  │  4. HEALTHCARE.GOV (2013)                                       │   │
│  │     • Website tidak bisa menangani beban                      │   │
│  │     • Biaya perbaikan: ratusan juta dollar                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENYEBAB SOFTWARE CRISIS:                                              │
│  • Kompleksitas software yang terus meningkat                         │
│  • Kurangnya pemahaman kebutuhan user                                 │
│  • Tidak ada standar dan metode yang jelas                            │
│  • Manajemen proyek yang buruk                                        │
│  • Kurangnya dokumentasi                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Lahirnya Rekayasa Perangkat Lunak

```
SEJARAH REKAYASA PERANGKAT LUNAK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIMELINE:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1950s - AWAL PEMROGRAMAN                                       │   │
│  │  • Assembly language                                            │   │
│  │  • Program kecil, satu programmer                              │   │
│  │                                                                  │   │
│  │  1960s - MUNCULNYA MASALAH                                      │   │
│  │  • Software semakin besar dan kompleks                         │   │
│  │  • Proyek banyak yang gagal                                    │   │
│  │                                                                  │   │
│  │  1968 - NATO CONFERENCE                                         │   │
│  │  • Istilah "Software Engineering" diperkenalkan               │   │
│  │  • Software Crisis diakui secara formal                       │   │
│  │                                                                  │   │
│  │  1970s - STRUCTURED PROGRAMMING                                 │   │
│  │  • Waterfall model (Royce)                                     │   │
│  │  • Structured programming (Dijkstra)                          │   │
│  │                                                                  │   │
│  │  1980s - OBJECT-ORIENTED                                        │   │
│  │  • OOP menjadi mainstream                                      │   │
│  │  • CASE tools berkembang                                       │   │
│  │                                                                  │   │
│  │  1990s - INTERNET ERA                                           │   │
│  │  • Web applications                                            │   │
│  │  • Open source movement                                        │   │
│  │                                                                  │   │
│  │  2000s - AGILE REVOLUTION                                       │   │
│  │  • Agile Manifesto (2001)                                      │   │
│  │  • Scrum, XP, Kanban                                           │   │
│  │                                                                  │   │
│  │  2010s-NOW - DEVOPS & CLOUD                                     │   │
│  │  • Continuous Integration/Deployment                          │   │
│  │  • Microservices, Containers                                  │   │
│  │  • AI-assisted development                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Prinsip Rekayasa Perangkat Lunak

```
PRINSIP-PRINSIP REKAYASA PERANGKAT LUNAK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP FUNDAMENTAL:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ABSTRACTION (Abstraksi)                                    │   │
│  │     Menyederhanakan kompleksitas dengan fokus pada aspek      │   │
│  │     penting dan menyembunyikan detail                         │   │
│  │                                                                  │   │
│  │  2. MODULARITY (Modularitas)                                   │   │
│  │     Software dibagi menjadi modul-modul yang terpisah         │   │
│  │     dan dapat dikelola secara independen                      │   │
│  │                                                                  │   │
│  │  3. ENCAPSULATION (Enkapsulasi)                                │   │
│  │     Menyembunyikan implementasi internal dan hanya            │   │
│  │     mengekspos interface yang diperlukan                      │   │
│  │                                                                  │   │
│  │  4. SEPARATION OF CONCERNS (Pemisahan Kepentingan)            │   │
│  │     Memisahkan aspek-aspek berbeda dari software              │   │
│  │     (UI, logic, data)                                         │   │
│  │                                                                  │   │
│  │  5. INFORMATION HIDING                                         │   │
│  │     Menyembunyikan informasi yang tidak perlu diketahui       │   │
│  │     oleh modul lain                                           │   │
│  │                                                                  │   │
│  │  6. REUSABILITY (Dapat Digunakan Ulang)                       │   │
│  │     Komponen dapat digunakan kembali di proyek lain           │   │
│  │                                                                  │   │
│  │  7. MAINTAINABILITY (Dapat Dipelihara)                        │   │
│  │     Software mudah diperbaiki dan diperbarui                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRINSIP ENGINEERING:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • RIGOR & FORMALITY: Menggunakan pendekatan yang ketat       │   │
│  │  • ANTICIPATION OF CHANGE: Mengantisipasi perubahan           │   │
│  │  • INCREMENTALITY: Pengembangan bertahap                      │   │
│  │  • GENERALITY: Solusi umum yang bisa diterapkan luas         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Kualitas Software

```
SOFTWARE QUALITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATRIBUT KUALITAS SOFTWARE (ISO/IEC 25010):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FUNCTIONALITY (Fungsionalitas)                              │   │
│  │     • Apakah software melakukan apa yang seharusnya?          │   │
│  │     • Completeness, Correctness, Appropriateness              │   │
│  │                                                                  │   │
│  │  2. RELIABILITY (Keandalan)                                     │   │
│  │     • Seberapa sering software gagal?                         │   │
│  │     • Maturity, Fault tolerance, Recoverability               │   │
│  │                                                                  │   │
│  │  3. USABILITY (Kegunaan)                                        │   │
│  │     • Seberapa mudah software digunakan?                      │   │
│  │     • Learnability, Operability, User interface aesthetics   │   │
│  │                                                                  │   │
│  │  4. EFFICIENCY (Efisiensi)                                      │   │
│  │     • Seberapa efisien penggunaan resource?                   │   │
│  │     • Time behavior, Resource utilization                     │   │
│  │                                                                  │   │
│  │  5. MAINTAINABILITY (Pemeliharaan)                              │   │
│  │     • Seberapa mudah software diperbaiki/diubah?              │   │
│  │     • Modularity, Reusability, Modifiability, Testability    │   │
│  │                                                                  │   │
│  │  6. PORTABILITY (Portabilitas)                                  │   │
│  │     • Seberapa mudah dipindah ke environment lain?            │   │
│  │     • Adaptability, Installability, Replaceability           │   │
│  │                                                                  │   │
│  │  7. SECURITY (Keamanan)                                         │   │
│  │     • Seberapa aman dari ancaman?                             │   │
│  │     • Confidentiality, Integrity, Non-repudiation             │   │
│  │                                                                  │   │
│  │  8. COMPATIBILITY (Kompatibilitas)                              │   │
│  │     • Seberapa baik berinteraksi dengan sistem lain?          │   │
│  │     • Interoperability, Co-existence                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Stakeholder dalam RPL

```
STAKEHOLDER DALAM PROYEK SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SIAPA SAJA YANG TERLIBAT?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌─────────────┐                              │   │
│  │                    │   SPONSOR   │                              │   │
│  │                    │   (Client)  │                              │   │
│  │                    └──────┬──────┘                              │   │
│  │                           │                                      │   │
│  │         ┌─────────────────┼─────────────────┐                   │   │
│  │         ▼                 ▼                 ▼                   │   │
│  │   ┌──────────┐      ┌──────────┐      ┌──────────┐             │   │
│  │   │  Project │      │   End    │      │ Business │             │   │
│  │   │  Manager │      │  Users   │      │ Analyst  │             │   │
│  │   └────┬─────┘      └──────────┘      └──────────┘             │   │
│  │        │                                                        │   │
│  │        ▼                                                        │   │
│  │   ┌──────────────────────────────────────────────────┐         │   │
│  │   │              DEVELOPMENT TEAM                    │         │   │
│  │   │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐   │         │   │
│  │   │  │Analyst │ │Designer│ │Developer│ │ Tester │   │         │   │
│  │   │  └────────┘ └────────┘ └────────┘ └────────┘   │         │   │
│  │   └──────────────────────────────────────────────────┘         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERAN UTAMA:                                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Role             │  Responsibility                           │    │
│  │───────────────────┼───────────────────────────────────────────│    │
│  │  Project Manager  │  Mengelola proyek, timeline, resources    │    │
│  │  Business Analyst │  Menganalisis kebutuhan bisnis            │    │
│  │  System Analyst   │  Menganalisis kebutuhan teknis            │    │
│  │  Architect        │  Mendesain arsitektur sistem              │    │
│  │  Developer        │  Menulis kode program                      │    │
│  │  Tester/QA        │  Menguji kualitas software                │    │
│  │  DBA              │  Mengelola database                        │    │
│  │  DevOps           │  Mengelola deployment dan operasi          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Etika dalam Rekayasa Perangkat Lunak

```
ETIKA PROFESIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ACM/IEEE CODE OF ETHICS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PUBLIC                                                      │   │
│  │     Bertindak demi kepentingan publik                         │   │
│  │                                                                  │   │
│  │  2. CLIENT AND EMPLOYER                                         │   │
│  │     Bertindak demi kepentingan terbaik client dan employer    │   │
│  │                                                                  │   │
│  │  3. PRODUCT                                                     │   │
│  │     Menghasilkan produk berkualitas tinggi                    │   │
│  │                                                                  │   │
│  │  4. JUDGMENT                                                    │   │
│  │     Menjaga integritas dan independensi penilaian profesional │   │
│  │                                                                  │   │
│  │  5. MANAGEMENT                                                  │   │
│  │     Menerapkan pendekatan etis dalam manajemen                │   │
│  │                                                                  │   │
│  │  6. PROFESSION                                                  │   │
│  │     Meningkatkan integritas dan reputasi profesi              │   │
│  │                                                                  │   │
│  │  7. COLLEAGUES                                                  │   │
│  │     Fair dan supportive terhadap kolega                       │   │
│  │                                                                  │   │
│  │  8. SELF                                                        │   │
│  │     Terus belajar dan mengembangkan diri                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ISU ETIKA MODERN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Privacy & Data Protection                                   │   │
│  │  • AI Bias dan Fairness                                        │   │
│  │  • Accessibility untuk semua user                             │   │
│  │  • Environmental impact (green computing)                     │   │
│  │  • Intellectual property & open source                        │   │
│  │  • Cybersecurity responsibilities                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REKAYASA PERANGKAT LUNAK:                                              │
│  • Pendekatan sistematis, disiplin, terukur untuk pengembangan SW     │
│  • Lahir dari software crisis tahun 1960an                            │
│  • Bertujuan menghasilkan software berkualitas                        │
│                                                                         │
│  SOFTWARE:                                                              │
│  • Program + Data Structures + Documentation                          │
│  • Intangible, developed (not manufactured), doesn't wear out         │
│  • Tipe: system, application, embedded, web, mobile, AI              │
│                                                                         │
│  SOFTWARE CRISIS:                                                       │
│  • Over budget, over time, low quality                                │
│  • Contoh: Therac-25, Ariane 5, Knight Capital                       │
│                                                                         │
│  PRINSIP RPL:                                                           │
│  • Abstraction, Modularity, Encapsulation                             │
│  • Separation of Concerns, Information Hiding                         │
│  • Reusability, Maintainability                                       │
│                                                                         │
│  KUALITAS SOFTWARE (ISO 25010):                                         │
│  • Functionality, Reliability, Usability                              │
│  • Efficiency, Maintainability, Portability                           │
│  • Security, Compatibility                                            │
│                                                                         │
│  STAKEHOLDER:                                                           │
│  • Client, End Users, Project Manager                                 │
│  • Analyst, Designer, Developer, Tester                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan definisi Rekayasa Perangkat Lunak menurut IEEE!

2. Sebutkan 3 perbedaan utama antara software dan hardware!

3. Apa yang dimaksud dengan software crisis? Berikan 2 contoh kasus!

4. Jelaskan 4 prinsip dasar dalam rekayasa perangkat lunak!

5. Sebutkan dan jelaskan 5 atribut kualitas software menurut ISO 25010!

6. Identifikasi stakeholder yang terlibat dalam proyek pengembangan
   sistem informasi akademik untuk universitas!

7. Mengapa etika penting dalam profesi software engineer?
```

---

## 12. Referensi

1. Pressman, R.S. - Software Engineering: A Practitioner's Approach
2. Sommerville, I. - Software Engineering
3. IEEE Standard Glossary of Software Engineering Terminology
4. ACM/IEEE Code of Ethics for Software Engineers

---

## 13. Topik Selanjutnya

**Software Development Life Cycle**
- Model-model SDLC
- Waterfall Model
- Iterative dan Incremental Model
- Spiral Model
