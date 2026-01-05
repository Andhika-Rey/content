# Use Case Modeling
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** use case, actor, use case diagram, use case description, include, extend, UML

---

## 1. Pendahuluan

```
USE CASE MODELING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU USE CASE?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Deskripsi INTERAKSI antara ACTOR (pengguna) dengan SISTEM    │   │
│  │   untuk mencapai TUJUAN tertentu"                               │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh Ivar Jacobson (1992)                         │   │
│  │  Bagian dari UML (Unified Modeling Language)                    │   │
│  │                                                                  │   │
│  │       ┌─────────┐                    ┌─────────────────┐        │   │
│  │       │         │                    │                 │        │   │
│  │       │  ACTOR  │─────────────────►  │    USE CASE     │        │   │
│  │       │         │    interaksi       │                 │        │   │
│  │       └─────────┘                    └─────────────────┘        │   │
│  │                                                                  │   │
│  │  "Actor MENGGUNAKAN sistem untuk mencapai tujuan"              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MANFAAT USE CASE:                                                      │
│  • Menangkap FUNCTIONAL REQUIREMENTS dari perspektif user             │
│  • Mudah dipahami oleh stakeholder non-teknis                         │
│  • Menjadi dasar untuk TEST CASE                                      │
│  • Membantu estimasi effort dan planning                              │
│  • Dokumentasi yang baik                                              │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep actor dan use case                                 │
│  • Mampu membuat Use Case Diagram                                     │
│  • Mampu menulis Use Case Description                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Komponen Use Case

```
KOMPONEN USE CASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ACTOR                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Entitas EKSTERNAL yang berinteraksi dengan sistem              │   │
│  │                                                                  │   │
│  │  SIMBOL:                                                        │   │
│  │      O                                                          │   │
│  │     /|\    ← Stick figure (orang)                              │   │
│  │     / \                                                         │   │
│  │    Actor                                                        │   │
│  │                                                                  │   │
│  │  JENIS ACTOR:                                                   │   │
│  │  • PRIMARY ACTOR                                                │   │
│  │    Aktor yang memulai use case untuk mencapai tujuan           │   │
│  │    Contoh: Customer, Admin, User                               │   │
│  │                                                                  │   │
│  │  • SECONDARY ACTOR                                              │   │
│  │    Aktor yang dibutuhkan sistem untuk menyelesaikan use case  │   │
│  │    Contoh: Payment Gateway, Email Service                      │   │
│  │                                                                  │   │
│  │  • SISTEM EKSTERNAL                                             │   │
│  │    Sistem lain yang berinteraksi                               │   │
│  │    Contoh: Bank System, SMS Gateway                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. USE CASE                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Fungsi atau layanan yang disediakan sistem untuk actor        │   │
│  │                                                                  │   │
│  │  SIMBOL:                                                        │   │
│  │  ┌───────────────────────────┐                                 │   │
│  │  │                           │                                 │   │
│  │  │      Use Case Name        │  ← Ellipse (oval)               │   │
│  │  │                           │                                 │   │
│  │  └───────────────────────────┘                                 │   │
│  │                                                                  │   │
│  │  ATURAN PENAMAAN:                                               │   │
│  │  • Gunakan kata kerja + kata benda                             │   │
│  │  • Contoh: "Login", "Register User", "Add Product to Cart"    │   │
│  │  • Hindari nama teknis, gunakan bahasa user                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. SYSTEM BOUNDARY                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kotak yang membatasi scope sistem                             │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────┐                            │   │
│  │  │        SYSTEM NAME             │                            │   │
│  │  │  ┌──────────┐  ┌──────────┐   │                            │   │
│  │  │  │   UC 1   │  │   UC 2   │   │                            │   │
│  │  │  └──────────┘  └──────────┘   │                            │   │
│  │  └────────────────────────────────┘                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Relasi dalam Use Case

```
RELASI DALAM USE CASE DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ASSOCIATION (Asosiasi)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hubungan antara Actor dengan Use Case                         │   │
│  │                                                                  │   │
│  │       O                                                         │   │
│  │      /|\  ──────────────────────  (  Use Case  )               │   │
│  │      / \                                                        │   │
│  │     Actor                   ← Garis lurus                       │   │
│  │                                                                  │   │
│  │  Artinya: Actor berinteraksi dengan Use Case                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INCLUDE                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Use Case A SELALU menyertakan Use Case B                      │   │
│  │  Use Case B WAJIB dijalankan                                   │   │
│  │                                                                  │   │
│  │  ( Use Case A )  - - - - - - - - - ▶  ( Use Case B )           │   │
│  │                     <<include>>                                 │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  ( View Order )  ──<<include>>──▶  ( Login )                   │   │
│  │                                                                  │   │
│  │  User HARUS login sebelum bisa view order                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. EXTEND                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Use Case B KADANG-KADANG memperluas Use Case A                │   │
│  │  Use Case B OPSIONAL, tergantung kondisi                       │   │
│  │                                                                  │   │
│  │  ( Use Case B )  - - - - - - - - - ▶  ( Use Case A )           │   │
│  │                     <<extend>>                                  │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  ( Apply Discount )  ──<<extend>>──▶  ( Checkout )             │   │
│  │                                                                  │   │
│  │  Apply Discount hanya jika user memiliki kupon                │   │
│  │                                                                  │   │
│  │  Extension Point: kondisi kapan extend dijalankan             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. GENERALIZATION (Inheritance)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ANTAR ACTOR:                                                   │   │
│  │       O                                                         │   │
│  │      /|\  Admin                                                │   │
│  │      / \                                                        │   │
│  │        △                                                        │   │
│  │        │                                                        │   │
│  │       O                                                         │   │
│  │      /|\  Super Admin (mewarisi semua kemampuan Admin)         │   │
│  │      / \                                                        │   │
│  │                                                                  │   │
│  │  ANTAR USE CASE:                                                │   │
│  │  ( Pay with Credit )  ──▷  ( Make Payment )  ◁──  ( Pay Cash ) │   │
│  │                                                                  │   │
│  │  Pay with Credit dan Pay Cash adalah spesialisasi dari        │   │
│  │  Make Payment                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Include vs Extend

```
PERBEDAAN INCLUDE DAN EXTEND

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek        │  <<include>>         │  <<extend>>            │    │
│  │───────────────┼──────────────────────┼────────────────────────│    │
│  │  Sifat        │  WAJIB (mandatory)   │  OPSIONAL (conditional)│    │
│  │  Arah panah   │  Base → Included     │  Extension → Base      │    │
│  │  Kapan        │  Selalu dijalankan   │  Jika kondisi terpenuhi│    │
│  │  Tujuan       │  Menghindari duplikasi│ Menangani variasi     │    │
│  │  Contoh       │  Login, Validate     │  Apply Discount, Alert│    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ILUSTRASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  <<INCLUDE>>                                                    │   │
│  │                                                                  │   │
│  │    ┌─────────────┐     <<include>>    ┌─────────────┐          │   │
│  │    │ View Order  │ ─────────────────► │   Login     │          │   │
│  │    │   History   │                    └─────────────┘          │   │
│  │    └─────────────┘                          ▲                   │   │
│  │           │                                 │                   │   │
│  │    ┌──────┴──────┐     <<include>>          │                   │   │
│  │    │   Checkout  │ ─────────────────────────┘                   │   │
│  │    └─────────────┘                                              │   │
│  │                                                                  │   │
│  │    Login SELALU dipanggil oleh View Order dan Checkout         │   │
│  │                                                                  │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │                                                                  │   │
│  │  <<EXTEND>>                                                     │   │
│  │                                                                  │   │
│  │    ┌─────────────┐                    ┌─────────────┐          │   │
│  │    │   Apply     │     <<extend>>     │  Checkout   │          │   │
│  │    │  Discount   │ ─────────────────► │             │          │   │
│  │    └─────────────┘  [if has coupon]   └─────────────┘          │   │
│  │                                              ▲                  │   │
│  │    ┌─────────────┐     <<extend>>            │                  │   │
│  │    │   Gift      │ ──────────────────────────┘                  │   │
│  │    │   Wrapping  │  [if gift selected]                         │   │
│  │    └─────────────┘                                              │   │
│  │                                                                  │   │
│  │    Apply Discount HANYA jika user punya coupon                 │   │
│  │    Gift Wrapping HANYA jika user memilih gift option          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIPS MENGINGAT:                                                        │
│  • Include: "A INCLUDES B" = A SELALU membutuhkan B                   │
│  • Extend: "B EXTENDS A" = B KADANG menambah fungsionalitas ke A      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Contoh Use Case Diagram

```
CONTOH: USE CASE DIAGRAM E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                        E-COMMERCE SYSTEM                                │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │     O                                                             │ │
│  │    /|\  Customer                                                  │ │
│  │    / \       │                                                    │ │
│  │              │        ┌───────────────────┐                       │ │
│  │              ├───────►│  Browse Products  │                       │ │
│  │              │        └───────────────────┘                       │ │
│  │              │                                                    │ │
│  │              │        ┌───────────────────┐                       │ │
│  │              ├───────►│  Search Products  │                       │ │
│  │              │        └───────────────────┘                       │ │
│  │              │                                                    │ │
│  │              │        ┌───────────────────┐    <<include>>        │ │
│  │              ├───────►│  Add to Cart      │────────────┐          │ │
│  │              │        └───────────────────┘            │          │ │
│  │              │                                         ▼          │ │
│  │              │        ┌───────────────────┐    ┌──────────────┐   │ │
│  │              ├───────►│     Checkout      │───►│    Login     │   │ │
│  │              │        └─────────┬─────────┘    └──────────────┘   │ │
│  │              │                  │                     ▲           │ │
│  │              │                  │ <<extend>>          │           │ │
│  │              │                  ▼                     │           │ │
│  │              │        ┌───────────────────┐           │           │ │
│  │              │        │  Apply Discount   │           │           │ │
│  │              │        └───────────────────┘           │           │ │
│  │              │                                        │           │ │
│  │              │        ┌───────────────────┐           │           │ │
│  │              └───────►│  View Order       │───────────┘           │ │
│  │                       │    History        │  <<include>>          │ │
│  │                       └───────────────────┘                       │ │
│  │                                                                   │ │
│  │     O                                                             │ │
│  │    /|\  Admin                                                     │ │
│  │    / \       │                                                    │ │
│  │              │        ┌───────────────────┐                       │ │
│  │              ├───────►│  Manage Products  │                       │ │
│  │              │        └───────────────────┘                       │ │
│  │              │                                                    │ │
│  │              │        ┌───────────────────┐                       │ │
│  │              ├───────►│  Manage Orders    │                       │ │
│  │              │        └───────────────────┘                       │ │
│  │              │                                                    │ │
│  │              │        ┌───────────────────┐                       │ │
│  │              └───────►│  Generate Report  │                       │ │
│  │                       └───────────────────┘                       │ │
│  │                                                                   │ │
│  │                           ┌─────────────┐                         │ │
│  │                           │   Payment   │◄─── Secondary           │ │
│  │                           │   Gateway   │     Actor               │ │
│  │                           └─────────────┘                         │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Use Case Description

```
USE CASE DESCRIPTION (NARRATIVE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU USE CASE DESCRIPTION?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dokumen DETAIL yang menjelaskan setiap use case               │   │
│  │  Diagram saja TIDAK CUKUP - perlu deskripsi lengkap            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEMPLATE USE CASE DESCRIPTION:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  USE CASE ID       : UC-001                                     │   │
│  │  USE CASE NAME     : Checkout                                   │   │
│  │  ACTOR(S)          : Customer, Payment Gateway                  │   │
│  │  DESCRIPTION       : Proses pembayaran dan penyelesaian order   │   │
│  │  TRIGGER           : Customer klik tombol "Checkout"           │   │
│  │  PRECONDITIONS     :                                            │   │
│  │    - Customer sudah login                                       │   │
│  │    - Shopping cart tidak kosong                                │   │
│  │  POSTCONDITIONS    :                                            │   │
│  │    - Order tersimpan di database                               │   │
│  │    - Email konfirmasi terkirim                                 │   │
│  │    - Cart dikosongkan                                          │   │
│  │  PRIORITY          : Must Have                                  │   │
│  │                                                                  │   │
│  │  BASIC FLOW (Main Success Scenario):                           │   │
│  │    1. System menampilkan halaman checkout                      │   │
│  │    2. Customer memeriksa item di cart                          │   │
│  │    3. Customer memasukkan alamat pengiriman                    │   │
│  │    4. Customer memilih metode pengiriman                       │   │
│  │    5. Customer memilih metode pembayaran                       │   │
│  │    6. System menampilkan total pembayaran                      │   │
│  │    7. Customer mengkonfirmasi pembayaran                       │   │
│  │    8. System memproses pembayaran via Payment Gateway          │   │
│  │    9. System menyimpan order                                   │   │
│  │   10. System mengirim email konfirmasi                         │   │
│  │   11. System menampilkan halaman sukses                        │   │
│  │                                                                  │   │
│  │  ALTERNATIVE FLOWS:                                             │   │
│  │    3a. Customer menggunakan alamat tersimpan                   │   │
│  │        3a1. Customer memilih dari daftar alamat                │   │
│  │        3a2. Kembali ke langkah 4                               │   │
│  │                                                                  │   │
│  │  EXCEPTION FLOWS:                                               │   │
│  │    8a. Pembayaran gagal                                        │   │
│  │        8a1. System menampilkan pesan error                     │   │
│  │        8a2. Customer memilih metode pembayaran lain            │   │
│  │        8a3. Kembali ke langkah 7                               │   │
│  │                                                                  │   │
│  │  INCLUDES           : Login (UC-002)                           │   │
│  │  EXTENDS            : Apply Discount (UC-010)                  │   │
│  │  SPECIAL REQUIREMENTS:                                          │   │
│  │    - Transaksi harus menggunakan HTTPS                        │   │
│  │    - Timeout pembayaran: 5 menit                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Basic Flow, Alternative Flow, Exception Flow

```
JENIS-JENIS FLOW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BASIC FLOW (Main Success Scenario)                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Skenario NORMAL ketika semua berjalan lancar                  │   │
│  │  "Happy path" - tidak ada error atau kondisi khusus            │   │
│  │                                                                  │   │
│  │  Contoh - UC: User Login                                        │   │
│  │  1. User membuka halaman login                                 │   │
│  │  2. User memasukkan email                                      │   │
│  │  3. User memasukkan password                                   │   │
│  │  4. User menekan tombol login                                  │   │
│  │  5. System memvalidasi credentials                             │   │
│  │  6. System membuat session                                     │   │
│  │  7. System redirect ke dashboard                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. ALTERNATIVE FLOW                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Skenario ALTERNATIF yang masih berhasil                       │   │
│  │  Variasi dari basic flow, masih mencapai tujuan               │   │
│  │                                                                  │   │
│  │  Contoh - UC: User Login                                        │   │
│  │  4a. User login dengan Google (Social Login)                   │   │
│  │      4a1. User klik "Login with Google"                        │   │
│  │      4a2. System redirect ke Google OAuth                      │   │
│  │      4a3. User authorize                                       │   │
│  │      4a4. System menerima token                                │   │
│  │      4a5. Lanjut ke langkah 6                                  │   │
│  │                                                                  │   │
│  │  4b. User memilih "Remember Me"                                │   │
│  │      4b1. System menyimpan cookie persistent                   │   │
│  │      4b2. Lanjut ke langkah 5                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. EXCEPTION FLOW (Error Handling)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Skenario ketika terjadi ERROR atau GAGAL                      │   │
│  │  Bagaimana sistem menangani kegagalan                         │   │
│  │                                                                  │   │
│  │  Contoh - UC: User Login                                        │   │
│  │  5a. Email tidak terdaftar                                     │   │
│  │      5a1. System menampilkan "Email not found"                 │   │
│  │      5a2. Use case berakhir                                    │   │
│  │                                                                  │   │
│  │  5b. Password salah                                            │   │
│  │      5b1. System menampilkan "Invalid password"                │   │
│  │      5b2. System mencatat failed attempt                       │   │
│  │      5b3. Kembali ke langkah 2                                 │   │
│  │                                                                  │   │
│  │  5c. Akun terkunci (5x gagal login)                            │   │
│  │      5c1. System menampilkan "Account locked"                  │   │
│  │      5c2. System mengirim email reset                          │   │
│  │      5c3. Use case berakhir                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        START                                                    │   │
│  │          │                                                      │   │
│  │          ▼                                                      │   │
│  │    ┌───────────┐                                               │   │
│  │    │  Step 1   │                                               │   │
│  │    └─────┬─────┘                                               │   │
│  │          ▼                                                      │   │
│  │    ┌───────────┐     Alternative 2a                            │   │
│  │    │  Step 2   │─────────────────────┐                         │   │
│  │    └─────┬─────┘                     │                         │   │
│  │          ▼                           ▼                         │   │
│  │    ┌───────────┐            ┌───────────────┐                  │   │
│  │    │  Step 3   │            │ Alt Step 2a1  │                  │   │
│  │    └─────┬─────┘            └───────┬───────┘                  │   │
│  │          │                          │                          │   │
│  │          │◄─────────────────────────┘                          │   │
│  │          ▼                                                      │   │
│  │    ┌───────────┐     Exception 3a                              │   │
│  │    │  Step 4   │─────────────────────┐                         │   │
│  │    └─────┬─────┘                     │                         │   │
│  │          │                           ▼                         │   │
│  │          ▼                     ┌───────────┐                   │   │
│  │         END                    │   Error   │                   │   │
│  │                                └───────────┘                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh Lengkap Use Case Description

```
CONTOH LENGKAP: USE CASE DESCRIPTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│  USE CASE DESCRIPTION                                                   │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
│  Use Case ID     : UC-003                                               │
│  Use Case Name   : Register New Account                                 │
│  Version         : 1.0                                                  │
│  Last Updated    : 2025-12-20                                           │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  GENERAL INFORMATION                                                    │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  Actor(s)        : Visitor (Primary), Email Service (Secondary)        │
│  Description     : Memungkinkan visitor mendaftar sebagai member       │
│  Trigger         : Visitor klik link "Register" atau "Sign Up"         │
│  Priority        : Must Have                                            │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  PRECONDITIONS                                                          │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  1. Visitor belum memiliki akun (belum terdaftar)                      │
│  2. Visitor memiliki akses internet                                    │
│  3. Email service tersedia                                             │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  POSTCONDITIONS (Success)                                               │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  1. Akun baru tersimpan di database                                    │
│  2. Email verifikasi terkirim ke user                                  │
│  3. Visitor menjadi Member (setelah verifikasi)                        │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  BASIC FLOW                                                             │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  1. Visitor membuka halaman registrasi                                 │
│  2. System menampilkan form registrasi                                 │
│  3. Visitor mengisi:                                                   │
│     - Nama lengkap                                                     │
│     - Email address                                                    │
│     - Password                                                         │
│     - Konfirmasi password                                              │
│  4. Visitor menyetujui terms and conditions                            │
│  5. Visitor menekan tombol "Register"                                  │
│  6. System memvalidasi input:                                          │
│     - Format email valid                                               │
│     - Password memenuhi kriteria (min 8 char, 1 uppercase, 1 number)  │
│     - Password dan konfirmasi sama                                    │
│  7. System memeriksa email belum terdaftar                            │
│  8. System menyimpan akun dengan status "Pending Verification"        │
│  9. System mengirim email verifikasi                                  │
│  10. System menampilkan pesan sukses dan instruksi verifikasi         │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  ALTERNATIVE FLOWS                                                      │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  5a. Register dengan Google Account                                    │
│      5a1. Visitor klik "Register with Google"                         │
│      5a2. System redirect ke Google OAuth                             │
│      5a3. Visitor login dan authorize                                 │
│      5a4. System menerima profile data dari Google                    │
│      5a5. System membuat akun dengan data tersebut                    │
│      5a6. Akun langsung aktif (sudah verified by Google)              │
│      5a7. System redirect ke dashboard                                │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  EXCEPTION FLOWS                                                        │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  6a. Validasi input gagal                                              │
│      6a1. System menampilkan pesan error spesifik                     │
│      6a2. System highlight field yang bermasalah                      │
│      6a3. Kembali ke langkah 3                                        │
│                                                                         │
│  7a. Email sudah terdaftar                                             │
│      7a1. System menampilkan "Email already registered"               │
│      7a2. System menawarkan opsi login atau forgot password           │
│      7a3. Use case berakhir                                           │
│                                                                         │
│  9a. Gagal mengirim email                                              │
│      9a1. System menyimpan akun                                       │
│      9a2. System menampilkan pesan sukses dengan catatan              │
│      9a3. System menjadwalkan retry pengiriman email                  │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  BUSINESS RULES                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  BR-001: Password minimal 8 karakter, mengandung huruf besar,         │
│          huruf kecil, dan angka                                        │
│  BR-002: Email harus unik dalam sistem                                 │
│  BR-003: Link verifikasi berlaku 24 jam                                │
│                                                                         │
│  ───────────────────────────────────────────────────────────────────   │
│  NON-FUNCTIONAL REQUIREMENTS                                            │
│  ───────────────────────────────────────────────────────────────────   │
│                                                                         │
│  - Password harus di-hash menggunakan bcrypt                           │
│  - Halaman harus load dalam < 3 detik                                  │
│  - Form harus accessible (WCAG 2.1 AA)                                 │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Tips Membuat Use Case

```
TIPS & BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DO's (Lakukan):                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Tulis dari PERSPEKTIF USER                                  │   │
│  │    "User melakukan..." bukan "System menerima..."              │   │
│  │                                                                  │   │
│  │  ✓ Gunakan BAHASA SEDERHANA                                    │   │
│  │    Hindari jargon teknis yang tidak dipahami stakeholder       │   │
│  │                                                                  │   │
│  │  ✓ Fokus pada GOAL user                                        │   │
│  │    Apa tujuan user melakukan use case ini?                    │   │
│  │                                                                  │   │
│  │  ✓ SATU use case = SATU goal                                   │   │
│  │    Jangan gabung beberapa goal                                 │   │
│  │                                                                  │   │
│  │  ✓ Berikan ID UNIK untuk setiap use case                       │   │
│  │    UC-001, UC-002, dst                                         │   │
│  │                                                                  │   │
│  │  ✓ Definisikan PRE dan POST conditions                         │   │
│  │    Kondisi sebelum dan sesudah use case                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DON'Ts (Hindari):                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✗ Jangan terlalu DETAIL (implementation detail)               │   │
│  │    Buruk: "User klik button dengan ID btn_submit"              │   │
│  │    Baik: "User submit form"                                    │   │
│  │                                                                  │   │
│  │  ✗ Jangan terlalu UMUM (tidak actionable)                      │   │
│  │    Buruk: "Manage System"                                      │   │
│  │    Baik: "Add Product", "Update User Profile"                  │   │
│  │                                                                  │   │
│  │  ✗ Jangan gunakan CRUD sebagai use case berbeda                │   │
│  │    Buruk: "Create Product", "Update Product", "Delete Product" │   │
│  │    Baik: "Manage Product" (mencakup CRUD)                      │   │
│  │                                                                  │   │
│  │  ✗ Jangan lupakan EXCEPTION flows                              │   │
│  │    Error handling adalah bagian penting!                       │   │
│  │                                                                  │   │
│  │  ✗ Jangan buat diagram yang terlalu KOMPLEKS                   │   │
│  │    Pisahkan menjadi beberapa diagram jika perlu               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL OF DETAIL:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SUMMARY LEVEL (kite level):                                    │   │
│  │  • Overview, untuk executive                                   │   │
│  │  • Contoh: "Customer makes a purchase"                        │   │
│  │                                                                  │   │
│  │  USER GOAL LEVEL (sea level):                                   │   │
│  │  • Level standar, paling sering digunakan                     │   │
│  │  • Contoh: "Checkout", "Register", "Login"                    │   │
│  │                                                                  │   │
│  │  SUBFUNCTION LEVEL (fish level):                                │   │
│  │  • Terlalu detail, biasanya di-include                        │   │
│  │  • Contoh: "Validate Email Format"                            │   │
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
│  USE CASE:                                                              │
│  • Deskripsi interaksi antara ACTOR dengan SISTEM untuk mencapai      │
│    TUJUAN tertentu                                                     │
│  • Menangkap functional requirements dari perspektif user             │
│                                                                         │
│  KOMPONEN:                                                              │
│  • Actor: entitas eksternal (primary/secondary)                       │
│  • Use Case: fungsi yang disediakan sistem (ellipse)                  │
│  • System Boundary: batas scope sistem                                │
│                                                                         │
│  RELASI:                                                                │
│  • Association: actor ↔ use case                                      │
│  • Include: wajib, "A includes B"                                     │
│  • Extend: opsional, "B extends A"                                    │
│  • Generalization: inheritance                                        │
│                                                                         │
│  USE CASE DESCRIPTION:                                                  │
│  • Dokumen detail yang menjelaskan setiap use case                   │
│  • Basic Flow: skenario normal (happy path)                          │
│  • Alternative Flow: variasi sukses lainnya                          │
│  • Exception Flow: penanganan error                                   │
│                                                                         │
│  BEST PRACTICES:                                                        │
│  • Tulis dari perspektif user                                         │
│  • Satu use case = satu goal                                          │
│  • Jangan terlalu detail atau terlalu umum                           │
│  • Sertakan exception flows                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Sebutkan 3 perbedaan antara <<include>> dan <<extend>>!

2. Identifikasi ACTORS untuk sistem "Peminjaman Buku Perpustakaan"!
   Tentukan mana yang primary dan secondary actor.

3. Buatlah Use Case Diagram untuk sistem "Reservasi Hotel Online"
   dengan minimal 6 use case!

4. Tulis Use Case Description LENGKAP untuk use case "Add Item to Cart"
   pada sistem e-commerce, termasuk alternative dan exception flows!

5. Berikut adalah use case yang kurang baik. Perbaiki!
   - "Click button submit"
   - "System processes data"
   - "Manage everything"

6. Buatlah Use Case Diagram untuk ATM Banking System dengan:
   - Minimum 3 actors
   - Minimum 8 use cases
   - Gunakan relasi include dan extend yang tepat

7. Apa perbedaan antara Basic Flow, Alternative Flow, dan Exception Flow?
   Berikan contoh masing-masing untuk use case "Transfer Uang"!
```

---

## 12. Referensi

1. Jacobson, I. et al. - Object-Oriented Software Engineering: A Use Case Driven Approach
2. Cockburn, A. - Writing Effective Use Cases
3. Pressman, R.S. - Software Engineering: A Practitioner's Approach
4. OMG UML Specification

---

## 13. Topik Selanjutnya

**Analisis dan Desain Berorientasi Objek**
- Konsep Object-Oriented
- Identifikasi Class
- CRC Cards
