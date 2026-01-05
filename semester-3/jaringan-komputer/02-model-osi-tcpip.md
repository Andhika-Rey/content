# Model OSI dan TCP/IP
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** OSI model, TCP/IP model, protocol stack, encapsulation, PDU, layer functions, network protocols

---

## 1. Model OSI (Open Systems Interconnection)

### 1.1 Sejarah dan Tujuan

```
SEJARAH MODEL OSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEJARAH:                                                               │
│  • 1977: ISO mulai mengembangkan standar                              │
│  • 1984: OSI Reference Model dipublikasikan                           │
│  • Tujuan: Standarisasi komunikasi antar sistem berbeda               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA PERLU MODEL BERLAPIS?                                         │
│                                                                         │
│  1. MODULARITAS                                                        │
│     Setiap layer punya fungsi spesifik                                │
│     Perubahan di satu layer tidak mempengaruhi layer lain             │
│                                                                         │
│  2. INTEROPERABILITY                                                   │
│     Vendor berbeda dapat bekerja sama                                 │
│     Standar terbuka untuk semua                                       │
│                                                                         │
│  3. EASE OF DESIGN                                                     │
│     Memecah kompleksitas menjadi bagian kecil                         │
│     Lebih mudah dikembangkan dan debug                                │
│                                                                         │
│  4. STANDARDIZATION                                                    │
│     Interface antar layer didefinisikan jelas                         │
│     Protokol dapat diganti tanpa mengubah layer lain                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRINSIP LAYER:                                                        │
│                                                                         │
│  • Setiap layer menyediakan services ke layer di atasnya              │
│  • Setiap layer menggunakan services dari layer di bawahnya           │
│  • Layer berkomunikasi melalui interface                              │
│  • Peer layers berkomunikasi via protocols                            │
│                                                                         │
│      HOST A                              HOST B                        │
│  ┌─────────────┐                    ┌─────────────┐                   │
│  │  Layer N    │◄═══ Protocol ═══►│  Layer N    │                   │
│  ├─────────────┤                    ├─────────────┤                   │
│  │  Layer N-1  │◄═══ Protocol ═══►│  Layer N-1  │                   │
│  └─────────────┘                    └─────────────┘                   │
│        ▲                                  ▲                            │
│        │ Interface                        │ Interface                  │
│        ▼                                  ▼                            │
│  ┌─────────────┐                    ┌─────────────┐                   │
│  │  Layer N-2  │◄═══ Protocol ═══►│  Layer N-2  │                   │
│  └─────────────┘                    └─────────────┘                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Layer 1: Physical Layer

```
LAYER 1: PHYSICAL LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│  Transmisi bit mentah melalui media fisik                              │
│  Konversi data digital ke sinyal (electrical/optical/radio)           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TANGGUNG JAWAB:                                                       │
│                                                                         │
│  1. BIT SYNCHRONIZATION                                                │
│     Sinkronisasi pengirim dan penerima                                │
│     Clock synchronization                                              │
│                                                                         │
│  2. DATA RATE                                                          │
│     Kecepatan transmisi (bits per second)                             │
│     Bandwidth                                                          │
│                                                                         │
│  3. PHYSICAL TOPOLOGY                                                  │
│     Bus, Star, Ring, Mesh                                             │
│                                                                         │
│  4. TRANSMISSION MODE                                                  │
│     • Simplex: Satu arah (TV broadcast)                               │
│     • Half-duplex: Bergantian (Walkie-talkie)                        │
│     • Full-duplex: Dua arah bersamaan (Telepon)                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MEDIA TRANSMISI:                                                      │
│                                                                         │
│  WIRED:                                                                │
│  ┌───────────────────────────────────────────────────────────────┐    │
│  │ TYPE              │ SPEED        │ DISTANCE  │ USE CASE       │    │
│  ├───────────────────┼──────────────┼───────────┼────────────────┤    │
│  │ Coaxial           │ 10-100 Mbps  │ 500m      │ Cable TV       │    │
│  │ UTP (Cat 5e)      │ 1 Gbps       │ 100m      │ LAN            │    │
│  │ UTP (Cat 6)       │ 10 Gbps      │ 55m       │ Data center    │    │
│  │ Fiber (MMF)       │ 10 Gbps      │ 550m      │ Building       │    │
│  │ Fiber (SMF)       │ 100+ Gbps    │ 80km+     │ WAN            │    │
│  └───────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  WIRELESS:                                                             │
│  • Radio waves (Wi-Fi, Bluetooth)                                     │
│  • Microwave                                                          │
│  • Infrared                                                           │
│  • Satellite                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEVICES: Hub, Repeater, Cables, Connectors                           │
│  PROTOCOLS: Ethernet physical specs, RS-232                           │
│  PDU: Bits                                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Layer 2: Data Link Layer

```
LAYER 2: DATA LINK LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│  Node-to-node delivery, error detection, media access control         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SUB-LAYERS:                                                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  LLC (Logical Link Control)                                    │   │
│  │  • Error control                                               │   │
│  │  • Flow control                                                │   │
│  │  • Interface ke Network Layer                                  │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  MAC (Media Access Control)                                    │   │
│  │  • Addressing (MAC address)                                    │   │
│  │  • Media access control (CSMA/CD, CSMA/CA)                    │   │
│  │  • Frame delimiting                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MAC ADDRESS:                                                          │
│  48-bit address, burned into NIC                                       │
│                                                                         │
│  Format: AA:BB:CC:DD:EE:FF (hexadecimal)                              │
│          └──────┘ └──────┘                                             │
│           OUI     Device ID                                            │
│       (Vendor)   (Unique)                                              │
│                                                                         │
│  Special addresses:                                                    │
│  FF:FF:FF:FF:FF:FF = Broadcast                                        │
│  01:xx:xx:xx:xx:xx = Multicast                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ETHERNET FRAME:                                                       │
│                                                                         │
│  ┌────────┬────────┬────────┬──────┬──────────────────┬─────┐         │
│  │Preamble│  Dest  │ Source │ Type │      DATA        │ FCS │         │
│  │  8B    │  MAC   │  MAC   │ 2B   │   46-1500B       │ 4B  │         │
│  │        │  6B    │  6B    │      │                  │     │         │
│  └────────┴────────┴────────┴──────┴──────────────────┴─────┘         │
│                                                                         │
│  Preamble: Synchronization                                             │
│  Type: Upper layer protocol (0x0800 = IPv4, 0x0806 = ARP)             │
│  FCS: Frame Check Sequence (CRC for error detection)                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CSMA/CD (Carrier Sense Multiple Access / Collision Detection):       │
│                                                                         │
│  1. Listen before transmit (Carrier Sense)                            │
│  2. If busy, wait                                                     │
│  3. If idle, transmit                                                 │
│  4. If collision detected, stop and send jam signal                   │
│  5. Wait random time (backoff), retry                                 │
│                                                                         │
│  Used in: Wired Ethernet (half-duplex)                                │
│                                                                         │
│  DEVICES: Switch, Bridge                                               │
│  PROTOCOLS: Ethernet, Wi-Fi (802.11), PPP                             │
│  PDU: Frame                                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.4 Layer 3: Network Layer

```
LAYER 3: NETWORK LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│  End-to-end delivery across networks (routing)                        │
│  Logical addressing (IP addresses)                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TANGGUNG JAWAB:                                                       │
│                                                                         │
│  1. LOGICAL ADDRESSING                                                 │
│     IP address (IPv4/IPv6)                                            │
│     Unique across internet                                            │
│                                                                         │
│  2. ROUTING                                                            │
│     Path determination                                                │
│     Route packets across multiple networks                            │
│                                                                         │
│  3. FRAGMENTATION                                                      │
│     Split packets if too large for next hop MTU                       │
│     Reassemble at destination                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IPv4 HEADER (20-60 bytes):                                            │
│                                                                         │
│   0                   1                   2                   3        │
│   0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1     │
│  ┌───────┬───────┬───────────────┬───────────────────────────────┐    │
│  │Version│  IHL  │    ToS        │         Total Length          │    │
│  ├───────┴───────┴───────────────┼─────┬─────────────────────────┤    │
│  │        Identification         │Flags│    Fragment Offset      │    │
│  ├───────────────┬───────────────┼─────┴─────────────────────────┤    │
│  │      TTL      │   Protocol    │       Header Checksum         │    │
│  ├───────────────┴───────────────┴───────────────────────────────┤    │
│  │                    Source IP Address                          │    │
│  ├───────────────────────────────────────────────────────────────┤    │
│  │                  Destination IP Address                       │    │
│  ├───────────────────────────────────────────────────────────────┤    │
│  │                    Options (optional)                         │    │
│  └───────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  KEY FIELDS:                                                           │
│  • Version: 4 (IPv4) or 6 (IPv6)                                      │
│  • TTL: Time To Live (hop count limit)                                │
│  • Protocol: Upper layer (6=TCP, 17=UDP, 1=ICMP)                     │
│  • Source/Destination IP: Logical addresses                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROUTING PROCESS:                                                      │
│                                                                         │
│                        Routing Table                                   │
│                   ┌─────────────────────┐                             │
│                   │Dest     │ Next Hop  │                             │
│                   ├─────────┼───────────┤                             │
│                   │10.0.0.0 │ 10.0.0.1  │                             │
│  ┌───┐           │192.168.0│ 192.168.0.1│          ┌───┐             │
│  │ A │──────────►│0.0.0.0  │ 1.2.3.4   │◄─────────│ B │             │
│  └───┘           └─────────┴───────────┘          └───┘             │
│  10.0.0.5                 ROUTER              192.168.0.10            │
│                                                                         │
│  DEVICES: Router, Layer 3 Switch                                      │
│  PROTOCOLS: IP, ICMP, ARP, OSPF, BGP                                  │
│  PDU: Packet (Datagram)                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.5 Layer 4: Transport Layer

```
LAYER 4: TRANSPORT LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│  End-to-end delivery, process-to-process communication                │
│  Segmentation, flow control, error recovery                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TANGGUNG JAWAB:                                                       │
│                                                                         │
│  1. SEGMENTATION & REASSEMBLY                                          │
│     Break data into segments                                          │
│     Reassemble at destination                                         │
│                                                                         │
│  2. PORT ADDRESSING                                                    │
│     Identify application processes                                    │
│     Source port + Dest port                                           │
│                                                                         │
│  3. CONNECTION CONTROL                                                 │
│     Connection-oriented (TCP)                                         │
│     Connectionless (UDP)                                              │
│                                                                         │
│  4. FLOW CONTROL                                                       │
│     Prevent sender overwhelming receiver                              │
│     Sliding window                                                    │
│                                                                         │
│  5. ERROR CONTROL                                                      │
│     Detection and retransmission                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PORT NUMBERS (16-bit: 0-65535):                                       │
│                                                                         │
│  WELL-KNOWN PORTS (0-1023):                                           │
│  ┌────────┬────────────────────────────────────────────┐              │
│  │ Port   │ Service                                    │              │
│  ├────────┼────────────────────────────────────────────┤              │
│  │ 20,21  │ FTP (data, control)                       │              │
│  │ 22     │ SSH                                        │              │
│  │ 23     │ Telnet                                     │              │
│  │ 25     │ SMTP                                       │              │
│  │ 53     │ DNS                                        │              │
│  │ 80     │ HTTP                                       │              │
│  │ 443    │ HTTPS                                      │              │
│  │ 110    │ POP3                                       │              │
│  │ 143    │ IMAP                                       │              │
│  └────────┴────────────────────────────────────────────┘              │
│                                                                         │
│  REGISTERED PORTS:    1024-49151                                       │
│  DYNAMIC/PRIVATE:     49152-65535                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TCP HEADER (20-60 bytes):                                             │
│                                                                         │
│  ┌───────────────────────────┬───────────────────────────┐            │
│  │      Source Port          │    Destination Port       │            │
│  ├───────────────────────────┴───────────────────────────┤            │
│  │                  Sequence Number                      │            │
│  ├───────────────────────────────────────────────────────┤            │
│  │               Acknowledgment Number                   │            │
│  ├────────┬──────┬───────────┬───────────────────────────┤            │
│  │Offset  │Reserv│  Flags    │        Window             │            │
│  ├────────┴──────┴───────────┼───────────────────────────┤            │
│  │       Checksum            │     Urgent Pointer        │            │
│  └───────────────────────────┴───────────────────────────┘            │
│                                                                         │
│  FLAGS: SYN, ACK, FIN, RST, PSH, URG                                  │
│                                                                         │
│  UDP HEADER (8 bytes):                                                 │
│  ┌───────────────────────────┬───────────────────────────┐            │
│  │      Source Port          │    Destination Port       │            │
│  ├───────────────────────────┼───────────────────────────┤            │
│  │        Length             │        Checksum           │            │
│  └───────────────────────────┴───────────────────────────┘            │
│                                                                         │
│  PDU: Segment (TCP), Datagram (UDP)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.6 Layers 5-7: Upper Layers

```
UPPER LAYERS (5, 6, 7)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LAYER 5: SESSION LAYER                                                │
│  ───────────────────────                                               │
│                                                                         │
│  FUNGSI:                                                                │
│  • Establish, maintain, terminate sessions                            │
│  • Dialog control (full/half duplex)                                  │
│  • Synchronization (checkpoints)                                      │
│                                                                         │
│  Session Phases:                                                       │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐            │
│  │ Establishment │ → │  Data Transfer │ → │  Termination  │            │
│  └───────────────┘   └───────────────┘   └───────────────┘            │
│                                                                         │
│  PROTOCOLS: NetBIOS, RPC, PPTP, SIP                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 6: PRESENTATION LAYER                                          │
│  ────────────────────────────                                          │
│                                                                         │
│  FUNGSI:                                                                │
│  • Translation (syntax)                                               │
│  • Encryption/Decryption                                              │
│  • Compression/Decompression                                          │
│                                                                         │
│         Application Data                                               │
│                │                                                       │
│                ▼                                                       │
│  ┌─────────────────────────┐                                          │
│  │  Encrypt (SSL/TLS)      │                                          │
│  ├─────────────────────────┤                                          │
│  │  Compress (gzip)        │                                          │
│  ├─────────────────────────┤                                          │
│  │  Encode (ASCII, UTF-8)  │                                          │
│  └─────────────────────────┘                                          │
│                │                                                       │
│                ▼                                                       │
│         Transport Layer                                                │
│                                                                         │
│  PROTOCOLS: SSL/TLS, JPEG, MPEG, ASCII, EBCDIC                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 7: APPLICATION LAYER                                            │
│  ────────────────────────────                                          │
│                                                                         │
│  FUNGSI:                                                                │
│  • Interface ke user/application                                      │
│  • Network services                                                   │
│                                                                         │
│  COMMON PROTOCOLS:                                                     │
│                                                                         │
│  ┌────────────────┬────────────────────────────────────────┐          │
│  │ Protocol       │ Function                               │          │
│  ├────────────────┼────────────────────────────────────────┤          │
│  │ HTTP/HTTPS     │ Web browsing                          │          │
│  │ FTP            │ File transfer                         │          │
│  │ SMTP/POP3/IMAP │ Email                                  │          │
│  │ DNS            │ Name resolution                       │          │
│  │ DHCP           │ IP address assignment                 │          │
│  │ SSH            │ Secure remote access                  │          │
│  │ Telnet         │ Remote access (unencrypted)           │          │
│  │ SNMP           │ Network management                    │          │
│  └────────────────┴────────────────────────────────────────┘          │
│                                                                         │
│  PDU (All upper layers): Data                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Model TCP/IP

### 2.1 TCP/IP Layers Detail

```
TCP/IP MODEL - DETAIL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  4. APPLICATION LAYER                                                  │
│  ─────────────────────                                                 │
│                                                                         │
│  Menggabungkan OSI Layer 5-7                                          │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │                    APPLICATION PROTOCOLS                       │   │
│  ├────────────────┬───────────────┬───────────────┬───────────────┤   │
│  │  WEB           │  EMAIL        │  FILE         │  OTHER        │   │
│  │  HTTP          │  SMTP         │  FTP          │  DNS          │   │
│  │  HTTPS         │  POP3         │  TFTP         │  DHCP         │   │
│  │                │  IMAP         │  SFTP         │  SNMP         │   │
│  │                │               │  NFS          │  SSH          │   │
│  └────────────────┴───────────────┴───────────────┴───────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. TRANSPORT LAYER                                                    │
│  ───────────────────                                                   │
│                                                                         │
│  ┌──────────────────────────────┬──────────────────────────────┐      │
│  │            TCP               │            UDP               │      │
│  ├──────────────────────────────┼──────────────────────────────┤      │
│  │ • Connection-oriented        │ • Connectionless             │      │
│  │ • Reliable                   │ • Unreliable                 │      │
│  │ • Ordered delivery           │ • No ordering                │      │
│  │ • Flow control               │ • No flow control            │      │
│  │ • Error recovery             │ • No retransmission          │      │
│  ├──────────────────────────────┼──────────────────────────────┤      │
│  │ HTTP, FTP, SMTP, SSH         │ DNS, DHCP, VoIP, Streaming   │      │
│  └──────────────────────────────┴──────────────────────────────┘      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. INTERNET LAYER                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                         IP (IPv4/IPv6)                          │  │
│  │  • Logical addressing                                           │  │
│  │  • Routing (packet forwarding)                                 │  │
│  │  • Fragmentation                                                │  │
│  ├─────────────────────────────────────────────────────────────────┤  │
│  │  ICMP              ARP                  RARP                    │  │
│  │  Error reporting   IP→MAC resolution    MAC→IP resolution      │  │
│  │  Ping, Traceroute                                              │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. NETWORK ACCESS LAYER                                               │
│  ────────────────────────                                              │
│                                                                         │
│  Menggabungkan OSI Layer 1-2                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │  WIRED                          │  WIRELESS                     │  │
│  │  • Ethernet (802.3)             │  • Wi-Fi (802.11)            │  │
│  │  • Token Ring                   │  • Bluetooth                 │  │
│  │  • PPP                          │  • Cellular (4G/5G)          │  │
│  │  • DSL                          │  • WiMAX                     │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Protocol Data Units

```
PDUs AT EACH LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ENCAPSULATION (Sending):                                              │
│                                                                         │
│  Application  ┌───────────────────────────────────────────┐            │
│  Layer        │                 DATA                      │            │
│               └───────────────────────────────────────────┘            │
│                                    │                                    │
│                                    ▼                                    │
│  Transport    ┌──────┬────────────────────────────────────┐            │
│  Layer        │ TCP  │              DATA                  │ SEGMENT    │
│               │ HDR  │                                    │            │
│               └──────┴────────────────────────────────────┘            │
│                                    │                                    │
│                                    ▼                                    │
│  Internet     ┌──────┬──────┬─────────────────────────────┐            │
│  Layer        │  IP  │ TCP  │           DATA              │ PACKET     │
│               │ HDR  │ HDR  │                             │            │
│               └──────┴──────┴─────────────────────────────┘            │
│                                    │                                    │
│                                    ▼                                    │
│  Network      ┌──────┬──────┬──────┬──────────────────┬──────┐        │
│  Access       │FRAME │  IP  │ TCP  │      DATA        │ FCS  │ FRAME   │
│               │ HDR  │ HDR  │ HDR  │                  │      │        │
│               └──────┴──────┴──────┴──────────────────┴──────┘        │
│                                    │                                    │
│                                    ▼                                    │
│  Physical     ┌─────────────────────────────────────────────┐          │
│               │  1 0 1 1 0 1 0 0 1 1 0 0 1 0 1 1 0 0 ...    │ BITS     │
│               └─────────────────────────────────────────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DECAPSULATION (Receiving): Reverse process                            │
│                                                                         │
│  Bits → Frame → Packet → Segment → Data                               │
│                                                                         │
│  Each layer:                                                           │
│  1. Strips its own header                                              │
│  2. Passes payload to upper layer                                      │
│  3. Processes control information                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Key Protocols

### 3.1 ARP (Address Resolution Protocol)

```
ARP - ADDRESS RESOLUTION PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI: Memetakan IP address ke MAC address                          │
│  Layer: Internet Layer (operates at L2/L3 boundary)                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROSES ARP:                                                           │
│                                                                         │
│  Host A (192.168.1.10) ingin mengirim ke Host B (192.168.1.20)        │
│  Host A tidak tahu MAC address Host B                                  │
│                                                                         │
│  1. ARP REQUEST (Broadcast):                                           │
│                                                                         │
│  Host A                           ALL HOSTS                            │
│    │                                 │                                 │
│    │──── "Who has 192.168.1.20? ────►│                                 │
│    │      Tell 192.168.1.10"         │                                 │
│    │      (Broadcast: FF:FF:FF:FF:FF:FF)                              │
│                                                                         │
│  2. ARP REPLY (Unicast):                                               │
│                                                                         │
│  Host A                           Host B                               │
│    │                                 │                                 │
│    │◄──── "192.168.1.20 is at ──────│                                 │
│    │       AA:BB:CC:DD:EE:02"       │                                 │
│    │                                 │                                 │
│                                                                         │
│  3. Host A stores mapping in ARP cache                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ARP CACHE:                                                            │
│                                                                         │
│  Command: arp -a                                                       │
│                                                                         │
│  ┌────────────────────┬────────────────────┬──────────┐               │
│  │ IP Address         │ MAC Address        │ Type     │               │
│  ├────────────────────┼────────────────────┼──────────┤               │
│  │ 192.168.1.1        │ 00:11:22:33:44:55  │ dynamic  │               │
│  │ 192.168.1.20       │ AA:BB:CC:DD:EE:02  │ dynamic  │               │
│  │ 192.168.1.100      │ 11:22:33:44:55:66  │ static   │               │
│  └────────────────────┴────────────────────┴──────────┘               │
│                                                                         │
│  • Dynamic entries: Learned, expire after timeout                     │
│  • Static entries: Manually configured, permanent                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ARP SECURITY ISSUES:                                                  │
│                                                                         │
│  ARP Spoofing/Poisoning:                                               │
│  Attacker sends fake ARP replies                                       │
│  → Redirects traffic to attacker                                      │
│  → Man-in-the-middle attack                                           │
│                                                                         │
│  Prevention: Dynamic ARP Inspection (DAI), static ARP entries         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 ICMP (Internet Control Message Protocol)

```
ICMP - INTERNET CONTROL MESSAGE PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI: Error reporting dan diagnostics                              │
│  Layer: Internet Layer (encapsulated in IP)                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON ICMP MESSAGES:                                                 │
│                                                                         │
│  ┌──────┬────────────────────────────────────────────────────────────┐ │
│  │ Type │ Message                                                    │ │
│  ├──────┼────────────────────────────────────────────────────────────┤ │
│  │  0   │ Echo Reply (ping response)                                │ │
│  │  3   │ Destination Unreachable                                   │ │
│  │  5   │ Redirect                                                  │ │
│  │  8   │ Echo Request (ping)                                       │ │
│  │ 11   │ Time Exceeded (TTL expired)                               │ │
│  └──────┴────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PING:                                                                 │
│                                                                         │
│  > ping 8.8.8.8                                                       │
│                                                                         │
│  Host A                                     Host B                     │
│    │                                          │                        │
│    │────── ICMP Echo Request (Type 8) ───────►│                        │
│    │                                          │                        │
│    │◄───── ICMP Echo Reply (Type 0) ─────────│                        │
│    │                                          │                        │
│                                                                         │
│  Output:                                                               │
│  Reply from 8.8.8.8: bytes=32 time=15ms TTL=54                        │
│  Reply from 8.8.8.8: bytes=32 time=14ms TTL=54                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TRACEROUTE:                                                           │
│                                                                         │
│  Uses ICMP Time Exceeded (TTL = 1, 2, 3, ...)                         │
│                                                                         │
│  > tracert google.com                                                  │
│                                                                         │
│    1    <1 ms   192.168.1.1  (Gateway)                                │
│    2    10 ms   10.0.0.1     (ISP Router 1)                           │
│    3    15 ms   10.0.1.1     (ISP Router 2)                           │
│    ...                                                                 │
│   12    25 ms   142.250.x.x  (Google)                                 │
│                                                                         │
│  Shows path packets take through network                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Communication Flow

```
COMPLETE COMMUNICATION EXAMPLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SCENARIO: User opens http://www.example.com                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STEP 1: DNS RESOLUTION                                                │
│  ───────────────────────                                               │
│                                                                         │
│  Browser: "What's the IP of www.example.com?"                         │
│                                                                         │
│  Client ──UDP 53──► DNS Server                                        │
│         ◄──────────                                                    │
│  Answer: 93.184.216.34                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STEP 2: TCP CONNECTION (3-Way Handshake)                             │
│  ─────────────────────────────────────────                             │
│                                                                         │
│  Client (Port 50000)              Server (Port 80)                    │
│       │                                  │                             │
│       │────── SYN (Seq=100) ────────────►│                             │
│       │                                  │                             │
│       │◄──── SYN-ACK (Seq=300,Ack=101)──│                             │
│       │                                  │                             │
│       │────── ACK (Seq=101,Ack=301) ────►│                             │
│       │                                  │                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STEP 3: HTTP REQUEST                                                  │
│  ────────────────────                                                  │
│                                                                         │
│       │────── GET /index.html HTTP/1.1 ─►│                             │
│       │       Host: www.example.com      │                             │
│       │                                  │                             │
│       │◄──── HTTP/1.1 200 OK ───────────│                             │
│       │      <html>...</html>            │                             │
│       │                                  │                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STEP 4: TCP TERMINATION (4-Way Handshake)                            │
│  ──────────────────────────────────────────                            │
│                                                                         │
│       │────── FIN ──────────────────────►│                             │
│       │◄───── ACK ──────────────────────│                             │
│       │◄───── FIN ──────────────────────│                             │
│       │────── ACK ──────────────────────►│                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ENCAPSULATION FOR HTTP REQUEST:                                       │
│                                                                         │
│  Application │ GET /index.html HTTP/1.1...                            │
│              ▼                                                         │
│  Transport   │ TCP Header │ HTTP Data                                 │
│              ▼                                                         │
│  Internet    │ IP Header │ TCP │ HTTP Data                            │
│              ▼                                                         │
│  Network     │ Eth │ IP │ TCP │ HTTP Data │ FCS                       │
│  Access      ▼                                                         │
│  Physical    │ Bits on wire/wireless                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Latihan

### Latihan 1: Layer Identification
Untuk setiap protokol berikut, identifikasi layer OSI dan TCP/IP-nya:
HTTP, IP, Ethernet, TCP, DNS, ARP, ICMP

### Latihan 2: Packet Analysis
Gambarkan struktur frame Ethernet lengkap yang berisi HTTP request ke port 80.

### Latihan 3: Troubleshooting
Jelaskan langkah-langkah troubleshooting jika ping ke gateway berhasil tapi ping ke internet gagal.

---

## 6. Ringkasan

```
RINGKASAN MODEL OSI DAN TCP/IP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OSI MODEL (7 Layers)                                                  │
│  L7 Application  - User interface (HTTP, FTP, DNS)                    │
│  L6 Presentation - Data format, encryption (SSL, JPEG)                │
│  L5 Session      - Session management (RPC)                           │
│  L4 Transport    - End-to-end delivery (TCP, UDP)                     │
│  L3 Network      - Routing, logical addressing (IP)                   │
│  L2 Data Link    - Framing, MAC addressing (Ethernet)                 │
│  L1 Physical     - Bit transmission (cables, signals)                 │
│                                                                         │
│  TCP/IP MODEL (4 Layers)                                               │
│  Application  - OSI L5-7                                              │
│  Transport    - TCP (reliable), UDP (fast)                            │
│  Internet     - IP, ICMP, ARP                                         │
│  Network Access - OSI L1-2                                            │
│                                                                         │
│  KEY CONCEPTS                                                          │
│  • Encapsulation: Data→Segment→Packet→Frame→Bits                     │
│  • PDU: Protocol Data Unit at each layer                              │
│  • Peer-to-peer communication via protocols                           │
│                                                                         │
│  IMPORTANT PROTOCOLS                                                   │
│  • ARP: IP → MAC resolution                                           │
│  • ICMP: Error reporting, ping, traceroute                            │
│  • TCP: 3-way handshake, reliable delivery                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Tanenbaum, A. "Computer Networks"
2. Kurose & Ross "Computer Networking: A Top-Down Approach"
3. RFC 791 (IP), RFC 793 (TCP), RFC 768 (UDP)
4. RFC 826 (ARP), RFC 792 (ICMP)
5. Cisco Networking Academy CCNA Materials
