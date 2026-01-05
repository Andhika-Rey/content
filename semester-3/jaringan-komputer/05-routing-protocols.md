# Routing Protocols
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate-Advanced
**Keywords:** routing protocol, RIP, OSPF, EIGRP, BGP, distance vector, link state, autonomous system

---

## 1. Konsep Dasar Routing Protocols

### 1.1 Klasifikasi Routing Protocols

```
ROUTING PROTOCOL CLASSIFICATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         ROUTING PROTOCOLS                               │
│                               │                                         │
│              ┌────────────────┴────────────────┐                       │
│              │                                 │                        │
│        ┌─────▼─────┐                    ┌─────▼──────┐                 │
│        │   IGP     │                    │    EGP     │                 │
│        │ (Interior)│                    │ (Exterior) │                 │
│        └─────┬─────┘                    └─────┬──────┘                 │
│              │                                │                        │
│     ┌────────┴────────┐                       │                        │
│     │                 │                       │                        │
│  ┌──▼──────┐   ┌─────▼─────┐           ┌─────▼─────┐                  │
│  │Distance │   │Link State │           │   BGP     │                  │
│  │ Vector  │   │           │           │           │                  │
│  ├─────────┤   ├───────────┤           └───────────┘                  │
│  │ RIP     │   │ OSPF      │                                          │
│  │ IGRP    │   │ IS-IS     │                                          │
│  └─────────┘   └───────────┘                                          │
│                     │                                                  │
│              ┌──────▼──────┐                                          │
│              │   Hybrid    │                                          │
│              │   EIGRP     │                                          │
│              └─────────────┘                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IGP (Interior Gateway Protocol):                                      │
│  • Digunakan DALAM satu Autonomous System (AS)                        │
│  • AS = kumpulan network di bawah satu administrasi                   │
│                                                                         │
│  EGP (Exterior Gateway Protocol):                                      │
│  • Digunakan ANTAR Autonomous Systems                                 │
│  • BGP adalah satu-satunya yang digunakan saat ini                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Distance Vector vs Link State

```
DISTANCE VECTOR vs LINK STATE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DISTANCE VECTOR                                                       │
│  ───────────────                                                       │
│                                                                         │
│  "Routing by rumor" - Tahu tujuan dan jarak, tapi tidak tahu topologi │
│                                                                         │
│  CARA KERJA:                                                           │
│  1. Router mengirim seluruh routing table ke neighbors                │
│  2. Neighbor memilih best route berdasarkan metric                    │
│  3. Periodic updates (30 sec untuk RIP)                               │
│                                                                         │
│  Router A                    Router B                                  │
│  ┌────────────────────┐      ┌────────────────────┐                   │
│  │ Dest  │ Metric     │      │ Dest  │ Metric     │                   │
│  │ 10.0  │ 1          │ ────►│ 10.0  │ 2          │                   │
│  │ 20.0  │ 2          │      │ 20.0  │ 1          │                   │
│  └────────────────────┘      └────────────────────┘                   │
│                                                                         │
│  KELEBIHAN:                  KEKURANGAN:                              │
│  ✓ Simple                    ✗ Slow convergence                       │
│  ✓ Low memory                ✗ Routing loops possible                 │
│  ✓ Easy to configure         ✗ Limited scalability                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LINK STATE                                                            │
│  ──────────                                                            │
│                                                                         │
│  "Complete map" - Setiap router tahu seluruh topologi                 │
│                                                                         │
│  CARA KERJA:                                                           │
│  1. Discover neighbors (Hello protocol)                               │
│  2. Build Link State Advertisements (LSA)                            │
│  3. Flood LSAs to all routers                                        │
│  4. Build identical topology database                                 │
│  5. Run SPF algorithm (Dijkstra) to calculate best paths            │
│                                                                         │
│       R1────R2                                                         │
│       │      │     All routers have                                   │
│       │      │     same topology map                                  │
│       R3────R4                                                         │
│                                                                         │
│  KELEBIHAN:                  KEKURANGAN:                              │
│  ✓ Fast convergence          ✗ More CPU/memory                        │
│  ✓ Loop-free                 ✗ More complex                           │
│  ✓ Scalable with areas       ✗ Harder to configure                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. RIP (Routing Information Protocol)

### 2.1 RIP Overview

```
RIP - ROUTING INFORMATION PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHARACTERISTICS:                                                      │
│  • Type: Distance Vector                                              │
│  • Standard: RFC 2453 (RIPv2)                                        │
│  • Metric: Hop count (max 15, 16 = unreachable)                      │
│  • Updates: Every 30 seconds (broadcast/multicast)                   │
│  • Administrative Distance: 120                                       │
│  • Use: Small networks (legacy)                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RIPv1 vs RIPv2:                                                       │
│                                                                         │
│  ┌────────────────────┬─────────────────┬─────────────────────────────┐│
│  │ Feature           │ RIPv1           │ RIPv2                       ││
│  ├────────────────────┼─────────────────┼─────────────────────────────┤│
│  │ Classful/less     │ Classful        │ Classless (VLSM support)    ││
│  │ Subnet mask       │ Not included    │ Included in updates         ││
│  │ Update method     │ Broadcast       │ Multicast (224.0.0.9)       ││
│  │ Authentication    │ None            │ Plain text / MD5            ││
│  │ Next-hop field    │ No              │ Yes                         ││
│  └────────────────────┴─────────────────┴─────────────────────────────┘│
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIMERS:                                                               │
│                                                                         │
│  UPDATE:    30 seconds (send routing table)                           │
│  INVALID:   180 seconds (route marked invalid if no update)          │
│  HOLDDOWN:  180 seconds (don't accept worse info)                    │
│  FLUSH:     240 seconds (remove route from table)                    │
│                                                                         │
│       0s          30s         180s              240s                  │
│       │            │           │                 │                     │
│  ─────┼────────────┼───────────┼─────────────────┼─────                │
│       │            │           │                 │                     │
│    Update      Update      Invalid           Flush                    │
│                            (Holddown)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 RIP Loop Prevention

```
RIP LOOP PREVENTION MECHANISMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROBLEM: Routing Loops                                                │
│                                                                         │
│  Network X down, but R2 tells R1 it can reach X via R1                │
│  → Count to infinity problem                                          │
│                                                                         │
│       R1 ◄───────────────────────► R2                                 │
│        │  "I can reach X via R2"   │                                  │
│        │  "No, I reach X via R1"   │                                  │
│        │      (Loop!)              │                                  │
│        │                           │                                  │
│        ╳ (Network X down)                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SOLUTIONS:                                                            │
│                                                                         │
│  1. SPLIT HORIZON                                                      │
│     Don't advertise route back to source                              │
│                                                                         │
│     R1 ────────────────────────► R2                                   │
│        "10.0.0.0 via me"                                              │
│                                                                         │
│     R2 does NOT advertise 10.0.0.0 back to R1                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. SPLIT HORIZON WITH POISON REVERSE                                  │
│     Advertise back with infinite metric (16)                          │
│                                                                         │
│     R1 ────────────────────────► R2                                   │
│        "10.0.0.0 metric 1"                                            │
│                                                                         │
│     R2 ────────────────────────► R1                                   │
│        "10.0.0.0 metric 16" (unreachable)                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. ROUTE POISONING                                                    │
│     When link goes down, immediately advertise metric 16              │
│                                                                         │
│  4. HOLDDOWN TIMER                                                     │
│     After route invalid, don't accept worse routes for 180s          │
│                                                                         │
│  5. TRIGGERED UPDATES                                                  │
│     Send immediate update when topology changes                       │
│     (Don't wait for 30-second timer)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 RIP Configuration

```
RIP CONFIGURATION (Cisco)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TOPOLOGY:                                                             │
│                                                                         │
│  192.168.1.0/24     192.168.2.0/24     192.168.3.0/24                 │
│       │                  │                  │                          │
│       │                  │                  │                          │
│  ┌────┴────┐        ┌────┴────┐        ┌────┴────┐                    │
│  │   R1    │────────│   R2    │────────│   R3    │                    │
│  │  .1     │ .1  .2 │         │ .2  .3 │  .3     │                    │
│  └─────────┘10.0.0.0└─────────┘10.0.1.0└─────────┘                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  R1 CONFIGURATION:                                                     │
│                                                                         │
│  Router> enable                                                        │
│  Router# configure terminal                                            │
│  Router(config)# router rip                                            │
│  Router(config-router)# version 2                                      │
│  Router(config-router)# network 192.168.1.0                           │
│  Router(config-router)# network 10.0.0.0                               │
│  Router(config-router)# no auto-summary                                │
│  Router(config-router)# exit                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VERIFICATION COMMANDS:                                                │
│                                                                         │
│  show ip route              - View routing table                      │
│  show ip route rip          - View only RIP routes                    │
│  show ip protocols          - View RIP settings                       │
│  debug ip rip               - Debug RIP updates                       │
│                                                                         │
│  OUTPUT EXAMPLE:                                                       │
│                                                                         │
│  Router# show ip route                                                 │
│  R    192.168.3.0/24 [120/2] via 10.0.0.2, 00:00:15, Fa0/1           │
│       └─RIP   └─AD/Metric  └─Next hop    └─Time   └─Interface        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. OSPF (Open Shortest Path First)

### 3.1 OSPF Overview

```
OSPF - OPEN SHORTEST PATH FIRST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHARACTERISTICS:                                                      │
│  • Type: Link State                                                   │
│  • Standard: RFC 2328 (OSPFv2), RFC 5340 (OSPFv3)                    │
│  • Metric: Cost (based on bandwidth)                                 │
│  • Algorithm: Dijkstra SPF                                           │
│  • Administrative Distance: 110                                       │
│  • Supports: VLSM, CIDR, authentication                              │
│  • Use: Enterprise networks                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OSPF PACKET TYPES:                                                    │
│                                                                         │
│  ┌──────┬─────────────────┬─────────────────────────────────────────┐ │
│  │ Type │ Name            │ Function                                │ │
│  ├──────┼─────────────────┼─────────────────────────────────────────┤ │
│  │ 1    │ Hello           │ Discover neighbors, maintain adjacency  │ │
│  │ 2    │ DBD             │ Database Description - summary of LSDB  │ │
│  │ 3    │ LSR             │ Link State Request - request LSAs       │ │
│  │ 4    │ LSU             │ Link State Update - contains LSAs       │ │
│  │ 5    │ LSAck           │ Link State Acknowledgment               │ │
│  └──────┴─────────────────┴─────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OSPF COST CALCULATION:                                                │
│                                                                         │
│  Cost = Reference Bandwidth / Interface Bandwidth                     │
│                                                                         │
│  Default Reference: 100 Mbps                                          │
│                                                                         │
│  ┌────────────────────┬───────────────┬──────────────┐                │
│  │ Interface          │ Bandwidth     │ Default Cost │                │
│  ├────────────────────┼───────────────┼──────────────┤                │
│  │ Ethernet           │ 10 Mbps       │ 10           │                │
│  │ Fast Ethernet      │ 100 Mbps      │ 1            │                │
│  │ Gigabit Ethernet   │ 1 Gbps        │ 1 *          │                │
│  │ 10 Gigabit         │ 10 Gbps       │ 1 *          │                │
│  │ Serial (T1)        │ 1.544 Mbps    │ 64           │                │
│  └────────────────────┴───────────────┴──────────────┘                │
│                                                                         │
│  * Perlu auto-cost reference-bandwidth untuk speeds > 100Mbps        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 OSPF Areas

```
OSPF HIERARCHICAL DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA AREAS?                                                        │
│  • Reduce SPF calculations                                            │
│  • Reduce LSA flooding                                                │
│  • Smaller routing tables                                             │
│  • Contain network instabilities                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OSPF AREA TYPES:                                                      │
│                                                                         │
│                    ┌──────────────────────┐                            │
│                    │     AREA 0           │                            │
│                    │    (BACKBONE)        │                            │
│                    │    ASBR──────►External                           │
│                    └──────────┬───────────┘                            │
│                               │                                        │
│            ┌──────────────────┼──────────────────┐                    │
│            │                  │                  │                     │
│       ┌────▼────┐       ┌────▼────┐       ┌────▼────┐                 │
│       │ Area 1  │       │ Area 2  │       │ Area 3  │                 │
│       │ (Normal)│       │ (Stub)  │       │ (NSSA)  │                 │
│       └─────────┘       └─────────┘       └─────────┘                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AREA TYPES:                                                           │
│                                                                         │
│  BACKBONE (Area 0):                                                    │
│  • All areas must connect to Area 0                                   │
│  • Carries inter-area traffic                                         │
│                                                                         │
│  NORMAL AREA:                                                          │
│  • All LSA types allowed                                              │
│                                                                         │
│  STUB AREA:                                                            │
│  • No external routes (Type 5 LSA)                                    │
│  • Uses default route to reach external                               │
│                                                                         │
│  TOTALLY STUBBY:                                                       │
│  • No external OR inter-area routes                                   │
│  • Only default route                                                 │
│                                                                         │
│  NSSA (Not-So-Stubby Area):                                            │
│  • Stub + allows local ASBR                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ROUTER ROLES:                                                         │
│                                                                         │
│  INTERNAL ROUTER: All interfaces in one area                          │
│  BACKBONE ROUTER: At least one interface in Area 0                    │
│  ABR (Area Border Router): Connects multiple areas                   │
│  ASBR (AS Boundary Router): Connects to external networks            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 OSPF Neighbor States

```
OSPF NEIGHBOR ADJACENCY PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NEIGHBOR STATES (in order):                                           │
│                                                                         │
│  1. DOWN                                                               │
│     No Hello received                                                  │
│                                                                         │
│  2. INIT                                                               │
│     Hello received, but own Router ID not seen                        │
│                                                                         │
│  3. 2-WAY                                                              │
│     Hello with own Router ID seen (bidirectional)                     │
│     DR/BDR election occurs here (for broadcast networks)              │
│                                                                         │
│  4. EXSTART                                                            │
│     Master/slave negotiation for DBD exchange                         │
│                                                                         │
│  5. EXCHANGE                                                           │
│     DBD (Database Description) packets exchanged                      │
│                                                                         │
│  6. LOADING                                                            │
│     LSR/LSU exchange - requesting missing LSAs                        │
│                                                                         │
│  7. FULL                                                               │
│     Databases synchronized - adjacency formed!                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIMELINE:                                                             │
│                                                                         │
│  Router A                                    Router B                  │
│     │                                           │                      │
│     │────────── Hello (RID A) ─────────────────►│  INIT                │
│     │                                           │                      │
│     │◄───────── Hello (RID A,B) ────────────────│  2-WAY               │
│     │                                           │                      │
│     │────────── DBD (Seq 1, M=1) ──────────────►│  EXSTART             │
│     │◄───────── DBD (Seq 1, M=1) ───────────────│                      │
│     │                                           │                      │
│     │────────── DBD (LSA headers) ─────────────►│  EXCHANGE            │
│     │◄───────── DBD (LSA headers) ──────────────│                      │
│     │                                           │                      │
│     │────────── LSR (request LSAs) ────────────►│  LOADING             │
│     │◄───────── LSU (LSA details) ──────────────│                      │
│     │────────── LSAck ─────────────────────────►│                      │
│     │                                           │                      │
│     │═══════════════════════════════════════════│  FULL                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 OSPF Configuration

```
OSPF CONFIGURATION (Cisco)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BASIC CONFIGURATION:                                                  │
│                                                                         │
│  Router(config)# router ospf 1                                         │
│  Router(config-router)# router-id 1.1.1.1                             │
│  Router(config-router)# network 192.168.1.0 0.0.0.255 area 0          │
│  Router(config-router)# network 10.0.0.0 0.0.0.3 area 0               │
│                                                                         │
│  Note: OSPF uses WILDCARD mask (inverse of subnet mask)               │
│  255.255.255.0 → 0.0.0.255                                            │
│  255.255.255.252 → 0.0.0.3                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERFACE-BASED (preferred in new IOS):                               │
│                                                                         │
│  Router(config)# interface GigabitEthernet0/0                         │
│  Router(config-if)# ip ospf 1 area 0                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ADVANCED OPTIONS:                                                     │
│                                                                         │
│  ! Set reference bandwidth for high-speed links                       │
│  Router(config-router)# auto-cost reference-bandwidth 10000           │
│                                                                         │
│  ! Passive interface (don't send Hello)                               │
│  Router(config-router)# passive-interface GigabitEthernet0/1          │
│                                                                         │
│  ! Change interface cost                                               │
│  Router(config-if)# ip ospf cost 100                                  │
│                                                                         │
│  ! Change Hello/Dead intervals                                         │
│  Router(config-if)# ip ospf hello-interval 5                          │
│  Router(config-if)# ip ospf dead-interval 20                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VERIFICATION:                                                         │
│                                                                         │
│  show ip ospf neighbor                  - View neighbors              │
│  show ip ospf interface brief           - View OSPF interfaces        │
│  show ip ospf database                  - View LSDB                   │
│  show ip route ospf                     - View OSPF routes            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. EIGRP (Enhanced Interior Gateway Routing Protocol)

```
EIGRP - ENHANCED INTERIOR GATEWAY ROUTING PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHARACTERISTICS:                                                      │
│  • Type: Hybrid (Advanced Distance Vector)                            │
│  • Proprietary: Cisco (now open RFC 7868)                            │
│  • Metric: Composite (bandwidth, delay, reliability, load)           │
│  • Algorithm: DUAL (Diffusing Update Algorithm)                      │
│  • Administrative Distance: 90 (internal), 170 (external)            │
│  • Features: Fast convergence, unequal-cost load balancing           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EIGRP TABLES:                                                         │
│                                                                         │
│  1. NEIGHBOR TABLE                                                     │
│     List of directly connected EIGRP neighbors                        │
│                                                                         │
│  2. TOPOLOGY TABLE                                                     │
│     All routes learned from neighbors                                 │
│     Includes: Successor, Feasible Successor                          │
│                                                                         │
│  3. ROUTING TABLE                                                      │
│     Best routes (Successors)                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DUAL TERMINOLOGY:                                                     │
│                                                                         │
│  SUCCESSOR (S):                                                        │
│  Best route to destination, in routing table                          │
│                                                                         │
│  FEASIBLE SUCCESSOR (FS):                                              │
│  Backup route, meets FEASIBILITY CONDITION                            │
│  Ready for instant failover (no recalculation)                       │
│                                                                         │
│  FEASIBILITY CONDITION:                                                │
│  FS's Reported Distance < Successor's Feasible Distance              │
│                                                                         │
│       R1────R2                                                         │
│        │     │    To reach 10.0.0.0:                                  │
│        │     │    R2 FD = 100 (Successor)                             │
│        └──R3─┘    R3 RD = 80 < 100 ✓ (Feasible Successor)            │
│                   R3 RD = 120 > 100 ✗ (Not FS)                       │
│                                                                         │
│  FD = Feasible Distance (total from local router)                    │
│  RD = Reported Distance (what neighbor tells us)                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONFIGURATION:                                                        │
│                                                                         │
│  Router(config)# router eigrp 100                                      │
│  Router(config-router)# network 192.168.1.0 0.0.0.255                 │
│  Router(config-router)# network 10.0.0.0                               │
│  Router(config-router)# no auto-summary                                │
│                                                                         │
│  Named Mode (preferred):                                               │
│  Router(config)# router eigrp MY-EIGRP                                │
│  Router(config-router)# address-family ipv4 autonomous-system 100    │
│  Router(config-router-af)# network 192.168.1.0 0.0.0.255             │
│                                                                         │
│  VERIFICATION:                                                         │
│  show ip eigrp neighbors                                               │
│  show ip eigrp topology                                                │
│  show ip route eigrp                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. BGP (Border Gateway Protocol)

```
BGP - BORDER GATEWAY PROTOCOL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "The routing protocol of the Internet"                               │
│                                                                         │
│  CHARACTERISTICS:                                                      │
│  • Type: Path Vector                                                  │
│  • Standard: RFC 4271 (BGP-4)                                        │
│  • Port: TCP 179                                                      │
│  • Use: Between Autonomous Systems (ASes)                             │
│  • Administrative Distance: 20 (eBGP), 200 (iBGP)                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  eBGP vs iBGP:                                                         │
│                                                                         │
│       AS 100                           AS 200                          │
│  ┌─────────────────┐              ┌─────────────────┐                 │
│  │                 │              │                 │                 │
│  │   R1 ─iBGP─ R2 │─── eBGP ────│ R3 ─iBGP─ R4   │                 │
│  │                 │              │                 │                 │
│  └─────────────────┘              └─────────────────┘                 │
│                                                                         │
│  eBGP (External BGP): Between different AS                           │
│  iBGP (Internal BGP): Within same AS                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BGP PATH ATTRIBUTES:                                                  │
│                                                                         │
│  Best path selection (in order of preference):                        │
│                                                                         │
│  1. WEIGHT (Cisco only, highest wins, local)                         │
│  2. LOCAL_PREF (highest wins, within AS)                             │
│  3. ORIGINATE (locally originated preferred)                         │
│  4. AS_PATH (shortest path, fewer AS hops)                           │
│  5. ORIGIN (IGP < EGP < Incomplete)                                  │
│  6. MED (Multi-Exit Discriminator, lowest wins)                      │
│  7. eBGP over iBGP                                                    │
│  8. Lowest IGP metric to next-hop                                    │
│  9. Oldest route                                                      │
│  10. Lowest Router ID                                                 │
│                                                                         │
│  AS_PATH Example:                                                      │
│  Route to 8.8.8.0/24: AS_PATH = 100 200 15169                        │
│  Meaning: Go through AS100 → AS200 → AS15169 (Google)                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BASIC CONFIGURATION:                                                  │
│                                                                         │
│  Router(config)# router bgp 100                                        │
│  Router(config-router)# bgp router-id 1.1.1.1                         │
│  Router(config-router)# neighbor 10.0.0.2 remote-as 200              │
│  Router(config-router)# network 192.168.1.0 mask 255.255.255.0       │
│                                                                         │
│  VERIFICATION:                                                         │
│  show ip bgp summary                                                   │
│  show ip bgp                                                           │
│  show ip bgp neighbors                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Protocol Comparison

```
ROUTING PROTOCOL COMPARISON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────┬─────────┬─────────┬─────────┬─────────────────────────┐│
│  │ Feature    │ RIP     │ OSPF    │ EIGRP   │ BGP                     ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ Type       │ DV      │ LS      │ Hybrid  │ Path Vector             ││
│  │ Algorithm  │ Bellman │ Dijkstra│ DUAL    │ Best Path Selection     ││
│  │            │ Ford    │         │         │                         ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ Metric     │ Hop     │ Cost    │Composite│ AS Path + Attributes    ││
│  │            │ (max 15)│         │         │                         ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ AD         │ 120     │ 110     │ 90      │ 20/200                  ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ Convergence│ Slow    │ Fast    │ Very    │ Slow (stable)           ││
│  │            │         │         │ Fast    │                         ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ Scalability│ Small   │ Large   │ Large   │ Internet-scale          ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ VLSM       │ v2 only │ Yes     │ Yes     │ Yes                     ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ Transport  │ UDP 520 │ IP 89   │ IP 88   │ TCP 179                 ││
│  ├────────────┼─────────┼─────────┼─────────┼─────────────────────────┤│
│  │ Use Case   │ Legacy  │Enterprise│Cisco   │ ISP, Internet           ││
│  │            │ Small   │         │ Sites   │                         ││
│  └────────────┴─────────┴─────────┴─────────┴─────────────────────────┘│
│                                                                         │
│  WHEN TO USE WHAT:                                                     │
│                                                                         │
│  RIP:   Very small networks, legacy systems, learning                 │
│  OSPF:  Enterprise networks, multi-vendor                             │
│  EIGRP: Cisco-only networks, fast convergence needed                  │
│  BGP:   ISP, multi-homed enterprise, Internet routing                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: RIP Configuration
Konfigurasi RIPv2 untuk jaringan 3 router dengan auto-summary disabled.

### Latihan 2: OSPF Design
Desain OSPF multi-area untuk perusahaan dengan HQ (Area 0) dan 3 branch (Area 1,2,3). Identifikasi ABR dan router types.

### Latihan 3: Protocol Selection
Perusahaan besar dengan cabang di 5 negara, dual-homed ke 2 ISP. Protokol apa yang diperlukan untuk internal dan external routing? Jelaskan.

---

## 8. Ringkasan

```
RINGKASAN ROUTING PROTOCOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DISTANCE VECTOR (RIP)                                                 │
│  • "Routing by rumor"                                                 │
│  • Metric: Hop count (max 15)                                         │
│  • Simple but slow convergence                                        │
│  • Loop prevention: Split horizon, poison reverse                     │
│                                                                         │
│  LINK STATE (OSPF)                                                     │
│  • "Complete topology map"                                            │
│  • Metric: Cost (bandwidth-based)                                     │
│  • Fast convergence, scalable with areas                             │
│  • SPF algorithm (Dijkstra)                                          │
│                                                                         │
│  HYBRID (EIGRP)                                                        │
│  • Best of both: Fast + efficient                                     │
│  • DUAL algorithm with Successor/FS                                   │
│  • Cisco-centric but now open                                        │
│                                                                         │
│  PATH VECTOR (BGP)                                                     │
│  • Internet routing protocol                                          │
│  • Routes between Autonomous Systems                                  │
│  • Policy-based, AS_PATH central                                     │
│                                                                         │
│  ADMINISTRATIVE DISTANCE                                               │
│  Connected: 0, Static: 1, EIGRP: 90, OSPF: 110, RIP: 120             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. RFC 2453 (RIPv2), RFC 2328 (OSPFv2)
2. RFC 7868 (EIGRP), RFC 4271 (BGP-4)
3. Cisco CCNA/CCNP Study Materials
4. Tanenbaum "Computer Networks"
5. Doyle & Carroll "Routing TCP/IP"
