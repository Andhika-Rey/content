# Pengantar Pemodelan dan Simulasi
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Pemodelan dan Simulasi
**Code:** 01103
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** modeling, simulation, system, discrete event, continuous, Monte Carlo

---

## 1. Pendahuluan

```
PEMODELAN DAN SIMULASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU PEMODELAN DAN SIMULASI?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PEMODELAN (Modeling):                                          │   │
│  │  "Proses membuat REPRESENTASI abstrak dari sistem nyata        │   │
│  │   untuk memahami, menganalisis, atau memprediksi perilakunya"  │   │
│  │                                                                  │   │
│  │  SIMULASI (Simulation):                                         │   │
│  │  "Proses MENJALANKAN model untuk mengamati bagaimana           │   │
│  │   sistem berperilaku dalam berbagai kondisi"                   │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  REAL SYSTEM ───► MODEL ───► SIMULATION ───► INSIGHTS    ││   │
│  │  │   (Complex)      (Abstract)   (Experiment)   (Understand) ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA SIMULASI?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Eksperimen tanpa RISIKO (tidak perlu mengubah sistem nyata)│   │
│  │  ✓ Hemat BIAYA (tidak perlu membangun prototype)              │   │
│  │  ✓ Hemat WAKTU (dapat mempercepat/memperlambat waktu)         │   │
│  │  ✓ Dapat menganalisis sistem yang BELUM ADA                   │   │
│  │  ✓ Dapat menguji skenario WHAT-IF                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar pemodelan dan simulasi                       │
│  • Mengenal jenis-jenis sistem dan model                              │
│  • Memahami tahapan studi simulasi                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Sistem

```
KONSEP SISTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SISTEM?                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Kumpulan KOMPONEN yang saling berinteraksi untuk mencapai    │   │
│  │   TUJUAN tertentu dalam suatu LINGKUNGAN"                      │   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │                    ENVIRONMENT                           │  │   │
│  │  │  ┌───────────────────────────────────────────────────┐   │  │   │
│  │  │  │                    SYSTEM                         │   │  │   │
│  │  │  │                                                   │   │  │   │
│  │  │  │  INPUT ───► ┌───────────────┐ ───► OUTPUT        │   │  │   │
│  │  │  │             │  COMPONENTS   │                     │   │  │   │
│  │  │  │             │  (Entities,   │                     │   │  │   │
│  │  │  │             │   Activities, │                     │   │  │   │
│  │  │  │             │   Resources)  │                     │   │  │   │
│  │  │  │             └───────────────┘                     │   │  │   │
│  │  │  │                    ▲                              │   │  │   │
│  │  │  │                    │                              │   │  │   │
│  │  │  │              BOUNDARY                             │   │  │   │
│  │  │  └───────────────────────────────────────────────────┘   │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN SISTEM:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • ENTITY      : Objek yang diproses (customer, product)       │   │
│  │  • ATTRIBUTE   : Karakteristik entity (arrival time, type)    │   │
│  │  • ACTIVITY    : Proses yang terjadi (service, processing)    │   │
│  │  • STATE       : Kondisi sistem pada waktu tertentu           │   │
│  │  • EVENT       : Kejadian yang mengubah state                 │   │
│  │  • RESOURCE    : Sumber daya sistem (server, machine)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH SISTEM - BANK:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Entity    : Customer                                          │   │
│  │  Attribute : Arrival time, Service time needed                 │   │
│  │  Activity  : Waiting in queue, Being served                   │   │
│  │  State     : Number of customers in system                    │   │
│  │  Event     : Customer arrival, Service completion             │   │
│  │  Resource  : Teller (server)                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis Sistem

```
JENIS SISTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KLASIFIKASI SISTEM:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BERDASARKAN PERUBAHAN STATE:                                │   │
│  │                                                                  │   │
│  │     DISCRETE SYSTEM              CONTINUOUS SYSTEM              │   │
│  │     ┌────────────────────┐      ┌────────────────────┐         │   │
│  │     │ State              │      │ State              │         │   │
│  │     │  ▲     ┌──┐        │      │  ▲    _/‾‾\_      │         │   │
│  │     │  │  ┌──┘  │        │      │  │  _/      \_    │         │   │
│  │     │  │──┘     └──┐     │      │  │_/          \_  │         │   │
│  │     │  │           └──   │      │  │              \_│         │   │
│  │     │  └──────────► Time│      │  └──────────► Time│         │   │
│  │     └────────────────────┘      └────────────────────┘         │   │
│  │     State changes at            State changes                  │   │
│  │     DISCRETE points             CONTINUOUSLY                   │   │
│  │                                                                  │   │
│  │     Contoh:                     Contoh:                        │   │
│  │     • Bank queue               • Temperature change           │   │
│  │     • Manufacturing            • Water flow                   │   │
│  │     • Network traffic          • Population growth           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  2. BERDASARKAN KETIDAKPASTIAN:                                 │   │
│  │                                                                  │   │
│  │     DETERMINISTIC              STOCHASTIC (Probabilistic)      │   │
│  │     ┌──────────────────┐      ┌──────────────────┐             │   │
│  │     │ Input yang sama  │      │ Input yang sama  │             │   │
│  │     │ → Output yang    │      │ → Output BERBEDA │             │   │
│  │     │   SAMA           │      │   (random)       │             │   │
│  │     └──────────────────┘      └──────────────────┘             │   │
│  │                                                                  │   │
│  │     Contoh:                   Contoh:                          │   │
│  │     • Calculator              • Customer arrival              │   │
│  │     • Planetary motion        • Service time                  │   │
│  │                               • Equipment failure             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  3. BERDASARKAN KETERBUKAAN:                                    │   │
│  │                                                                  │   │
│  │     OPEN SYSTEM               CLOSED SYSTEM                    │   │
│  │     ┌──────────────────┐      ┌──────────────────┐             │   │
│  │     │ Berinteraksi     │      │ Tidak ada        │             │   │
│  │     │ dengan           │      │ interaksi dengan │             │   │
│  │     │ environment      │      │ environment      │             │   │
│  │     └──────────────────┘      └──────────────────┘             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Jenis Model

```
JENIS MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MODEL = REPRESENTASI SISTEM                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │                        MODEL                             │  │   │
│  │  │  ┌────────────────┬────────────────┬─────────────────┐   │  │   │
│  │  │  │    PHYSICAL    │   MATHEMATICAL │    SIMULATION   │   │  │   │
│  │  │  │    MODEL       │   MODEL        │    MODEL        │   │  │   │
│  │  │  ├────────────────┼────────────────┼─────────────────┤   │  │   │
│  │  │  │ Replika fisik  │ Persamaan      │ Program         │   │  │   │
│  │  │  │ skala kecil    │ matematika     │ komputer        │   │  │   │
│  │  │  │                │                │                 │   │  │   │
│  │  │  │ • Miniature    │ • Equations    │ • Discrete      │   │  │   │
│  │  │  │ • Prototype    │ • Formulas     │ • Continuous    │   │  │   │
│  │  │  │ • Mock-up      │ • Statistics   │ • Agent-based   │   │  │   │
│  │  │  └────────────────┴────────────────┴─────────────────┘   │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS SIMULATION MODEL:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DISCRETE EVENT SIMULATION (DES)                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • State changes at discrete time points              │ │   │
│  │     │ • Event-driven simulation                            │ │   │
│  │     │ • Contoh: Queueing systems, manufacturing            │ │   │
│  │     │ • Tools: Arena, Simio, AnyLogic                      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. CONTINUOUS SIMULATION                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • State changes continuously over time               │ │   │
│  │     │ • Differential equations                             │ │   │
│  │     │ • Contoh: Fluid dynamics, population models          │ │   │
│  │     │ • Tools: MATLAB, Simulink, Vensim                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. MONTE CARLO SIMULATION                                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Uses random sampling repeatedly                    │ │   │
│  │     │ • Estimates probability distributions               │ │   │
│  │     │ • Contoh: Risk analysis, financial modeling          │ │   │
│  │     │ • Tools: Crystal Ball, @RISK, Python                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. AGENT-BASED SIMULATION (ABS)                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Model individual agents with behaviors            │ │   │
│  │     │ • Emergent system behavior from interactions        │ │   │
│  │     │ • Contoh: Traffic, epidemics, social networks        │ │   │
│  │     │ • Tools: NetLogo, AnyLogic, Mesa (Python)            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Tahapan Studi Simulasi

```
TAHAPAN STUDI SIMULASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SIMULATION STUDY STEPS (Law & Kelton):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                                                           │ │   │
│  │  │  1. PROBLEM FORMULATION                                   │ │   │
│  │  │     ↓                                                     │ │   │
│  │  │  2. PROJECT PLANNING                                      │ │   │
│  │  │     ↓                                                     │ │   │
│  │  │  3. SYSTEM DEFINITION                                     │ │   │
│  │  │     ↓                                                     │ │   │
│  │  │  4. CONCEPTUAL MODEL ◄────────┐                          │ │   │
│  │  │     ↓                         │                          │ │   │
│  │  │  5. DATA COLLECTION           │ (Iterate)                │ │   │
│  │  │     ↓                         │                          │ │   │
│  │  │  6. MODEL TRANSLATION         │                          │ │   │
│  │  │     ↓                         │                          │ │   │
│  │  │  7. VERIFICATION ─────────────┘                          │ │   │
│  │  │     ↓                                                     │ │   │
│  │  │  8. VALIDATION ◄──────────────┐                          │ │   │
│  │  │     ↓                         │                          │ │   │
│  │  │  9. EXPERIMENTATION           │ (Iterate)                │ │   │
│  │  │     ↓                         │                          │ │   │
│  │  │  10. OUTPUT ANALYSIS ─────────┘                          │ │   │
│  │  │     ↓                                                     │ │   │
│  │  │  11. DOCUMENTATION & REPORTING                           │ │   │
│  │  │     ↓                                                     │ │   │
│  │  │  12. IMPLEMENTATION                                       │ │   │
│  │  │                                                           │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENJELASAN TAHAPAN:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PROBLEM FORMULATION                                         │   │
│  │     • Definisikan masalah dengan jelas                         │   │
│  │     • Tentukan tujuan simulasi                                 │   │
│  │                                                                  │   │
│  │  2. SYSTEM DEFINITION                                           │   │
│  │     • Identifikasi komponen sistem                            │   │
│  │     • Tentukan boundaries dan scope                           │   │
│  │                                                                  │   │
│  │  3. DATA COLLECTION                                             │   │
│  │     • Kumpulkan data input (arrival times, service times)     │   │
│  │     • Fit distribusi probabilitas                             │   │
│  │                                                                  │   │
│  │  4. VERIFICATION                                                │   │
│  │     • "Are we building the model RIGHT?"                      │   │
│  │     • Debug, check logic                                       │   │
│  │                                                                  │   │
│  │  5. VALIDATION                                                  │   │
│  │     • "Are we building the RIGHT model?"                      │   │
│  │     • Compare with real system                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Aplikasi Simulasi

```
APLIKASI SIMULASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BIDANG APLIKASI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MANUFACTURING                                               │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Production line optimization                        │ │   │
│  │     │ • Capacity planning                                   │ │   │
│  │     │ • Layout design                                       │ │   │
│  │     │ • Bottleneck identification                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. SERVICE SYSTEMS                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Bank/ATM queue analysis                             │ │   │
│  │     │ • Call center staffing                                │ │   │
│  │     │ • Hospital patient flow                               │ │   │
│  │     │ • Restaurant operations                               │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. LOGISTICS & SUPPLY CHAIN                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Warehouse operations                                │ │   │
│  │     │ • Transportation routing                              │ │   │
│  │     │ • Inventory management                                │ │   │
│  │     │ • Distribution network                                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. HEALTHCARE                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Emergency room operations                           │ │   │
│  │     │ • Epidemic modeling (COVID-19)                        │ │   │
│  │     │ • Scheduling surgeries                                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  5. TRANSPORTATION                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Traffic flow simulation                             │ │   │
│  │     │ • Airport operations                                  │ │   │
│  │     │ • Public transit planning                             │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  6. COMPUTER SYSTEMS                                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Network performance                                 │ │   │
│  │     │ • Server capacity                                     │ │   │
│  │     │ • Cloud resource allocation                          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Tools Simulasi

```
TOOLS SIMULASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SIMULATION SOFTWARE:                                                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Tool           │ Type         │ Best For                     │    │
│  │─────────────────┼──────────────┼──────────────────────────────│    │
│  │  Arena          │ DES          │ Manufacturing, logistics     │    │
│  │  Simio          │ DES          │ General purpose              │    │
│  │  AnyLogic       │ Hybrid       │ Multi-method simulation      │    │
│  │  FlexSim        │ DES          │ Material handling            │    │
│  │  MATLAB/Simulink│ Continuous   │ Engineering, control system  │    │
│  │  Vensim         │ System Dyn.  │ Business dynamics            │    │
│  │  NetLogo        │ Agent-based  │ Social science, biology      │    │
│  │  SimPy (Python) │ DES          │ Custom simulations           │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  CONTOH SIMPY (Python):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import simpy                                                   │   │
│  │  import random                                                  │   │
│  │                                                                  │   │
│  │  def customer(env, name, server):                              │   │
│  │      arrival = env.now                                          │   │
│  │      print(f'{name} arrives at {arrival:.2f}')                 │   │
│  │                                                                  │   │
│  │      with server.request() as req:                             │   │
│  │          yield req                                              │   │
│  │          wait = env.now - arrival                              │   │
│  │          print(f'{name} waited {wait:.2f}')                    │   │
│  │                                                                  │   │
│  │          service_time = random.expovariate(1/5)                │   │
│  │          yield env.timeout(service_time)                       │   │
│  │                                                                  │   │
│  │  def setup(env, server):                                        │   │
│  │      for i in range(5):                                         │   │
│  │          env.process(customer(env, f'Cust_{i}', server))       │   │
│  │          yield env.timeout(random.expovariate(1/3))            │   │
│  │                                                                  │   │
│  │  # Run simulation                                               │   │
│  │  env = simpy.Environment()                                      │   │
│  │  server = simpy.Resource(env, capacity=1)                      │   │
│  │  env.process(setup(env, server))                               │   │
│  │  env.run(until=50)                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PEMODELAN DAN SIMULASI:                                                │
│  • Model = Representasi abstrak sistem                                │
│  • Simulasi = Eksperimen dengan model                                 │
│                                                                         │
│  KOMPONEN SISTEM:                                                       │
│  • Entity, Attribute, Activity, State, Event, Resource                │
│                                                                         │
│  JENIS SISTEM:                                                          │
│  • Discrete vs Continuous                                             │
│  • Deterministic vs Stochastic                                        │
│  • Open vs Closed                                                     │
│                                                                         │
│  JENIS SIMULASI:                                                        │
│  • Discrete Event Simulation (DES)                                    │
│  • Continuous Simulation                                              │
│  • Monte Carlo Simulation                                             │
│  • Agent-Based Simulation                                             │
│                                                                         │
│  TAHAPAN SIMULASI:                                                      │
│  Problem → System Definition → Data → Model → Verification →         │
│  Validation → Experimentation → Analysis → Implementation            │
│                                                                         │
│  KEUNTUNGAN SIMULASI:                                                   │
│  • No risk to real system                                             │
│  • Cost effective                                                     │
│  • Time compression                                                   │
│  • What-if analysis                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

```
LATIHAN

1. Jelaskan perbedaan antara Pemodelan dan Simulasi!

2. Sebutkan dan jelaskan komponen-komponen sistem!

3. Apa perbedaan Discrete System dan Continuous System? Berikan contoh!

4. Jelaskan 4 jenis simulation model beserta contoh aplikasinya!

5. Sebutkan tahapan studi simulasi menurut Law & Kelton!

6. Apa perbedaan Verification dan Validation dalam simulasi?

7. Berikan 3 contoh aplikasi simulasi di bidang yang berbeda!
```

---

## 10. Referensi

1. Law, A.M. - Simulation Modeling and Analysis
2. Banks, J. - Discrete-Event System Simulation
3. Kelton, D. - Simulation with Arena
4. SimPy Documentation - simpy.readthedocs.io

---

## 11. Topik Selanjutnya

**Probability and Statistics for Simulation**
- Random Variables
- Probability Distributions
- Random Number Generation
