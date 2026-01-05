# E-Business dan E-Commerce
**Persona:** Dr. Ir. Dewi Kartika, M.M., M.T.
**Mata Kuliah:** Sistem Informasi
**Code:** 00009
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** e-business, e-commerce, B2B, B2C, C2C, digital business, online transaction

---

## 1. Pendahuluan

```
E-BUSINESS DAN E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TRANSFORMASI DIGITAL:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  TRADITIONAL BUSINESS              DIGITAL BUSINESS            │   │
│  │  ┌────────────────────┐           ┌────────────────────┐       │   │
│  │  │ • Physical store   │           │ • Online platform  │       │   │
│  │  │ • Local reach      │   ───►    │ • Global reach     │       │   │
│  │  │ • Limited hours    │           │ • 24/7 operation   │       │   │
│  │  │ • Manual processes │           │ • Automated        │       │   │
│  │  │ • High overhead    │           │ • Lower costs      │       │   │
│  │  └────────────────────┘           └────────────────────┘       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep e-business dan e-commerce                          │
│  • Mengenal model bisnis digital                                      │
│  • Memahami infrastruktur dan komponen e-commerce                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Definisi E-Business dan E-Commerce

```
DEFINISI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  E-BUSINESS:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Penggunaan teknologi internet untuk menjalankan SEMUA         │   │
│  │   proses bisnis: internal operations, value chain,              │   │
│  │   dan electronic commerce"                                      │   │
│  │                                                                  │   │
│  │  E-Business mencakup:                                           │   │
│  │  • Internal: HR, Finance, Operations (ERP)                     │   │
│  │  • Supply Chain: Procurement, Logistics (SCM)                  │   │
│  │  • Customer: Sales, Marketing, Service (CRM)                   │   │
│  │  • Partners: Collaboration, Integration                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  E-COMMERCE:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Subset dari e-business yang fokus pada TRANSAKSI JUAL-BELI   │   │
│  │   produk/jasa secara elektronik melalui internet"              │   │
│  │                                                                  │   │
│  │  E-Commerce mencakup:                                           │   │
│  │  • Online shopping (Tokopedia, Shopee)                         │   │
│  │  • Digital payments                                             │   │
│  │  • Online marketplaces                                          │   │
│  │  • Digital products/services                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        ╔═══════════════════════════════════════════════╗       │   │
│  │        ║               E-BUSINESS                       ║       │   │
│  │        ║  ┌─────────────────────────────────────────┐  ║       │   │
│  │        ║  │            E-COMMERCE                   │  ║       │   │
│  │        ║  │  (Buying & Selling online)              │  ║       │   │
│  │        ║  └─────────────────────────────────────────┘  ║       │   │
│  │        ║                                                ║       │   │
│  │        ║  + ERP, CRM, SCM, Collaboration, etc.         ║       │   │
│  │        ╚═══════════════════════════════════════════════╝       │   │
│  │                                                                  │   │
│  │  E-Commerce ⊂ E-Business (E-Commerce adalah bagian E-Business) │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Model E-Commerce

```
MODEL E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN PIHAK YANG BERTRANSAKSI:                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. B2C (Business to Consumer)                                  │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Bisnis menjual ke konsumen akhir                   │     │   │
│  │     │  Contoh: Tokopedia, Amazon, Netflix, Spotify        │     │   │
│  │     │                                                      │     │   │
│  │     │  [BUSINESS] ───────► [CONSUMER]                     │     │   │
│  │     │      🏢      Products      👤                        │     │   │
│  │     │              Services                                │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  2. B2B (Business to Business)                                  │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Transaksi antar perusahaan                         │     │   │
│  │     │  Contoh: Alibaba, Indotrading, SAP Ariba            │     │   │
│  │     │                                                      │     │   │
│  │     │  [BUSINESS] ───────► [BUSINESS]                     │     │   │
│  │     │      🏢      Wholesale      🏢                       │     │   │
│  │     │              Raw materials                           │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  3. C2C (Consumer to Consumer)                                  │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Konsumen menjual ke konsumen via platform          │     │   │
│  │     │  Contoh: OLX, eBay, Facebook Marketplace            │     │   │
│  │     │                                                      │     │   │
│  │     │  [CONSUMER] ───────► [CONSUMER]                     │     │   │
│  │     │      👤      Used goods       👤                     │     │   │
│  │     │                                                      │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  4. C2B (Consumer to Business)                                  │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Konsumen menawarkan ke bisnis                      │     │   │
│  │     │  Contoh: Freelancer, Fiverr, Upwork                 │     │   │
│  │     │                                                      │     │   │
│  │     │  [CONSUMER] ───────► [BUSINESS]                     │     │   │
│  │     │      👤      Services        🏢                      │     │   │
│  │     │              Content                                 │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Model E-Commerce Lanjutan

```
MODEL E-COMMERCE LANJUTAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  5. B2G (Business to Government)                                        │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  Bisnis menyediakan produk/jasa ke pemerintah              │    │
│     │  Contoh: e-Procurement, tender online, LPSE                │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  6. G2C (Government to Citizen)                                         │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  Pemerintah menyediakan layanan ke masyarakat              │    │
│     │  Contoh: Samsat online, BPJS, pajak online                 │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  7. G2B (Government to Business)                                        │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  Pemerintah ke bisnis                                       │    │
│     │  Contoh: Perizinan online (OSS), laporan pajak             │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  BUSINESS MODEL LAINNYA:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MARKETPLACE:                                                   │   │
│  │  Platform yang mempertemukan seller dan buyer                  │   │
│  │  Revenue: Commission, listing fee                              │   │
│  │  Contoh: Tokopedia, Shopee, Bukalapak                          │   │
│  │                                                                  │   │
│  │  SUBSCRIPTION:                                                  │   │
│  │  Berlangganan untuk akses layanan                              │   │
│  │  Revenue: Monthly/Annual fee                                   │   │
│  │  Contoh: Netflix, Spotify, Adobe CC                            │   │
│  │                                                                  │   │
│  │  FREEMIUM:                                                      │   │
│  │  Free basic + Paid premium                                     │   │
│  │  Revenue: Premium upgrade, ads                                 │   │
│  │  Contoh: LinkedIn, Dropbox, Canva                              │   │
│  │                                                                  │   │
│  │  ON-DEMAND:                                                     │   │
│  │  Layanan sesuai permintaan                                     │   │
│  │  Revenue: Per transaction, service fee                         │   │
│  │  Contoh: Gojek, Grab, Airbnb                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Infrastruktur E-Commerce

```
INFRASTRUKTUR E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LAYER INFRASTRUKTUR:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │             E-COMMERCE APPLICATION LAYER                │   │   │
│  │  │  Shopping Cart, Product Catalog, Order Management       │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                           │                                     │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │               BUSINESS SERVICES LAYER                   │   │   │
│  │  │  CRM, Inventory, Payment Gateway, Shipping              │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                           │                                     │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                  SECURITY LAYER                         │   │   │
│  │  │  SSL/TLS, Authentication, Encryption, Fraud Detection   │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                           │                                     │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                 NETWORK LAYER                            │   │   │
│  │  │  Internet, CDN, Load Balancer, DNS                       │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                           │                                     │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │               HARDWARE/CLOUD LAYER                       │   │   │
│  │  │  Servers, Storage, AWS/GCP/Azure                         │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN TEKNIS E-COMMERCE:                                            │
│  • Web Server: Hosting website                                        │
│  • Database: Product, customer, transaction data                      │
│  • Payment Gateway: Midtrans, Xendit, Doku                           │
│  • Shipping API: JNE, J&T, Sicepat integration                       │
│  • Security: SSL certificate, PCI DSS compliance                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. E-Commerce Framework

```
E-COMMERCE FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSES E-COMMERCE:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐│   │
│  │  │ ATTRACT │→│ ENGAGE  │→│ TRANSACT│→│ FULFILL │→│ SERVICE ││   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘│   │
│  │       │           │            │            │            │       │   │
│  │  Marketing    Product       Shopping      Shipping    Customer  │   │
│  │  SEO, SEM     Browse          Cart        Delivery     Support  │   │
│  │  Social       Search        Payment      Tracking     Returns   │   │
│  │  Media        Compare       Checkout                   Reviews  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FITUR UTAMA E-COMMERCE:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FRONT-END (Customer facing):                                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • Product Catalog - Browsing, search, filter          │    │   │
│  │  │  • Shopping Cart - Add, edit, remove items            │    │   │
│  │  │  • User Account - Registration, order history         │    │   │
│  │  │  • Checkout - Address, payment, confirmation          │    │   │
│  │  │  • Reviews & Ratings                                   │    │   │
│  │  │  • Wishlist                                            │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  BACK-END (Admin):                                              │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • Product Management - CRUD products                  │    │   │
│  │  │  • Order Management - Process, ship, refund           │    │   │
│  │  │  • Customer Management - CRM                           │    │   │
│  │  │  • Inventory Management - Stock tracking              │    │   │
│  │  │  • Reports & Analytics - Sales, traffic               │    │   │
│  │  │  • Promotions - Discounts, coupons                     │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Payment Systems

```
SISTEM PEMBAYARAN E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE PEMBAYARAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CREDIT/DEBIT CARD                                           │   │
│  │     • Visa, Mastercard, JCB                                    │   │
│  │     • Requires PCI DSS compliance                              │   │
│  │                                                                  │   │
│  │  2. BANK TRANSFER                                               │   │
│  │     • Virtual Account                                           │   │
│  │     • Direct Transfer                                           │   │
│  │                                                                  │   │
│  │  3. E-WALLET                                                    │   │
│  │     • GoPay, OVO, Dana, ShopeePay, LinkAja                     │   │
│  │     • QR Code payment (QRIS)                                   │   │
│  │                                                                  │   │
│  │  4. PAYLATER / BNPL (Buy Now Pay Later)                        │   │
│  │     • Kredivo, Akulaku, ShopeePaylater                         │   │
│  │                                                                  │   │
│  │  5. COD (Cash on Delivery)                                      │   │
│  │     • Bayar saat barang diterima                               │   │
│  │                                                                  │   │
│  │  6. RETAIL OUTLETS                                              │   │
│  │     • Alfamart, Indomaret                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PAYMENT GATEWAY FLOW:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐     ┌──────────┐     ┌──────────────┐            │   │
│  │  │ Customer │ ──► │ Merchant │ ──► │ Payment      │            │   │
│  │  │ (Checkout)│     │ (Website)│     │ Gateway      │            │   │
│  │  └──────────┘     └──────────┘     │ (Midtrans)   │            │   │
│  │                                     └──────┬───────┘            │   │
│  │                                            │                    │   │
│  │                                            ▼                    │   │
│  │                   ┌──────────────────────────────────┐         │   │
│  │                   │  Acquiring Bank / E-Wallet       │         │   │
│  │                   │  (Process transaction)           │         │   │
│  │                   └──────────────┬───────────────────┘         │   │
│  │                                  │                              │   │
│  │                                  ▼                              │   │
│  │        ┌──────────┐     ┌──────────────┐     ┌──────────┐     │   │
│  │        │ Merchant │ ◄── │ Payment      │ ◄── │ Customer │     │   │
│  │        │ Received │     │ Confirmed    │     │ Charged  │     │   │
│  │        └──────────┘     └──────────────┘     └──────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. E-Commerce Security

```
KEAMANAN E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ANCAMAN KEAMANAN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Phishing: Fake website/email untuk curi data                │   │
│  │  • Credit card fraud: Penggunaan kartu curian                  │   │
│  │  • Identity theft: Pencurian identitas                         │   │
│  │  • Data breach: Kebocoran data pelanggan                       │   │
│  │  • DDoS attack: Melumpuhkan website                            │   │
│  │  • SQL injection: Attack pada database                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SECURITY MEASURES:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SSL/TLS ENCRYPTION                                          │   │
│  │     • HTTPS untuk semua transaksi                              │   │
│  │     • Data encrypted in transit                                │   │
│  │                                                                  │   │
│  │  2. PCI DSS COMPLIANCE                                          │   │
│  │     • Standard untuk payment card security                     │   │
│  │     • Required untuk handle credit card data                   │   │
│  │                                                                  │   │
│  │  3. AUTHENTICATION                                              │   │
│  │     • Multi-factor authentication (MFA)                        │   │
│  │     • Strong password policy                                   │   │
│  │     • OTP verification                                          │   │
│  │                                                                  │   │
│  │  4. FRAUD DETECTION                                             │   │
│  │     • AI/ML untuk detect suspicious transactions               │   │
│  │     • Address verification (AVS)                               │   │
│  │     • CVV verification                                          │   │
│  │                                                                  │   │
│  │  5. DATA PROTECTION                                             │   │
│  │     • Encryption at rest                                        │   │
│  │     • Tokenization (replace sensitive data with tokens)       │   │
│  │     • Regular security audits                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Digital Marketing untuk E-Commerce

```
DIGITAL MARKETING E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DIGITAL MARKETING CHANNELS:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SEO (Search Engine Optimization)                            │   │
│  │     • Optimize website untuk ranking di Google                 │   │
│  │     • Keyword research, content, backlinks                     │   │
│  │                                                                  │   │
│  │  2. SEM (Search Engine Marketing)                               │   │
│  │     • Paid ads di search engine                                │   │
│  │     • Google Ads, Bing Ads                                     │   │
│  │                                                                  │   │
│  │  3. SOCIAL MEDIA MARKETING                                      │   │
│  │     • Instagram, Facebook, TikTok                              │   │
│  │     • Organic posts + Paid ads                                 │   │
│  │                                                                  │   │
│  │  4. EMAIL MARKETING                                             │   │
│  │     • Newsletter, promotional emails                           │   │
│  │     • Cart abandonment emails                                  │   │
│  │                                                                  │   │
│  │  5. INFLUENCER MARKETING                                        │   │
│  │     • Kolaborasi dengan influencer                             │   │
│  │     • Endorsement, review                                      │   │
│  │                                                                  │   │
│  │  6. AFFILIATE MARKETING                                         │   │
│  │     • Partner promote produk, dapat komisi                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METRICS (KPI):                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Metric                │  Description                          │    │
│  │  ──────────────────────┼───────────────────────────────────────│    │
│  │  Traffic               │  Jumlah pengunjung                    │    │
│  │  Conversion Rate       │  % visitor yang beli                  │    │
│  │  Average Order Value   │  Rata-rata nilai order                │    │
│  │  Cart Abandonment      │  % cart yang tidak checkout           │    │
│  │  Customer Lifetime Val.│  Total value dari customer            │    │
│  │  Cost per Acquisition  │  Biaya untuk acquire 1 customer       │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Trend E-Commerce

```
TREND E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CURRENT TRENDS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MOBILE COMMERCE (M-Commerce)                                │   │
│  │     • Shopping via mobile app/website                          │   │
│  │     • Dominates e-commerce traffic                             │   │
│  │                                                                  │   │
│  │  2. SOCIAL COMMERCE                                             │   │
│  │     • Beli langsung dari social media                         │   │
│  │     • Instagram Shop, TikTok Shop                              │   │
│  │                                                                  │   │
│  │  3. LIVE COMMERCE                                               │   │
│  │     • Live streaming + shopping                                │   │
│  │     • Real-time interaction dengan seller                      │   │
│  │                                                                  │   │
│  │  4. AI & PERSONALIZATION                                        │   │
│  │     • Product recommendations                                  │   │
│  │     • Chatbots for customer service                           │   │
│  │     • Personalized search results                              │   │
│  │                                                                  │   │
│  │  5. OMNICHANNEL                                                 │   │
│  │     • Integrasi online + offline                               │   │
│  │     • Click & Collect                                          │   │
│  │                                                                  │   │
│  │  6. VOICE COMMERCE                                              │   │
│  │     • Shopping via voice assistant                             │   │
│  │     • Alexa, Google Assistant                                  │   │
│  │                                                                  │   │
│  │  7. SUSTAINABLE E-COMMERCE                                      │   │
│  │     • Eco-friendly packaging                                   │   │
│  │     • Carbon neutral shipping                                  │   │
│  │                                                                  │   │
│  │  8. QUICK COMMERCE (Q-Commerce)                                 │   │
│  │     • Ultra-fast delivery (< 1 hour)                           │   │
│  │     • Groceries, essentials                                    │   │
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
│  E-BUSINESS vs E-COMMERCE:                                              │
│  • E-Business: Semua aktivitas bisnis menggunakan internet            │
│  • E-Commerce: Jual beli online (subset dari e-business)              │
│                                                                         │
│  MODEL E-COMMERCE:                                                      │
│  • B2C: Business to Consumer                                          │
│  • B2B: Business to Business                                          │
│  • C2C: Consumer to Consumer                                          │
│  • C2B: Consumer to Business                                          │
│                                                                         │
│  BUSINESS MODELS:                                                       │
│  • Marketplace, Subscription, Freemium, On-demand                     │
│                                                                         │
│  KOMPONEN KUNCI:                                                        │
│  • Product catalog, shopping cart, payment gateway                    │
│  • Order management, shipping integration                             │
│  • Security (SSL, PCI DSS, fraud detection)                          │
│                                                                         │
│  DIGITAL MARKETING:                                                     │
│  • SEO, SEM, Social media, Email, Influencer                         │
│                                                                         │
│  TRENDS:                                                                │
│  • M-commerce, Social commerce, Live commerce                         │
│  • AI personalization, Omnichannel                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan perbedaan e-business dan e-commerce!

2. Sebutkan dan jelaskan 4 model e-commerce!

3. Komponen apa saja yang diperlukan untuk membangun website e-commerce?

4. Jelaskan alur payment gateway!

5. Apa saja trend e-commerce saat ini? Jelaskan 3 trend!
```

---

## 13. Referensi

1. Laudon, K.C. - E-Commerce: Business, Technology, Society
2. Turban, E. - Electronic Commerce: A Managerial Perspective

---

## 14. Topik Selanjutnya

**Keamanan Sistem Informasi**
- Konsep keamanan informasi (CIA Triad)
- Ancaman dan serangan
- Kontrol keamanan
