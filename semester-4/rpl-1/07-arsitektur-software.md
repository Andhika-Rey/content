# Software Architecture Patterns
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** software architecture, layered architecture, MVC, microservices, monolithic, design patterns

---

## 1. Pendahuluan

```
SOFTWARE ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SOFTWARE ARCHITECTURE?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Struktur FUNDAMENTAL dari sistem software, yang terdiri dari │   │
│  │   KOMPONEN, RELASI antar komponen, dan PRINSIP yang mengatur   │   │
│  │   desain dan evolusinya" - IEEE                                 │   │
│  │                                                                  │   │
│  │  Architecture = HIGH-LEVEL structure                           │   │
│  │  • Decisions yang sulit diubah nantinya                        │   │
│  │  • Blueprint untuk sistem                                      │   │
│  │  • Fondasi untuk development                                   │   │
│  │                                                                  │   │
│  │       ┌─────────────────────────────────────────────────┐      │   │
│  │       │              SOFTWARE SYSTEM                     │      │   │
│  │       │  ┌─────────┐  ┌─────────┐  ┌─────────┐         │      │   │
│  │       │  │Component│──│Component│──│Component│         │      │   │
│  │       │  │    A    │  │    B    │  │    C    │         │      │   │
│  │       │  └─────────┘  └─────────┘  └─────────┘         │      │   │
│  │       │         │          │             │              │      │   │
│  │       │         └──────────┼─────────────┘              │      │   │
│  │       │                    ▼                            │      │   │
│  │       │             ┌───────────┐                       │      │   │
│  │       │             │  Database │                       │      │   │
│  │       │             └───────────┘                       │      │   │
│  │       └─────────────────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA ARCHITECTURE PENTING?                                          │
│  • Communication: bahasa bersama tim                                  │
│  • Quality Attributes: performance, security, scalability             │
│  • Early Decisions: keputusan sulit diubah di kemudian hari         │
│  • Risk Management: identifikasi risiko lebih awal                   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami architectural patterns utama                              │
│  • Mengenal MVC dan variasinya                                       │
│  • Memahami perbedaan Monolithic vs Microservices                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Layered Architecture

```
LAYERED ARCHITECTURE (N-TIER)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Memisahkan sistem menjadi LAPISAN (layer) dengan tanggung    │   │
│  │   jawab yang berbeda, dimana setiap layer hanya berkomunikasi  │   │
│  │   dengan layer yang bersebelahan"                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPICAL 3-TIER ARCHITECTURE:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        CLIENT (Browser/Mobile App)                              │   │
│  │                    │                                             │   │
│  │                    ▼                                             │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                PRESENTATION LAYER                        │   │   │
│  │  │  • User Interface                                        │   │   │
│  │  │  • Views, Controllers                                    │   │   │
│  │  │  • Input validation                                      │   │   │
│  │  └───────────────────────────┬─────────────────────────────┘   │   │
│  │                              │                                  │   │
│  │                              ▼                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                  BUSINESS LAYER                          │   │   │
│  │  │  • Business Logic                                        │   │   │
│  │  │  • Services, Use Cases                                   │   │   │
│  │  │  • Domain Models                                         │   │   │
│  │  └───────────────────────────┬─────────────────────────────┘   │   │
│  │                              │                                  │   │
│  │                              ▼                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                   DATA LAYER                             │   │   │
│  │  │  • Data Access                                           │   │   │
│  │  │  • Repositories                                          │   │   │
│  │  │  • Database Connection                                   │   │   │
│  │  └───────────────────────────┬─────────────────────────────┘   │   │
│  │                              │                                  │   │
│  │                              ▼                                  │   │
│  │                      ┌──────────────┐                          │   │
│  │                      │   DATABASE   │                          │   │
│  │                      └──────────────┘                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                           KEKURANGAN:                       │
│  ✓ Separation of concerns             ✗ Dapat lambat (banyak layer)   │
│  ✓ Mudah dipahami                     ✗ Tight coupling antar layer    │
│  ✓ Testable per layer                 ✗ Monolithic deployment         │
│  ✓ Reusable                           ✗ Tidak cocok untuk distributed │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. MVC Pattern

```
MODEL-VIEW-CONTROLLER (MVC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Pattern yang memisahkan aplikasi menjadi 3 komponen:          │   │
│  │  • MODEL      : Data dan business logic                        │   │
│  │  • VIEW       : User interface (tampilan)                      │   │
│  │  • CONTROLLER : Menangani input dan mengkoordinasi M dan V     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM MVC:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                         USER                                    │   │
│  │                          │                                      │   │
│  │           ┌──────────────┼──────────────┐                      │   │
│  │           │              │              │                      │   │
│  │           ▼              │              │ sees                 │   │
│  │    ┌─────────────┐       │        ┌─────────────┐              │   │
│  │    │             │       │        │             │              │   │
│  │    │ CONTROLLER  │       │        │    VIEW     │              │   │
│  │    │             │       │        │             │              │   │
│  │    └──────┬──────┘       │        └──────▲──────┘              │   │
│  │           │              │               │                      │   │
│  │           │ manipulates  │               │ updates              │   │
│  │           │              │               │                      │   │
│  │           ▼              │               │                      │   │
│  │    ┌─────────────────────┴───────────────┐                     │   │
│  │    │                                     │                     │   │
│  │    │              MODEL                  │                     │   │
│  │    │                                     │                     │   │
│  │    └─────────────────────────────────────┘                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOW:                                                                  │
│  1. User berinteraksi dengan View (klik button, submit form)          │
│  2. Controller menerima input dan menentukan action                   │
│  3. Controller meminta Model untuk update data                        │
│  4. Model melakukan business logic dan update data                    │
│  5. View mendapatkan data terbaru dari Model                          │
│  6. View menampilkan data ke User                                     │
│                                                                         │
│  CONTOH STRUKTUR FOLDER (Web Framework):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  /app                                                           │   │
│  │    /controllers                                                 │   │
│  │      └── ProductController.php                                 │   │
│  │    /models                                                      │   │
│  │      └── Product.php                                           │   │
│  │    /views                                                       │   │
│  │      └── products/                                             │   │
│  │          ├── index.blade.php                                   │   │
│  │          └── show.blade.php                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Variasi MVC

```
VARIASI MVC

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MVP (Model-View-Presenter)                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────┐     ┌───────────┐     ┌───────────┐             │   │
│  │  │   VIEW    │◄───►│ PRESENTER │◄───►│   MODEL   │             │   │
│  │  └───────────┘     └───────────┘     └───────────┘             │   │
│  │                                                                  │   │
│  │  Perbedaan dengan MVC:                                          │   │
│  │  • View dan Model tidak berkomunikasi langsung                 │   │
│  │  • Presenter menangani semua logic                             │   │
│  │  • View sangat "passive" (hanya display)                       │   │
│  │  • Lebih testable                                              │   │
│  │                                                                  │   │
│  │  Digunakan di: Android (dulu), Windows Forms                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. MVVM (Model-View-ViewModel)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────┐     ┌───────────┐     ┌───────────┐             │   │
│  │  │   VIEW    │◄════│ VIEWMODEL │◄───►│   MODEL   │             │   │
│  │  └───────────┘     └───────────┘     └───────────┘             │   │
│  │         │                                                       │   │
│  │         └──► Data Binding (two-way)                            │   │
│  │                                                                  │   │
│  │  Perbedaan:                                                     │   │
│  │  • ViewModel tidak tahu tentang View                           │   │
│  │  • Data Binding otomatis (reactive)                            │   │
│  │  • View "observes" ViewModel                                   │   │
│  │                                                                  │   │
│  │  Digunakan di: Angular, Vue.js, React (dengan hooks), WPF     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek        │  MVC         │  MVP         │  MVVM           │    │
│  │───────────────┼──────────────┼──────────────┼─────────────────│    │
│  │  View-Model   │ Some comm.   │ No comm.     │ Data binding    │    │
│  │  Testability  │ Moderate     │ High         │ High            │    │
│  │  Complexity   │ Low          │ Medium       │ Medium-High     │    │
│  │  Use case     │ Web (Rails,  │ Android/     │ SPA, Desktop    │    │
│  │               │ Laravel)     │ Desktop      │ (Vue, Angular)  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Monolithic Architecture

```
MONOLITHIC ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Seluruh aplikasi dibangun sebagai SATU UNIT yang tidak       │   │
│  │   terpisahkan. Semua komponen di-deploy sebagai satu package." │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           ┌─────────────────────────────────────────────┐       │   │
│  │           │             MONOLITHIC APP                   │       │   │
│  │           │  ┌─────────────────────────────────────────┐│       │   │
│  │           │  │            User Interface               ││       │   │
│  │           │  └─────────────────────────────────────────┘│       │   │
│  │           │  ┌───────────┬───────────┬─────────────────┐│       │   │
│  │           │  │  User     │  Product  │  Order          ││       │   │
│  │           │  │  Module   │  Module   │  Module         ││       │   │
│  │           │  ├───────────┼───────────┼─────────────────┤│       │   │
│  │           │  │  Payment  │  Report   │  Notification   ││       │   │
│  │           │  │  Module   │  Module   │  Module         ││       │   │
│  │           │  └───────────┴───────────┴─────────────────┘│       │   │
│  │           │  ┌─────────────────────────────────────────┐│       │   │
│  │           │  │            Data Access Layer            ││       │   │
│  │           │  └─────────────────────────────────────────┘│       │   │
│  │           └─────────────────────┬───────────────────────┘       │   │
│  │                                 │                                │   │
│  │                                 ▼                                │   │
│  │                         ┌──────────────┐                        │   │
│  │                         │   DATABASE   │                        │   │
│  │                         └──────────────┘                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                           KEKURANGAN:                       │
│  ✓ Simple development                 ✗ Sulit di-scale per module     │
│  ✓ Easy testing (end-to-end)          ✗ Seluruh app harus di-deploy  │
│  ✓ Easy deployment (satu package)     ✗ Technology stack terbatas     │
│  ✓ Simple debugging                   ✗ Codebase besar = kompleks    │
│  ✓ Low latency (in-process calls)     ✗ Single point of failure      │
│                                                                         │
│  KAPAN MENGGUNAKAN:                                                     │
│  • Startup / MVP                                                       │
│  • Tim kecil                                                           │
│  • Aplikasi sederhana                                                  │
│  • Ketika kecepatan development lebih penting                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Microservices Architecture

```
MICROSERVICES ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Arsitektur yang memecah aplikasi menjadi SERVICE-SERVICE     │   │
│  │   KECIL yang INDEPENDEN, masing-masing menjalankan proses     │   │
│  │   sendiri dan berkomunikasi via API"                           │   │
│  │                                                                  │   │
│  │  Karakteristik:                                                 │   │
│  │  • Loosely coupled                                             │   │
│  │  • Independently deployable                                    │   │
│  │  • Organized around business capability                        │   │
│  │  • Owned by small team                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                        CLIENT                                   │   │
│  │                          │                                      │   │
│  │                          ▼                                      │   │
│  │                  ┌───────────────┐                             │   │
│  │                  │  API GATEWAY  │                             │   │
│  │                  └───────┬───────┘                             │   │
│  │                          │                                      │   │
│  │        ┌─────────────────┼─────────────────┐                   │   │
│  │        │                 │                 │                   │   │
│  │        ▼                 ▼                 ▼                   │   │
│  │  ┌───────────┐    ┌───────────┐    ┌───────────┐              │   │
│  │  │   User    │    │  Product  │    │   Order   │              │   │
│  │  │  Service  │    │  Service  │    │  Service  │              │   │
│  │  └─────┬─────┘    └─────┬─────┘    └─────┬─────┘              │   │
│  │        │                │                │                     │   │
│  │        ▼                ▼                ▼                     │   │
│  │  ┌───────────┐    ┌───────────┐    ┌───────────┐              │   │
│  │  │  User DB  │    │Product DB │    │ Order DB  │              │   │
│  │  └───────────┘    └───────────┘    └───────────┘              │   │
│  │                                                                  │   │
│  │                 ┌───────────────────┐                          │   │
│  │                 │  Message Broker   │                          │   │
│  │                 │ (RabbitMQ/Kafka)  │                          │   │
│  │                 └───────────────────┘                          │   │
│  │                          │                                      │   │
│  │        ┌─────────────────┼─────────────────┐                   │   │
│  │        ▼                 ▼                 ▼                   │   │
│  │  ┌───────────┐    ┌───────────┐    ┌───────────┐              │   │
│  │  │  Payment  │    │Notification│    │  Report   │              │   │
│  │  │  Service  │    │  Service  │    │  Service  │              │   │
│  │  └───────────┘    └───────────┘    └───────────┘              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                           KEKURANGAN:                       │
│  ✓ Independent scaling                ✗ Distributed complexity        │
│  ✓ Technology flexibility             ✗ Network latency               │
│  ✓ Fault isolation                    ✗ Data consistency challenges   │
│  ✓ Easier CI/CD per service           ✗ Operational overhead          │
│  ✓ Team autonomy                      ✗ Testing complexity            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Monolithic vs Microservices

```
MONOLITHIC vs MICROSERVICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek           │  Monolithic      │  Microservices          │    │
│  │──────────────────┼──────────────────┼─────────────────────────│    │
│  │  Deployment      │  Satu package    │  Per service            │    │
│  │  Scaling         │  Seluruh app     │  Per service            │    │
│  │  Technology      │  Satu stack      │  Polyglot               │    │
│  │  Database        │  Shared          │  Per service            │    │
│  │  Communication   │  In-process      │  Network (API/Queue)    │    │
│  │  Complexity      │  Simple awal     │  Complex awal           │    │
│  │  Team size       │  Kecil-Medium    │  Medium-Large           │    │
│  │  Fault isolation │  Rendah          │  Tinggi                 │    │
│  │  Dev speed       │  Cepat awal      │  Lambat awal, cepat later│   │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  EVOLUSI:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  START         GROW           SCALE           MATURE            │   │
│  │    │             │              │                │              │   │
│  │    ▼             ▼              ▼                ▼              │   │
│  │  ┌────┐      ┌────────┐    ┌─────────┐    ┌───────────┐        │   │
│  │  │ M  │ ──►  │Modular │ ──►│ Service │ ──►│ Micro-    │        │   │
│  │  │ V  │      │Monolith│    │ Oriented│    │ services  │        │   │
│  │  │ P  │      │        │    │ (SOA)   │    │           │        │   │
│  │  └────┘      └────────┘    └─────────┘    └───────────┘        │   │
│  │                                                                  │   │
│  │  "Start with monolith, extract microservices when needed"      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN MICROSERVICES?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Aplikasi besar dan kompleks                                 │   │
│  │  ✓ Tim besar (multiple teams)                                  │   │
│  │  ✓ Kebutuhan scaling berbeda per fitur                        │   │
│  │  ✓ Butuh technology diversity                                  │   │
│  │  ✓ High availability critical                                  │   │
│  │                                                                  │   │
│  │  ✗ JANGAN jika:                                                │   │
│  │    • Startup / MVP                                             │   │
│  │    • Tim kecil                                                 │   │
│  │    • Domain belum jelas                                        │   │
│  │    • Belum punya DevOps maturity                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Architectural Patterns Lainnya

```
ARCHITECTURAL PATTERNS LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. EVENT-DRIVEN ARCHITECTURE                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┐     ┌───────────────┐     ┌─────────┐             │   │
│  │  │ Producer│────►│  Event Bus    │────►│Consumer │             │   │
│  │  └─────────┘     │  (Pub/Sub)    │     └─────────┘             │   │
│  │                  └───────────────┘                              │   │
│  │                                                                  │   │
│  │  • Loosely coupled via events                                  │   │
│  │  • Asynchronous processing                                     │   │
│  │  • Scalable, real-time                                        │   │
│  │  • Tools: Kafka, RabbitMQ, Redis Pub/Sub                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SERVERLESS ARCHITECTURE                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Code as Functions (FaaS)                                    │   │
│  │  • No server management                                        │   │
│  │  • Pay per execution                                           │   │
│  │  • Auto-scaling                                                │   │
│  │  • Tools: AWS Lambda, Google Cloud Functions, Azure Functions  │   │
│  │                                                                  │   │
│  │  ┌──────┐    ┌──────┐    ┌──────┐                             │   │
│  │  │ Func │    │ Func │    │ Func │  ← Stateless functions      │   │
│  │  │  A   │    │  B   │    │  C   │                             │   │
│  │  └──────┘    └──────┘    └──────┘                             │   │
│  │       │          │          │                                   │   │
│  │       └──────────┼──────────┘                                   │   │
│  │                  ▼                                              │   │
│  │           ┌──────────────┐                                     │   │
│  │           │ Managed DB   │  ← BaaS (Backend as Service)       │   │
│  │           └──────────────┘                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. CLEAN ARCHITECTURE (Hexagonal/Ports & Adapters)                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       ┌─────────────────────────────────────────────────┐      │   │
│  │       │  ┌───────────────────────────────────────────┐  │      │   │
│  │       │  │  ┌─────────────────────────────────────┐  │  │      │   │
│  │       │  │  │  ┌───────────────────────────────┐  │  │  │      │   │
│  │       │  │  │  │          ENTITIES             │  │  │  │      │   │
│  │       │  │  │  │      (Business Rules)         │  │  │  │      │   │
│  │       │  │  │  └───────────────────────────────┘  │  │  │      │   │
│  │       │  │  │           USE CASES                 │  │  │      │   │
│  │       │  │  │     (Application Logic)             │  │  │      │   │
│  │       │  │  └─────────────────────────────────────┘  │  │      │   │
│  │       │  │        INTERFACE ADAPTERS                 │  │      │   │
│  │       │  │    (Controllers, Presenters, Repos)       │  │      │   │
│  │       │  └───────────────────────────────────────────┘  │      │   │
│  │       │      FRAMEWORKS & DRIVERS (External)            │      │   │
│  │       │         (Web, DB, UI, External APIs)            │      │   │
│  │       └─────────────────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  │  Dependency Rule: Dependencies point INWARD                    │   │
│  │  Inner layers tidak tahu tentang outer layers                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Design Patterns Overview

```
DESIGN PATTERNS (Gang of Four)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KATEGORI DESIGN PATTERNS:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CREATIONAL PATTERNS (Membuat objek)                        │   │
│  │     • Singleton  : Satu instance saja                          │   │
│  │     • Factory    : Membuat objek tanpa expose logic            │   │
│  │     • Builder    : Konstruksi objek kompleks step-by-step     │   │
│  │     • Prototype  : Clone objek existing                        │   │
│  │                                                                  │   │
│  │  2. STRUCTURAL PATTERNS (Komposisi objek)                      │   │
│  │     • Adapter    : Interface compatibility                     │   │
│  │     • Decorator  : Menambah behavior dinamis                   │   │
│  │     • Facade     : Simplified interface ke subsystem           │   │
│  │     • Composite  : Tree structure                              │   │
│  │                                                                  │   │
│  │  3. BEHAVIORAL PATTERNS (Komunikasi objek)                     │   │
│  │     • Observer   : Notify changes ke subscribers               │   │
│  │     • Strategy   : Algoritma interchangeable                   │   │
│  │     • Command    : Encapsulate request as object               │   │
│  │     • State      : Behavior berubah sesuai state               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: SINGLETON PATTERN                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  class Database:                                                │   │
│  │      _instance = None                                           │   │
│  │                                                                  │   │
│  │      def __new__(cls):                                          │   │
│  │          if cls._instance is None:                              │   │
│  │              cls._instance = super().__new__(cls)               │   │
│  │          return cls._instance                                   │   │
│  │                                                                  │   │
│  │  # Usage                                                        │   │
│  │  db1 = Database()                                               │   │
│  │  db2 = Database()                                               │   │
│  │  print(db1 is db2)  # True - same instance                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: FACTORY PATTERN                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  class PaymentFactory:                                          │   │
│  │      @staticmethod                                              │   │
│  │      def create(payment_type):                                  │   │
│  │          if payment_type == "credit":                           │   │
│  │              return CreditCardPayment()                         │   │
│  │          elif payment_type == "ewallet":                        │   │
│  │              return EWalletPayment()                            │   │
│  │          else:                                                  │   │
│  │              raise ValueError("Unknown payment type")           │   │
│  │                                                                  │   │
│  │  # Usage                                                        │   │
│  │  payment = PaymentFactory.create("credit")                     │   │
│  │  payment.process()                                              │   │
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
│  SOFTWARE ARCHITECTURE:                                                 │
│  • High-level structure dari sistem software                          │
│  • Keputusan yang sulit diubah di kemudian hari                      │
│                                                                         │
│  LAYERED ARCHITECTURE:                                                  │
│  • Presentation → Business → Data Layer                               │
│  • Separation of concerns                                             │
│                                                                         │
│  MVC & VARIASI:                                                         │
│  • MVC: Model-View-Controller (web)                                   │
│  • MVP: Presenter di tengah (Android/desktop)                         │
│  • MVVM: Data binding, ViewModel (SPA, Vue/Angular)                   │
│                                                                         │
│  MONOLITHIC:                                                            │
│  • Satu aplikasi utuh                                                 │
│  • Simple, cocok untuk startup/MVP                                    │
│                                                                         │
│  MICROSERVICES:                                                         │
│  • Service-service kecil independen                                   │
│  • Scalable, technology flexibility                                   │
│  • Cocok untuk aplikasi besar, tim besar                             │
│                                                                         │
│  PATTERNS LAINNYA:                                                      │
│  • Event-Driven, Serverless, Clean Architecture                       │
│                                                                         │
│  DESIGN PATTERNS (GoF):                                                 │
│  • Creational: Singleton, Factory, Builder                            │
│  • Structural: Adapter, Decorator, Facade                             │
│  • Behavioral: Observer, Strategy, Command                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan antara Layered Architecture dan Microservices!
   Kapan menggunakan masing-masing?

2. Gambarkan diagram MVC untuk aplikasi "Blog Management"
   dan jelaskan alur datanya!

3. Apa perbedaan antara MVC, MVP, dan MVVM?
   Berikan contoh framework/platform yang menggunakan masing-masing!

4. Sebuah startup e-commerce baru dengan tim 5 orang ingin
   membangun platformnya. Arsitektur apa yang Anda rekomendasikan?
   Jelaskan alasannya!

5. Apa itu API Gateway dalam Microservices? Apa fungsinya?

6. Jelaskan Singleton Pattern dan berikan contoh kapan pattern
   ini seharusnya digunakan!

7. Apa yang dimaksud dengan "Start with monolith, extract microservices
   when needed"? Mengapa pendekatan ini direkomendasikan?

8. Jelaskan prinsip Dependency Inversion pada Clean Architecture!
```

---

## 12. Referensi

1. Martin, R.C. - Clean Architecture
2. Fowler, M. - Patterns of Enterprise Application Architecture
3. Newman, S. - Building Microservices
4. Gamma, E. et al. - Design Patterns (Gang of Four)
5. Richards, M. - Software Architecture Patterns

---

## 13. Topik Selanjutnya

**Agile dan Scrum Methodology**
- Agile Manifesto
- Scrum Framework
- Sprint Planning
