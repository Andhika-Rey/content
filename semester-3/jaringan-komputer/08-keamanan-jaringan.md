# Keamanan Jaringan (Network Security)
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate-Advanced
**Keywords:** network security, firewall, VPN, encryption, IDS, IPS, malware, DoS, CIA triad

---

## 1. Konsep Dasar Keamanan Jaringan

### 1.1 CIA Triad

```
CIA TRIAD - SECURITY FUNDAMENTALS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         CONFIDENTIALITY                                │
│                               △                                        │
│                              ╱ ╲                                       │
│                             ╱   ╲                                      │
│                            ╱     ╲                                     │
│                           ╱  CIA  ╲                                    │
│                          ╱   TRIAD ╲                                   │
│                         ╱           ╲                                  │
│                        ╱             ╲                                 │
│                       △───────────────△                                │
│                 INTEGRITY           AVAILABILITY                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONFIDENTIALITY (Kerahasiaan):                                        │
│  • Data hanya dapat diakses oleh pihak yang berwenang                 │
│  • Methods: Encryption, Access Control, Authentication                │
│  • Threat: Eavesdropping, Data breach                                 │
│                                                                         │
│  INTEGRITY (Integritas):                                               │
│  • Data tidak dimodifikasi tanpa izin                                 │
│  • Methods: Hashing, Digital signatures, Checksums                    │
│  • Threat: Man-in-the-middle, Data tampering                         │
│                                                                         │
│  AVAILABILITY (Ketersediaan):                                          │
│  • Sistem dan data tersedia saat dibutuhkan                          │
│  • Methods: Redundancy, Backup, DDoS protection                      │
│  • Threat: DoS/DDoS, Hardware failure                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADDITIONAL PRINCIPLES:                                                │
│                                                                         │
│  AUTHENTICATION: Verifying identity ("Who are you?")                  │
│  AUTHORIZATION: Permission check ("What can you do?")                 │
│  ACCOUNTING: Logging activities ("What did you do?")                  │
│  NON-REPUDIATION: Cannot deny actions (Digital signatures)           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Common Threats

```
NETWORK SECURITY THREATS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  THREAT CATEGORIES:                                                    │
│                                                                         │
│  1. PASSIVE ATTACKS (Listening)                                        │
│  ────────────────────────────────                                      │
│     • Eavesdropping / Sniffing                                        │
│     • Traffic analysis                                                │
│     • Reconnaissance                                                   │
│                                                                         │
│     Attacker ◄─── (listening) ───┐                                    │
│                                   │                                    │
│     Alice ═══════════════════════► Bob                                │
│                   Data                                                │
│                                                                         │
│  2. ACTIVE ATTACKS (Modifying)                                         │
│  ─────────────────────────────────                                     │
│     • Modification of data                                            │
│     • Masquerade/Spoofing                                             │
│     • Replay attacks                                                   │
│     • Denial of Service                                               │
│                                                                         │
│     Attacker ──── (intercept & modify) ───┐                           │
│                                            ▼                           │
│     Alice ════════════X════════════════► "Bob" (fake)                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON ATTACK TYPES:                                                  │
│                                                                         │
│  ┌────────────────────┬─────────────────────────────────────────────┐ │
│  │ Attack             │ Description                                 │ │
│  ├────────────────────┼─────────────────────────────────────────────┤ │
│  │ Malware            │ Virus, worm, trojan, ransomware            │ │
│  │ Phishing           │ Fake emails/sites to steal credentials      │ │
│  │ DoS/DDoS           │ Overwhelm system with traffic              │ │
│  │ MITM               │ Intercept communication between parties    │ │
│  │ SQL Injection      │ Malicious SQL in input fields              │ │
│  │ XSS                │ Inject scripts into web pages              │ │
│  │ Brute Force        │ Try all password combinations              │ │
│  │ Social Engineering │ Manipulate humans for access               │ │
│  │ Zero-day           │ Exploit unknown vulnerabilities            │ │
│  │ ARP Spoofing       │ Fake ARP to redirect traffic               │ │
│  │ DNS Spoofing       │ Fake DNS responses                         │ │
│  └────────────────────┴─────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Kriptografi (Cryptography)

### 2.1 Types of Encryption

```
ENCRYPTION TYPES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SYMMETRIC ENCRYPTION (Same key)                                    │
│  ────────────────────────────────────                                  │
│                                                                         │
│  ┌──────────┐    Key: ABC123     ┌──────────┐                         │
│  │  Alice   │◄──────────────────►│   Bob    │                         │
│  └──────────┘                     └──────────┘                         │
│       │                                 │                              │
│  Plaintext ──► [Encrypt] ──► Ciphertext ──► [Decrypt] ──► Plaintext   │
│               (Key ABC123)              (Key ABC123)                   │
│                                                                         │
│  ALGORITHMS:                                                           │
│  • AES (Advanced Encryption Standard) - Current standard, 128/256 bit │
│  • DES (Data Encryption Standard) - Legacy, 56 bit, broken            │
│  • 3DES - Triple DES, legacy                                          │
│  • ChaCha20 - Modern, fast on software                                │
│                                                                         │
│  PROS: Fast                                                            │
│  CONS: Key distribution problem                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. ASYMMETRIC ENCRYPTION (Key pair: Public + Private)                │
│  ─────────────────────────────────────────────────────                │
│                                                                         │
│  ┌──────────┐                         ┌──────────┐                    │
│  │  Alice   │                         │   Bob    │                    │
│  │ Private  │                         │ Private  │                    │
│  │ + Public │                         │ + Public │                    │
│  └──────────┘                         └──────────┘                    │
│                                                                         │
│  ENCRYPTION:                                                           │
│  Alice encrypts with Bob's PUBLIC key                                 │
│  Only Bob can decrypt with his PRIVATE key                           │
│                                                                         │
│  Plaintext ──► [Encrypt with Bob's Public] ──► Only Bob can decrypt  │
│                                                                         │
│  DIGITAL SIGNATURE:                                                    │
│  Alice signs with her PRIVATE key                                     │
│  Anyone can verify with Alice's PUBLIC key                           │
│                                                                         │
│  Message ──► [Sign with Alice's Private] ──► Anyone can verify       │
│                                                                         │
│  ALGORITHMS:                                                           │
│  • RSA (2048+ bits)                                                   │
│  • ECC (Elliptic Curve) - Smaller keys, same security               │
│  • DSA (Digital Signature Algorithm)                                  │
│                                                                         │
│  PROS: Solves key distribution                                        │
│  CONS: Slow (100-1000x slower than symmetric)                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. HYBRID APPROACH (TLS/HTTPS)                                        │
│  ──────────────────────────────                                        │
│                                                                         │
│  1. Use asymmetric to exchange symmetric key                          │
│  2. Use symmetric for bulk data (faster)                              │
│                                                                         │
│  Client ──[RSA]──► Exchange Session Key ──[AES]──► Fast data transfer │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Hashing

```
HASHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Create fixed-size "fingerprint" of data                     │
│  ONE-WAY: Cannot reverse hash to original data                        │
│                                                                         │
│  Input (any size) ──► [Hash Function] ──► Fixed-size hash (digest)   │
│                                                                         │
│  "Hello"      ──► SHA-256 ──► 185f8db32271fe25f561a6fc938b2e...       │
│  "Hello!"     ──► SHA-256 ──► 334d016f755cd6dc58c53a86e183...         │
│  (Completely different output for small change!)                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HASH ALGORITHMS:                                                      │
│                                                                         │
│  ┌──────────────┬──────────────┬────────────────────────────────────┐ │
│  │ Algorithm    │ Output Size  │ Status                             │ │
│  ├──────────────┼──────────────┼────────────────────────────────────┤ │
│  │ MD5          │ 128 bits     │ ❌ BROKEN - Don't use             │ │
│  │ SHA-1        │ 160 bits     │ ❌ BROKEN - Don't use             │ │
│  │ SHA-256      │ 256 bits     │ ✓ Current standard               │ │
│  │ SHA-512      │ 512 bits     │ ✓ High security                  │ │
│  │ SHA-3        │ Variable     │ ✓ Newer, different design        │ │
│  │ bcrypt       │ Variable     │ ✓ For passwords (with salt)      │ │
│  │ Argon2       │ Variable     │ ✓ Modern password hashing        │ │
│  └──────────────┴──────────────┴────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USE CASES:                                                            │
│                                                                         │
│  1. PASSWORD STORAGE                                                   │
│     Store hash, not plaintext                                         │
│     user_password ──► [bcrypt + salt] ──► stored_hash                │
│                                                                         │
│  2. DATA INTEGRITY                                                     │
│     Verify file hasn't changed                                        │
│     Download file + Compare SHA-256 with published hash              │
│                                                                         │
│  3. DIGITAL SIGNATURES                                                 │
│     Hash message, then encrypt hash with private key                  │
│                                                                         │
│  4. HMAC (Hash-based Message Authentication Code)                     │
│     Hash with secret key for integrity + authentication              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Firewall

```
FIREWALL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINITION: Security device that filters network traffic             │
│  Based on predefined rules (Allow/Deny)                               │
│                                                                         │
│                                                                         │
│  INTERNET  ══════► ┌───────────┐ ══════► INTERNAL NETWORK             │
│  (Untrusted)       │ FIREWALL  │         (Trusted)                    │
│                    │           │                                       │
│   Allowed ─────────►│  ✓ Allow │─────────►                            │
│   Blocked ────X─────│  ✗ Deny  │                                      │
│                    └───────────┘                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FIREWALL TYPES:                                                       │
│                                                                         │
│  1. PACKET FILTERING (Stateless)                                       │
│     • Inspects individual packets                                     │
│     • Based on: Source/Dest IP, Port, Protocol                       │
│     • Fast but limited                                                │
│     • No connection state                                             │
│                                                                         │
│  2. STATEFUL INSPECTION                                                │
│     • Tracks connection state                                         │
│     • Understands TCP handshake                                       │
│     • More secure than stateless                                      │
│     • Default for most firewalls                                      │
│                                                                         │
│  3. APPLICATION LAYER (Next-Gen/NGFW)                                  │
│     • Deep packet inspection (DPI)                                    │
│     • Understands application protocols                               │
│     • Can block specific applications                                 │
│     • URL filtering, malware detection                                │
│                                                                         │
│  4. PROXY FIREWALL                                                     │
│     • Acts as intermediary                                            │
│     • Complete break between client and server                       │
│     • Hides internal network                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FIREWALL RULES EXAMPLE (iptables/nftables):                          │
│                                                                         │
│  # Default deny all                                                    │
│  iptables -P INPUT DROP                                                │
│  iptables -P OUTPUT DROP                                               │
│  iptables -P FORWARD DROP                                              │
│                                                                         │
│  # Allow established connections                                       │
│  iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT     │
│                                                                         │
│  # Allow SSH from specific IP                                          │
│  iptables -A INPUT -p tcp -s 192.168.1.0/24 --dport 22 -j ACCEPT     │
│                                                                         │
│  # Allow HTTP/HTTPS outbound                                           │
│  iptables -A OUTPUT -p tcp --dport 80 -j ACCEPT                       │
│  iptables -A OUTPUT -p tcp --dport 443 -j ACCEPT                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DMZ (Demilitarized Zone):                                             │
│                                                                         │
│              ┌───────────────────────────┐                            │
│  INTERNET ──►│ Firewall 1 │──► DMZ ──►│ Firewall 2 │──► Internal     │
│              └─────────────┘     │      └─────────────┘               │
│                                  │                                     │
│                           Web Server                                   │
│                           Mail Server                                  │
│                           (Public facing)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. VPN (Virtual Private Network)

```
VPN - VIRTUAL PRIVATE NETWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Secure, encrypted tunnel over public network                │
│                                                                         │
│         ┌─────────────────────────────────────────────────────┐       │
│         │                    INTERNET                          │       │
│         │                                                      │       │
│  ┌──────┴──────┐   Encrypted Tunnel    ┌──────────────────┐  │       │
│  │  Remote     │═══════════════════════│  VPN Gateway/    │──┴───┐   │
│  │  User       │      (IPSec/SSL)      │  Corporate       │      │   │
│  └─────────────┘                       └──────────────────┘      │   │
│                                                                   │   │
│                                              ┌────────────────────┴─┐ │
│                                              │   Corporate Network  │ │
│                                              │   192.168.0.0/16     │ │
│                                              └──────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VPN TYPES:                                                            │
│                                                                         │
│  1. REMOTE ACCESS VPN                                                  │
│     • User to corporate network                                       │
│     • Client software on user device                                  │
│     • Example: Work from home                                         │
│                                                                         │
│  2. SITE-TO-SITE VPN                                                   │
│     • Connect two networks                                            │
│     • Always-on connection                                            │
│     • Example: Branch office to HQ                                    │
│                                                                         │
│      Site A                                        Site B              │
│   ┌──────────┐                                  ┌──────────┐          │
│   │  Router  │════════════ VPN ═══════════════│  Router  │          │
│   └────┬─────┘                                  └────┬─────┘          │
│        │                                             │                 │
│   ┌────┴────┐                                   ┌────┴────┐           │
│   │ LAN A   │                                   │  LAN B  │           │
│   └─────────┘                                   └─────────┘           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VPN PROTOCOLS:                                                        │
│                                                                         │
│  ┌─────────────────┬────────────────────────────────────────────────┐ │
│  │ Protocol        │ Description                                    │ │
│  ├─────────────────┼────────────────────────────────────────────────┤ │
│  │ IPSec           │ Industry standard, Layer 3                    │ │
│  │                 │ IKE for key exchange, ESP for encryption      │ │
│  ├─────────────────┼────────────────────────────────────────────────┤ │
│  │ SSL/TLS VPN     │ Works over HTTPS (port 443)                   │ │
│  │ (OpenVPN)       │ Easy to pass firewalls                        │ │
│  ├─────────────────┼────────────────────────────────────────────────┤ │
│  │ WireGuard       │ Modern, fast, simple                          │ │
│  │                 │ Uses ChaCha20, very efficient                 │ │
│  ├─────────────────┼────────────────────────────────────────────────┤ │
│  │ L2TP/IPSec      │ Layer 2, often paired with IPSec              │ │
│  ├─────────────────┼────────────────────────────────────────────────┤ │
│  │ PPTP            │ ❌ BROKEN - Do not use                        │ │
│  └─────────────────┴────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IPSEC MODES:                                                          │
│                                                                         │
│  TRANSPORT MODE: Only payload encrypted (host-to-host)               │
│  ┌───────────┬───────────────────────────────┐                        │
│  │ IP Header │ ESP │ Encrypted Payload │ ESP │                        │
│  │(original) │     │                   │Auth │                        │
│  └───────────┴───────────────────────────────┘                        │
│                                                                         │
│  TUNNEL MODE: Entire packet encrypted + new IP header (gateway)      │
│  ┌───────────┬─────────────────────────────────────────┐              │
│  │ New IP    │ ESP │ Original IP │ Payload │ ESP Auth │              │
│  │ Header    │     │ Header      │         │          │              │
│  └───────────┴─────────────────────────────────────────┘              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. IDS/IPS

```
IDS/IPS - INTRUSION DETECTION & PREVENTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IDS (Intrusion Detection System):                                     │
│  • MONITORS and ALERTS                                                │
│  • Passive - doesn't block traffic                                    │
│  • Like a security camera                                             │
│                                                                         │
│  IPS (Intrusion Prevention System):                                    │
│  • MONITORS, ALERTS, and BLOCKS                                       │
│  • Active - inline, can drop packets                                  │
│  • Like a security guard                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEPLOYMENT:                                                           │
│                                                                         │
│  IDS (Passive - Mirrored):                                            │
│                                                                         │
│  Internet ──► Switch ──────────────────────────► Internal              │
│                 │                                                      │
│                 │ (mirror/SPAN port)                                   │
│                 ▼                                                      │
│              ┌─────┐                                                   │
│              │ IDS │──► Alert!                                        │
│              └─────┘                                                   │
│                                                                         │
│  IPS (Active - Inline):                                               │
│                                                                         │
│  Internet ──► ┌─────┐ ──► Internal                                    │
│               │ IPS │                                                  │
│               └─────┘                                                  │
│                  │                                                     │
│                  ├──► Alert!                                          │
│                  └──► Block malicious traffic                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DETECTION METHODS:                                                    │
│                                                                         │
│  1. SIGNATURE-BASED                                                    │
│     • Match known attack patterns                                     │
│     • Fast, low false positives                                       │
│     • ❌ Cannot detect unknown (zero-day)                             │
│                                                                         │
│  2. ANOMALY-BASED                                                      │
│     • Learn "normal" behavior                                         │
│     • Detect deviations                                               │
│     • Can detect zero-day                                             │
│     • ❌ Higher false positives                                       │
│                                                                         │
│  3. BEHAVIOR-BASED                                                     │
│     • Analyze patterns over time                                      │
│     • Machine learning                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POPULAR IDS/IPS:                                                      │
│  • Snort (open source)                                                │
│  • Suricata (open source)                                             │
│  • Cisco Firepower                                                    │
│  • Palo Alto Networks                                                 │
│                                                                         │
│  TYPES:                                                                │
│  • NIDS/NIPS: Network-based (monitor network traffic)                │
│  • HIDS/HIPS: Host-based (monitor single host)                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Common Attacks & Mitigation

```
COMMON NETWORK ATTACKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DoS / DDoS (Denial of Service)                                    │
│  ─────────────────────────────────                                     │
│                                                                         │
│  DoS: Single source attack                                            │
│  DDoS: Distributed - many sources (botnet)                           │
│                                                                         │
│      Botnet                                                            │
│   ┌───┐ ┌───┐ ┌───┐                                                   │
│   │Bot│ │Bot│ │Bot│...                                                │
│   └─┬─┘ └─┬─┘ └─┬─┘                                                   │
│     └─────┴─────┴─────────► ┌────────┐                                │
│          Flood traffic      │ Target │ ──► UNAVAILABLE               │
│                             └────────┘                                │
│                                                                         │
│  TYPES:                                                                │
│  • Volumetric: Flood bandwidth (UDP flood, ICMP flood)               │
│  • Protocol: Exploit protocol (SYN flood, Ping of Death)             │
│  • Application: Target application layer (HTTP flood)                │
│                                                                         │
│  MITIGATION:                                                           │
│  • Rate limiting                                                      │
│  • SYN cookies                                                        │
│  • CDN/DDoS protection (Cloudflare, AWS Shield)                      │
│  • Blackhole routing                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. MAN-IN-THE-MIDDLE (MITM)                                          │
│  ───────────────────────────                                           │
│                                                                         │
│          Attacker                                                      │
│             │                                                          │
│             ▼                                                          │
│  Alice ────►[intercept]────► Bob                                      │
│       ◄────[modify  ]◄────                                            │
│                                                                         │
│  TECHNIQUES:                                                           │
│  • ARP Spoofing                                                       │
│  • DNS Spoofing                                                       │
│  • SSL Stripping                                                      │
│  • Rogue WiFi Access Point                                            │
│                                                                         │
│  MITIGATION:                                                           │
│  • HTTPS everywhere                                                   │
│  • Certificate pinning                                                │
│  • VPN                                                                │
│  • DNSSEC                                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. ARP SPOOFING                                                       │
│  ───────────────                                                       │
│                                                                         │
│  Normal: MAC ←→ IP mapping via ARP                                    │
│  Attack: Send fake ARP replies                                        │
│                                                                         │
│  Attacker: "I am the gateway (192.168.1.1)"                           │
│  Victim trusts ARP reply, sends traffic to attacker                  │
│                                                                         │
│  MITIGATION:                                                           │
│  • Dynamic ARP Inspection (DAI)                                       │
│  • Static ARP entries                                                 │
│  • ARP monitoring tools                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. PHISHING                                                           │
│  ───────────                                                           │
│                                                                         │
│  Social engineering via fake emails/websites                          │
│                                                                         │
│  MITIGATION:                                                           │
│  • User awareness training                                            │
│  • Email filtering (SPF, DKIM, DMARC)                                │
│  • Multi-factor authentication                                        │
│  • URL reputation checking                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Wireless Security

```
WIRELESS SECURITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WIRELESS SECURITY EVOLUTION:                                          │
│                                                                         │
│  ┌─────────┬─────────────────────────────────────────────────────────┐ │
│  │Protocol │ Security                                                │ │
│  ├─────────┼─────────────────────────────────────────────────────────┤ │
│  │ WEP     │ ❌ BROKEN - RC4, easily cracked in minutes             │ │
│  ├─────────┼─────────────────────────────────────────────────────────┤ │
│  │ WPA     │ ⚠️  TKIP, better but superseded                        │ │
│  ├─────────┼─────────────────────────────────────────────────────────┤ │
│  │ WPA2    │ ✓ AES-CCMP, current standard                          │ │
│  │         │ Modes: Personal (PSK), Enterprise (802.1X)             │ │
│  ├─────────┼─────────────────────────────────────────────────────────┤ │
│  │ WPA3    │ ✓✓ Latest, SAE (Dragonfly), forward secrecy            │ │
│  │         │ Resistant to offline dictionary attacks                │ │
│  └─────────┴─────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WPA2 PERSONAL vs ENTERPRISE:                                          │
│                                                                         │
│  PERSONAL (WPA2-PSK):                                                  │
│  • Pre-Shared Key (password)                                          │
│  • Same password for everyone                                         │
│  • Home/small office use                                              │
│                                                                         │
│  ENTERPRISE (WPA2-802.1X):                                             │
│  • RADIUS server authentication                                       │
│  • Individual credentials                                             │
│  • Per-user encryption keys                                           │
│  • Corporate environments                                             │
│                                                                         │
│     Client ──► Access Point ──► RADIUS Server                         │
│              (Authenticator)    (Authentication)                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WIRELESS ATTACKS:                                                     │
│                                                                         │
│  • Evil Twin: Fake AP with same SSID                                 │
│  • Deauthentication: Force clients to disconnect                     │
│  • WPS Attack: Brute force WPS PIN                                   │
│  • Handshake Capture: Capture and crack WPA2 password offline       │
│                                                                         │
│  BEST PRACTICES:                                                       │
│  • Use WPA3 or WPA2 (never WEP/WPA)                                  │
│  • Strong, unique passwords (12+ characters)                         │
│  • Disable WPS                                                        │
│  • Hide SSID (minor security)                                        │
│  • MAC filtering (minor security)                                    │
│  • Use 802.1X for enterprise                                         │
│  • Segment guest WiFi                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Security Best Practices

```
NETWORK SECURITY BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFENSE IN DEPTH:                                                     │
│                                                                         │
│       Layer 1: Physical Security                                       │
│       ┌─────────────────────────────────────────────────────┐         │
│       │   Layer 2: Network Security (Firewall, IDS/IPS)    │         │
│       │ ┌─────────────────────────────────────────────────┐ │         │
│       │ │   Layer 3: Host Security (Antivirus, Patches)  │ │         │
│       │ │ ┌─────────────────────────────────────────────┐ │ │         │
│       │ │ │   Layer 4: Application Security            │ │ │         │
│       │ │ │ ┌─────────────────────────────────────────┐ │ │ │         │
│       │ │ │ │   Layer 5: Data Security (Encryption)  │ │ │ │         │
│       │ │ │ └─────────────────────────────────────────┘ │ │ │         │
│       │ │ └─────────────────────────────────────────────┘ │ │         │
│       │ └─────────────────────────────────────────────────┘ │         │
│       └─────────────────────────────────────────────────────┘         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CHECKLIST:                                                            │
│                                                                         │
│  □ Firewall configured (default deny)                                 │
│  □ Regular software updates/patches                                   │
│  □ Strong password policy                                             │
│  □ Multi-factor authentication (MFA)                                  │
│  □ Encryption in transit (TLS) and at rest                           │
│  □ Regular security audits                                            │
│  □ Employee security training                                         │
│  □ Backup and disaster recovery plan                                  │
│  □ Network segmentation                                               │
│  □ Least privilege principle                                          │
│  □ Monitoring and logging                                             │
│  □ Incident response plan                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ZERO TRUST ARCHITECTURE:                                              │
│                                                                         │
│  "Never trust, always verify"                                         │
│                                                                         │
│  Principles:                                                           │
│  • Verify explicitly (always authenticate)                            │
│  • Least privilege access                                             │
│  • Assume breach (limit blast radius)                                │
│  • Micro-segmentation                                                 │
│  • Continuous validation                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Firewall Rules
Buat firewall rules untuk:
- Allow SSH hanya dari IP 10.0.0.0/8
- Allow HTTP/HTTPS ke semua
- Block semua lainnya

### Latihan 2: Attack Analysis
Identifikasi jenis attack dan mitigation untuk:
a) Network menjadi lambat, banyak SYN packets
b) User diarahkan ke website palsu
c) Data sensitif bocor dari email

### Latihan 3: Security Audit
Lakukan audit keamanan pada jaringan rumah/lab. Identifikasi vulnerabilities dan rekomendasi perbaikan.

---

## 10. Ringkasan

```
RINGKASAN KEAMANAN JARINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNDAMENTALS                                                          │
│  • CIA Triad: Confidentiality, Integrity, Availability               │
│  • AAA: Authentication, Authorization, Accounting                     │
│                                                                         │
│  CRYPTOGRAPHY                                                          │
│  • Symmetric: Same key (AES)                                         │
│  • Asymmetric: Key pair (RSA, ECC)                                   │
│  • Hashing: One-way fingerprint (SHA-256)                            │
│                                                                         │
│  FIREWALL                                                              │
│  • Packet filtering, Stateful, Application layer                     │
│  • Default deny, explicit allow                                      │
│  • DMZ for public-facing servers                                     │
│                                                                         │
│  VPN                                                                   │
│  • Remote access and site-to-site                                    │
│  • Protocols: IPSec, OpenVPN, WireGuard                             │
│                                                                         │
│  IDS/IPS                                                               │
│  • IDS: Detect and alert                                             │
│  • IPS: Detect, alert, and block                                     │
│                                                                         │
│  ATTACKS & MITIGATION                                                  │
│  • DoS/DDoS: Rate limiting, CDN                                      │
│  • MITM: HTTPS, VPN                                                  │
│  • Phishing: Training, MFA                                           │
│                                                                         │
│  WIRELESS                                                              │
│  • Use WPA3/WPA2, disable WPS                                        │
│  • Enterprise: 802.1X/RADIUS                                         │
│                                                                         │
│  BEST PRACTICES                                                        │
│  • Defense in depth                                                   │
│  • Zero trust architecture                                           │
│  • Regular updates and audits                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. NIST Cybersecurity Framework
2. OWASP Top 10
3. CIS Critical Security Controls
4. Stallings "Cryptography and Network Security"
5. Cisco Security Certifications (CCNA Security)
