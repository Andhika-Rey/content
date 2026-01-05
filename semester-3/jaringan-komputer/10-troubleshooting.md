# Network Troubleshooting
**Persona:** Ir. Budi Santoso, M.Kom.
**Mata Kuliah:** Jaringan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate-Advanced
**Keywords:** troubleshooting, diagnostics, ping, traceroute, Wireshark, network tools, problem solving

---

## 1. Metodologi Troubleshooting

### 1.1 Structured Troubleshooting Approach

```
TROUBLESHOOTING METHODOLOGY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEVEN-STEP TROUBLESHOOTING MODEL:                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ 1. DEFINE THE PROBLEM                                           │  │
│  │    • Gather information from user                               │  │
│  │    • Identify symptoms vs root cause                            │  │
│  │    • Determine scope (one user, many users, whole network?)     │  │
│  └─────────────────────────────────────────┬───────────────────────┘  │
│                                             ▼                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ 2. GATHER INFORMATION                                           │  │
│  │    • What changed recently?                                     │  │
│  │    • When did it start?                                        │  │
│  │    • What has been tried?                                      │  │
│  └─────────────────────────────────────────┬───────────────────────┘  │
│                                             ▼                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ 3. ANALYZE INFORMATION                                          │  │
│  │    • Review logs                                                │  │
│  │    • Test connectivity                                         │  │
│  │    • Identify patterns                                         │  │
│  └─────────────────────────────────────────┬───────────────────────┘  │
│                                             ▼                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ 4. ELIMINATE POSSIBILITIES                                      │  │
│  │    • Use OSI/TCP-IP model (bottom-up or top-down)              │  │
│  │    • Divide and conquer                                        │  │
│  │    • Test hypotheses                                           │  │
│  └─────────────────────────────────────────┬───────────────────────┘  │
│                                             ▼                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ 5. PROPOSE HYPOTHESIS                                           │  │
│  │    • Formulate likely cause                                    │  │
│  │    • Consider impact of fix                                    │  │
│  └─────────────────────────────────────────┬───────────────────────┘  │
│                                             ▼                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ 6. TEST HYPOTHESIS / IMPLEMENT SOLUTION                        │  │
│  │    • Apply fix                                                 │  │
│  │    • Verify problem is resolved                                │  │
│  │    • If not fixed, return to step 4                           │  │
│  └─────────────────────────────────────────┬───────────────────────┘  │
│                                             ▼                          │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │ 7. DOCUMENT                                                     │  │
│  │    • Record problem and solution                               │  │
│  │    • Update knowledge base                                     │  │
│  │    • Prevent future occurrence                                 │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 OSI-Based Troubleshooting

```
TROUBLESHOOTING USING OSI MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BOTTOM-UP APPROACH (Most common for hardware issues):                │
│                                                                         │
│  Start: Physical Layer                                                 │
│         │                                                              │
│         ▼                                                              │
│  Layer 1: Physical                                                     │
│  • Is cable connected?                                                │
│  • Link lights on?                                                    │
│  • Cable damaged?                                                     │
│  • Port working?                                                      │
│         ↓ (If OK)                                                      │
│  Layer 2: Data Link                                                    │
│  • MAC address valid?                                                 │
│  • Switch port active?                                                │
│  • VLAN correct?                                                      │
│  • Duplex mismatch?                                                   │
│         ↓ (If OK)                                                      │
│  Layer 3: Network                                                      │
│  • IP address configured?                                             │
│  • Subnet mask correct?                                               │
│  • Default gateway reachable?                                         │
│  • Routing working?                                                   │
│         ↓ (If OK)                                                      │
│  Layer 4-7: Transport/Application                                     │
│  • Service running?                                                   │
│  • Port open?                                                         │
│  • Firewall blocking?                                                 │
│  • Application configured correctly?                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOP-DOWN APPROACH (Good for application issues):                     │
│                                                                         │
│  Start: Application Layer                                              │
│         │                                                              │
│         ▼                                                              │
│  "Can you browse websites?"                                           │
│         ↓ No                                                           │
│  "Can you ping the website?"                                          │
│         ↓ No                                                           │
│  "Can you ping the gateway?"                                          │
│         ↓ No                                                           │
│  "Is the cable connected?"                                            │
│         ↓ No                                                           │
│  → Found the problem: Physical layer                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIVIDE AND CONQUER:                                                   │
│                                                                         │
│  Start at middle (Network Layer):                                     │
│                                                                         │
│  Can ping gateway?                                                    │
│       │                                                                │
│       ├── YES → Problem is above Layer 3 (Transport/Application)     │
│       │         Go UP                                                  │
│       │                                                                │
│       └── NO → Problem is at or below Layer 3                        │
│                Go DOWN (Data Link, Physical)                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Essential Command-Line Tools

### 2.1 Connectivity Testing

```
CONNECTIVITY TESTING TOOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PING (Packet Internet Groper)                                        │
│  ─────────────────────────────                                        │
│                                                                         │
│  Uses ICMP Echo Request/Reply                                         │
│  Tests: Reachability, latency, packet loss                           │
│                                                                         │
│  Windows:                                                              │
│  > ping google.com                                                     │
│  > ping -t 8.8.8.8              (continuous)                          │
│  > ping -n 10 192.168.1.1       (10 packets)                         │
│  > ping -l 1500 192.168.1.1     (packet size)                        │
│                                                                         │
│  Linux:                                                                │
│  $ ping -c 4 google.com         (4 packets)                          │
│  $ ping -i 0.5 -c 10 google.com (interval 0.5s)                      │
│                                                                         │
│  OUTPUT ANALYSIS:                                                      │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ Reply from 8.8.8.8: bytes=32 time=15ms TTL=117                   │ │
│  │                            │      │       │                       │ │
│  │                            │      │       └─ Hops remaining      │ │
│  │                            │      └───── Round-trip time        │ │
│  │                            └────────── Packet size              │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Good: <50ms (LAN), <100ms (same country), <300ms (intercontinental) │
│                                                                         │
│  COMMON ERRORS:                                                        │
│  • "Request timed out" - No response (blocked, down, unreachable)    │
│  • "Destination host unreachable" - Routing problem                  │
│  • "TTL expired" - Too many hops                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TRACEROUTE / TRACERT                                                  │
│  ─────────────────────                                                 │
│                                                                         │
│  Shows path to destination (each router hop)                          │
│  Uses incrementing TTL                                                │
│                                                                         │
│  Windows:                                                              │
│  > tracert google.com                                                  │
│  > tracert -d 8.8.8.8           (no DNS resolution - faster)         │
│                                                                         │
│  Linux:                                                                │
│  $ traceroute google.com                                               │
│  $ traceroute -n 8.8.8.8        (numeric, no DNS)                    │
│  $ mtr google.com               (live continuous traceroute)          │
│                                                                         │
│  OUTPUT:                                                               │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  1   <1 ms   <1 ms   <1 ms  192.168.1.1      (Gateway)           │ │
│  │  2   10 ms    8 ms   12 ms  10.0.0.1         (ISP)               │ │
│  │  3    *       *       *     Request timed out (Filtered)         │ │
│  │  4   15 ms   14 ms   15 ms  72.14.232.136    (Google)            │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  * = No response (firewall blocking, or router not responding)       │
│  Increasing latency = Normal                                          │
│  Sudden spike = Congestion point                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Configuration and Status Tools

```
CONFIGURATION & STATUS TOOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IPCONFIG / IFCONFIG / IP                                              │
│  ─────────────────────────                                             │
│                                                                         │
│  Windows:                                                              │
│  > ipconfig                     (basic info)                          │
│  > ipconfig /all                (detailed info)                       │
│  > ipconfig /release            (release DHCP)                        │
│  > ipconfig /renew              (renew DHCP)                          │
│  > ipconfig /flushdns           (clear DNS cache)                     │
│  > ipconfig /displaydns         (show DNS cache)                      │
│                                                                         │
│  Linux:                                                                │
│  $ ip addr                      (show addresses)                      │
│  $ ip link                      (show interfaces)                     │
│  $ ip route                     (show routing table)                  │
│  $ ifconfig                     (legacy, still common)               │
│  $ dhclient -r && dhclient      (release and renew DHCP)             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NETSTAT / SS                                                          │
│  ────────────                                                          │
│                                                                         │
│  Show network connections, ports, stats                               │
│                                                                         │
│  Windows:                                                              │
│  > netstat -an                  (all connections, numeric)            │
│  > netstat -b                   (show process names)                  │
│  > netstat -r                   (routing table)                       │
│  > netstat -s                   (statistics)                          │
│                                                                         │
│  Linux:                                                                │
│  $ ss -tuln                     (TCP/UDP listening, numeric)          │
│  $ ss -tp                       (TCP with process)                    │
│  $ netstat -rn                  (routing table)                       │
│                                                                         │
│  OUTPUT:                                                               │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ Proto  Local Address    Foreign Address    State                 │ │
│  │ TCP    0.0.0.0:80       0.0.0.0:*         LISTENING             │ │
│  │ TCP    192.168.1.10:443 8.8.8.8:443       ESTABLISHED           │ │
│  │ TCP    192.168.1.10:54321 google.com:80   TIME_WAIT             │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  STATES:                                                               │
│  • LISTENING - Waiting for connection                                 │
│  • ESTABLISHED - Active connection                                    │
│  • TIME_WAIT - Closing, waiting for cleanup                          │
│  • CLOSE_WAIT - Other side closed                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ARP                                                                   │
│  ───                                                                   │
│                                                                         │
│  View/modify ARP cache (IP to MAC mapping)                            │
│                                                                         │
│  Windows:                                                              │
│  > arp -a                       (show ARP table)                      │
│  > arp -d *                     (clear ARP cache)                     │
│                                                                         │
│  Linux:                                                                │
│  $ arp -n                       (show ARP table, numeric)             │
│  $ ip neigh                     (modern alternative)                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 DNS Tools

```
DNS TROUBLESHOOTING TOOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NSLOOKUP                                                              │
│  ─────────                                                             │
│                                                                         │
│  Query DNS servers                                                    │
│                                                                         │
│  Basic query:                                                         │
│  > nslookup google.com                                                │
│                                                                         │
│  Use specific DNS:                                                     │
│  > nslookup google.com 8.8.8.8                                        │
│                                                                         │
│  Query specific record:                                               │
│  > nslookup -type=MX google.com                                       │
│  > nslookup -type=NS google.com                                       │
│  > nslookup -type=TXT google.com                                      │
│                                                                         │
│  Reverse lookup:                                                       │
│  > nslookup 8.8.8.8                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIG (Linux - More detailed)                                          │
│  ───                                                                   │
│                                                                         │
│  $ dig google.com                                                      │
│  $ dig google.com MX                                                   │
│  $ dig @8.8.8.8 google.com      (use specific DNS)                   │
│  $ dig +trace google.com        (full resolution path)               │
│  $ dig +short google.com        (just the answer)                    │
│                                                                         │
│  OUTPUT SECTIONS:                                                      │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ ;; QUESTION SECTION:                                             │ │
│  │ ;google.com.                    IN      A                        │ │
│  │                                                                   │ │
│  │ ;; ANSWER SECTION:                                               │ │
│  │ google.com.         299     IN      A       142.250.185.78       │ │
│  │                      │                                            │ │
│  │                      └─ TTL (seconds)                            │ │
│  │                                                                   │ │
│  │ ;; Query time: 15 msec                                           │ │
│  │ ;; SERVER: 192.168.1.1#53                                        │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON DNS ISSUES:                                                    │
│                                                                         │
│  "Server failure" - DNS server not responding                        │
│  "NXDOMAIN" - Domain doesn't exist                                   │
│  "SERVFAIL" - DNS server error                                       │
│                                                                         │
│  QUICK TESTS:                                                          │
│  1. Can ping 8.8.8.8? (connectivity)                                 │
│  2. Can nslookup with 8.8.8.8? (DNS works)                           │
│  3. Can nslookup with local DNS? (local DNS issue?)                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Wireshark & Packet Analysis

```
WIRESHARK - PACKET ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WIRESHARK: Free, powerful network protocol analyzer                  │
│                                                                         │
│  INTERFACE:                                                            │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ [File] [Edit] [View] [Go] [Capture] [Analyze] [Statistics]       │ │
│  ├──────────────────────────────────────────────────────────────────┤ │
│  │ Filter: [tcp.port == 80           ] [Apply]                      │ │
│  ├──────────────────────────────────────────────────────────────────┤ │
│  │ No. │ Time   │ Source        │ Destination  │ Protocol │ Info    │ │
│  │ 1   │ 0.000  │ 192.168.1.10  │ 8.8.8.8     │ DNS      │ Query   │ │
│  │ 2   │ 0.015  │ 8.8.8.8       │ 192.168.1.10│ DNS      │ Response│ │
│  │ 3   │ 0.016  │ 192.168.1.10  │ 142.250... │ TCP      │ SYN     │ │
│  ├──────────────────────────────────────────────────────────────────┤ │
│  │ Packet Details (expandable tree)                                 │ │
│  │ ├─ Frame                                                          │ │
│  │ ├─ Ethernet II                                                    │ │
│  │ ├─ Internet Protocol                                              │ │
│  │ ├─ Transmission Control Protocol                                  │ │
│  │ └─ Hypertext Transfer Protocol                                    │ │
│  ├──────────────────────────────────────────────────────────────────┤ │
│  │ Packet Bytes (hex dump)                                          │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON DISPLAY FILTERS:                                               │
│                                                                         │
│  PROTOCOL:                                                             │
│  • tcp                          (TCP only)                            │
│  • udp                          (UDP only)                            │
│  • icmp                         (Ping)                                │
│  • dns                          (DNS)                                 │
│  • http                         (HTTP)                                │
│  • tls or ssl                   (Encrypted traffic)                  │
│                                                                         │
│  IP ADDRESS:                                                           │
│  • ip.addr == 192.168.1.10      (source or dest)                     │
│  • ip.src == 192.168.1.10       (source only)                        │
│  • ip.dst == 8.8.8.8            (destination only)                   │
│                                                                         │
│  PORT:                                                                 │
│  • tcp.port == 80               (HTTP)                                │
│  • tcp.port == 443              (HTTPS)                               │
│  • tcp.dstport == 22            (SSH destination)                     │
│                                                                         │
│  FLAGS:                                                                │
│  • tcp.flags.syn == 1           (SYN packets)                        │
│  • tcp.flags.rst == 1           (RST/Reset)                          │
│  • tcp.analysis.retransmission  (Retransmissions)                    │
│                                                                         │
│  COMBINATIONS:                                                         │
│  • ip.addr == 192.168.1.10 and tcp.port == 80                        │
│  • http or dns                                                        │
│  • tcp and (port 80 or port 443)                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FOLLOW TCP STREAM:                                                    │
│  Right-click packet → Follow → TCP Stream                             │
│  Shows complete conversation in readable format                       │
│                                                                         │
│  STATISTICS:                                                           │
│  • Statistics → Protocol Hierarchy                                    │
│  • Statistics → Conversations                                         │
│  • Statistics → I/O Graph                                             │
│                                                                         │
│  WHAT TO LOOK FOR:                                                     │
│  • [TCP Retransmission] - Packet loss, slow network                  │
│  • [RST, ACK] - Connection refused/reset                             │
│  • Long RTT - Network latency                                        │
│  • [TCP Zero Window] - Receiver buffer full                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Layer-by-Layer Troubleshooting

```
LAYER-BY-LAYER TROUBLESHOOTING GUIDE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LAYER 1: PHYSICAL                                                     │
│  ──────────────────                                                    │
│                                                                         │
│  SYMPTOMS:                                                             │
│  • No link light                                                      │
│  • Intermittent connection                                            │
│  • Complete loss of connectivity                                      │
│                                                                         │
│  CHECK:                                                                │
│  □ Cable connected at both ends?                                      │
│  □ Link lights on NIC and switch?                                     │
│  □ Cable damaged? (try different cable)                               │
│  □ Port working? (try different port)                                │
│  □ NIC enabled in OS?                                                 │
│                                                                         │
│  TOOLS: Cable tester, visual inspection                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 2: DATA LINK                                                    │
│  ─────────────────────                                                 │
│                                                                         │
│  SYMPTOMS:                                                             │
│  • Can't reach devices on same LAN                                   │
│  • Slow LAN performance                                               │
│  • MAC address issues                                                 │
│                                                                         │
│  CHECK:                                                                │
│  □ MAC address showing? (ipconfig /all, ip link)                     │
│  □ ARP table correct? (arp -a)                                       │
│  □ Correct VLAN? (switch config)                                     │
│  □ Duplex mismatch? (should be auto/auto)                            │
│  □ STP blocking? (show spanning-tree)                                │
│                                                                         │
│  TOOLS: arp, switch show commands, Wireshark (Ethernet frames)       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 3: NETWORK                                                      │
│  ────────────────                                                      │
│                                                                         │
│  SYMPTOMS:                                                             │
│  • Can reach local, can't reach remote                               │
│  • "No route to host"                                                │
│  • IP conflicts                                                       │
│                                                                         │
│  CHECK:                                                                │
│  □ IP address valid? (ipconfig, ip addr)                             │
│  □ Subnet mask correct?                                               │
│  □ Default gateway set and reachable? (ping gateway)                 │
│  □ Can ping external? (ping 8.8.8.8)                                 │
│  □ Routing table correct? (route print, ip route)                    │
│  □ ACL blocking? (router/firewall config)                            │
│                                                                         │
│  TOOLS: ping, traceroute, ipconfig, route                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 4: TRANSPORT                                                    │
│  ──────────────────                                                    │
│                                                                         │
│  SYMPTOMS:                                                             │
│  • Can ping but can't connect to service                             │
│  • Connection refused                                                 │
│  • Connection timeout                                                 │
│                                                                         │
│  CHECK:                                                                │
│  □ Service running on destination? (netstat, ss)                     │
│  □ Firewall blocking port? (Windows Firewall, iptables)             │
│  □ Correct port number?                                               │
│  □ TCP connection working? (telnet host port)                        │
│                                                                         │
│  TOOLS: netstat, ss, telnet, nc (netcat)                             │
│                                                                         │
│  Test port: telnet 192.168.1.1 80   or   nc -vz 192.168.1.1 80      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYER 7: APPLICATION                                                  │
│  ────────────────────                                                  │
│                                                                         │
│  SYMPTOMS:                                                             │
│  • Specific application not working                                  │
│  • HTTP errors (404, 500, 503)                                       │
│  • Authentication failures                                            │
│                                                                         │
│  CHECK:                                                                │
│  □ DNS resolving? (nslookup)                                         │
│  □ Correct URL/hostname?                                              │
│  □ Application logs?                                                  │
│  □ Proxy settings?                                                    │
│  □ SSL certificate valid?                                             │
│                                                                         │
│  TOOLS: nslookup, dig, curl, browser dev tools, application logs     │
│                                                                         │
│  Test HTTP: curl -v http://website.com                               │
│  Test DNS: nslookup website.com                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Common Problem Scenarios

```
COMMON TROUBLESHOOTING SCENARIOS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SCENARIO 1: "Internet not working"                                   │
│  ────────────────────────────────────                                  │
│                                                                         │
│  1. Check physical: Cable connected? WiFi connected?                  │
│  2. Check IP: ipconfig → Valid IP or 169.254.x.x (APIPA)?            │
│     • APIPA = DHCP not working                                        │
│     • Try: ipconfig /release && ipconfig /renew                      │
│  3. Ping gateway: ping 192.168.1.1                                    │
│     • No reply = Layer 2-3 issue                                     │
│  4. Ping external: ping 8.8.8.8                                       │
│     • No reply = Routing/ISP issue                                   │
│  5. Test DNS: nslookup google.com                                     │
│     • Fails = DNS issue, try 8.8.8.8 as DNS                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SCENARIO 2: "Slow network"                                           │
│  ─────────────────────────────                                         │
│                                                                         │
│  1. Test speed: speedtest or iperf                                    │
│  2. Check bandwidth usage: Who is using bandwidth?                   │
│  3. Ping test: High latency? Packet loss?                            │
│     ping -t gateway (watch for spikes)                               │
│  4. Traceroute: Where is the bottleneck?                             │
│  5. Check for duplex mismatch: Switch/NIC auto-negotiate?           │
│  6. Check for loops: Spanning tree issues?                           │
│  7. Check hardware: CPU, memory on router/switch                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SCENARIO 3: "Can ping but can't browse"                              │
│  ───────────────────────────────────────                               │
│                                                                         │
│  Can reach IP but not hostname = DNS issue                           │
│                                                                         │
│  1. Test: Can you ping 8.8.8.8? (Yes)                                │
│  2. Test: Can you nslookup google.com? (No) → DNS!                   │
│  3. Check DNS settings: ipconfig /all                                 │
│  4. Try alternate DNS: Set to 8.8.8.8 or 1.1.1.1                     │
│  5. Flush DNS cache: ipconfig /flushdns                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SCENARIO 4: "Website not loading"                                    │
│  ────────────────────────────────                                      │
│                                                                         │
│  1. Is it just this site or all sites?                               │
│     • Just this site = Server issue                                  │
│     • All sites = Your connection                                    │
│  2. Can others access? (Down for everyone or just me?)              │
│  3. Check DNS: nslookup website.com                                   │
│  4. Check port: telnet website.com 80                                │
│  5. Check HTTPS: SSL certificate issue?                              │
│  6. Check firewall/proxy settings                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SCENARIO 5: "IP conflict"                                            │
│  ─────────────────────────                                             │
│                                                                         │
│  Symptom: Random disconnections, "IP conflict detected"              │
│                                                                         │
│  1. Check DHCP scope: Any static IPs in DHCP range?                  │
│  2. Find duplicate: arp -a, look for same IP, different MAC         │
│  3. Identify device: Use MAC lookup or network scanner              │
│  4. Fix: Use DHCP reservations OR proper static IP planning         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Quick Reference

```
TROUBLESHOOTING QUICK REFERENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  QUICK DIAGNOSTIC SEQUENCE:                                            │
│                                                                         │
│  1. ipconfig /all              → Check IP config                       │
│  2. ping localhost             → TCP/IP stack working?                │
│  3. ping <own IP>              → NIC working?                          │
│  4. ping <gateway>             → Local network OK?                    │
│  5. ping 8.8.8.8               → Internet reachable?                  │
│  6. ping google.com            → DNS working?                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON COMMANDS CHEAT SHEET:                                          │
│                                                                         │
│  ┌──────────────────┬─────────────────────┬───────────────────────┐   │
│  │ Task             │ Windows             │ Linux                 │   │
│  ├──────────────────┼─────────────────────┼───────────────────────┤   │
│  │ IP info          │ ipconfig /all       │ ip addr               │   │
│  │ Release DHCP     │ ipconfig /release   │ dhclient -r           │   │
│  │ Renew DHCP       │ ipconfig /renew     │ dhclient              │   │
│  │ Flush DNS        │ ipconfig /flushdns  │ systemd-resolve --flush│  │
│  │ Ping             │ ping -n 4           │ ping -c 4             │   │
│  │ Traceroute       │ tracert             │ traceroute / mtr      │   │
│  │ ARP table        │ arp -a              │ arp -n / ip neigh     │   │
│  │ Connections      │ netstat -an         │ ss -tuln              │   │
│  │ Routes           │ route print         │ ip route              │   │
│  │ DNS lookup       │ nslookup            │ dig / host            │   │
│  │ Test port        │ tnc host -port 80   │ nc -vz host 80        │   │
│  └──────────────────┴─────────────────────┴───────────────────────┘   │
│                                                                         │
│  PowerShell modern alternative:                                        │
│  Test-NetConnection google.com -Port 443                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DOCUMENTATION TEMPLATE:                                               │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │ Date:                                                             │ │
│  │ Reporter:                                                         │ │
│  │ Technician:                                                       │ │
│  │                                                                   │ │
│  │ Problem Description:                                              │ │
│  │                                                                   │ │
│  │ Symptoms:                                                         │ │
│  │                                                                   │ │
│  │ Troubleshooting Steps Taken:                                      │ │
│  │  1.                                                               │ │
│  │  2.                                                               │ │
│  │  3.                                                               │ │
│  │                                                                   │ │
│  │ Root Cause:                                                       │ │
│  │                                                                   │ │
│  │ Solution:                                                         │ │
│  │                                                                   │ │
│  │ Prevention:                                                       │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: Basic Troubleshooting
User melaporkan tidak bisa akses internet. Tuliskan langkah troubleshooting sistematis dari Layer 1-7.

### Latihan 2: Wireshark Analysis
Capture traffic saat:
a) Melakukan ping ke google.com
b) Membuka website HTTP
Identifikasi: Protocol, source/dest IP, dan sequence of packets.

### Latihan 3: Scenario-Based
Diagnosa dan berikan solusi untuk:
- User mendapat IP 169.254.x.x
- ping 8.8.8.8 berhasil tapi ping google.com gagal
- Bisa akses LAN tapi tidak bisa internet

---

## 8. Ringkasan

```
RINGKASAN NETWORK TROUBLESHOOTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METHODOLOGY                                                           │
│  • 7-step approach: Define → Gather → Analyze → Eliminate →          │
│    Hypothesis → Test → Document                                       │
│  • Bottom-up, Top-down, or Divide-and-conquer                        │
│                                                                         │
│  ESSENTIAL TOOLS                                                       │
│  • Connectivity: ping, traceroute                                     │
│  • Configuration: ipconfig, ifconfig, ip                             │
│  • Connections: netstat, ss                                          │
│  • DNS: nslookup, dig                                                │
│  • Analysis: Wireshark                                               │
│                                                                         │
│  QUICK DIAGNOSTIC                                                      │
│  • ping localhost → ping gateway → ping 8.8.8.8 → ping google.com   │
│                                                                         │
│  LAYER-BASED APPROACH                                                  │
│  • L1: Physical (cables, lights)                                     │
│  • L2: Data Link (MAC, VLAN, ARP)                                   │
│  • L3: Network (IP, routing, firewall)                              │
│  • L4: Transport (ports, services)                                   │
│  • L7: Application (DNS, HTTP, logs)                                │
│                                                                         │
│  COMMON SCENARIOS                                                      │
│  • No internet: Check physical → IP → gateway → external → DNS      │
│  • Slow network: Speed test, latency, bottleneck                    │
│  • Ping OK, browse fails: DNS issue                                 │
│                                                                         │
│  DOCUMENTATION                                                         │
│  • Always document problems and solutions                            │
│  • Build knowledge base for future reference                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. CompTIA Network+ Study Guide
2. Cisco CCNA Troubleshooting Modules
3. Wireshark User's Guide (wireshark.org)
4. ITIL Service Management Framework
5. Kurose & Ross "Computer Networking" (Troubleshooting sections)
