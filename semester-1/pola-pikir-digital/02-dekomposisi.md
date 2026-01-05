# Dekomposisi Masalah
**Persona:** Dr. Andi Wijaya, S.Kom., M.Cs.
**Mata Kuliah:** Pola Pikir Digital
**Kode:** 01151
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** dekomposisi, problem decomposition, top-down, bottom-up, modularisasi, divide and conquer

---

## 1. Pendahuluan

```
DEKOMPOSISI MASALAH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dekomposisi adalah pilar pertama dan fundamental dari Computational   │
│  Thinking. Ini adalah proses memecah masalah kompleks menjadi          │
│  bagian-bagian yang lebih kecil dan mudah dikelola.                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "The art of programming is the skill of controlling complexity."      │
│                                              - Marijn Haverbeke        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA DEKOMPOSISI PENTING?                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Masalah besar terasa overwhelming                             │   │
│  │ • Otak manusia punya keterbatasan working memory               │   │
│  │ • Bagian kecil lebih mudah dipahami dan diselesaikan           │   │
│  │ • Memungkinkan pembagian kerja tim                              │   │
│  │ • Debugging lebih mudah pada komponen kecil                     │   │
│  │ • Komponen dapat digunakan ulang (reusable)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Dekomposisi

### 2.1 Definisi dan Prinsip

```
PRINSIP DEKOMPOSISI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Dekomposisi adalah teknik memecah masalah atau sistem yang kompleks   │
│  menjadi bagian-bagian yang lebih kecil (sub-problems atau             │
│  sub-components) yang lebih mudah dipahami, dikembangkan, dan          │
│  diselesaikan secara terpisah.                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRINSIP UTAMA:                                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ 1. SEPARATION OF CONCERNS                                       │   │
│  │    • Setiap bagian menangani satu aspek tertentu               │   │
│  │    • Mengurangi kompleksitas kognitif                           │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 2. SINGLE RESPONSIBILITY                                        │   │
│  │    • Satu komponen = satu tanggung jawab                       │   │
│  │    • Mudah dimodifikasi tanpa mempengaruhi yang lain           │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 3. LOOSE COUPLING                                                │   │
│  │    • Ketergantungan antar bagian minimal                        │   │
│  │    • Perubahan di satu bagian tidak merusak bagian lain        │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │ 4. HIGH COHESION                                                 │   │
│  │    • Elemen dalam satu bagian sangat terkait                   │   │
│  │    • Membentuk unit yang logis dan fokus                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Kriteria Dekomposisi yang Baik

| Kriteria | Deskripsi | Contoh |
|----------|-----------|--------|
| **Completeness** | Semua bagian jika digabung = masalah utuh | Semua halaman website tercover |
| **Non-overlapping** | Tidak ada duplikasi antar bagian | Tidak ada 2 modul login |
| **Manageable Size** | Setiap bagian cukup kecil untuk dikerjakan | Max 200-300 baris per fungsi |
| **Independent** | Bagian dapat dikerjakan secara terpisah | Frontend bisa jalan tanpa backend |
| **Testable** | Setiap bagian dapat diuji secara individual | Unit test per komponen |

---

## 3. Pendekatan Top-Down

### 3.1 Konsep Top-Down

```
TOP-DOWN APPROACH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Top-Down adalah pendekatan yang memulai dari gambaran besar (high     │
│  level) kemudian secara bertahap dipecah menjadi bagian yang lebih    │
│  detail sampai ke level paling rendah.                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ILUSTRASI TOP-DOWN:                                                   │
│                                                                         │
│                       ┌───────────────────────┐                        │
│                       │   SISTEM LENGKAP      │   Level 0              │
│                       │   (High Level)        │   (General)            │
│                       └───────────┬───────────┘                        │
│                                   │                                     │
│              ┌────────────────────┼────────────────────┐               │
│              │                    │                    │               │
│              ▼                    ▼                    ▼               │
│        ┌──────────┐        ┌──────────┐        ┌──────────┐           │
│        │ Modul A  │        │ Modul B  │        │ Modul C  │  Level 1  │
│        └────┬─────┘        └────┬─────┘        └────┬─────┘           │
│             │                   │                   │                  │
│        ┌────┴────┐         ┌────┴────┐         ┌────┴────┐            │
│        │         │         │         │         │         │            │
│        ▼         ▼         ▼         ▼         ▼         ▼            │
│     ┌────┐   ┌────┐     ┌────┐   ┌────┐     ┌────┐   ┌────┐          │
│     │ A1 │   │ A2 │     │ B1 │   │ B2 │     │ C1 │   │ C2 │ Level 2  │
│     └────┘   └────┘     └────┘   └────┘     └────┘   └────┘(Detail)  │
│                                                                         │
│  LANGKAH TOP-DOWN:                                                     │
│  1. Identifikasi tujuan utama                                         │
│  2. Pecah menjadi sub-tujuan                                          │
│  3. Pecah lagi sampai cukup detail untuk dikerjakan                   │
│  4. Kerjakan dari level terbawah                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Top-Down: Aplikasi E-Commerce

```
STUDI KASUS: APLIKASI E-COMMERCE (TOP-DOWN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LEVEL 0: Aplikasi E-Commerce                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LEVEL 1: Modul Utama                                                  │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐  │ │
│  │ │  User   │ │ Product │ │   Cart  │ │ Payment │ │   Admin     │  │ │
│  │ │ Module  │ │ Module  │ │  Module │ │ Module  │ │   Panel     │  │ │
│  │ └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────────┘  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  LEVEL 2: Sub-Modul (contoh User Module)                               │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │         ┌────────────────────────────────────────────────┐        │ │
│  │         │              USER MODULE                       │        │ │
│  │         └──────────────────────┬─────────────────────────┘        │ │
│  │                                │                                   │ │
│  │     ┌──────────┬───────────────┼───────────────┬──────────┐       │ │
│  │     │          │               │               │          │       │ │
│  │     ▼          ▼               ▼               ▼          ▼       │ │
│  │ ┌────────┐ ┌────────┐   ┌──────────┐   ┌─────────┐ ┌────────┐    │ │
│  │ │Register│ │ Login  │   │ Profile  │   │Password │ │ Logout │    │ │
│  │ └────────┘ └────────┘   │Management│   │ Reset   │ └────────┘    │ │
│  │                         └──────────┘   └─────────┘               │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  LEVEL 3: Detail Fungsi (contoh Login)                                 │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │         ┌────────────────────────────────────────────────┐        │ │
│  │         │                  LOGIN                         │        │ │
│  │         └──────────────────────┬─────────────────────────┘        │ │
│  │                                │                                   │ │
│  │     ┌──────────┬───────────────┼───────────────┬──────────┐       │ │
│  │     │          │               │               │          │       │ │
│  │     ▼          ▼               ▼               ▼          ▼       │ │
│  │ ┌────────┐ ┌────────┐   ┌──────────┐   ┌─────────┐ ┌────────┐    │ │
│  │ │Validate│ │ Check  │   │ Create   │   │  Store  │ │Redirect│    │ │
│  │ │ Input  │ │Password│   │ Session  │   │  Token  │ │ to Home│    │ │
│  │ └────────┘ └────────┘   └──────────┘   └─────────┘ └────────┘    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Keuntungan Top-Down

| Keuntungan | Penjelasan |
|------------|------------|
| **Systematic** | Pendekatan terstruktur dan terorganisir |
| **Clear Overview** | Gambaran jelas dari awal tentang sistem keseluruhan |
| **Easy Planning** | Mudah merencanakan timeline dan alokasi sumber daya |
| **Early Integration** | Integrasi sudah dipikirkan dari awal |
| **Good Documentation** | Memudahkan pembuatan dokumentasi |

---

## 4. Pendekatan Bottom-Up

### 4.1 Konsep Bottom-Up

```
BOTTOM-UP APPROACH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Bottom-Up adalah pendekatan yang memulai dari komponen-komponen      │
│  kecil yang detail, kemudian menggabungkan dan mengintegrasikan       │
│  mereka menjadi sistem yang lebih besar.                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ILUSTRASI BOTTOM-UP:                                                  │
│                                                                         │
│     ┌────┐   ┌────┐     ┌────┐   ┌────┐     ┌────┐   ┌────┐           │
│     │ A1 │   │ A2 │     │ B1 │   │ B2 │     │ C1 │   │ C2 │  Level 2  │
│     └──┬─┘   └──┬─┘     └──┬─┘   └──┬─┘     └──┬─┘   └──┬─┘ (Detail)  │
│        │        │          │        │          │        │             │
│        └───┬────┘          └───┬────┘          └───┬────┘             │
│            │                   │                   │                   │
│            ▼                   ▼                   ▼                   │
│        ┌──────────┐      ┌──────────┐        ┌──────────┐            │
│        │ Modul A  │      │ Modul B  │        │ Modul C  │  Level 1   │
│        └────┬─────┘      └────┬─────┘        └────┬─────┘            │
│             │                 │                   │                   │
│             └─────────────────┼───────────────────┘                   │
│                               │                                        │
│                               ▼                                        │
│                       ┌───────────────────────┐                        │
│                       │   SISTEM LENGKAP      │   Level 0              │
│                       │   (High Level)        │   (General)            │
│                       └───────────────────────┘                        │
│                                                                         │
│  LANGKAH BOTTOM-UP:                                                    │
│  1. Identifikasi komponen terkecil yang dibutuhkan                    │
│  2. Bangun dan uji setiap komponen kecil                              │
│  3. Gabungkan komponen kecil menjadi modul lebih besar                │
│  4. Lanjutkan sampai sistem lengkap terbentuk                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Bottom-Up: Library Utility

```
STUDI KASUS: MEMBANGUN LIBRARY UTILITY (BOTTOM-UP)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LEVEL 3: Fungsi Dasar (Building Blocks)                               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      HELPER FUNCTIONS                            │   │
│  │                                                                  │   │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐        │   │
│  │  │ isValidEmail()│  │ formatDate()  │  │ sanitizeInput()│       │   │
│  │  └───────────────┘  └───────────────┘  └───────────────┘        │   │
│  │                                                                  │   │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐        │   │
│  │  │ hashPassword()│  │ generateID()  │  │ parseJSON()   │        │   │
│  │  └───────────────┘  └───────────────┘  └───────────────┘        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                      │                                  │
│                                      ▼  (Kombinasi)                    │
│                                                                         │
│  LEVEL 2: Utility Modules                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────┐   ┌─────────────────┐   ┌───────────────┐  │   │
│  │  │ Validation      │   │ Formatter       │   │ Security      │  │   │
│  │  │ Module          │   │ Module          │   │ Module        │  │   │
│  │  │                 │   │                 │   │               │  │   │
│  │  │ • isValidEmail  │   │ • formatDate    │   │ • hashPassword│  │   │
│  │  │ • isValidPhone  │   │ • formatCurrency│   │ • sanitize    │  │   │
│  │  │ • isValidName   │   │ • formatNumber  │   │ • generateID  │  │   │
│  │  └─────────────────┘   └─────────────────┘   └───────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                      │                                  │
│                                      ▼  (Integrasi)                    │
│                                                                         │
│  LEVEL 1: Utility Package                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     @mycompany/utils                             │   │
│  │                                                                  │   │
│  │  import { Validation, Formatter, Security } from './modules'    │   │
│  │  export default { Validation, Formatter, Security }             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Keuntungan Bottom-Up

| Keuntungan | Penjelasan |
|------------|------------|
| **Early Testing** | Komponen kecil dapat di-test lebih awal |
| **Reusability** | Komponen dapat digunakan di project lain |
| **Concrete Results** | Progress terlihat dari awal (sudah ada yang jadi) |
| **Exploratory** | Cocok untuk project eksploratif yang belum jelas scope-nya |
| **Low Coupling** | Komponen cenderung lebih independen |

---

## 5. Perbandingan Top-Down vs Bottom-Up

### 5.1 Tabel Perbandingan

```
TOP-DOWN vs BOTTOM-UP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────┬─────────────────────────────────────┐ │
│  │         TOP-DOWN            │            BOTTOM-UP                │ │
│  ├─────────────────────────────┼─────────────────────────────────────┤ │
│  │ Mulai dari masalah besar   │ Mulai dari komponen kecil           │ │
│  ├─────────────────────────────┼─────────────────────────────────────┤ │
│  │ Fokus pada desain dulu     │ Fokus pada implementasi dulu        │ │
│  ├─────────────────────────────┼─────────────────────────────────────┤ │
│  │ Testing di akhir           │ Testing dari awal                    │ │
│  ├─────────────────────────────┼─────────────────────────────────────┤ │
│  │ Resiko integrasi rendah    │ Resiko integrasi lebih tinggi       │ │
│  ├─────────────────────────────┼─────────────────────────────────────┤ │
│  │ Requirements harus jelas   │ Requirements bisa berkembang        │ │
│  ├─────────────────────────────┼─────────────────────────────────────┤ │
│  │ Waterfall-like             │ Agile-like                           │ │
│  └─────────────────────────────┴─────────────────────────────────────┘ │
│                                                                         │
│  KAPAN MENGGUNAKAN?                                                    │
│                                                                         │
│  TOP-DOWN:                         BOTTOM-UP:                          │
│  • Project besar dengan scope      • Exploratory project               │
│    yang jelas                      • Building reusable libraries       │
│  • Tim besar yang butuh            • Prototyping/POC                  │
│    koordinasi baik                 • Refactoring legacy code           │
│  • Sistem kritis yang butuh        • Ketika requirements belum        │
│    desain matang                     lengkap                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Hybrid Approach

| Pendekatan | Deskripsi |
|------------|-----------|
| **Meet in the Middle** | Top-down untuk arsitektur, bottom-up untuk implementasi |
| **Sandwich Method** | Kerjakan top level dan bottom level paralel, bertemu di tengah |
| **Iterative** | Gunakan top-down untuk planning, bottom-up untuk each iteration |

---

## 6. Modularisasi

### 6.1 Konsep Modularisasi

```
MODULARISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Modularisasi adalah praktik membagi sistem menjadi modul-modul       │
│  terpisah yang memiliki interface yang terdefinisi dengan baik.        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK MODUL YANG BAIK:                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. COHESION (Keterkaitan Internal)                             │   │
│  │     ┌─────────────────────────────────────────────────────────┐ │   │
│  │     │  HIGH COHESION (BAIK)     LOW COHESION (BURUK)          │ │   │
│  │     │  ┌───────────────────┐   ┌───────────────────┐          │ │   │
│  │     │  │ UserAuth Module   │   │ MixedUtils Module │          │ │   │
│  │     │  │ • login()         │   │ • login()         │          │ │   │
│  │     │  │ • logout()        │   │ • formatDate()    │          │ │   │
│  │     │  │ • register()      │   │ • calculateTax()  │          │ │   │
│  │     │  │ • resetPassword() │   │ • sendEmail()     │          │ │   │
│  │     │  │ (Semua terkait!)  │   │ (Tidak terkait!)  │          │ │   │
│  │     │  └───────────────────┘   └───────────────────┘          │ │   │
│  │     └─────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. COUPLING (Ketergantungan External)                          │   │
│  │     ┌─────────────────────────────────────────────────────────┐ │   │
│  │     │  LOW COUPLING (BAIK)      HIGH COUPLING (BURUK)         │ │   │
│  │     │                                                          │ │   │
│  │     │  [A]──API──[B]            [A]────┬────[B]                │ │   │
│  │     │    ↓                          ┌──┴──┐                    │ │   │
│  │     │   [C]                         [C]  [D]                   │ │   │
│  │     │                                  ↘ ↙                     │ │   │
│  │     │  (Minimal koneksi)               [E]                     │ │   │
│  │     │                             (Terlalu banyak koneksi)    │ │   │
│  │     └─────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Modularisasi: Aplikasi Todo

```
STUDI KASUS: MODULARISASI APLIKASI TODO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR MODUL:                                                       │
│                                                                         │
│  todo-app/                                                              │
│  │                                                                      │
│  ├── modules/                                                          │
│  │   ├── auth/              # Authentication Module                    │
│  │   │   ├── login.js                                                  │
│  │   │   ├── register.js                                               │
│  │   │   └── index.js       # Module API                               │
│  │   │                                                                  │
│  │   ├── tasks/             # Task Management Module                   │
│  │   │   ├── create.js                                                 │
│  │   │   ├── update.js                                                 │
│  │   │   ├── delete.js                                                 │
│  │   │   ├── list.js                                                   │
│  │   │   └── index.js                                                  │
│  │   │                                                                  │
│  │   ├── notifications/     # Notification Module                      │
│  │   │   ├── email.js                                                  │
│  │   │   ├── push.js                                                   │
│  │   │   └── index.js                                                  │
│  │   │                                                                  │
│  │   └── storage/           # Storage Module                           │
│  │       ├── local.js                                                  │
│  │       ├── cloud.js                                                  │
│  │       └── index.js                                                  │
│  │                                                                      │
│  └── main.js                # App Entry Point                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HUBUNGAN ANTAR MODUL:                                                 │
│                                                                         │
│        ┌─────────┐                                                     │
│        │  main   │                                                     │
│        └────┬────┘                                                     │
│             │                                                           │
│    ┌────────┼────────┬────────────┐                                    │
│    │        │        │            │                                    │
│    ▼        ▼        ▼            ▼                                    │
│ ┌──────┐ ┌──────┐ ┌───────────┐ ┌─────────┐                           │
│ │ Auth │ │Tasks │ │Notification│ │ Storage │                          │
│ └──────┘ └──┬───┘ └───────────┘ └────┬────┘                           │
│             │                        │                                  │
│             └────────────────────────┘                                  │
│              (Tasks menggunakan Storage)                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Module Interface

| Aspek | Best Practice |
|-------|---------------|
| **Public API** | Expose hanya fungsi yang diperlukan |
| **Documentation** | Dokumentasi jelas untuk setiap public function |
| **Versioning** | Gunakan semantic versioning untuk tracking changes |
| **Testing** | Setiap modul punya unit test sendiri |
| **Independence** | Modul harus bisa di-import tanpa side effects |

---

## 7. Divide and Conquer

### 7.1 Konsep Divide and Conquer

```
DIVIDE AND CONQUER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Divide and Conquer adalah strategi pemecahan masalah dengan:          │
│  1. DIVIDE: Membagi masalah menjadi sub-problems yang lebih kecil     │
│  2. CONQUER: Menyelesaikan setiap sub-problem secara rekursif         │
│  3. COMBINE: Menggabungkan solusi sub-problems menjadi solusi akhir   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ILUSTRASI:                                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │   MASALAH BESAR                                                  │   │
│  │   [████████████████████████████████████████]                     │   │
│  │                       │                                          │   │
│  │                       ▼ DIVIDE                                   │   │
│  │                                                                  │   │
│  │   [████████████████████]   [████████████████████]               │   │
│  │           │                         │                            │   │
│  │           ▼                         ▼                            │   │
│  │   [██████████] [██████████]  [██████████] [██████████]          │   │
│  │        │            │              │            │                │   │
│  │        ▼            ▼              ▼            ▼                │   │
│  │      [Sol1]       [Sol2]        [Sol3]       [Sol4] ← CONQUER   │   │
│  │        │            │              │            │                │   │
│  │        └─────┬──────┘              └─────┬──────┘                │   │
│  │              │                           │                       │   │
│  │          [CombinedAB]              [CombinedCD]                  │   │
│  │              │                           │                       │   │
│  │              └───────────┬───────────────┘                       │   │
│  │                          │ COMBINE                               │   │
│  │                          ▼                                       │   │
│  │               [SOLUSI AKHIR]                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Contoh: Merge Sort

```
CONTOH: MERGE SORT (DIVIDE AND CONQUER)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Urutkan array [38, 27, 43, 3, 9, 82, 10]                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIVIDE PHASE:                                                         │
│                                                                         │
│       [38, 27, 43, 3, 9, 82, 10]                                       │
│                    │                                                    │
│        ┌───────────┴───────────┐                                       │
│        │                       │                                       │
│   [38, 27, 43, 3]        [9, 82, 10]                                   │
│        │                       │                                       │
│    ┌───┴───┐               ┌───┴───┐                                   │
│    │       │               │       │                                   │
│ [38,27] [43,3]          [9,82]  [10]                                   │
│    │       │               │       │                                   │
│  ┌─┴─┐   ┌─┴─┐          ┌─┴─┐    │                                    │
│ [38][27][43][3]        [9][82]  [10]                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONQUER & COMBINE PHASE:                                              │
│                                                                         │
│ [38][27][43][3]        [9][82]  [10]                                   │
│  │   │   │   │          │   │     │                                    │
│  └─┬─┘   └─┬─┘          └─┬─┘     │                                    │
│ [27,38] [3,43]          [9,82]  [10]                                   │
│    │       │               │       │                                   │
│    └───┬───┘              └───┬───┘                                    │
│        │                       │                                       │
│  [3, 27, 38, 43]       [9, 10, 82]                                     │
│        │                       │                                       │
│        └───────────┬───────────┘                                       │
│                    │                                                    │
│       [3, 9, 10, 27, 38, 43, 82]  ← SORTED!                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.3 Aplikasi Divide and Conquer

| Masalah | Divide | Conquer | Combine |
|---------|--------|---------|---------|
| **Merge Sort** | Bagi array jadi 2 | Urutkan tiap bagian | Gabung 2 array terurut |
| **Quick Sort** | Partisi berdasar pivot | Urutkan tiap partisi | Gabungkan partisi |
| **Binary Search** | Bagi jadi 2 bagian | Cari di bagian relevan | Kembalikan hasil |
| **Strassen Matrix** | Bagi matrix jadi 4 | Kalikan sub-matrix | Gabung hasil |

---

## 8. Strategi Dekomposisi Praktis

### 8.1 Teknik Identifikasi Komponen

```
STRATEGI IDENTIFIKASI KOMPONEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BY FUNCTIONALITY (Berdasarkan Fungsi)                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  E-Commerce → Auth, Product, Cart, Payment, Shipping            │   │
│  │  Setiap fungsi bisnis menjadi satu komponen                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BY DATA (Berdasarkan Data)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Hospital → Patients, Doctors, Appointments, MedicalRecords     │   │
│  │  Setiap entitas data menjadi satu komponen                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. BY USER ROLE (Berdasarkan Pengguna)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LMS → StudentPortal, TeacherDashboard, AdminPanel              │   │
│  │  Setiap role pengguna punya interface sendiri                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. BY LAYER (Berdasarkan Layer)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Web App → Presentation, Business Logic, Data Access           │   │
│  │  Standar layered architecture                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. BY WORKFLOW STEP (Berdasarkan Alur Kerja)                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Order Processing → Validate → Process → Fulfill → Notify      │   │
│  │  Setiap step dalam workflow menjadi komponen                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Checklist Dekomposisi

| No | Pertanyaan | Tujuan |
|----|------------|--------|
| 1 | Apa fungsi utama sistem? | Identifikasi major components |
| 2 | Data apa yang dikelola? | Identifikasi data entities |
| 3 | Siapa saja penggunanya? | Identifikasi user interfaces |
| 4 | Apa tahapan prosesnya? | Identifikasi workflow steps |
| 5 | Bagian mana yang bisa reuse? | Identifikasi reusable modules |
| 6 | Dependensi apa antar komponen? | Plan integration points |
| 7 | Bagian mana yang kompleks? | Prioritize decomposition |

---

## 9. Studi Kasus Lengkap

### 9.1 Studi Kasus: Sistem Perpustakaan Online

```
STUDI KASUS: PERPUSTAKAAN ONLINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REQUIREMENT:                                                          │
│  Buat sistem perpustakaan online yang memungkinkan:                    │
│  • Anggota mencari dan meminjam buku                                   │
│  • Pustakawan mengelola buku dan transaksi                            │
│  • Admin mengelola sistem dan laporan                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEKOMPOSISI LEVEL 1 (By User Role & Functionality):                   │
│                                                                         │
│        ┌─────────────────────────────────────────────────────────┐     │
│        │            SISTEM PERPUSTAKAAN ONLINE                   │     │
│        └────────────────────────┬────────────────────────────────┘     │
│                                 │                                       │
│    ┌───────────┬────────────────┼────────────────┬───────────┐         │
│    │           │                │                │           │         │
│    ▼           ▼                ▼                ▼           ▼         │
│ ┌──────┐ ┌──────────┐   ┌──────────────┐ ┌──────────┐ ┌──────────┐    │
│ │ Auth │ │ Catalog  │   │ Transaction  │ │ Member   │ │ Reports  │    │
│ │Module│ │ Module   │   │   Module     │ │ Module   │ │ Module   │    │
│ └──────┘ └──────────┘   └──────────────┘ └──────────┘ └──────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEKOMPOSISI LEVEL 2 (Detail per Module):                              │
│                                                                         │
│  AUTH MODULE:                                                          │
│  ├── Login                                                              │
│  ├── Register                                                           │
│  ├── Role Management                                                    │
│  └── Password Reset                                                     │
│                                                                         │
│  CATALOG MODULE:                                                       │
│  ├── Book CRUD                                                          │
│  ├── Category Management                                                │
│  ├── Search                                                             │
│  └── Book Details                                                       │
│                                                                         │
│  TRANSACTION MODULE:                                                   │
│  ├── Borrow Book                                                        │
│  ├── Return Book                                                        │
│  ├── Extend Loan                                                        │
│  └── Fine Calculation                                                   │
│                                                                         │
│  MEMBER MODULE:                                                        │
│  ├── Member Registration                                                │
│  ├── Profile Management                                                 │
│  ├── Loan History                                                       │
│  └── Reservation                                                        │
│                                                                         │
│  REPORTS MODULE:                                                       │
│  ├── Inventory Report                                                   │
│  ├── Transaction Report                                                 │
│  ├── Member Report                                                      │
│  └── Analytics Dashboard                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 9.2 Database Decomposition

```
DATABASE DECOMPOSITION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TABLE: users                      TABLE: books                        │
│  ┌──────────────────────────┐     ┌──────────────────────────┐        │
│  │ id (PK)                  │     │ id (PK)                  │        │
│  │ email                    │     │ isbn                     │        │
│  │ password_hash            │     │ title                    │        │
│  │ role (admin/lib/member)  │     │ author                   │        │
│  │ created_at               │     │ category_id (FK)         │        │
│  └──────────────────────────┘     │ quantity                 │        │
│                                    │ available                │        │
│  TABLE: categories                 └──────────────────────────┘        │
│  ┌──────────────────────────┐                                          │
│  │ id (PK)                  │     TABLE: loans                         │
│  │ name                     │     ┌──────────────────────────┐        │
│  │ description              │     │ id (PK)                  │        │
│  └──────────────────────────┘     │ user_id (FK)             │        │
│                                    │ book_id (FK)             │        │
│  TABLE: reservations               │ borrow_date              │        │
│  ┌──────────────────────────┐     │ due_date                 │        │
│  │ id (PK)                  │     │ return_date              │        │
│  │ user_id (FK)             │     │ fine_amount              │        │
│  │ book_id (FK)             │     └──────────────────────────┘        │
│  │ reserved_date            │                                          │
│  │ status                   │                                          │
│  └──────────────────────────┘                                          │
│                                                                         │
│  RELATIONSHIPS:                                                        │
│  • users 1 --- * loans (satu user bisa punya banyak peminjaman)       │
│  • books 1 --- * loans (satu buku bisa dipinjam berkali-kali)        │
│  • categories 1 --- * books (satu kategori punya banyak buku)         │
│  • users 1 --- * reservations                                          │
│  • books 1 --- * reservations                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Common Pitfalls

### 10.1 Kesalahan Umum dalam Dekomposisi

```
COMMON PITFALLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ❌ OVER-DECOMPOSITION                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Terlalu banyak komponen kecil-kecil                           │   │
│  │ • Overhead integrasi lebih besar dari manfaat                   │   │
│  │ • Sulit memahami gambaran besar                                 │   │
│  │                                                                  │   │
│  │ Contoh: Membuat function terpisah untuk setiap operasi aritme- │   │
│  │ tika (add, subtract) padahal bisa digabung                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ❌ UNDER-DECOMPOSITION                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Komponen masih terlalu besar dan kompleks                     │   │
│  │ • God Object / God Class                                        │   │
│  │ • Sulit di-test dan di-maintain                                 │   │
│  │                                                                  │   │
│  │ Contoh: Satu file 5000 baris yang menangani semua fungsi app   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ❌ WRONG DECOMPOSITION CRITERIA                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Dekomposisi berdasar kriteria yang salah                      │   │
│  │ • High coupling antar komponen                                   │   │
│  │ • Perubahan satu komponen mempengaruhi banyak yang lain        │   │
│  │                                                                  │   │
│  │ Contoh: Memisahkan file berdasar alphabet bukan berdasar      │   │
│  │ fungsi (A-M.js dan N-Z.js)                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ❌ CIRCULAR DEPENDENCIES                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Modul A butuh B, B butuh C, C butuh A                        │   │
│  │ • Sulit di-test secara individual                               │   │
│  │ • Masalah saat build/compile                                    │   │
│  │                                                                  │   │
│  │    ┌────┐     ┌────┐     ┌────┐                                │   │
│  │    │ A  │ ──▶ │ B  │ ──▶ │ C  │                                │   │
│  │    └────┘     └────┘     └────┘                                │   │
│  │       ▲                     │                                   │   │
│  │       └─────────────────────┘ (CIRCULAR!)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 10.2 Best Practices

| Practice | Deskripsi |
|----------|-----------|
| **Start Simple** | Mulai dengan dekomposisi sederhana, refine seiring waktu |
| **Review Often** | Review struktur berkala, refactor jika perlu |
| **Draw Diagrams** | Visualisasi membantu melihat hubungan antar komponen |
| **Get Feedback** | Diskusi dengan rekan untuk perspektif berbeda |
| **Follow Standards** | Ikuti best practices dan patterns yang sudah terbukti |
| **Test Early** | Uji setiap komponen segera setelah dibuat |

---

## 11. Rangkuman

```
RINGKASAN DEKOMPOSISI MASALAH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Memecah masalah kompleks menjadi bagian yang lebih kecil        │
│     • Pilar pertama Computational Thinking                            │
│                                                                         │
│  2. PENDEKATAN                                                         │
│     • TOP-DOWN: Dari gambaran besar ke detail                         │
│     • BOTTOM-UP: Dari komponen kecil ke sistem besar                  │
│     • HYBRID: Kombinasi keduanya                                      │
│                                                                         │
│  3. MODULARISASI                                                       │
│     • Pisahkan sistem menjadi modul dengan interface jelas            │
│     • High cohesion, low coupling                                     │
│                                                                         │
│  4. DIVIDE AND CONQUER                                                 │
│     • Divide → Conquer → Combine                                      │
│     • Contoh: Merge Sort, Binary Search                               │
│                                                                         │
│  5. KRITERIA DEKOMPOSISI                                               │
│     • By functionality, data, user role, layer, atau workflow         │
│     • Pilih kriteria sesuai konteks masalah                           │
│                                                                         │
│  6. BEST PRACTICES                                                     │
│     • Hindari over/under decomposition                                │
│     • Hindari circular dependencies                                   │
│     • Review dan refactor secara berkala                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

### Latihan 1: Top-Down Decomposition

```
SOAL:

Lakukan dekomposisi TOP-DOWN untuk sistem berikut:

1. SISTEM RESERVASI RESTORAN
   Fitur: booking meja, menu online, notifikasi, review
   
   Level 0: ?
   Level 1: ?
   Level 2 (untuk satu modul): ?

2. APLIKASI FITNESS TRACKER
   Fitur: tracking aktivitas, meal logging, progress report
   
   Level 0: ?
   Level 1: ?
   Level 2 (untuk satu modul): ?

3. PLATFORM E-LEARNING
   Fitur: video course, quiz, forum diskusi, sertifikat
   
   Level 0: ?
   Level 1: ?
   Level 2 (untuk satu modul): ?
```

### Latihan 2: Identifikasi Pitfall

```
SOAL:

Identifikasi masalah pada dekomposisi berikut dan berikan saran perbaikan:

1. Sebuah aplikasi memiliki struktur:
   - FileHandler.js (500 baris) - menangani semua file operations
   - Helper.js (2000 baris) - berisi berbagai fungsi helper
   - Main.js (100 baris) - entry point
   
   Masalah: ?
   Saran: ?

2. Sebuah project memiliki modul:
   - UserModule → import from OrderModule
   - OrderModule → import from PaymentModule  
   - PaymentModule → import from UserModule
   
   Masalah: ?
   Saran: ?

3. Sebuah API memiliki:
   - getUser(), getUserById(), getUserByEmail(), getUserByPhone()
   - getUsers(), getUsersPaginated(), getUsersFiltered()
   - getUserDetails(), getUserProfile(), getUserSettings()
   (Semua dalam file terpisah)
   
   Masalah: ?
   Saran: ?
```

### Latihan 3: Divide and Conquer

```
SOAL:

Jelaskan bagaimana Divide and Conquer dapat diterapkan untuk:

1. Mencari nilai minimum dan maksimum dalam array
   - Divide: ?
   - Conquer: ?
   - Combine: ?

2. Menghitung pangkat (power) x^n
   - Divide: ?
   - Conquer: ?
   - Combine: ?

3. Mencari elemen dalam array terurut (Binary Search)
   - Divide: ?
   - Conquer: ?
   - Combine: ?
```

---

## 13. Referensi

1. Parnas, David L. "On the Criteria to be Used in Decomposing Systems into Modules." *Communications of the ACM*, 1972.
2. Martin, Robert C. "Clean Code: A Handbook of Agile Software Craftsmanship." Prentice Hall, 2008.
3. Wing, Jeannette M. "Computational Thinking." *Communications of the ACM*, 2006.
4. Cormen, Thomas H., et al. "Introduction to Algorithms." MIT Press.
5. BBC Bitesize. Decomposition in Computational Thinking.

---

## 14. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pattern Recognition (Pengenalan Pola)**
- Jenis-jenis pola
- Teknik identifikasi pola
- Pola dalam data dan proses
- Aplikasi pattern recognition
