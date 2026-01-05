# Keamanan Sistem Informasi
**Persona:** Dr. Ir. Dewi Kartika, M.M., M.T.
**Mata Kuliah:** Sistem Informasi
**Code:** 00009
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** keamanan, security, CIA triad, threat, vulnerability, risk, encryption, firewall

---

## 1. Pendahuluan

```
KEAMANAN SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA KEAMANAN PENTING?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FAKTA KEAMANAN SI:                                             │   │
│  │  • Data breach meningkat setiap tahun                          │   │
│  │  • Rata-rata kerugian breach: $4.45 million (2023)             │   │
│  │  • 95% breach disebabkan human error                           │   │
│  │  • Ransomware attack setiap 11 detik                           │   │
│  │                                                                  │   │
│  │  DAMPAK SECURITY BREACH:                                        │   │
│  │  • Kerugian finansial                                          │   │
│  │  • Reputasi rusak                                               │   │
│  │  • Legal/compliance issues                                      │   │
│  │  • Business disruption                                         │   │
│  │  • Kehilangan data penting                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar keamanan informasi (CIA Triad)               │
│  • Mengenal jenis ancaman dan serangan                                │
│  • Memahami kontrol keamanan                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. CIA Triad

```
CIA TRIAD - PILAR KEAMANAN INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CIA TRIAD:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    CONFIDENTIALITY                              │   │
│  │                         /\                                      │   │
│  │                        /  \                                     │   │
│  │                       /    \                                    │   │
│  │                      /      \                                   │   │
│  │                     /  CIA   \                                  │   │
│  │                    /   TRIAD  \                                 │   │
│  │                   /____________\                                │   │
│  │                  /              \                               │   │
│  │        INTEGRITY ────────────── AVAILABILITY                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. CONFIDENTIALITY (Kerahasiaan):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Data hanya dapat diakses oleh pihak yang berwenang          │   │
│  │  • Mencegah unauthorized disclosure                            │   │
│  │                                                                  │   │
│  │  Contoh: Enkripsi, access control, authentication              │   │
│  │  Ancaman: Data theft, eavesdropping, unauthorized access       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INTEGRITY (Integritas):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Data tidak diubah tanpa otorisasi                           │   │
│  │  • Data akurat dan konsisten                                   │   │
│  │                                                                  │   │
│  │  Contoh: Checksums, digital signatures, version control        │   │
│  │  Ancaman: Data tampering, malware modification                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. AVAILABILITY (Ketersediaan):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Sistem dan data tersedia saat dibutuhkan                    │   │
│  │  • Uptime and accessibility                                    │   │
│  │                                                                  │   │
│  │  Contoh: Backup, redundancy, disaster recovery                 │   │
│  │  Ancaman: DDoS attacks, hardware failure, ransomware          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Konsep Tambahan Keamanan

```
KONSEP TAMBAHAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AAA (Authentication, Authorization, Accounting):                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. AUTHENTICATION (Otentikasi)                                 │   │
│  │     "Who are you?"                                              │   │
│  │     Memverifikasi identitas pengguna                           │   │
│  │     • Username/Password                                         │   │
│  │     • Biometric (fingerprint, face)                            │   │
│  │     • Token/Smart card                                          │   │
│  │     • Multi-Factor Authentication (MFA)                        │   │
│  │                                                                  │   │
│  │  2. AUTHORIZATION (Otorisasi)                                   │   │
│  │     "What can you do?"                                          │   │
│  │     Menentukan apa yang boleh diakses                          │   │
│  │     • Role-Based Access Control (RBAC)                         │   │
│  │     • Permission levels (read, write, delete)                  │   │
│  │                                                                  │   │
│  │  3. ACCOUNTING (Akuntabilitas)                                  │   │
│  │     "What did you do?"                                          │   │
│  │     Tracking dan logging aktivitas                             │   │
│  │     • Audit logs                                                │   │
│  │     • Activity monitoring                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NON-REPUDIATION:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Tidak dapat menyangkal telah melakukan aksi                   │   │
│  │  Contoh: Digital signature untuk email/dokumen                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Threat, Vulnerability, Risk

```
THREAT, VULNERABILITY, RISK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  THREAT (Ancaman):                                              │   │
│  │  Potensi untuk menyerang/merusak aset                          │   │
│  │  Contoh: Hacker, malware, natural disaster                     │   │
│  │                                                                  │   │
│  │  VULNERABILITY (Kerentanan):                                    │   │
│  │  Kelemahan yang dapat dieksploitasi oleh threat                │   │
│  │  Contoh: Unpatched software, weak password                     │   │
│  │                                                                  │   │
│  │  RISK (Risiko):                                                 │   │
│  │  Potensi kerugian jika threat mengeksploitasi vulnerability    │   │
│  │  Risk = Threat × Vulnerability × Impact                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    ┌────────────┐                                               │   │
│  │    │   THREAT   │                                               │   │
│  │    │  (Hacker)  │                                               │   │
│  │    └──────┬─────┘                                               │   │
│  │           │                                                     │   │
│  │           │ exploits                                            │   │
│  │           ▼                                                     │   │
│  │    ┌──────────────────┐                                        │   │
│  │    │   VULNERABILITY  │                                        │   │
│  │    │ (Weak password)  │                                        │   │
│  │    └──────┬───────────┘                                        │   │
│  │           │                                                     │   │
│  │           │ results in                                          │   │
│  │           ▼                                                     │   │
│  │    ┌────────────┐           ┌────────────┐                     │   │
│  │    │    RISK    │───────────│   IMPACT   │                     │   │
│  │    │            │           │ (Data loss)│                     │   │
│  │    └────────────┘           └────────────┘                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RISK MANAGEMENT:                                                       │
│  • Avoid: Hindari risiko                                              │
│  • Mitigate: Kurangi dampak/kemungkinan                              │
│  • Transfer: Asuransi, outsource                                      │
│  • Accept: Terima risiko (jika kecil)                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Jenis Ancaman dan Serangan

```
JENIS ANCAMAN DAN SERANGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MALWARE:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  VIRUS: Menempel pada program, menyebar saat dijalankan        │   │
│  │  WORM: Menyebar sendiri melalui jaringan                       │   │
│  │  TROJAN: Bersembunyi dalam program yang tampak normal          │   │
│  │  RANSOMWARE: Mengenkripsi data, minta tebusan                  │   │
│  │  SPYWARE: Memata-matai aktivitas pengguna                      │   │
│  │  ADWARE: Menampilkan iklan yang tidak diinginkan               │   │
│  │  KEYLOGGER: Merekam keystroke (ketikan keyboard)               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOCIAL ENGINEERING:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PHISHING: Email/website palsu untuk mencuri kredensial       │   │
│  │  SPEAR PHISHING: Phishing yang ditargetkan ke individu        │   │
│  │  VISHING: Phishing via telepon (voice)                        │   │
│  │  SMISHING: Phishing via SMS                                    │   │
│  │  PRETEXTING: Berpura-pura menjadi orang lain                  │   │
│  │  BAITING: Memikat dengan umpan (USB, download)                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NETWORK ATTACKS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DoS/DDoS: Melumpuhkan server dengan traffic                  │   │
│  │  Man-in-the-Middle: Menyadap komunikasi                       │   │
│  │  SQL Injection: Menyisipkan SQL berbahaya                     │   │
│  │  XSS (Cross-Site Scripting): Inject script ke website        │   │
│  │  Brute Force: Menebak password secara berulang                │   │
│  │  Password Spraying: Coba 1 password ke banyak akun           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INSIDER THREATS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Ancaman dari dalam organisasi (karyawan, kontraktor)         │   │
│  │  • Malicious: Sengaja merusak/mencuri                         │   │
│  │  • Negligent: Tidak sengaja (human error)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Kontrol Keamanan

```
KONTROL KEAMANAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KATEGORI KONTROL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ADMINISTRATIVE/MANAGEMENT CONTROLS                          │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  • Security policies                                │     │   │
│  │     │  • Security awareness training                      │     │   │
│  │     │  • Background checks                                 │     │   │
│  │     │  • Incident response procedures                      │     │   │
│  │     │  • Risk assessments                                  │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  2. TECHNICAL/LOGICAL CONTROLS                                  │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  • Encryption                                        │     │   │
│  │     │  • Firewalls                                         │     │   │
│  │     │  • Intrusion Detection Systems (IDS)                │     │   │
│  │     │  • Antivirus/Anti-malware                            │     │   │
│  │     │  • Access control systems                            │     │   │
│  │     │  • Multi-factor authentication                       │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  3. PHYSICAL CONTROLS                                           │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  • Security guards                                   │     │   │
│  │     │  • CCTV cameras                                      │     │   │
│  │     │  • Access cards/biometric locks                      │     │   │
│  │     │  • Secure data centers                               │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI KONTROL:                                                        │
│  • PREVENTIVE: Mencegah serangan (firewall, training)                 │
│  • DETECTIVE: Mendeteksi serangan (IDS, logging)                      │
│  • CORRECTIVE: Memperbaiki setelah serangan (backup, patching)       │
│  • DETERRENT: Menghalangi serangan (warning signs, policies)         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Kriptografi

```
KRIPTOGRAFI (CRYPTOGRAPHY)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Teknik untuk mengamankan komunikasi dengan mengubah data              │
│  menjadi format yang tidak dapat dibaca tanpa key                      │
│                                                                         │
│  TERMINOLOGI:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Plaintext ──(Encrypt)──► Ciphertext ──(Decrypt)──► Plaintext  │   │
│  │                  ↑                           ↑                  │   │
│  │                 KEY                         KEY                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS ENKRIPSI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SYMMETRIC ENCRYPTION (Same key)                             │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │                                                     │     │   │
│  │     │  [Alice]          SAME KEY            [Bob]        │     │   │
│  │     │     │                ▼                   │         │     │   │
│  │     │     └──► Encrypt ─────────► Decrypt ◄───┘         │     │   │
│  │     │                                                     │     │   │
│  │     │  + Cepat                                           │     │   │
│  │     │  - Key distribution problem                        │     │   │
│  │     │  Contoh: AES, DES, 3DES                            │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  2. ASYMMETRIC ENCRYPTION (Public + Private key)                │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │                                                     │     │   │
│  │     │  [Alice]                             [Bob]         │     │   │
│  │     │     │                                   │          │     │   │
│  │     │     │ Encrypt with                Decrypt with     │     │   │
│  │     │     │ Bob's PUBLIC key          Bob's PRIVATE key  │     │   │
│  │     │     └──────────────► Message ──────────┘           │     │   │
│  │     │                                                     │     │   │
│  │     │  + Solves key distribution                         │     │   │
│  │     │  - Lebih lambat                                    │     │   │
│  │     │  Contoh: RSA, ECC                                  │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  3. HASHING (One-way function)                                  │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Input ───► Hash Function ───► Fixed-length output │     │   │
│  │     │                                                     │     │   │
│  │     │  • Tidak bisa di-decrypt (one-way)                 │     │   │
│  │     │  • Untuk password storage, integrity check         │     │   │
│  │     │  • Contoh: SHA-256, MD5 (deprecated), bcrypt       │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Network Security

```
NETWORK SECURITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FIREWALL:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────┐         ┌──────────────┐                     │   │
│  │  │              │ ███████ │              │                     │   │
│  │  │   INTERNAL   │ █ FW █ │   INTERNET   │                     │   │
│  │  │   NETWORK    │ ███████ │              │                     │   │
│  │  │              │ ◄─────► │              │                     │   │
│  │  └──────────────┘  Rules  └──────────────┘                     │   │
│  │                                                                  │   │
│  │  • Packet Filtering: Cek header (IP, port)                     │   │
│  │  • Stateful Inspection: Track connection state                 │   │
│  │  • Application Layer: Deep packet inspection                   │   │
│  │  • Next-Gen Firewall (NGFW): + IPS, antivirus                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTRUSION DETECTION/PREVENTION SYSTEM:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  IDS (Intrusion Detection System):                              │   │
│  │  • Mendeteksi serangan, memberikan alert                       │   │
│  │  • Passive (tidak block traffic)                               │   │
│  │                                                                  │   │
│  │  IPS (Intrusion Prevention System):                             │   │
│  │  • Mendeteksi DAN mencegah serangan                            │   │
│  │  • Active (dapat block traffic)                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VPN (Virtual Private Network):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  [Remote User] ═══( Encrypted Tunnel )═══ [Corporate Network]  │   │
│  │                        via Internet                             │   │
│  │                                                                  │   │
│  │  • Mengenkripsi traffic melalui internet                       │   │
│  │  • Remote access, site-to-site                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Security Frameworks & Standards

```
SECURITY FRAMEWORKS & STANDARDS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FRAMEWORKS:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ISO 27001:                                                     │   │
│  │  Standard internasional untuk Information Security Management  │   │
│  │  System (ISMS)                                                  │   │
│  │                                                                  │   │
│  │  NIST Cybersecurity Framework:                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  IDENTIFY → PROTECT → DETECT → RESPOND → RECOVER       │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  COBIT (Control Objectives for IT):                             │   │
│  │  Framework untuk IT governance                                 │   │
│  │                                                                  │   │
│  │  PCI DSS (Payment Card Industry Data Security Standard):       │   │
│  │  Standard untuk payment card security                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SECURITY POLICY:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Acceptable Use Policy (AUP)                                 │   │
│  │  • Password Policy                                              │   │
│  │  • Data Classification Policy                                  │   │
│  │  • Incident Response Policy                                    │   │
│  │  • Backup and Recovery Policy                                  │   │
│  │  • Remote Access Policy                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REGULASI INDONESIA:                                                    │
│  • UU ITE (UU No. 11/2008, revisi UU No. 19/2016)                     │
│  • PP PSTE (PP No. 71/2019)                                            │
│  • Peraturan OJK untuk industri keuangan                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Incident Response

```
INCIDENT RESPONSE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INCIDENT RESPONSE LIFECYCLE:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      ┌─────────────────────────────────────────────────────┐   │   │
│  │      │                                                      │   │   │
│  │      ▼                                                      │   │   │
│  │  ┌────────────┐                                             │   │   │
│  │  │ PREPARATION│  ─ Plan, team, tools                       │   │   │
│  │  └──────┬─────┘                                             │   │   │
│  │         ▼                                                   │   │   │
│  │  ┌────────────┐                                             │   │   │
│  │  │IDENTIFICATION│ ─ Detect incident                        │   │   │
│  │  └──────┬─────┘                                             │   │   │
│  │         ▼                                                   │   │   │
│  │  ┌────────────┐                                             │   │   │
│  │  │CONTAINMENT │  ─ Limit damage                            │   │   │
│  │  └──────┬─────┘                                             │   │   │
│  │         ▼                                                   │   │   │
│  │  ┌────────────┐                                             │   │   │
│  │  │ERADICATION │  ─ Remove threat                           │   │   │
│  │  └──────┬─────┘                                             │   │   │
│  │         ▼                                                   │   │   │
│  │  ┌────────────┐                                             │   │   │
│  │  │  RECOVERY  │  ─ Restore systems                         │   │   │
│  │  └──────┬─────┘                                             │   │   │
│  │         ▼                                                   │   │   │
│  │  ┌────────────┐                                             │   │   │
│  │  │LESSONS LEARNED│ ─ Post-incident review                  │   │   │
│  │  └──────┬─────┘                                             │   │   │
│  │         │                                                   │   │   │
│  │         └───────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INCIDENT RESPONSE TEAM (IRT/CSIRT):                                    │
│  • Incident Manager, Security Analyst, IT Support                     │
│  • Legal, PR/Communications, Management                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CIA TRIAD:                                                             │
│  • Confidentiality: Data hanya untuk yang berwenang                   │
│  • Integrity: Data tidak diubah tanpa izin                            │
│  • Availability: Sistem tersedia saat dibutuhkan                      │
│                                                                         │
│  THREAT, VULNERABILITY, RISK:                                           │
│  • Threat: Potensi ancaman                                            │
│  • Vulnerability: Kelemahan sistem                                    │
│  • Risk = Threat × Vulnerability × Impact                             │
│                                                                         │
│  JENIS ANCAMAN:                                                         │
│  • Malware: Virus, worm, ransomware, trojan                          │
│  • Social Engineering: Phishing, pretexting                          │
│  • Network Attacks: DDoS, SQL injection, XSS                         │
│                                                                         │
│  KONTROL KEAMANAN:                                                      │
│  • Administrative: Policies, training                                 │
│  • Technical: Firewall, encryption, IDS                              │
│  • Physical: CCTV, access cards                                       │
│                                                                         │
│  KRIPTOGRAFI:                                                           │
│  • Symmetric: Same key (AES)                                          │
│  • Asymmetric: Public + Private key (RSA)                            │
│  • Hashing: One-way (SHA-256)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan CIA Triad dan berikan contoh masing-masing!

2. Apa perbedaan threat, vulnerability, dan risk?

3. Sebutkan 5 jenis malware dan jelaskan cara kerjanya!

4. Jelaskan perbedaan symmetric dan asymmetric encryption!

5. Apa fungsi firewall dan IDS/IPS dalam network security?
```

---

## 13. Referensi

1. Whitman, M.E. - Principles of Information Security
2. Stallings, W. - Cryptography and Network Security

---

## 14. Topik Selanjutnya

**Sistem Informasi Strategis**
- IT Strategic Alignment
- Competitive Advantage dengan SI
- Digital Transformation
