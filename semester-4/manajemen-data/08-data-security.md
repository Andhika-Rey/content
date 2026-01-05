# Data Security
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** data security, encryption, access control, privacy, compliance, GDPR

---

## 1. Pendahuluan

```
DATA SECURITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA SECURITY?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Praktik MELINDUNGI data dari akses tidak sah, korupsi,       │   │
│  │   atau pencurian sepanjang DATA LIFECYCLE"                     │   │
│  │                                                                  │   │
│  │  CIA TRIAD (Core Principles):                                   │   │
│  │                                                                  │   │
│  │                  ┌─────────────────┐                            │   │
│  │                  │ CONFIDENTIALITY │                            │   │
│  │                  │  (Kerahasiaan)  │                            │   │
│  │                  └────────┬────────┘                            │   │
│  │                           │                                     │   │
│  │            ┌──────────────┼──────────────┐                      │   │
│  │            │              │              │                      │   │
│  │     ┌──────┴──────┐             ┌───────┴──────┐               │   │
│  │     │  INTEGRITY  │             │ AVAILABILITY │               │   │
│  │     │ (Integritas)│             │(Ketersediaan)│               │   │
│  │     └─────────────┘             └──────────────┘               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA DATA SECURITY PENTING?                                         │
│  • Data breach cost: Avg $4.45 million (IBM 2023)                     │
│  • Regulatory fines: GDPR up to €20M or 4% revenue                   │
│  • Reputation damage: Trust lost = customers lost                    │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami prinsip keamanan data (CIA Triad)                         │
│  • Menguasai teknik enkripsi dan access control                       │
│  • Memahami compliance dan regulasi data                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Classification

```
DATA CLASSIFICATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA CLASSIFICATION?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses mengkategorikan data berdasarkan SENSITIVITAS dan     │   │
│  │   VALUE untuk menentukan tingkat PERLINDUNGAN"                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLASSIFICATION LEVELS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  CONFIDENTIAL / RESTRICTED                    🔴 HIGH   │   │   │
│  │  │  • Trade secrets, passwords, financial data            │   │   │
│  │  │  • PII (Personal Identifiable Information)             │   │   │
│  │  │  • Access: Need-to-know basis only                    │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  INTERNAL / PRIVATE                           🟡 MEDIUM │   │   │
│  │  │  • Internal communications, policies                   │   │   │
│  │  │  • Business plans, employee data                       │   │   │
│  │  │  • Access: Internal employees only                    │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  PUBLIC                                       🟢 LOW    │   │   │
│  │  │  • Marketing materials, press releases                 │   │   │
│  │  │  • Published content, public websites                  │   │   │
│  │  │  • Access: Anyone                                     │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SENSITIVE DATA TYPES:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Type                │ Examples                               │    │
│  │──────────────────────┼────────────────────────────────────────│    │
│  │  PII (Personal)      │ Name, SSN, Address, Phone, Email      │    │
│  │  PHI (Health)        │ Medical records, diagnoses            │    │
│  │  PCI (Payment)       │ Credit card numbers, CVV              │    │
│  │  Credentials         │ Passwords, API keys, tokens           │    │
│  │  Financial           │ Bank accounts, salary, tax            │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Access Control

```
ACCESS CONTROL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU ACCESS CONTROL?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Mekanisme yang mengatur SIAPA bisa mengakses data APA        │   │
│  │   dan melakukan OPERASI apa"                                   │   │
│  │                                                                  │   │
│  │  AAA Framework:                                                 │   │
│  │  • Authentication: WHO are you? (Identity verification)       │   │
│  │  • Authorization: WHAT can you do? (Permission check)         │   │
│  │  • Auditing: WHAT did you do? (Logging)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ACCESS CONTROL MODELS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DAC (Discretionary Access Control)                         │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Owner menentukan siapa yang boleh akses             │ │   │
│  │     │ • Flexible tapi less secure                           │ │   │
│  │     │ • Contoh: File permissions di Windows/Linux           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. RBAC (Role-Based Access Control)                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Permission berdasarkan ROLE (bukan individual)      │ │   │
│  │     │ • User → Role → Permissions                           │ │   │
│  │     │ • Contoh: Admin, Manager, Staff, Guest                │ │   │
│  │     │                                                        │ │   │
│  │     │  User: John ─────► Role: Sales Manager                │ │   │
│  │     │                           │                           │ │   │
│  │     │                    ┌──────┴──────┐                    │ │   │
│  │     │                    ▼             ▼                    │ │   │
│  │     │              Read Sales    Update Customers           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. ABAC (Attribute-Based Access Control)                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Permission berdasarkan ATTRIBUTES                   │ │   │
│  │     │ • User attributes, resource attributes, environment   │ │   │
│  │     │ • Contoh: Department=Finance AND Time=9-17             │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. MAC (Mandatory Access Control)                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • System-enforced, berdasarkan security labels        │ │   │
│  │     │ • Digunakan di military/government                    │ │   │
│  │     │ • Contoh: Top Secret, Secret, Unclassified            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATABASE ACCESS CONTROL (SQL):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- GRANT permissions                                          │   │
│  │  GRANT SELECT, INSERT ON customers TO sales_role;              │   │
│  │                                                                  │   │
│  │  -- REVOKE permissions                                          │   │
│  │  REVOKE DELETE ON customers FROM sales_role;                   │   │
│  │                                                                  │   │
│  │  -- Create role and assign                                      │   │
│  │  CREATE ROLE analyst;                                          │   │
│  │  GRANT SELECT ON ALL TABLES IN SCHEMA public TO analyst;       │   │
│  │  GRANT analyst TO john_user;                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Encryption

```
ENCRYPTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU ENCRYPTION?                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses mengubah data PLAINTEXT menjadi CIPHERTEXT yang       │   │
│  │   tidak dapat dibaca tanpa KEY"                                 │   │
│  │                                                                  │   │
│  │  PLAINTEXT ────[Key]────► CIPHERTEXT ────[Key]────► PLAINTEXT  │   │
│  │  "Hello"      Encrypt     "X#9kL!"       Decrypt     "Hello"   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS ENCRYPTION:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SYMMETRIC ENCRYPTION                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • SATU key untuk encrypt dan decrypt                  │ │   │
│  │     │ • Fast, untuk large data                              │ │   │
│  │     │ • Contoh: AES, DES, 3DES                              │ │   │
│  │     │                                                        │ │   │
│  │     │  Sender ──[Key A]──► Encrypted ──[Key A]──► Receiver  │ │   │
│  │     │           (Same key for both)                         │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. ASYMMETRIC ENCRYPTION                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • DUA key: Public (encrypt) + Private (decrypt)       │ │   │
│  │     │ • Slower, untuk key exchange, signatures              │ │   │
│  │     │ • Contoh: RSA, ECC                                    │ │   │
│  │     │                                                        │ │   │
│  │     │  Sender ──[Public Key]──► Encrypted                   │ │   │
│  │     │                               │                        │ │   │
│  │     │  Receiver ◄──[Private Key]────┘                       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ENCRYPTION AT REST vs IN TRANSIT:                                      │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Type              │ Description              │ Technology    │    │
│  │────────────────────┼──────────────────────────┼───────────────│    │
│  │  At Rest           │ Stored data encrypted    │ AES-256       │    │
│  │  (Storage)         │ Disk, database, backup   │ TDE, BitLocker│    │
│  │────────────────────┼──────────────────────────┼───────────────│    │
│  │  In Transit        │ Data during transfer     │ TLS/SSL       │    │
│  │  (Network)         │ HTTPS, VPN, API calls    │ HTTPS, SSH    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  HASHING (One-Way Encryption):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • TIDAK bisa di-decrypt (one-way)                             │   │
│  │  • Untuk password storage, data integrity                     │   │
│  │  • Algoritma: SHA-256, bcrypt, Argon2                         │   │
│  │                                                                  │   │
│  │  "password123" ──[SHA-256]──► "ef92b7..."                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Masking & Anonymization

```
DATA MASKING & ANONYMIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA MASKING:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menyembunyikan data sensitif dengan karakter substitusi"     │   │
│  │                                                                  │   │
│  │  Teknik:                                                        │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Technique    │ Original      │ Masked               │    │   │
│  │  │───────────────┼───────────────┼──────────────────────│    │   │
│  │  │  Substitution │ John Doe      │ XXXX XXXX            │    │   │
│  │  │  Partial      │ 4111222233334444 │ 4111-XXXX-XXXX-4444│    │   │
│  │  │  Shuffling    │ 08123456789   │ 08987654321          │    │   │
│  │  │  Nulling      │ john@mail.com │ NULL                 │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Use Case: Development/Testing environments                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA ANONYMIZATION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Mengubah data sehingga TIDAK bisa dikaitkan ke individu"    │   │
│  │                                                                  │   │
│  │  Teknik:                                                        │   │
│  │  • Generalization: Age 25 → Age 20-30                         │   │
│  │  • Suppression: Remove identifying fields                     │   │
│  │  • Perturbation: Add noise to data                           │   │
│  │  • Pseudonymization: Replace with fake IDs                   │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  BEFORE: John Doe, 25, Jakarta, Engineer                      │   │
│  │  AFTER:  User_123, 20-30, Java Island, Tech                   │   │
│  │                                                                  │   │
│  │  Use Case: Analytics, Research, GDPR compliance               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Data Privacy Regulations

```
DATA PRIVACY REGULATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MAJOR REGULATIONS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. GDPR (General Data Protection Regulation)                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Region: European Union                                 │ │   │
│  │     │ Key Rights:                                            │ │   │
│  │     │ • Right to access personal data                       │ │   │
│  │     │ • Right to erasure ("Right to be forgotten")          │ │   │
│  │     │ • Right to data portability                           │ │   │
│  │     │ • Consent required for data processing                │ │   │
│  │     │ Penalties: €20M or 4% of global revenue               │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. UU PDP (Perlindungan Data Pribadi) - INDONESIA             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Region: Indonesia (UU No. 27/2022)                    │ │   │
│  │     │ Key Points:                                            │ │   │
│  │     │ • Personal data protection rights                     │ │   │
│  │     │ • Consent-based processing                            │ │   │
│  │     │ • Data subject rights (access, delete, portability)  │ │   │
│  │     │ Penalties: Up to 2% of annual revenue                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. OTHER REGULATIONS                                          │   │
│  │     • HIPAA: Healthcare (US)                                  │   │
│  │     • PCI-DSS: Payment card data                              │   │
│  │     • CCPA: California Consumer Privacy Act                  │   │
│  │     • SOX: Financial reporting (US)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPLIANCE REQUIREMENTS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Data inventory and mapping                                 │   │
│  │  ✓ Privacy policy and consent management                     │   │
│  │  ✓ Access controls and encryption                            │   │
│  │  ✓ Audit logging                                              │   │
│  │  ✓ Breach notification procedures                            │   │
│  │  ✓ Data retention policies                                   │   │
│  │  ✓ Regular security assessments                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Security Best Practices

```
SECURITY BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATABASE SECURITY:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Strong passwords & password policies                       │   │
│  │  ✓ Principle of Least Privilege (PoLP)                        │   │
│  │  ✓ Enable audit logging                                       │   │
│  │  ✓ Encrypt sensitive columns                                  │   │
│  │  ✓ Regular patching and updates                               │   │
│  │  ✓ Disable default accounts                                   │   │
│  │  ✓ Use parameterized queries (prevent SQL injection)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NETWORK SECURITY:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Use VPN for remote access                                  │   │
│  │  ✓ Firewall rules (restrict ports)                           │   │
│  │  ✓ Network segmentation                                       │   │
│  │  ✓ HTTPS for all web traffic                                 │   │
│  │  ✓ Monitor network traffic                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPLICATION SECURITY:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Input validation                                           │   │
│  │  ✓ Parameterized queries (no SQL injection)                  │   │
│  │  ✓ Secure session management                                  │   │
│  │  ✓ Error handling (no sensitive info leaks)                  │   │
│  │  ✓ Security testing (SAST, DAST)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BACKUP & RECOVERY:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Regular backups (3-2-1 rule)                               │   │
│  │  ✓ Encrypt backups                                            │   │
│  │  ✓ Test restore procedures                                    │   │
│  │  ✓ Disaster recovery plan                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Security Threats

```
SECURITY THREATS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMMON DATA SECURITY THREATS:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SQL INJECTION                                               │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Attack: Malicious SQL via user input                   │ │   │
│  │     │ Prevention: Parameterized queries                     │ │   │
│  │     │                                                        │ │   │
│  │     │ BAD:  "SELECT * FROM users WHERE id=" + userInput     │ │   │
│  │     │ GOOD: "SELECT * FROM users WHERE id=?" (parameterized)│ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. DATA BREACH                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Attack: Unauthorized access to sensitive data          │ │   │
│  │     │ Prevention: Encryption, access control, monitoring    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. INSIDER THREAT                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Attack: Malicious employee/contractor                  │ │   │
│  │     │ Prevention: PoLP, audit logs, monitoring              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. RANSOMWARE                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Attack: Encrypt data and demand ransom                 │ │   │
│  │     │ Prevention: Backups, patching, user training          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. PHISHING                                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Attack: Social engineering to steal credentials        │ │   │
│  │     │ Prevention: MFA, user awareness training              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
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
│  CIA TRIAD:                                                             │
│  • Confidentiality, Integrity, Availability                           │
│                                                                         │
│  DATA CLASSIFICATION:                                                   │
│  • Confidential, Internal, Public                                     │
│  • PII, PHI, PCI sensitive data types                                 │
│                                                                         │
│  ACCESS CONTROL:                                                        │
│  • DAC, RBAC, ABAC, MAC                                               │
│  • Authentication, Authorization, Auditing (AAA)                      │
│                                                                         │
│  ENCRYPTION:                                                            │
│  • Symmetric (AES) vs Asymmetric (RSA)                                │
│  • At Rest vs In Transit                                              │
│  • Hashing for passwords (bcrypt, SHA-256)                           │
│                                                                         │
│  DATA MASKING:                                                          │
│  • Substitution, Partial, Shuffling                                   │
│  • Anonymization for analytics/research                               │
│                                                                         │
│  REGULATIONS:                                                           │
│  • GDPR (EU), UU PDP (Indonesia)                                      │
│  • HIPAA, PCI-DSS, SOX                                                │
│                                                                         │
│  THREATS:                                                               │
│  • SQL Injection, Data Breach, Insider, Ransomware                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan CIA Triad dan berikan contoh implementasi masing-masing!

2. Apa perbedaan DAC, RBAC, dan ABAC? Kapan menggunakan masing-masing?

3. Jelaskan perbedaan Symmetric dan Asymmetric encryption!

4. Apa perbedaan encryption At Rest dan In Transit?

5. Jelaskan teknik Data Masking dan Anonymization!

6. Sebutkan key points dari GDPR dan UU PDP Indonesia!

7. Bagaimana cara mencegah SQL Injection?
```

---

## 11. Referensi

1. Stallings, W. - Cryptography and Network Security
2. NIST Cybersecurity Framework
3. OWASP Top 10
4. GDPR Documentation

---

## 12. Topik Selanjutnya

**Master Data Management**
- MDM Concepts
- Data Quality Management
- Data Governance Implementation
