# Pengantar Jaringan Komputer
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Fundamental
**Keywords:** computer network, network topology, OSI model, TCP/IP, LAN, WAN, protocol, internet

---

## 1. Definisi dan Konsep Dasar

### 1.1 Apa itu Jaringan Komputer?

```
DEFINISI JARINGAN KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Jaringan komputer adalah sekumpulan komputer dan perangkat lainnya   │
│  yang terhubung satu sama lain untuk berbagi resources dan bertukar   │
│  informasi melalui media transmisi                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN DASAR:                                                       │
│                                                                         │
│       ┌─────────┐              ┌─────────┐                             │
│       │ Komputer│◄────────────►│ Komputer│                             │
│       │    A    │    Media     │    B    │                             │
│       └─────────┘  Transmisi   └─────────┘                             │
│           │                         │                                   │
│           └────────────┬────────────┘                                   │
│                        │                                                │
│                   ┌────▼────┐                                          │
│                   │ Network │                                          │
│                   │ Device  │                                          │
│                   └─────────┘                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN UTAMA:                                                       │
│                                                                         │
│  1. END DEVICES (HOST)                                                 │
│     • Komputer, laptop, smartphone                                    │
│     • Server, printer                                                 │
│     • IoT devices                                                     │
│                                                                         │
│  2. INTERMEDIARY DEVICES                                               │
│     • Router                                                          │
│     • Switch                                                          │
│     • Hub                                                             │
│     • Access Point                                                    │
│     • Firewall                                                        │
│                                                                         │
│  3. NETWORK MEDIA                                                      │
│     • Kabel (copper, fiber optic)                                    │
│     • Wireless (radio waves)                                         │
│                                                                         │
│  4. PROTOCOLS                                                          │
│     • Aturan komunikasi                                               │
│     • TCP/IP, HTTP, FTP, etc.                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Tujuan dan Manfaat Jaringan

```
TUJUAN DAN MANFAAT JARINGAN KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. RESOURCE SHARING                                                   │
│  ───────────────────                                                   │
│                                                                         │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                            │
│  │ User A  │───►│         │◄───│ User B  │                            │
│  └─────────┘    │ Printer │    └─────────┘                            │
│                 │(Shared) │                                            │
│  ┌─────────┐───►│         │◄───┌─────────┐                            │
│  │ User C  │    └─────────┘    │ User D  │                            │
│  └─────────┘                   └─────────┘                            │
│                                                                         │
│  Berbagi: Printer, Scanner, Storage, Software licenses                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. DATA COMMUNICATION                                                 │
│  ──────────────────────                                                │
│  • Email                                                              │
│  • Instant messaging                                                  │
│  • Video conference                                                   │
│  • File transfer                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CENTRALIZED MANAGEMENT                                             │
│  ──────────────────────────                                            │
│                                                                         │
│       ┌─────────────────────────────────────────┐                      │
│       │           CENTRAL SERVER                │                      │
│       │  • User management                      │                      │
│       │  • Security policies                    │                      │
│       │  • Software updates                     │                      │
│       │  • Backup                               │                      │
│       └────────────────┬────────────────────────┘                      │
│                        │                                               │
│       ┌────────────────┼────────────────┐                              │
│       ▼                ▼                ▼                              │
│   ┌───────┐       ┌───────┐       ┌───────┐                           │
│   │Client │       │Client │       │Client │                           │
│   └───────┘       └───────┘       └───────┘                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. RELIABILITY (Keandalan)                                            │
│  ──────────────────────────                                            │
│  • Alternative data paths                                             │
│  • Backup systems                                                     │
│  • Load balancing                                                     │
│                                                                         │
│  5. COST EFFICIENCY                                                    │
│  ──────────────────                                                    │
│  • Shared resources = less hardware                                   │
│  • Centralized software licenses                                      │
│  • Reduced maintenance                                                │
│                                                                         │
│  6. SCALABILITY                                                        │
│  ─────────────                                                         │
│  • Easy to add new devices                                            │
│  • Expand capacity as needed                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Klasifikasi Jaringan

### 2.1 Berdasarkan Jangkauan Geografis

```
KLASIFIKASI BERDASARKAN JANGKAUAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PAN (Personal Area Network)                                        │
│  ──────────────────────────────                                        │
│  Jangkauan: ~10 meter (personal)                                       │
│                                                                         │
│     📱────Bluetooth────💻────USB────🖨️                               │
│                                                                         │
│  Contoh: Bluetooth, USB connections                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. LAN (Local Area Network)                                           │
│  ───────────────────────────                                           │
│  Jangkauan: ~100m - 1km (gedung/kampus)                               │
│                                                                         │
│     ┌─────────────────────────────────────────┐                        │
│     │              OFFICE BUILDING            │                        │
│     │                                         │                        │
│     │   💻───┐                   ┌───💻     │                        │
│     │        │                   │           │                        │
│     │        ▼                   ▼           │                        │
│     │   ┌─────────────────────────────┐     │                        │
│     │   │         SWITCH              │     │                        │
│     │   └─────────────────────────────┘     │                        │
│     │        ▲                   ▲           │                        │
│     │        │                   │           │                        │
│     │   💻───┘                   └───🖨️    │                        │
│     │                                         │                        │
│     └─────────────────────────────────────────┘                        │
│                                                                         │
│  Karakteristik:                                                        │
│  • High speed (100 Mbps - 10 Gbps)                                    │
│  • Low latency                                                        │
│  • Private ownership                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. MAN (Metropolitan Area Network)                                    │
│  ───────────────────────────────────                                   │
│  Jangkauan: ~10-100 km (kota)                                         │
│                                                                         │
│  ┌──────────┐          ┌──────────┐          ┌──────────┐             │
│  │ Campus A │◄────────►│ISP/Metro │◄────────►│ Campus B │             │
│  └──────────┘  Fiber   │ Network  │  Fiber   └──────────┘             │
│                        └──────────┘                                    │
│                                                                         │
│  Contoh: Jaringan antar kampus, cable TV network                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. WAN (Wide Area Network)                                            │
│  ──────────────────────────                                            │
│  Jangkauan: Negara/benua/dunia                                        │
│                                                                         │
│  ┌────────┐                                   ┌────────┐              │
│  │ LAN A  │                                   │ LAN B  │              │
│  │Jakarta │───────►┌─────────────┐◄──────────│New York│              │
│  └────────┘        │             │           └────────┘              │
│                    │   INTERNET  │                                    │
│  ┌────────┐───────►│     /       │◄──────────┌────────┐              │
│  │ LAN C  │        │    WAN      │           │ LAN D  │              │
│  │Tokyo   │        │             │           │London  │              │
│  └────────┘        └─────────────┘           └────────┘              │
│                                                                         │
│  Karakteristik:                                                        │
│  • Lower speed than LAN                                               │
│  • Higher latency                                                     │
│  • Uses leased lines, satellites, etc.                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Berdasarkan Topologi

```
TOPOLOGI JARINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TOPOLOGI BUS                                                       │
│  ────────────────                                                      │
│                                                                         │
│     💻       💻       💻       💻       💻                            │
│      │        │        │        │        │                             │
│  ════╪════════╪════════╪════════╪════════╪═══                          │
│            BACKBONE CABLE                                              │
│                                                                         │
│  ✓ Simple, low cost                                                   │
│  ✗ Single point of failure                                            │
│  ✗ Performance degrades with more devices                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. TOPOLOGI STAR                                                      │
│  ─────────────────                                                     │
│                                                                         │
│          💻                                                            │
│           \                                                            │
│      💻────╲╱────💻                                                   │
│            ││                                                          │
│     ┌──────┴┴──────┐                                                  │
│     │    HUB/      │                                                  │
│     │   SWITCH     │                                                  │
│     └──────┬┬──────┘                                                  │
│            ││                                                          │
│      💻────╱╲────💻                                                   │
│           /                                                            │
│          💻                                                            │
│                                                                         │
│  ✓ Easy to add/remove devices                                         │
│  ✓ Failure isolated                                                   │
│  ✗ Central device = single point of failure                          │
│  ✗ More cable needed                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. TOPOLOGI RING                                                      │
│  ─────────────────                                                     │
│                                                                         │
│              💻                                                        │
│            ╱    ╲                                                      │
│          💻      💻                                                   │
│          │        │                                                    │
│          💻      💻                                                   │
│            ╲    ╱                                                      │
│              💻                                                        │
│                                                                         │
│  Data mengalir satu arah (atau dual ring)                             │
│  ✓ Equal access                                                       │
│  ✗ One failure breaks ring                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. TOPOLOGI MESH                                                      │
│  ──────────────────                                                    │
│                                                                         │
│  FULL MESH:                    PARTIAL MESH:                          │
│                                                                         │
│       💻═══════💻                   💻───────💻                       │
│       ║╲     ╱║                     │╲     ╱                          │
│       ║ ╲   ╱ ║                     │ ╲   ╱                           │
│       ║  ╲ ╱  ║                     │  ╲ ╱                            │
│       ║   ╳   ║                     💻──╳──💻                         │
│       ║  ╱ ╲  ║                        ╱ ╲                            │
│       ║ ╱   ╲ ║                       ╱   ╲                           │
│       ║╱     ╲║                      ╱     ╲                          │
│       💻═══════💻                   💻       💻                       │
│                                                                         │
│  ✓ High redundancy                                                    │
│  ✓ No single point of failure                                        │
│  ✗ Expensive (many connections)                                       │
│  ✗ Complex to manage                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. TOPOLOGI TREE (HIERARCHICAL)                                       │
│  ────────────────────────────────                                      │
│                                                                         │
│                    ┌─────┐                                             │
│                    │ROOT │                                             │
│                    │SWITCH│                                            │
│                    └──┬──┘                                             │
│           ┌───────────┼───────────┐                                    │
│           ▼           ▼           ▼                                    │
│       ┌──────┐    ┌──────┐    ┌──────┐                                │
│       │SWITCH│    │SWITCH│    │SWITCH│                                │
│       └──┬───┘    └──┬───┘    └──┬───┘                                │
│        ┌─┴─┐       ┌─┴─┐       ┌─┴─┐                                  │
│        💻  💻      💻  💻      💻  💻                                 │
│                                                                         │
│  ✓ Scalable                                                           │
│  ✓ Hierarchy helps management                                         │
│  ✗ Root failure = major problem                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Model Referensi OSI

### 3.1 OSI 7 Layer

```
OSI (Open Systems Interconnection) MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dikembangkan oleh ISO (International Organization for Standardization)│
│  Model referensi untuk memahami komunikasi jaringan                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Layer    Name           Function                    Data Unit         │
│  ─────    ────           ────────                    ─────────         │
│                                                                         │
│    7    APPLICATION     User interface,              Data              │
│                         network services                               │
│                         HTTP, FTP, SMTP, DNS                          │
│                                                                         │
│    6    PRESENTATION    Data format,                 Data              │
│                         encryption,                                    │
│                         compression                                    │
│                         SSL/TLS, JPEG, MPEG                           │
│                                                                         │
│    5    SESSION         Session management,          Data              │
│                         dialog control                                 │
│                         NetBIOS, RPC                                  │
│                                                                         │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│          Upper Layers (Host Layers)                                    │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│                                                                         │
│    4    TRANSPORT       End-to-end delivery,         Segment           │
│                         error recovery,                                │
│                         flow control                                   │
│                         TCP, UDP                                       │
│                                                                         │
│    3    NETWORK         Logical addressing,          Packet            │
│                         routing, path                                  │
│                         determination                                  │
│                         IP, ICMP, ARP                                 │
│                                                                         │
│    2    DATA LINK       Physical addressing,         Frame             │
│                         error detection,                               │
│                         frame sync                                     │
│                         Ethernet, Wi-Fi, PPP                          │
│                                                                         │
│    1    PHYSICAL        Binary transmission,         Bits              │
│                         electrical/optical                             │
│                         signals                                        │
│                         Cables, Hubs, NICs                            │
│                                                                         │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│          Lower Layers (Media Layers)                                   │
│  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
│                                                                         │
│  MNEMONIC:                                                             │
│  "All People Seem To Need Data Processing"                            │
│  (Application, Presentation, Session, Transport, Network,             │
│   Data Link, Physical)                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Data Encapsulation

```
DATA ENCAPSULATION PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SENDING HOST:                                                         │
│                                                                         │
│  Layer 7-5: ┌─────────────────────────────┐                           │
│  (App)      │          DATA               │                           │
│             └─────────────────────────────┘                           │
│                          │                                             │
│                          ▼                                             │
│  Layer 4:   ┌─────┬─────────────────────────────┐                     │
│  (Transport)│ TCP │          DATA               │ = SEGMENT           │
│             │ HDR │                             │                     │
│             └─────┴─────────────────────────────┘                     │
│                          │                                             │
│                          ▼                                             │
│  Layer 3:   ┌────┬─────┬─────────────────────────────┐                │
│  (Network)  │ IP │ TCP │          DATA               │ = PACKET       │
│             │HDR │ HDR │                             │                │
│             └────┴─────┴─────────────────────────────┘                │
│                          │                                             │
│                          ▼                                             │
│  Layer 2:   ┌─────┬────┬─────┬──────────────────┬─────┐               │
│  (Data Link)│FRAME│ IP │ TCP │      DATA        │ FCS │ = FRAME       │
│             │ HDR │HDR │ HDR │                  │     │               │
│             └─────┴────┴─────┴──────────────────┴─────┘               │
│                          │                                             │
│                          ▼                                             │
│  Layer 1:   ┌─────────────────────────────────────────────────┐       │
│  (Physical) │ 10110100 11001011 01010101 11110000 ...        │ = BITS │
│             └─────────────────────────────────────────────────┘       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RECEIVING HOST: (Reverse process - Decapsulation)                     │
│                                                                         │
│  Layer 1 → Layer 2 → Layer 3 → Layer 4 → Layer 5-7                   │
│  Bits → Frame → Packet → Segment → Data                               │
│                                                                         │
│  Each layer strips its header to pass data up                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Model TCP/IP

### 4.1 TCP/IP vs OSI

```
TCP/IP MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TCP/IP adalah model praktis yang digunakan di Internet                │
│  Lebih sederhana dari OSI (4 layer vs 7 layer)                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PERBANDINGAN OSI vs TCP/IP:                                           │
│                                                                         │
│       OSI MODEL              TCP/IP MODEL                              │
│  ┌──────────────────┐    ┌──────────────────┐                         │
│  │   APPLICATION    │    │                  │                         │
│  ├──────────────────┤    │                  │                         │
│  │   PRESENTATION   │────│   APPLICATION    │ HTTP, FTP, SMTP,       │
│  ├──────────────────┤    │                  │ DNS, SSH, Telnet       │
│  │     SESSION      │    │                  │                         │
│  ├══════════════════┤    ├══════════════════┤                         │
│  │    TRANSPORT     │────│    TRANSPORT     │ TCP, UDP               │
│  ├══════════════════┤    ├══════════════════┤                         │
│  │     NETWORK      │────│    INTERNET      │ IP, ICMP, ARP          │
│  ├══════════════════┤    ├══════════════════┤                         │
│  │    DATA LINK     │    │                  │                         │
│  ├──────────────────┤────│  NETWORK ACCESS  │ Ethernet, Wi-Fi        │
│  │    PHYSICAL      │    │  (Link Layer)    │ PPP, DSL               │
│  └──────────────────┘    └──────────────────┘                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TCP/IP LAYERS DETAIL:                                                 │
│                                                                         │
│  4. APPLICATION LAYER                                                  │
│     • Combines OSI layers 5-7                                         │
│     • User-facing services                                            │
│     • Protocols: HTTP, HTTPS, FTP, SMTP, DNS, SSH                    │
│                                                                         │
│  3. TRANSPORT LAYER                                                    │
│     • End-to-end communication                                        │
│     • TCP: Reliable, connection-oriented                              │
│     • UDP: Unreliable, connectionless                                 │
│                                                                         │
│  2. INTERNET LAYER                                                     │
│     • Logical addressing (IP addresses)                               │
│     • Routing                                                         │
│     • Protocols: IP, ICMP, ARP, RARP                                 │
│                                                                         │
│  1. NETWORK ACCESS LAYER                                               │
│     • Physical transmission                                           │
│     • Combines OSI layers 1-2                                         │
│     • Technologies: Ethernet, Wi-Fi, DSL                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 TCP vs UDP

```
TCP vs UDP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    TCP                          UDP                     │
│                    ───                          ───                     │
│  Full Name     Transmission Control       User Datagram                │
│                Protocol                   Protocol                      │
│                                                                         │
│  Connection    Connection-oriented        Connectionless               │
│                (handshake required)       (no handshake)               │
│                                                                         │
│  Reliability   Reliable                   Unreliable                   │
│                (guaranteed delivery)      (best effort)                │
│                                                                         │
│  Ordering      Ordered                    No ordering                  │
│                (sequence numbers)                                      │
│                                                                         │
│  Speed         Slower                     Faster                       │
│                (overhead for reliability)                              │
│                                                                         │
│  Header Size   20 bytes (minimum)         8 bytes                      │
│                                                                         │
│  Flow Control  Yes                        No                           │
│                                                                         │
│  Use Cases     Web browsing (HTTP)        Streaming video              │
│                Email (SMTP)               VoIP                         │
│                File transfer (FTP)        Online gaming                │
│                                           DNS queries                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TCP 3-WAY HANDSHAKE:                                                  │
│                                                                         │
│     CLIENT                           SERVER                            │
│        │                                │                              │
│        │───────── SYN ─────────────────►│  Step 1: Client initiates  │
│        │                                │                              │
│        │◄──────── SYN-ACK ─────────────│  Step 2: Server responds   │
│        │                                │                              │
│        │───────── ACK ─────────────────►│  Step 3: Connection        │
│        │                                │          established        │
│        │◄═══════ DATA ═════════════════►│                              │
│        │                                │                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UDP (SIMPLE):                                                         │
│                                                                         │
│     CLIENT                           SERVER                            │
│        │                                │                              │
│        │───────── DATA ────────────────►│  Just send!                │
│        │───────── DATA ────────────────►│  No confirmation           │
│        │                                │                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. IP Addressing Dasar

### 5.1 IPv4 Address

```
IPv4 ADDRESSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT:                                                                │
│  32-bit address, ditulis dalam dotted decimal notation                 │
│                                                                         │
│  Binary:     11000000.10101000.00000001.00001010                      │
│  Decimal:    192     .168     .1       .10                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADDRESS CLASSES (Classful):                                           │
│                                                                         │
│  Class   First Octet    Network/Host         Default Mask             │
│  ─────   ───────────    ────────────         ────────────             │
│                                                                         │
│  A       1-126          N.H.H.H              255.0.0.0                 │
│          (0xxxxxxx)     Large networks       /8                        │
│                                                                         │
│  B       128-191        N.N.H.H              255.255.0.0               │
│          (10xxxxxx)     Medium networks      /16                       │
│                                                                         │
│  C       192-223        N.N.N.H              255.255.255.0             │
│          (110xxxxx)     Small networks       /24                       │
│                                                                         │
│  D       224-239        Multicast (not for regular use)               │
│  E       240-255        Reserved/experimental                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SPECIAL ADDRESSES:                                                    │
│                                                                         │
│  127.0.0.1          Loopback (localhost)                              │
│  0.0.0.0            Default route / "this network"                    │
│  255.255.255.255    Broadcast                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRIVATE IP RANGES (RFC 1918):                                         │
│  Tidak di-route di Internet (for internal use)                        │
│                                                                         │
│  Class A:  10.0.0.0     - 10.255.255.255     (10.0.0.0/8)             │
│  Class B:  172.16.0.0   - 172.31.255.255     (172.16.0.0/12)          │
│  Class C:  192.168.0.0  - 192.168.255.255    (192.168.0.0/16)         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NETWORK vs HOST:                                                      │
│                                                                         │
│  IP Address:    192.168.1.10                                          │
│  Subnet Mask:   255.255.255.0                                          │
│                 ───────────── ───                                      │
│                 NETWORK PART  HOST PART                                │
│                                                                         │
│  Network Address: 192.168.1.0   (host bits = 0)                       │
│  Broadcast:       192.168.1.255 (host bits = 1)                       │
│  Usable Hosts:    192.168.1.1 - 192.168.1.254                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Perangkat Jaringan

```
NETWORK DEVICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LAYER 1: PHYSICAL                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  HUB                                                                   │
│  • Repeater multi-port                                                │
│  • Broadcasts to all ports                                            │
│  • No intelligence                                                    │
│  • Half-duplex                                                        │
│                                                                         │
│     💻 ──┐                                                            │
│     💻 ──┼── HUB ──┬── 💻                                             │
│     💻 ──┘         └── 💻                                             │
│     (All receive all traffic)                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 2: DATA LINK                                                    │
│  ───────────────────                                                   │
│                                                                         │
│  SWITCH                                                                │
│  • Learns MAC addresses                                               │
│  • Forwards based on MAC                                              │
│  • Full-duplex                                                        │
│  • Creates separate collision domains                                 │
│                                                                         │
│     MAC Table:                                                         │
│     ┌────────────────────┬──────┐                                     │
│     │ MAC Address        │ Port │                                     │
│     ├────────────────────┼──────┤                                     │
│     │ AA:BB:CC:DD:EE:01  │  1   │                                     │
│     │ AA:BB:CC:DD:EE:02  │  2   │                                     │
│     │ AA:BB:CC:DD:EE:03  │  3   │                                     │
│     └────────────────────┴──────┘                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 3: NETWORK                                                      │
│  ────────────────                                                      │
│                                                                         │
│  ROUTER                                                                │
│  • Connects different networks                                        │
│  • Routes based on IP address                                         │
│  • Maintains routing table                                            │
│  • Creates separate broadcast domains                                 │
│                                                                         │
│     Network 1              Network 2                                   │
│     192.168.1.0           192.168.2.0                                 │
│     ┌───┐                 ┌───┐                                       │
│     │💻 │                 │💻 │                                       │
│     └─┬─┘                 └─┬─┘                                       │
│       │      ┌──────┐       │                                         │
│       └──────┤ROUTER├───────┘                                         │
│              └──────┘                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 7: APPLICATION                                                  │
│  ─────────────────────                                                 │
│                                                                         │
│  FIREWALL                                                              │
│  • Filters traffic                                                    │
│  • Security rules                                                     │
│  • Can be hardware or software                                        │
│                                                                         │
│  ACCESS POINT (AP)                                                     │
│  • Wireless connectivity                                              │
│  • Bridges wired and wireless                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: Identifikasi Komponen
Gambar diagram jaringan sederhana untuk sebuah kantor kecil (10 komputer, 1 printer, 1 server). Tentukan topologi dan perangkat yang dibutuhkan.

### Latihan 2: OSI Layer Mapping
Identifikasi layer OSI untuk aktivitas berikut: browsing website, ping, email, streaming video.

### Latihan 3: IP Address
Tentukan network address, broadcast address, dan range host untuk: 172.16.50.100/24

---

## 8. Ringkasan

```
RINGKASAN PENGANTAR JARINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI                                                              │
│  • Jaringan = kumpulan perangkat terhubung untuk berbagi resources    │
│  • Komponen: End devices, intermediary devices, media, protocols      │
│                                                                         │
│  KLASIFIKASI                                                           │
│  • By scope: PAN, LAN, MAN, WAN                                       │
│  • By topology: Bus, Star, Ring, Mesh, Tree                          │
│                                                                         │
│  OSI MODEL (7 Layers)                                                  │
│  • Application, Presentation, Session                                 │
│  • Transport, Network, Data Link, Physical                            │
│  • Encapsulation: Data → Segment → Packet → Frame → Bits             │
│                                                                         │
│  TCP/IP MODEL (4 Layers)                                               │
│  • Application, Transport, Internet, Network Access                   │
│  • TCP: Reliable, connection-oriented                                 │
│  • UDP: Fast, connectionless                                          │
│                                                                         │
│  IPv4 ADDRESSING                                                       │
│  • 32-bit, dotted decimal (192.168.1.1)                              │
│  • Classes: A (large), B (medium), C (small)                         │
│  • Private ranges: 10.x.x.x, 172.16-31.x.x, 192.168.x.x              │
│                                                                         │
│  DEVICES                                                               │
│  • Hub (L1): Broadcasts all                                           │
│  • Switch (L2): Forwards by MAC                                       │
│  • Router (L3): Routes by IP                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Tanenbaum, A. "Computer Networks" (5th Edition)
2. Kurose, J. & Ross, K. "Computer Networking: A Top-Down Approach"
3. Cisco Networking Academy (CCNA curriculum)
4. RFC 791 (Internet Protocol)
5. RFC 793 (Transmission Control Protocol)
