# Dokumentasi Perangkat Lunak
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Fundamental
**Keywords:** documentation, technical writing, SRS, API documentation, user manual, README

---

## 1. Pendahuluan

```
DOKUMENTASI PERANGKAT LUNAK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DOKUMENTASI SOFTWARE?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Catatan tertulis atau visual yang menjelaskan BAGAIMANA      │   │
│  │   software bekerja, BAGAIMANA menggunakannya, dan              │   │
│  │   BAGAIMANA memeliharanya"                                      │   │
│  │                                                                  │   │
│  │       ┌─────────────────────────────────────────────────┐      │   │
│  │       │                                                  │      │   │
│  │       │  "Code tells you HOW, documentation tells you  │      │   │
│  │       │   WHY"                                          │      │   │
│  │       │                                                  │      │   │
│  │       └─────────────────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA DOKUMENTASI PENTING?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Knowledge Transfer                                          │   │
│  │    → Onboarding developer baru lebih cepat                    │   │
│  │                                                                  │   │
│  │  ✓ Maintainability                                              │   │
│  │    → Mempermudah maintenance dan debugging                    │   │
│  │                                                                  │   │
│  │  ✓ Reduces Bus Factor                                          │   │
│  │    → Knowledge tidak tergantung satu orang                    │   │
│  │                                                                  │   │
│  │  ✓ User Adoption                                                │   │
│  │    → User lebih mudah menggunakan software                    │   │
│  │                                                                  │   │
│  │  ✓ Legal & Compliance                                          │   │
│  │    → Memenuhi standar industri                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami jenis-jenis dokumentasi software                          │
│  • Mampu menulis dokumentasi teknis yang efektif                      │
│  • Mengenal tools dan best practices dokumentasi                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis Dokumentasi

```
JENIS DOKUMENTASI SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KATEGORISASI BERDASARKAN AUDIENCE:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ┌────────────────────────────────┐                 │   │
│  │              │    SOFTWARE DOCUMENTATION      │                 │   │
│  │              └───────────────┬────────────────┘                 │   │
│  │                              │                                  │   │
│  │            ┌─────────────────┼─────────────────┐               │   │
│  │            ▼                 ▼                  ▼               │   │
│  │     ┌───────────┐     ┌───────────┐     ┌───────────┐         │   │
│  │     │ TECHNICAL │     │   USER    │     │  PROCESS  │         │   │
│  │     │   DOCS    │     │   DOCS    │     │   DOCS    │         │   │
│  │     └─────┬─────┘     └─────┬─────┘     └─────┬─────┘         │   │
│  │           │                 │                 │                │   │
│  │     ┌─────┴─────┐     ┌─────┴─────┐     ┌─────┴─────┐         │   │
│  │     │• Code     │     │• User     │     │• SRS      │         │   │
│  │     │  Comments │     │  Manual   │     │• SDD      │         │   │
│  │     │• API Docs │     │• Tutorial │     │• Test Plan│         │   │
│  │     │• README   │     │• FAQ      │     │• Meeting  │         │   │
│  │     │• Wiki     │     │• Help     │     │  Notes    │         │   │
│  │     └───────────┘     └───────────┘     └───────────┘         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DETAIL JENIS:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Jenis              │ Audience       │ Tujuan                 │    │
│  │─────────────────────┼────────────────┼────────────────────────│    │
│  │  Requirements (SRS) │ All            │ What to build          │    │
│  │  Design (SDD)       │ Developers     │ How to build           │    │
│  │  Code Comments      │ Developers     │ Code explanation       │    │
│  │  API Documentation  │ Developers     │ How to integrate       │    │
│  │  User Manual        │ End Users      │ How to use             │    │
│  │  Admin Guide        │ Administrators │ How to configure       │    │
│  │  Test Documentation │ QA Team        │ How to test            │    │
│  │  Release Notes      │ All            │ What's new/changed     │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. README File

```
README FILE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU README?                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "File pertama yang dilihat saat membuka repository project"   │   │
│  │                                                                  │   │
│  │  • Entry point dokumentasi                                     │   │
│  │  • First impression project                                    │   │
│  │  • Biasanya dalam format Markdown (.md)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR README YANG BAIK:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # Project Name                                                 │   │
│  │                                                                  │   │
│  │  ## Badges (optional)                                           │   │
│  │  ![Build Status](url) ![License](url) ![Version](url)         │   │
│  │                                                                  │   │
│  │  ## Description                                                 │   │
│  │  Brief description of what the project does                    │   │
│  │                                                                  │   │
│  │  ## Features                                                    │   │
│  │  - Feature 1                                                   │   │
│  │  - Feature 2                                                   │   │
│  │                                                                  │   │
│  │  ## Installation                                                │   │
│  │  Step-by-step installation guide                               │   │
│  │                                                                  │   │
│  │  ## Usage                                                       │   │
│  │  How to use the project with examples                         │   │
│  │                                                                  │   │
│  │  ## Configuration                                               │   │
│  │  Environment variables, config files                           │   │
│  │                                                                  │   │
│  │  ## Contributing                                                │   │
│  │  How to contribute to the project                              │   │
│  │                                                                  │   │
│  │  ## License                                                     │   │
│  │  MIT / Apache / GPL etc                                        │   │
│  │                                                                  │   │
│  │  ## Contact                                                     │   │
│  │  Author information                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH README:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  # 🛒 E-Commerce API                                            │   │
│  │                                                                  │   │
│  │  ![Python](https://img.shields.io/badge/python-3.11-blue)      │   │
│  │  ![License](https://img.shields.io/badge/license-MIT-green)    │   │
│  │                                                                  │   │
│  │  RESTful API for e-commerce platform built with FastAPI.       │   │
│  │                                                                  │   │
│  │  ## 🚀 Features                                                 │   │
│  │  - User authentication with JWT                                │   │
│  │  - Product catalog management                                  │   │
│  │  - Shopping cart functionality                                 │   │
│  │  - Order processing & payment                                  │   │
│  │                                                                  │   │
│  │  ## 📦 Installation                                             │   │
│  │  ```bash                                                        │   │
│  │  git clone https://github.com/user/ecommerce-api               │   │
│  │  cd ecommerce-api                                              │   │
│  │  pip install -r requirements.txt                               │   │
│  │  ```                                                            │   │
│  │                                                                  │   │
│  │  ## ⚙️ Configuration                                            │   │
│  │  Create `.env` file:                                           │   │
│  │  ```                                                            │   │
│  │  DATABASE_URL=postgresql://...                                 │   │
│  │  JWT_SECRET=your-secret-key                                    │   │
│  │  ```                                                            │   │
│  │                                                                  │   │
│  │  ## 🏃 Running                                                  │   │
│  │  ```bash                                                        │   │
│  │  uvicorn main:app --reload                                     │   │
│  │  ```                                                            │   │
│  │                                                                  │   │
│  │  ## 📖 API Documentation                                        │   │
│  │  Visit `http://localhost:8000/docs` for Swagger UI             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Code Documentation

```
CODE DOCUMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CODE COMMENTS                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  JENIS COMMENTS:                                                │   │
│  │                                                                  │   │
│  │  a. INLINE COMMENTS                                             │   │
│  │     Penjelasan singkat di samping code                         │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │  total = price * quantity  # Calculate total price   │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  b. BLOCK COMMENTS                                              │   │
│  │     Penjelasan untuk blok kode                                 │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │  # Validate user input                                │  │   │
│  │     │  # Check if email format is correct                   │  │   │
│  │     │  # and password meets security requirements           │  │   │
│  │     │  if validate_email(email) and validate_password(pwd): │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  c. TODO COMMENTS                                               │   │
│  │     Penanda untuk pekerjaan yang perlu dilakukan              │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │  # TODO: Implement caching for better performance    │  │   │
│  │     │  # FIXME: This breaks when input is empty           │  │   │
│  │     │  # HACK: Temporary fix, need proper solution        │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DOCSTRINGS (Function/Class Documentation)                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PYTHON DOCSTRING (Google Style):                              │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │  def calculate_discount(price: float, percent: int) ->   │ │   │
│  │  │      float:                                               │ │   │
│  │  │      """Calculate discounted price.                       │ │   │
│  │  │                                                           │ │   │
│  │  │      Applies a percentage discount to the original       │ │   │
│  │  │      price and returns the discounted amount.            │ │   │
│  │  │                                                           │ │   │
│  │  │      Args:                                                │ │   │
│  │  │          price: Original price in currency units         │ │   │
│  │  │          percent: Discount percentage (0-100)            │ │   │
│  │  │                                                           │ │   │
│  │  │      Returns:                                             │ │   │
│  │  │          Discounted price as float                       │ │   │
│  │  │                                                           │ │   │
│  │  │      Raises:                                              │ │   │
│  │  │          ValueError: If percent is not between 0-100    │ │   │
│  │  │                                                           │ │   │
│  │  │      Example:                                             │ │   │
│  │  │          >>> calculate_discount(100, 10)                 │ │   │
│  │  │          90.0                                             │ │   │
│  │  │      """                                                  │ │   │
│  │  │      if not 0 <= percent <= 100:                         │ │   │
│  │  │          raise ValueError("Percent must be 0-100")       │ │   │
│  │  │      return price * (1 - percent / 100)                  │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  JAVA JAVADOC:                                                  │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │  /**                                                      │ │   │
│  │  │   * Calculate discounted price.                          │ │   │
│  │  │   *                                                       │ │   │
│  │  │   * @param price    Original price                       │ │   │
│  │  │   * @param percent  Discount percentage                  │ │   │
│  │  │   * @return         Discounted price                     │ │   │
│  │  │   * @throws IllegalArgumentException if percent invalid │ │   │
│  │  │   */                                                      │ │   │
│  │  │  public double calculateDiscount(double price,           │ │   │
│  │  │                                   int percent) {         │ │   │
│  │  │      ...                                                  │ │   │
│  │  │  }                                                        │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BEST PRACTICES:                                                        │
│  • Write WHY, not what (code already shows what)                      │
│  • Keep comments updated when code changes                            │
│  • Don't comment obvious code                                         │
│  • Use meaningful variable/function names to reduce need for comments │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. API Documentation

```
API DOCUMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU API DOCUMENTATION?                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Dokumentasi yang menjelaskan bagaimana menggunakan API,      │   │
│  │   termasuk endpoints, parameters, responses, dan examples"     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN API DOCUMENTATION:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ENDPOINT INFORMATION                                        │   │
│  │     • HTTP Method (GET, POST, PUT, DELETE)                     │   │
│  │     • URL Path                                                 │   │
│  │     • Description                                              │   │
│  │                                                                  │   │
│  │  2. REQUEST                                                     │   │
│  │     • Headers required                                         │   │
│  │     • Path parameters                                          │   │
│  │     • Query parameters                                         │   │
│  │     • Request body (with schema)                              │   │
│  │                                                                  │   │
│  │  3. RESPONSE                                                    │   │
│  │     • Status codes                                             │   │
│  │     • Response body (with schema)                             │   │
│  │     • Error responses                                          │   │
│  │                                                                  │   │
│  │  4. EXAMPLES                                                    │   │
│  │     • cURL commands                                            │   │
│  │     • Request/Response samples                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH API DOCUMENTATION:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ## Create User                                                 │   │
│  │                                                                  │   │
│  │  Creates a new user account.                                   │   │
│  │                                                                  │   │
│  │  **Endpoint:** `POST /api/v1/users`                            │   │
│  │                                                                  │   │
│  │  ### Headers                                                    │   │
│  │  | Header        | Required | Description           |          │   │
│  │  |---------------|----------|------------------------|          │   │
│  │  | Content-Type  | Yes      | application/json      |          │   │
│  │  | Authorization | Yes      | Bearer {token}        |          │   │
│  │                                                                  │   │
│  │  ### Request Body                                               │   │
│  │  ```json                                                        │   │
│  │  {                                                              │   │
│  │    "name": "string",                                           │   │
│  │    "email": "string",                                          │   │
│  │    "password": "string",                                       │   │
│  │    "role": "user" | "admin"                                    │   │
│  │  }                                                              │   │
│  │  ```                                                            │   │
│  │                                                                  │   │
│  │  ### Responses                                                  │   │
│  │                                                                  │   │
│  │  **201 Created**                                                │   │
│  │  ```json                                                        │   │
│  │  {                                                              │   │
│  │    "id": 123,                                                  │   │
│  │    "name": "John Doe",                                         │   │
│  │    "email": "john@example.com",                                │   │
│  │    "created_at": "2025-12-20T00:00:00Z"                       │   │
│  │  }                                                              │   │
│  │  ```                                                            │   │
│  │                                                                  │   │
│  │  **400 Bad Request**                                            │   │
│  │  ```json                                                        │   │
│  │  {                                                              │   │
│  │    "error": "Invalid email format"                             │   │
│  │  }                                                              │   │
│  │  ```                                                            │   │
│  │                                                                  │   │
│  │  ### Example                                                    │   │
│  │  ```bash                                                        │   │
│  │  curl -X POST https://api.example.com/api/v1/users \           │   │
│  │    -H "Content-Type: application/json" \                       │   │
│  │    -H "Authorization: Bearer token123" \                       │   │
│  │    -d '{"name":"John","email":"john@x.com","password":"xxx"}' │   │
│  │  ```                                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOOLS:                                                                 │
│  • Swagger/OpenAPI: Industry standard, auto-generate docs            │
│  • Postman: API testing + documentation                              │
│  • Redoc: OpenAPI renderer                                           │
│  • GitBook, ReadTheDocs: Documentation hosting                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. User Documentation

```
USER DOCUMENTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS USER DOCUMENTATION:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. USER MANUAL                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Comprehensive guide untuk menggunakan software      │ │   │
│  │     │ • Organized by feature/task                           │ │   │
│  │     │ • Includes screenshots                                │ │   │
│  │     │                                                        │ │   │
│  │     │ Struktur:                                              │ │   │
│  │     │ 1. Introduction                                        │ │   │
│  │     │ 2. Getting Started                                     │ │   │
│  │     │ 3. Features & Functions                                │ │   │
│  │     │ 4. Troubleshooting                                     │ │   │
│  │     │ 5. Appendix / Glossary                                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. TUTORIALS                                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Step-by-step guides untuk task tertentu             │ │   │
│  │     │ • Hands-on, practical                                 │ │   │
│  │     │ • Learning-oriented                                   │ │   │
│  │     │                                                        │ │   │
│  │     │ Contoh: "How to Create Your First Order"              │ │   │
│  │     │ Step 1: Login to your account                         │ │   │
│  │     │ Step 2: Navigate to Products page                     │ │   │
│  │     │ Step 3: Add items to cart                             │ │   │
│  │     │ Step 4: Proceed to checkout                           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. HOW-TO GUIDES                                               │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Goal-oriented                                       │ │   │
│  │     │ • Problem-solving focused                             │ │   │
│  │     │ • Assumes basic knowledge                             │ │   │
│  │     │                                                        │ │   │
│  │     │ Contoh: "How to Reset Your Password"                  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. FAQ (Frequently Asked Questions)                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Q: How do I change my email address?                  │ │   │
│  │     │ A: Go to Settings > Profile > Edit Email              │ │   │
│  │     │                                                        │ │   │
│  │     │ Q: Why can't I delete my account?                     │ │   │
│  │     │ A: You need to cancel active subscriptions first.    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. RELEASE NOTES / CHANGELOG                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ ## Version 2.0.0 (2025-12-20)                         │ │   │
│  │     │                                                        │ │   │
│  │     │ ### ✨ New Features                                    │ │   │
│  │     │ - Added dark mode support                             │ │   │
│  │     │ - New dashboard analytics                             │ │   │
│  │     │                                                        │ │   │
│  │     │ ### 🐛 Bug Fixes                                      │ │   │
│  │     │ - Fixed login issue on Safari                        │ │   │
│  │     │                                                        │ │   │
│  │     │ ### ⚠️ Breaking Changes                               │ │   │
│  │     │ - API v1 deprecated, use v2                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Technical Specifications

```
TECHNICAL SPECIFICATIONS DOCUMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SRS (Software Requirements Specification)                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dokumen yang mendefinisikan APA yang akan dibangun             │   │
│  │                                                                  │   │
│  │  STRUKTUR (IEEE 830):                                           │   │
│  │  1. Introduction                                                │   │
│  │     1.1 Purpose                                                 │   │
│  │     1.2 Scope                                                   │   │
│  │     1.3 Definitions, Acronyms                                  │   │
│  │     1.4 References                                              │   │
│  │     1.5 Overview                                                │   │
│  │  2. Overall Description                                         │   │
│  │     2.1 Product Perspective                                    │   │
│  │     2.2 Product Functions                                      │   │
│  │     2.3 User Characteristics                                   │   │
│  │     2.4 Constraints                                            │   │
│  │     2.5 Assumptions                                            │   │
│  │  3. Specific Requirements                                       │   │
│  │     3.1 Functional Requirements                                │   │
│  │     3.2 Non-Functional Requirements                            │   │
│  │     3.3 Interface Requirements                                 │   │
│  │  4. Appendices                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SDD (Software Design Document)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dokumen yang mendefinisikan BAGAIMANA akan dibangun           │   │
│  │                                                                  │   │
│  │  STRUKTUR:                                                      │   │
│  │  1. Introduction                                                │   │
│  │  2. System Architecture                                         │   │
│  │     • Architecture diagram                                     │   │
│  │     • Component descriptions                                   │   │
│  │  3. Data Design                                                 │   │
│  │     • Database schema                                          │   │
│  │     • Data dictionary                                          │   │
│  │  4. Interface Design                                            │   │
│  │     • API specifications                                       │   │
│  │     • UI mockups                                               │   │
│  │  5. Component Design                                            │   │
│  │     • Class diagrams                                           │   │
│  │     • Sequence diagrams                                        │   │
│  │  6. Deployment Design                                           │   │
│  │     • Deployment diagram                                       │   │
│  │     • Infrastructure requirements                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. ARCHITECTURE DECISION RECORDS (ADR)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dokumen yang mencatat keputusan arsitektur penting            │   │
│  │                                                                  │   │
│  │  TEMPLATE:                                                      │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │  # ADR 001: Use PostgreSQL as Database                   │ │   │
│  │  │                                                           │ │   │
│  │  │  ## Status                                                │ │   │
│  │  │  Accepted                                                 │ │   │
│  │  │                                                           │ │   │
│  │  │  ## Context                                               │ │   │
│  │  │  We need a reliable database for our e-commerce app.     │ │   │
│  │  │  Requirements: ACID compliance, scalability.             │ │   │
│  │  │                                                           │ │   │
│  │  │  ## Decision                                              │ │   │
│  │  │  We will use PostgreSQL.                                 │ │   │
│  │  │                                                           │ │   │
│  │  │  ## Consequences                                          │ │   │
│  │  │  (+) ACID compliant, reliable                            │ │   │
│  │  │  (+) Good community support                              │ │   │
│  │  │  (-) Steeper learning curve than MySQL                  │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Documentation Tools

```
DOCUMENTATION TOOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STATIC SITE GENERATORS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tool          │ Language │ Best For                           │   │
│  │  ──────────────┼──────────┼─────────────────────────────────── │   │
│  │  MkDocs        │ Markdown │ Technical docs                     │   │
│  │  Docusaurus    │ MDX      │ Product docs, React                │   │
│  │  GitBook       │ Markdown │ Collaborative docs                 │   │
│  │  ReadTheDocs   │ reST     │ Python projects                    │   │
│  │  Sphinx        │ reST     │ Python API docs                    │   │
│  │  VuePress      │ Markdown │ Vue.js projects                    │   │
│  │  Nextra        │ MDX      │ Next.js projects                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  API DOCUMENTATION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tool          │ Format   │ Features                           │   │
│  │  ──────────────┼──────────┼─────────────────────────────────── │   │
│  │  Swagger/      │ OpenAPI  │ Auto-generate, interactive UI     │   │
│  │  OpenAPI       │          │                                    │   │
│  │  Postman       │ Various  │ Testing + docs                     │   │
│  │  Redoc         │ OpenAPI  │ Beautiful rendering                │   │
│  │  Stoplight     │ OpenAPI  │ Design-first API                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CODE DOCUMENTATION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tool          │ Language │ Output                             │   │
│  │  ──────────────┼──────────┼─────────────────────────────────── │   │
│  │  Sphinx        │ Python   │ HTML, PDF                          │   │
│  │  JSDoc         │ JS       │ HTML                               │   │
│  │  TypeDoc       │ TS       │ HTML                               │   │
│  │  Javadoc       │ Java     │ HTML                               │   │
│  │  Doxygen       │ C/C++    │ HTML, PDF                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAMMING:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mermaid    : Markdown-based diagrams                        │   │
│  │  • PlantUML   : UML diagrams from text                         │   │
│  │  • Draw.io    : Visual diagram editor                          │   │
│  │  • Lucidchart : Collaborative diagramming                      │   │
│  │  • Excalidraw : Hand-drawn style diagrams                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COLLABORATION:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Notion     : All-in-one workspace                           │   │
│  │  • Confluence : Enterprise wiki                                │   │
│  │  • GitHub Wiki: Project wiki                                   │   │
│  │  • Coda       : Interactive docs                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Best Practices

```
DOCUMENTATION BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WRITING PRINCIPLES:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. KNOW YOUR AUDIENCE                                          │   │
│  │     • Developer vs End User vs Administrator                   │   │
│  │     • Technical level                                          │   │
│  │     • Use appropriate language                                 │   │
│  │                                                                  │   │
│  │  2. KEEP IT SIMPLE                                              │   │
│  │     • Short sentences                                          │   │
│  │     • Avoid jargon (or explain it)                            │   │
│  │     • One idea per paragraph                                   │   │
│  │                                                                  │   │
│  │  3. USE CONSISTENT STRUCTURE                                    │   │
│  │     • Headings and subheadings                                 │   │
│  │     • Bullet points for lists                                  │   │
│  │     • Tables for comparisons                                   │   │
│  │                                                                  │   │
│  │  4. SHOW, DON'T JUST TELL                                       │   │
│  │     • Include examples                                         │   │
│  │     • Use screenshots                                          │   │
│  │     • Code snippets                                            │   │
│  │                                                                  │   │
│  │  5. KEEP IT UPDATED                                             │   │
│  │     • Review regularly                                         │   │
│  │     • Version control docs                                     │   │
│  │     • Date last updated                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DOCS AS CODE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Treat documentation like code:                                │   │
│  │                                                                  │   │
│  │  ✓ Store in version control (Git)                             │   │
│  │  ✓ Review via pull requests                                   │   │
│  │  ✓ Test documentation (links, code snippets)                  │   │
│  │  ✓ Automate publishing (CI/CD)                                │   │
│  │  ✓ Use plain text formats (Markdown, RST)                     │   │
│  │                                                                  │   │
│  │  Workflow:                                                      │   │
│  │  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐        │   │
│  │  │  Write  │ → │ Commit  │ → │  Review │ → │ Publish │        │   │
│  │  │  Docs   │   │  Git    │   │   PR    │   │  CI/CD  │        │   │
│  │  └─────────┘   └─────────┘   └─────────┘   └─────────┘        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMMON MISTAKES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✗ Writing docs after project finished (too late)             │   │
│  │  ✗ Too much technical jargon                                   │   │
│  │  ✗ Outdated documentation                                      │   │
│  │  ✗ No examples                                                  │   │
│  │  ✗ Assuming reader knows context                               │   │
│  │  ✗ Walls of text (no formatting)                               │   │
│  │  ✗ Not maintaining docs                                        │   │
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
│  DOKUMENTASI SOFTWARE:                                                  │
│  • Catatan yang menjelaskan how software works dan how to use it      │
│  • Penting untuk knowledge transfer, maintainability, onboarding      │
│                                                                         │
│  JENIS DOKUMENTASI:                                                     │
│  • Technical: Code comments, API docs, README, Wiki                   │
│  • User: User manual, Tutorial, FAQ, Release notes                    │
│  • Process: SRS, SDD, Test plan, ADR                                  │
│                                                                         │
│  README:                                                                │
│  • Entry point dokumentasi project                                    │
│  • Berisi: Description, Installation, Usage, Contributing            │
│                                                                         │
│  CODE DOCUMENTATION:                                                    │
│  • Comments: Inline, Block, TODO                                      │
│  • Docstrings: Function/class documentation                           │
│  • Write WHY, not WHAT                                                │
│                                                                         │
│  API DOCUMENTATION:                                                     │
│  • Endpoints, Parameters, Responses, Examples                         │
│  • Tools: Swagger/OpenAPI, Postman, Redoc                             │
│                                                                         │
│  BEST PRACTICES:                                                        │
│  • Know your audience                                                 │
│  • Keep it simple and updated                                         │
│  • Show with examples                                                 │
│  • Docs as Code (version control, review, CI/CD)                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan mengapa dokumentasi penting dalam pengembangan software!
   Berikan 3 alasan utama!

2. Buatlah README.md lengkap untuk project "Todo List API"
   dengan semua section yang diperlukan!

3. Tuliskan docstring (Python style) untuk fungsi berikut:
   - Nama: validate_email
   - Parameter: email (string)
   - Return: True/False
   - Raises: ValueError jika format invalid

4. Buatlah API documentation untuk endpoint:
   - GET /api/products/{id}
   - Include: headers, parameters, responses, example

5. Apa perbedaan antara SRS dan SDD? Jelaskan tujuan masing-masing!

6. Apa itu "Docs as Code"? Sebutkan 3 prinsip utamanya!

7. Sebutkan 5 kesalahan umum dalam menulis dokumentasi
   dan bagaimana menghindarinya!

8. Pilih 3 tools dokumentasi dan jelaskan kapan menggunakan
   masing-masing!
```

---

## 12. Referensi

1. Write the Docs Community - www.writethedocs.org
2. Google Developer Documentation Style Guide
3. Microsoft Writing Style Guide
4. IEEE 830 - SRS Standard
5. The Good Docs Project

---

## 13. Penutup Course

```
PENUTUP COURSE: REKAYASA PERANGKAT LUNAK I

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SELAMAT! Anda telah menyelesaikan course RPL I.                       │
│                                                                         │
│  MATERI YANG TELAH DIPELAJARI:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Pengantar Rekayasa Perangkat Lunak                          │   │
│  │  ✓ Software Development Life Cycle                             │   │
│  │  ✓ Requirements Engineering                                    │   │
│  │  ✓ Use Case Modeling                                          │   │
│  │  ✓ Analisis dan Desain Berorientasi Objek                     │   │
│  │  ✓ UML Diagrams                                                │   │
│  │  ✓ Software Architecture Patterns                             │   │
│  │  ✓ Agile dan Scrum Methodology                                │   │
│  │  ✓ Software Testing Fundamentals                              │   │
│  │  ✓ Dokumentasi Perangkat Lunak                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NEXT STEPS (RPL II):                                                   │
│  • Advanced Design Patterns                                           │
│  • DevOps & CI/CD                                                     │
│  • Software Quality Assurance                                         │
│  • Project Management                                                 │
│  • Software Maintenance & Evolution                                   │
│                                                                         │
│  "Quality software begins with quality engineering practices."        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
