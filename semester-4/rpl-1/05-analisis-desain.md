# Analisis dan Desain Berorientasi Objek
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** object-oriented, OOA, OOD, class, object, encapsulation, inheritance, polymorphism, CRC cards

---

## 1. Pendahuluan

```
ANALISIS DAN DESAIN BERORIENTASI OBJEK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU OBJECT-ORIENTED?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Paradigma yang memandang sistem sebagai kumpulan OBJEK       │   │
│  │   yang saling berinteraksi, dimana setiap objek memiliki       │   │
│  │   DATA (atribut) dan PERILAKU (method)"                         │   │
│  │                                                                  │   │
│  │       ┌──────────────────┐                                      │   │
│  │       │      Object      │                                      │   │
│  │       │  ┌────────────┐  │                                      │   │
│  │       │  │  Attributes│  │ ← Data (state)                      │   │
│  │       │  └────────────┘  │                                      │   │
│  │       │  ┌────────────┐  │                                      │   │
│  │       │  │  Methods   │  │ ← Behavior (operations)             │   │
│  │       │  └────────────┘  │                                      │   │
│  │       └──────────────────┘                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OOA vs OOD:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  OOA (Object-Oriented Analysis)                                │    │
│  │  • Fokus pada PROBLEM DOMAIN                                   │    │
│  │  • "APA yang harus dilakukan sistem?"                         │    │
│  │  • Mengidentifikasi objek dari dunia nyata                    │    │
│  │                                                                 │    │
│  │  OOD (Object-Oriented Design)                                  │    │
│  │  • Fokus pada SOLUTION DOMAIN                                  │    │
│  │  • "BAGAIMANA sistem akan diimplementasikan?"                 │    │
│  │  • Merancang class, interface, relasi                         │    │
│  │                                                                 │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar OOP                                          │
│  • Mampu mengidentifikasi class dan object                            │
│  • Memahami prinsip-prinsip OOD                                       │
│  • Mengenal CRC Cards                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar OOP

```
KONSEP DASAR OBJECT-ORIENTED PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CLASS                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BLUEPRINT atau TEMPLATE untuk membuat objek                   │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────┐                               │   │
│  │  │          Car               │  ← Class Name                  │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  - brand: String           │                                │   │
│  │  │  - model: String           │  ← Attributes                  │   │
│  │  │  - year: int               │                                │   │
│  │  │  - speed: int              │                                │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  + start()                 │                                │   │
│  │  │  + accelerate()            │  ← Methods                     │   │
│  │  │  + brake()                 │                                │   │
│  │  │  + getSpeed(): int         │                                │   │
│  │  └─────────────────────────────┘                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. OBJECT                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INSTANCE dari class, entitas nyata dengan state tertentu      │   │
│  │                                                                  │   │
│  │  Class: Car                                                     │   │
│  │         │                                                       │   │
│  │         ├──► myCar: Car           yourCar: Car                 │   │
│  │         │    brand = "Toyota"      brand = "Honda"              │   │
│  │         │    model = "Camry"       model = "Civic"              │   │
│  │         │    year = 2023           year = 2022                  │   │
│  │         │    speed = 0             speed = 60                   │   │
│  │         │                                                       │   │
│  │         └──► Objek memiliki STATE dan IDENTITY unik            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. ATTRIBUTE (Property/Field)                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Data yang dimiliki oleh objek (state)                         │   │
│  │  • Instance attribute: milik setiap objek                      │   │
│  │  • Class attribute (static): shared oleh semua objek          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. METHOD (Operation/Function)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Perilaku atau aksi yang dapat dilakukan objek                 │   │
│  │  • Constructor: inisialisasi objek                             │   │
│  │  • Getter/Setter: akses atribut                                │   │
│  │  • Business methods: logika utama                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pilar OOP

```
EMPAT PILAR OOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ENCAPSULATION (Enkapsulasi)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menyembunyikan implementasi internal dan hanya               │   │
│  │   mengekspos interface yang diperlukan"                         │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────┐                               │   │
│  │  │     BankAccount             │                               │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  - balance: double          │ ← PRIVATE (hidden)            │   │
│  │  │  - accountNumber: String    │                               │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  + deposit(amount)          │ ← PUBLIC (accessible)         │   │
│  │  │  + withdraw(amount)         │                               │   │
│  │  │  + getBalance(): double     │                               │   │
│  │  └─────────────────────────────┘                               │   │
│  │                                                                  │   │
│  │  Access Modifiers:                                              │   │
│  │  • private (-) : hanya diakses dari dalam class               │   │
│  │  • protected (#): diakses oleh subclass                       │   │
│  │  • public (+)  : diakses dari mana saja                       │   │
│  │                                                                  │   │
│  │  Manfaat: Data hiding, modularity, maintainability            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INHERITANCE (Pewarisan)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Class dapat MEWARISI atribut dan method dari class lain"     │   │
│  │                                                                  │   │
│  │       ┌──────────────┐                                         │   │
│  │       │   Vehicle    │  ← Parent/Superclass/Base               │   │
│  │       │  - brand     │                                         │   │
│  │       │  - speed     │                                         │   │
│  │       │  + start()   │                                         │   │
│  │       └──────┬───────┘                                         │   │
│  │              │ extends                                         │   │
│  │       ┌──────┴───────┐                                         │   │
│  │       │              │                                         │   │
│  │  ┌────▼─────┐  ┌─────▼────┐                                   │   │
│  │  │   Car    │  │Motorcycle│ ← Child/Subclass/Derived          │   │
│  │  │ - doors  │  │ - cc     │                                   │   │
│  │  │ + honk() │  │ + wheelie│                                   │   │
│  │  └──────────┘  └──────────┘                                   │   │
│  │                                                                  │   │
│  │  Car dan Motorcycle MEWARISI brand, speed, dan start()         │   │
│  │  dari Vehicle                                                   │   │
│  │                                                                  │   │
│  │  Jenis:                                                         │   │
│  │  • Single inheritance: satu parent                             │   │
│  │  • Multiple inheritance: beberapa parent (via interface)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```
EMPAT PILAR OOP (lanjutan)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  3. POLYMORPHISM (Polimorfisme)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Objek dapat memiliki BANYAK BENTUK"                          │   │
│  │  "Method yang sama dapat berperilaku berbeda"                  │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │       ┌──────────────┐                                         │   │
│  │       │    Shape     │                                         │   │
│  │       │ + draw()     │                                         │   │
│  │       │ + getArea()  │                                         │   │
│  │       └──────┬───────┘                                         │   │
│  │              │                                                  │   │
│  │       ┌──────┴──────────┬──────────────┐                       │   │
│  │       ▼                 ▼              ▼                       │   │
│  │  ┌─────────┐      ┌─────────┐    ┌──────────┐                 │   │
│  │  │ Circle  │      │Rectangle│    │ Triangle │                 │   │
│  │  │ + draw()│      │ + draw()│    │ + draw() │                 │   │
│  │  │ πr²     │      │  l x w  │    │ ½ x b x h│                 │   │
│  │  └─────────┘      └─────────┘    └──────────┘                 │   │
│  │                                                                  │   │
│  │  Shape shape1 = new Circle();                                  │   │
│  │  Shape shape2 = new Rectangle();                               │   │
│  │                                                                  │   │
│  │  shape1.draw();  // Draws circle                               │   │
│  │  shape2.draw();  // Draws rectangle                            │   │
│  │                                                                  │   │
│  │  JENIS:                                                         │   │
│  │  • Method Overriding: subclass override method parent         │   │
│  │  • Method Overloading: method sama, parameter beda            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. ABSTRACTION (Abstraksi)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menyembunyikan kompleksitas dan hanya menunjukkan           │   │
│  │   fitur yang relevan"                                          │   │
│  │                                                                  │   │
│  │  ABSTRACT CLASS:                                                │   │
│  │  ┌─────────────────────────────┐                               │   │
│  │  │  <<abstract>>               │                               │   │
│  │  │     Animal                  │                               │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  + eat()                    │ ← konkret method              │   │
│  │  │  + makeSound() {abstract}   │ ← abstract method            │   │
│  │  └─────────────────────────────┘                               │   │
│  │                                                                  │   │
│  │  INTERFACE:                                                     │   │
│  │  ┌─────────────────────────────┐                               │   │
│  │  │  <<interface>>              │                               │   │
│  │  │     Flyable                 │                               │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  + fly()                    │ ← semua method abstract      │   │
│  │  │  + land()                   │                               │   │
│  │  └─────────────────────────────┘                               │   │
│  │                                                                  │   │
│  │  • Abstract class: bisa punya implementasi partial            │   │
│  │  • Interface: kontrak tanpa implementasi                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Relasi Antar Class

```
RELASI ANTAR CLASS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ASSOCIATION (Asosiasi)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hubungan struktural yang menunjukkan objek terhubung          │   │
│  │                                                                  │   │
│  │  ┌──────────┐           ┌──────────┐                           │   │
│  │  │ Student  │───────────│  Course  │                           │   │
│  │  └──────────┘    *   *  └──────────┘                           │   │
│  │                                                                  │   │
│  │  Student "enrolls in" Course                                   │   │
│  │  Multiplicity: * (many to many)                                │   │
│  │                                                                  │   │
│  │  MULTIPLICITY NOTATIONS:                                        │   │
│  │  • 1    : exactly one                                          │   │
│  │  • 0..1 : zero or one (optional)                               │   │
│  │  • *    : zero or more                                         │   │
│  │  • 1..* : one or more                                          │   │
│  │  • m..n : between m and n                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. AGGREGATION (Agregasi)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Has-A" relationship, WEAK ownership                          │   │
│  │  Part bisa exist tanpa whole                                   │   │
│  │                                                                  │   │
│  │  ┌──────────┐           ┌──────────┐                           │   │
│  │  │Department│◇──────────│ Employee │                           │   │
│  │  └──────────┘    1   *  └──────────┘                           │   │
│  │                                                                  │   │
│  │  Department "has" Employees                                    │   │
│  │  Jika Department dihapus, Employee masih exist                │   │
│  │                                                                  │   │
│  │  Simbol: ◇ (diamond kosong) di sisi whole                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. COMPOSITION (Komposisi)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Has-A" relationship, STRONG ownership                        │   │
│  │  Part tidak bisa exist tanpa whole                             │   │
│  │                                                                  │   │
│  │  ┌──────────┐           ┌──────────┐                           │   │
│  │  │  House   │◆──────────│   Room   │                           │   │
│  │  └──────────┘    1   *  └──────────┘                           │   │
│  │                                                                  │   │
│  │  House "contains" Rooms                                        │   │
│  │  Jika House dihapus, Room juga dihapus                        │   │
│  │                                                                  │   │
│  │  Simbol: ◆ (diamond filled) di sisi whole                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. DEPENDENCY (Ketergantungan)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Class A MENGGUNAKAN class B (temporary)                       │   │
│  │                                                                  │   │
│  │  ┌──────────┐           ┌──────────┐                           │   │
│  │  │ OrderSvc │- - - - - -│ PaymentGW│                           │   │
│  │  └──────────┘   uses    └──────────┘                           │   │
│  │                                                                  │   │
│  │  OrderService depends on PaymentGateway                        │   │
│  │  (untuk memproses pembayaran)                                  │   │
│  │                                                                  │   │
│  │  Simbol: - - - -> (dashed arrow)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. INHERITANCE (Generalization)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Is-A" relationship                                           │   │
│  │                                                                  │   │
│  │  ┌──────────┐                                                  │   │
│  │  │  Person  │                                                  │   │
│  │  └────△─────┘                                                  │   │
│  │       │                                                         │   │
│  │  ┌────┴────┐                                                   │   │
│  │  ▼         ▼                                                   │   │
│  │  ┌──────────┐  ┌──────────┐                                   │   │
│  │  │ Student  │  │ Teacher  │                                   │   │
│  │  └──────────┘  └──────────┘                                   │   │
│  │                                                                  │   │
│  │  Student IS A Person, Teacher IS A Person                     │   │
│  │                                                                  │   │
│  │  Simbol: ─▷ (hollow triangle arrow)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Identifikasi Class

```
IDENTIFIKASI CLASS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEKNIK IDENTIFIKASI CLASS:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. NOUN ANALYSIS (Analisis Kata Benda)                        │   │
│  │                                                                  │   │
│  │  Dari requirements/use case, identifikasi KATA BENDA:          │   │
│  │                                                                  │   │
│  │  "Customer dapat membeli Product dari Toko Online.             │   │
│  │   Customer menambahkan Product ke Shopping Cart.               │   │
│  │   Setelah Checkout, Order akan diproses dan Payment            │   │
│  │   akan diverifikasi oleh Payment Gateway."                     │   │
│  │                                                                  │   │
│  │  KANDIDAT CLASS:                                                │   │
│  │  ✓ Customer                                                    │   │
│  │  ✓ Product                                                     │   │
│  │  ✓ Shopping Cart                                               │   │
│  │  ✓ Order                                                       │   │
│  │  ✓ Payment                                                     │   │
│  │  ? Toko Online → bisa jadi sistem, bukan class                │   │
│  │  ? Payment Gateway → external system                          │   │
│  │                                                                  │   │
│  │  2. VERB ANALYSIS (Analisis Kata Kerja)                        │   │
│  │                                                                  │   │
│  │  Kata kerja → potensial jadi METHOD                           │   │
│  │  • "membeli" → Customer.purchase()                            │   │
│  │  • "menambahkan" → Cart.addItem()                             │   │
│  │  • "diproses" → Order.process()                               │   │
│  │  • "diverifikasi" → Payment.verify()                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FILTERING CANDIDATES:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  EXCLUDE jika:                                                  │   │
│  │  ✗ Terlalu umum (System, Data)                                │   │
│  │  ✗ Redundant (Customer vs User → pilih satu)                  │   │
│  │  ✗ Atribut, bukan class (Name, Price)                         │   │
│  │  ✗ External system (Payment Gateway)                          │   │
│  │  ✗ Implementation detail (Database, File)                     │   │
│  │                                                                  │   │
│  │  INCLUDE jika:                                                  │   │
│  │  ✓ Memiliki atribut yang dapat disimpan                       │   │
│  │  ✓ Memiliki behavior yang jelas                               │   │
│  │  ✓ Relevan dengan problem domain                              │   │
│  │  ✓ Perlu ditrack/managed oleh sistem                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. CRC Cards

```
CRC CARDS (Class-Responsibility-Collaborator)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU CRC CARDS?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Teknik brainstorming untuk mengidentifikasi class,            │   │
│  │  responsibilities, dan collaborators                           │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh Kent Beck dan Ward Cunningham               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMAT CRC CARD:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  CLASS NAME: ShoppingCart                              │    │   │
│  │  ├────────────────────────────┬───────────────────────────┤    │   │
│  │  │  RESPONSIBILITIES          │  COLLABORATORS            │    │   │
│  │  ├────────────────────────────┼───────────────────────────┤    │   │
│  │  │  • Add item to cart        │  Product                  │    │   │
│  │  │  • Remove item from cart   │  Product                  │    │   │
│  │  │  • Calculate total         │  Product                  │    │   │
│  │  │  • Apply discount          │  Discount                 │    │   │
│  │  │  • Clear cart              │                           │    │   │
│  │  │  • Get item count          │                           │    │   │
│  │  └────────────────────────────┴───────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH CRC CARDS UNTUK E-COMMERCE:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  CLASS: Customer                                         │  │   │
│  │  ├────────────────────────────┬─────────────────────────────┤  │   │
│  │  │  RESPONSIBILITIES          │  COLLABORATORS              │  │   │
│  │  ├────────────────────────────┼─────────────────────────────┤  │   │
│  │  │  • Register account        │                             │  │   │
│  │  │  • Login/Logout            │                             │  │   │
│  │  │  • Update profile          │                             │  │   │
│  │  │  • View order history      │  Order                      │  │   │
│  │  │  • Manage addresses        │  Address                    │  │   │
│  │  └────────────────────────────┴─────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  CLASS: Order                                            │  │   │
│  │  ├────────────────────────────┬─────────────────────────────┤  │   │
│  │  │  RESPONSIBILITIES          │  COLLABORATORS              │  │   │
│  │  ├────────────────────────────┼─────────────────────────────┤  │   │
│  │  │  • Create order            │  Customer, ShoppingCart     │  │   │
│  │  │  • Calculate totals        │  OrderItem                  │  │   │
│  │  │  • Update status           │                             │  │   │
│  │  │  • Apply shipping          │  ShippingMethod             │  │   │
│  │  │  • Process payment         │  Payment                    │  │   │
│  │  └────────────────────────────┴─────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  CLASS: Product                                          │  │   │
│  │  ├────────────────────────────┬─────────────────────────────┤  │   │
│  │  │  RESPONSIBILITIES          │  COLLABORATORS              │  │   │
│  │  ├────────────────────────────┼─────────────────────────────┤  │   │
│  │  │  • Store product info      │                             │  │   │
│  │  │  • Check availability      │  Inventory                  │  │   │
│  │  │  • Get price               │                             │  │   │
│  │  │  • Update stock            │  Inventory                  │  │   │
│  │  │  • Display details         │  Category                   │  │   │
│  │  └────────────────────────────┴─────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARA MENGGUNAKAN CRC CARDS:                                            │
│  1. Identifikasi kandidat class dari requirements                     │
│  2. Buat satu card per class                                          │
│  3. Brainstorm responsibilities (apa yang class lakukan)              │
│  4. Identifikasi collaborators (class mana yang dibutuhkan)           │
│  5. Role-play scenarios untuk validasi                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Prinsip Desain OOD

```
SOLID PRINCIPLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  S - SINGLE RESPONSIBILITY PRINCIPLE (SRP)                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Sebuah class hanya boleh memiliki SATU alasan untuk berubah" │   │
│  │                                                                  │   │
│  │  BAD:                              GOOD:                        │   │
│  │  ┌──────────────┐                  ┌──────────────┐            │   │
│  │  │   Employee   │                  │   Employee   │            │   │
│  │  │ + calcPay()  │                  │ + getName()  │            │   │
│  │  │ + saveDB()   │        →         │ + getSalary()│            │   │
│  │  │ + genReport()│                  └──────────────┘            │   │
│  │  └──────────────┘                  ┌──────────────┐            │   │
│  │                                    │ EmployeeRepo │            │   │
│  │  Satu class, 3 tanggung           │ + save()     │            │   │
│  │  jawab berbeda = BAD              └──────────────┘            │   │
│  │                                    ┌──────────────┐            │   │
│  │                                    │ ReportGen    │            │   │
│  │                                    │ + generate() │            │   │
│  │                                    └──────────────┘            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  O - OPEN/CLOSED PRINCIPLE (OCP)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "OPEN for extension, CLOSED for modification"                  │   │
│  │                                                                  │   │
│  │  Gunakan abstraction dan polymorphism                          │   │
│  │  Tambah fitur = tambah class baru, bukan ubah class lama       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  L - LISKOV SUBSTITUTION PRINCIPLE (LSP)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Objek dari superclass harus bisa diganti dengan objek        │   │
│  │   dari subclass tanpa merusak program"                          │   │
│  │                                                                  │   │
│  │  Bird bird = new Penguin();                                    │   │
│  │  bird.fly();  // Penguin tidak bisa terbang! LSP violated      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  I - INTERFACE SEGREGATION PRINCIPLE (ISP)                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Client tidak boleh dipaksa bergantung pada interface         │   │
│  │   yang tidak digunakannya"                                      │   │
│  │                                                                  │   │
│  │  Lebih baik banyak interface kecil daripada satu besar        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  D - DEPENDENCY INVERSION PRINCIPLE (DIP)                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "High-level modules tidak boleh bergantung pada low-level    │   │
│  │   modules. Keduanya harus bergantung pada abstraction."         │   │
│  │                                                                  │   │
│  │  Depend on abstractions, not concretions                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Prinsip Desain Tambahan

```
PRINSIP DESAIN TAMBAHAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DRY - DON'T REPEAT YOURSELF                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Setiap potongan knowledge harus memiliki satu representasi  │   │
│  │   yang authoritative, unambiguous dalam sistem"                 │   │
│  │                                                                  │   │
│  │  • Hindari duplikasi kode                                      │   │
│  │  • Extract ke method/class yang reusable                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KISS - KEEP IT SIMPLE, STUPID                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Kesederhanaan adalah kunci"                                  │   │
│  │                                                                  │   │
│  │  • Jangan over-engineer                                        │   │
│  │  • Solusi paling sederhana biasanya yang terbaik              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  YAGNI - YOU AIN'T GONNA NEED IT                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jangan buat fitur sampai benar-benar dibutuhkan"             │   │
│  │                                                                  │   │
│  │  • Hindari premature optimization                              │   │
│  │  • Fokus pada kebutuhan saat ini                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COUPLING & COHESION                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  COHESION (Keterpaduan):                                        │   │
│  │  Seberapa erat hubungan elemen dalam satu module               │   │
│  │  → Tinggi = GOOD (elemen terkait erat)                        │   │
│  │                                                                  │   │
│  │  COUPLING (Ketergantungan):                                     │   │
│  │  Seberapa erat ketergantungan antar module                     │   │
│  │  → Rendah = GOOD (module independen)                          │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │  IDEAL:  HIGH COHESION + LOW COUPLING                   │   │   │
│  │  │                                                          │   │   │
│  │  │  ┌─────────┐     ┌─────────┐     ┌─────────┐            │   │   │
│  │  │  │ Module A│     │ Module B│     │ Module C│            │   │   │
│  │  │  │ ████████│     │ ████████│     │ ████████│            │   │   │
│  │  │  │ ████████│─────│ ████████│─────│ ████████│            │   │   │
│  │  │  │ ████████│     │ ████████│     │ ████████│            │   │   │
│  │  │  └─────────┘     └─────────┘     └─────────┘            │   │   │
│  │  │    High            Loose           High                  │   │   │
│  │  │   Cohesion        Coupling        Cohesion               │   │   │
│  │  │                                                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OBJECT-ORIENTED:                                                       │
│  • Paradigma yang memandang sistem sebagai kumpulan objek             │
│  • OOA: fokus problem domain (apa)                                    │
│  • OOD: fokus solution domain (bagaimana)                             │
│                                                                         │
│  KONSEP DASAR:                                                          │
│  • Class: blueprint untuk membuat objek                               │
│  • Object: instance dari class dengan state tertentu                  │
│  • Attribute: data yang dimiliki objek                                │
│  • Method: perilaku/operasi objek                                     │
│                                                                         │
│  EMPAT PILAR OOP:                                                       │
│  • Encapsulation: menyembunyikan implementasi                         │
│  • Inheritance: pewarisan atribut dan method                          │
│  • Polymorphism: objek banyak bentuk                                  │
│  • Abstraction: menyembunyikan kompleksitas                           │
│                                                                         │
│  RELASI ANTAR CLASS:                                                    │
│  • Association, Aggregation (◇), Composition (◆)                      │
│  • Dependency (- - ->), Inheritance (─▷)                              │
│                                                                         │
│  CRC CARDS:                                                             │
│  • Class - Responsibility - Collaborator                              │
│  • Teknik brainstorming untuk identifikasi desain                     │
│                                                                         │
│  SOLID PRINCIPLES:                                                      │
│  • Single Responsibility, Open/Closed                                 │
│  • Liskov Substitution, Interface Segregation                         │
│  • Dependency Inversion                                               │
│                                                                         │
│  PRINSIP TAMBAHAN:                                                      │
│  • DRY, KISS, YAGNI                                                   │
│  • High Cohesion + Low Coupling                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan empat pilar OOP dan berikan contoh masing-masing!

2. Apa perbedaan antara Aggregation dan Composition?
   Berikan contoh dunia nyata!

3. Dari deskripsi berikut, identifikasi kandidat CLASS:
   "Mahasiswa mendaftar mata kuliah yang diajar oleh Dosen.
    Setiap mata kuliah memiliki jadwal di ruang kelas tertentu.
    Mahasiswa dapat melihat nilai dari setiap mata kuliah."

4. Buatlah CRC Cards untuk 3 class utama sistem "Rental Mobil Online"!

5. Jelaskan SOLID principles dan berikan contoh pelanggaran
   Single Responsibility Principle!

6. Apa yang dimaksud dengan "High Cohesion, Low Coupling"?
   Mengapa ini penting dalam desain software?

7. Identifikasi relasi (association, aggregation, composition,
   inheritance) untuk class-class berikut:
   - University ─ Department
   - Vehicle ─ Car
   - Book ─ Chapter
   - Customer ─ Order
```

---

## 11. Referensi

1. Booch, G. - Object-Oriented Analysis and Design with Applications
2. Larman, C. - Applying UML and Patterns
3. Martin, R.C. - Clean Code, Clean Architecture
4. Gamma, E. et al. - Design Patterns

---

## 12. Topik Selanjutnya

**UML Diagrams**
- Class Diagram
- Sequence Diagram
- Activity Diagram
