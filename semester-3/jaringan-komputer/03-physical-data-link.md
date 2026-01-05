# Physical Layer dan Data Link Layer
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** physical layer, data link layer, transmission media, ethernet, MAC address, switching, VLAN, STP

---

## 1. Physical Layer

### 1.1 Fungsi Physical Layer

```
PHYSICAL LAYER OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│  • Transmisi bit stream melalui media fisik                           │
│  • Konversi digital ke sinyal (encoding)                              │
│  • Karakteristik mekanik, elektrik, dan prosedural                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SINYAL TYPES:                                                         │
│                                                                         │
│  ANALOG:                                                               │
│  Gelombang kontinyu (suara, radio)                                    │
│                                                                         │
│      ╱╲    ╱╲    ╱╲    ╱╲    ╱╲                                       │
│  ───╱──╲──╱──╲──╱──╲──╱──╲──╱──╲───► Amplitude, Frequency, Phase      │
│     ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱  ╲  ╱                                       │
│      ╲╱    ╲╱    ╲╱    ╲╱    ╲╱                                        │
│                                                                         │
│  DIGITAL:                                                              │
│  Diskrit (0 dan 1)                                                    │
│                                                                         │
│      ┌──┐  ┌──┐     ┌──┐                                              │
│  ────┘  └──┘  └─────┘  └────                                          │
│    1   0  1   0   0   1  0                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BANDWIDTH vs THROUGHPUT:                                              │
│                                                                         │
│  BANDWIDTH:                                                            │
│  • Kapasitas maksimum teoritis                                        │
│  • Diukur dalam bits per second (bps)                                 │
│  • "Lebar jalan tol"                                                  │
│                                                                         │
│  THROUGHPUT:                                                           │
│  • Kecepatan aktual transfer data                                     │
│  • Biasanya < bandwidth                                               │
│  • Dipengaruhi latency, errors, overhead                              │
│                                                                         │
│  LATENCY:                                                              │
│  • Waktu delay dari source ke destination                             │
│  • Propagation + Transmission + Processing + Queuing                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Transmission Media - Copper

```
COPPER CABLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. COAXIAL CABLE                                                      │
│  ─────────────────                                                     │
│                                                                         │
│  Cross-section:                                                        │
│  ┌────────────────────────────────────────────────┐                   │
│  │    ┌─────────────────────────────────────┐    │ Outer jacket      │
│  │    │    ┌───────────────────────────┐    │    │ Braided shield   │
│  │    │    │    ┌───────────────┐      │    │    │ Insulation       │
│  │    │    │    │   CONDUCTOR   │      │    │    │ Copper core      │
│  │    │    │    └───────────────┘      │    │    │                  │
│  │    │    └───────────────────────────┘    │    │                  │
│  │    └─────────────────────────────────────┘    │                  │
│  └────────────────────────────────────────────────┘                   │
│                                                                         │
│  Types:                                                                │
│  • RG-58: Thin coax (10Base2) - 185m                                 │
│  • RG-8: Thick coax (10Base5) - 500m                                 │
│                                                                         │
│  Use: Cable TV, old Ethernet, broadband                               │
│  Connector: BNC                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. TWISTED PAIR (UTP/STP)                                            │
│  ──────────────────────────                                            │
│                                                                         │
│  Cross-section:                                                        │
│  ┌──────────────────────────────────────────────┐                     │
│  │  ┌────┐  ┌────┐  ┌────┐  ┌────┐              │ Outer jacket      │
│  │  │╱╲╱╲│  │╱╲╱╲│  │╱╲╱╲│  │╱╲╱╲│              │ 4 twisted pairs   │
│  │  └────┘  └────┘  └────┘  └────┘              │                    │
│  └──────────────────────────────────────────────┘                     │
│                                                                         │
│  UTP (Unshielded Twisted Pair):                                       │
│  • Paling umum digunakan                                              │
│  • Murah, mudah instalasi                                             │
│                                                                         │
│  STP (Shielded Twisted Pair):                                         │
│  • Shielding untuk noise protection                                   │
│  • Lebih mahal                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UTP CATEGORIES:                                                       │
│                                                                         │
│  ┌──────────┬──────────────┬──────────────┬────────────────────────┐  │
│  │ Category │ Max Speed    │ Max Length   │ Use Case               │  │
│  ├──────────┼──────────────┼──────────────┼────────────────────────┤  │
│  │ Cat 3    │ 10 Mbps      │ 100m         │ Voice, 10BASE-T       │  │
│  │ Cat 5    │ 100 Mbps     │ 100m         │ Fast Ethernet         │  │
│  │ Cat 5e   │ 1 Gbps       │ 100m         │ Gigabit Ethernet      │  │
│  │ Cat 6    │ 10 Gbps      │ 55m          │ 10 Gigabit (short)    │  │
│  │ Cat 6a   │ 10 Gbps      │ 100m         │ 10 Gigabit            │  │
│  │ Cat 7    │ 10 Gbps      │ 100m         │ Data centers (STP)    │  │
│  │ Cat 8    │ 40 Gbps      │ 30m          │ Data centers          │  │
│  └──────────┴──────────────┴──────────────┴────────────────────────┘  │
│                                                                         │
│  Connector: RJ-45                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WIRING STANDARDS (T568A vs T568B):                                    │
│                                                                         │
│  T568A:                           T568B:                               │
│  Pin 1: White/Green               Pin 1: White/Orange                  │
│  Pin 2: Green                     Pin 2: Orange                        │
│  Pin 3: White/Orange              Pin 3: White/Green                   │
│  Pin 4: Blue                      Pin 4: Blue                          │
│  Pin 5: White/Blue                Pin 5: White/Blue                    │
│  Pin 6: Orange                    Pin 6: Green                         │
│  Pin 7: White/Brown               Pin 7: White/Brown                   │
│  Pin 8: Brown                     Pin 8: Brown                         │
│                                                                         │
│  STRAIGHT-THROUGH: Sama di kedua ujung (A-A atau B-B)                 │
│  • PC to Switch, Router to Switch                                     │
│                                                                         │
│  CROSSOVER: Berbeda di kedua ujung (A-B)                              │
│  • PC to PC, Switch to Switch (older devices)                         │
│                                                                         │
│  Note: Modern devices support Auto-MDIX                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Transmission Media - Fiber Optic

```
FIBER OPTIC CABLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP KERJA: Total Internal Reflection                              │
│  Cahaya dipantulkan di dalam core                                     │
│                                                                         │
│  Cross-section:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │    ┌─────────────────────────────────────────────────────┐     │   │
│  │    │     ┌─────────────────────────────────────────┐     │     │   │
│  │    │     │              CORE (glass)               │     │     │   │
│  │    │     │         ═══════════════════            │     │     │   │
│  │    │     └─────────────────────────────────────────┘     │     │   │
│  │    │                    CLADDING                         │     │   │
│  │    └─────────────────────────────────────────────────────┘     │   │
│  │                         BUFFER                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            JACKET                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES:                                                                │
│                                                                         │
│  SINGLE-MODE FIBER (SMF):                                              │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │  Core: 8-10 μm (micron)                                        │   │
│  │  ─────────════════════════════════════════════─────────────   │   │
│  │         (Single ray of light)                                  │   │
│  │                                                                 │   │
│  │  • Long distance (up to 100+ km)                               │   │
│  │  • High bandwidth                                               │   │
│  │  • More expensive                                               │   │
│  │  • Uses LASER light source                                     │   │
│  │  • Use: WAN, long-haul, backbone                               │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MULTI-MODE FIBER (MMF):                                               │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │  Core: 50-62.5 μm                                              │   │
│  │  ─────╲═══════════════════════════════════════╱─────────────   │   │
│  │  ─────═══════════════════════════════════════════───────────   │   │
│  │  ─────╱═══════════════════════════════════════╲─────────────   │   │
│  │         (Multiple rays of light)                               │   │
│  │                                                                 │   │
│  │  • Short distance (up to 550m)                                 │   │
│  │  • Lower cost                                                   │   │
│  │  • Uses LED light source                                       │   │
│  │  • Modal dispersion limits distance                            │   │
│  │  • Use: LAN, data center, within buildings                    │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FIBER CONNECTORS:                                                     │
│                                                                         │
│  ┌────────────┬────────────────────────────────────────────────────┐  │
│  │ Connector  │ Description                                        │  │
│  ├────────────┼────────────────────────────────────────────────────┤  │
│  │ SC         │ Square, push-pull, common                         │  │
│  │ LC         │ Small form factor, common in data centers         │  │
│  │ ST         │ Round, bayonet-style, older                       │  │
│  │ FC         │ Threaded, laboratory/high-vibration               │  │
│  │ MT-RJ      │ Small, dual fiber                                 │  │
│  └────────────┴────────────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADVANTAGES OF FIBER:                 DISADVANTAGES:                  │
│  ✓ Very high bandwidth               ✗ More expensive                │
│  ✓ Long distances                    ✗ Fragile                       │
│  ✓ No EMI                            ✗ Harder to install             │
│  ✓ Difficult to tap (secure)        ✗ Special tools needed          │
│  ✓ Lightweight                       ✗ Cannot carry power            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.4 Wireless Media

```
WIRELESS TRANSMISSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RADIO FREQUENCIES:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Frequency     │ Standard    │ Speed      │ Range              │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  2.4 GHz       │ 802.11b/g/n │ Up to 600  │ Longer (walls)    │   │
│  │                │             │ Mbps       │ More interference  │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  5 GHz         │ 802.11a/n/ac│ Up to 3.5  │ Shorter           │   │
│  │                │             │ Gbps       │ Less interference  │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  6 GHz         │ 802.11ax    │ Up to 9.6  │ Shortest          │   │
│  │                │ (Wi-Fi 6E)  │ Gbps       │ New spectrum       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WI-FI STANDARDS (802.11):                                             │
│                                                                         │
│  ┌──────────────┬──────────┬──────────┬─────────────────────────────┐ │
│  │ Standard     │ Market   │ Max Speed│ Notes                       │ │
│  │              │ Name     │          │                             │ │
│  ├──────────────┼──────────┼──────────┼─────────────────────────────┤ │
│  │ 802.11b      │ -        │ 11 Mbps  │ 1999, 2.4 GHz              │ │
│  │ 802.11a      │ -        │ 54 Mbps  │ 1999, 5 GHz                │ │
│  │ 802.11g      │ -        │ 54 Mbps  │ 2003, 2.4 GHz              │ │
│  │ 802.11n      │ Wi-Fi 4  │ 600 Mbps │ 2009, MIMO                 │ │
│  │ 802.11ac     │ Wi-Fi 5  │ 3.5 Gbps │ 2014, 5 GHz only          │ │
│  │ 802.11ax     │ Wi-Fi 6  │ 9.6 Gbps │ 2019, OFDMA               │ │
│  │ 802.11ax     │ Wi-Fi 6E │ 9.6 Gbps │ 2021, + 6 GHz             │ │
│  └──────────────┴──────────┴──────────┴─────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WIRELESS SECURITY:                                                    │
│                                                                         │
│  WEP (Wired Equivalent Privacy)                                       │
│  • ❌ BROKEN - Do not use                                             │
│  • RC4 encryption, easily cracked                                     │
│                                                                         │
│  WPA (Wi-Fi Protected Access)                                         │
│  • TKIP encryption                                                    │
│  • Better than WEP, but superseded                                    │
│                                                                         │
│  WPA2                                                                  │
│  • ✓ AES encryption                                                   │
│  • Current standard for most networks                                 │
│                                                                         │
│  WPA3                                                                  │
│  • ✓✓ Latest, strongest                                               │
│  • SAE (Simultaneous Authentication of Equals)                       │
│  • Forward secrecy                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Link Layer

### 2.1 Ethernet Standards

```
ETHERNET STANDARDS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ETHERNET EVOLUTION (IEEE 802.3):                                      │
│                                                                         │
│  ┌─────────────────┬──────────┬───────────────┬──────────────────────┐ │
│  │ Standard        │ Speed    │ Cable         │ Max Distance        │ │
│  ├─────────────────┼──────────┼───────────────┼──────────────────────┤ │
│  │ 10BASE-T        │ 10 Mbps  │ Cat 3 UTP     │ 100m                │ │
│  │ 100BASE-TX      │ 100 Mbps │ Cat 5 UTP     │ 100m                │ │
│  │ 1000BASE-T      │ 1 Gbps   │ Cat 5e UTP    │ 100m                │ │
│  │ 10GBASE-T       │ 10 Gbps  │ Cat 6a UTP    │ 100m                │ │
│  ├─────────────────┼──────────┼───────────────┼──────────────────────┤ │
│  │ 1000BASE-SX     │ 1 Gbps   │ MMF           │ 550m                │ │
│  │ 1000BASE-LX     │ 1 Gbps   │ SMF           │ 5km                 │ │
│  │ 10GBASE-SR      │ 10 Gbps  │ MMF           │ 400m                │ │
│  │ 10GBASE-LR      │ 10 Gbps  │ SMF           │ 10km                │ │
│  │ 100GBASE-SR     │ 100 Gbps │ MMF           │ 100m                │ │
│  └─────────────────┴──────────┴───────────────┴──────────────────────┘ │
│                                                                         │
│  NAMING CONVENTION:                                                    │
│  10BASE-T                                                              │
│  ││    │                                                               │
│  ││    └── Media type (T=Twisted pair, F=Fiber, S=Short, L=Long)      │
│  │└─────── BASE = Baseband signaling                                  │
│  └──────── Speed (10 Mbps)                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ETHERNET FRAME (IEEE 802.3):                                          │
│                                                                         │
│  ┌────────┬────────┬────────┬──────┬───────────────────────┬─────┐    │
│  │Preamble│  SFD   │  Dest  │Source│  Type/   │   DATA    │ FCS │    │
│  │ 7 B    │  1 B   │  MAC   │ MAC  │  Length  │  46-1500B │ 4 B │    │
│  │        │        │  6 B   │ 6 B  │   2 B    │           │     │    │
│  └────────┴────────┴────────┴──────┴──────────┴───────────┴─────┘    │
│                                                                         │
│  PREAMBLE: 10101010... (7 bytes) - Synchronization                    │
│  SFD: Start Frame Delimiter - 10101011                                │
│  DEST MAC: Destination MAC address                                    │
│  SOURCE MAC: Source MAC address                                       │
│  TYPE/LENGTH: EtherType (0x0800=IPv4, 0x0806=ARP)                    │
│  DATA: Payload (min 46 bytes, padded if necessary)                   │
│  FCS: Frame Check Sequence (CRC-32)                                  │
│                                                                         │
│  Min frame: 64 bytes                                                  │
│  Max frame: 1518 bytes (1522 with VLAN tag)                          │
│  Jumbo frame: up to 9000 bytes                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 MAC Addressing

```
MAC ADDRESSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MAC ADDRESS FORMAT:                                                   │
│                                                                         │
│  48-bit (6 bytes) address                                              │
│                                                                         │
│  AA : BB : CC : DD : EE : FF                                          │
│  └────────────┘   └────────────┘                                       │
│      OUI             Device ID                                         │
│   (Vendor)          (Unique)                                           │
│                                                                         │
│  OUI = Organizationally Unique Identifier                             │
│  Assigned by IEEE to vendors                                          │
│                                                                         │
│  Examples:                                                             │
│  00:00:0C:xx:xx:xx = Cisco                                            │
│  00:1A:2B:xx:xx:xx = Apple                                            │
│  00:50:56:xx:xx:xx = VMware                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SPECIAL MAC ADDRESSES:                                                │
│                                                                         │
│  FF:FF:FF:FF:FF:FF        Broadcast (sent to all)                     │
│  01:00:5E:xx:xx:xx        IPv4 Multicast                              │
│  33:33:xx:xx:xx:xx        IPv6 Multicast                              │
│  01:80:C2:00:00:00        STP (Spanning Tree)                         │
│  01:00:0C:CC:CC:CC        CDP (Cisco Discovery Protocol)              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNICAST vs BROADCAST vs MULTICAST:                                    │
│                                                                         │
│  UNICAST (One-to-One):                                                 │
│       ┌───┐                                                            │
│       │ A │────────────►┌───┐                                         │
│       └───┘             │ B │                                         │
│                         └───┘                                         │
│                                                                         │
│  BROADCAST (One-to-All):                                               │
│       ┌───┐             ┌───┐                                         │
│       │ A │────┬───────►│ B │                                         │
│       └───┘    │        └───┘                                         │
│                │        ┌───┐                                         │
│                ├───────►│ C │                                         │
│                │        └───┘                                         │
│                │        ┌───┐                                         │
│                └───────►│ D │                                         │
│                         └───┘                                         │
│                                                                         │
│  MULTICAST (One-to-Some):                                              │
│       ┌───┐             ┌───┐                                         │
│       │ A │────┬───────►│ B │ (subscribed)                            │
│       └───┘    │        └───┘                                         │
│                │        ┌───┐                                         │
│                │    X   │ C │ (not subscribed)                        │
│                │        └───┘                                         │
│                │        ┌───┐                                         │
│                └───────►│ D │ (subscribed)                            │
│                         └───┘                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Switch Operation

```
SWITCH OPERATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SWITCH FUNCTIONS:                                                     │
│  • Learn MAC addresses                                                 │
│  • Forward/filter frames                                               │
│  • Prevent loops (STP)                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MAC ADDRESS TABLE (CAM Table):                                        │
│                                                                         │
│  ┌────────────────────┬──────┬─────────────┐                          │
│  │ MAC Address        │ Port │ VLAN        │                          │
│  ├────────────────────┼──────┼─────────────┤                          │
│  │ AA:BB:CC:DD:EE:01  │ Fa0/1│ 10          │                          │
│  │ AA:BB:CC:DD:EE:02  │ Fa0/2│ 10          │                          │
│  │ AA:BB:CC:DD:EE:03  │ Fa0/3│ 20          │                          │
│  │ AA:BB:CC:DD:EE:04  │ Fa0/4│ 20          │                          │
│  └────────────────────┴──────┴─────────────┘                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SWITCH LEARNING PROCESS:                                              │
│                                                                         │
│  1. LEARN                                                              │
│     Frame arrives → Read SOURCE MAC                                   │
│     Add MAC + ingress port to table                                   │
│                                                                         │
│  2. FORWARD/FILTER                                                     │
│     Read DESTINATION MAC                                               │
│     • Known: Forward to specific port                                 │
│     • Unknown: Flood to all ports (except source)                    │
│     • Same port: Filter (drop)                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE:                                                              │
│                                                                         │
│     PC-A (AA:11)        SWITCH         PC-B (BB:22)                   │
│        │                  │                  │                         │
│        │  ┌───────────────┴───────────────┐  │                         │
│        └──┤ Port 1           Port 2       ├──┘                         │
│           └───────────────────────────────┘                            │
│                                                                         │
│  Step 1: PC-A sends frame to PC-B                                     │
│          Switch learns: AA:11 is on Port 1                            │
│          BB:22 unknown → Flood                                        │
│                                                                         │
│  Step 2: PC-B replies to PC-A                                         │
│          Switch learns: BB:22 is on Port 2                            │
│          AA:11 known → Forward to Port 1 only                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SWITCHING METHODS:                                                    │
│                                                                         │
│  STORE-AND-FORWARD:                                                    │
│  • Receive entire frame                                               │
│  • Check FCS (error check)                                            │
│  • Then forward                                                       │
│  • Higher latency, no error propagation                               │
│                                                                         │
│  CUT-THROUGH:                                                          │
│  • Forward after reading dest MAC (first 6 bytes)                    │
│  • Lower latency                                                      │
│  • May forward bad frames                                             │
│                                                                         │
│  FRAGMENT-FREE:                                                        │
│  • Forward after first 64 bytes                                       │
│  • Compromise between both                                            │
│  • Catches runt frames                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.4 VLANs

```
VIRTUAL LANs (VLANs)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Logical segmentation of a switch into multiple broadcast domains     │
│  "Switch dalam switch"                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WITHOUT VLAN:                         WITH VLAN:                      │
│                                                                         │
│  All same broadcast domain         Separate broadcast domains          │
│                                                                         │
│   💻  💻  💻  💻                    💻  💻 │ 💻  💻                     │
│    │   │   │   │                    │   │ │  │   │                     │
│  ┌─┴───┴───┴───┴─┐                ┌─┴───┴─┼──┴───┴─┐                   │
│  │    SWITCH     │                │ VLAN10│ VLAN20 │                   │
│  │  (1 domain)   │                │       │        │                   │
│  └───────────────┘                └───────┴────────┘                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BENEFITS:                                                             │
│  • Security: Separate sensitive traffic                               │
│  • Performance: Reduce broadcast traffic                              │
│  • Flexibility: Logical grouping regardless of location               │
│  • Cost: Use one switch instead of multiple                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VLAN TYPES:                                                           │
│                                                                         │
│  DATA VLAN: Normal user traffic                                       │
│  VOICE VLAN: VoIP traffic (separate for QoS)                         │
│  MANAGEMENT VLAN: Switch management traffic                           │
│  NATIVE VLAN: Untagged traffic on trunk                              │
│  DEFAULT VLAN: VLAN 1 (avoid using)                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PORT TYPES:                                                           │
│                                                                         │
│  ACCESS PORT:                                                          │
│  • Belongs to single VLAN                                             │
│  • Connects to end devices                                            │
│  • Untagged traffic                                                   │
│                                                                         │
│  TRUNK PORT:                                                           │
│  • Carries multiple VLANs                                             │
│  • Connects switches                                                   │
│  • Tagged traffic (802.1Q)                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  802.1Q VLAN TAGGING:                                                  │
│                                                                         │
│  Normal frame:                                                         │
│  ┌──────┬──────┬──────┬──────────────────┬─────┐                      │
│  │ Dest │ Src  │ Type │      DATA        │ FCS │                      │
│  │ MAC  │ MAC  │      │                  │     │                      │
│  └──────┴──────┴──────┴──────────────────┴─────┘                      │
│                                                                         │
│  Tagged frame (802.1Q):                                                │
│  ┌──────┬──────┬──────────┬──────┬──────────────────┬─────┐           │
│  │ Dest │ Src  │ 802.1Q   │ Type │      DATA        │ FCS │           │
│  │ MAC  │ MAC  │ Tag (4B) │      │                  │     │           │
│  └──────┴──────┴──────────┴──────┴──────────────────┴─────┘           │
│                      │                                                 │
│                      ▼                                                 │
│          ┌────────────────────────┐                                   │
│          │ TPID    │ PCP │CFI│VID│                                    │
│          │ 0x8100  │ 3b  │1b │12b│                                    │
│          └────────────────────────┘                                   │
│          VID = VLAN ID (1-4094)                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.5 Spanning Tree Protocol

```
SPANNING TREE PROTOCOL (STP - 802.1D)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PURPOSE: Prevent Layer 2 loops in redundant topologies               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROBLEM: Switching loops                                              │
│                                                                         │
│       ┌────────┐                ┌────────┐                            │
│       │Switch A│◄══════════════►│Switch B│                            │
│       └───┬────┘                └────┬───┘                            │
│           │                          │                                 │
│           │      ┌────────┐          │                                 │
│           └═════►│Switch C│◄═════════┘                                 │
│                  └────────┘                                            │
│                                                                         │
│  EFFECTS OF LOOP:                                                      │
│  • Broadcast storm (exponential multiplication)                       │
│  • MAC table instability                                              │
│  • Network unusable                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STP SOLUTION:                                                         │
│  Block redundant paths, keep one active path                          │
│  Re-enable if active path fails                                       │
│                                                                         │
│       ┌────────┐                ┌────────┐                            │
│       │Switch A│◄──────────────►│Switch B│                            │
│       │ (Root) │                └────┬───┘                            │
│       └───┬────┘                     │                                 │
│           │                          │                                 │
│           │      ┌────────┐     ╳    │ (Blocked)                      │
│           └═════►│Switch C│◄═════════┘                                 │
│                  └────────┘                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STP CONCEPTS:                                                         │
│                                                                         │
│  ROOT BRIDGE:                                                          │
│  • Central point of STP topology                                      │
│  • Elected based on lowest Bridge ID                                  │
│  • Bridge ID = Priority (32768 default) + MAC address                │
│                                                                         │
│  PORT ROLES:                                                           │
│  • ROOT PORT: Best path to root (one per non-root switch)            │
│  • DESIGNATED PORT: Best port for segment (forwarding)               │
│  • BLOCKED PORT: Redundant (not forwarding)                          │
│                                                                         │
│  PORT STATES:                                                          │
│  • BLOCKING: Not forwarding, learning MAC                             │
│  • LISTENING: Processing BPDUs                                        │
│  • LEARNING: Building MAC table                                       │
│  • FORWARDING: Normal operation                                       │
│  • DISABLED: Administratively down                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RAPID STP (RSTP - 802.1w):                                           │
│                                                                         │
│  • Faster convergence (seconds vs 30-50 sec)                         │
│  • Backward compatible with STP                                       │
│  • Port states: Discarding, Learning, Forwarding                     │
│  • Now standard (supersedes 802.1D)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Latihan

### Latihan 1: Cable Selection
Tentukan jenis kabel yang tepat untuk:
a) Kantor kecil (20 PC, 100m terjauh)
b) Antar gedung (500m)
c) Data center (10 Gbps, 30m)

### Latihan 2: VLAN Design
Desain VLAN untuk perusahaan dengan 3 departemen (IT, Finance, HR). Gambarkan diagram dan tentukan port assignment.

### Latihan 3: STP Analysis
Dengan 3 switch terhubung segitiga, tentukan root bridge, root ports, dan designated/blocked ports jika prioritas sama dan MAC terendah ada di Switch A.

---

## 4. Ringkasan

```
RINGKASAN PHYSICAL DAN DATA LINK LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PHYSICAL LAYER                                                        │
│  • Copper: Coax, UTP (Cat 5e/6/6a), STP                              │
│  • Fiber: SMF (long distance), MMF (short)                            │
│  • Wireless: 2.4/5/6 GHz, 802.11 standards                           │
│  • Connectors: RJ-45, SC, LC, ST                                      │
│                                                                         │
│  DATA LINK LAYER                                                       │
│  • MAC addressing: 48-bit, OUI + Device ID                            │
│  • Ethernet frame: Preamble, MAC, Type, Data, FCS                    │
│  • Switch: Learn, forward/filter based on MAC table                  │
│                                                                         │
│  VLAN                                                                  │
│  • Logical broadcast domain separation                                │
│  • Access ports (single VLAN), Trunk ports (multiple)                │
│  • 802.1Q tagging for trunk                                          │
│                                                                         │
│  STP                                                                   │
│  • Prevents Layer 2 loops                                             │
│  • Root bridge selection                                              │
│  • Blocks redundant paths                                             │
│  • RSTP for faster convergence                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. IEEE 802.3 (Ethernet) Standards
2. IEEE 802.11 (Wireless) Standards
3. IEEE 802.1Q (VLAN), 802.1D/w (STP)
4. Cisco CCNA Study Guide
5. TIA/EIA 568 Cabling Standards
