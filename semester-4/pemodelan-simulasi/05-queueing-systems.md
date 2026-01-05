# Queueing Systems
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** queueing theory, Kendall notation, M/M/1, M/M/c, waiting time, utilization

---

## 1. Pendahuluan

```
QUEUEING SYSTEMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU QUEUEING SYSTEM?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Sistem dimana CUSTOMERS menunggu dalam ANTRIAN untuk          │   │
│  │   mendapatkan LAYANAN dari SERVER"                              │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  ARRIVALS ───► QUEUE ───► SERVER(S) ───► DEPARTURES       ││   │
│  │  │                                                            ││   │
│  │  │    ○ ○ ○ ──►  [○][○][○]  ──►  [S1]  ──► ○                 ││   │
│  │  │                             [S2]                           ││   │
│  │  │                             [S3]                           ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  Queueing terjadi ketika DEMAND melebihi CAPACITY (sementara)  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH QUEUEING SYSTEMS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Bank teller, ATM                                            │   │
│  │  • Supermarket checkout                                        │   │
│  │  • Call center                                                 │   │
│  │  • Hospital emergency room                                     │   │
│  │  • Traffic intersection                                        │   │
│  │  • Computer network packets                                    │   │
│  │  • Restaurant waitlist                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami komponen dan notasi queueing system                       │
│  • Menguasai model M/M/1 dan M/M/c                                    │
│  • Mampu menghitung performance measures                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Queueing System Components

```
QUEUEING SYSTEM COMPONENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN UTAMA:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ARRIVAL PROCESS                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • HOW customers arrive                                 │ │   │
│  │     │ • Interarrival time distribution                      │ │   │
│  │     │ • Arrival rate (λ) = avg arrivals per time unit       │ │   │
│  │     │ • Common: Poisson arrivals (Exponential interarrival) │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. SERVICE MECHANISM                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • HOW customers are served                            │ │   │
│  │     │ • Service time distribution                           │ │   │
│  │     │ • Service rate (μ) = avg customers served per time    │ │   │
│  │     │ • Number of servers (c)                               │ │   │
│  │     │ • Common: Exponential service time                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. QUEUE CHARACTERISTICS                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Queue discipline (order of service)                 │ │   │
│  │     │   - FIFO (First In First Out) ← most common          │ │   │
│  │     │   - LIFO (Last In First Out)                         │ │   │
│  │     │   - Priority                                          │ │   │
│  │     │   - Random                                            │ │   │
│  │     │ • Queue capacity (finite or infinite)                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. SYSTEM CAPACITY                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Maximum customers allowed in system                 │ │   │
│  │     │ • Finite: customers turned away when full            │ │   │
│  │     │ • Infinite: no limit (theoretical)                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. CALLING POPULATION                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Source of customers                                 │ │   │
│  │     │ • Finite: limited number of potential customers      │ │   │
│  │     │ • Infinite: unlimited (approximation)                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Kendall Notation

```
KENDALL NOTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI STANDAR UNTUK QUEUEING SYSTEMS:                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                A / B / c / K / N / D                            │   │
│  │                │   │   │   │   │   │                            │   │
│  │                │   │   │   │   │   └── Queue Discipline         │   │
│  │                │   │   │   │   └────── Calling Population       │   │
│  │                │   │   │   └────────── System Capacity          │   │
│  │                │   │   └────────────── Number of Servers        │   │
│  │                │   └────────────────── Service Distribution     │   │
│  │                └────────────────────── Arrival Distribution     │   │
│  │                                                                  │   │
│  │  Short form: A/B/c (assumes K=∞, N=∞, D=FIFO)                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DISTRIBUTION SYMBOLS:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Symbol │ Distribution        │ Description                   │    │
│  │─────────┼─────────────────────┼───────────────────────────────│    │
│  │    M    │ Markovian           │ Exponential (memoryless)      │    │
│  │    D    │ Deterministic       │ Constant/fixed time           │    │
│  │    G    │ General             │ Any distribution              │    │
│  │    Ek   │ Erlang-k            │ k-phase Erlang                │    │
│  │    H    │ Hyperexponential    │ Mix of exponentials           │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  CONTOH NOTASI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  M/M/1     : Exp arrival, Exp service, 1 server               │   │
│  │  M/M/c     : Exp arrival, Exp service, c servers              │   │
│  │  M/D/1     : Exp arrival, Constant service, 1 server          │   │
│  │  M/M/1/K   : M/M/1 with capacity K                            │   │
│  │  M/M/c/K/N : c servers, capacity K, population N              │   │
│  │  G/G/1     : General arrival, General service, 1 server       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Performance Measures

```
PERFORMANCE MEASURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEY METRICS:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  NOTASI:                                                        │   │
│  │  • λ = Arrival rate (customers/time)                           │   │
│  │  • μ = Service rate (customers/time per server)                │   │
│  │  • c = Number of servers                                       │   │
│  │  • ρ = Utilization (traffic intensity)                        │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │     ρ = λ / (c × μ)                                       ││   │
│  │  │                                                            ││   │
│  │  │     For stable system: ρ < 1                              ││   │
│  │  │     (arrivals must be less than service capacity)         ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERFORMANCE MEASURES:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. L  = Average number of customers IN SYSTEM                 │   │
│  │  2. Lq = Average number of customers IN QUEUE                  │   │
│  │  3. W  = Average time customer spends IN SYSTEM                │   │
│  │  4. Wq = Average time customer spends IN QUEUE (waiting)       │   │
│  │  5. ρ  = Server UTILIZATION                                    │   │
│  │  6. Pn = Probability of n customers in system                  │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                    SYSTEM                                  ││   │
│  │  │   ┌─────────────────────┬─────────────┐                   ││   │
│  │  │   │      QUEUE          │   SERVICE   │                   ││   │
│  │  │   │  [○][○][○][○]       │    [○]      │                   ││   │
│  │  │   │                     │             │                   ││   │
│  │  │   │  ←──── Lq ──────►  │ ← Ls = L-Lq│                   ││   │
│  │  │   │  ←──── Wq ──────►  │ ← Ws = 1/μ │                   ││   │
│  │  │   └─────────────────────┴─────────────┘                   ││   │
│  │  │   ←───────────── L ─────────────────►                     ││   │
│  │  │   ←───────────── W ─────────────────►                     ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LITTLE'S LAW (Fundamental Relationship):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    ┌─────────────────────────────────────────────────────────┐ │   │
│  │    │                                                         │ │   │
│  │    │     L = λ × W                                          │ │   │
│  │    │                                                         │ │   │
│  │    │     Lq = λ × Wq                                        │ │   │
│  │    │                                                         │ │   │
│  │    │     W = Wq + 1/μ  (wait + service)                     │ │   │
│  │    │                                                         │ │   │
│  │    └─────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  Little's Law berlaku untuk SEMUA queueing systems!            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. M/M/1 Queue

```
M/M/1 QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  M/M/1: Single Server Queue with Exponential Times                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ○ ○ ○ ──► [QUEUE] ──► [SERVER] ──► ○                          │   │
│  │    λ                      μ                                     │   │
│  │                                                                  │   │
│  │  Assumptions:                                                   │   │
│  │  • Poisson arrivals (rate λ)                                   │   │
│  │  • Exponential service (rate μ)                                │   │
│  │  • Single server (c = 1)                                       │   │
│  │  • Infinite queue capacity                                     │   │
│  │  • FIFO discipline                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULAS (ρ = λ/μ, requires ρ < 1):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  Utilization:    ρ = λ/μ                                  ││   │
│  │  │                                                            ││   │
│  │  │  Prob(idle):     P₀ = 1 - ρ                               ││   │
│  │  │                                                            ││   │
│  │  │  Prob(n in sys): Pₙ = (1-ρ)ρⁿ                            ││   │
│  │  │                                                            ││   │
│  │  │  Avg in system:  L = ρ/(1-ρ) = λ/(μ-λ)                   ││   │
│  │  │                                                            ││   │
│  │  │  Avg in queue:   Lq = ρ²/(1-ρ) = λ²/(μ(μ-λ))             ││   │
│  │  │                                                            ││   │
│  │  │  Avg time sys:   W = 1/(μ-λ)                              ││   │
│  │  │                                                            ││   │
│  │  │  Avg wait queue: Wq = λ/(μ(μ-λ)) = ρ/(μ-λ)               ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Bank: λ = 20 customers/hour, μ = 25 customers/hour            │   │
│  │                                                                  │   │
│  │  ρ = 20/25 = 0.8 (80% utilization) ✓ < 1                      │   │
│  │                                                                  │   │
│  │  L  = 0.8/(1-0.8) = 4 customers in system                     │   │
│  │  Lq = 0.8²/(1-0.8) = 3.2 customers in queue                   │   │
│  │  W  = 1/(25-20) = 0.2 hours = 12 minutes in system            │   │
│  │  Wq = 20/(25×5) = 0.16 hours = 9.6 minutes waiting            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. M/M/c Queue

```
M/M/c QUEUE (Multiple Servers)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  M/M/c: c Parallel Servers                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                        ┌──► [Server 1] ──┐                      │   │
│  │                        │                 │                      │   │
│  │  ○ ○ ○ ──► [QUEUE] ────┼──► [Server 2] ──┼──► ○                │   │
│  │    λ                   │                 │                      │   │
│  │                        └──► [Server c] ──┘                      │   │
│  │                                   μ (each)                      │   │
│  │                                                                  │   │
│  │  Total service capacity: c × μ                                  │   │
│  │  Stability: λ < c × μ  →  ρ = λ/(cμ) < 1                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEY FORMULAS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Let r = λ/μ and ρ = λ/(cμ) = r/c                              │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                       c-1                                  ││   │
│  │  │        P₀ = 1 / [ Σ (r^n/n!) + (r^c/c!)·(1/(1-ρ)) ]       ││   │
│  │  │                      n=0                                   ││   │
│  │  │                                                            ││   │
│  │  │        Lq = P₀·(r^c·ρ) / (c!·(1-ρ)²)                      ││   │
│  │  │                                                            ││   │
│  │  │        L = Lq + r                                          ││   │
│  │  │                                                            ││   │
│  │  │        Wq = Lq / λ                                         ││   │
│  │  │                                                            ││   │
│  │  │        W = Wq + 1/μ                                        ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ERLANG-C FORMULA (Probability of Waiting):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  C(c,r) = P(Wait > 0) = P₀·(r^c/c!)·(1/(1-ρ))                  │   │
│  │                                                                  │   │
│  │  Probability that an arriving customer has to wait             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: M/M/3                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  λ = 20/hour, μ = 10/hour per server, c = 3 servers            │   │
│  │                                                                  │   │
│  │  r = 20/10 = 2                                                  │   │
│  │  ρ = 20/(3×10) = 0.667 (67% utilization per server)            │   │
│  │                                                                  │   │
│  │  P₀ = 1/[1 + 2 + 2 + (8/6)×3] = 1/9 = 0.111                   │   │
│  │  Lq = 0.111 × (8 × 0.667)/(6 × 0.111) = 0.889 customers        │   │
│  │  Wq = 0.889/20 = 0.044 hours = 2.67 minutes                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Other Queueing Models

```
OTHER QUEUEING MODELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  M/M/1/K (Finite Capacity):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Maximum K customers in system (including in service)        │   │
│  │  • Arrivals turned away when system is full                   │   │
│  │  • ρ can be ≥ 1 (system won't explode due to capacity limit)  │   │
│  │                                                                  │   │
│  │  Pₙ = (1-ρ)ρⁿ / (1-ρ^(K+1))    for n = 0,1,...,K             │   │
│  │                                                                  │   │
│  │  Blocking probability: P_K = P(system full)                    │   │
│  │                                                                  │   │
│  │  Example: Call center with 5 lines (K=5)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  M/M/c/c (Erlang Loss System):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • c servers, NO QUEUE (K = c)                                 │   │
│  │  • If all servers busy, customer is lost                      │   │
│  │  • Also called "Erlang B"                                      │   │
│  │                                                                  │   │
│  │  Blocking probability (Erlang B):                              │   │
│  │  B = (r^c/c!) / Σ(r^n/n!) for n=0 to c                        │   │
│  │                                                                  │   │
│  │  Example: Phone system with c lines                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  M/G/1 (General Service):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Poisson arrivals, General service distribution             │   │
│  │  • Pollaczek-Khinchin formula:                                │   │
│  │                                                                  │   │
│  │  Lq = λ²σ² + ρ²                                               │   │
│  │       ─────────────                                            │   │
│  │          2(1-ρ)                                                │   │
│  │                                                                  │   │
│  │  where σ² = variance of service time                          │   │
│  │  E[S] = 1/μ = mean service time                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODEL COMPARISON:                                                      │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Model    │ Use Case                    │ Key Feature         │    │
│  │───────────┼─────────────────────────────┼─────────────────────│    │
│  │  M/M/1    │ Single teller bank          │ Simplest to analyze │    │
│  │  M/M/c    │ Call center,多 tellers     │ Multiple servers    │    │
│  │  M/M/1/K  │ Limited parking             │ Finite capacity     │    │
│  │  M/M/c/c  │ Phone lines                 │ No waiting, blocking│    │
│  │  M/G/1    │ General service times       │ Flexible service    │    │
│  │  M/D/1    │ Automated machines          │ Constant service    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Queueing Network

```
QUEUEING NETWORKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TYPES OF QUEUEING NETWORKS:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SERIES (Tandem)                                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │  ○ ──► [Queue 1] ──► [Queue 2] ──► [Queue 3] ──► ○    │ │   │
│  │     │                                                        │ │   │
│  │     │  Example: Production line, hospital stages            │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. PARALLEL                                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │              ┌──► [Queue 1] ──┐                       │ │   │
│  │     │              │                │                       │ │   │
│  │     │  ○ ──► Split ┼──► [Queue 2] ──┼──► Merge ──► ○        │ │   │
│  │     │              │                │                       │ │   │
│  │     │              └──► [Queue 3] ──┘                       │ │   │
│  │     │                                                        │ │   │
│  │     │  Example: Bank with multiple tellers, checkout lanes  │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. OPEN NETWORK                                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │         ┌───────────────────┐                         │ │   │
│  │     │         │                   │                         │ │   │
│  │     │  ○ ───► [Q1] ───► [Q2] ───► [Q3] ───► ○               │ │   │
│  │     │                    │        ▲                         │ │   │
│  │     │                    │        │                         │ │   │
│  │     │                    └────────┘                         │ │   │
│  │     │             (feedback loop)                           │ │   │
│  │     │                                                        │ │   │
│  │     │  Customers arrive from outside, depart to outside     │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. CLOSED NETWORK                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │      ┌───────────────────────────────┐                │ │   │
│  │     │      │                               │                │ │   │
│  │     │      ▼                               │                │ │   │
│  │     │    [Q1] ───► [Q2] ───► [Q3] ─────────┘                │ │   │
│  │     │                                                        │ │   │
│  │     │  Fixed population circulates in system                │ │   │
│  │     │  Example: Computer with N jobs                        │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JACKSON NETWORK THEOREM:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  For open networks with Poisson arrivals and Exp service:      │   │
│  │  • Each node behaves INDEPENDENTLY as M/M/c queue             │   │
│  │  • Joint steady-state = Product of individual steady-states  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Simulation vs Analytical

```
SIMULATION vs ANALYTICAL MODELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN MENGGUNAKAN SIMULATION?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ANALYTICAL MODEL          SIMULATION MODEL                     │   │
│  │  (Queueing Theory)         (DES)                                │   │
│  │  ┌──────────────────┐     ┌──────────────────┐                 │   │
│  │  │ • Simple systems │     │ • Complex systems │                 │   │
│  │  │ • Standard dists │     │ • Any distribution│                 │   │
│  │  │ • Exact results  │     │ • Approximate     │                 │   │
│  │  │ • Fast           │     │ • Time-consuming  │                 │   │
│  │  │ • Limited scope  │     │ • Flexible        │                 │   │
│  │  └──────────────────┘     └──────────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USE SIMULATION WHEN:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Non-Poisson arrivals                                       │   │
│  │  ✓ Non-exponential service                                    │   │
│  │  ✓ Complex routing/priority rules                             │   │
│  │  ✓ Time-varying parameters                                    │   │
│  │  ✓ Detailed transient behavior needed                         │   │
│  │  ✓ System too complex for analytical solution                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BEST PRACTICE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Use analytical model for INITIAL ESTIMATES                 │   │
│  │  2. Build simulation for DETAILED ANALYSIS                    │   │
│  │  3. VALIDATE simulation against analytical (when possible)    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  QUEUEING SYSTEM COMPONENTS:                                            │
│  • Arrival process, Service mechanism, Queue characteristics          │
│  • System capacity, Calling population                                │
│                                                                         │
│  KENDALL NOTATION: A/B/c/K/N/D                                         │
│  • M = Exponential, D = Constant, G = General                         │
│  • c = # servers, K = capacity, N = population                        │
│                                                                         │
│  PERFORMANCE MEASURES:                                                  │
│  • L, Lq = avg number in system/queue                                 │
│  • W, Wq = avg time in system/queue                                   │
│  • ρ = utilization                                                     │
│                                                                         │
│  LITTLE'S LAW: L = λW, Lq = λWq                                       │
│                                                                         │
│  M/M/1 FORMULAS:                                                        │
│  • ρ = λ/μ                                                             │
│  • L = ρ/(1-ρ)                                                         │
│  • W = 1/(μ-λ)                                                         │
│  • Lq = ρ²/(1-ρ)                                                       │
│  • Wq = λ/(μ(μ-λ))                                                     │
│                                                                         │
│  STABILITY CONDITION: ρ < 1 (arrival < service capacity)              │
│                                                                         │
│  OTHER MODELS: M/M/c, M/M/1/K, M/M/c/c (Erlang B), M/G/1              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan 5 komponen utama queueing system!

2. Apa arti dari notasi M/M/3/10 dalam Kendall notation?

3. Untuk M/M/1 dengan λ=30/jam dan μ=40/jam, hitung:
   a. Utilization (ρ)
   b. Average number in system (L)
   c. Average waiting time in queue (Wq)

4. Jelaskan Little's Law dan berikan contoh aplikasinya!

5. Kapan menggunakan M/M/c dibanding M/M/1?

6. Apa perbedaan M/M/1/K dengan M/M/1? Berikan contoh!

7. Jelaskan kapan sebaiknya menggunakan simulasi dibanding 
   analytical queueing model!
```

---

## 12. Referensi

1. Gross, D. & Harris, C. - Fundamentals of Queueing Theory
2. Law, A.M. - Simulation Modeling and Analysis (Ch. 1)
3. Hillier, F. - Introduction to Operations Research

---

## 13. Topik Selanjutnya

**Input Modeling**
- Data Collection
- Distribution Fitting
- Parameter Estimation
