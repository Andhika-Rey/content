# Discrete Event Simulation
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** DES, event, simulation clock, event list, next-event time advance

---

## 1. Pendahuluan

```
DISCRETE EVENT SIMULATION (DES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DISCRETE EVENT SIMULATION?                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Metode simulasi dimana STATE sistem berubah pada              │   │
│  │   titik-titik waktu DISKRIT yang disebut EVENTS"               │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  State                                                     ││   │
│  │  │   ▲     ┌──┐                                              ││   │
│  │  │   │  ┌──┘  │                                              ││   │
│  │  │   │──┘     └──┐     ┌──┐                                  ││   │
│  │  │   │           └──┬──┘  └──                                ││   │
│  │  │   └──────────────────────────────────────────► Time       ││   │
│  │  │        E1   E2  E3    E4  E5                              ││   │
│  │  │        ↑    ↑   ↑     ↑   ↑                               ││   │
│  │  │     Events (discrete points in time)                      ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  State hanya berubah SAAT EVENT terjadi                        │   │
│  │  Waktu antar event dapat di-SKIP                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK DES:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • EVENT-DRIVEN: Simulasi digerakkan oleh events               │   │
│  │  • STOCHASTIC: Melibatkan random variates                      │   │
│  │  • DYNAMIC: State berubah seiring waktu                       │   │
│  │  • DISCRETE: Perubahan terjadi di titik diskrit               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami komponen DES                                              │
│  • Menguasai mekanisme Next-Event Time Advance                        │
│  • Mampu mengimplementasikan simulasi sederhana                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. DES Components

```
DES COMPONENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPONEN UTAMA DES:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SYSTEM STATE                                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Variables yang mendeskripsikan kondisi sistem         │ │   │
│  │     │ Contoh:                                                │ │   │
│  │     │ • Number of customers in queue                        │ │   │
│  │     │ • Server status (idle/busy)                           │ │   │
│  │     │ • Number of customers served                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. SIMULATION CLOCK                                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Variable yang melacak CURRENT SIMULATION TIME         │ │   │
│  │     │ Dapat maju dalam lompatan (jump)                      │ │   │
│  │     │ Simulated time ≠ Real time                            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. EVENT LIST (Future Event List / Calendar)                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ List of SCHEDULED events sorted by time               │ │   │
│  │     │ ┌──────────────────────────────────────────────────┐  │ │   │
│  │     │ │ Time  │ Event Type                               │  │ │   │
│  │     │ │───────┼──────────────────────────────────────────│  │ │   │
│  │     │ │ 2.5   │ Customer Arrival                         │  │ │   │
│  │     │ │ 4.1   │ Service Completion                       │  │ │   │
│  │     │ │ 5.7   │ Customer Arrival                         │  │ │   │
│  │     │ │ 10.0  │ End Simulation                           │  │ │   │
│  │     │ └──────────────────────────────────────────────────┘  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. STATISTICAL COUNTERS                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Variables untuk collect statistics                    │ │   │
│  │     │ • Total waiting time                                  │ │   │
│  │     │ • Number of customers delayed                         │ │   │
│  │     │ • Server busy time                                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. INITIALIZATION ROUTINE                                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Initialize clock=0, state, counters                   │ │   │
│  │     │ Schedule first events                                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  6. TIMING ROUTINE                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Determine NEXT EVENT from event list                  │ │   │
│  │     │ Advance simulation clock                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  7. EVENT ROUTINES                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Logic for each event type (arrival, departure, etc.) │ │   │
│  │     │ Update state and statistical counters                 │ │   │
│  │     │ Schedule future events                                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  8. REPORT GENERATOR                                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Compute performance measures from counters            │ │   │
│  │     │ Generate output report                                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Time Advance Mechanisms

```
TIME ADVANCE MECHANISMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DUA MEKANISME TIME ADVANCE:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FIXED-INCREMENT TIME ADVANCE                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Clock ──► t+Δt ──► t+2Δt ──► t+3Δt ──► ...            │ │   │
│  │     │                                                        │ │   │
│  │     │ • Time advances in FIXED increments (Δt)              │ │   │
│  │     │ • Check for events at each time step                  │ │   │
│  │     │ • Simple but INEFFICIENT (many empty steps)           │ │   │
│  │     │ • Used in continuous-time simulation                  │ │   │
│  │     │                                                        │ │   │
│  │     │ Time: ─┬──┬──┬──┬──┬──┬──┬──┬──┬──►                   │ │   │
│  │     │        0  1  2  3  4  5  6  7  8                      │ │   │
│  │     │           E1       E2    E3                            │ │   │
│  │     │        ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑  ↑                      │ │   │
│  │     │        Check every step (wasteful!)                   │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. NEXT-EVENT TIME ADVANCE ★ (Used in DES)                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │                                                        │ │   │
│  │     │ Clock jumps directly to NEXT EVENT time               │ │   │
│  │     │                                                        │ │   │
│  │     │ Time: ────┬───────┬──────┬─────►                       │ │   │
│  │     │           E1      E2     E3                            │ │   │
│  │     │           ↑       ↑      ↑                             │ │   │
│  │     │        Jump to next event only                        │ │   │
│  │     │                                                        │ │   │
│  │     │ • EFFICIENT (skip empty time)                         │ │   │
│  │     │ • Requires EVENT LIST sorted by time                  │ │   │
│  │     │ • Standard for discrete event simulation              │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NEXT-EVENT TIME ADVANCE ALGORITHM:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Remove FIRST event from event list (smallest time)         │   │
│  │  2. Advance simulation clock to that event time                │   │
│  │  3. Execute the event routine                                  │   │
│  │  4. Update statistics                                          │   │
│  │  5. Schedule new events (if any)                               │   │
│  │  6. Repeat until termination condition                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Event List Management

```
EVENT LIST MANAGEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EVENT LIST OPERATIONS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SCHEDULE EVENT (Add)                                        │   │
│  │     Insert new event maintaining sorted order                  │   │
│  │                                                                  │   │
│  │  2. GET NEXT EVENT (Remove min)                                │   │
│  │     Remove and return event with smallest time                 │   │
│  │                                                                  │   │
│  │  3. CANCEL EVENT (Remove specific)                             │   │
│  │     Remove a specific scheduled event                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA STRUCTURES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SORTED LIST                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Simple implementation                               │ │   │
│  │     │ • Insert: O(n), Remove min: O(1)                      │ │   │
│  │     │ • Good for small event lists                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. PRIORITY QUEUE (HEAP)                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Efficient for large event lists                     │ │   │
│  │     │ • Insert: O(log n), Remove min: O(log n)             │ │   │
│  │     │ • Used in most simulation software                    │ │   │
│  │     │                                                        │ │   │
│  │     │         2.5 (min)                                     │ │   │
│  │     │        /   \                                          │ │   │
│  │     │      4.1   5.7                                        │ │   │
│  │     │      /                                                │ │   │
│  │     │    10.0                                               │ │   │
│  │     │                                                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. CALENDAR QUEUE                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Special structure for simulation                    │ │   │
│  │     │ • Average O(1) for all operations                     │ │   │
│  │     │ • Used in high-performance simulators                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EVENT CLASS/STRUCTURE:                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  class Event:                                                  │    │
│  │      def __init__(self, time, event_type, entity=None):       │    │
│  │          self.time = time          # When event occurs        │    │
│  │          self.event_type = event_type  # Type of event        │    │
│  │          self.entity = entity      # Associated entity        │    │
│  │                                                                 │    │
│  │      def __lt__(self, other):      # For heap comparison      │    │
│  │          return self.time < other.time                        │    │
│  │                                                                 │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. DES Flowchart

```
DES FLOWCHART

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MAIN SIMULATION LOOP:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌─────────────────┐                          │   │
│  │                    │     START       │                          │   │
│  │                    └────────┬────────┘                          │   │
│  │                             ▼                                   │   │
│  │                    ┌─────────────────┐                          │   │
│  │                    │  INITIALIZE     │                          │   │
│  │                    │  • Clock = 0    │                          │   │
│  │                    │  • State vars   │                          │   │
│  │                    │  • Counters     │                          │   │
│  │                    │  • First events │                          │   │
│  │                    └────────┬────────┘                          │   │
│  │                             │                                   │   │
│  │              ┌──────────────▼──────────────┐                    │   │
│  │              │                             │                    │   │
│  │              │     TIMING ROUTINE          │                    │   │
│  │              │  Get next event from list   │◄────────┐          │   │
│  │              │  Advance clock to event time│         │          │   │
│  │              │                             │         │          │   │
│  │              └──────────────┬──────────────┘         │          │   │
│  │                             │                        │          │   │
│  │                             ▼                        │          │   │
│  │                    ┌────────────────┐                │          │   │
│  │                    │  Simulation    │                │          │   │
│  │                    │  Complete?     │                │          │   │
│  │                    └───────┬────────┘                │          │   │
│  │                      No    │    Yes                  │          │   │
│  │              ┌─────────────┼─────────────┐           │          │   │
│  │              ▼                           ▼           │          │   │
│  │     ┌────────────────┐          ┌────────────────┐   │          │   │
│  │     │ EVENT ROUTINE  │          │    REPORT      │   │          │   │
│  │     │ Execute event  │          │    GENERATOR   │   │          │   │
│  │     │ Update state   │          └────────┬───────┘   │          │   │
│  │     │ Update stats   │                   ▼           │          │   │
│  │     │ Schedule events│          ┌────────────────┐   │          │   │
│  │     └───────┬────────┘          │      END       │   │          │   │
│  │             │                   └────────────────┘   │          │   │
│  │             └────────────────────────────────────────┘          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Single Server Queue Example

```
SINGLE SERVER QUEUE EXAMPLE (M/M/1)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYSTEM DESCRIPTION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Arrivals ────►  [QUEUE]  ────►  [SERVER]  ────► Departures   │   │
│  │   (Poisson)       (FIFO)          (Exp service)                 │   │
│  │                                                                  │   │
│  │   λ = arrival rate                                              │   │
│  │   μ = service rate                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STATE VARIABLES:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • server_status: IDLE (0) or BUSY (1)                         │   │
│  │  • num_in_queue: Number of customers waiting                   │   │
│  │  • times_arrival: Arrival times of customers in queue         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EVENTS:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ARRIVAL EVENT                                               │   │
│  │  2. DEPARTURE EVENT (Service Completion)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ARRIVAL EVENT LOGIC:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  on_arrival():                                                  │   │
│  │      Schedule next arrival at: clock + Exp(1/λ)                │   │
│  │                                                                  │   │
│  │      if server_status == IDLE:                                 │   │
│  │          delay = 0                                              │   │
│  │          server_status = BUSY                                   │   │
│  │          Schedule departure at: clock + Exp(1/μ)               │   │
│  │      else:                                                      │   │
│  │          num_in_queue += 1                                     │   │
│  │          Store arrival time in queue                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DEPARTURE EVENT LOGIC:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  on_departure():                                                │   │
│  │      if num_in_queue == 0:                                     │   │
│  │          server_status = IDLE                                   │   │
│  │      else:                                                      │   │
│  │          num_in_queue -= 1                                     │   │
│  │          delay = clock - arrival_time_of_first_in_queue       │   │
│  │          total_delay += delay                                  │   │
│  │          num_customers_delayed += 1                            │   │
│  │          Schedule departure at: clock + Exp(1/μ)               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Example Trace

```
EXAMPLE TRACE (Hand Simulation)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PARAMETERS: λ = 1/min, μ = 2/min (service faster than arrivals)       │
│                                                                         │
│  INITIAL STATE:                                                         │
│  Clock = 0, Server = IDLE, Queue = 0                                   │
│  Event List: [(1.2, ARRIVAL)]                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Step│Time │Event    │Queue│Server│Event List              │Notes │   │
│  │─────┼─────┼─────────┼─────┼──────┼────────────────────────┼──────│   │
│  │  0  │ 0.0 │  INIT   │  0  │ IDLE │ [(1.2, ARR)]          │      │   │
│  │  1  │ 1.2 │ ARRIVAL │  0  │ BUSY │ [(1.6, DEP),(2.5,ARR)]│Cust 1│   │
│  │  2  │ 1.6 │ DEPART  │  0  │ IDLE │ [(2.5, ARR)]          │Cust 1│   │
│  │  3  │ 2.5 │ ARRIVAL │  0  │ BUSY │ [(2.9, DEP),(3.8,ARR)]│Cust 2│   │
│  │  4  │ 2.9 │ DEPART  │  0  │ IDLE │ [(3.8, ARR)]          │Cust 2│   │
│  │  5  │ 3.8 │ ARRIVAL │  0  │ BUSY │ [(4.0, DEP),(4.2,ARR)]│Cust 3│   │
│  │  6  │ 4.0 │ DEPART  │  0  │ IDLE │ [(4.2, ARR)]          │Cust 3│   │
│  │  7  │ 4.2 │ ARRIVAL │  0  │ BUSY │ [(4.3, ARR),(4.7,DEP)]│Cust 4│   │
│  │  8  │ 4.3 │ ARRIVAL │  1  │ BUSY │ [(4.6, ARR),(4.7,DEP)]│Cust 5│   │
│  │  9  │ 4.6 │ ARRIVAL │  2  │ BUSY │ [(4.7, DEP),(5.5,ARR)]│Cust 6│   │
│  │ 10  │ 4.7 │ DEPART  │  1  │ BUSY │ [(5.0, DEP),(5.5,ARR)]│Cust 4│   │
│  │ ... │     │         │     │      │                       │      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STATISTICS (at end):                                                   │
│  • Average waiting time = Total delay / Number served                 │
│  • Server utilization = Busy time / Total time                        │
│  • Average queue length = Area under queue curve / Total time         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Python Implementation

```
PYTHON IMPLEMENTATION (SimPy)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  USING SIMPY LIBRARY:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import simpy                                                   │   │
│  │  import random                                                  │   │
│  │                                                                  │   │
│  │  # Parameters                                                   │   │
│  │  ARRIVAL_RATE = 1.0   # λ = 1 customer/min                     │   │
│  │  SERVICE_RATE = 2.0   # μ = 2 customers/min                    │   │
│  │  SIM_TIME = 100       # Simulation duration                    │   │
│  │                                                                  │   │
│  │  # Statistics                                                   │   │
│  │  waiting_times = []                                            │   │
│  │                                                                  │   │
│  │  def customer(env, name, server):                              │   │
│  │      """Customer process"""                                    │   │
│  │      arrival_time = env.now                                    │   │
│  │      print(f'{name} arrives at {arrival_time:.2f}')           │   │
│  │                                                                  │   │
│  │      # Request server                                          │   │
│  │      with server.request() as req:                            │   │
│  │          yield req                                             │   │
│  │                                                                  │   │
│  │          # Start service                                       │   │
│  │          wait_time = env.now - arrival_time                   │   │
│  │          waiting_times.append(wait_time)                      │   │
│  │          print(f'{name} starts service at {env.now:.2f}, '    │   │
│  │                f'waited {wait_time:.2f}')                     │   │
│  │                                                                  │   │
│  │          # Service                                             │   │
│  │          service_time = random.expovariate(SERVICE_RATE)      │   │
│  │          yield env.timeout(service_time)                      │   │
│  │                                                                  │   │
│  │          print(f'{name} departs at {env.now:.2f}')            │   │
│  │                                                                  │   │
│  │  def arrival_process(env, server):                            │   │
│  │      """Generate customer arrivals"""                          │   │
│  │      customer_id = 0                                           │   │
│  │      while True:                                               │   │
│  │          # Wait for next arrival                              │   │
│  │          inter_arrival = random.expovariate(ARRIVAL_RATE)     │   │
│  │          yield env.timeout(inter_arrival)                     │   │
│  │                                                                  │   │
│  │          # Create customer                                     │   │
│  │          customer_id += 1                                     │   │
│  │          env.process(customer(env, f'Cust_{customer_id}',     │   │
│  │                               server))                         │   │
│  │                                                                  │   │
│  │  # Run simulation                                              │   │
│  │  env = simpy.Environment()                                    │   │
│  │  server = simpy.Resource(env, capacity=1)                     │   │
│  │  env.process(arrival_process(env, server))                    │   │
│  │  env.run(until=SIM_TIME)                                      │   │
│  │                                                                  │   │
│  │  # Report                                                      │   │
│  │  print(f'\nResults:')                                         │   │
│  │  print(f'Customers served: {len(waiting_times)}')             │   │
│  │  print(f'Average wait: {sum(waiting_times)/len(waiting_times):.2f}')│
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OUTPUT EXAMPLE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Cust_1 arrives at 0.42                                        │   │
│  │  Cust_1 starts service at 0.42, waited 0.00                   │   │
│  │  Cust_1 departs at 0.71                                        │   │
│  │  Cust_2 arrives at 1.25                                        │   │
│  │  Cust_2 starts service at 1.25, waited 0.00                   │   │
│  │  ...                                                            │   │
│  │  Results:                                                       │   │
│  │  Customers served: 102                                         │   │
│  │  Average wait: 0.31                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Termination Conditions

```
TERMINATION CONDITIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN SIMULASI BERHENTI?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. TIME-BASED TERMINATION                                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Run until simulation clock reaches specified time     │ │   │
│  │     │ Example: Run for 8 hours simulated time              │ │   │
│  │     │                                                        │ │   │
│  │     │ while clock < END_TIME:                               │ │   │
│  │     │     process_next_event()                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. EVENT-BASED TERMINATION                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Run until specific number of events processed        │ │   │
│  │     │ Example: Serve 1000 customers                        │ │   │
│  │     │                                                        │ │   │
│  │     │ while customers_served < 1000:                        │ │   │
│  │     │     process_next_event()                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. CONDITION-BASED TERMINATION                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Run until specific condition is met                   │ │   │
│  │     │ Example: Run until queue length reaches 50           │ │   │
│  │     │                                                        │ │   │
│  │     │ while queue_length < MAX_QUEUE:                       │ │   │
│  │     │     process_next_event()                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. EMPTY EVENT LIST                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Run until no more events to process                   │ │   │
│  │     │ Useful for transient simulations                     │ │   │
│  │     │                                                        │ │   │
│  │     │ while event_list is not empty:                        │ │   │
│  │     │     process_next_event()                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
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
│  DISCRETE EVENT SIMULATION (DES):                                       │
│  • State changes at DISCRETE time points (events)                     │
│  • Event-driven, stochastic, dynamic                                  │
│                                                                         │
│  DES COMPONENTS:                                                        │
│  • System State, Simulation Clock, Event List                         │
│  • Statistical Counters, Event Routines, Report Generator             │
│                                                                         │
│  TIME ADVANCE:                                                          │
│  • Fixed-Increment: Advance by Δt each step (inefficient)            │
│  • Next-Event: Jump to next event time (efficient, standard)         │
│                                                                         │
│  EVENT LIST:                                                            │
│  • Sorted by time (priority queue/heap)                               │
│  • Operations: Schedule, Get next, Cancel                             │
│                                                                         │
│  SIMULATION LOOP:                                                       │
│  1. Get next event from list                                          │
│  2. Advance clock to event time                                       │
│  3. Execute event routine                                             │
│  4. Update statistics                                                 │
│  5. Schedule new events                                               │
│  6. Repeat                                                            │
│                                                                         │
│  TERMINATION:                                                           │
│  • Time-based, Event-based, Condition-based                          │
│                                                                         │
│  TOOLS: SimPy (Python), Arena, Simio, AnyLogic                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan apa itu Discrete Event Simulation dan karakteristiknya!

2. Sebutkan dan jelaskan 8 komponen DES!

3. Jelaskan perbedaan Fixed-Increment dan Next-Event Time Advance!

4. Mengapa Priority Queue (Heap) efisien untuk Event List?

5. Gambarkan flowchart simulasi DES!

6. Untuk single server queue dengan λ=2/min dan μ=3/min,
   trace 5 events pertama (gunakan random numbers berikut:
   arrivals: 0.35, 0.72, 0.15, 0.88
   services: 0.25, 0.61, 0.41)

7. Jelaskan 4 jenis termination conditions dalam simulasi!
```

---

## 12. Referensi

1. Law, A.M. - Simulation Modeling and Analysis (Ch. 1-2)
2. Banks, J. - Discrete-Event System Simulation
3. SimPy Documentation - simpy.readthedocs.io

---

## 13. Topik Selanjutnya

**Queueing Systems**
- Queueing Theory
- Kendall Notation
- M/M/1, M/M/c Models
