# Pemodelan Sistem Informasi
**Persona:** Dr. Ir. Dewi Kartika, M.M., M.T.
**Mata Kuliah:** Sistem Informasi
**Code:** 00009
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** pemodelan, DFD, ERD, UML, use case, class diagram, flowchart

---

## 1. Pendahuluan

```
PEMODELAN SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA PEMODELAN PENTING?                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "A picture is worth a thousand words"                          │   │
│  │                                                                  │   │
│  │  Model membantu:                                                │   │
│  │  • KOMUNIKASI antara stakeholder dan developer                 │   │
│  │  • VISUALISASI sistem yang kompleks                            │   │
│  │  • DOKUMENTASI untuk maintenance                               │   │
│  │  • VALIDASI requirements sebelum coding                        │   │
│  │  • BLUEPRINTS untuk pembangunan sistem                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS MODEL:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Process Model: Bagaimana data mengalir (DFD)                │   │
│  │  • Data Model: Struktur data dan relasi (ERD)                  │   │
│  │  • Object Model: Objek dan interaksi (UML)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Membuat Data Flow Diagram (DFD)                                    │
│  • Membuat Entity Relationship Diagram (ERD)                          │
│  • Memahami dasar UML                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Flow Diagram (DFD)

```
DATA FLOW DIAGRAM (DFD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Model yang menggambarkan aliran DATA dalam sistem                     │
│  dari sumber, melalui proses, hingga tujuan                           │
│                                                                         │
│  NOTASI DFD (Gane & Sarson):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┐                                                    │   │
│  │  │         │   PROSES: Transformasi data                       │   │
│  │  │  1.0    │   - Nomor proses                                  │   │
│  │  │ Process │   - Nama proses (kata kerja)                      │   │
│  │  │         │                                                    │   │
│  │  └─────────┘                                                    │   │
│  │                                                                  │   │
│  │  ▭▭▭▭▭▭▭▭▭                                                      │   │
│  │  │Customer │   EXTERNAL ENTITY: Sumber/tujuan data             │   │
│  │  ▭▭▭▭▭▭▭▭▭   (di luar sistem)                                  │   │
│  │                                                                  │   │
│  │  ═══════════                                                    │   │
│  │  │ D1      │   DATA STORE: Penyimpanan data                    │   │
│  │  │ Orders  │   (file, tabel database)                          │   │
│  │  ═══════════                                                    │   │
│  │                                                                  │   │
│  │  ─────────►   DATA FLOW: Aliran data                           │   │
│  │   Order       (diberi label nama data)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL DFD:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Context Diagram (Level 0):                                     │   │
│  │  - Gambaran tertinggi, sistem sebagai 1 proses                 │   │
│  │  - Menunjukkan external entities dan aliran utama              │   │
│  │                                                                  │   │
│  │  Level 1 DFD:                                                   │   │
│  │  - Breakdown context diagram menjadi proses utama              │   │
│  │  - Menunjukkan data stores                                     │   │
│  │                                                                  │   │
│  │  Level 2, 3, ...:                                               │   │
│  │  - Detail lebih lanjut dari setiap proses                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Contoh DFD

```
CONTOH DFD - SISTEM PEMESANAN ONLINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTEXT DIAGRAM (Level 0):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ▭▭▭▭▭▭▭▭▭                        ▭▭▭▭▭▭▭▭▭                    │   │
│  │  │Customer │                       │ Admin   │                   │   │
│  │  ▭▭▭▭▭▭▭▭▭                        ▭▭▭▭▭▭▭▭▭                    │   │
│  │       │                                │                        │   │
│  │       │ Order                          │ Product Data           │   │
│  │       ▼                                ▼                        │   │
│  │  ┌─────────────────────────────────────────┐                   │   │
│  │  │                                         │                   │   │
│  │  │              0                          │                   │   │
│  │  │     Online Ordering System              │                   │   │
│  │  │                                         │                   │   │
│  │  └─────────────────────────────────────────┘                   │   │
│  │       │                                │                        │   │
│  │       │ Confirmation                   │ Reports               │   │
│  │       ▼                                ▼                        │   │
│  │  ▭▭▭▭▭▭▭▭▭                        ▭▭▭▭▭▭▭▭▭                    │   │
│  │  │Customer │                       │ Admin   │                   │   │
│  │  ▭▭▭▭▭▭▭▭▭                        ▭▭▭▭▭▭▭▭▭                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL 1 DFD:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ▭▭▭▭▭▭▭▭▭                                                      │   │
│  │  │Customer │                                                     │   │
│  │  ▭▭▭▭▭▭▭▭▭                                                      │   │
│  │       │                                                         │   │
│  │       │ Order Request                                           │   │
│  │       ▼                                                         │   │
│  │  ┌─────────┐      Product Info      ═══════════                │   │
│  │  │  1.0    │◄───────────────────────│ D1      │                │   │
│  │  │ Process │                         │Products │                │   │
│  │  │  Order  │                         ═══════════                │   │
│  │  └─────────┘                                                    │   │
│  │       │                                                         │   │
│  │       │ Order Data                                              │   │
│  │       ▼                                                         │   │
│  │  ┌─────────┐      Order Record      ═══════════                │   │
│  │  │  2.0    │───────────────────────►│ D2      │                │   │
│  │  │ Record  │                         │ Orders  │                │   │
│  │  │  Order  │                         ═══════════                │   │
│  │  └─────────┘                                                    │   │
│  │       │                                                         │   │
│  │       │ Confirmation                                            │   │
│  │       ▼                                                         │   │
│  │  ▭▭▭▭▭▭▭▭▭                                                      │   │
│  │  │Customer │                                                     │   │
│  │  ▭▭▭▭▭▭▭▭▭                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Entity Relationship Diagram (ERD)

```
ENTITY RELATIONSHIP DIAGRAM (ERD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Model yang menggambarkan STRUKTUR DATA dan RELASI                     │
│  antar entitas dalam database                                          │
│                                                                         │
│  KOMPONEN ERD:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────────┐                                              │   │
│  │  │    ENTITY     │   ENTITY: Objek/benda yang datanya          │   │
│  │  │               │   disimpan (menjadi tabel)                   │   │
│  │  │ - attribute1  │                                              │   │
│  │  │ - attribute2  │   ATTRIBUTE: Properti dari entity           │   │
│  │  │ - attribute3  │   (menjadi kolom)                            │   │
│  │  └───────────────┘                                              │   │
│  │          │                                                      │   │
│  │          │ RELATIONSHIP                                         │   │
│  │          │ (hubungan antar entity)                              │   │
│  │          │                                                      │   │
│  │  ┌───────────────┐                                              │   │
│  │  │    ENTITY     │                                              │   │
│  │  └───────────────┘                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARDINALITY (Kardinalitas):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ONE-TO-ONE (1:1):                                              │   │
│  │  ┌────────┐        ┌────────┐                                  │   │
│  │  │ Person │───────││ ID Card │   1 orang = 1 KTP               │   │
│  │  └────────┘        └────────┘                                  │   │
│  │                                                                  │   │
│  │  ONE-TO-MANY (1:N):                                             │   │
│  │  ┌────────┐        ┌────────┐                                  │   │
│  │  │Customer│───────<│ Order  │   1 customer = banyak order      │   │
│  │  └────────┘        └────────┘                                  │   │
│  │                                                                  │   │
│  │  MANY-TO-MANY (M:N):                                            │   │
│  │  ┌────────┐        ┌────────┐                                  │   │
│  │  │Student │>──────<│ Course │   Student ↔ Course (via Enroll)  │   │
│  │  └────────┘        └────────┘                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI CROW'S FOOT:                                                    │
│  ──────│   = One (exactly one)                                        │
│  ─────○│   = Zero or One (optional)                                   │
│  ─────<│   = Many (one or more)                                       │
│  ────○<│   = Zero or Many (optional many)                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Contoh ERD

```
CONTOH ERD - SISTEM E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────┐          ┌─────────────────┐                      │
│  │    CUSTOMER     │          │     ORDER       │                      │
│  │─────────────────│          │─────────────────│                      │
│  │ PK customer_id  │          │ PK order_id     │                      │
│  │    name         │──────────│ FK customer_id  │                      │
│  │    email        │    1:N   │    order_date   │                      │
│  │    phone        │          │    total_amount │                      │
│  │    address      │          │    status       │                      │
│  └─────────────────┘          └─────────────────┘                      │
│                                        │                                │
│                                        │ 1:N                            │
│                                        │                                │
│                               ┌────────┴────────┐                      │
│                               │  ORDER_ITEM     │                      │
│                               │─────────────────│                      │
│                               │ PK item_id      │                      │
│                               │ FK order_id     │                      │
│                               │ FK product_id   │                      │
│                               │    quantity     │                      │
│                               │    unit_price   │                      │
│                               └────────┬────────┘                      │
│                                        │                                │
│                                        │ N:1                            │
│                                        │                                │
│  ┌─────────────────┐          ┌────────┴────────┐                      │
│  │    CATEGORY     │          │    PRODUCT      │                      │
│  │─────────────────│          │─────────────────│                      │
│  │ PK category_id  │──────────│ PK product_id   │                      │
│  │    name         │    1:N   │ FK category_id  │                      │
│  │    description  │          │    name         │                      │
│  └─────────────────┘          │    price        │                      │
│                               │    stock        │                      │
│                               │    description  │                      │
│                               └─────────────────┘                      │
│                                                                         │
│  RELASI:                                                                │
│  • Customer (1) → Orders (N): 1 customer bisa punya banyak order      │
│  • Order (1) → Order_Items (N): 1 order bisa punya banyak item        │
│  • Product (1) → Order_Items (N): 1 produk bisa di banyak order       │
│  • Category (1) → Products (N): 1 kategori punya banyak produk        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Unified Modeling Language (UML)

```
UNIFIED MODELING LANGUAGE (UML)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Bahasa pemodelan standar untuk menggambarkan, memvisualisasikan,     │
│  dan mendokumentasikan sistem berorientasi objek                       │
│                                                                         │
│  KATEGORI DIAGRAM UML:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STRUCTURAL DIAGRAMS (Statis):                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  • Class Diagram: Struktur class dan relasi             │  │   │
│  │  │  • Object Diagram: Instance dari class                  │  │   │
│  │  │  • Component Diagram: Komponen sistem                    │  │   │
│  │  │  • Deployment Diagram: Infrastructure                   │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  BEHAVIORAL DIAGRAMS (Dinamis):                                 │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  • Use Case Diagram: Interaksi user dengan sistem       │  │   │
│  │  │  • Activity Diagram: Alur aktivitas/workflow            │  │   │
│  │  │  • Sequence Diagram: Interaksi antar objek (waktu)     │  │   │
│  │  │  • State Diagram: State/status objek                    │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM YANG SERING DIGUNAKAN:                                         │
│  1. Use Case Diagram - Requirement analysis                            │
│  2. Class Diagram - System design                                      │
│  3. Sequence Diagram - Interaction design                              │
│  4. Activity Diagram - Process modeling                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Use Case Diagram

```
USE CASE DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     ○        ACTOR: Pengguna sistem (orang/sistem lain)        │   │
│  │    /|\                                                          │   │
│  │    / \                                                          │   │
│  │                                                                  │   │
│  │  (  Use Case  )   USE CASE: Fungsi yang disediakan sistem      │   │
│  │                                                                  │   │
│  │  ─────────────    ASSOCIATION: Actor menggunakan use case      │   │
│  │                                                                  │   │
│  │  - - - - - - -    INCLUDE: Use case selalu memanggil use case  │   │
│  │  <<include>>      lain                                          │   │
│  │                                                                  │   │
│  │  - - - - - - -    EXTEND: Use case opsional yang memperluas   │   │
│  │  <<extend>>       use case lain                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH - SISTEM E-COMMERCE:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    E-Commerce System                      │   │   │
│  │  │                                                           │   │   │
│  │  │     ○                                                     │   │   │
│  │  │    /|\  Customer  ──────  ( Browse Products )             │   │   │
│  │  │    / \                ──────  ( Add to Cart )             │   │   │
│  │  │                       ──────  ( Checkout )                │   │   │
│  │  │                                    │                      │   │   │
│  │  │                                    │ <<include>>          │   │   │
│  │  │                                    ▼                      │   │   │
│  │  │                             ( Process Payment )           │   │   │
│  │  │                                    │                      │   │   │
│  │  │                                    │ <<extend>>           │   │   │
│  │  │                                    ▼                      │   │   │
│  │  │                             ( Apply Coupon )              │   │   │
│  │  │                                                           │   │   │
│  │  │     ○                                                     │   │   │
│  │  │    /|\  Admin  ──────────  ( Manage Products )           │   │   │
│  │  │    / \             ──────  ( View Reports )               │   │   │
│  │  │                    ──────  ( Manage Orders )              │   │   │
│  │  │                                                           │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Class Diagram

```
CLASS DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR CLASS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────┐                                    │   │
│  │  │      ClassName          │   ← Nama Class                     │   │
│  │  │─────────────────────────│                                    │   │
│  │  │ - privateAttribute      │   ← Attributes (- private)        │   │
│  │  │ + publicAttribute       │      (+ public)                    │   │
│  │  │ # protectedAttribute    │      (# protected)                 │   │
│  │  │─────────────────────────│                                    │   │
│  │  │ + publicMethod()        │   ← Methods/Operations             │   │
│  │  │ - privateMethod()       │                                    │   │
│  │  └─────────────────────────┘                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RELASI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Association:  ─────────   Class A terkait dengan B            │   │
│  │                                                                  │   │
│  │  Aggregation:  ────────◇   "Has-a" (weak)                      │   │
│  │                            Class bisa exist tanpa parent        │   │
│  │                                                                  │   │
│  │  Composition:  ────────◆   "Has-a" (strong)                    │   │
│  │                            Class tidak bisa exist tanpa parent  │   │
│  │                                                                  │   │
│  │  Inheritance:  ─────────▷  "Is-a" (extends/inherits)           │   │
│  │                                                                  │   │
│  │  Dependency:   - - - - ->  Class A depends on B                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────┐          ┌─────────────────┐              │   │
│  │  │     Customer    │          │      Order      │              │   │
│  │  │─────────────────│          │─────────────────│              │   │
│  │  │ - id: int       │          │ - id: int       │              │   │
│  │  │ - name: string  │   1   *  │ - date: Date    │              │   │
│  │  │ - email: string │◇─────────│ - total: float  │              │   │
│  │  │─────────────────│          │─────────────────│              │   │
│  │  │ + register()    │          │ + calculate()   │              │   │
│  │  │ + login()       │          │ + submit()      │              │   │
│  │  └─────────────────┘          └─────────────────┘              │   │
│  │                                        │                        │   │
│  │                                        │ 1                      │   │
│  │                                        │                        │   │
│  │                                        │ *                      │   │
│  │                               ┌────────┴────────┐              │   │
│  │                               │   OrderItem     │              │   │
│  │                               │─────────────────│              │   │
│  │                               │ - quantity: int │              │   │
│  │                               │ - price: float  │              │   │
│  │                               │─────────────────│              │   │
│  │                               │ + getSubtotal() │              │   │
│  │                               └─────────────────┘              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Sequence Diagram

```
SEQUENCE DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Menggambarkan INTERAKSI antar objek dalam urutan WAKTU                │
│                                                                         │
│  CONTOH - PROSES CHECKOUT:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Customer      UI        Cart      Order    Payment            │   │
│  │      │          │          │          │          │              │   │
│  │      │ checkout │          │          │          │              │   │
│  │      │─────────>│          │          │          │              │   │
│  │      │          │ getItems │          │          │              │   │
│  │      │          │─────────>│          │          │              │   │
│  │      │          │<─────────│          │          │              │   │
│  │      │          │ items    │          │          │              │   │
│  │      │          │          │          │          │              │   │
│  │      │          │ createOrder        │          │              │   │
│  │      │          │─────────────────────>          │              │   │
│  │      │          │          │          │          │              │   │
│  │      │          │          │          │processPayment          │   │
│  │      │          │          │          │─────────>│              │   │
│  │      │          │          │          │<─────────│              │   │
│  │      │          │          │          │ result   │              │   │
│  │      │          │          │          │          │              │   │
│  │      │          │<─────────────────────          │              │   │
│  │      │          │ confirmation        │          │              │   │
│  │      │<─────────│          │          │          │              │   │
│  │      │ success  │          │          │          │              │   │
│  │      │          │          │          │          │              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI:                                                                │
│  ─────────> : Synchronous message (menunggu respons)                  │
│  - - - - -> : Asynchronous message                                    │
│  <───────── : Return message                                          │
│  ┌──┐       : Activation bar (objek aktif)                           │
│  │  │                                                                  │
│  └──┘                                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Activity Diagram

```
ACTIVITY DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Menggambarkan ALUR AKTIVITAS atau WORKFLOW                            │
│                                                                         │
│  NOTASI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ●           Initial Node (start)                               │   │
│  │                                                                  │   │
│  │  ⊙           Final Node (end)                                   │   │
│  │                                                                  │   │
│  │  ┌───────┐   Action/Activity                                    │   │
│  │  │ Action│                                                      │   │
│  │  └───────┘                                                      │   │
│  │                                                                  │   │
│  │    ◇         Decision (condition)                               │   │
│  │                                                                  │   │
│  │  ─────       Fork/Join (parallel)                               │   │
│  │                                                                  │   │
│  │  →           Control flow                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH - PROSES ORDER:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                        ●                                        │   │
│  │                        │                                        │   │
│  │                        ▼                                        │   │
│  │                ┌───────────────┐                               │   │
│  │                │ Receive Order │                               │   │
│  │                └───────┬───────┘                               │   │
│  │                        │                                        │   │
│  │                        ▼                                        │   │
│  │                      ◇                                         │   │
│  │                   ╱     ╲                                      │   │
│  │               Yes╱       ╲No                                   │   │
│  │           Stock?          ╲                                    │   │
│  │                ╲           ╲                                   │   │
│  │                 ▼           ▼                                  │   │
│  │         ┌───────────┐  ┌───────────┐                          │   │
│  │         │  Process  │  │   Notify  │                          │   │
│  │         │   Order   │  │Out of Stock│                         │   │
│  │         └─────┬─────┘  └─────┬─────┘                          │   │
│  │               │              │                                 │   │
│  │            ═══╧═══           │                                 │   │
│  │           ╱       ╲          │                                 │   │
│  │          ▼         ▼         │                                 │   │
│  │   ┌──────────┐┌──────────┐   │                                │   │
│  │   │  Pack    ││  Send    │   │                                │   │
│  │   │  Items   ││  Invoice │   │                                │   │
│  │   └────┬─────┘└────┬─────┘   │                                │   │
│  │        │           │         │                                 │   │
│  │        ═══════╤════╧         │                                 │   │
│  │               │              │                                 │   │
│  │               ▼              │                                 │   │
│  │        ┌───────────┐         │                                │   │
│  │        │   Ship    │         │                                │   │
│  │        │   Order   │         │                                │   │
│  │        └─────┬─────┘         │                                │   │
│  │              │               │                                 │   │
│  │              └───────┬───────┘                                │   │
│  │                      │                                        │   │
│  │                      ▼                                        │   │
│  │                      ⊙                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DFD (Data Flow Diagram):                                               │
│  • Menggambarkan aliran data dalam sistem                             │
│  • Komponen: Process, Entity, Data Store, Data Flow                   │
│  • Level: Context → Level 1 → Level 2...                              │
│                                                                         │
│  ERD (Entity Relationship Diagram):                                     │
│  • Menggambarkan struktur data dan relasi                             │
│  • Komponen: Entity, Attribute, Relationship                          │
│  • Cardinality: 1:1, 1:N, M:N                                         │
│                                                                         │
│  UML:                                                                   │
│  • Use Case Diagram: Interaksi user-sistem                            │
│  • Class Diagram: Struktur class dan relasi                           │
│  • Sequence Diagram: Interaksi objek dalam waktu                      │
│  • Activity Diagram: Alur aktivitas/workflow                          │
│                                                                         │
│  PEMILIHAN DIAGRAM:                                                     │
│  • Data flow/proses → DFD                                             │
│  • Database design → ERD                                              │
│  • Requirements → Use Case                                            │
│  • System design (OOP) → Class Diagram                                │
│  • Interaksi/sequence → Sequence Diagram                              │
│  • Workflow/proses → Activity Diagram                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Buat Context Diagram dan Level 1 DFD untuk sistem perpustakaan!

2. Buat ERD untuk sistem rental mobil dengan entitas:
   Customer, Car, Rental, Payment!

3. Buat Use Case Diagram untuk sistem ATM!

4. Buat Class Diagram untuk sistem e-learning!

5. Buat Activity Diagram untuk proses registrasi mahasiswa baru!
```

---

## 13. Referensi

1. Kendall & Kendall - Systems Analysis and Design
2. Dennis, Wixom, Roth - Systems Analysis and Design

---

## 14. Topik Selanjutnya

**Metodologi Pengembangan SI (SDLC)**
- Waterfall
- Agile
- Spiral
- Prototyping
