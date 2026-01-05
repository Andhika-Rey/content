# Keamanan Informasi Dasar
**Persona:** Dr. Ir. Bambang Susanto, M.T.
**Mata Kuliah:** Pengantar Sistem dan Teknologi Informasi
**Kode:** 01119
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** keamanan informasi, cybersecurity, CIA triad, malware, hacking, enkripsi, firewall, password

---

## 1. Pendahuluan

```
KEAMANAN INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Keamanan Informasi adalah praktik melindungi informasi dari akses    │
│  tidak sah, pengungkapan, gangguan, modifikasi, atau penghancuran     │
│  yang tidak diinginkan.                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA KEAMANAN INFORMASI PENTING?                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Kerugian finansial akibat serangan cyber: $6 Triliun (2021)  │   │
│  │ • Data pribadi adalah aset berharga                            │   │
│  │ • Reputasi perusahaan bergantung pada keamanan data            │   │
│  │ • Regulasi mengharuskan perlindungan data (GDPR, UU PDP)       │   │
│  │ • Serangan cyber semakin canggih dan sering                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STATISTIK:                                                            │
│  • Rata-rata 2,200 serangan cyber per hari                            │
│  • 95% pelanggaran keamanan karena human error                        │
│  • Biaya rata-rata data breach: $4.45 juta (2023)                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. CIA Triad

### 2.1 Tiga Pilar Keamanan Informasi

```
CIA TRIAD - FONDASI KEAMANAN INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                        ┌─────────────────┐                             │
│                        │ CONFIDENTIALITY │                             │
│                        │  (Kerahasiaan)  │                             │
│                        └────────┬────────┘                             │
│                                 │                                       │
│                    ┌────────────┼────────────┐                         │
│                    │            │            │                         │
│                    ▼            │            ▼                         │
│           ┌───────────────┐    │    ┌───────────────┐                 │
│           │   INTEGRITY   │◄───┴───►│ AVAILABILITY  │                 │
│           │  (Integritas) │         │(Ketersediaan) │                 │
│           └───────────────┘         └───────────────┘                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  C - CONFIDENTIALITY (Kerahasiaan)                                     │
│      • Data hanya bisa diakses oleh pihak yang berwenang              │
│      • Contoh: Enkripsi, Access Control, Password                     │
│                                                                         │
│  I - INTEGRITY (Integritas)                                            │
│      • Data tidak diubah oleh pihak tidak berwenang                   │
│      • Data akurat dan terpercaya                                     │
│      • Contoh: Hashing, Digital Signature, Checksums                  │
│                                                                         │
│  A - AVAILABILITY (Ketersediaan)                                       │
│      • Data dan sistem tersedia saat dibutuhkan                       │
│      • Contoh: Backup, Redundancy, DDoS Protection                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Contoh Penerapan CIA

| Prinsip | Ancaman | Proteksi |
|---------|---------|----------|
| **Confidentiality** | Data breach, eavesdropping | Enkripsi, 2FA, VPN |
| **Integrity** | Data tampering, virus | Hashing, digital signature |
| **Availability** | DDoS, hardware failure | Backup, load balancing |

---

## 3. Jenis Ancaman Cyber

### 3.1 Malware

```
JENIS-JENIS MALWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VIRUS                                                              │
│     ├── Menyebar dengan menempel pada file lain                       │
│     ├── Aktif saat file yang terinfeksi dijalankan                    │
│     └── Contoh: ILOVEYOU, Melissa                                     │
│                                                                         │
│  2. WORM                                                               │
│     ├── Menyebar sendiri tanpa bantuan user                           │
│     ├── Menyebar melalui jaringan                                     │
│     └── Contoh: WannaCry, Conficker                                   │
│                                                                         │
│  3. TROJAN                                                             │
│     ├── Menyamar sebagai software yang berguna                        │
│     ├── Membuka backdoor untuk attacker                               │
│     └── Contoh: Zeus, Emotet                                          │
│                                                                         │
│  4. RANSOMWARE                                                         │
│     ├── Mengenkripsi file korban                                      │
│     ├── Meminta tebusan (biasanya cryptocurrency)                     │
│     └── Contoh: WannaCry, LockBit, REvil                              │
│                                                                         │
│  5. SPYWARE                                                            │
│     ├── Mengintai aktivitas pengguna                                  │
│     ├── Mencuri data sensitif                                         │
│     └── Contoh: Keylogger, screen capture                             │
│                                                                         │
│  6. ADWARE                                                             │
│     ├── Menampilkan iklan yang tidak diinginkan                       │
│     └── Sering bundled dengan software gratis                         │
│                                                                         │
│  7. ROOTKIT                                                            │
│     ├── Menyembunyikan keberadaan malware lain                        │
│     └── Sangat sulit terdeteksi                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Serangan Cyber Lainnya

| Serangan | Deskripsi | Cara Kerja |
|----------|-----------|------------|
| **Phishing** | Penipuan untuk mencuri data | Email/website palsu |
| **Social Engineering** | Manipulasi psikologis | Menipu user untuk memberi info |
| **Man-in-the-Middle** | Penyadapan komunikasi | Intercept traffic jaringan |
| **DDoS** | Membanjiri server dengan traffic | Botnet mengirim request massal |
| **SQL Injection** | Menyisipkan kode SQL berbahaya | Input berbahaya ke form/URL |
| **XSS** | Menyisipkan script ke website | Script berbahaya di browser |
| **Brute Force** | Menebak password | Mencoba semua kombinasi |
| **Zero-Day** | Eksploitasi kerentanan baru | Menyerang sebelum patch tersedia |

---

## 4. Metode Proteksi

### 4.1 Enkripsi

```
ENKRIPSI - MELINDUNGI KERAHASIAAN DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Enkripsi mengubah data menjadi format tidak terbaca tanpa kunci.     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROSES ENKRIPSI:                                                      │
│                                                                         │
│  ┌──────────────┐     ┌───────────┐     ┌──────────────┐              │
│  │  Plaintext   │────►│  Encrypt  │────►│  Ciphertext  │              │
│  │ "Hello World"│     │  + KEY    │     │ "X#$@!&*^%"  │              │
│  └──────────────┘     └───────────┘     └──────────────┘              │
│                                                                         │
│  JENIS ENKRIPSI:                                                       │
│                                                                         │
│  1. SYMMETRIC ENCRYPTION                                               │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Kunci sama untuk enkripsi dan dekripsi                   │    │
│     │ • Lebih cepat                                              │    │
│     │ • Contoh: AES, DES, 3DES                                   │    │
│     │ • Masalah: Bagaimana berbagi kunci dengan aman?            │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. ASYMMETRIC ENCRYPTION                                              │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Dua kunci berbeda: Public Key & Private Key              │    │
│     │ • Public key untuk enkripsi, Private key untuk dekripsi    │    │
│     │ • Lebih aman untuk key exchange                            │    │
│     │ • Contoh: RSA, ECC, DSA                                    │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PENGGUNAAN:                                                           │
│  • HTTPS (SSL/TLS)                                                    │
│  • WhatsApp End-to-End Encryption                                     │
│  • Full Disk Encryption (BitLocker)                                   │
│  • Email Encryption (PGP)                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Authentication

| Metode | Deskripsi | Faktor |
|--------|-----------|--------|
| **Password** | Sesuatu yang kamu tahu | Knowledge |
| **Token/OTP** | Sesuatu yang kamu punya | Possession |
| **Biometric** | Sesuatu yang merupakan dirimu | Inherence |
| **2FA/MFA** | Kombinasi dua atau lebih faktor | Multi-factor |

### 4.3 Firewall

```
FIREWALL - FILTER TRAFFIC JARINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    ┌───────────────────────────┐                       │
│   INTERNET ────────│        FIREWALL           │──────── INTERNAL      │
│   (Untrusted)      │                           │         NETWORK       │
│                    │  ┌───────────────────┐   │         (Trusted)     │
│    Traffic ────────│─►│ Rules & Policies  │───│────► Allowed          │
│                    │  │                   │   │                        │
│    Malicious ──────│─►│  Block/Allow      │   │────► Blocked          │
│                    │  └───────────────────┘   │                        │
│                    └───────────────────────────┘                       │
│                                                                         │
│  JENIS FIREWALL:                                                       │
│  • Packet Filtering: Filter berdasarkan IP, port                      │
│  • Stateful Inspection: Melacak state koneksi                         │
│  • Application Layer: Inspect isi paket (WAF)                         │
│  • Next-Gen (NGFW): AI-powered, deep packet inspection                │
│                                                                         │
│  CONTOH:                                                               │
│  • Windows Defender Firewall                                          │
│  • iptables (Linux)                                                   │
│  • Palo Alto, Fortinet, Cisco ASA                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Best Practices Keamanan

### 5.1 Password yang Kuat

| Kriteria | Baik | Buruk |
|----------|------|-------|
| **Panjang** | Minimal 12 karakter | Kurang dari 8 |
| **Kompleksitas** | Huruf besar, kecil, angka, simbol | Hanya huruf kecil |
| **Unik** | Berbeda untuk setiap akun | Sama untuk semua akun |
| **Contoh Baik** | `K0mp!ek$P@ss2024` | `password123` |

### 5.2 Personal Security Checklist

```
CHECKLIST KEAMANAN PERSONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ☐ Gunakan password manager (Bitwarden, 1Password)                    │
│  ☐ Aktifkan 2FA untuk semua akun penting                              │
│  ☐ Update software dan OS secara rutin                                │
│  ☐ Backup data secara berkala (3-2-1 rule)                            │
│  ☐ Gunakan antivirus yang terupdate                                   │
│  ☐ Jangan klik link mencurigakan                                      │
│  ☐ Verifikasi email pengirim sebelum membuka attachment               │
│  ☐ Gunakan HTTPS untuk browsing                                       │
│  ☐ Hindari public WiFi untuk transaksi sensitif                       │
│  ☐ Enkripsi hard disk laptop                                          │
│  ☐ Lock screen saat meninggalkan komputer                             │
│  ☐ Jangan share password dengan siapapun                              │
│                                                                         │
│  BACKUP 3-2-1:                                                         │
│  • 3 copy data                                                        │
│  • 2 media berbeda (local + cloud)                                    │
│  • 1 offsite (di lokasi berbeda)                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Keamanan Jaringan

### 6.1 Proteksi Jaringan

| Metode | Fungsi |
|--------|--------|
| **VPN** | Enkripsi koneksi, sembunyikan IP |
| **IDS/IPS** | Deteksi dan cegah intrusi |
| **Network Segmentation** | Pisahkan jaringan sensitif |
| **DMZ** | Zona buffer untuk public services |
| **SSL/TLS** | Enkripsi komunikasi web |
| **WPA3** | Protokol keamanan WiFi terbaru |

### 6.2 Keamanan WiFi

| Protokol | Keamanan | Rekomendasi |
|----------|----------|-------------|
| **WEP** | Sangat lemah | ❌ Jangan gunakan |
| **WPA** | Lemah | ❌ Jangan gunakan |
| **WPA2** | Cukup aman | ✓ Acceptable |
| **WPA3** | Paling aman | ✓ Recommended |

---

## 7. Regulasi dan Standar

### 7.1 Regulasi

| Regulasi | Wilayah | Fokus |
|----------|---------|-------|
| **GDPR** | Eropa | Perlindungan data pribadi |
| **UU PDP** | Indonesia | Perlindungan data pribadi |
| **HIPAA** | Amerika (Healthcare) | Data kesehatan |
| **PCI-DSS** | Global | Data kartu kredit |
| **SOX** | Amerika | Keuangan perusahaan publik |

### 7.2 Framework Keamanan

| Framework | Deskripsi |
|-----------|-----------|
| **ISO 27001** | Standar manajemen keamanan informasi |
| **NIST CSF** | Framework keamanan cyber dari US |
| **CIS Controls** | Best practices keamanan prioritas |
| **COBIT** | IT governance framework |

---

## 8. Rangkuman

```
RINGKASAN KEAMANAN INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CIA TRIAD                                                          │
│     • Confidentiality: Data rahasia                                   │
│     • Integrity: Data akurat                                          │
│     • Availability: Data tersedia                                     │
│                                                                         │
│  2. ANCAMAN CYBER                                                      │
│     • Malware: Virus, Worm, Trojan, Ransomware                       │
│     • Serangan: Phishing, DDoS, SQL Injection, Social Engineering    │
│                                                                         │
│  3. METODE PROTEKSI                                                    │
│     • Enkripsi: AES (symmetric), RSA (asymmetric)                    │
│     • Authentication: Password, 2FA, Biometric                       │
│     • Firewall: Filter traffic jaringan                              │
│                                                                         │
│  4. BEST PRACTICES                                                     │
│     • Password kuat dan unik                                          │
│     • 2FA untuk semua akun                                           │
│     • Update software rutin                                           │
│     • Backup 3-2-1                                                    │
│                                                                         │
│  5. REGULASI                                                           │
│     • GDPR (Eropa), UU PDP (Indonesia)                               │
│     • ISO 27001, NIST CSF                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Teori

```
SOAL:

1. Jelaskan CIA Triad dengan contoh penerapannya di:
   a) Internet banking
   b) Email perusahaan
   c) E-commerce

2. Apa perbedaan antara virus, worm, dan trojan?

3. Mengapa 2FA lebih aman daripada hanya password?
```

### Latihan 2: Praktik

```
SOAL:

1. Buat password yang kuat mengikuti best practices.
   Jelaskan mengapa password tersebut kuat.

2. Identifikasi 3 email phishing dan jelaskan ciri-cirinya.

3. Aktifkan 2FA pada salah satu akun Anda (Google, GitHub)
   dan dokumentasikan prosesnya.
```

---

## 10. Referensi

1. Whitman & Mattord. *Principles of Information Security*. Cengage.
2. NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
3. OWASP: https://owasp.org
4. BSSN (Badan Siber dan Sandi Negara): https://bssn.go.id

---

## 11. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengantar Cloud Computing**
- Konsep cloud computing
- Model layanan (IaaS, PaaS, SaaS)
- Provider cloud (AWS, Azure, GCP)
