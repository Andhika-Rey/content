# Wireless Networking
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** wireless, WiFi, WLAN, 802.11, access point, SSID, frequency, channel, roaming

---

## 1. Pengantar Wireless Networking

```
WIRELESS NETWORKING OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WIRELESS vs WIRED:                                                    │
│                                                                         │
│  WIRED:                           WIRELESS:                            │
│  ─────                            ────────                             │
│  💻═══════════════💻              💻 ·  ·  ·  ·  ·  💻                 │
│     Physical cable                   Radio waves                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADVANTAGES OF WIRELESS:                                               │
│  ✓ Mobility - Dapat berpindah                                         │
│  ✓ Flexibility - Mudah deploy                                         │
│  ✓ Scalability - Mudah tambah device                                  │
│  ✓ Cost-effective untuk deployment                                    │
│                                                                         │
│  CHALLENGES:                                                           │
│  ✗ Interference - Sinyal terganggu                                    │
│  ✗ Security - Lebih rentan                                            │
│  ✗ Speed - Umumnya lebih lambat                                       │
│  ✗ Range - Jarak terbatas                                             │
│  ✗ Shared medium - Half-duplex                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WIRELESS TECHNOLOGIES:                                                │
│                                                                         │
│  ┌─────────────┬──────────┬──────────────────────────────────────────┐│
│  │ Technology  │ Range    │ Use Case                                 ││
│  ├─────────────┼──────────┼──────────────────────────────────────────┤│
│  │ Bluetooth   │ ~10m     │ Personal devices, peripherals            ││
│  │ WiFi        │ ~100m    │ LAN, Internet access                     ││
│  │ Zigbee      │ ~100m    │ IoT, smart home                          ││
│  │ Cellular    │ ~km      │ Mobile phones, WAN                       ││
│  │ Satellite   │ Global   │ Remote areas, GPS                        ││
│  │ LoRa        │ ~km      │ IoT, low power                           ││
│  │ NFC         │ ~10cm    │ Payments, access cards                   ││
│  └─────────────┴──────────┴──────────────────────────────────────────┘│
│                                                                         │
│  FOCUS: WiFi / WLAN (802.11)                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. WiFi Standards (IEEE 802.11)

```
IEEE 802.11 STANDARDS EVOLUTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────┬─────────┬───────────┬───────────┬──────────────────────┐│
│  │ Standard │ Wi-Fi   │ Frequency │ Max Speed │ Year                 ││
│  │          │ Name    │           │           │                      ││
│  ├──────────┼─────────┼───────────┼───────────┼──────────────────────┤│
│  │ 802.11   │ -       │ 2.4 GHz   │ 2 Mbps    │ 1997 (Legacy)        ││
│  │ 802.11a  │ -       │ 5 GHz     │ 54 Mbps   │ 1999                 ││
│  │ 802.11b  │ -       │ 2.4 GHz   │ 11 Mbps   │ 1999                 ││
│  │ 802.11g  │ -       │ 2.4 GHz   │ 54 Mbps   │ 2003                 ││
│  │ 802.11n  │ Wi-Fi 4 │ 2.4/5 GHz │ 600 Mbps  │ 2009                 ││
│  │ 802.11ac │ Wi-Fi 5 │ 5 GHz     │ 6.9 Gbps  │ 2014                 ││
│  │ 802.11ax │ Wi-Fi 6 │ 2.4/5 GHz │ 9.6 Gbps  │ 2019                 ││
│  │ 802.11ax │ Wi-Fi 6E│ 6 GHz    │ 9.6 Gbps  │ 2020 (extended)      ││
│  │ 802.11be │ Wi-Fi 7 │ 2.4/5/6GHz│ 46 Gbps   │ 2024 (upcoming)      ││
│  └──────────┴─────────┴───────────┴───────────┴──────────────────────┘│
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY FEATURES BY GENERATION:                                           │
│                                                                         │
│  802.11n (Wi-Fi 4):                                                    │
│  • MIMO (Multiple Input Multiple Output):Beberapa antena              │
│  • Channel bonding: 40 MHz channels                                   │
│  • Backward compatible with a/b/g                                     │
│                                                                         │
│  802.11ac (Wi-Fi 5):                                                   │
│  • MU-MIMO (Multi-User MIMO): Serve multiple clients                 │
│  • Wider channels: 80/160 MHz                                        │
│  • 256-QAM modulation                                                 │
│  • Beamforming                                                        │
│                                                                         │
│  802.11ax (Wi-Fi 6):                                                   │
│  • OFDMA: Subdivide channels for efficiency                          │
│  • 1024-QAM: Higher data density                                     │
│  • Target Wake Time (TWT): Battery saving                            │
│  • BSS Coloring: Better interference handling                        │
│                                                                         │
│  Wi-Fi 6E:                                                             │
│  • Same as Wi-Fi 6 but with 6 GHz band                               │
│  • More spectrum (1200 MHz more)                                     │
│  • Less congestion                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Frequency Bands dan Channels

```
WIFI FREQUENCY SPECTRUM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  2.4 GHz BAND:                                                         │
│  ─────────────                                                         │
│  Range: 2.400 - 2.4835 GHz                                            │
│  Total: ~83.5 MHz                                                      │
│                                                                         │
│  Channel 1    Channel 6    Channel 11                                  │
│     │            │             │                                       │
│  ┌──▼──────────────────────────▼─────────────────────▼──┐             │
│  │  |  |  |  |  |  |  |  |  |  |  |  |  |             │             │
│  │  1  2  3  4  5  6  7  8  9  10 11 12 13 14         │  (Channels)  │
│  └──────────────────────────────────────────────────────┘             │
│  2.400                                             2.500 GHz          │
│                                                                         │
│  ⚠️  Non-overlapping channels: 1, 6, 11 (Indonesia)                   │
│  Each channel = 22 MHz wide, but only 5 MHz apart                    │
│                                                                         │
│     Ch 1 ─────────────[████████████]                                  │
│     Ch 6 ─────────────────────[████████████]                          │
│     Ch 11 ────────────────────────────[████████████]                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5 GHz BAND:                                                           │
│  ──────────                                                            │
│  Range: 5.150 - 5.850 GHz (varies by country)                        │
│  Total: ~500+ MHz                                                      │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ UNII-1 │ UNII-2A │ UNII-2C Extended │ UNII-3 │                    │ │
│  │36-48   │ 52-64   │ 100-144          │149-165 │                    │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  25+ NON-OVERLAPPING channels (much more than 2.4 GHz)               │
│  Less interference from other devices                                 │
│  Shorter range than 2.4 GHz                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  6 GHz BAND (Wi-Fi 6E):                                               │
│  ─────────────────────                                                 │
│  Range: 5.925 - 7.125 GHz                                             │
│  Total: 1200 MHz                                                       │
│  59 new channels (20 MHz) or 7 channels (160 MHz)                     │
│  No legacy devices = cleaner spectrum                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2.4 GHz vs 5 GHz vs 6 GHz:                                           │
│                                                                         │
│  ┌────────────┬────────────────────────────────────────────────────┐  │
│  │ 2.4 GHz    │ ✓ Better range, ✓ Wall penetration                 │  │
│  │            │ ✗ More interference, ✗ Fewer channels              │  │
│  ├────────────┼────────────────────────────────────────────────────┤  │
│  │ 5 GHz      │ ✓ More channels, ✓ Less interference               │  │
│  │            │ ✓ Higher speeds, ✗ Shorter range                   │  │
│  ├────────────┼────────────────────────────────────────────────────┤  │
│  │ 6 GHz      │ ✓ Lots of channels, ✓ No legacy congestion        │  │
│  │            │ ✗ Shortest range, ✗ Newer devices only             │  │
│  └────────────┴────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. WLAN Architecture

### 4.1 WLAN Components

```
WLAN COMPONENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEY COMPONENTS:                                                       │
│                                                                         │
│  1. WIRELESS CLIENT (STA - Station)                                   │
│     • Laptop, phone, IoT device                                       │
│     • Has wireless NIC (Network Interface Card)                      │
│                                                                         │
│  2. ACCESS POINT (AP)                                                  │
│     • Bridge between wireless and wired network                       │
│     • Broadcasts SSID                                                 │
│     • Manages wireless clients                                        │
│                                                                         │
│  3. WIRELESS LAN CONTROLLER (WLC)                                     │
│     • Centrally manage multiple APs                                   │
│     • Enterprise environments                                         │
│     • Firmware updates, configuration                                 │
│                                                                         │
│  4. ANTENNA                                                            │
│     • Omnidirectional: All directions                                 │
│     • Directional: Focused beam                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WLAN MODES:                                                           │
│                                                                         │
│  1. INFRASTRUCTURE MODE (Common)                                       │
│                                                                         │
│     💻 ·  ·  ·  · ┌────────┐ ═══════ SWITCH ═══════ ROUTER           │
│                   │   AP   │                                           │
│     💻 ·  ·  ·  · └────────┘                                          │
│                                                                         │
│     All traffic goes through AP                                       │
│                                                                         │
│  2. AD-HOC MODE (Peer-to-Peer)                                        │
│                                                                         │
│     💻 ·  ·  ·  · 💻                                                  │
│                                                                         │
│     Direct device-to-device                                           │
│     No AP needed                                                       │
│     IBSS (Independent Basic Service Set)                              │
│                                                                         │
│  3. MESH MODE                                                          │
│                                                                         │
│     AP ─────── AP ─────── AP                                          │
│      │          │          │                                           │
│      │          │          │                                           │
│     AP ─────── AP ─────── AP                                          │
│                                                                         │
│     APs connect to each other                                         │
│     Self-healing, extended coverage                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Service Sets

```
WLAN SERVICE SETS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SSID (Service Set Identifier):                                       │
│  "Network name" yang user lihat                                       │
│  Max 32 characters                                                     │
│  Can be hidden (not broadcast)                                        │
│                                                                         │
│  BSSID (Basic Service Set Identifier):                                │
│  MAC address dari AP                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BSS (Basic Service Set):                                              │
│  Single AP + associated clients                                       │
│                                                                         │
│     💻 ·  ·  · ┌────────┐ ·  ·  · 💻                                  │
│                │   AP   │                                              │
│                │ BSSID  │                                              │
│     💻 ·  ·  · └────────┘ ·  ·  · 💻                                  │
│                                                                         │
│     Coverage area = BSS Area / Cell                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ESS (Extended Service Set):                                           │
│  Multiple APs with same SSID                                          │
│                                                                         │
│        BSS 1                      BSS 2                               │
│     ┌────────────┐             ┌────────────┐                         │
│     │            │             │            │                         │
│  💻 │    AP1     │─── WIRED ───│    AP2     │ 💻                      │
│     │  (same    │   NETWORK   │   (same    │                         │
│     │   SSID)   │             │    SSID)   │                         │
│     └────────────┘             └────────────┘                         │
│            │                         │                                 │
│         overlap                                                        │
│            │                                                           │
│     💻 ← can roam between APs seamlessly                              │
│                                                                         │
│  ROAMING:                                                              │
│  Client moves from AP1 to AP2 without disconnection                  │
│  Overlap area needed (10-15% recommended)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Wireless Communication

### 5.1 CSMA/CA

```
CSMA/CA - CARRIER SENSE MULTIPLE ACCESS / COLLISION AVOIDANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY NOT CSMA/CD (Ethernet)?                                          │
│  • Wireless cannot detect collisions while transmitting               │
│  • Hidden node problem                                                │
│  → Use COLLISION AVOIDANCE instead of detection                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CSMA/CA PROCESS:                                                      │
│                                                                         │
│  1. LISTEN (Carrier Sense)                                            │
│     Check if medium is free                                           │
│                                                                         │
│  2. WAIT (if busy)                                                     │
│     DIFS (DCF Interframe Space) + random backoff                     │
│                                                                         │
│  3. TRANSMIT (if free)                                                 │
│     Send frame                                                         │
│                                                                         │
│  4. RECEIVE ACK                                                        │
│     Wait for acknowledgment                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RTS/CTS (Request To Send / Clear To Send):                           │
│  Solves HIDDEN NODE problem                                           │
│                                                                         │
│  HIDDEN NODE:                                                          │
│                                                                         │
│     A ·  ·  ·  · AP ·  ·  ·  · B                                      │
│       ↑────────────↑────────────↑                                     │
│       │     Both hear AP        │                                     │
│       │                         │                                     │
│       └── A & B cannot hear each other ──┘                            │
│       Both might transmit simultaneously = collision                  │
│                                                                         │
│  RTS/CTS SOLUTION:                                                     │
│                                                                         │
│     A                    AP                    B                       │
│     │                     │                    │                       │
│     │──── RTS ───────────►│                    │                       │
│     │                     │──── CTS ──────────►│ (B hears CTS,        │
│     │◄─── CTS ────────────│                    │  waits)              │
│     │                     │                    │                       │
│     │════ DATA ══════════►│                    │                       │
│     │                     │                    │                       │
│     │◄─── ACK ────────────│                    │                       │
│                                                                         │
│  RTS/CTS overhead: Only use for large frames                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 WiFi Frame Format

```
802.11 FRAME FORMAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MAC FRAME FORMAT:                                                     │
│                                                                         │
│  ┌───────┬───────┬────────┬────────┬────────┬────────┬──────┬───────┐ │
│  │Frame  │Duration│Address │Address │Address │Seq     │Address│Frame │ │
│  │Control│/ID     │1       │2       │3       │Control │4      │Body  │ │
│  │2 bytes│2 bytes │6 bytes │6 bytes │6 bytes │2 bytes │6 bytes│0-2312│ │
│  └───────┴───────┴────────┴────────┴────────┴────────┴──────┴───────┘ │
│                                                                         │
│  FCS (Frame Check Sequence): 4 bytes at end                           │
│                                                                         │
│  ADDRESS FIELDS (why 4?):                                              │
│  • Address 1: Receiver (immediate)                                    │
│  • Address 2: Transmitter (immediate)                                 │
│  • Address 3: BSSID or Destination                                    │
│  • Address 4: Used in WDS (bridge mode)                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FRAME TYPES:                                                          │
│                                                                         │
│  MANAGEMENT FRAMES (Type 00):                                          │
│  • Beacon: AP announces presence (every ~100ms)                       │
│  • Probe Request/Response: Client scanning                            │
│  • Authentication: Verify identity                                    │
│  • Association Request/Response: Join network                         │
│  • Deauthentication: Disconnect                                       │
│  • Disassociation: Leave network                                      │
│                                                                         │
│  CONTROL FRAMES (Type 01):                                             │
│  • RTS/CTS: Request/Clear to Send                                     │
│  • ACK: Acknowledgment                                                │
│  • Block ACK: Multiple acknowledgments                                │
│                                                                         │
│  DATA FRAMES (Type 10):                                                │
│  • Data: Actual user data                                             │
│  • QoS Data: Quality of Service tagged                                │
│  • Null: Power management                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Association Process

```
WIFI CONNECTION PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CLIENT                                              ACCESS POINT       │
│                                                                         │
│  PHASE 1: DISCOVERY                                                    │
│  ──────────────────                                                    │
│     │                                                   │              │
│     │◄─────────── Beacon (SSID, capabilities) ─────────│              │
│     │             (Every ~100ms broadcast)              │              │
│     │                                                   │              │
│     │── Probe Request (looking for SSID) ─────────────►│              │
│     │◄─ Probe Response ────────────────────────────────│              │
│                                                                         │
│  PHASE 2: AUTHENTICATION (Open System or WPA)                          │
│  ────────────────────────────────────────────                          │
│     │                                                   │              │
│     │── Authentication Request ───────────────────────►│              │
│     │◄─ Authentication Response ───────────────────────│              │
│                                                                         │
│  PHASE 3: ASSOCIATION                                                  │
│  ────────────────────                                                  │
│     │                                                   │              │
│     │── Association Request (capabilities) ───────────►│              │
│     │   (Supported rates, SSID, etc.)                  │              │
│     │                                                   │              │
│     │◄─ Association Response (AID) ────────────────────│              │
│     │   (Association ID assigned)                      │              │
│                                                                         │
│  PHASE 4: WPA/WPA2 KEY EXCHANGE (4-Way Handshake)                     │
│  ───────────────────────────────────────────────                       │
│     │                                                   │              │
│     │◄─ EAPOL Message 1 (ANonce) ──────────────────────│              │
│     │                                                   │              │
│     │── EAPOL Message 2 (SNonce, MIC) ────────────────►│              │
│     │                                                   │              │
│     │◄─ EAPOL Message 3 (GTK, MIC) ────────────────────│              │
│     │                                                   │              │
│     │── EAPOL Message 4 (Confirm) ────────────────────►│              │
│     │                                                   │              │
│     │═══════════ ENCRYPTED DATA ══════════════════════►│              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PTK (Pairwise Transient Key):                                        │
│  • Unique between client and AP                                      │
│  • Derived from: PMK + ANonce + SNonce + MAC addresses               │
│                                                                         │
│  GTK (Group Temporal Key):                                             │
│  • Shared among all clients                                          │
│  • For broadcast/multicast                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Enterprise WLAN Design

```
ENTERPRISE WLAN DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CENTRALIZED ARCHITECTURE:                                             │
│                                                                         │
│                    ┌─────────────────────┐                             │
│                    │  Wireless LAN       │                             │
│                    │  Controller (WLC)   │                             │
│                    └──────────┬──────────┘                             │
│                               │                                        │
│            ┌──────────────────┼──────────────────┐                    │
│            │                  │                  │                     │
│       ┌────▼────┐        ┌────▼────┐        ┌────▼────┐               │
│       │ Switch  │        │ Switch  │        │ Switch  │               │
│       └────┬────┘        └────┬────┘        └────┬────┘               │
│            │                  │                  │                     │
│       ┌────▼────┐        ┌────▼────┐        ┌────▼────┐               │
│       │   LAP   │        │   LAP   │        │   LAP   │               │
│       │(Lightweight     │(Lightweight     │(Lightweight               │
│       │   AP)   │        │   AP)   │        │   AP)   │               │
│       └─────────┘        └─────────┘        └─────────┘               │
│                                                                         │
│  LAP (Lightweight AP):                                                 │
│  • "Thin" AP, minimal intelligence                                    │
│  • Configuration from WLC                                             │
│  • CAPWAP tunnel to WLC                                              │
│                                                                         │
│  WLC (Wireless LAN Controller):                                        │
│  • Central management                                                 │
│  • Security policies                                                  │
│  • Roaming coordination                                               │
│  • RF management                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AP PLACEMENT GUIDELINES:                                              │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Floor Plan                                                      │ │
│  │                                                                   │ │
│  │    ┌─────────────────┬─────────────────┬─────────────────┐      │ │
│  │    │                 │                 │                 │      │ │
│  │    │      📡        │       📡        │        📡       │      │ │
│  │    │     AP1        │      AP2        │       AP3       │      │ │
│  │    │   (Ch 1)      │     (Ch 6)      │     (Ch 11)     │      │ │
│  │    │      ·  ·  ·  ·│·  ·  ·  ·  ·  ·│·  ·  ·          │      │ │
│  │    │                 │ overlap 10-15% │                 │      │ │
│  │    └─────────────────┴─────────────────┴─────────────────┘      │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  • Use non-overlapping channels                                       │
│  • 10-15% cell overlap for seamless roaming                          │
│  • Consider wall attenuation                                          │
│  • Site survey recommended                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAPACITY PLANNING:                                                    │
│                                                                         │
│  • Typical: 20-30 clients per AP (depends on usage)                   │
│  • High density: More APs, lower power                                │
│  • Consider: Throughput per user, application requirements           │
│  • Rule of thumb: 1 AP per 1000 sq ft (office)                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Troubleshooting Wireless

```
WIRELESS TROUBLESHOOTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMMON ISSUES & SOLUTIONS:                                            │
│                                                                         │
│  1. NO CONNECTION                                                      │
│     □ Is WiFi enabled on device?                                      │
│     □ Is AP powered on and broadcasting?                              │
│     □ Correct SSID and password?                                      │
│     □ Is client within range?                                         │
│     □ MAC filtering blocking client?                                  │
│                                                                         │
│  2. SLOW SPEED                                                         │
│     □ Channel interference (check nearby APs)                         │
│     □ Too many clients on AP                                          │
│     □ Distance from AP                                                │
│     □ Physical obstructions                                           │
│     □ Legacy devices (b/g slowing n/ac)                              │
│     □ Background bandwidth usage                                      │
│                                                                         │
│  3. INTERMITTENT DISCONNECTION                                         │
│     □ Interference (microwave, Bluetooth)                             │
│     □ AP overloaded                                                   │
│     □ Roaming issues between APs                                      │
│     □ Power saving mode                                               │
│     □ Driver issues                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIAGNOSTIC TOOLS:                                                     │
│                                                                         │
│  WINDOWS:                                                              │
│  netsh wlan show interfaces     - Current connection info             │
│  netsh wlan show networks       - Available networks                  │
│  netsh wlan show drivers        - Driver capabilities                 │
│                                                                         │
│  LINUX:                                                                │
│  iwconfig                       - Wireless interface info             │
│  iwlist scan                    - Scan networks                       │
│  wavemon                        - Visual monitoring                   │
│                                                                         │
│  GENERAL:                                                              │
│  WiFi Analyzer app              - Channel overlap                     │
│  Wireshark (monitor mode)       - Packet analysis                    │
│  Site survey tools              - Heatmap coverage                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SIGNAL STRENGTH:                                                      │
│                                                                         │
│  RSSI (Received Signal Strength Indicator):                           │
│                                                                         │
│  ┌────────────────┬─────────────────────────────────────────────────┐ │
│  │ dBm            │ Quality                                         │ │
│  ├────────────────┼─────────────────────────────────────────────────┤ │
│  │ -30 to -50     │ Excellent (very close to AP)                   │ │
│  │ -50 to -60     │ Good                                           │ │
│  │ -60 to -70     │ Fair (acceptable)                              │ │
│  │ -70 to -80     │ Weak (may have issues)                         │ │
│  │ -80 to -90     │ Very weak (unreliable)                         │ │
│  │ <-90           │ Unusable                                        │ │
│  └────────────────┴─────────────────────────────────────────────────┘ │
│                                                                         │
│  Note: dBm is logarithmic, -60 is 10x stronger than -70               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Site Survey
Lakukan site survey sederhana di kampus/kantor menggunakan WiFi Analyzer. Identifikasi:
- Jumlah AP dan channel yang digunakan
- Area dengan coverage lemah
- Channel interference

### Latihan 2: WiFi Analysis
Analisis spektrum 2.4 GHz dan rekomendasikan channel assignment optimal untuk 3 AP.

### Latihan 3: Troubleshooting
User komplain WiFi lambat di ruang meeting. Jelaskan langkah troubleshooting sistematis.

---

## 10. Ringkasan

```
RINGKASAN WIRELESS NETWORKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WIFI STANDARDS                                                        │
│  • 802.11n (Wi-Fi 4): MIMO, 2.4/5 GHz, 600 Mbps                      │
│  • 802.11ac (Wi-Fi 5): MU-MIMO, 5 GHz only, 6.9 Gbps                 │
│  • 802.11ax (Wi-Fi 6/6E): OFDMA, 2.4/5/6 GHz, 9.6 Gbps              │
│                                                                         │
│  FREQUENCY BANDS                                                       │
│  • 2.4 GHz: Better range, more interference (ch 1,6,11)              │
│  • 5 GHz: More channels, shorter range                               │
│  • 6 GHz: Newest, least congestion                                   │
│                                                                         │
│  WLAN ARCHITECTURE                                                     │
│  • BSS: Single AP + clients                                          │
│  • ESS: Multiple APs, same SSID, seamless roaming                   │
│  • Infrastructure mode (most common) vs Ad-hoc                       │
│                                                                         │
│  WIRELESS ACCESS                                                       │
│  • CSMA/CA: Collision avoidance (not detection)                     │
│  • RTS/CTS: Solve hidden node problem                               │
│                                                                         │
│  CONNECTION PROCESS                                                    │
│  • Discovery → Authentication → Association → 4-way handshake       │
│                                                                         │
│  ENTERPRISE DESIGN                                                     │
│  • WLC + Lightweight APs                                             │
│  • Channel planning, cell overlap 10-15%                             │
│                                                                         │
│  TROUBLESHOOTING                                                       │
│  • Signal strength (RSSI in dBm)                                     │
│  • Channel interference                                               │
│  • Site survey tools                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. IEEE 802.11 Standards
2. Cisco CCNA Wireless Study Guide
3. "802.11 Wireless Networks: The Definitive Guide"
4. Wi-Fi Alliance Specifications
5. CWNP (Certified Wireless Network Professional) Materials
