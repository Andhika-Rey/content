# Application Layer
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** application layer, HTTP, DNS, DHCP, FTP, SMTP, POP3, IMAP, client-server, P2P

---

## 1. Fungsi Application Layer

```
APPLICATION LAYER OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POSISI DALAM OSI/TCP-IP:                                              │
│                                                                         │
│  Application ←── LAYER 7 (User interface to network)                  │
│  Presentation ─── (Data formatting, encryption) ─┐                    │
│  Session    ───── (Dialog control) ─────────────┴─► Combined in       │
│  Transport  ──────────────────────────────────────    TCP/IP model    │
│  Network    ──────────────────────────────────────                     │
│  Data Link  ──────────────────────────────────────                     │
│  Physical   ──────────────────────────────────────                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│                                                                         │
│  • Interface antara user dan network services                         │
│  • Menyediakan protokol untuk aplikasi                                │
│  • Data formatting dan presentation                                   │
│  • User authentication                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  APPLICATION ARCHITECTURES:                                            │
│                                                                         │
│  1. CLIENT-SERVER                                                      │
│                                                                         │
│        ┌──────────┐                                                    │
│        │  SERVER  │ (Always-on, permanent IP, data center)           │
│        └────┬─────┘                                                    │
│             │                                                          │
│      ┌──────┴──────┬──────────────┐                                   │
│      ▼             ▼              ▼                                    │
│   ┌──────┐     ┌──────┐      ┌──────┐                                 │
│   │Client│     │Client│      │Client│ (Intermittent, dynamic IP)     │
│   └──────┘     └──────┘      └──────┘                                 │
│                                                                         │
│  Examples: HTTP, FTP, SMTP, DNS                                       │
│                                                                         │
│  2. PEER-TO-PEER (P2P)                                                 │
│                                                                         │
│   ┌──────┐◄────────────────────►┌──────┐                              │
│   │ Peer │                      │ Peer │                              │
│   └──────┘                      └──────┘                              │
│       ▲                              ▲                                 │
│       │                              │                                 │
│       └────────►┌──────┐◄────────────┘                                 │
│                 │ Peer │                                               │
│                 └──────┘                                               │
│                                                                         │
│  No dedicated server, peers act as both client & server              │
│  Examples: BitTorrent, Skype, Bitcoin                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. DNS (Domain Name System)

### 2.1 DNS Overview

```
DNS - DOMAIN NAME SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Translate domain names to IP addresses                      │
│  Port: 53 (UDP for queries, TCP for zone transfers)                   │
│                                                                         │
│  www.google.com  ──DNS Query──►  142.250.185.68                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DNS NAMESPACE HIERARCHY:                                              │
│                                                                         │
│                          . (Root)                                      │
│                            │                                           │
│           ┌────────────────┼────────────────┐                         │
│           │                │                │                          │
│         .com             .org             .id                          │
│           │                │                │                          │
│     ┌─────┴─────┐         ...         ┌────┴────┐                     │
│     │           │                     │         │                      │
│  google     facebook               .ac.id    .go.id                    │
│     │           │                     │                                │
│   www         www                   ui                                 │
│                                       │                                │
│                                    www.ui.ac.id                        │
│                                                                         │
│  FQDN (Fully Qualified Domain Name):                                  │
│  www.google.com.    (Note the trailing dot = root)                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DNS RESOURCE RECORDS (RR):                                            │
│                                                                         │
│  ┌──────────┬──────────────────────────────────────────────────────┐  │
│  │ Type     │ Description                                          │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ A        │ IPv4 address                                         │  │
│  │          │ google.com → 142.250.185.68                         │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ AAAA     │ IPv6 address                                         │  │
│  │          │ google.com → 2607:f8b0:4004:800::200e                │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ CNAME    │ Canonical name (alias)                               │  │
│  │          │ www.google.com → google.com                          │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ MX       │ Mail exchanger                                       │  │
│  │          │ google.com → aspmx.l.google.com (priority 10)       │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ NS       │ Name server (authoritative)                          │  │
│  │          │ google.com → ns1.google.com                          │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ TXT      │ Text record (verification, SPF, DKIM)                │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ PTR      │ Reverse lookup (IP → domain)                         │  │
│  ├──────────┼──────────────────────────────────────────────────────┤  │
│  │ SOA      │ Start of Authority (zone info)                       │  │
│  └──────────┴──────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 DNS Resolution Process

```
DNS RESOLUTION (Iterative Query)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  User types: www.example.com                                           │
│                                                                         │
│   ┌────────────┐       1. Query: www.example.com?                     │
│   │   Client   │─────────────────────────────────────►┌───────────────┐│
│   │  Browser   │◄─────────────────────────────────────│Local DNS      ││
│   └────────────┘       8. Answer: 93.184.216.34      │(Recursive)    ││
│                                                       └───────┬───────┘│
│                                                               │        │
│   ┌───────────────────────────────────────────────────────────┘        │
│   │                                                                    │
│   │    2. Query: www.example.com?                                     │
│   │          │                                                         │
│   │          ▼                                                         │
│   │   ┌─────────────┐                                                 │
│   │   │Root Server  │   3. Referral: Ask .com servers                 │
│   │   │ (.)         │      NS for .com: a.gtld-servers.net           │
│   │   └─────────────┘                                                 │
│   │          │                                                         │
│   │    4. Query: www.example.com?                                     │
│   │          ▼                                                         │
│   │   ┌─────────────┐                                                 │
│   │   │TLD Server   │   5. Referral: Ask example.com servers         │
│   │   │ (.com)      │      NS for example.com: ns1.example.com       │
│   │   └─────────────┘                                                 │
│   │          │                                                         │
│   │    6. Query: www.example.com?                                     │
│   │          ▼                                                         │
│   │   ┌─────────────────┐                                             │
│   │   │Authoritative    │   7. Answer: 93.184.216.34                  │
│   │   │Server (example) │                                             │
│   │   └─────────────────┘                                             │
│   │          │                                                         │
│   └──────────┘                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CACHING:                                                              │
│  • Each step is cached with TTL (Time To Live)                        │
│  • Subsequent queries answered from cache                             │
│  • Reduces DNS traffic significantly                                  │
│                                                                         │
│  DNS SERVER TYPES:                                                     │
│  • Recursive Resolver: Does full resolution for client               │
│  • Authoritative: Holds actual records for domain                    │
│  • Root Server: 13 root server clusters worldwide                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. DHCP (Dynamic Host Configuration Protocol)

```
DHCP - DYNAMIC HOST CONFIGURATION PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Automatically assign IP configuration to hosts              │
│  Port: 67 (Server), 68 (Client) - UDP                                 │
│                                                                         │
│  WHAT DHCP PROVIDES:                                                   │
│  • IP address                                                         │
│  • Subnet mask                                                        │
│  • Default gateway                                                    │
│  • DNS server(s)                                                      │
│  • Lease time                                                         │
│  • (Optional) WINS, NTP, etc.                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DORA PROCESS (4-step):                                                │
│                                                                         │
│      CLIENT                                        SERVER              │
│    (0.0.0.0)                                                           │
│         │                                             │                │
│         │────── D: DISCOVER (broadcast) ─────────────►│                │
│         │       "Anyone have an IP for me?"           │                │
│         │       Src: 0.0.0.0, Dst: 255.255.255.255   │                │
│         │                                             │                │
│         │◄───── O: OFFER ────────────────────────────│                │
│         │       "Here's 192.168.1.100, want it?"     │                │
│         │       (may get multiple offers)            │                │
│         │                                             │                │
│         │────── R: REQUEST (broadcast) ──────────────►│                │
│         │       "Yes, I'll take 192.168.1.100"       │                │
│         │       (informs all servers of choice)      │                │
│         │                                             │                │
│         │◄───── A: ACKNOWLEDGE ──────────────────────│                │
│         │       "Confirmed! Here's your config"      │                │
│         │                                             │                │
│    (192.168.1.100)                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LEASE RENEWAL:                                                        │
│                                                                         │
│   │←──────────────── Lease Time ────────────────────►│                │
│   │                                                   │                │
│   │    T1 (50%)           T2 (87.5%)                 │                │
│   │       │                    │                      │                │
│  ─┼───────┼────────────────────┼──────────────────────┼─               │
│   │       │                    │                      │                │
│   Start   Unicast              Broadcast              Expire          │
│           renewal              renewal                                │
│                                                                         │
│  T1: Client attempts renewal with original server (unicast)          │
│  T2: If T1 fails, broadcast to any server                            │
│  Expire: Must restart DORA process                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DHCP RELAY:                                                           │
│                                                                         │
│  Client ──► Router ──relay──► DHCP Server                             │
│  (LAN A)   (ip helper-      (Different LAN)                           │
│             address)                                                   │
│                                                                         │
│  Used when DHCP server is on different subnet                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. HTTP/HTTPS

### 4.1 HTTP Basics

```
HTTP - HYPERTEXT TRANSFER PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Transfer web content (HTML, images, files)                  │
│  Port: 80 (HTTP), 443 (HTTPS) - TCP                                   │
│  Current Version: HTTP/3 (over QUIC/UDP)                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REQUEST-RESPONSE MODEL:                                               │
│                                                                         │
│  Browser                                           Web Server          │
│     │                                                  │               │
│     │────── HTTP Request ─────────────────────────────►│               │
│     │       GET /index.html HTTP/1.1                  │               │
│     │       Host: www.example.com                     │               │
│     │                                                  │               │
│     │◄───── HTTP Response ────────────────────────────│               │
│     │       HTTP/1.1 200 OK                           │               │
│     │       Content-Type: text/html                   │               │
│     │       <html>...</html>                          │               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HTTP METHODS:                                                         │
│                                                                         │
│  ┌────────────┬───────────────────────────────────────────────────────┐│
│  │ Method     │ Description                                           ││
│  ├────────────┼───────────────────────────────────────────────────────┤│
│  │ GET        │ Retrieve resource (idempotent, cacheable)            ││
│  │ POST       │ Submit data (not idempotent)                         ││
│  │ PUT        │ Replace resource                                     ││
│  │ PATCH      │ Partial update                                       ││
│  │ DELETE     │ Remove resource                                      ││
│  │ HEAD       │ GET without body (metadata only)                     ││
│  │ OPTIONS    │ Check allowed methods (CORS preflight)               ││
│  └────────────┴───────────────────────────────────────────────────────┘│
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HTTP STATUS CODES:                                                    │
│                                                                         │
│  1xx - Informational                                                   │
│  • 100 Continue                                                       │
│                                                                         │
│  2xx - Success                                                         │
│  • 200 OK                                                             │
│  • 201 Created                                                        │
│  • 204 No Content                                                     │
│                                                                         │
│  3xx - Redirection                                                     │
│  • 301 Moved Permanently                                              │
│  • 302 Found (temporary redirect)                                     │
│  • 304 Not Modified (use cache)                                       │
│                                                                         │
│  4xx - Client Error                                                    │
│  • 400 Bad Request                                                    │
│  • 401 Unauthorized                                                   │
│  • 403 Forbidden                                                      │
│  • 404 Not Found                                                      │
│  • 405 Method Not Allowed                                             │
│                                                                         │
│  5xx - Server Error                                                    │
│  • 500 Internal Server Error                                         │
│  • 502 Bad Gateway                                                    │
│  • 503 Service Unavailable                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 HTTP Versions and HTTPS

```
HTTP VERSIONS & HTTPS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HTTP VERSION COMPARISON:                                              │
│                                                                         │
│  ┌─────────────┬──────────────────────────────────────────────────────┐│
│  │ Version     │ Features                                             ││
│  ├─────────────┼──────────────────────────────────────────────────────┤│
│  │ HTTP/1.0    │ • New connection per request                        ││
│  │ (1996)      │ • No persistent connections                         ││
│  ├─────────────┼──────────────────────────────────────────────────────┤│
│  │ HTTP/1.1    │ • Persistent connections (keep-alive)               ││
│  │ (1997)      │ • Pipelining (limited use)                          ││
│  │             │ • Host header required                              ││
│  │             │ • HEAD-OF-LINE blocking problem                     ││
│  ├─────────────┼──────────────────────────────────────────────────────┤│
│  │ HTTP/2      │ • Binary protocol (not text)                        ││
│  │ (2015)      │ • Multiplexing (multiple streams, one connection)   ││
│  │             │ • Header compression (HPACK)                        ││
│  │             │ • Server push                                       ││
│  │             │ • Still TCP, still head-of-line at TCP level        ││
│  ├─────────────┼──────────────────────────────────────────────────────┤│
│  │ HTTP/3      │ • Based on QUIC (UDP, not TCP)                      ││
│  │ (2022)      │ • No head-of-line blocking                          ││
│  │             │ • Built-in encryption                               ││
│  │             │ • Faster connection establishment                   ││
│  └─────────────┴──────────────────────────────────────────────────────┘│
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HTTPS (HTTP Secure):                                                  │
│                                                                         │
│  HTTP + TLS (Transport Layer Security)                                │
│                                                                         │
│  Client                                            Server              │
│     │                                                  │               │
│     │────── TCP 3-way handshake ──────────────────────►│               │
│     │                                                  │               │
│     │────── TLS Handshake ────────────────────────────►│               │
│     │       • Client Hello                             │               │
│     │       • Server Hello + Certificate               │               │
│     │       • Key Exchange                             │               │
│     │       • Finished                                 │               │
│     │                                                  │               │
│     │═══════ Encrypted HTTP traffic ═════════════════►│               │
│     │                                                  │               │
│                                                                         │
│  CERTIFICATE CHAIN:                                                    │
│  Root CA → Intermediate CA → Server Certificate                       │
│                                                                         │
│  BENEFITS:                                                             │
│  • Encryption (confidentiality)                                       │
│  • Integrity (no tampering)                                           │
│  • Authentication (verify server identity)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Email Protocols

```
EMAIL PROTOCOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EMAIL FLOW:                                                           │
│                                                                         │
│  Sender                                               Receiver          │
│  (alice@a.com)                                       (bob@b.com)       │
│      │                                                     │           │
│      │──SMTP──►┌─────────────┐                             │           │
│      │  (25)   │ Mail Server │──SMTP──►┌─────────────┐     │           │
│  ┌───────┐     │    A        │  (25)   │ Mail Server │     │           │
│  │ MUA   │     └─────────────┘         │    B        │◄──┬─┘           │
│  │(Email │                             └─────────────┘   │             │
│  │Client)│                                     ▲         │             │
│  └───────┘                                     │      ┌──────┐         │
│                                           POP3/IMAP   │ MUA  │         │
│                                          (110/143)    └──────┘         │
│                                                                         │
│  MUA = Mail User Agent (Outlook, Gmail, Thunderbird)                  │
│  MTA = Mail Transfer Agent (Server)                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SMTP (Simple Mail Transfer Protocol):                                 │
│  Port: 25 (server-to-server), 587 (submission), 465 (SMTPS)           │
│  Direction: PUSH (sending mail)                                       │
│                                                                         │
│  Typical SMTP conversation:                                            │
│  C: HELO sender.com                                                   │
│  S: 250 Hello sender.com                                              │
│  C: MAIL FROM:<alice@sender.com>                                      │
│  S: 250 OK                                                            │
│  C: RCPT TO:<bob@receiver.com>                                        │
│  S: 250 OK                                                            │
│  C: DATA                                                              │
│  S: 354 Start mail input                                              │
│  C: Subject: Hello                                                    │
│  C: Hi Bob!                                                           │
│  C: .                                                                 │
│  S: 250 Message accepted                                              │
│  C: QUIT                                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POP3 vs IMAP:                                                         │
│                                                                         │
│  ┌───────────────┬───────────────────────┬───────────────────────────┐ │
│  │ Feature       │ POP3 (110/995)        │ IMAP (143/993)            │ │
│  ├───────────────┼───────────────────────┼───────────────────────────┤ │
│  │ Download      │ Download & delete     │ Keep on server            │ │
│  │               │ from server           │                           │ │
│  ├───────────────┼───────────────────────┼───────────────────────────┤ │
│  │ Multi-device  │ ❌ Poor               │ ✓ Excellent              │ │
│  ├───────────────┼───────────────────────┼───────────────────────────┤ │
│  │ Folders       │ Inbox only            │ Server-side folders      │ │
│  ├───────────────┼───────────────────────┼───────────────────────────┤ │
│  │ Offline       │ ✓ Full offline       │ Partial (headers)        │ │
│  ├───────────────┼───────────────────────┼───────────────────────────┤ │
│  │ Server space  │ Low (downloaded)      │ High (stored)            │ │
│  └───────────────┴───────────────────────┴───────────────────────────┘ │
│                                                                         │
│  Modern: IMAP preferred, POP3 legacy                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. FTP & File Transfer

```
FTP - FILE TRANSFER PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Transfer files between client and server                    │
│  Port: 21 (Control), 20 (Data) - TCP                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TWO CHANNELS:                                                         │
│                                                                         │
│  Client                                            Server              │
│     │                                                  │               │
│     │═════════ Control (Port 21) ═══════════════════► │               │
│     │          Commands: USER, PASS, LIST, GET, PUT   │               │
│     │                                                  │               │
│     │═════════ Data (Port 20 or random) ════════════► │               │
│     │          File content, directory listing        │               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ACTIVE vs PASSIVE MODE:                                               │
│                                                                         │
│  ACTIVE MODE:                                                          │
│  1. Client opens control to server:21                                 │
│  2. Client sends PORT command (client's data port)                    │
│  3. Server connects FROM server:20 TO client:xxxx                     │
│  ⚠️  Problem: NAT/Firewall may block incoming connection             │
│                                                                         │
│  PASSIVE MODE (PASV):                                                  │
│  1. Client opens control to server:21                                 │
│  2. Client sends PASV command                                         │
│  3. Server replies with port number                                   │
│  4. Client connects TO server:yyyy                                    │
│  ✓  Works better with NAT/Firewall                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FTP VARIANTS:                                                         │
│                                                                         │
│  FTP:    Plain text (insecure)                                        │
│  FTPS:   FTP + TLS/SSL (explicit or implicit)                        │
│  SFTP:   SSH File Transfer Protocol (not related to FTP!)            │
│  SCP:    Secure Copy (over SSH)                                       │
│                                                                         │
│  ┌─────────────┬─────────────┬─────────────────────────────────────┐  │
│  │ Protocol    │ Port        │ Security                            │  │
│  ├─────────────┼─────────────┼─────────────────────────────────────┤  │
│  │ FTP         │ 21          │ None                                │  │
│  │ FTPS        │ 990 (impl)  │ TLS                                 │  │
│  │ SFTP        │ 22          │ SSH                                 │  │
│  │ SCP         │ 22          │ SSH                                 │  │
│  └─────────────┴─────────────┴─────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Other Application Protocols

```
OTHER APPLICATION LAYER PROTOCOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TELNET & SSH                                                          │
│  ────────────                                                          │
│                                                                         │
│  TELNET (Port 23):                                                     │
│  • Remote terminal access                                             │
│  • ⚠️  INSECURE - Plain text including passwords                     │
│  • Legacy, avoid use                                                  │
│                                                                         │
│  SSH (Port 22):                                                        │
│  • Secure Shell - Encrypted remote access                             │
│  • Authentication: Password or public key                             │
│  • Also: Port forwarding, SFTP, SCP                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SNMP (Simple Network Management Protocol)                            │
│  ─────────────────────────────────────────                            │
│                                                                         │
│  Port: 161 (agent), 162 (trap) - UDP                                  │
│  Purpose: Network device monitoring and management                    │
│                                                                         │
│  Manager ◄─── GET/SET ───► Agent                                     │
│           ◄─── TRAP ─────── (unsolicited alert)                       │
│                                                                         │
│  MIB (Management Information Base): Database of device info          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NTP (Network Time Protocol)                                           │
│  ────────────────────────────                                          │
│                                                                         │
│  Port: 123 - UDP                                                       │
│  Purpose: Synchronize clocks across network                           │
│                                                                         │
│  Stratum hierarchy:                                                    │
│  Stratum 0: Atomic clock, GPS                                         │
│  Stratum 1: Directly connected to Stratum 0                          │
│  Stratum 2: Syncs from Stratum 1                                      │
│  ...                                                                   │
│                                                                         │
│  Public: pool.ntp.org, time.google.com                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LDAP (Lightweight Directory Access Protocol)                          │
│  ─────────────────────────────────────────────                        │
│                                                                         │
│  Port: 389, 636 (LDAPS) - TCP                                         │
│  Purpose: Directory services (user authentication, lookup)           │
│  Example: Microsoft Active Directory                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RDP (Remote Desktop Protocol)                                         │
│  ──────────────────────────────                                        │
│                                                                         │
│  Port: 3389 - TCP                                                      │
│  Purpose: Remote GUI access to Windows                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Protocol Summary

```
APPLICATION LAYER PROTOCOL SUMMARY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────┬────────┬─────────┬──────────────────────────────────────┐│
│  │ Protocol │ Port   │TCP/UDP  │ Purpose                              ││
│  ├──────────┼────────┼─────────┼──────────────────────────────────────┤│
│  │ HTTP     │ 80     │ TCP     │ Web (unencrypted)                    ││
│  │ HTTPS    │ 443    │ TCP     │ Web (encrypted/TLS)                  ││
│  │ DNS      │ 53     │ UDP/TCP │ Name resolution                      ││
│  │ DHCP     │ 67/68  │ UDP     │ IP configuration                     ││
│  │ FTP      │ 21/20  │ TCP     │ File transfer                        ││
│  │ SFTP     │ 22     │ TCP     │ Secure file transfer                 ││
│  │ SSH      │ 22     │ TCP     │ Secure remote access                 ││
│  │ Telnet   │ 23     │ TCP     │ Remote access (insecure)             ││
│  │ SMTP     │ 25/587 │ TCP     │ Send email                           ││
│  │ POP3     │ 110    │ TCP     │ Receive email (download)             ││
│  │ IMAP     │ 143    │ TCP     │ Receive email (sync)                 ││
│  │ SNMP     │ 161    │ UDP     │ Network management                   ││
│  │ NTP      │ 123    │ UDP     │ Time synchronization                 ││
│  │ LDAP     │ 389    │ TCP     │ Directory services                   ││
│  │ RDP      │ 3389   │ TCP     │ Windows remote desktop               ││
│  │ MySQL    │ 3306   │ TCP     │ Database                             ││
│  │ PostgreSQL│ 5432  │ TCP     │ Database                             ││
│  └──────────┴────────┴─────────┴──────────────────────────────────────┘│
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: DNS Query
Gunakan `nslookup` atau `dig` untuk query berbagai record type (A, MX, NS, TXT) untuk domain google.com. Dokumentasikan hasilnya.

### Latihan 2: HTTP Analysis
Gunakan `curl -v` atau browser DevTools untuk menganalisis HTTP request/response. Identifikasi headers, status code, dan content.

### Latihan 3: DHCP Troubleshooting
Jelaskan langkah troubleshooting jika client tidak mendapatkan IP dari DHCP server.

---

## 10. Ringkasan

```
RINGKASAN APPLICATION LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DNS (Domain Name System)                                              │
│  • Translates domain names to IP addresses                            │
│  • Hierarchical: Root → TLD → Authoritative                          │
│  • Resource Records: A, AAAA, MX, CNAME, NS, TXT                     │
│                                                                         │
│  DHCP (Dynamic Host Configuration)                                     │
│  • Automatic IP configuration                                         │
│  • DORA: Discover, Offer, Request, Acknowledge                       │
│  • Lease-based with renewal                                          │
│                                                                         │
│  HTTP/HTTPS                                                            │
│  • Web protocol, request-response model                               │
│  • Methods: GET, POST, PUT, DELETE, etc.                             │
│  • Status codes: 2xx success, 4xx client error, 5xx server           │
│  • HTTPS = HTTP + TLS encryption                                     │
│                                                                         │
│  EMAIL                                                                 │
│  • SMTP: Sending (push)                                              │
│  • POP3: Download & delete                                           │
│  • IMAP: Sync across devices                                         │
│                                                                         │
│  FILE TRANSFER                                                         │
│  • FTP: Two channels, active/passive mode                            │
│  • SFTP/SCP: Secure over SSH                                         │
│                                                                         │
│  REMOTE ACCESS                                                         │
│  • Telnet: Insecure, legacy                                          │
│  • SSH: Encrypted, preferred                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. RFC 1035 (DNS), RFC 2131 (DHCP)
2. RFC 9110-9114 (HTTP/1.1, HTTP/2, HTTP/3)
3. RFC 5321 (SMTP), RFC 3501 (IMAP)
4. Stevens "TCP/IP Illustrated Vol 1"
5. Kurose & Ross "Computer Networking"
