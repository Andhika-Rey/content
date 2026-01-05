# Transport Layer
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate-Advanced
**Keywords:** transport layer, TCP, UDP, port, socket, flow control, congestion control, three-way handshake

---

## 1. Fungsi Transport Layer

```
TRANSPORT LAYER OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POSISI DALAM OSI/TCP-IP:                                              │
│                                                                         │
│  Application ──────────────────────────────────────────                │
│  Transport    ←── LAYER 4 (End-to-end communication)                  │
│  Network     ──────────────────────────────────────────                │
│  Data Link   ──────────────────────────────────────────                │
│  Physical    ──────────────────────────────────────────                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│                                                                         │
│  1. PROCESS-TO-PROCESS DELIVERY                                        │
│     Menggunakan port numbers untuk identifikasi aplikasi              │
│                                                                         │
│     ┌───────────────┐                    ┌───────────────┐            │
│     │ Host A        │                    │ Host B        │            │
│     │  ┌─────────┐  │                    │  ┌─────────┐  │            │
│     │  │ App 1   │──┼────────────────────┼──│ App 1   │  │            │
│     │  │Port 1024│  │                    │  │Port 80  │  │            │
│     │  └─────────┘  │                    │  └─────────┘  │            │
│     │  ┌─────────┐  │                    │  ┌─────────┐  │            │
│     │  │ App 2   │  │                    │  │ App 2   │  │            │
│     │  │Port 2048│  │                    │  │Port 443 │  │            │
│     │  └─────────┘  │                    │  └─────────┘  │            │
│     └───────────────┘                    └───────────────┘            │
│                                                                         │
│  2. SEGMENTATION & REASSEMBLY                                          │
│     Memecah data besar menjadi segments, reassemble di tujuan        │
│                                                                         │
│  3. CONNECTION CONTROL                                                 │
│     Connection-oriented (TCP) vs Connectionless (UDP)                 │
│                                                                         │
│  4. FLOW CONTROL                                                       │
│     Mencegah sender overwhelm receiver                                │
│                                                                         │
│  5. ERROR CONTROL                                                      │
│     Detection, retransmission (TCP only)                              │
│                                                                         │
│  6. CONGESTION CONTROL                                                 │
│     Mencegah network overload (TCP only)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.1 Port Numbers

```
PORT NUMBERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PORT: 16-bit identifier (0-65535)                                    │
│                                                                         │
│  SOCKET = IP Address + Port Number                                    │
│  Example: 192.168.1.10:80                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PORT RANGES:                                                          │
│                                                                         │
│  ┌──────────────────┬─────────────┬─────────────────────────────────┐ │
│  │ Range            │ Name        │ Description                     │ │
│  ├──────────────────┼─────────────┼─────────────────────────────────┤ │
│  │ 0 - 1023         │ Well-Known  │ Reserved for services           │ │
│  │                  │             │ Requires root/admin             │ │
│  ├──────────────────┼─────────────┼─────────────────────────────────┤ │
│  │ 1024 - 49151     │ Registered  │ Application-specific            │ │
│  │                  │             │ IANA registered                 │ │
│  ├──────────────────┼─────────────┼─────────────────────────────────┤ │
│  │ 49152 - 65535    │ Dynamic     │ Client-side (ephemeral)         │ │
│  │                  │ Private     │ Assigned by OS                  │ │
│  └──────────────────┴─────────────┴─────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WELL-KNOWN PORTS:                                                     │
│                                                                         │
│  ┌──────┬──────────────┬────────────────────────────────────────────┐ │
│  │ Port │ Protocol     │ Service                                    │ │
│  ├──────┼──────────────┼────────────────────────────────────────────┤ │
│  │ 20   │ TCP          │ FTP Data                                   │ │
│  │ 21   │ TCP          │ FTP Control                                │ │
│  │ 22   │ TCP          │ SSH                                        │ │
│  │ 23   │ TCP          │ Telnet                                     │ │
│  │ 25   │ TCP          │ SMTP                                       │ │
│  │ 53   │ TCP/UDP      │ DNS                                        │ │
│  │ 67   │ UDP          │ DHCP Server                                │ │
│  │ 68   │ UDP          │ DHCP Client                                │ │
│  │ 80   │ TCP          │ HTTP                                       │ │
│  │ 110  │ TCP          │ POP3                                       │ │
│  │ 143  │ TCP          │ IMAP                                       │ │
│  │ 443  │ TCP          │ HTTPS                                      │ │
│  │ 3389 │ TCP          │ RDP                                        │ │
│  │ 3306 │ TCP          │ MySQL                                      │ │
│  │ 5432 │ TCP          │ PostgreSQL                                 │ │
│  └──────┴──────────────┴────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. TCP (Transmission Control Protocol)

### 2.1 TCP Characteristics

```
TCP OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TCP = Transmission Control Protocol (RFC 793)                        │
│                                                                         │
│  CHARACTERISTICS:                                                      │
│  • Connection-oriented (handshake required)                           │
│  • Reliable (guaranteed delivery)                                     │
│  • Ordered (sequence numbers)                                         │
│  • Error-checked (checksum + retransmission)                         │
│  • Flow-controlled (sliding window)                                   │
│  • Congestion-controlled                                              │
│  • Full-duplex (bidirectional)                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TCP HEADER (20-60 bytes):                                             │
│                                                                         │
│   0                   1                   2                   3        │
│   0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1     │
│  ┌─────────────────────────────┬─────────────────────────────────┐    │
│  │       Source Port           │      Destination Port           │    │
│  ├─────────────────────────────┴─────────────────────────────────┤    │
│  │                     Sequence Number                            │    │
│  ├───────────────────────────────────────────────────────────────┤    │
│  │                  Acknowledgment Number                         │    │
│  ├─────┬─────┬─┬─┬─┬─┬─┬─┬─────────────────────────────────────┤    │
│  │Data │     │U│A│P│R│S│F│                                       │    │
│  │Off  │Rsrvd│R│C│S│S│Y│I│          Window Size                  │    │
│  │     │     │G│K│H│T│N│N│                                       │    │
│  ├─────┴─────┴─┴─┴─┴─┴─┴─┼───────────────────────────────────────┤    │
│  │      Checksum          │        Urgent Pointer                 │    │
│  ├────────────────────────┴───────────────────────────────────────┤    │
│  │                     Options (if any)                           │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY FIELDS:                                                           │
│                                                                         │
│  SOURCE PORT (16 bits): Sender's port number                         │
│  DESTINATION PORT (16 bits): Receiver's port number                  │
│  SEQUENCE NUMBER (32 bits): Byte position in stream                  │
│  ACK NUMBER (32 bits): Next expected byte                            │
│  DATA OFFSET (4 bits): Header length in 32-bit words                 │
│  WINDOW (16 bits): Receiver's buffer space available                 │
│  CHECKSUM (16 bits): Header + data integrity check                   │
│                                                                         │
│  TCP FLAGS:                                                            │
│  URG - Urgent data                                                    │
│  ACK - Acknowledgment valid                                           │
│  PSH - Push data immediately                                          │
│  RST - Reset connection                                               │
│  SYN - Synchronize (start connection)                                 │
│  FIN - Finish (close connection)                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 TCP Three-Way Handshake

```
TCP CONNECTION ESTABLISHMENT (3-Way Handshake)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CLIENT                                              SERVER            │
│  (Active Open)                                      (Passive Open)     │
│                                                                         │
│  State: CLOSED                              State: LISTEN              │
│     │                                              │                   │
│     │                                              │                   │
│     │──────────── SYN (Seq=x) ────────────────────►│                   │
│     │             Flags: SYN                       │                   │
│     │                                              │                   │
│  State: SYN-SENT                           State: SYN-RECEIVED        │
│     │                                              │                   │
│     │◄─────────── SYN-ACK (Seq=y, Ack=x+1) ───────│                   │
│     │             Flags: SYN, ACK                  │                   │
│     │                                              │                   │
│     │──────────── ACK (Seq=x+1, Ack=y+1) ─────────►│                   │
│     │             Flags: ACK                       │                   │
│     │                                              │                   │
│  State: ESTABLISHED                        State: ESTABLISHED         │
│     │                                              │                   │
│     │◄═════════════ DATA ═════════════════════════►│                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STEP BY STEP:                                                         │
│                                                                         │
│  Step 1: SYN (Client → Server)                                        │
│  • Client initiates connection                                        │
│  • Sends initial sequence number (ISN)                                │
│  • SYN flag set                                                       │
│                                                                         │
│  Step 2: SYN-ACK (Server → Client)                                    │
│  • Server acknowledges client's SYN (ACK = client_ISN + 1)           │
│  • Server sends its own ISN                                           │
│  • SYN and ACK flags set                                              │
│                                                                         │
│  Step 3: ACK (Client → Server)                                        │
│  • Client acknowledges server's SYN (ACK = server_ISN + 1)           │
│  • Connection established!                                            │
│  • Data transfer can begin                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 TCP Connection Termination

```
TCP CONNECTION TERMINATION (4-Way Handshake)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Either side can initiate close                                        │
│                                                                         │
│  CLIENT                                              SERVER            │
│  (Initiating Close)                                                    │
│                                                                         │
│  State: ESTABLISHED                        State: ESTABLISHED         │
│     │                                              │                   │
│     │──────────── FIN (Seq=u) ────────────────────►│                   │
│     │             Flags: FIN, ACK                  │                   │
│     │                                              │                   │
│  State: FIN-WAIT-1                         State: CLOSE-WAIT          │
│     │                                              │                   │
│     │◄─────────── ACK (Ack=u+1) ──────────────────│                   │
│     │                                              │  (Server can      │
│  State: FIN-WAIT-2                                 │   still send      │
│     │                                              │   data)           │
│     │                                              │                   │
│     │◄─────────── FIN (Seq=v) ────────────────────│                   │
│     │             Flags: FIN, ACK                  │                   │
│     │                                              │                   │
│  State: TIME-WAIT                          State: LAST-ACK            │
│     │                                              │                   │
│     │──────────── ACK (Ack=v+1) ──────────────────►│                   │
│     │                                              │                   │
│     │    (Wait 2*MSL)                      State: CLOSED             │
│     │                                                                  │
│  State: CLOSED                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHY 4-WAY? (vs 3-way for open)                                       │
│                                                                         │
│  • Connection is HALF-DUPLEX close                                    │
│  • Each direction closed independently                                │
│  • Server may have pending data to send after receiving FIN          │
│                                                                         │
│  TIME-WAIT (2*MSL = ~2 minutes):                                       │
│  • Ensures last ACK is received                                       │
│  • Prevents old packets from new connection                          │
│  • MSL = Maximum Segment Lifetime (typically 60 sec)                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.4 TCP Reliable Delivery

```
TCP RELIABLE DELIVERY MECHANISMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SEQUENCE NUMBERS & ACKNOWLEDGMENTS                                 │
│  ──────────────────────────────────────                                │
│                                                                         │
│  Sender                                          Receiver              │
│     │                                               │                  │
│     │──── Segment 1 (Seq=1, 100 bytes) ────────────►│                  │
│     │                                               │                  │
│     │◄─────────── ACK (Ack=101) ────────────────────│ "I got up to    │
│     │                                               │  byte 100,      │
│     │──── Segment 2 (Seq=101, 100 bytes) ──────────►│  send 101+"     │
│     │                                               │                  │
│     │◄─────────── ACK (Ack=201) ────────────────────│                  │
│                                                                         │
│  ACK number = Next expected byte (cumulative ACK)                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. RETRANSMISSION                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  Sender                                          Receiver              │
│     │                                               │                  │
│     │──── Segment 1 (Seq=1) ───────────────────────►│                  │
│     │                                               │                  │
│     │──── Segment 2 (Seq=101) ──────X  (lost)       │                  │
│     │                                               │                  │
│     │──── Segment 3 (Seq=201) ─────────────────────►│                  │
│     │                                               │                  │
│     │◄─────────── ACK (Ack=101) ────────────────────│ "Still waiting  │
│     │◄─────────── ACK (Ack=101) ────────────────────│  for byte 101"  │
│     │◄─────────── ACK (Ack=101) ────────────────────│ (Duplicate ACKs)│
│     │                                               │                  │
│     │──── Segment 2 (Seq=101) RETRANSMIT ──────────►│                  │
│     │                                               │                  │
│     │◄─────────── ACK (Ack=301) ────────────────────│ "Got all!"      │
│                                                                         │
│  RETRANSMISSION TRIGGERED BY:                                          │
│  • Timeout (RTO - Retransmission Timeout)                             │
│  • 3 Duplicate ACKs (Fast Retransmit)                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CHECKSUM                                                           │
│  ───────────                                                           │
│                                                                         │
│  • Computed over header + data + pseudo-header                        │
│  • Receiver verifies; discards if mismatch                           │
│  • Sender will retransmit after timeout                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.5 TCP Flow Control

```
TCP FLOW CONTROL (Sliding Window)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Prevent sender from overwhelming receiver                   │
│  MECHANISM: Receiver advertises available buffer (Window Size)        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RECEIVER BUFFER:                                                      │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │  Received &   │        Available        │   Not yet            │   │
│  │  Read by App  │        Buffer           │   Received           │   │
│  ├───────────────┼─────────────────────────┼──────────────────────┤   │
│  │  [consumed]   │ ←── Window Size ──────► │                      │   │
│  └───────────────┴─────────────────────────┴──────────────────────┘   │
│                                                                         │
│  Window Size in ACK tells sender how much more it can send            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE:                                                              │
│                                                                         │
│  Sender                                          Receiver              │
│     │                                               │                  │
│     │──── Data (1000 bytes) ───────────────────────►│ Buffer: 4000    │
│     │                                               │                  │
│     │◄─────────── ACK, Window=3000 ─────────────────│ Buffer used:    │
│     │                                               │ 1000            │
│     │──── Data (2000 bytes) ───────────────────────►│                  │
│     │                                               │                  │
│     │◄─────────── ACK, Window=1000 ─────────────────│ Buffer used:    │
│     │                                               │ 3000            │
│     │──── Data (1000 bytes) ───────────────────────►│                  │
│     │                                               │                  │
│     │◄─────────── ACK, Window=0 ────────────────────│ Buffer FULL!   │
│     │                                               │                  │
│     │ (Sender STOPS, waits for window update)       │ App reads      │
│     │                                               │ data...        │
│     │                                               │                  │
│     │◄─────────── Window Update, Window=2000 ───────│ Buffer freed   │
│     │                                               │                  │
│     │──── Data (resume sending) ───────────────────►│                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SLIDING WINDOW CONCEPT:                                               │
│                                                                         │
│  Bytes: 1  2  3  4  5  6  7  8  9  10 11 12 13 14 15                  │
│        ├──────────┼───────────────────┼────────────────                │
│        Sent &     │    Sent, not      │   Can send                    │
│        ACKed      │    ACKed yet      │   (window)                    │
│                   └───────────────────┘                               │
│                        "In flight"                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.6 TCP Congestion Control

```
TCP CONGESTION CONTROL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Prevent sender from overwhelming NETWORK                    │
│  (Flow control = receiver, Congestion control = network)              │
│                                                                         │
│  KEY VARIABLE: cwnd (Congestion Window)                               │
│  Actual sending window = min(cwnd, receiver window)                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PHASES:                                                               │
│                                                                         │
│  cwnd                                                                  │
│   ▲                                                                    │
│   │              ╱─────────────────────                                │
│   │            ╱│                     Loss                             │
│   │          ╱  │                      ↓                               │
│   │        ╱    │             ╱────────│                               │
│   │      ╱      │           ╱          │                               │
│   │    ╱        │         ╱            │                               │
│ssthresh─╳───────│───────╳──────────────│────                           │
│   │  ╱│         │      ╱│              │                               │
│   │╱  │         │    ╱  │              │                               │
│   ├───┴─────────┴───┴───┴──────────────┴───► Time                      │
│                                                                         │
│   │←─ Slow ──→│    │←── Congestion ───→│                              │
│      Start           Avoidance                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. SLOW START                                                         │
│     • Initial cwnd = 1 MSS (or 2-10 MSS in modern)                   │
│     • Exponential growth (cwnd doubles each RTT)                      │
│     • Until cwnd >= ssthresh OR loss                                  │
│                                                                         │
│     RTT 1: cwnd = 1                                                   │
│     RTT 2: cwnd = 2                                                   │
│     RTT 3: cwnd = 4                                                   │
│     RTT 4: cwnd = 8                                                   │
│     ...                                                                │
│                                                                         │
│  2. CONGESTION AVOIDANCE                                               │
│     • When cwnd >= ssthresh                                           │
│     • Linear growth (cwnd += 1 MSS per RTT)                          │
│     • More conservative                                               │
│                                                                         │
│  3. ON PACKET LOSS                                                     │
│                                                                         │
│     TIMEOUT (severe congestion):                                       │
│     • ssthresh = cwnd / 2                                             │
│     • cwnd = 1 MSS                                                    │
│     • Back to Slow Start                                              │
│                                                                         │
│     3 DUPLICATE ACKs (Fast Recovery):                                 │
│     • ssthresh = cwnd / 2                                             │
│     • cwnd = ssthresh + 3 MSS                                         │
│     • Continue in Congestion Avoidance                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MODERN VARIANTS:                                                      │
│  • TCP Tahoe: Original (slow start after any loss)                   │
│  • TCP Reno: Added Fast Recovery                                      │
│  • TCP CUBIC: Current Linux default (cubic function)                 │
│  • TCP BBR: Google's algorithm (bandwidth-based)                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. UDP (User Datagram Protocol)

```
UDP - USER DATAGRAM PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UDP = User Datagram Protocol (RFC 768)                               │
│                                                                         │
│  CHARACTERISTICS:                                                      │
│  • Connectionless (no handshake)                                      │
│  • Unreliable (no guaranteed delivery)                                │
│  • No ordering (no sequence numbers)                                  │
│  • No flow control                                                    │
│  • No congestion control                                              │
│  • Minimal overhead (8-byte header)                                   │
│  • Fast!                                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UDP HEADER (8 bytes):                                                 │
│                                                                         │
│   0                   1                   2                   3        │
│   0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1     │
│  ┌─────────────────────────────┬─────────────────────────────────┐    │
│  │       Source Port           │      Destination Port           │    │
│  ├─────────────────────────────┼─────────────────────────────────┤    │
│  │        Length               │          Checksum               │    │
│  └─────────────────────────────┴─────────────────────────────────┘    │
│  ┌───────────────────────────────────────────────────────────────┐    │
│  │                           DATA                                 │    │
│  └───────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  LENGTH: Header + Data (minimum 8 bytes)                              │
│  CHECKSUM: Optional in IPv4, mandatory in IPv6                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UDP vs TCP HEADER:                                                    │
│                                                                         │
│  UDP:  [Src Port][Dst Port][Length][Checksum]                         │
│         16 bits   16 bits   16 bits  16 bits   = 8 bytes              │
│                                                                         │
│  TCP:  [Src Port][Dst Port][Seq#][Ack#][Flags][Window][...more...]   │
│                                                   = 20-60 bytes        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHEN TO USE UDP:                                                      │
│                                                                         │
│  ✓ Real-time applications (latency > reliability)                    │
│    • VoIP, video conferencing                                        │
│    • Online gaming                                                    │
│    • Live streaming                                                   │
│                                                                         │
│  ✓ Simple request-response                                            │
│    • DNS (53)                                                         │
│    • DHCP (67, 68)                                                    │
│    • SNMP (161)                                                       │
│    • TFTP (69)                                                        │
│                                                                         │
│  ✓ Broadcast/Multicast                                                │
│    • Service discovery                                                │
│    • Streaming to multiple receivers                                 │
│                                                                         │
│  ✓ Application handles reliability                                    │
│    • Custom protocols                                                 │
│    • QUIC (HTTP/3)                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. TCP vs UDP Comparison

```
TCP vs UDP DETAILED COMPARISON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────┬────────────────────┬────────────────────────┐ │
│  │ Feature            │ TCP                │ UDP                     │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Connection         │ Connection-        │ Connectionless         │ │
│  │                    │ oriented           │                        │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Reliability        │ Guaranteed         │ Best effort            │ │
│  │                    │ (ACKs, retrans)    │ (no guarantee)         │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Ordering           │ Ordered            │ No ordering            │ │
│  │                    │ (sequence #)       │                        │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Flow Control       │ Yes (window)       │ No                     │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Congestion Control │ Yes                │ No                     │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Header Size        │ 20-60 bytes        │ 8 bytes                │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Speed              │ Slower             │ Faster                 │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Overhead           │ Higher             │ Lower                  │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Broadcast/         │ No                 │ Yes                    │ │
│  │ Multicast          │                    │                        │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Data Type          │ Byte stream        │ Message/datagram       │ │
│  ├─────────────────────┼────────────────────┼────────────────────────┤ │
│  │ Example Apps       │ HTTP, FTP, SSH,    │ DNS, DHCP, VoIP,       │ │
│  │                    │ SMTP, databases    │ streaming, gaming      │ │
│  └─────────────────────┴────────────────────┴────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUAL ANALOGY:                                                       │
│                                                                         │
│  TCP = Registered Mail (Pos Tercatat)                                 │
│  • Tracking number                                                    │
│  • Confirmation of receipt                                            │
│  • Guaranteed delivery                                                │
│  • Slower, more expensive                                             │
│                                                                         │
│  UDP = Postcard (Kartu Pos)                                           │
│  • No tracking                                                        │
│  • No confirmation                                                    │
│  • Might get lost                                                     │
│  • Fast, cheap                                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Socket Programming Basics

```
SOCKET PROGRAMMING OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOCKET = Endpoint for network communication                          │
│  SOCKET ADDRESS = IP Address + Port                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TCP SOCKET WORKFLOW:                                                  │
│                                                                         │
│       SERVER                              CLIENT                       │
│          │                                   │                         │
│    socket()                            socket()                        │
│          │                                   │                         │
│     bind()                                   │                         │
│          │                                   │                         │
│    listen()                                  │                         │
│          │                                   │                         │
│    accept() ◄─── 3-way handshake ─────► connect()                     │
│          │                                   │                         │
│     recv() ◄─────────────────────────── send()                        │
│          │                                   │                         │
│     send() ─────────────────────────────► recv()                      │
│          │                                   │                         │
│    close() ◄─── 4-way handshake ─────► close()                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UDP SOCKET WORKFLOW:                                                  │
│                                                                         │
│       SERVER                              CLIENT                       │
│          │                                   │                         │
│    socket()                            socket()                        │
│          │                                   │                         │
│     bind()                                   │                         │
│          │                                   │                         │
│  recvfrom() ◄────────────────────── sendto()                          │
│          │                                   │                         │
│   sendto() ─────────────────────────► recvfrom()                      │
│          │                                   │                         │
│    close()                              close()                        │
│                                                                         │
│  (No connection establishment!)                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PYTHON EXAMPLE (TCP Server):                                          │
│                                                                         │
│  import socket                                                         │
│                                                                         │
│  server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)           │
│  server.bind(('0.0.0.0', 8080))                                       │
│  server.listen(5)                                                      │
│                                                                         │
│  client_socket, address = server.accept()                             │
│  data = client_socket.recv(1024)                                      │
│  client_socket.send(b"Hello, Client!")                                │
│  client_socket.close()                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Latihan

### Latihan 1: TCP Analysis
Gambarkan diagram lengkap exchange TCP untuk HTTP request sederhana (termasuk 3-way handshake, data transfer, dan 4-way termination).

### Latihan 2: Protocol Selection
Untuk setiap aplikasi berikut, tentukan TCP atau UDP dan jelaskan alasannya:
a) Video conferencing
b) Online banking
c) DNS lookup
d) File download

### Latihan 3: Wireshark
Capture traffic HTTP dan identifikasi: sequence numbers, ACK numbers, window size di setiap segment.

---

## 7. Ringkasan

```
RINGKASAN TRANSPORT LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TRANSPORT LAYER FUNCTIONS                                             │
│  • Process-to-process delivery (port numbers)                         │
│  • Segmentation & reassembly                                          │
│  • Connection/flow/congestion control (TCP)                           │
│                                                                         │
│  TCP (Transmission Control Protocol)                                   │
│  • Connection-oriented: 3-way handshake                              │
│  • Reliable: Sequence numbers, ACKs, retransmission                  │
│  • Flow control: Sliding window, receiver advertises                 │
│  • Congestion control: Slow start, congestion avoidance             │
│  • Header: 20-60 bytes                                               │
│  • Use: HTTP, FTP, SSH, email, databases                            │
│                                                                         │
│  UDP (User Datagram Protocol)                                          │
│  • Connectionless: No handshake                                      │
│  • Unreliable: No guarantees                                         │
│  • Fast: Minimal overhead                                            │
│  • Header: 8 bytes only                                              │
│  • Use: DNS, DHCP, VoIP, streaming, gaming                          │
│                                                                         │
│  KEY CONCEPTS                                                          │
│  • Socket = IP + Port                                                 │
│  • Well-known ports: 0-1023                                          │
│  • TCP states: LISTEN, ESTABLISHED, TIME-WAIT, etc.                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. RFC 793 (TCP), RFC 768 (UDP)
2. RFC 5681 (TCP Congestion Control)
3. Stevens "TCP/IP Illustrated"
4. Kurose & Ross "Computer Networking"
5. Cisco CCNA Study Materials
