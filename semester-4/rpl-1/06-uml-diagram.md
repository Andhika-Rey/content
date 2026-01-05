# UML Diagrams
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** UML, class diagram, sequence diagram, activity diagram, state diagram, modeling

---

## 1. Pendahuluan

```
UNIFIED MODELING LANGUAGE (UML)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU UML?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Bahasa pemodelan standar untuk VISUALISASI, SPESIFIKASI,     │   │
│  │   KONSTRUKSI, dan DOKUMENTASI artefak sistem software"          │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh:                                             │   │
│  │  • Grady Booch (Booch method)                                  │   │
│  │  • James Rumbaugh (OMT)                                        │   │
│  │  • Ivar Jacobson (OOSE)                                        │   │
│  │                                                                  │   │
│  │  Unified pada 1997, dikelola oleh OMG (Object Management Group)│   │
│  │  Versi saat ini: UML 2.5                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KATEGORI DIAGRAM UML:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    UML DIAGRAMS                                 │   │
│  │                         │                                       │   │
│  │          ┌──────────────┴──────────────┐                       │   │
│  │          ▼                             ▼                       │   │
│  │  ┌────────────────┐          ┌────────────────┐               │   │
│  │  │   STRUCTURE    │          │   BEHAVIOR     │               │   │
│  │  │   DIAGRAMS     │          │   DIAGRAMS     │               │   │
│  │  ├────────────────┤          ├────────────────┤               │   │
│  │  │ • Class        │          │ • Use Case     │               │   │
│  │  │ • Object       │          │ • Activity     │               │   │
│  │  │ • Component    │          │ • State Machine│               │   │
│  │  │ • Deployment   │          │ • Sequence     │               │   │
│  │  │ • Package      │          │ • Communication│               │   │
│  │  │ • Composite    │          │ • Timing       │               │   │
│  │  └────────────────┘          └────────────────┘               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Mampu membuat Class Diagram                                        │
│  • Mampu membuat Sequence Diagram                                     │
│  • Mampu membuat Activity Diagram                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Class Diagram

```
CLASS DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU CLASS DIAGRAM?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Diagram STRUKTUR yang menggambarkan:                          │   │
│  │  • Class-class dalam sistem                                    │   │
│  │  • Atribut dan method setiap class                            │   │
│  │  • Relasi antar class                                         │   │
│  │                                                                  │   │
│  │  Diagram paling UMUM digunakan dalam OO development           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI CLASS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────┐                           │   │
│  │  │          ClassName              │  ← Nama Class             │   │
│  │  ├─────────────────────────────────┤                           │   │
│  │  │  - privateAttr: type            │                           │   │
│  │  │  # protectedAttr: type          │  ← Attributes             │   │
│  │  │  + publicAttr: type             │                           │   │
│  │  │  ~ packageAttr: type            │                           │   │
│  │  ├─────────────────────────────────┤                           │   │
│  │  │  + publicMethod(): returnType   │                           │   │
│  │  │  - privateMethod(param: type)   │  ← Methods                │   │
│  │  │  # protectedMethod()            │                           │   │
│  │  └─────────────────────────────────┘                           │   │
│  │                                                                  │   │
│  │  VISIBILITY:                                                    │   │
│  │  • + public   : dapat diakses dari mana saja                  │   │
│  │  • - private  : hanya dari dalam class                        │   │
│  │  • # protected: dari class dan subclass                       │   │
│  │  • ~ package  : dari package yang sama                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NOTASI TAMBAHAN:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STATIC (underline):                                            │   │
│  │  ┌─────────────────────────────┐                               │   │
│  │  │         Config              │                               │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  + instance: Config         │  ← static attribute          │   │
│  │  ├─────────────────────────────┤                (underlined)   │   │
│  │  │  + getInstance(): Config    │  ← static method             │   │
│  │  └─────────────────────────────┘                               │   │
│  │                                                                  │   │
│  │  ABSTRACT (italic atau <<abstract>>):                          │   │
│  │  ┌─────────────────────────────┐                               │   │
│  │  │      <<abstract>>           │                               │   │
│  │  │         Shape               │                               │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  + draw() {abstract}        │                               │   │
│  │  └─────────────────────────────┘                               │   │
│  │                                                                  │   │
│  │  INTERFACE (<<interface>>):                                     │   │
│  │  ┌─────────────────────────────┐                               │   │
│  │  │      <<interface>>          │                               │   │
│  │  │        Comparable           │                               │   │
│  │  ├─────────────────────────────┤                               │   │
│  │  │  + compareTo(o: Object): int│                               │   │
│  │  └─────────────────────────────┘                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Relasi pada Class Diagram

```
RELASI PADA CLASS DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ASSOCIATION                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐                      ┌──────────┐                │   │
│  │  │ Student  │──────────────────────│  Course  │                │   │
│  │  └──────────┘  enrolls    *     *  └──────────┘                │   │
│  │                                                                  │   │
│  │  • Garis lurus tanpa panah (bidirectional)                     │   │
│  │  • Bisa unidirectional (dengan panah ─►)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. AGGREGATION (Has-A, weak)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐                      ┌──────────┐                │   │
│  │  │Department│◇───────────────────── │ Employee │                │   │
│  │  └──────────┘ contains    1     *  └──────────┘                │   │
│  │                                                                  │   │
│  │  • Diamond KOSONG di sisi whole                                │   │
│  │  • Part bisa exist tanpa whole                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. COMPOSITION (Has-A, strong)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐                      ┌──────────┐                │   │
│  │  │  Order   │◆───────────────────── │OrderItem │                │   │
│  │  └──────────┘ contains    1     *  └──────────┘                │   │
│  │                                                                  │   │
│  │  • Diamond FILLED di sisi whole                                │   │
│  │  • Part tidak bisa exist tanpa whole                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. INHERITANCE (Is-A)                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           ┌──────────┐                                         │   │
│  │           │  Person  │                                         │   │
│  │           └────△─────┘                                         │   │
│  │                │                                                │   │
│  │        ┌───────┴───────┐                                       │   │
│  │        ▼               ▼                                       │   │
│  │   ┌──────────┐   ┌──────────┐                                 │   │
│  │   │ Student  │   │ Teacher  │                                 │   │
│  │   └──────────┘   └──────────┘                                 │   │
│  │                                                                  │   │
│  │  • Panah dengan hollow triangle ─▷                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. REALIZATION (Interface Implementation)                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        ┌─────────────────┐                                     │   │
│  │        │  <<interface>>  │                                     │   │
│  │        │    Comparable   │                                     │   │
│  │        └────────△────────┘                                     │   │
│  │                 │                                               │   │
│  │                 │ (dashed line)                                │   │
│  │                 │                                               │   │
│  │        ┌────────┴────────┐                                     │   │
│  │        │     Student     │                                     │   │
│  │        └─────────────────┘                                     │   │
│  │                                                                  │   │
│  │  • Dashed line dengan hollow triangle - - ▷                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  6. DEPENDENCY                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐                      ┌──────────┐                │   │
│  │  │ OrderSvc │- - - - - - - - - - ► │PaymentGW │                │   │
│  │  └──────────┘      <<uses>>        └──────────┘                │   │
│  │                                                                  │   │
│  │  • Dashed line dengan arrow - - ►                             │   │
│  │  • Temporary dependency                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Contoh Class Diagram

```
CONTOH: CLASS DIAGRAM E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                           E-COMMERCE SYSTEM                             │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │    ┌─────────────────┐                                           │ │
│  │    │     Person      │                                           │ │
│  │    ├─────────────────┤                                           │ │
│  │    │ - id: int       │                                           │ │
│  │    │ - name: String  │                                           │ │
│  │    │ - email: String │                                           │ │
│  │    ├─────────────────┤                                           │ │
│  │    │ + getName()     │                                           │ │
│  │    │ + getEmail()    │                                           │ │
│  │    └────────△────────┘                                           │ │
│  │             │                                                     │ │
│  │    ┌────────┴────────┐                                           │ │
│  │    ▼                 ▼                                           │ │
│  │ ┌─────────────────┐  ┌─────────────────┐                        │ │
│  │ │    Customer     │  │      Admin      │                        │ │
│  │ ├─────────────────┤  ├─────────────────┤                        │ │
│  │ │ - addresses: [] │  │ - role: String  │                        │ │
│  │ │ - loyaltyPts    │  ├─────────────────┤                        │ │
│  │ ├─────────────────┤  │ + manageProduct()│                       │ │
│  │ │ + placeOrder()  │  │ + manageOrder() │                        │ │
│  │ │ + addAddress()  │  └─────────────────┘                        │ │
│  │ └───────┬─────────┘                                              │ │
│  │         │ places                                                 │ │
│  │         │ 1                                                      │ │
│  │         ▼ *                                                      │ │
│  │ ┌─────────────────┐              ┌─────────────────┐            │ │
│  │ │      Order      │◆─────────────│    OrderItem    │            │ │
│  │ ├─────────────────┤   contains   ├─────────────────┤            │ │
│  │ │ - orderId: int  │   1       *  │ - quantity: int │            │ │
│  │ │ - orderDate     │              │ - unitPrice     │            │ │
│  │ │ - status        │              ├─────────────────┤            │ │
│  │ │ - totalAmount   │              │ + getSubtotal() │            │ │
│  │ ├─────────────────┤              └────────┬────────┘            │ │
│  │ │ + calcTotal()   │                       │                      │ │
│  │ │ + updateStatus()│                       │ refers to            │ │
│  │ └────────┬────────┘                       │ *                    │ │
│  │          │                                ▼ 1                    │ │
│  │          │ uses              ┌─────────────────┐                │ │
│  │          │ *                 │     Product     │                │ │
│  │          ▼ 1                 ├─────────────────┤                │ │
│  │ ┌─────────────────┐          │ - productId     │                │ │
│  │ │     Payment     │          │ - name          │                │ │
│  │ ├─────────────────┤          │ - price         │                │ │
│  │ │ - paymentId     │          │ - stock         │                │ │
│  │ │ - amount        │          ├─────────────────┤                │ │
│  │ │ - method        │          │ + getDetails()  │◇───────┐       │ │
│  │ │ - status        │          │ + updateStock() │        │       │ │
│  │ ├─────────────────┤          └─────────────────┘        │       │ │
│  │ │ + process()     │                                     │       │ │
│  │ │ + refund()      │                               1     ▼ *     │ │
│  │ └─────────────────┘          ┌─────────────────┐                │ │
│  │                              │    Category     │                │ │
│  │                              ├─────────────────┤                │ │
│  │                              │ - categoryId    │                │ │
│  │                              │ - name          │                │ │
│  │                              └─────────────────┘                │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Sequence Diagram

```
SEQUENCE DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SEQUENCE DIAGRAM?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Diagram PERILAKU yang menggambarkan:                          │   │
│  │  • INTERAKSI antar objek dalam urutan WAKTU                    │   │
│  │  • Pesan yang dikirim antar objek                              │   │
│  │  • Fokus pada "BAGAIMANA" suatu fungsionalitas bekerja         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ELEMEN SEQUENCE DIAGRAM:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ACTOR/OBJECT (Lifeline)                                     │   │
│  │     ┌─────────┐                                                 │   │
│  │     │:Customer│  ← Object dengan nama dan class                │   │
│  │     └────┬────┘                                                 │   │
│  │          │                                                       │   │
│  │          │  ← Lifeline (dashed vertical line)                  │   │
│  │          │                                                       │   │
│  │          ▼                                                       │   │
│  │                                                                  │   │
│  │  2. ACTIVATION BAR (Execution Specification)                    │   │
│  │          │                                                       │   │
│  │          ┌┐  ← Object sedang aktif/executing                   │   │
│  │          ││                                                      │   │
│  │          ││                                                      │   │
│  │          └┘                                                      │   │
│  │          │                                                       │   │
│  │                                                                  │   │
│  │  3. MESSAGE TYPES:                                               │   │
│  │                                                                  │   │
│  │     ───────────►  Synchronous (solid arrow)                    │   │
│  │                   Sender menunggu response                      │   │
│  │                                                                  │   │
│  │     - - - - - - ►  Asynchronous (dashed arrow)                 │   │
│  │                    Sender tidak menunggu                        │   │
│  │                                                                  │   │
│  │     ◄─ ─ ─ ─ ─ ─   Return message (dashed)                    │   │
│  │                    Response dari method call                    │   │
│  │                                                                  │   │
│  │     ──────┐       Self-call                                    │   │
│  │           │       Object memanggil method sendiri              │   │
│  │     ◄─────┘                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh Sequence Diagram

```
CONTOH: SEQUENCE DIAGRAM - USER LOGIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│     User         :LoginForm      :AuthService     :UserRepo        :DB  │
│      │                │                │              │              │  │
│      │  1. open()     │                │              │              │  │
│      │───────────────►│                │              │              │  │
│      │                │                │              │              │  │
│      │  2. enter credentials           │              │              │  │
│      │───────────────►│                │              │              │  │
│      │                │                │              │              │  │
│      │                │  3. login(email, password)    │              │  │
│      │                │───────────────►│              │              │  │
│      │                │                │              │              │  │
│      │                │                │  4. findByEmail(email)      │  │
│      │                │                │─────────────►│              │  │
│      │                │                │              │              │  │
│      │                │                │              │  5. SELECT   │  │
│      │                │                │              │─────────────►│  │
│      │                │                │              │              │  │
│      │                │                │              │  6. user data │  │
│      │                │                │              │◄─ ─ ─ ─ ─ ─ ─│  │
│      │                │                │              │              │  │
│      │                │                │  7. User     │              │  │
│      │                │                │◄─ ─ ─ ─ ─ ─ ─│              │  │
│      │                │                │              │              │  │
│      │                │                │──┐ 8. validatePassword()    │  │
│      │                │                │  │                          │  │
│      │                │                │◄─┘                          │  │
│      │                │                │              │              │  │
│      │                │                │──┐ 9. createSession()       │  │
│      │                │                │  │                          │  │
│      │                │                │◄─┘                          │  │
│      │                │                │              │              │  │
│      │                │  10. AuthResult│              │              │  │
│      │                │◄─ ─ ─ ─ ─ ─ ─ ─│              │              │  │
│      │                │                │              │              │  │
│      │  11. redirect to dashboard      │              │              │  │
│      │◄─ ─ ─ ─ ─ ─ ─ ─│                │              │              │  │
│      │                │                │              │              │  │
│      ▼                ▼                ▼              ▼              ▼  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```
CONTOH: SEQUENCE DIAGRAM - CHECKOUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  :Customer    :CartPage    :OrderService   :PaymentGW    :EmailSvc     │
│      │            │             │               │             │         │
│      │ checkout() │             │               │             │         │
│      │───────────►│             │               │             │         │
│      │            │             │               │             │         │
│      │            │ createOrder(cart)           │             │         │
│      │            │────────────►│               │             │         │
│      │            │             │               │             │         │
│      │            │             │──┐            │             │         │
│      │            │             │  │ validate() │             │         │
│      │            │             │◄─┘            │             │         │
│      │            │             │               │             │         │
│      │            │             │──┐            │             │         │
│      │            │             │  │ calcTotal()│             │         │
│      │            │             │◄─┘            │             │         │
│      │            │             │               │             │         │
│      │            │             │ processPayment(amount)      │         │
│      │            │             │──────────────►│             │         │
│      │            │             │               │             │         │
│      │            │             │               │──┐          │         │
│      │            │             │               │  │ charge() │         │
│      │            │             │               │◄─┘          │         │
│      │            │             │               │             │         │
│      │            │             │  PaymentResult│             │         │
│      │            │             │◄─ ─ ─ ─ ─ ─ ─ │             │         │
│      │            │             │               │             │         │
│      │            │             │ sendConfirmation(order)     │         │
│      │            │             │────────────────────────────►│         │
│      │            │             │               │             │         │
│      │            │             │               │ emailSent   │         │
│      │            │             │◄─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │         │
│      │            │             │               │             │         │
│      │            │   Order     │               │             │         │
│      │            │◄─ ─ ─ ─ ─ ─ │               │             │         │
│      │            │             │               │             │         │
│      │ showSuccess│             │               │             │         │
│      │◄─ ─ ─ ─ ─ ─│             │               │             │         │
│      │            │             │               │             │         │
│      ▼            ▼             ▼               ▼             ▼         │
│                                                                         │
│  COMBINED FRAGMENTS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  opt [condition]  : Optional - execute if condition true       │   │
│  │  alt [if/else]    : Alternative - execute one of branches     │   │
│  │  loop [condition] : Loop - repeat while condition true        │   │
│  │  par              : Parallel - concurrent execution            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Activity Diagram

```
ACTIVITY DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU ACTIVITY DIAGRAM?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Diagram PERILAKU yang menggambarkan:                          │   │
│  │  • ALUR KERJA (workflow) atau proses bisnis                    │   │
│  │  • Urutan aktivitas dengan decision dan parallelism            │   │
│  │  • Mirip FLOWCHART tapi lebih powerful                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ELEMEN ACTIVITY DIAGRAM:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INITIAL NODE (Start)                                        │   │
│  │     ●  ← Titik awal                                            │   │
│  │                                                                  │   │
│  │  2. FINAL NODE (End)                                            │   │
│  │     ◉  ← Titik akhir (bullseye)                                │   │
│  │                                                                  │   │
│  │  3. ACTIVITY/ACTION                                              │   │
│  │     ┌───────────────────┐                                       │   │
│  │     │   Activity Name   │  ← Rounded rectangle                 │   │
│  │     └───────────────────┘                                       │   │
│  │                                                                  │   │
│  │  4. DECISION NODE                                                │   │
│  │         ◇  ← Diamond (seperti flowchart)                       │   │
│  │        / \                                                       │   │
│  │    [yes] [no]  ← Guard conditions                              │   │
│  │                                                                  │   │
│  │  5. MERGE NODE                                                   │   │
│  │       \   /                                                      │   │
│  │         ◇  ← Menggabungkan branches                            │   │
│  │                                                                  │   │
│  │  6. FORK (Split parallel)                                        │   │
│  │            │                                                     │   │
│  │     ═══════╪═══════  ← Horizontal bar                          │   │
│  │        /   │   \                                                 │   │
│  │                                                                  │   │
│  │  7. JOIN (Synchronize parallel)                                  │   │
│  │        \   │   /                                                 │   │
│  │     ═══════╪═══════  ← Menunggu semua selesai                  │   │
│  │            │                                                     │   │
│  │                                                                  │   │
│  │  8. SWIMLANE (Partition)                                         │   │
│  │     ┌─────────────┬─────────────┐                               │   │
│  │     │  Customer   │   System    │  ← Pembagian tanggung jawab  │   │
│  │     │             │             │                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh Activity Diagram

```
CONTOH: ACTIVITY DIAGRAM - ORDER PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│     Customer          │         System            │      Warehouse      │
│  ───────────────────────────────────────────────────────────────────── │
│                       │                           │                     │
│          ●            │                           │                     │
│          │            │                           │                     │
│          ▼            │                           │                     │
│  ┌───────────────┐    │                           │                     │
│  │ Browse Product│    │                           │                     │
│  └───────┬───────┘    │                           │                     │
│          │            │                           │                     │
│          ▼            │                           │                     │
│  ┌───────────────┐    │                           │                     │
│  │  Add to Cart  │    │                           │                     │
│  └───────┬───────┘    │                           │                     │
│          │            │                           │                     │
│          ▼            │                           │                     │
│         ◇             │                           │                     │
│        / \            │                           │                     │
│   [more]  [done]      │                           │                     │
│      │       │        │                           │                     │
│      │       ▼        │                           │                     │
│      │  ┌───────────────┐                         │                     │
│      │  │   Checkout    │                         │                     │
│      │  └───────┬───────┘                         │                     │
│      │          │─────────────────►               │                     │
│      │          │         ┌───────────────┐       │                     │
│      │          │         │ Validate Order│       │                     │
│      │          │         └───────┬───────┘       │                     │
│      │          │                 ▼               │                     │
│      │          │                ◇                │                     │
│      │          │               / \               │                     │
│      │          │       [valid]   [invalid]       │                     │
│      │          │          │          │           │                     │
│      │          │          │          ▼           │                     │
│      │          │          │   ┌───────────────┐  │                     │
│      │          │          │   │ Show Error    │  │                     │
│      │          │          │   └───────┬───────┘  │                     │
│      │◄─────────│──────────│───────────┘          │                     │
│      │          │          │                      │                     │
│      ▼          │          ▼                      │                     │
│  (back to       │  ┌───────────────┐              │                     │
│   browse)       │  │Process Payment│              │                     │
│                 │  └───────┬───────┘              │                     │
│                 │          │                      │                     │
│                 │    ══════╪══════  (FORK)        │                     │
│                 │      /   │   \                  │                     │
│                 │      │   │   │                  │                     │
│                 │      ▼   │   │──────────────────│─────►               │
│        ┌───────────────┐   │   │                  │  ┌───────────────┐  │
│        │  Send Email   │   │   │                  │  │ Prepare Item  │  │
│        └───────┬───────┘   │   │                  │  └───────┬───────┘  │
│                │           │   │                  │          │          │
│                │           ▼   │                  │          ▼          │
│                │   ┌───────────────┐              │  ┌───────────────┐  │
│                │   │ Update Stock  │              │  │  Ship Order   │  │
│                │   └───────┬───────┘              │  └───────┬───────┘  │
│                │           │                      │          │          │
│                │      \    │   /                  │◄─────────┘          │
│                │       ════╪════  (JOIN)          │                     │
│                │           │                      │                     │
│                │           ▼                      │                     │
│                │   ┌───────────────┐              │                     │
│                │   │ Update Order  │              │                     │
│                │   │   Status      │              │                     │
│                │   └───────┬───────┘              │                     │
│                │           │                      │                     │
│                │           ▼                      │                     │
│                │           ◉                      │                     │
│                │                                  │                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. State Machine Diagram

```
STATE MACHINE DIAGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU STATE MACHINE DIAGRAM?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Diagram PERILAKU yang menggambarkan:                          │   │
│  │  • STATE (keadaan) yang mungkin dimiliki objek                 │   │
│  │  • TRANSITIONS antar state                                     │   │
│  │  • Events yang memicu transisi                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ELEMEN STATE DIAGRAM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STATE                                                       │   │
│  │     ┌───────────────────┐                                       │   │
│  │     │    State Name     │  ← Rounded rectangle                 │   │
│  │     ├───────────────────┤                                       │   │
│  │     │ entry/ action     │  ← Optional activities               │   │
│  │     │ do/ activity      │                                       │   │
│  │     │ exit/ action      │                                       │   │
│  │     └───────────────────┘                                       │   │
│  │                                                                  │   │
│  │  2. TRANSITION                                                   │   │
│  │     ────────────────────►                                       │   │
│  │     event [guard] / action                                     │   │
│  │                                                                  │   │
│  │  3. INITIAL STATE                                               │   │
│  │     ●  ← Filled circle                                         │   │
│  │                                                                  │   │
│  │  4. FINAL STATE                                                 │   │
│  │     ◉  ← Bullseye                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: ORDER STATE MACHINE                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          ●                                                      │   │
│  │          │ create order                                        │   │
│  │          ▼                                                      │   │
│  │     ┌─────────┐                                                 │   │
│  │     │ PENDING │                                                 │   │
│  │     └────┬────┘                                                 │   │
│  │          │ payment received                                    │   │
│  │          ▼                                                      │   │
│  │     ┌─────────┐        cancel                                  │   │
│  │     │CONFIRMED│──────────────────────┐                         │   │
│  │     └────┬────┘                      │                         │   │
│  │          │ ship order                │                         │   │
│  │          ▼                           ▼                         │   │
│  │     ┌─────────┐               ┌───────────┐                    │   │
│  │     │ SHIPPED │               │ CANCELLED │                    │   │
│  │     └────┬────┘               └─────┬─────┘                    │   │
│  │          │ delivered                │                          │   │
│  │          ▼                          │                          │   │
│  │     ┌─────────┐                     │                          │   │
│  │     │DELIVERED│                     │                          │   │
│  │     └────┬────┘                     │                          │   │
│  │          │                          │                          │   │
│  │          └─────────────┬────────────┘                          │   │
│  │                        ▼                                        │   │
│  │                        ◉                                        │   │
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
│  UML (Unified Modeling Language):                                       │
│  • Bahasa standar untuk visualisasi dan dokumentasi software          │
│  • Structure diagrams vs Behavior diagrams                            │
│                                                                         │
│  CLASS DIAGRAM:                                                         │
│  • Menggambarkan struktur class, atribut, method, dan relasi          │
│  • Visibility: + public, - private, # protected, ~ package            │
│  • Relasi: Association, Aggregation (◇), Composition (◆),             │
│    Inheritance (─▷), Realization (- -▷), Dependency (- -►)            │
│                                                                         │
│  SEQUENCE DIAGRAM:                                                      │
│  • Menggambarkan interaksi antar objek dalam urutan waktu             │
│  • Elemen: Lifeline, Activation bar, Messages                         │
│  • Message types: Synchronous, Asynchronous, Return, Self-call        │
│  • Combined fragments: opt, alt, loop, par                            │
│                                                                         │
│  ACTIVITY DIAGRAM:                                                      │
│  • Menggambarkan alur kerja/workflow                                  │
│  • Elemen: Initial/Final, Activity, Decision, Fork/Join, Swimlane    │
│  • Berguna untuk business process modeling                            │
│                                                                         │
│  STATE MACHINE DIAGRAM:                                                 │
│  • Menggambarkan state dan transitions objek                          │
│  • Elemen: State, Transition, Initial/Final state                     │
│  • Berguna untuk objek dengan lifecycle kompleks                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Buatlah CLASS DIAGRAM untuk sistem "Perpustakaan" dengan class:
   - Book, Member, Librarian, Loan, Category
   - Sertakan atribut, method, dan relasi yang tepat

2. Buatlah SEQUENCE DIAGRAM untuk skenario "Member meminjam buku"
   - Identifikasi objek yang terlibat
   - Gambarkan urutan message

3. Buatlah ACTIVITY DIAGRAM untuk proses "Pengajuan Cuti Karyawan"
   - Sertakan decision points
   - Gunakan swimlane (Employee, Manager, HR)

4. Buatlah STATE MACHINE DIAGRAM untuk entitas "Ticket" pada
   sistem helpdesk dengan state:
   - New, Open, In Progress, Resolved, Closed

5. Apa perbedaan antara Aggregation dan Composition?
   Berikan contoh pada class diagram!

6. Kapan menggunakan Sequence Diagram vs Activity Diagram?

7. Jelaskan arti simbol berikut dalam UML:
   - ◇ (hollow diamond)
   - ◆ (filled diamond)
   - ─▷ (hollow triangle)
   - - -► (dashed arrow)
```

---

## 12. Referensi

1. Booch, G., Rumbaugh, J., Jacobson, I. - The Unified Modeling Language User Guide
2. Fowler, M. - UML Distilled
3. OMG Unified Modeling Language Specification
4. Larman, C. - Applying UML and Patterns

---

## 13. Topik Selanjutnya

**Software Architecture Patterns**
- Layered Architecture
- MVC Pattern
- Microservices
