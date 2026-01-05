# Pengantar Jaringan dan Internet
**Persona:** Dr. Ir. Bambang Susanto, M.T.
**Mata Kuliah:** Pengantar Sistem dan Teknologi Informasi
**Kode:** 01119
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** jaringan komputer, internet, TCP/IP, LAN, WAN, router, protocol, WWW, IP address

---

## 1. Pendahuluan

```
JARINGAN KOMPUTER DAN INTERNET

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Jaringan Komputer adalah sekumpulan komputer dan perangkat yang       │
│  saling terhubung untuk berbagi data dan sumber daya.                 │
│                                                                         │
│  Internet adalah jaringan global yang menghubungkan miliaran           │
│  perangkat di seluruh dunia menggunakan protokol TCP/IP.              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA JARINGAN PENTING?                                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ✓ Resource Sharing     - Printer, storage, aplikasi            │   │
│  │ ✓ Communication        - Email, chat, video call               │   │
│  │ ✓ Information Access   - Website, database, cloud              │   │
│  │ ✓ Collaboration        - Dokumen bersama, project management   │   │
│  │ ✓ Entertainment        - Streaming, gaming online              │   │
│  │ ✓ E-Commerce           - Online shopping, banking              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis-Jenis Jaringan

### 2.1 Berdasarkan Jangkauan

```
KLASIFIKASI JARINGAN BERDASARKAN JANGKAUAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PAN (Personal Area Network)                                        │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Jangkauan: < 10 meter                                     │    │
│     │ • Contoh: Bluetooth, USB tethering                          │    │
│     │ • Use case: HP ke headset, HP ke laptop                     │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. LAN (Local Area Network)                                           │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Jangkauan: 1 gedung / area terbatas                       │    │
│     │ • Contoh: Jaringan kantor, lab komputer, rumah              │    │
│     │ • Teknologi: Ethernet, Wi-Fi                                │    │
│     │ • Speed: 100 Mbps - 10 Gbps                                 │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. MAN (Metropolitan Area Network)                                    │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Jangkauan: 1 kota / metropolitan                          │    │
│     │ • Contoh: Jaringan antar kampus, pemerintah kota            │    │
│     │ • Teknologi: Fiber optic, WiMAX                             │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  4. WAN (Wide Area Network)                                            │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │ • Jangkauan: Antar kota, negara, benua                      │    │
│     │ • Contoh: Internet, jaringan perusahaan multinasional       │    │
│     │ • Teknologi: Fiber optic, satelit, undersea cable           │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Berdasarkan Topologi

| Topologi | Deskripsi | Kelebihan | Kekurangan |
|----------|-----------|-----------|------------|
| **Bus** | Semua terhubung ke 1 kabel | Murah, sederhana | Jika kabel putus, semua down |
| **Star** | Semua terhubung ke hub/switch pusat | Mudah troubleshoot | Hub/switch rusak = semua down |
| **Ring** | Terhubung membentuk lingkaran | Data transfer efisien | 1 node rusak = jaringan terganggu |
| **Mesh** | Setiap node terhubung ke banyak node | Redundansi tinggi | Mahal, kompleks |
| **Tree** | Kombinasi star dan bus | Scalable | Backbone rusak = masalah besar |

---

## 3. Perangkat Jaringan

### 3.1 Hardware Jaringan

```
PERANGKAT KERAS JARINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. NIC (Network Interface Card)                                       │
│     • Kartu jaringan di komputer                                      │
│     • Wired (Ethernet) atau Wireless (Wi-Fi)                          │
│     • Memiliki MAC Address unik                                       │
│                                                                         │
│  2. HUB                                                                │
│     • Menghubungkan beberapa perangkat (Layer 1)                      │
│     • Broadcast ke semua port (tidak efisien)                         │
│     • Sudah jarang digunakan                                          │
│                                                                         │
│  3. SWITCH                                                             │
│     • Menghubungkan beberapa perangkat (Layer 2)                      │
│     • Mengirim data hanya ke port tujuan (MAC Address)                │
│     • Lebih efisien dari Hub                                          │
│                                                                         │
│  4. ROUTER                                                             │
│     • Menghubungkan jaringan berbeda (Layer 3)                        │
│     • Routing berdasarkan IP Address                                  │
│     • Menghubungkan LAN ke Internet                                   │
│                                                                         │
│  5. ACCESS POINT (AP)                                                  │
│     • Menyediakan koneksi wireless (Wi-Fi)                            │
│     • Menghubungkan perangkat wireless ke jaringan kabel              │
│                                                                         │
│  6. MODEM                                                              │
│     • Modulasi-Demodulasi                                             │
│     • Mengkonversi sinyal digital ke analog dan sebaliknya            │
│     • Menghubungkan ke ISP                                            │
│                                                                         │
│  7. FIREWALL (Appliance)                                               │
│     • Melindungi jaringan dari ancaman                                │
│     • Filter traffic masuk dan keluar                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Media Transmisi

| Media | Kecepatan | Jarak | Use Case |
|-------|-----------|-------|----------|
| **UTP (Cat 5e/6)** | 1-10 Gbps | 100m | LAN indoor |
| **STP** | 1-10 Gbps | 100m | Lingkungan interferensi |
| **Fiber Optic** | 10-400 Gbps | 100+ km | Backbone, WAN |
| **Wireless (Wi-Fi 6)** | 9.6 Gbps | 30-50m | Mobile, WLAN |
| **Satelit** | Variable | Global | Remote area |

---

## 4. Model OSI dan TCP/IP

### 4.1 Model OSI (7 Layer)

```
MODEL OSI - 7 LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Layer 7: APPLICATION                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Interface untuk user dan aplikasi                               │   │
│  │ Protokol: HTTP, FTP, SMTP, DNS                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Layer 6: PRESENTATION                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Format data, enkripsi, kompresi                                 │   │
│  │ Contoh: SSL/TLS, JPEG, ASCII                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Layer 5: SESSION                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Manajemen sesi komunikasi                                       │   │
│  │ Contoh: NetBIOS, RPC                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Layer 4: TRANSPORT                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Segmentasi, flow control, error recovery                        │   │
│  │ Protokol: TCP (reliable), UDP (fast)                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Layer 3: NETWORK                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Routing, pengalamatan IP                                        │   │
│  │ Protokol: IP, ICMP, Perangkat: Router                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Layer 2: DATA LINK                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ MAC Address, framing, error detection                           │   │
│  │ Perangkat: Switch, Bridge                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Layer 1: PHYSICAL                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Transmisi bit (0 dan 1)                                         │   │
│  │ Media: Kabel, Wi-Fi, Perangkat: Hub, Repeater                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Model TCP/IP (4 Layer)

| Layer TCP/IP | Setara OSI | Protokol |
|--------------|------------|----------|
| **Application** | 5, 6, 7 | HTTP, FTP, SMTP, DNS, SSH |
| **Transport** | 4 | TCP, UDP |
| **Internet** | 3 | IP, ICMP, ARP |
| **Network Access** | 1, 2 | Ethernet, Wi-Fi |

---

## 5. IP Addressing

### 5.1 IPv4

```
IPv4 ADDRESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT: 4 oktet, masing-masing 8 bit (0-255)                          │
│                                                                         │
│  Contoh: 192.168.1.100                                                 │
│                                                                         │
│  ┌─────────┬─────────┬─────────┬─────────┐                             │
│  │   192   │   168   │    1    │   100   │  (Desimal)                  │
│  ├─────────┼─────────┼─────────┼─────────┤                             │
│  │11000000 │10101000 │00000001 │01100100 │  (Biner)                    │
│  └─────────┴─────────┴─────────┴─────────┘                             │
│                                                                         │
│  KELAS IP ADDRESS:                                                     │
│  ─────────────────────────────────────────────────────────────────────  │
│  │ Class │ Range           │ Default Subnet │ Network/Host          │ │
│  ├───────┼─────────────────┼────────────────┼───────────────────────┤ │
│  │   A   │ 1.0.0.0 -       │ 255.0.0.0      │ 8 bit / 24 bit        │ │
│  │       │ 126.255.255.255 │ (/8)           │                       │ │
│  ├───────┼─────────────────┼────────────────┼───────────────────────┤ │
│  │   B   │ 128.0.0.0 -     │ 255.255.0.0    │ 16 bit / 16 bit       │ │
│  │       │ 191.255.255.255 │ (/16)          │                       │ │
│  ├───────┼─────────────────┼────────────────┼───────────────────────┤ │
│  │   C   │ 192.0.0.0 -     │ 255.255.255.0  │ 24 bit / 8 bit        │ │
│  │       │ 223.255.255.255 │ (/24)          │                       │ │
│  └───────┴─────────────────┴────────────────┴───────────────────────┘ │
│                                                                         │
│  PRIVATE IP (untuk jaringan lokal):                                    │
│  • Class A: 10.0.0.0 - 10.255.255.255                                 │
│  • Class B: 172.16.0.0 - 172.31.255.255                               │
│  • Class C: 192.168.0.0 - 192.168.255.255                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 IPv6

| Aspek | IPv4 | IPv6 |
|-------|------|------|
| **Panjang** | 32 bit | 128 bit |
| **Format** | Desimal, titik | Heksadesimal, colon |
| **Contoh** | 192.168.1.1 | 2001:0db8:85a3::8a2e:0370:7334 |
| **Jumlah Alamat** | ~4.3 miliar | ~340 undecillion |
| **NAT** | Sering digunakan | Tidak perlu |

---

## 6. Internet

### 6.1 Sejarah Internet

```
SEJARAH PERKEMBANGAN INTERNET

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1969  ARPANET                                                         │
│        │  • Dikembangkan DARPA (US Department of Defense)              │
│        │  • 4 node pertama: UCLA, Stanford, UCSB, Utah                 │
│        ▼                                                                │
│  1971  Email                                                           │
│        │  • Ray Tomlinson menciptakan email dengan simbol @            │
│        ▼                                                                │
│  1983  TCP/IP                                                          │
│        │  • ARPANET beralih ke TCP/IP                                  │
│        │  • Lahirnya "Internet" modern                                 │
│        ▼                                                                │
│  1989  World Wide Web                                                  │
│        │  • Tim Berners-Lee menciptakan WWW di CERN                    │
│        │  • HTML, HTTP, URL                                            │
│        ▼                                                                │
│  1993  Mosaic Browser                                                  │
│        │  • Browser grafis pertama                                     │
│        │  • Internet mulai populer                                     │
│        ▼                                                                │
│  1995  Komersial                                                       │
│        │  • Amazon, eBay, Yahoo                                        │
│        │  • Internet untuk umum                                        │
│        ▼                                                                │
│  2000s Social Media & Mobile                                           │
│        │  • Facebook (2004), YouTube (2005), Twitter (2006)            │
│        │  • iPhone (2007), Android                                     │
│        ▼                                                                │
│  2010s Cloud & IoT                                                     │
│        │  • Cloud computing, IoT, Big Data                             │
│        ▼                                                                │
│  2020s AI & 5G                                                         │
│          • Artificial Intelligence mainstream                          │
│          • 5G network, metaverse                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Komponen Internet

| Komponen | Fungsi |
|----------|--------|
| **ISP** | Penyedia layanan internet (Telkom, Biznet) |
| **DNS** | Mengkonversi domain ke IP (google.com → IP) |
| **Web Server** | Menyimpan dan melayani website |
| **CDN** | Mempercepat delivery content (Cloudflare, Akamai) |
| **Backbone** | Jaringan utama berkecepatan tinggi |

---

## 7. Protokol dan Layanan Internet

### 7.1 Protokol Utama

| Protokol | Port | Fungsi |
|----------|------|--------|
| **HTTP** | 80 | Transfer halaman web (tidak aman) |
| **HTTPS** | 443 | HTTP dengan enkripsi SSL/TLS |
| **FTP** | 21 | Transfer file |
| **SSH** | 22 | Remote access yang aman |
| **SMTP** | 25/587 | Mengirim email |
| **POP3** | 110 | Mengunduh email |
| **IMAP** | 143 | Sinkronisasi email |
| **DNS** | 53 | Resolusi nama domain |
| **DHCP** | 67/68 | Pemberian IP otomatis |

### 7.2 Layanan Internet

| Layanan | Deskripsi | Contoh |
|---------|-----------|--------|
| **WWW** | Halaman web yang saling terhubung | Website, blog |
| **Email** | Pesan elektronik | Gmail, Outlook |
| **Cloud Storage** | Penyimpanan online | Google Drive, Dropbox |
| **Streaming** | Media real-time | Netflix, Spotify |
| **VoIP** | Telepon via internet | Zoom, WhatsApp Call |
| **Social Media** | Platform interaksi sosial | Facebook, Instagram |
| **E-Commerce** | Jual beli online | Tokopedia, Shopee |

---

## 8. Keamanan Jaringan Dasar

### 8.1 Ancaman Jaringan

```
ANCAMAN KEAMANAN JARINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MALWARE                                                            │
│     • Virus, Worm, Trojan, Ransomware                                 │
│                                                                         │
│  2. PHISHING                                                           │
│     • Penipuan untuk mencuri data sensitif                            │
│     • Email/website palsu yang meniru yang asli                       │
│                                                                         │
│  3. MAN-IN-THE-MIDDLE (MITM)                                           │
│     • Penyadapan komunikasi antara 2 pihak                            │
│                                                                         │
│  4. DDoS (Distributed Denial of Service)                               │
│     • Membanjiri server dengan traffic hingga down                    │
│                                                                         │
│  5. SQL INJECTION                                                      │
│     • Menyisipkan kode SQL berbahaya ke input                         │
│                                                                         │
│  6. UNAUTHORIZED ACCESS                                                │
│     • Akses tanpa izin ke sistem/jaringan                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Proteksi Dasar

| Proteksi | Fungsi |
|----------|--------|
| **Firewall** | Filter traffic masuk/keluar |
| **Antivirus** | Deteksi dan hapus malware |
| **VPN** | Enkripsi koneksi, sembunyikan IP |
| **HTTPS** | Enkripsi data website |
| **Password Kuat** | Minimal 12 karakter, kombinasi |
| **2FA** | Verifikasi dua langkah |
| **Update** | Patch keamanan terbaru |

---

## 9. Rangkuman

```
RINGKASAN PENGANTAR JARINGAN DAN INTERNET

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. JENIS JARINGAN                                                     │
│     • PAN, LAN, MAN, WAN                                              │
│     • Topologi: Star, Bus, Ring, Mesh                                 │
│                                                                         │
│  2. PERANGKAT JARINGAN                                                 │
│     • Hub, Switch, Router, Access Point, Modem                        │
│                                                                         │
│  3. MODEL REFERENSI                                                    │
│     • OSI: 7 layer (Physical → Application)                           │
│     • TCP/IP: 4 layer (Network Access → Application)                  │
│                                                                         │
│  4. IP ADDRESSING                                                      │
│     • IPv4: 32 bit (192.168.1.1)                                      │
│     • IPv6: 128 bit (2001:db8::1)                                     │
│     • Private vs Public IP                                            │
│                                                                         │
│  5. INTERNET                                                           │
│     • Jaringan global berbasis TCP/IP                                 │
│     • Sejarah: ARPANET → WWW → Mobile → Cloud → AI                   │
│                                                                         │
│  6. PROTOKOL                                                           │
│     • HTTP/HTTPS, FTP, SSH, SMTP, DNS                                 │
│                                                                         │
│  7. KEAMANAN                                                           │
│     • Ancaman: Malware, Phishing, DDoS                                │
│     • Proteksi: Firewall, VPN, 2FA, HTTPS                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Teori

```
SOAL:

1. Jelaskan perbedaan antara Hub, Switch, dan Router!
   Pada layer OSI mana masing-masing bekerja?

2. Apa perbedaan IP Private dan IP Public? 
   Berikan contoh masing-masing!

3. Jelaskan fungsi DNS dan bagaimana prosesnya saat Anda
   mengetik google.com di browser!
```

### Latihan 2: Praktik

```
SOAL:

1. Buka Command Prompt (Windows) atau Terminal (Linux/Mac),
   jalankan perintah berikut dan catat hasilnya:
   - ipconfig (Windows) / ifconfig (Linux)
   - ping google.com
   - tracert google.com (Windows) / traceroute (Linux)
   - nslookup google.com

2. Identifikasi IP Address, Subnet Mask, Default Gateway,
   dan DNS Server dari komputer Anda.

3. Gambarkan topologi jaringan di rumah/kosan Anda beserta
   perangkat yang terhubung.
```

---

## 11. Referensi

1. Kurose, James. *Computer Networking: A Top-Down Approach*. Pearson.
2. Tanenbaum, A. *Computer Networks*. Pearson.
3. Cisco Networking Academy: https://www.netacad.com
4. APJII (Asosiasi Penyelenggara Jasa Internet Indonesia)

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Konsep Sistem Informasi**
- Definisi sistem informasi
- Komponen sistem informasi
- Jenis-jenis sistem informasi (TPS, MIS, DSS, EIS)
