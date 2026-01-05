# Network Layer
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** IP addressing, subnetting, CIDR, routing, router, ICMP, NAT, IPv6

---

## 1. Fungsi Network Layer

```
NETWORK LAYER OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI UTAMA:                                                         │
│  • Logical addressing (IP addresses)                                  │
│  • Routing (path determination)                                       │
│  • Packet forwarding                                                  │
│  • Fragmentation dan reassembly                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NETWORK LAYER vs DATA LINK LAYER:                                     │
│                                                                         │
│  DATA LINK (Layer 2):         NETWORK (Layer 3):                      │
│  • MAC address                • IP address                            │
│  • Same network               • Across networks                       │
│  • Switch                     • Router                                │
│  • Frame                      • Packet                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROUTING vs SWITCHING:                                                 │
│                                                                         │
│            LAN A                           LAN B                       │
│       192.168.1.0/24                   192.168.2.0/24                 │
│                                                                         │
│   💻────────┐                              ┌────────💻                 │
│  .10       │                              │       .20                 │
│            ▼                              ▼                            │
│      ┌──────────┐    ┌──────────┐   ┌──────────┐                      │
│      │ SWITCH   │────│  ROUTER  │───│ SWITCH   │                      │
│      └──────────┘    └──────────┘   └──────────┘                      │
│      L2: Same LAN    L3: Between    L2: Same LAN                      │
│                      Networks                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. IPv4 Addressing

### 2.1 IPv4 Address Format

```
IPv4 ADDRESS STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT: 32-bit address                                                │
│                                                                         │
│  BINARY:                                                               │
│  11000000.10101000.00000001.00001010                                  │
│  └──8 bits──┘└──8 bits──┘└──8 bits──┘└──8 bits──┘                    │
│                                                                         │
│  DECIMAL (Dotted notation):                                           │
│  192.168.1.10                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BINARY TO DECIMAL CONVERSION:                                         │
│                                                                         │
│  Position:  128  64  32  16   8   4   2   1                           │
│              ↓   ↓   ↓   ↓   ↓   ↓   ↓   ↓                            │
│  Binary:     1   1   0   0   0   0   0   0  = 192                     │
│            128 +64 + 0 + 0 + 0 + 0 + 0 + 0                            │
│                                                                         │
│  Binary:     1   0   1   0   1   0   0   0  = 168                     │
│            128 + 0 +32 + 0 + 8 + 0 + 0 + 0                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NETWORK PORTION vs HOST PORTION:                                      │
│                                                                         │
│  IP Address:    192.168.1.10                                          │
│  Subnet Mask:   255.255.255.0                                          │
│                                                                         │
│  Binary:                                                               │
│  IP:    11000000.10101000.00000001.00001010                           │
│  Mask:  11111111.11111111.11111111.00000000                           │
│         └─────── NETWORK ─────────┘└─ HOST ─┘                          │
│                                                                         │
│  AND Operation:                                                        │
│  Network:  192.168.1.0 (host bits = 0)                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SUBNET MASK VALUES:                                                   │
│                                                                         │
│  ┌──────────────┬───────────────┬────────────────┐                    │
│  │ Decimal      │ Binary        │ CIDR           │                    │
│  ├──────────────┼───────────────┼────────────────┤                    │
│  │ 255          │ 11111111      │ /8 per octet   │                    │
│  │ 254          │ 11111110      │ -              │                    │
│  │ 252          │ 11111100      │ -              │                    │
│  │ 248          │ 11111000      │ -              │                    │
│  │ 240          │ 11110000      │ -              │                    │
│  │ 224          │ 11100000      │ -              │                    │
│  │ 192          │ 11000000      │ -              │                    │
│  │ 128          │ 10000000      │ -              │                    │
│  │ 0            │ 00000000      │ 0 bits         │                    │
│  └──────────────┴───────────────┴────────────────┘                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 IP Address Classes

```
IP ADDRESS CLASSES (Classful)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CLASS A:                                                               │
│  ─────────                                                             │
│  First bit: 0                                                          │
│  Range: 1.0.0.0 - 126.255.255.255                                     │
│  Default mask: 255.0.0.0 (/8)                                         │
│  Networks: 126                                                         │
│  Hosts per network: 16,777,214                                        │
│                                                                         │
│  ┌───────────┬─────────────────────────────────────────────┐          │
│  │  NETWORK  │              HOST                           │          │
│  │   8 bits  │             24 bits                         │          │
│  └───────────┴─────────────────────────────────────────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CLASS B:                                                               │
│  ─────────                                                             │
│  First bits: 10                                                        │
│  Range: 128.0.0.0 - 191.255.255.255                                   │
│  Default mask: 255.255.0.0 (/16)                                      │
│  Networks: 16,384                                                      │
│  Hosts per network: 65,534                                            │
│                                                                         │
│  ┌───────────────────────┬─────────────────────────────────┐          │
│  │       NETWORK         │            HOST                 │          │
│  │       16 bits         │           16 bits               │          │
│  └───────────────────────┴─────────────────────────────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CLASS C:                                                               │
│  ─────────                                                             │
│  First bits: 110                                                       │
│  Range: 192.0.0.0 - 223.255.255.255                                   │
│  Default mask: 255.255.255.0 (/24)                                    │
│  Networks: 2,097,152                                                   │
│  Hosts per network: 254                                                │
│                                                                         │
│  ┌───────────────────────────────────────┬─────────────────┐          │
│  │              NETWORK                  │      HOST       │          │
│  │              24 bits                  │     8 bits      │          │
│  └───────────────────────────────────────┴─────────────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CLASS D: 224.0.0.0 - 239.255.255.255 (Multicast)                     │
│  CLASS E: 240.0.0.0 - 255.255.255.255 (Reserved/Experimental)         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRIVATE IP RANGES (RFC 1918):                                         │
│                                                                         │
│  Class A: 10.0.0.0    - 10.255.255.255   (10.0.0.0/8)                 │
│  Class B: 172.16.0.0  - 172.31.255.255   (172.16.0.0/12)              │
│  Class C: 192.168.0.0 - 192.168.255.255  (192.168.0.0/16)             │
│                                                                         │
│  SPECIAL ADDRESSES:                                                    │
│  127.0.0.0/8      Loopback (localhost)                                │
│  169.254.0.0/16   Link-local (APIPA)                                  │
│  0.0.0.0          This network / Default route                        │
│  255.255.255.255  Limited broadcast                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Subnetting

```
SUBNETTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI: Membagi network menjadi subnetworks lebih kecil            │
│                                                                         │
│  MENGAPA SUBNETTING?                                                   │
│  • Efisiensi penggunaan IP                                            │
│  • Mengurangi broadcast domain                                        │
│  • Security (segmentasi)                                              │
│  • Manajemen lebih mudah                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Subnet 192.168.1.0/24 menjadi 4 subnet                       │
│                                                                         │
│  Original: /24 (256 addresses)                                        │
│  Need: 4 subnets → borrow 2 bits (2² = 4)                            │
│  Result: /26 (64 addresses per subnet)                                │
│                                                                         │
│  ┌────────────────────────────────────────────┬───────────────────┐   │
│  │            NETWORK                         │  SUBNET │  HOST   │   │
│  │           24 bits                          │  2 bits │ 6 bits  │   │
│  └────────────────────────────────────────────┴───────────────────┘   │
│                                                                         │
│  HASIL SUBNETTING:                                                     │
│                                                                         │
│  ┌─────────┬────────────────────┬──────────────────┬────────────────┐ │
│  │ Subnet  │ Network Address    │ Host Range       │ Broadcast      │ │
│  ├─────────┼────────────────────┼──────────────────┼────────────────┤ │
│  │ 1       │ 192.168.1.0/26     │ .1 - .62         │ 192.168.1.63   │ │
│  │ 2       │ 192.168.1.64/26    │ .65 - .126       │ 192.168.1.127  │ │
│  │ 3       │ 192.168.1.128/26   │ .129 - .190      │ 192.168.1.191  │ │
│  │ 4       │ 192.168.1.192/26   │ .193 - .254      │ 192.168.1.255  │ │
│  └─────────┴────────────────────┴──────────────────┴────────────────┘ │
│                                                                         │
│  Usable hosts per subnet: 2⁶ - 2 = 62                                 │
│  (minus network address and broadcast)                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SUBNETTING FORMULAS:                                                  │
│                                                                         │
│  Number of subnets = 2ⁿ (n = borrowed bits)                           │
│  Hosts per subnet = 2ʰ - 2 (h = host bits)                            │
│  Block size = 256 - subnet mask value                                 │
│                                                                         │
│  EXAMPLE: /26                                                          │
│  Mask: 255.255.255.192                                                 │
│  Block size: 256 - 192 = 64                                           │
│  Subnets: .0, .64, .128, .192                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.4 CIDR

```
CIDR (Classless Inter-Domain Routing)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI: Tidak menggunakan class boundaries                         │
│  Menggunakan prefix notation (/n)                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CIDR NOTATION:                                                        │
│                                                                         │
│  192.168.1.0/24                                                        │
│              └── Prefix length (network bits)                         │
│                                                                         │
│  ┌─────────┬────────────────────┬────────────────────────────────────┐ │
│  │ CIDR    │ Subnet Mask        │ # of Hosts                         │ │
│  ├─────────┼────────────────────┼────────────────────────────────────┤ │
│  │ /32     │ 255.255.255.255    │ 1 (single host)                   │ │
│  │ /31     │ 255.255.255.254    │ 2 (point-to-point)                │ │
│  │ /30     │ 255.255.255.252    │ 2 usable                          │ │
│  │ /29     │ 255.255.255.248    │ 6                                 │ │
│  │ /28     │ 255.255.255.240    │ 14                                │ │
│  │ /27     │ 255.255.255.224    │ 30                                │ │
│  │ /26     │ 255.255.255.192    │ 62                                │ │
│  │ /25     │ 255.255.255.128    │ 126                               │ │
│  │ /24     │ 255.255.255.0      │ 254                               │ │
│  │ /23     │ 255.255.254.0      │ 510                               │ │
│  │ /22     │ 255.255.252.0      │ 1,022                             │ │
│  │ /21     │ 255.255.248.0      │ 2,046                             │ │
│  │ /20     │ 255.255.240.0      │ 4,094                             │ │
│  │ /16     │ 255.255.0.0        │ 65,534                            │ │
│  │ /8      │ 255.0.0.0          │ 16,777,214                        │ │
│  └─────────┴────────────────────┴────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROUTE SUMMARIZATION (Supernetting):                                   │
│                                                                         │
│  Combine multiple networks into one route                             │
│                                                                         │
│  Networks:                                                             │
│  192.168.0.0/24                                                        │
│  192.168.1.0/24                                                        │
│  192.168.2.0/24                                                        │
│  192.168.3.0/24                                                        │
│                                                                         │
│  Summary: 192.168.0.0/22                                               │
│                                                                         │
│  VLSM (Variable Length Subnet Mask):                                   │
│  Different subnet sizes for different needs                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────┐                  │
│  │ Department    │ Hosts Needed │ Subnet           │                  │
│  ├─────────────────────────────────────────────────┤                  │
│  │ Engineering   │ 120          │ 192.168.1.0/25   │ (126 hosts)     │
│  │ Sales         │ 60           │ 192.168.1.128/26 │ (62 hosts)      │
│  │ Marketing     │ 30           │ 192.168.1.192/27 │ (30 hosts)      │
│  │ Management    │ 10           │ 192.168.1.224/28 │ (14 hosts)      │
│  └─────────────────────────────────────────────────┘                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Routing

### 3.1 Routing Concepts

```
ROUTING CONCEPTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI: Proses menentukan jalur terbaik untuk                      │
│  mengirim packet dari source ke destination                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROUTING TABLE:                                                        │
│                                                                         │
│  ┌───────────────────┬──────────────┬───────────┬───────────┬────────┐│
│  │ Destination       │ Next Hop     │ Interface │ Metric    │ Type   ││
│  ├───────────────────┼──────────────┼───────────┼───────────┼────────┤│
│  │ 192.168.1.0/24    │ 0.0.0.0      │ eth0      │ 0         │ C      ││
│  │ 192.168.2.0/24    │ 0.0.0.0      │ eth1      │ 0         │ C      ││
│  │ 10.0.0.0/8        │ 192.168.1.1  │ eth0      │ 10        │ S      ││
│  │ 0.0.0.0/0         │ 192.168.2.1  │ eth1      │ 1         │ S*     ││
│  └───────────────────┴──────────────┴───────────┴───────────┴────────┘│
│                                                                         │
│  TYPE:                                                                 │
│  C = Connected (directly attached)                                    │
│  S = Static (manually configured)                                     │
│  D = Dynamic (learned via routing protocol)                           │
│  * = Default route                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROUTING DECISION PROCESS:                                             │
│                                                                         │
│  1. Receive packet                                                     │
│  2. Check destination IP                                               │
│  3. Lookup in routing table                                           │
│  4. Find longest prefix match                                         │
│  5. Forward to next hop / interface                                   │
│  6. If no match → Drop or use default route                          │
│                                                                         │
│  LONGEST PREFIX MATCH:                                                 │
│                                                                         │
│  Destination: 192.168.1.50                                             │
│                                                                         │
│  Routes:                                                               │
│  • 192.168.0.0/16   → matches (16 bits)                              │
│  • 192.168.1.0/24   → matches (24 bits) ← WINNER                     │
│  • 192.168.1.48/29  → matches (29 bits) ← BETTER IF EXISTS           │
│                                                                         │
│  More specific = longer prefix = higher priority                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Static vs Dynamic Routing

```
STATIC vs DYNAMIC ROUTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STATIC ROUTING                                                        │
│  ──────────────                                                        │
│                                                                         │
│  Manually configured by administrator                                  │
│                                                                         │
│  Cisco command:                                                        │
│  ip route [destination] [mask] [next-hop | interface]                 │
│  ip route 10.0.0.0 255.0.0.0 192.168.1.1                             │
│                                                                         │
│  ADVANTAGES:                     DISADVANTAGES:                        │
│  ✓ No bandwidth for updates     ✗ Manual configuration               │
│  ✓ Predictable                  ✗ No auto-failover                   │
│  ✓ More secure                  ✗ Not scalable                       │
│  ✓ Simple for small networks    ✗ Admin must know topology           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DYNAMIC ROUTING                                                       │
│  ───────────────                                                       │
│                                                                         │
│  Routes learned automatically via routing protocols                    │
│                                                                         │
│  TYPES:                                                                │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │ INTERIOR GATEWAY PROTOCOLS (IGP) - Within AS                  │   │
│  ├────────────────────────────────────────────────────────────────┤   │
│  │ Distance Vector    │ Link State          │ Hybrid             │   │
│  │ • RIP              │ • OSPF              │ • EIGRP (Cisco)    │   │
│  │ • IGRP (legacy)    │ • IS-IS             │                    │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐   │
│  │ EXTERIOR GATEWAY PROTOCOL (EGP) - Between AS                  │   │
│  ├────────────────────────────────────────────────────────────────┤   │
│  │ • BGP (Border Gateway Protocol) - The Internet routing        │   │
│  └────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROUTING METRICS:                                                      │
│                                                                         │
│  • Hop count (RIP)                                                    │
│  • Bandwidth (OSPF, EIGRP)                                            │
│  • Delay (EIGRP)                                                      │
│  • Cost (OSPF)                                                        │
│  • AS path (BGP)                                                      │
│                                                                         │
│  ADMINISTRATIVE DISTANCE:                                              │
│  (Trust level - lower = more trusted)                                 │
│                                                                         │
│  ┌──────────────────────┬────────┐                                    │
│  │ Route Source         │ AD     │                                    │
│  ├──────────────────────┼────────┤                                    │
│  │ Connected            │ 0      │                                    │
│  │ Static               │ 1      │                                    │
│  │ EIGRP summary        │ 5      │                                    │
│  │ BGP (external)       │ 20     │                                    │
│  │ EIGRP (internal)     │ 90     │                                    │
│  │ OSPF                 │ 110    │                                    │
│  │ RIP                  │ 120    │                                    │
│  │ Unknown              │ 255    │                                    │
│  └──────────────────────┴────────┘                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Common Routing Protocols

```
ROUTING PROTOCOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RIP (Routing Information Protocol)                                    │
│  ──────────────────────────────────                                    │
│                                                                         │
│  • Distance Vector                                                     │
│  • Metric: Hop count (max 15, 16 = unreachable)                       │
│  • Updates: Every 30 seconds (broadcast)                              │
│  • Convergence: Slow                                                  │
│  • Version: RIPv1 (classful), RIPv2 (classless)                      │
│  • Use: Small networks, legacy                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OSPF (Open Shortest Path First)                                       │
│  ─────────────────────────────────                                     │
│                                                                         │
│  • Link State                                                          │
│  • Metric: Cost (based on bandwidth)                                  │
│  • Uses Dijkstra's algorithm                                          │
│  • Fast convergence                                                   │
│  • Hierarchical (Areas)                                               │
│  • Most used enterprise IGP                                           │
│                                                                         │
│  OSPF Areas:                                                           │
│           ┌──────────┐                                                │
│           │  Area 0  │ (Backbone)                                     │
│           │  (ABR)   │                                                │
│           └────┬─────┘                                                │
│        ┌───────┼───────┐                                              │
│        ▼       ▼       ▼                                              │
│   ┌────────┐┌────────┐┌────────┐                                     │
│   │ Area 1 ││ Area 2 ││ Area 3 │                                     │
│   └────────┘└────────┘└────────┘                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BGP (Border Gateway Protocol)                                         │
│  ─────────────────────────────                                         │
│                                                                         │
│  • Path Vector                                                         │
│  • The Internet routing protocol                                      │
│  • Routes between Autonomous Systems (AS)                             │
│  • Metric: AS Path, attributes                                        │
│  • Designed for policy-based routing                                  │
│                                                                         │
│       AS 100                      AS 200                              │
│   ┌───────────┐               ┌───────────┐                           │
│   │  ISP A    │───── BGP ─────│  ISP B    │                           │
│   │           │               │           │                           │
│   └───────────┘               └───────────┘                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROTOCOL COMPARISON:                                                  │
│                                                                         │
│  ┌──────────┬─────────────┬────────────┬────────────┬────────────────┐│
│  │ Protocol │ Type        │ Metric     │ Scope      │ Convergence    ││
│  ├──────────┼─────────────┼────────────┼────────────┼────────────────┤│
│  │ RIP      │ Dist Vector │ Hop count  │ Small LAN  │ Slow           ││
│  │ OSPF     │ Link State  │ Cost       │ Enterprise │ Fast           ││
│  │ EIGRP    │ Hybrid      │ Composite  │ Cisco      │ Very Fast      ││
│  │ BGP      │ Path Vector │ AS Path    │ Internet   │ Slow (stable)  ││
│  └──────────┴─────────────┴────────────┴────────────┴────────────────┘│
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. NAT (Network Address Translation)

```
NAT (NETWORK ADDRESS TRANSLATION)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI: Translating private IP to public IP                        │
│  Solusi untuk IPv4 address exhaustion                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF NAT:                                                         │
│                                                                         │
│  1. STATIC NAT (1:1 mapping)                                          │
│  ────────────────────────────                                          │
│                                                                         │
│  Private IP        NAT Router        Public IP                        │
│  192.168.1.10  ──────────────────►  203.0.113.10                      │
│  192.168.1.20  ──────────────────►  203.0.113.20                      │
│                                                                         │
│  Use: Servers that need consistent public IP                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. DYNAMIC NAT (Pool of public IPs)                                  │
│  ───────────────────────────────────                                   │
│                                                                         │
│  Private IPs       NAT Router       Public Pool                       │
│  192.168.1.10  ─┐                ┌─►  203.0.113.10                    │
│  192.168.1.20  ─┼── assigned  ───┼─►  203.0.113.11                    │
│  192.168.1.30  ─┘   from pool    └─►  203.0.113.12                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. PAT (Port Address Translation) / NAT Overload                     │
│  ────────────────────────────────────────────────                      │
│                                                                         │
│  Most common! Many private IPs share ONE public IP                    │
│                                                                         │
│  Inside                NAT Router              Outside                 │
│  192.168.1.10:1024  ─┐                                                │
│  192.168.1.20:1024  ─┼──► 203.0.113.1:xxxxx ──► Internet             │
│  192.168.1.30:1024  ─┘         │                                      │
│                                │                                       │
│                       (Different source ports)                         │
│                                                                         │
│  NAT Table:                                                            │
│  ┌────────────────────┬─────────────────────┬──────────────────┐      │
│  │ Inside Local       │ Inside Global       │ Destination      │      │
│  ├────────────────────┼─────────────────────┼──────────────────┤      │
│  │ 192.168.1.10:1024  │ 203.0.113.1:40001   │ 8.8.8.8:53      │      │
│  │ 192.168.1.20:1024  │ 203.0.113.1:40002   │ 8.8.8.8:53      │      │
│  │ 192.168.1.30:2048  │ 203.0.113.1:40003   │ 1.1.1.1:443     │      │
│  └────────────────────┴─────────────────────┴──────────────────┘      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NAT TERMINOLOGY:                                                      │
│                                                                         │
│  Inside Local:  Private IP (before NAT)                               │
│  Inside Global: Public IP (after NAT)                                 │
│  Outside Local: Remote IP as seen from inside                         │
│  Outside Global: Remote public IP                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADVANTAGES:                     DISADVANTAGES:                        │
│  ✓ Conserves public IPs         ✗ Breaks end-to-end connectivity    │
│  ✓ Hides internal structure     ✗ Complicates some protocols        │
│  ✓ Security (obscurity)         ✗ Processing overhead               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. IPv6

```
IPv6 BASICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHY IPv6?                                                             │
│  • IPv4 exhaustion (4.3 billion addresses)                            │
│  • IPv6: 340 undecillion addresses (2¹²⁸)                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADDRESS FORMAT:                                                       │
│                                                                         │
│  128 bits, 8 groups of 16 bits (hextets)                              │
│                                                                         │
│  Full:     2001:0DB8:0000:0000:0000:0000:0000:0001                    │
│                                                                         │
│  Compressed (remove leading zeros):                                    │
│            2001:DB8:0:0:0:0:0:1                                       │
│                                                                         │
│  Compressed (:: for consecutive zeros, once only):                    │
│            2001:DB8::1                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADDRESS TYPES:                                                        │
│                                                                         │
│  UNICAST (one-to-one):                                                 │
│  • Global Unicast: 2000::/3 (Internet routable)                       │
│  • Link-Local: FE80::/10 (same link only)                            │
│  • Unique Local: FC00::/7 (like private IPv4)                        │
│                                                                         │
│  MULTICAST (one-to-many):                                              │
│  • FF00::/8                                                           │
│  • Replaces broadcast                                                 │
│                                                                         │
│  ANYCAST (one-to-nearest):                                             │
│  • Same address on multiple devices                                   │
│  • Routed to nearest                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IPv4 vs IPv6:                                                         │
│                                                                         │
│  ┌───────────────────┬─────────────────┬─────────────────────────────┐│
│  │ Feature           │ IPv4            │ IPv6                        ││
│  ├───────────────────┼─────────────────┼─────────────────────────────┤│
│  │ Address size      │ 32 bits         │ 128 bits                    ││
│  │ Address format    │ Decimal         │ Hexadecimal                 ││
│  │ Header size       │ 20-60 bytes     │ 40 bytes (fixed)           ││
│  │ Broadcast         │ Yes             │ No (multicast)             ││
│  │ NAT               │ Common          │ Not needed                  ││
│  │ DHCP              │ DHCP            │ DHCPv6 or SLAAC            ││
│  │ IPSec             │ Optional        │ Built-in                    ││
│  └───────────────────┴─────────────────┴─────────────────────────────┘│
│                                                                         │
│  SPECIAL ADDRESSES:                                                    │
│  ::1              Loopback (like 127.0.0.1)                           │
│  ::               Unspecified (like 0.0.0.0)                          │
│  ::/0             Default route                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Latihan

### Latihan 1: Subnetting
Network 172.16.0.0/16 perlu dibagi untuk 50 departemen, masing-masing 500 host. Tentukan subnet mask dan alokasi untuk 3 departemen pertama.

### Latihan 2: Routing Table
Buat routing table untuk router yang menghubungkan:
- LAN A: 192.168.1.0/24 (directly connected)
- LAN B: 192.168.2.0/24 (directly connected)
- Internet via 192.168.2.1

### Latihan 3: NAT Configuration
Jelaskan konfigurasi PAT untuk 100 internal hosts menggunakan satu public IP 203.0.113.1.

---

## 7. Ringkasan

```
RINGKASAN NETWORK LAYER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IPv4 ADDRESSING                                                       │
│  • 32-bit address (dotted decimal)                                    │
│  • Classes: A, B, C (legacy classful)                                 │
│  • Private: 10.x, 172.16-31.x, 192.168.x                             │
│                                                                         │
│  SUBNETTING                                                            │
│  • Divide network into smaller subnets                                │
│  • Borrow bits from host portion                                      │
│  • Hosts = 2ʰ - 2                                                     │
│                                                                         │
│  CIDR & VLSM                                                           │
│  • Prefix notation (/24)                                              │
│  • Variable subnet sizes                                              │
│  • Efficient IP usage                                                 │
│                                                                         │
│  ROUTING                                                               │
│  • Static: Manual, simple, no auto-failover                          │
│  • Dynamic: RIP, OSPF, EIGRP, BGP                                    │
│  • Longest prefix match                                               │
│                                                                         │
│  NAT                                                                   │
│  • Private to public translation                                      │
│  • PAT: Many-to-one with ports                                       │
│                                                                         │
│  IPv6                                                                  │
│  • 128-bit (hexadecimal)                                              │
│  • No NAT needed                                                      │
│  • Built-in IPSec                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. RFC 791 (IPv4), RFC 8200 (IPv6)
2. RFC 1918 (Private Addresses)
3. RFC 4632 (CIDR)
4. Cisco CCNA Routing & Switching
5. Tanenbaum "Computer Networks"
